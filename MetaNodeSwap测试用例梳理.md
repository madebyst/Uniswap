# MetaNodeSwap 测试用例梳理

## 项目概述

MetaNodeSwap 是一个基于 **Uniswap V3** 架构的 DEX（去中心化交易所）项目。它实现了 V3 的核心特性：**集中流动性（Concentrated Liquidity）**、**多级手续费**、**Tick 价格系统** 和 **NFT 头寸管理**。

---

## 体系架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户层                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  SwapRouter  │  │PositionMgr   │  │  TestLP      │              │
│  │  (交易路由)   │  │(头寸管理+NFT) │  │  (测试LP)    │              │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘              │
│         │                 │                 │                       │
│         └─────────────────┼─────────────────┘                       │
│                           ▼                                         │
│  ┌──────────────────────────────────────────┐                      │
│  │              PoolManager                  │                      │
│  │  (创建/管理池子，继承 Factory)              │                      │
│  └──────────────────┬───────────────────────┘                      │
│                     ▼                                               │
│  ┌──────────────────────────────────────────┐                      │
│  │              Factory                      │                      │
│  │  (CREATE2 创建 Pool，管理交易对映射)        │                      │
│  └──────────────────┬───────────────────────┘                      │
│                     ▼                                               │
│  ┌──────────────────────────────────────────┐                      │
│  │              Pool                         │                      │
│  │  (核心：swap / mint / burn / collect)      │                      │
│  └──────────────────────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 合约关系

| 合约 | 职责 | 继承/依赖 |
|------|------|-----------|
| `Factory` | 用 CREATE2 创建 Pool，管理 token0/token1 → Pool[] 映射 | 独立 |
| `PoolManager` | 继承 Factory，提供批量创建+初始化、查询所有 Pool/Pair | 继承 `Factory` |
| `Pool` | 核心逻辑：swap（交易）、mint（添加流动性）、burn（移除流动性）、collect（提取代币） | 独立 |
| `PositionManager` | 以 ERC721 NFT 管理 LP 头寸，封装 mint/burn/collect | 继承 `ERC721` |
| `SwapRouter` | 交易路由，支持 exactInput（指定输入）/ exactOutput（指定输出）/ 报价 | 独立 |

### 回调机制（Callback Pattern）

MetaNodeSwap 遵循 Uniswap V3 的回调模式：

- **Pool.mint()** → 回调调用者的 `mintCallback()`，由调用者在回调中转账 token 给 Pool
- **Pool.swap()** → 回调调用者的 `swapCallback()`，由调用者在回调中转账 token 给 Pool
- 报价（Quote）：利用回调中 `payer == address(0)` 触发 revert，返回计算出的 amount0/amount1

### 测试辅助合约

| 合约 | 用途 |
|------|------|
| `TestToken` | 标准 ERC20 测试代币，任意 mint |
| `TestLP` | 测试 LP，实现 `IMintCallback`，用于直接向 Pool 添加/移除流动性 |
| `TestSwap` | 测试交易者，实现 `ISwapCallback`，用于直接调用 Pool.swap() |

---

## 一、Factory 测试 (`Factory.ts`)

**测试合约**: `Factory.sol`

### 核心功能
- 用 CREATE2 基于 (token0, token1, tickLower, tickUpper, fee) 的 hash 作为 salt 创建 Pool
- 管理 `pools[token0][token1][]` 数组映射（同一对代币可有多个不同 tick/fee 的池子）
- 自动排序 token（`tokenA < tokenB` 则 token0=tokenA, token1=tokenB）

### 测试用例 1: `createPool`

**目的**: 验证正常创建池子

**流程**:
1. 部署 Factory 合约
2. 传入 `(tokenA, tokenB, tickLower=1, tickUpper=100000, fee=3000)` 调用 `createPool`
3. 验证：
   - `PoolCreated` 事件被触发（1条）
   - 事件中 `pool` 地址格式正确（0x...40位十六进制）
   - 事件中 `token0` 是较小的地址（自动排序生效）
   - tick 和 fee 参数正确传递
4. 再用 `simulate.createPool` 模拟调用，验证返回地址与事件中地址一致

