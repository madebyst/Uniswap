# Uniswap V2 核心接口文档

> 基于 `v2-core` 和 `v2-periphery` 合约源码，仅梳理核心接口。

---

## 架构总览

```
┌──────────────────────────────┐
│          Periphery           │
│  ┌────────────────────────┐  │
│  │ UniswapV2Router02      │──┼── 用户入口：添加/移除流动性、多跳 Swap、报价
│  └───────────┬────────────┘  │
│  ┌───────────┴────────────┐  │
│  │ UniswapV2Library       │──┼── 纯计算：pairFor / quote / getAmountOut / getAmountIn
│  └────────────────────────┘  │
└──────────────┬───────────────┘
               │ 调用
┌──────────────┴───────────────┐
│            Core              │
│  ┌────────────────────────┐  │
│  │ UniswapV2Factory       │──┼── 创建 & 查询 Pair
│  └───────────┬────────────┘  │
│  ┌───────────┴────────────┐  │
│  │ UniswapV2Pair          │──┼── AMM 核心：mint / burn / swap
│  │ (继承 ERC20 + Permit)  │  │
│  └────────────────────────┘  │
└──────────────────────────────┘
```

- **Core** — 管钱：资金池、恒定积 AMM、LP Token、预言机价格累积。
- **Periphery** — 管交互：拼装调用路径、ETH/WETH 转换、滑点保护、报价查询。

---

## 一、【Core】IUniswapV2Factory — 工厂合约

**文件：** `v2-core/contracts/interfaces/IUniswapV2Factory.sol`
**实现：** `v2-core/contracts/UniswapV2Factory.sol`

负责创建和管理所有交易对（Pair），使用 CREATE2 确定性部署，确保同一 token 对在任何链上地址可预计算。

### 接口

| 函数 | 说明 |
|------|------|
| `getPair(address tokenA, address tokenB) → address pair` | 查询 token 对对应的 Pair 地址，不存在返回 `address(0)` |
| `allPairs(uint index) → address pair` | 按索引遍历所有已创建 Pair |
| `allPairsLength() → uint` | 已创建 Pair 总数 |
| `createPair(address tokenA, address tokenB) → address pair` | 创建新交易对。自动按地址排序确定 token0/token1，CREATE2 部署，返回 Pair 地址 |
| `feeTo() → address` | 协议费接收地址，`address(0)` 表示关闭 |
| `feeToSetter() → address` | 有权修改 feeTo 的地址 |
| `setFeeTo(address)` | 设置协议费接收地址（仅 feeToSetter 可调） |
| `setFeeToSetter(address)` | 转移 feeToSetter 权限（仅当前 feeToSetter 可调） |

### 事件

**PairCreated**
```solidity
event PairCreated(address indexed token0, address indexed token1, address pair, uint);
```
- `token0`：排序后地址较小的 token
- `token1`：排序后地址较大的 token
- `pair`：新创建 Pair 地址
- `uint`：allPairs 数组长度（即该 Pair 的序号）

### 实现要点

