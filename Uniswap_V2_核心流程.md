# Uniswap V2 核心流程

> 基于 `v2-core` 和 `v2-periphery` 合约源码，梳理 Swap、Router、手续费、流动性、Flash Swap、TWAP、reserve 七大核心流程。

---

## 目录

- [一、Swap（代币兑换）](#一swap代币兑换)
- [二、Router 与 Pull 模式](#二router-与-pull-模式)
- [三、乐观转账（Flash Swap 的基础）](#三乐观转账flash-swap-的基础)
- [四、手续费机制](#四手续费机制)
- [五、添加 / 移除流动性](#五添加--移除流动性)
- [六、reserve 到底是什么](#六reserve-到底是什么)
- [七、Flash Swap（闪电兑换）](#七flash-swap闪电兑换)
- [八、TWAP（时间加权平均价格）预言机](#八twap时间加权平均价格预言机)

---

## 一、Swap（代币兑换）

Swap 就是**用一种 Token 换另一种 Token**，整个过程由 `UniswapV2Pair.swap()` 这一个函数完成。

### 一句话概括

你把 token A 转进 Pair 合约，Pair 按恒定积公式算出该给你多少 token B，然后把 token B 转给你。中间扣 0.3% 留在池里分给 LP。

### 从代码看流程

`swap()` 函数在 `v2-core/contracts/UniswapV2Pair.sol` 第 159 行：

```solidity
function swap(uint amount0Out, uint amount1Out, address to, bytes calldata data) external lock {
```

四个参数：
| 参数 | 含义 |
|------|------|
| `amount0Out` | 想让 Pair 吐出多少 token0 |
| `amount1Out` | 想让 Pair 吐出多少 token1 |
| `to` | 输出 token 发给谁 |
| `data` | 额外数据，非空触发 Flash Swap（闪电贷） |

**注意：** `amount0Out` 和 `amount1Out` **必有一个为 0**——你只能用一个方向换另一个方向，不能同时输出两种 token。

### 执行步骤

```
调用 swap(amount0Out=0, amount1Out=100, to=我, data="" )
          │
          ▼
┌─────────────────────────────────────────┐
│ 1. 校验 amount0Out 或 amount1Out > 0    │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 2. 乐观转账：先把 token1 100个 发给 to   │  ← 先给钱！
│    （此时还没检查你有没有付钱）            │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 3. 如果 data ≠ ""，回调 to 的            │  ← Flash Swap 关键
│    uniswapV2Call()，让你在回调里套利/还款  │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 4. 读合约当前余额，算你实际转入了多少      │
│    amount0In = 当前余额 - (原储备 - 输出)  │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 5. K 值校验：                            │
│    (余额₀×1000-收入₀×3) ×               │
│    (余额₁×1000-收入₁×3) ≥                │
│    reserve₀ × reserve₁ × 1000²           │
│    不满足 → revert                       │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 6. _update：更新 reserve 和累计价格       │
│    emit Swap(...)                        │
└─────────────────────────────────────────┘
```

### 为什么"先给钱，后验账"（乐观转账）？

传统逻辑是"先收钱，再给钱"，Uniswap 反过来。目的是支持 **Flash Swap**——你在步骤 3 的回调里拿到 token 去做套利，赚了钱再买回 token 还给池子。只要最终 K 值校验通过就行。如果你没还够，步骤 5 直接 revert，整个交易回滚。

### Swap 的四种玩法

| 场景 | 谁调 swap | 说明 |
|------|-----------|------|
| **普通用户兑换** | Router | Router 帮你拼路径、转 token、调 swap，你只需调 Router |
| **闪电贷 / 套利** | 你自己的合约 | 直接调 swap + data，在回调里拿 token 套利后还回 |
| **直接转账兑换** | 任何人 | 先把 token 转进 Pair，再调 `swap` 指定输出，最后 `skim` 同步余额差 |
| **多跳兑换** | Router | Router 循环调多个 Pair 的 swap，实现 A→B→C 路径 |

### 总结

Swap 就是 Uniswap 最核心的动作：**"我用 A 换 B，按恒定积定价，扣 0.3% 手续费"**。其他所有东西——Router、Library、前端——都只是帮你更方便地拼出这一次 `swap()` 调用。

---

## 二、Router 与 Pull 模式

Router 是**面向用户的入口合约**，负责编排流程，本身不管钱。用户不需要直接跟 Pair 打交道——Router 帮你做三件事：

1. **Pull 代币**：用 `transferFrom` 从用户钱包把 token 划走
2. **拼路径**：A→B→C 多跳兑换，自动算出每跳该换多少
3. **收尾**：ETH/WETH 自动转换、多余 ETH 退还

Router 在每次调 Pair 的 `mint`/`burn`/`swap` **之前**，先用 `transferFrom` 把所需 token 从用户钱包拉到 Pair。

以 `swapExactTokensForTokens` 为例：
```solidity
// 1. 算价格
amounts = UniswapV2Library.getAmountsOut(factory, amountIn, path);

// 2. 从用户钱包拉 token，直接拉进第一个 Pair
TransferHelper.safeTransferFrom(path[0], msg.sender, pairFor(path[0], path[1]), amounts[0]);

// 3. 逐跳调 Pair.swap
_swap(amounts, path, to);
```

所以前提是用户必须先 `approve` Router（或被 `permit` 替代）。

### Router 为什么用 Pull 模式（transferFrom）

即 Router 不从用户钱包被动接收 token，而是主动拉。三点原因：

| 原因 | 说明 |
|------|------|
| **省 Gas** | 不用 push 模式：用户→Router→Pair 两笔 transfer。Pull 只需一笔：用户→Pair |
| **Router 不持币** | 无状态设计，token 直接从用户进 Pair，Router 从未"摸过"钱，降低攻击面 |
| **金额精确** | 按 `amounts[0]` 精确拉走，不多不少，不用处理退款逻辑 |

---

## 三、乐观转账（Flash Swap 的基础）

Pair.swap() 为什么要"先给钱，后收钱"？不是为了偷懒，而是**唯一能支持 Flash Swap 的方式**。

如果 Pair 先收钱再给钱，给完 tokenB 之后无法再让接收方做任何事——回调时机已经错过。反过来：

```
Pair 先把 tokenB 给你 → 回调 uniswapV2Call() → 你在回调里套利 → Pair 最后验 K 值
```

给了第三方操作空间，靠 K 值校验兜底。没还够就 revert，乐观转账也回滚。这是 DeFi 可组合性的基石。

```
你 approve Router      Router transferFrom        Pair swap
     │                      │                        │
     ▼                      ▼                        ▼
┌──────────┐    ┌─────────────────────┐    ┌─────────────────┐
│ 授权 Router │───▶│ Pull: 从你钱包拉 token │───▶│ 乐观转账: 先给对方 │
│ 花你的币    │    │ 直接拉进 Pair         │    │ 回调 → 验 K → 定局 │
└──────────┘    └─────────────────────┘    └─────────────────┘
```

- **Pull 模式**（Router 层）：省 Gas + 不持币 + 金额精确
- **乐观转账**（Pair 层）：先给再验，支撑 Flash Swap 可组合性

---

## 四、手续费机制

Uniswap V2 的手续费分两层：**LP 手续费（0.3%）**和**协议费（0.05%）**。

### 一、LP 手续费：0.3%（30 bps）

每笔 Swap 扣 0.3%，留在池子里分给所有 LP。

#### 怎么扣的？

从 `getAmountOut` 公式可以看出：

```solidity
// UniswapV2Library.sol
uint amountInWithFee = amountIn.mul(997);                            // 只把 99.7% 用来算输出
uint numerator = amountInWithFee.mul(reserveOut);
uint denominator = reserveIn.mul(1000).add(amountInWithFee);
amountOut = numerator / denominator;
```

把 `amountIn * 997 / 1000` 当成有效输入去算输出 → 另外 0.3% 留在池子里，你拿不到。

#### 怎么校验的？

Pair.swap 末尾的 K 值校验：

```solidity
// UniswapV2Pair.sol
uint balance0Adjusted = balance0.mul(1000).sub(amount0In.mul(3));
uint balance1Adjusted = balance1.mul(1000).sub(amount1In.mul(3));
require(balance0Adjusted.mul(balance1Adjusted) >= uint(_reserve0).mul(_reserve1).mul(1000**2), 'K');
```

展开就是：

```
(balance₀ × 1000 - amount0In × 3) × (balance₁ × 1000 - amount1In × 3) ≥ reserve₀ × reserve₁ × 1000²
```

**解读：** 新余额要打 0.3% 的折扣后才能跟旧 K 值比较。这笔打折掉的 0.3%，就是 LP 的手续费收益。因为 `balance` 已经包含了用户转进来的全额 token，扣掉 0.3% 后满足 K 值，意味着这 0.3% "被留在了池子里"。

#### 手续费去了哪？

```
用户转 1000 tokenA 进 Pair
    ├── 997 tokenA → 参与 K 值计算 → 决定能换多少 tokenB 给用户
    └──   3 tokenA → 留在池子里 → reserve 变大 → K 变大 → LP 的份额更值钱了
```

LP 不需要主动"领取"手续费——它直接体现在 K 的增长上，burn 的时候自然能取回更多。

### 二、协议费：手续费的 1/6（≈ 交易量的 0.05%）

协议费是可选功能。当 `feeTo` 不为零地址时，LP 手续费的 **1/6** 被抽走给协议方。

#### 怎么收？

协议费不在 swap 时实时扣，而是在 **mint / burn** 时铸造 LP Token 给 `feeTo` 地址。

```solidity
// UniswapV2Pair.sol _mintFee()
function _mintFee(uint112 _reserve0, uint112 _reserve1) private returns (bool feeOn) {
    address feeTo = IUniswapV2Factory(factory).feeTo();
    feeOn = feeTo != address(0);                    // 是否开启协议费
    uint _kLast = kLast;
    if (feeOn) {
        if (_kLast != 0) {
            uint rootK = Math.sqrt(uint(_reserve0).mul(_reserve1));   // √K_new
            uint rootKLast = Math.sqrt(_kLast);                       // √K_last
            if (rootK > rootKLast) {
                uint numerator = totalSupply.mul(rootK.sub(rootKLast));
                uint denominator = rootK.mul(5).add(rootKLast);
                uint liquidity = numerator / denominator;             // 铸造给 feeTo
                if (liquidity > 0) _mint(feeTo, liquidity);
            }
        }
    } else if (_kLast != 0) {
        kLast = 0;
    }
}
```

公式：

```
liquidity = totalSupply × (√K_new - √K_last) / (√K_new × 5 + √K_last)
```

分子是 `√K` 增量，分母约等于 `6 × √K`，所以：

```
liquidity ≈ totalSupply × (√K 增幅) / 6
```

即协议拿走了 `√K` 增长量的 **1/6**，等价于手续费的 1/6 = 0.05%。

#### 为什么是 1/6 而非直接扣？

如果直接给 feeTo 铸造 `totalSupply * growth / K`，那协议就拿走了 100% 的手续费，LP 白忙。1/6 的分成是经过治理讨论后定下的，也给未来治理留了调整空间（`setFeeTo` 改地址，或在其他版本中调整比例）。

### 三、两层费用全貌

```
用户做一笔 1000 USDC 的 Swap
         │
         ▼
   ┌─────────────────┐
   │  0.3% LP 手续费   │  30 USDC 留在池子里
   │  = 30 USDC       │
   └────────┬────────┘
            │
    ┌───────┴───────┐
    │ feeTo = 0?     │
    └───────┬───────┘
     是 │         │ 否
        ▼         ▼
   ┌────────┐  ┌──────────────┐
   │ LP 全得 │  │ 1/6 → 协议   │  5 USDC → feeTo
   │ 30 USDC│  │ 5/6 → LP    │ 25 USDC → 池子
   └────────┘  └──────────────┘
```

**关键：协议费不是每笔 Swap 实时扣，而是等到有人 mint/burn 流动性时才铸造 LP Token 给 feeTo。** 这是 Gas 优化——如果每笔 swap 都铸币，Gas 会高出很多。批量延迟结算省了所有人的 Gas。

### 总结

| 费用 | 费率 | 收款方 | 收取时机 | 收取方式 |
|------|------|--------|----------|----------|
| LP 手续费 | 0.3% | 流动性提供者 | 每笔 swap | 留在池子里，K 增长，burn 时兑现 |
| 协议费 | 0.05%（0.3%的1/6） | feeTo 地址 | mint / burn 时 | 额外铸造 LP Token 给 feeTo |

---

## 五、添加 / 移除流动性

流动性是 AMM 运转的前提——池子里没钱，Swap 就没法做。任何人往池子里存入 token0 和 token1，就能按比例拿到 LP Token，成为流动性提供者。

### 整体流程

mint 和 burn 都是**"先转账，后调函数"**——用户先把 token 转到 Pair，再调函数告诉 Pair 该铸多少 / 烧多少。Pair 通过 `当前余额 - 旧 reserve` 反推用户转入了多少。

```
添加流动性                          移除流动性
    │                                   │
    ▼                                   ▼
┌──────────────┐                 ┌──────────────┐
│ 用户将 token0 │                 │ 用户将 LP Token│
│ 和 token1    │                 │ 转回 Pair     │
│ 转入 Pair    │                 │               │
└──────┬───────┘                 └──────┬────────┘
       │                                │
       ▼                                ▼
┌──────────────┐                 ┌──────────────┐
│ Pair.mint()  │                 │ Pair.burn()  │
│ 铸造 LP Token │                 │ 销毁 LP Token │
│ 给用户       │                 │ 返还 token0/1 │
└──────┬───────┘                 └──────┬────────┘
       │                                │
       ▼                                ▼
┌──────────────┐                 ┌──────────────┐
│ 更新 reserve │                 │ 更新 reserve │
└──────────────┘                 └──────────────┘
```

### 添加流动性

**首笔流动性（池子为空时）：**

```
liquidity = √(amount0 × amount1) - 1000
```

- `√(amount0 × amount1)`：取几何平均，确保 LP Token 数量反映两种资产的综合价值
- `- 1000`：1000 wei（最小单位）铸给 `address(0)` 永久锁定

**为什么锁 1000 wei？** 防止首笔 LP 攻击——如果第一个 LP 只存 1 wei token0 和 1 wei token1，他就拿到了整个池子。之后有人存大额，池子膨胀，首笔 LP 回去 burn 就能拿走远超当初存的。锁 1000 wei 后，攻击者至少要存入一定规模的价值才能操作，提高了攻击门槛。

**后续流动性（池子已有钱时）：**

```
liquidity = min(
    amount0 × totalSupply / reserve0,
    amount1 × totalSupply / reserve1
)
```

两种资产必须**按池子当前比例**存入，否则取较小值——多存的那种 token 相当于白送，变相鼓励你按正确比例存。

例如池子 `reserve0 = 100, reserve1 = 200`（比例 1:2），你存 `amount0 = 10, amount1 = 15`（比例 1:1.5，不对）：

```
按 token0 算：10 × 100 / 100 = 10 LP
按 token1 算：15 × 100 / 200 = 7.5 LP
取 min → 7.5 LP
```

多出的 token0 就白送给了其他 LP。如果按 1:2 存（10 + 20），两边算出来都是 10 LP。

**Router 帮你算最优比例：** Router 在调 mint 之前，用 `quote` 按池子当前 reserve 比例反推你应该各存多少，避免你存错浪费。

### 移除流动性

```
amount0 = liquidity × balance0 / totalSupply
amount1 = liquidity × balance1 / totalSupply
```

公式很简单——你的 LP Token 占总供应量的比例 = 你能取回的资产比例。

**注意用的是 `balance`（实际余额）而非 `reserve`（记录的储备量）。** 因为池子里可能有人直接转 token 进来，用 balance 确保你能分到实际有的每一分钱。但这也意味着你拿到的比例可能跟当初存入时略有不同——手续费、协议费、直接转账都会影响池子总资产。

Router 端先 `transferFrom` 把用户 LP Token 拉进 Pair，再调 `burn` 取回资产。涉及 ETH 时自动把 WETH 解包成 ETH。

### 核心保障

- **LP 之间公平**：按比例存、按比例取，不会稀释任何人
- **无需预言机**：比例由池内 reserve 决定，链上自洽
- **攻击门槛高**：首笔 1000 wei 锁定 + 取 min 策略，操纵成本极高
- **协议费结算**：`mint` 和 `burn` 开头都会先跑协议费结算——如果 feeTo 开启，把自上次以来的手续费增量的 1/6 铸给 feeTo，然后才处理你的操作。批量结算一次，省所有人的 Gas

---

## 六、reserve 到底是什么

`reserve0` 和 `reserve1` 是 Pair 合约内部**记录的**两种 token 储备量：

```solidity
uint112 private reserve0;           // Pair 认为自己有多少 token0
uint112 private reserve1;           // Pair 认为自己有多少 token1
uint32  private blockTimestampLast; // 跟 reserve 共用一个存储槽，省 Gas
```

### reserve ≠ 实际余额

Pair 合约里**同时存在两个数字**：

| | 叫什么 | 存在哪 | 什么时候变 |
|------|--------|--------|------------|
| `reserve0/1` | Pair 记录的值 | 合约状态变量 | 只在 `_update()` 里更新 |
| `balance0/1` | 实际余额 | ERC20 合约 `balanceOf(pair)` | 每次有人转账就变 |

**正常情况下两者相等。** 但如果有人不通过 mint/swap 函数，直接 `token.transfer(pair, amount)` 往 Pair 转账，balance 就比 reserve 大了。

### 这个差值正是 Uniswap 的核心机制

**Swap 用它反推你付了多少：** swap 前 Pair 乐观把 token 转给用户，期望余额变成 `reserve - amountOut`；swap 后再读实际 balance，差值就是用户转入的 amountIn。

**skim 用它取走多余 token：** 如果有人直接转 token 给 Pair（等于白送），`balance > reserve`，任何人可以调 `skim` 把差额提走。

**sync 用它纠正 reserve：** 主动把 reserve 同步成实际余额。有人直接转 token 后调 sync 让定价跟上。

### 一句话总结

```
reserve = Pair 的"账面数字"——定价、K 值校验、算 mint/burn 比例全靠它
balance = Pair 的"实际余额"——以 ERC20 合约为准

swap 靠 balance - (reserve - amountOut) 反推收入
skim 把 balance - reserve 的差值转走
sync 把 reserve 拉到跟 balance 一致
```

reserve 就是 Pair 的"记忆"——不信任任何人告诉它收了多少，也不每笔去查余额（贵），而是只在操作末尾把余额记下来，下一次用差值反推。**用一个存储变量换掉了主动收钱的逻辑，这就是 AMM 精妙的地方。**

---

## 七、Flash Swap（闪电兑换）

Flash Swap 是 Uniswap V2 最强大的功能之一——**你可以不花一分钱就从池子里借出任意数量的 token，用完再还回去，只要整个过程在同一笔交易内完成。**

### 它跟普通 Swap 有什么不同

| | 普通 Swap | Flash Swap |
|------|-----------|------------|
| 谁付钱 | 你先转 token 进 Pair | 你不付，池子先垫 |
| 谁拿到 token | 你（最终收款方） | 你的合约（中间人） |
| 怎么还 | — | 在回调里补钱 |
| 能用多久 | — | **同一笔交易内**，一行代码也不能多 |
| 触发条件 | `data = ""` | `data ≠ ""` |

### 怎么触发的

普通 swap 和 Flash Swap 走的是**同一个 `swap()` 函数**，唯一的区别是 `data` 参数：

```solidity
// Pair.swap() 中的关键分支
if (data.length > 0) {
    IUniswapV2Callee(to).uniswapV2Call(msg.sender, amount0Out, amount1Out, data);
}
```

- `data = ""` → 不回调 → 普通 swap，你事先转了 token，Pair 只做转出
- `data ≠ ""` → 回调 `to` 地址的 `uniswapV2Call` → Flash Swap，你在回调里补钱

### 必须实现的回调接口

你的合约必须实现 `IUniswapV2Callee`：

```solidity
interface IUniswapV2Callee {
    function uniswapV2Call(
        address sender,      // 谁调的 swap
        uint amount0,        // 池子吐出了多少 token0
        uint amount1,        // 池子吐出了多少 token1
        bytes calldata data  // swap 时传入的附加数据
    ) external;
}
```

### 执行流程

```
你的合约调用 Pair.swap(amount0Out=100, amount1Out=0, to=你的合约, data=...)
          │
          ▼
┌─────────────────────────────────────────┐
│ 1. Pair 乐观转账：把 100 token0 转给你    │  ← 钱还没到就给你了
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 2. data ≠ ""，Pair 回调你的合约：         │
│    uniswapV2Call(sender, 100, 0, data)  │  ← 你的主场
│                                         │
│    你在回调里可以：                        │
│    ├── 去别的 DEX 套利                    │
│    ├── 清算某个借贷仓位                    │
│    ├── 把 token 换成另一种再还回来          │
│    └── 做任何事，只要最终能把钱补上          │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 3. 回调返回后，Pair 读余额，反推你付了多少  │
│    amountIn = balance - (reserve - out)  │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 4. K 值校验：必须满足恒定积 + 0.3% 手续费   │
│    没还够 → revert，整套流程回滚            │
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 5. 通过 → _update 更新 reserve → 完成     │
└─────────────────────────────────────────┘
```

### 关键：你可以还任意一种 token

这是 Flash Swap 比传统闪电贷更灵活的地方。假设你借了 100 token0：

| 还款方式 | 做法 | 场景 |
|----------|------|------|
| **还 token0** | 在回调里把 100 token0 + 手续费转回 Pair | 等价于普通闪电贷 |
| **还 token1** | 在回调里按 K 值公式转等值的 token1 | 等价于做了 token0 → token1 的 swap |
| **还混合** | 各还一部分，满足 K 值即可 | 复杂套利 |

不管你怎么还，只要最终满足 `K_new >= K_old`（含 0.3% 手续费），交易就成功。

### 为什么不需要抵押

因为**原子性**。以太坊交易是原子的——整个交易范围内所有操作要么全部成功，要么全部回滚。你在回调里如果没还够钱，步骤 4 的 K 值校验 fail → 整个 tx revert → 步骤 1 的乐观转账也回滚 → 池子一分不亏。

**相当于你写了一张""同一交易内必须兑付""的支票，兑付不了整张票就作废。**

### 三种典型用法

| 场景 | 借什么 | 回调里做什么 | 还什么 |
|------|--------|-------------|--------|
| **套利** | token0 | 在别的 DEX 把 token0 高价卖出换 token1，再用 token1 买回 token0 | token0 |
| **闪电贷还款** | token0 | 拿 token0 去 Compound/Aave 还贷，取出抵押品，卖一部分换 token0 | token0 |
| **无本金 Swap** | token0 | 在外部市场把 token0 换成 token1 | token1 |

### 跟传统闪电贷的区别

Uniswap V2 的 Flash Swap **不是附加功能，而是 swap 函数原生的设计**。它不需要单独的闪电贷合约、不需要额外手续费（只收常规 0.3%）、可以还任意 token。传统闪电贷（如 Aave、dYdX）只能借什么还什么。

### 一句话总结

**Flash Swap = 零抵押借出池子里的任意 token，同一笔交易内想干啥干啥，最终按恒定积验账，没还够就全回滚。** 它把 "乐观转账先给钱 + 原子性回滚兜底" 变成了无边界的 DeFi 可组合性。

### 钱是怎么还的：不是靠返回值，是靠转账

`uniswapV2Call` **没有返回值**（`returns` 为空）。你借的 `amount0` / `amount1` 是 Pair 告诉你 "我给了你多少"，不是等着你 return 还回来。

还款方式：在回调里用 `token.transfer(pair, amount)` 把钱转回 Pair。回调返回后，Pair 读 `balanceOf(address(this))`，用差值反推 `amountIn`，再做 K 值校验。

**正因为还款依赖的是转账 + 余额校验，而不是函数返回值，所以还 token0、token1、混合物都可以——Pair 只看最终 K 值，不关心你是从哪头补的。**

### 还多少是公式算出来的，不是蒙的

必须事先用 `getAmountIn` 精确计算：

```solidity
amountIn = (reserveIn × amountOut × 1000) / ((reserveOut - amountOut) × 997) + 1
```

- **少还一分** → K 值校验失败 → 整笔 tx revert → 白贴 Gas
- **多还一分** → 校验通过 → 多还的白送 LP，你的利润少一分

所以套利者根本不可能"带乱 K"——公式先算利润，有利可图才动手；K 值校验是硬门槛，算错了要么回滚要么亏钱。

---

## 八、TWAP（时间加权平均价格）预言机

Uniswap V2 内建了一个**去中心化价格预言机**，让外部合约能安全地获取资产价格，不怕被闪电贷瞬时操纵。

### 问题：为什么不能直接用 spot price

池子的现货价格就是 `reserve1 / reserve0`，但这个价格**可以在同一笔交易内被随意扭曲**：

```
攻击者：
  1. 闪电贷借 1000 万 USDC
  2. 在 Uniswap 用 1000 万 USDC 买 ETH → ETH 价格暴涨
  3. 某个依赖 spot price 的借贷协议误判抵押品价值 → 清算别人的仓位
  4. 卖回 ETH 还贷款 → 价格复原
  5. 卷走清算利润，跑路
```

全部在同一笔交易内完成，攻击成本只是 Gas。**依赖 spot price = 开门揖盗。**

### TWAP 怎么解决

TWAP 不读当前瞬间价格，而是读**一段时间内的加权均价**。要操纵 TWAP，攻击者必须把价格压住**整整一个窗口期**，每个区块都砸钱——成本从 Gas × 1 变成 Gas × N + 每个区块的套利亏损。

### 实现：价格累积器

Pair 合约不存价格快照，而是存**价格 × 时间的累积值**：

```solidity
uint public price0CumulativeLast;  // token0 价格的累积值（以 token1 计价）
uint public price1CumulativeLast;  // token1 价格的累积值（以 token0 计价）
```

每次 `_update()` 被调用时（mint/burn/swap/sync），在**每个区块的首次调用**中更新：

```
price0CumulativeLast += (reserve1 / reserve0) × timeElapsed
price1CumulativeLast += (reserve0 / reserve1) × timeElapsed
```

| 关键点 | 说明 |
|--------|------|
| 每区块只记一次 | 同一区块内多次操作，只有第一次累加时间差，后面跳过（`timeElapsed = 0`） |
| 价格用 `UQ112x112` 定点数 | 112 位整数 + 112 位小数，精度足够覆盖极端价格 |
| `timeElapsed` 用 `uint32` 溢出 | 溢出是故意的，约 136 年循环一次，不影响差值计算 |

### P₁ P₂ 不是价格，是"累积值"

公式里的 **P 不是 `reserve1/reserve0` 那个瞬间价格**，而是从 Pair 创建以来"价格 × 时间"的**累加和**。

打比方：想象一根温度计，每秒钟把当前温度记在本子上，温度 × 1 秒 = 该秒的"温度秒"。本子上的数字一直往上加，从不重置——这就是累积值。

```
时间线：秒 0   秒 1    秒 2    秒 3    秒 4    秒 5
价格：   —    2.0    1.8    2.2    2.1    1.9
累积：   0    2.0    3.8    6.0    8.1   10.0
           ↑                           ↑
          P₁                          P₂

P₂ - P₁ = 10.0 - 2.0 = 8.0   ← 这 4 秒内的"价格×时间"总和
Δt     = 5 - 1 = 4 秒
TWAP   = 8.0 / 4 = 2.0       ← 这 4 秒的平均价格
```

**累积值 P 本身没有意义，但两个累积值的差除以时间差 = 这期间的均价。** 这就是高中物理：位移 = 速度 × 时间，累积值 = 价格 × 时间，均价 = 总累积 / 总时间。

### 外部怎么用

1. 在 `t₁` 记录 `priceCumulativeLast` 和时间戳
2. 等到 `t₂`（至少一个窗口期后）再读一次
3. `priceAvg = (P₂ - P₁) / (t₂ - t₁)`

UniswapV2OracleLibrary 提供了辅助函数 `currentCumulativePrices`，它还会做**反事实推算**——如果当前区块还没人调过 `_update`，帮你把本区块已流逝的时间也补进累积值，省去手动调 `sync` 的 Gas。

### 为什么每区块只记一次

```solidity
// _update() 中
uint32 timeElapsed = blockTimestamp - blockTimestampLast;
if (timeElapsed > 0 && _reserve0 != 0 && _reserve1 != 0) {
    price0CumulativeLast += (reserve1 / reserve0) * timeElapsed;
    // ...
}
blockTimestampLast = blockTimestamp;  // ← 更新为当前区块时间戳
```

第一次调用：`blockTimestamp` 是新区块的时间戳，`blockTimestampLast` 还是上个区块的 → `timeElapsed > 0` → 累加。

同一区块内第二次调用：`blockTimestampLast` 已经更新为当前区块时间戳 → `timeElapsed = 0` → 跳过。

**为什么这样设计？** 一个区块内可以有 N 笔交易，攻击者可以在同一区块内先砸盘再拉回来（sandwich）。如果每笔都记，攻击者一笔大额交易的极端价格就对均价产生了权重。每区块只记一次，等于**不管区块内有几笔交易，这个区块对均价的贡献权重都是 1 个区块时长**。攻击者要操纵就必须跨多个区块持续砸钱。

**换句说话：** 每区块只记一次不是技术限制，是**安全特性**——它把"瞬时价格操纵"变成了"持续多区块的经济战"。

### 为什么操纵 TWAP 这么贵

假设你想把 ETH 价格从 $2000 压到 $1000，骗过一个 30 分钟的 TWAP 预言机：

- **现货价格**：一笔交易、一个区块内搞定
- **30 分钟 TWAP**：你得在 30 分钟（~150 个区块）的每个区块里都砸钱压低价格
  - 每个区块都有套利者发现价差、反向交易赚你的钱
  - 150 个区块 × 每区块亏损 = 天文数字
  - 窗口越长，成本指数增长

这就是 TWAP 的安全模型：**不需要信任任何人，靠经济成本让攻击无利可图。**

### 一句话总结

```
现货价格 = reserve1 / reserve0           ← 一个区块就能操纵，不可信
TWAP     = (累积价格₂ - 累积价格₁) / Δt   ← 要压住整个窗口期，攻击成本天价

Uniswap V2 的 Pair 每区块自动累加 "当前价格 × 时间"，
外部合约取两次累积值的差值除以时间间隔，得到安全的均价。
```