**关键验证点**:
- ✅ CREATE2 地址可预测（事件地址 = simulate 返回地址）
- ✅ token 自动排序（`token0 < token1`）
- ✅ 事件参数完整性

### 测试用例 2: `createPool with same token`

**目的**: 验证相同代币地址的防护

**流程**:
1. 用两个相同地址调用 `createPool`
2. 验证 revert，错误信息为 `"IDENTICAL_ADDRESSES"`
3. 用两个相同地址调用 `getPool`，同样验证 revert

**关键验证点**:
- ✅ 防止创建 tokenA == tokenB 的无效池子

---

## 二、Pool 测试 (`Pool.ts`)

**测试合约**: `Pool.sol`

### Fixture 初始化

部署了完整的测试环境：
- 部署 `Factory` → 创建 Pool（价格范围 [1, 40000]，初始价格 10000 token1/token0，费率 0.3%）
- 部署两个 `TestToken`
- 部署 `TestLP`（流动性提供者）

### 测试用例 1: `pool info`

**目的**: 验证 Pool 初始化后的状态

**验证点**:
- ✅ `token0`, `token1`, `tickLower`, `tickUpper`, `fee`, `sqrtPriceX96` 均与初始化参数一致

### 测试用例 2: `mint and burn and collect`

**目的**: 验证完整的流动性生命周期（这是最核心的测试之一）

**流程**:
1. **初始化**: testLP 获得各 1000 个 token0 和 token1
2. **首次 Mint**: testLP mint 20,000,000 份流动性
   - 验证池子余额 = testLP 减少的 token 数量
   - 验证 `positions[testLP]` = `[20000000, 0, 0, 0, 0]`
   - 验证 `liquidity` = 20000000
3. **追加 Mint**: testLP 再 mint 50,000 份
   - 验证 `liquidity` = 20050000
4. **Burn**: testLP burn 10,000 份
   - 验证 `liquidity` = 20040000
5. **多 LP**: 创建 testLP2，mint 3,000 份
   - 验证 `liquidity` = 20043000
   - 验证池子中 token0 余额 = 两个 LP 减少的 token0 之和
6. **全部 Burn**: testLP burn 剩余 20,040,000 份
   - 验证 `liquidity` = 3000（只剩 testLP2 的）
   - ⚠️ **关键**: burn 只是将流动性返还为待提取代币，不会立即把 token 转回 LP
7. **Collect**: testLP 调用 collect 提取所有代币
   - 验证 testLP 余额恢复到接近初始值（差额 < 10，因取整误差）

**关键验证点**:
- ✅ mint → 流动性增加，池子收到 token
- ✅ burn → 流动性减少，但 token 还在池子中
- ✅ collect → token 才真正回到 LP 手中
- ✅ 多 LP 并存，流动性独立管理
- ✅ 取整误差可接受（< 10 wei）

### 测试用例 3: `swap`

**目的**: 验证完整的交易流程和手续费分配

**流程**:
1. **注入深度流动性**: testLP mint 1,000,000,000,000,000,000,000,000,000 份（极大值，确保交易滑点小）
2. **交易执行**: TestSwap 用 100 个 token0 换 token1
   - `simulate` 预估：消耗 100 token0，预期获得 ≈996,990,060,009,101,709,255,958 token1（约 100×10000，减手续费）
   - 实际执行后验证：
     - `costToken0` = 100（恰好消耗 100 个）
     - `receivedToken1` = 996,990,060,009,101,709,255,958
     - 新价格 `sqrtPriceX96` = 79,227,372,617,359,342,520,899,016,972,81（价格下跌）
     - 旧价格 - 新价格 = 78,989,690,499,507,264,493,336,319
     - ✅ `liquidity` 不变（交易不改变流动性总量）
3. **LP 提取收益**: LP burn 全部流动性后 collect
   - 验证 token0 余额 > 初始值（因为收到了交易手续费 + 交易换入的 token0）
   - 最终余额: 100,000,000,099,999,999,999,999,999,998（比初始多了约 99,999,999,999,999,999,998）