- 双向映射 `getPair[token0][token1]` 和 `getPair[token1][token0]` 存放同一地址，单向查重即可。
- CREATE2 的 salt = `keccak256(abi.encodePacked(token0, token1))`，地址可离线计算（见 [UniswapV2Library.pairFor](#四uniswapv2library--核心计算库)）。
- 部署后立即调 `pair.initialize(token0, token1)` 完成初始化。

---

## 二、【Core】IUniswapV2Pair — 交易对合约

**文件：** `v2-core/contracts/interfaces/IUniswapV2Pair.sol`
**实现：** `v2-core/contracts/UniswapV2Pair.sol`

AMM 的核心。每个 Pair 既是 `token0/token1` 的流动性池，也是 LP Token 的 ERC20 合约（继承 `UniswapV2ERC20`，包含 EIP-2612 permit）。

### 2.1 ERC20 方法（LP Token）

| 函数 | 说明 |
|------|------|
| `name() → "Uniswap V2"` | 所有 LP Token 统一名称 |
| `symbol() → "UNI-V2"` | 所有 LP Token 统一符号 |
| `decimals() → 18` | 固定 18 位精度 |
| `totalSupply() → uint` | LP Token 总供应量 |
| `balanceOf(address) → uint` | 地址持有的 LP Token 数量 |
| `allowance(address owner, address spender) → uint` | 授权额度 |
| `approve(address spender, uint value) → bool` | 授权 spender 转移 LP Token |
| `transfer(address to, uint value) → bool` | 转账 LP Token |
| `transferFrom(address from, address to, uint value) → bool` | 授权转账。特殊设计：若 allowance 为 `uint(-1)`，永不扣减 |

### 2.2 EIP-2612 Permit（Gas-free 授权）

用户链下签名，第三方（Router）在交易内完成 "验签 + transferFrom"，省去单独 approve 的 Gas。

| 函数 | 说明 |
|------|------|
| `DOMAIN_SEPARATOR() → bytes32` | EIP-712 域分隔符（链上构造，防跨链/跨合约重放） |
| `PERMIT_TYPEHASH() → bytes32` | Permit 类型哈希常量 |
| `nonces(address owner) → uint` | 防重放 nonce，每次 permit 成功后自增 |
| `permit(owner, spender, value, deadline, v, r, s)` | 验证链下 EIP-712 签名并写入 allowance。要求 deadline 未过期、ecrecover 地址 = owner |

**签名流程：**
```
1. 用户链下签名 (owner, spender, value, nonce, deadline) → (v, r, s)
2. 第三方调用 permit(…, v, r, s) → 写入 allowance
3. 同笔交易内 Router 直��� transferFrom → 完成操作
```

### 2.3 Pair 元数据（只读）

| 函数 | 说明 |
|------|------|
| `factory() → address` | 所属 Factory |
| `token0() → address` | 排序后地址较小的 token |
| `token1() → address` | 排序后地址较大的 token |
| `getReserves() → (uint112 reserve0, uint112 reserve1, uint32 blockTimestampLast)` | 当前储备量 + 最后更新区块时间戳 |
| `price0CumulativeLast() → uint` | token0 的累计价格（TWAP 预言机数据源） |
| `price1CumulativeLast() → uint` | token1 的累计价格（TWAP 预言机数据源） |
| `kLast() → uint` | 最近一次流动性事件后 `reserve0 * reserve1` 的值（协议费计算用） |
| `MINIMUM_LIQUIDITY() → 1000` | 常量，首笔 mint 永久锁定 1000 wei 防通胀攻击 |

### 2.4 核心操作（写）

| 函数 | 说明 |
|------|------|
| `mint(address to) → uint liquidity` | 铸造 LP Token。调用前需先转入 token0 和 token1，铸造量按池比例计算 |
| `burn(address to) → (uint amount0, uint amount1)` | 销毁 LP Token，按比例取回池中 token0 和 token1 |
| `swap(uint amount0Out, uint amount1Out, address to, bytes data)` | 代币兑换。data 非空时触发 Flash Swap 回调。受重入锁保护 |

### 2.5 核心公式

**恒定积：** `x * y = k`

**Swap 输出计算（0.3% 手续费）：**
```
amountInWithFee = amountIn * 997
amountOut = amountInWithFee * reserveOut / (reserveIn * 1000 + amountInWithFee)
```

**Swap K 值校验：** 交易后必须满足：
```
(balance0 * 1000 - amount0In * 3) * (balance1 * 1000 - amount1In * 3) >= reserve0 * reserve1 * 1000²
```
即 0.3% 手续费留在池中作为 LP 收益。

**首笔流动性铸造：**
```
liquidity = √(amount0 * amount1) - 1000
```
1000 wei 铸给 `address(0)` 永久锁定，防首笔 LP 操纵价格。

**后续流动性铸造：**
```
liquidity = min(amount0 * totalSupply / reserve0, amount1 * totalSupply / reserve1)
```
取较小值确保不稀释现有 LP。

**流动性销毁（取回资产）：**
```
amount0 = liquidity * balance0 / totalSupply
amount1 = liquidity * balance1 / totalSupply
```

**协议费：** `√K` 增长的 1/6 铸造给 `feeTo`（≈ 交易量的 0.05%）。
```
numerator = totalSupply * (√K_new - √K_last)
denominator = √K_new * 5 + √K_last
liquidity = numerator / denominator
```
在每次 `mint` / `burn` 时自动执行。

### 2.6 事件

| 事件 | 参数 | 触发时机 |
|------|------|----------|
| `Mint` | `sender, amount0, amount1` | 铸造 LP Token |
| `Burn` | `sender, amount0, amount1, to` | 销毁 LP Token |
| `Swap` | `sender, amount0In, amount1In, amount0Out, amount1Out, to` | 代币兑换 |
| `Sync` | `reserve0, reserve1` | 每次储备更新（mint/burn/swap/sync 后） |

### 2.7 安全机制

- **重入锁** (`lock`)：`mint`/`burn`/`swap` 受互斥锁保护，防止重入攻击
- **CREATE2 部署**：Pair 地址可预计算，防伪造
- **K 值校验**：swap 后必须满足恒定积不等式
- **Flash Swap**：乐观转账 → 回调 → 余额校验，支持闪贷但不可偷取
- **价格累积**：`_update` 每区块首次调用更新累计价格，仅记录在 `reserve` 非零的时间跨度内

---

## 三、【Periphery】IUniswapV2Router02 — 路由合约

**文件：** `v2-periphery/contracts/interfaces/IUniswapV2Router02.sol`（继承 `IUniswapV2Router01`）
**实现：** `v2-periphery/contracts/UniswapV2Router02.sol`

面向用户的入口合约，处理路径拼装、滑点保护、ETH/WETH 自动转换。所有方法均含 `deadline` 参数防交易延迟。

### 3.1 基础信息

| 函数 | 说明 |
|------|------|
| `factory() → address` | 关联的 Factory |
| `WETH() → address` | 关联的 WETH 合约地址 |

### 3.2 添加流动性

| 函数 | 说明 |
|------|------|
| `addLiquidity(tokenA, tokenB, amountADesired, amountBDesired, amountAMin, amountBMin, to, deadline) → (amountA, amountB, liquidity)` | ERC20/ERC20。若 Pair 不存在则自动创建；按池比例算最优投入量 |
| `addLiquidityETH(token, amountTokenDesired, amountTokenMin, amountETHMin, to, deadline) → (amountToken, amountETH, liquidity)` | ETH/ERC20，ETH 随交易 `payable` 发送，多余 ETH 自动退还 |

### 3.3 移除流动性

| 函数 | 说明 |
|------|------|
| `removeLiquidity(tokenA, tokenB, liquidity, amountAMin, amountBMin, to, deadline) → (amountA, amountB)` | 销毁 LP、取回两种 token |
| `removeLiquidityETH(token, liquidity, amountTokenMin, amountETHMin, to, deadline) → (amountToken, amountETH)` | 销毁 LP，WETH 自动 unwrap 为 ETH 发送 |
| `removeLiquidityWithPermit(…, approveMax, v, r, s) → (amountA, amountB)` | 同上 + 使用 Permit 签名免 approve |
| `removeLiquidityETHWithPermit(…, approveMax, v, r, s) → (amountToken, amountETH)` | ETH 版 + Permit |

### 3.4 Swap — 精确输入（你知道花多少）

| 函数 | 说明 |
|------|------|
| `swapExactTokensForTokens(amountIn, amountOutMin, path[], to, deadline) → amounts[]` | ERC20 → ERC20 |
| `swapExactETHForTokens(amountOutMin, path[], to, deadline) → amounts[]` | `payable`，ETH → ERC20 |
| `swapExactTokensForETH(amountIn, amountOutMin, path[], to, deadline) → amounts[]` | ERC20 → ETH |

### 3.5 Swap — 精确输出（你知道要多少）

| 函数 | 说明 |
|------|------|
| `swapTokensForExactTokens(amountOut, amountInMax, path[], to, deadline) → amounts[]` | ERC20 → ERC20 |
| `swapTokensForExactETH(amountOut, amountInMax, path[], to, deadline) → amounts[]` | ERC20 → ETH |
| `swapETHForExactTokens(amountOut, path[], to, deadline) → amounts[]` | `payable`，ETH → ERC20，多余 ETH 退还 |

### 3.6 Swap — 支持 Fee-on-Transfer 代币（Router02 新增）

转账即扣费的代币，实际到账数量 < 转账数量。这些方法不预计算 `amounts[]`，而是以 `balanceAfter - balanceBefore` 校验。

| 函数 | 说明 |
|------|------|
| `swapExactTokensForTokensSupportingFeeOnTransferTokens` | ERC20 → ERC20 |
| `swapExactETHForTokensSupportingFeeOnTransferTokens` | `payable`，ETH → ERC20 |
| `swapExactTokensForETHSupportingFeeOnTransferTokens` | ERC20 → ETH |
| `removeLiquidityETHSupportingFeeOnTransferTokens` | 移除流动性 |
| `removeLiquidityETHWithPermitSupportingFeeOnTransferTokens` | 移除 + Permit |

### 3.7 价格查询

| 函数 | 说明 |
|------|------|
| `quote(amountA, reserveA, reserveB) → amountB` | 按比例折算，`amountB = amountA * reserveB / reserveA` |
| `getAmountOut(amountIn, reserveIn, reserveOut) → amountOut` | 输入确定，查询输出，单跳输出（含 0.3% 手续费） |
| `getAmountIn(amountOut, reserveIn, reserveOut) → amountIn` | 输出确定，查询输入，单跳所需输入 |
| `getAmountsOut(amountIn, path[]) → amounts[]` | 多跳路径正向计算 |
| `getAmountsIn(amountOut, path[]) → amounts[]` | 多跳路径反向计算 |

### 3.8 实现要点

- `deadline` 修饰符：所有操作必须 `deadline >= block.timestamp`
- `_addLiquidity`：Pair 不存在则自动创建；按 `quote` 算最优配比
- `_swap` 多跳执行：`path[i] → path[i+1]`，前 n-1 跳的 `to` 指向下一跳 Pair，最后一跳发给最终接收方
- ETH ↔ WETH 自动转换：涉及 ETH 的方法自动做 `deposit` / `withdraw`
- `receive()` 仅接受来自 WETH 的 ETH

---

## 四、【Periphery】UniswapV2Library — 核心计算库

**文件：** `v2-periphery/contracts/libraries/UniswapV2Library.sol`

纯 Solidity library，Router 和其他合约复用其中的计算。无状态，所有方法为 `internal pure/view`。

### 4.1 Pair 地址与排序

| 函数 | 说明 |
|------|------|
| `sortTokens(tokenA, tokenB) → (token0, token1)` | 按地址排序，`token0 < token1` |
| `pairFor(factory, tokenA, tokenB) → address pair` | 离线计算 Pair 的 CREATE2 地址 |
| `getReserves(factory, tokenA, tokenB) → (reserveA, reserveB)` | 查询储备并按 token 顺序返回 |

**pairFor 公式：**
```
pair = address(uint(keccak256(abi.encodePacked(
    hex'ff',
    factory,
    keccak256(abi.encodePacked(token0, token1)),
    hex'96e8ac4277198ff8b6f785478aa9a39f403cb768dd02cbee326c3e7da348845f' // init code hash
))))
```

### 4.2 价格 / 金额计算

| 函数 | 公式 | 说明 |
|------|------|------|
| `quote(amountA, reserveA, reserveB) → amountB` | `amountA * reserveB / reserveA` | 等比例折算，用于添加流动性时算最优配比 |
| `getAmountOut(amountIn, reserveIn, reserveOut) → amountOut` | `(amountIn * 997 * reserveOut) / (reserveIn * 1000 + amountIn * 997)` | 输入确定，查询输出，含 0.3% 手续费 |
| `getAmountIn(amountOut, reserveIn, reserveOut) → amountIn` | `(reserveIn * amountOut * 1000) / ((reserveOut - amountOut) * 997) + 1` | 输出确定，查询输入 ，反向计算所需输入（+1 向上取整） |

### 4.3 多跳路径计算

| 函数 | 说明 |
|------|------|
| `getAmountsOut(factory, amountIn, path[]) → amounts[]` | `amounts[0] = amountIn`，链式调 `getAmountOut` 逐跳填入 `amounts[i+1]` |
| `getAmountsIn(factory, amountOut, path[]) → amounts[]` | `amounts[last] = amountOut`，反向链式调 `getAmountIn` 逐跳填入 `amounts[i-1]` |

---

> **源码路径：** `v2-core/contracts/` | `v2-periphery/contracts/`
>
> **参考：** [Uniswap V2 白皮书](https://docs.uniswap.org/whitepaper.pdf) | [Uniswap V2 文档](https://docs.uniswap.org/contracts/v2/overview)
