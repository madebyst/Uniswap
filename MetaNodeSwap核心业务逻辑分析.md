# MetaNodeSwap 核心业务逻辑分析

## 目录

1. [项目概览：简化版 Uniswap V3](#1-项目概览简化版-uniswap-v3)
2. [合约架构与调用关系](#2-合约架构与调用关系)
3. [核心业务流程](#3-核心业务流程)
   - [3.1 创建池子](#31-创建池子)
   - [3.2 添加流动性（Mint）](#32-添加流动性mint)
   - [3.3 交易（Swap）](#33-交易swap)
   - [3.4 移除流动性（Burn）](#34-移除流动性burn)
   - [3.5 提取代币（Collect）](#35-提取代币collect)
   - [3.6 查询报价（Quote）](#36-查询报价quote)
4. [核心数学公式](#4-核心数学公式)
5. [与 Uniswap V2 / V3 的对比](#5-与-uniswap-v2--v3-的对比)
6. [简化版 V3 的设计思路](#6-简化版-v3-的设计思路)
7. [费率池子详解](#7-费率池子详解)

---

## 1. 项目概览：简化版 Uniswap V3

MetaNodeSwap 是一个**简化版的 Uniswap V3 DEX**，保留了 V3 的核心创新（集中流动性、多费率池子、范围订单），但通过一个关键简化大幅降低了复杂度。

### 核心文件清单

```
contracts/MetaNodeSwap/
├── Factory.sol              # 池子工厂（CREATE2 创建池子，去重）
├── Pool.sol                 # 核心 AMM 池子（swap/mint/burn/collect）
├── PoolManager.sol          # 池子管理器（创建 + 初始化 + 枚举）
├── PositionManager.sol      # 仓位管理（ERC-721 NFT）
├── SwapRouter.sol           # 交易路由（exactInput/exactOutput/quote）
├── interfaces/
│   ├── IFactory.sol
│   ├── IPool.sol
│   ├── IPoolManager.sol
│   ├── IPositionManager.sol
│   └── ISwapRouter.sol
├── libraries/
│   ├── TickMath.sol         # tick ↔ sqrtPrice 转换
│   ├── SqrtPriceMath.sol    # √P 相关的数量计算
│   ├── SwapMath.sol         # 单步 swap 计算
│   ├── LiquidityAmounts.sol # 流动性 ↔ token 数量互转
│   ├── LiquidityMath.sol    # 安全的流动性加减
│   ├── FullMath.sol         # 512-bit 乘法除
│   ├── FixedPoint96.sol     # Q64.96 常量
│   └── FixedPoint128.sol    # Q128.128 常量
└── test-contracts/          # 测试辅助合约
```

---

## 2. 合约架构与调用关系

```
用户
 │
 ├─(1)─► PositionManager ──(2)──► PoolManager.getPool()
 │         │                        │
 │         │ mintCallback()          │
 │         ▼                        ▼
 │       Pool.mint()              Pool 地址
 │       Pool.burn()
 │       Pool.collect()
 │
 ├─(3)─► SwapRouter ──(4)──► PoolManager.getPool()
 │         │                      │
 │         │ swapCallback()        ▼
 │         ▼                    Pool 地址
 │       Pool.swap()
 │
 └─(5)─► PoolManager ──► Factory.createPool() ──► new Pool()
           │
           └─► Pool.initialize()
```

**继承关系**：
```
IFactory ←── Factory ←── PoolManager ←── IPoolManager
                              ↑
               PositionManager 引用
               SwapRouter 引用
```

---

## 3. 核心业务流程

### 3.1 创建池子

**入口**：`PoolManager.createAndInitializePoolIfNecessary(params)`

```
用户调用
  │
  ▼
PoolManager.createAndInitializePoolIfNecessary(params)
  │
  ├─ ① require(token0 < token1)   // 校验 token 排序
  │
  ├─ ② Factory.createPool(token0, token1, tickLower, tickUpper, fee)
  │     │
  │     ├─ sortToken(tokenA, tokenB) → (token0, token1)
  │     │
  │     ├─ 遍历 pools[token0][token1]，检查是否已存在
  │     │  相同 (tickLower, tickUpper, fee) 的池子
  │     │  如果存在 → 直接返回已有地址（去重！）
  │     │
  │     ├─ 不存在 → CREATE2 创建新 Pool
  │     │    salt = keccak256(token0, token1, tickLower, tickUpper, fee)
  │     │    pool = new Pool{salt: salt}()
  │     │
  │     └─ pools[token0][token1].push(pool)   // 存入数组
  │
  ├─ ③ pool.sqrtPriceX96() == 0 ?
  │      │
  │      ├─ 是 → pool.initialize(sqrtPriceX96)  // 设置初始价格
  │      │        同时从 sqrtPriceX96 反推 tick
  │      │        校验 tick ∈ [tickLower, tickUpper)
  │      │
  │      └─ 否 → 已初始化，跳过
  │
  └─ ④ 如果是该交易对的第一个池子 → pairs.push(Pair)
```

**关键设计点**：
- **"IfNecessary"** 幂等性：同一组 (token0, token1, tickLower, tickUpper, fee) 只会创建一个池子
- CREATE2 + 确定性 salt → 池子地址可提前预测
- 构造函数不传参，通过 `Factory.parameters()` 读取（保证 initcode 一致）

### 3.2 添加流动性（Mint）

**入口**：`PositionManager.mint(MintParams)`

```
用户 approve token → PositionManager
  │
  ▼
PositionManager.mint(params)
  │
  ├─ ① poolManager.getPool(token0, token1, index) → 获取 Pool 地址
  │
  ├─ ② 读取 Pool 当前状态
  │     sqrtPriceX96 = pool.sqrtPriceX96()
  │     sqrtRatioA = getSqrtPriceAtTick(tickLower)    // 区间下限价格
  │     sqrtRatioB = getSqrtPriceAtTick(tickUpper)     // 区间上限价格
  │
  ├─ ③ LiquidityAmounts.getLiquidityForAmounts(...)
  │     根据当前价格在区间中的位置 + 用户提供的 amount0/amount1，
  │     计算出实际可提供的最大流动性 liquidity
  │
  ├─ ④ pool.mint(positionManager, liquidity, data)
  │     │
  │     ├─ Pool._modifyPosition()
  │     │   ├─ 用当前 sqrtPriceX96 计算需要多少 amount0 和 amount1
  │     │   ├─ 提取此前累积的手续费
  │     │   └─ 更新 pool.liquidity 和 position.liquidity
  │     │
  │     ├─ mintCallback(amount0, amount1, data) → PositionManager
  │     │   └─ transferFrom(payer → pool, amount0 + amount1)
  │     │
  │     └─ 余额校验 → emit Mint
  │
  ├─ ⑤ _mint(recipient, positionId) → 铸造 ERC-721 NFT
  │
  └─ ⑥ 记录 PositionInfo（包含 feeGrowth 快照，用于后续手续费计算）
```

**关键设计点**：
- 使用 `mintCallback` 模式（和 V3 一致），Pool 不直接处理 token，由上层合约转账
- 流动性计算：取 `amount0` 和 `amount1` 对应流动性的**较小值**，确保不会有一方不够
- Position 用 NFT 表示，每个 Position 都是独立的 ERC-721 token

### 3.3 交易（Swap）

**入口**：`SwapRouter.exactInput(ExactInputParams)` 或 `SwapRouter.exactOutput(ExactOutputParams)`

以 `exactInput` 为例（用户指定输入 10 个 token0，要换 token1）：

```
用户调用 SwapRouter.exactInput(params)
  │
  ├─ ① zeroForOne = tokenIn < tokenOut   // 判断方向
  │
  ├─ ② for each indexPath[i]:
  │     │
  │     ├─ poolManager.getPool(tokenIn, tokenOut, indexPath[i])
  │     │
  │     ├─ pool.swap(recipient, zeroForOne, amountIn, sqrtPriceLimitX96, data)
  │     │     │
  │     │     ├─ 价格方向校验
  │     │     │   zeroForOne → sqrtPriceX96 > sqrtPriceLimitX96（价格下降）
  │     │     │   !zeroForOne → sqrtPriceX96 < sqrtPriceLimitX96（价格上升）
  │     │     │
  │     │     ├─ SwapMath.computeSwapStep()
  │     │     │   输入：当前 √P, 目标 √P, liquidity, amountRemaining, fee
  │     │     │   输出：新 √P, amountIn, amountOut, feeAmount
  │     │     │
  │     │     │   核心逻辑：
  │     │     │   1. amountRemainingLessFee = amount * (1e6 - fee) / 1e6
  │     │     │   2. 计算把价格推到目标需要多少 token
  │     │     │   3. 如果 amountRemainingLessFee 足够 → 价格推到目标
  │     │     │   4. 如果不够 → 计算实际能推多远，价格停在中间
  │     │     │
  │     │     ├─ 更新 sqrtPriceX96 和 tick
  │     │     ├─ 累加 feeGrowthGlobal
  │     │     ├─ swapCallback → SwapRouter → transferFrom(user → pool)
  │     │     ├─ 转 token 给 recipient
  │     │     └─ emit Swap
  │     │
  │     ├─ amountIn -= (zeroForOne ? amount0 : amount1)
  │     ├─ amountOut += (zeroForOne ? -amount1 : -amount0)
  │     │
  │     └─ amountIn == 0 → 交易完成，break
  │
  ├─ ③ require(amountOut >= amountOutMinimum)   // 滑点保护
  │
  └─ ④ emit Swap, return amountOut
```

**Swap 价格移动的本质**：

```
价格 P = (L / x)²

swap 的每一步都是：改变 x（或 y），算出新的价格

公式推导（以 zeroForOne = true，即卖 token0 为例）：
  初始：x * y = L²
  用户转入 Δx 个 token0：
    新 x' = x + Δx
    新价格 √P' = L / x' = L / (L/√P + Δx)
    
  这就是 SqrtPriceMath.getNextSqrtPriceFromAmount0RoundingUp() 做的事
```

**exactOutput 的区别**：
- `amountSpecified` 传**负值**（表示指定输出）
- 计算方向相反：从目标输出反推需要多少输入
- 不会多收用户 token

### 3.4 移除流动性（Burn）

**入口**：`PositionManager.burn(positionId)`

```
用户调用 burn(positionId)
  │
  ├─ ① 权限检查：msg.sender 是 NFT owner 或被授权
  │
  ├─ ② pool.burn(liquidity)
  │     └─ _modifyPosition()  with liquidityDelta = -liquidity
  │         ├─ 计算退还的 amount0 和 amount1
  │         └─ 更新 pool 和 position 的流动性
  │
  ├─ ③ 结算手续费（PositionManager 层面）
  │     feeGrowth 差值 × position.liquidity / Q128
  │     → 累加到 position.tokensOwed
  │
  ├─ ④ position.liquidity = 0
  │
  └─ ⚠️ 注意：token 还在 Pool 中，需要再调用 collect() 才能提走
```

### 3.5 提取代币（Collect）

**入口**：`PositionManager.collect(positionId, recipient)`

```
用户调用 collect(positionId, recipient)
  │
  ├─ ① pool.collect(recipient, tokensOwed0, tokensOwed1)
  │     ├─ transfer token0 → recipient
  │     └─ transfer token1 → recipient
  │
  ├─ ② position.tokensOwed = 0
  │
  └─ ③ 如果 position.liquidity == 0 → 销毁 NFT
```

**Burn vs Collect 为什么要分开？**
- `burn` 只是标记流动性为 0，计算应得的 token
- `collect` 才真正转账
- 分开是为了安全：burn 后如果直接转账，可能因为 token 的 transfer 逻辑（如 USDT 不返回 bool）导致问题

### 3.6 查询报价（Quote）

**入口**：`SwapRouter.quoteExactInput()` / `SwapRouter.quoteExactOutput()`

```solidity
function quoteExactInput(QuoteExactInputParams) returns (uint256 amountOut) {
    // 核心思路：假装转账会失败，在 swapCallback 中 revert 带出计算结果
    return this.exactInput(
        ExactInputParams({
            recipient: address(0),  // ← 关键！地址为 0
            amountIn: params.amountIn,
            amountOutMinimum: 0,
            ...
        })
    );
}
```

当 `recipient == address(0)` 时，`swapCallback` 中的逻辑：
```solidity
if (payer == address(0)) {
    // 不真正转账，而是用 revert 把计算结果带出来
    assembly {
        mstore(ptr, amount0Delta)
        mstore(add(ptr, 0x20), amount1Delta)
        revert(ptr, 64)
    }
}
```

然后 `swapInPool` 的 `try/catch` 会捕获这个 revert，解析出 `(amount0, amount1)`。

**这是 Uniswap V3 Quoter 的经典技巧**：不消耗 gas 执行真实交易，通过 revert 返回报价结果。

---

## 4. 核心数学公式

### 4.1 价格表示

```
P = token1 / token0                         // 1 个 token0 值多少 token1
sqrtPriceX96 = √P × 2⁹⁶                    // Q64.96 定点数
tick = floor(log_{√1.0001}(√P))            // 每个 tick = 0.01% 价格变化

关键转换：
  encodeSqrtRatioX96(amount1, amount0) → sqrt(amount1/amount0) × 2⁹⁶
  getTickAtSqrtRatio(sqrtRatioX96)     → tick
  getSqrtPriceAtTick(tick)             → sqrtRatioX96
```

### 4.2 恒定乘积（集中流动性）

在区间 [tickLower, tickUpper] 内，价格 Pₐ 到 P_b：

```
x × y = L²

其中：
  x = L / √Pₐ - L / √P_b        （token0 在区间内的数量）
  y = L × (√P_b - √Pₐ)           （token1 在区间内的数量）
```

### 4.3 Swap 计算

```
输入 Δx token0 → 新价格 √P' = L / (L/√P + Δx)
输入 Δy token1 → 新价格 √P' = √P + Δy / L

手续费：
  amountInWithFee = amountIn × (1 - fee/1e6)
  feeAmount = amountIn - amountInWithFee
```

### 4.4 手续费累积

```
feeGrowthGlobal = Σ (feeAmount × 2¹²⁸ / totalLiquidity)  // 每个 swap 累加

LP 应得手续费 = (feeGrowthGlobal_current - feeGrowthGlobal_last) × position.liquidity / 2¹²⁸
```

### 4.5 流动性 ↔ Token 数量

```
当价格在区间内（Pₐ < P < P_b）：
  liquidity0 = amount0 × √P × √P_b / (√P_b - √P)
  liquidity1 = amount1 / (√P - √Pₐ)
  liquidity = min(liquidity0, liquidity1)  // 取较小值
```

---

## 5. 与 Uniswap V2 / V3 的对比

| 维度 | Uniswap V2 | Uniswap V3 | MetaNodeSwap（本项目） |
|------|-----------|-----------|----------------------|
| **价格范围** | 全范围 [0, ∞] | 任意自定义范围 | **池子级别固定范围** |
| **每对池子数** | 1 个 | 原则上无限（不同费率 × 不同范围） | 多个（不同费率 × 不同范围） |
| **流动性均匀性** | 均匀分布 | 集中分布 | 集中分布（同池所有 LP 共享范围） |
| **LP Token** | ERC-20 同质化 | ERC-721 非同质化 | ERC-721 非同质化 |
| **手续费** | 0.3% 固定 | 多档 (0.05%/0.3%/1%) | 多档（创建时指定） |
| **手续费累积** | 直接增加 k（复利） | feeGrowthGlobal 累积 | feeGrowthGlobal 累积 |
| **手续费提取** | 移除流动性时自动 | 主动 collect | 主动 collect |
| **Oracle** | 有（TWAP） | 有（TWAP） | **无** |
| **Tick 跨越** | 不适用 | 有（tick bitmap） | **无（池子即区间）** |
| **Flash Swap** | 有 | 有 | **无** |
| **多跳路由** | 支持 | 支持（bytes path） | 支持（indexPath 数组） |
| **创建方式** | CREATE2 | CREATE2 | CREATE2 |
| **报价查询** | 读合约 | Quoter（revert 技巧） | Quoter（revert 技巧） |
| **协议费** | 可选 | 可选 | **无** |

---

## 6. 简化版 V3 的设计思路

### 核心简化：池子 = 区间

这是理解整个项目的关键：

```
┌─────────────────────────────────────────────────────────┐
│                   Uniswap V3 的做法                       │
│                                                         │
│   一个 Pool 合约覆盖全价格范围 [-887272, 887272]           │
│                                                         │
│   ┌─────────────────────────────────────────────────┐   │
│   │          Pool (tick space: -887K ~ 887K)          │   │
│   │                                                  │   │
│   │   LP1: [tick 0, tick 92108]    liquidity = 100  │   │
│   │   LP2: [tick -46054, tick 46054] liquidity = 50 │   │
│   │   LP3: [tick 46054, tick 92108] liquidity = 200 │   │
│   │   LP4: [tick -887272, tick 0]  liquidity = 300  │   │
│   │                                                  │   │
│   │   → 每个 LP 自由选择自己的范围                       │   │
│   │   → Swap 时价格可能跨越多个 tick，触发 tick 状态变更  │   │
│   │   → 需要 tick bitmap 管理活跃 tick                 │   │
│   └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                 MetaNodeSwap 的做法（本项目）              │
│                                                         │
│   每个"区间 + 费率"组合是一个独立的 Pool 合约              │
│                                                         │
│   Pool A: [tick 0, tick 92108]   fee=3000               │
│   │   LP1: liquidity = 100                              │
│   │   LP2: liquidity = 200                              │
│   │   → 所有 LP 共享同样的区间                            │
│                                                         │
│   Pool B: [tick -46054, tick 46054] fee=3000            │
│   │   LP3: liquidity = 50                               │
│                                                         │
│   Pool C: [tick -887272, tick 0] fee=3000               │
│   │   LP4: liquidity = 300                              │
│                                                         │
│   → 区间是池子的 immutable 属性                          │
│   → 同一个交易对可以有 N 个池子（不同区间/费率）          │
└─────────────────────────────────────────────────────────┘
```
  
### 关键澄清：Pool 层面的"不跨" vs Router 层面的"跨"

这里很容易混淆，必须分开两个层面来看：

**Pool 层面 — 单池内价格不能越过边界：**

在 [Pool.sol](swap-contract/contracts/MetaNodeSwap/Pool.sol) 的 swap 函数中（第 336-341 行），池子的价格上限被硬编码为：

```solidity
uint160 sqrtPriceX96Lower = TickMath.getSqrtPriceAtTick(tickLower);
uint160 sqrtPriceX96Upper = TickMath.getSqrtPriceAtTick(tickUpper);
uint160 sqrtPriceX96PoolLimit = zeroForOne
    ? sqrtPriceX96Lower   // 卖 token0 → 价格跌向下限
    : sqrtPriceX96Upper;  // 卖 token1 → 价格涨向上限
```

这意味着在一个池子内 swap，价格碰到 tickLower 或 tickUpper 就停了，**不可能越界**。而真正 Uniswap V3 的一个 Pool 覆盖全范围 [-887272, 887272]，swap 过程可能穿越几十上百个 tick，每次穿越都要更新 tick 状态、激活/休眠 LP 仓位——这是 V3 最复杂的代码。

**Router 层面 — 跨池子串联实现"跨区间"：**

单池碰壁了剩下的交易怎么办？[SwapRouter.sol](swap-contract/contracts/MetaNodeSwap/SwapRouter.sol)（第 65-103 行）通过 `indexPath` 数组把多个池子串联起来：

```solidity
// 遍历每个池子
for (uint256 i = 0; i < params.indexPath.length; i++) {
    // 在 pool[i] 中执行 swap
    // ...
    amountIn -= uint256(zeroForOne ? amount0 : amount1);
    // 如果 amountIn 被吃完了，break
    if (amountIn == 0) break;
    // 否则用剩余的 amountIn 继续去 pool[i+1] 交易
}
```

**对比总结：**

```
真实 Uniswap V3：
  ┌──────────────────────────────────────────────┐
  │          一个 Pool（全 tick 范围）              │
  │                                              │
  │  swap: tick 100 → tick 200 → tick 300 → ...  │
  │        ↑ 穿越 tick 边界时触发复杂的状态变更     │
  │        ↑ 需要 tick bitmap 快速定位下一个 tick  │
  └──────────────────────────────────────────────┘

MetaNodeSwap（本项目）：
  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │  Pool A  │ → │  Pool B  │ → │  Pool C  │   ← Router 串联
  │ [0,100]  │    │[100,200] │    │[200,300] │
  │          │    │          │    │          │
  │ swap:    │    │ swap:    │    │ swap:    │
  │ 碰到 100 │    │ 碰到 200 │    │ 碰到 300 │
  │ 就停了   │    │ 就停了   │    │ 就停了   │
  └──────────┘    └──────────┘    └──────────┘
       ↑               ↑               ↑
  每个 Pool 内部 swap 绝不越界，跨区间由 Router 完成
```

所以：
- **"不能跨"** 指的是 Pool 内部的 swap 不能越过 tickLower/tickUpper 边界（代码里 `sqrtPriceX96PoolLimit` 硬限制了）
- **"能跨"** 指的是 Router 层面可以通过 indexPath 串联多个池子，第一个池子走到边界后，剩余的在第二个池子继续走
- 这里的简化本质是：**V3 用 tick 状态机在单池内实现跨区间，本项目用 Router 多池串联实现跨区间**

**收益（为什么这样简化）：**

1. **不用实现 tick 跨越逻辑** — V3 最复杂的部分就是 tick 状态管理。swap 过程中价格跨越 tick 边界时，需要更新 tick 的 feeGrowthOutside、激活/休眠 tick、更新 liquidity 等。本项目中，每个 Pool 内 swap 的价格被硬限制在 [tickLower, tickUpper) 内，永远不需要处理 tick 跨越。跨区间的需求由 Router 串联多个 Pool 实现。

2. **不用 tick bitmap** — V3 需要高效查找下一个已初始化的 tick，用了 bitmap 数据结构。本项目不需要。

3. **Position 管理简单** — V3 中一个地址可以在同一个 Pool 创建多个不同范围的 Position，管理复杂。本项目每个地址在每个池子只有一个 Position，范围就是池子的范围。

4. **手续费计算简化** — V3 的手续费需要处理 tick 区间内的 feeGrowthOutside 计算。本项目不需要。

**代价：**

1. **池子碎片化** — 同一个交易对的流动性分散在多个池子合约中。用户想做大额交易时需要在多个池子间拆分（SwapRouter 的 index path 机制就是为了解决这个）。

2. **LP 灵活性降低** — LP 不能自定义范围，只能选择已有的池子来加入。如果想做一个"价格 100-200"的范围但池子只提供了"价格 1-10000"的，就无法精确选择。

3. **Gas 成本可能更高** — 跨池子的 swap 需要在多个合约间跳转。

### 设计哲学

这是一个**教育/学习导向的简化**：保留了 V3 最核心的创新点（集中流动性、√P 定价、tick 机制），去掉了最复杂的工程实现（tick 状态机、bitmap、Oracle），让学习者能聚焦于理解核心数学和架构。

但也保留了**生产级别的要素**：CREATE2 确定性部署、callback 模式的安全转账、Quoter 的 revert 技巧、滑点保护等。

---

## 7. 费率池子详解

### 为什么同一个交易对需要多个费率池子？

不同代币对的波动性差异巨大：

| 类型 | 例子 | 推荐费率 |
|------|------|---------|
| 稳定币对 | USDC/USDT | 0.01% 或 0.05% |
| 主流币 | ETH/USDC | 0.3% |
| 山寨币 | SHIB/ETH | 1% |

**LP 的立场**：波动越大 → 无常损失风险越高 → 需要更高费率补偿

**交易者的立场**：费率越低越好

所以同一个交易对创建多个费率池子，各自吸引不同的交易量，市场自行选择最优路径。

### 本项目中的池子唯一标识

池子的唯一标识是 **五元组**：

```
(token0, token1, tickLower, tickUpper, fee)
```

这五个参数完全一样 → 就是同一个池子，不会再创建。任何一个不同 → 就是不同的池子。

对应 Factory.createPool 的去重逻辑：

```solidity
for (uint256 i = 0; i < existingPools.length; i++) {
    if (currentPool.tickLower() == tickLower &&
        currentPool.tickUpper() == tickUpper &&
        currentPool.fee() == fee) {
        return existingPools[i];  // 已存在，不创建
    }
}
```

### Swap 跨多个池子的路由

当交易量较大时，可能需要拆到多个池子。`SwapRouter.exactInput` 通过 `indexPath` 参数指定：

```
用户要卖 token0 换 token1：
  indexPath = [0, 1]  → 先在 index=0 的池子交易，剩下的在 index=1 的池子交易

例如：
  Pool[0]: token0/token1, fee=500  (0.05% 低费率，但流动性少)
  Pool[1]: token0/token1, fee=3000 (0.3% 高费率，但流动性深)

  策略：先从便宜池子走，走的动就走，走不动的部分再去贵的池子
```

这和你之前问的"路径 [0, 1]（经过两个费率池子）"完全吻合 — 不是两个 token，而是**同一个交易对的两个不同费率池子**。

---

## 附录 A：合约继承和引用关系图

```
                    ┌─────────────┐
                    │  IFactory   │
                    └──────┬──────┘
                           │ implements
                    ┌──────▼──────┐
                    │   Factory   │
                    │             │
                    │ createPool()│
                    │ getPool()   │
                    │ pools[][]   │
                    └──────┬──────┘
                           │ extends
              ┌────────────┼────────────┐
              │            │            │
    ┌─────────▼──────┐  ┌─▼──────────┐ │
    │  IPoolManager  │  │ PoolManager │ │
    └─────────┬──────┘  │             │ │
              │          │ createAnd-  │ │
              │          │ Initialize  │ │
              │          │ PoolIf-     │ │
              │          │ Necessary() │ │
              │          └──────┬──────┘ │
              │                 │        │
              │    reference    │        │
    ┌─────────▼──────┐         │        │
    │ PositionManager│◄────────┘        │
    │ (ERC-721)      │                  │
    │ mint()         │         reference│
    │ burn()         │                  │
    │ collect()      │    ┌─────────────▼──┐
    └────────────────┘    │   SwapRouter   │
                          │ exactInput()   │
                          │ exactOutput()  │
                          │ quoteExact*()  │
                          └────────────────┘

    ┌─────────────────────────────────────────┐
    │               Pool (每个区间一个)         │
    │                                         │
    │ immutable: factory, token0, token1,     │
    │            fee, tickLower, tickUpper     │
    │                                         │
    │ mutable: sqrtPriceX96, tick, liquidity, │
    │          feeGrowthGlobal0/1X128         │
    │                                         │
    │ positions[address]: Position            │
    │                                         │
    │ mint() / burn() / collect() / swap()    │
    └─────────────────────────────────────────┘
```

## 附录 B：Pool 合约完整状态变量

| 变量 | 类型 | 可变 | 说明 |
|------|------|------|------|
| `factory` | `address` | ❌ immutable | 工厂地址 |
| `token0` | `address` | ❌ immutable | Token0 地址（较小的） |
| `token1` | `address` | ❌ immutable | Token1 地址（较大的） |
| `fee` | `uint24` | ❌ immutable | 费率（如 3000 = 0.3%） |
| `tickLower` | `int24` | ❌ immutable | 价格区间下限 |
| `tickUpper` | `int24` | ❌ immutable | 价格区间上限 |
| `sqrtPriceX96` | `uint160` | ✅ | 当前 √P × 2⁹⁶ |
| `tick` | `int24` | ✅ | 当前 tick（从 √P 反推） |
| `liquidity` | `uint128` | ✅ | 当前活跃总流动性 |
| `feeGrowthGlobal0X128` | `uint256` | ✅ | Token0 手续费累积 |
| `feeGrowthGlobal1X128` | `uint256` | ✅ | Token1 手续费累积 |
| `positions[addr]` | `Position` | ✅ | 每个地址的仓位 |