**关键验证点**:
- ✅ `simulate` 可预估 swap 结果
- ✅ 实际 swap 与预估一致
- ✅ 价格随交易变动（卖出 token0 → token0 价格下跌）
- ✅ LP 获得手续费收益（最终余额 > 初始 + 未提取）
- ✅ 流动性总量不变

---

## 三、PoolManager 测试 (`PoolManager.ts`)

**测试合约**: `PoolManager.sol`（继承 Factory）

### 核心功能
- `createAndInitializePoolIfNecessary`: 一站式创建+初始化池子，相同参数的调用会合并（幂等）
- `getPairs`: 返回所有交易对
- `getAllPools`: 返回所有池子的完整信息

### 测试用例 1: `getPairs & getAllPools`

**目的**: 验证池子创建、去重、查询功能

**流程**:
1. 创建 tokenA-tokenB 池子（fee=3000, 价格范围[1, 10000]，初始化价格 100 token1/token0）
2. 🔑 **重复创建**：用相同参数再调用一次 → 应被合并（不创建新池子）
3. 创建 tokenC-tokenD 池子（fee=2000, 价格范围[100, 5000]，初始化价格 200）
4. 验证：
   - `getPairs()` 返回 2 个交易对
   - `getAllPools()` 返回 2 个池子（不是 3 个，重复的已合并）
   - 池子参数（token0, token1, sqrtPriceX96）正确

**关键验证点**:
- ✅ 幂等性：相同参数重复调用不会创建重复池子
- ✅ 多交易对并存
- ✅ 查询接口正确返回所有数据

### 测试用例 2: `require token0 < token1`

**目的**: 验证 token 顺序必须满足排序要求

**流程**:
- 传入 `token0 = tokenB`（较大地址）, `token1 = tokenA`（较小地址）
- 验证 revert

**关键验证点**:
- ✅ `createAndInitializePoolIfNecessary` 强制要求 `token0 < token1`

---

## 四、PositionManager 测试 (`PositionManager.ts`)

**测试合约**: `PositionManager.sol`（继承 ERC721）

### 核心功能
- 以 ERC721 NFT 代表 LP 头寸
- 通过回调机制给 Pool 转账
- 管理多 Position 的生命周期

### Fixture 初始化
- 部署 PoolManager + Pool（价格范围[1, 40000]，初始化价格 10000，费率 0.3%）
- 部署 PositionManager（传入 PoolManager 地址）
- 部署两个 TestToken

### 测试用例 1: `mint && burn && collect`

**目的**: 验证 PositionManager 的完整 LP 生命周期

**流程**:
1. sender 获得各 1000 token0/token1
2. sender approve PositionManager 操作其代币
3. **Mint**: 调用 `manager.mint()`，desired 各 1000 token
   - 验证 sender 余额减少：`token0 = 999,949,496,579,641,839,195`（消耗约 50,503,420,358,160,805 token0）
   - 验证池子收到 token：`pool token0 = 50,503,420,358,160,805`
   - ✅ sender 收到 NFT（tokenId=1），`ownerOf(1) = sender`
4. **Burn**: `manager.burn(1)`
5. **Collect**: `manager.collect(1, sender)`
   - 验证 sender 余额恢复：`token0 = 999,999,999,999,999,999,999`（接近 1000，差额 < 1）

**关键验证点**:
- ✅ Mint 成功：token 从 sender 转到 pool，sender 获得 NFT
- ✅ Burn + Collect：NFT 销毁，token 返还（取整误差极小）
- ✅ ERC721 权限控制正常工作

### 测试用例 2: `collect with fee`

**目的**: 验证 LP 通过 PositionManager 获得交易手续费

**流程**:
1. sender mint 大量流动性（约 99,999,000,000 × 10^18，分两次，NFT #1 和 #2）
2. TestSwap 用 100 token0 换 token1（产生手续费）
3. Burn NFT #1 和 #2
4. Collect NFT #1 → sender 余额 > 初始（多了手续费和交易换入的 token）
5. Collect NFT #2 → sender 余额继续增加

**关键数据**:
- 初始 token0: 100,000,000,000 × 10^18
- Mint 后剩余: 99,994,949,657,964,183,974,228,499
- Collect #1 后: 100,000,000,099,949,495,579,641,839,194（多了约 99,949,495,579,641,839,194）
- Collect #2 后: 100,000,000,099,999,999,999,999,999,997（≈ 初始 + 100 × 10^18 手续费）

**关键验证点**:
- ✅ 多 Position 独立管理
- ✅ 手续费按流动性比例分配
- ✅ Collect 累计提取正确

---

## 五、SwapRouter 测试 (`SwapRouter.ts`)

**测试合约**: `SwapRouter.sol`

### 核心功能
- 交易路由：exactInput（精确输入）、exactOutput（精确输出）
- 报价：quoteExactInput、quoteExactOutput（利用 revert 返回结果）
- 多池子路径交易（indexPath 数组）

### Fixture 初始化
- 部署两个 TestToken
- 部署 PoolManager，创建两个池子：相同 token0/token1，但费率不同（3000 和 10000）
- 两个池子各注入 50,000 × 10^18 流动性
- 部署 SwapRouter（传入 PoolManager 地址）

### 测试用例 1: `exactInput`

**目的**: 验证「指定输入数量」的交易

**流程**:
1. sender 获得 token0，approve SwapRouter
2. 调用 `exactInput`：输入 10 token0，期望最少获得 0 token1（不设滑点保护），路径 `[0, 1]`（经过两个费率池子）
3. 验证获得 token1 = 97,750,848,089,103,280,585,132（约 97,750 token1）

**关键验证点**:
- ✅ 按 indexPath 路径执行多池子交易
- ✅ 返回正确的 tokenOut 数量

### 测试用例 2: `exactOutput`

**目的**: 验证「指定输出数量」的交易

**流程**:
1. sender 获得 token0，approve SwapRouter
2. 调用 `exactOutput`：期望获得 10 token1，最多支付 10 token0
3. 验证实际支付 ≈ 1,003,011,033,103,311 token0（约 0.001003 token0）
4. 获得的 token1 = 10,000,000,000,000,000,000（恰好 10 个）

**关键验证点**:
- ✅ exactOutput 精确控制输出数量
- ✅ 实际输入 < amountInMaximum（滑点保护生效）

### 测试用例 3: `quoteExactInput`

**目的**: 验证报价功能（不实际交易）

**流程**:
1. 调用 `simulate.quoteExactInput`：查询用 10 token0 能换多少 token1
2. 验证返回 = 97,750,848,089,103,280,585,132（与 exactInput 一致）

**关键验证点**:
- ✅ 报价与实际交易结果一致
- ✅ 报价通过 revert 机制实现，不消耗 token

### 测试用例 4: `quoteExactOutput`

**目的**: 验证反向报价

**流程**:
1. 调用 `simulate.quoteExactOutput`：查询获得 10,000 token1 需要多少 token0
2. 验证返回 ≈ 1,005,019,065,211,667,067（约 1.005 token0，包含了手续费）

**关键验证点**:
- ✅ 反向报价计算正确
- ✅ 手续费在报价中体现

---

## 测试覆盖度总结

| 模块 | 测试用例 | 覆盖内容 |
|------|---------|---------|
| **Factory** | 2 个 | Pool 创建、地址排序、相同 token 防护、CREATE2 地址可预测性 |
| **Pool** | 3 个 | 池子信息、mint→burn→collect 全生命周期、swap 交易+手续费 |
| **PoolManager** | 2 个 | 池子创建+初始化、幂等去重、多交易对查询、token 排序校验 |
| **PositionManager** | 2 个 | NFT 头寸 mint/burn/collect、手续费分配、多 Position 管理 |
| **SwapRouter** | 4 个 | exactInput、exactOutput、quoteExactInput、quoteExactOutput、多池子路径 |
| **合计** | **13 个** | 核心流程全覆盖 |

## 尚未覆盖的测试场景（建议）

1. **边界条件**:
   - 价格为 0 的极端情况
   - 流动性为 0 时的 swap
   - 超出 tick 范围的 swap

2. **安全测试**:
   - 重入攻击防护
   - 未授权 burn/collect
   - 过期交易（deadline 检查）

3. **精度测试**:
   - 极小金额交易
   - 极大金额交易的溢出保护
   - 多次 swap 后手续费累积精度
