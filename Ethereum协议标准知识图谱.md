# Ethereum 协议标准知识图谱

> 同一份标准，在不同协议里扮不同角色。这份图谱先讲清 EIP/ERC 的关系，再用"场景 → 标准栈"矩阵给你一张全景图，最后逐个拆解每个标准解决什么问题、谁在用、怎么用。

---

## 目录

0. [先搞懂：EIP 和 ERC 是什么关系](#0-先搞懂eip-和-erc-是什么关系)
1. [场景-标准矩阵（知识图谱核心）](#1-场景-标准矩阵知识图谱核心)
2. [Token 标准](#2-token-标准)
   - [ERC-20：同质化代币](#erc-20同质化代币)
   - [ERC-721：非同质化代币（NFT）](#erc-721非同质化代币nft)
   - [ERC-1155：多代币标准](#erc-1155多代币标准)
3. [授权与签名](#3-授权与签名)
   - [ERC-2612：Permit（免 approve 转账）](#erc-2612permit免-approve-转账)
   - [EIP-712：结构化数据签名](#eip-712结构化数据签名)
   - [ERC-1271：合约签名验证](#erc-1271合约签名验证)
4. [扩展标准](#4-扩展标准)
   - [ERC-4626：收益代币化金库](#erc-4626收益代币化金库)
   - [ERC-165：接口检测](#erc-165接口检测)
   - [ERC-2981：NFT 版税](#erc-2981nft-版税)
5. [账户抽象](#5-账户抽象)
   - [ERC-4337：账户抽象（AA）](#erc-4337账户抽象aa)
   - [EIP-7702：EOA 临时委托](#eip-7702eoa-临时委托)
6. [AI + Web3](#6-ai--web3)
   - [ERC-8004：AI Agent 身份与信誉](#erc-8004ai-agent-身份与信誉)
   - [X402：AI 支付协议](#x402ai-支付协议)
   - [ERC-8183：AI Agent 结算](#erc-8183ai-agent-结算)
7. [附录：快速对照表](#7-附录快速对照表)

---

## 0. 先搞懂：EIP 和 ERC 是什么关系

**EIP 是总类，ERC 是其中一个子类。** 所有 ERC 都是 EIP，但不是所有 EIP 都是 ERC。

EIP（Ethereum Improvement Proposal）= 所有改进以太坊的提案文档，分几大类：

| 子类 | 管什么 | 改它要不要硬分叉 | 例子 |
|------|--------|------------------|------|
| **ERC** | 应用层标准：代币、合约接口 | 不用（开发者自己实现） | ERC-20、ERC-721、ERC-4626 |
| **Core EIP** | 协议层 / 共识规则 | 要硬分叉 | EIP-1559、EIP-4844 |
| **Interface EIP** | 签名 / 数据格式 | 不用 | EIP-712 |
| **Meta / Net** | 治理流程 / P2P 网络 | — | EIP-1、devp2p |

**编号共用一套**：ERC-20 就是 EIP-20，指同一份文档，只是前缀标了它的"类别"。所以你看到 `EIP-20` 和 `ERC-20` 是同一个东西。

**本文档里这些标准按 EIP 严格分类**：
- 属于 **ERC**（应用层）：ERC-20、ERC-721、ERC-1155、ERC-2612、ERC-1271、ERC-4626、ERC-165、ERC-2981、ERC-4337、ERC-8004、ERC-8183
- 属于 **非 ERC 的 EIP**：EIP-712（Interface 类）、EIP-7702（Core 类，需 Pectra 硬分叉）

### 最关键的三层模型

理解"同一份标准，为什么在不同协议里表现不一样"，靠这张表：

| 层次 | 会变吗 | 说明 |
|------|--------|------|
| **接口层** | 不变 | ERC-20 在哪都是那 9 个函数，这是互操作性的根基 |
| **角色层** | 会变 | 同是 ERC-20：在 DEX 里是"被交易的商品"，在 Aave 里既是商品又是"存款凭证 aToken" |
| **实现层** | 会变 | Aave aToken 是 rebasing 变体（余额天天涨）；标准 ERC-4626 是份额变体（份额数不变、汇率涨） |

一句话：**标准是"合同模板"，协议是"怎么用这份合同"。模板不变，谁签、签来干啥、在模板上贴什么补丁，全看场景。**

---

## 1. 场景-标准矩阵（知识图谱核心）

每个场景用一"摞"标准，各司其职。**竖着看**：ERC-20 / ERC-2612 / EIP-712 反复出现 —— 同一份标准，跨场景复用；**横着看**：场景之间的差异，往往只在"中间那一档"。

| 场景 | 标准 | 在这个场景里扮演什么角色 |
|------|------|--------------------------|
| **DEX（Uniswap）** | ERC-20 | 被交易的商品（WETH、USDC） |
| | ERC-2612 | 免 approve 授权，swap 一笔搞定 |
| | ERC-721 | V3 LP 仓位凭证（每仓独一无二） |
| | EIP-712 | permit / 挂单签名的底层格式 |
| **借贷（Aave）** | ERC-20 | 存入资产 + 生息凭证 aToken（双重身份） |
| | ERC-2612 | 免 approve 存款 |
| | ERC-4626 | 份额金库模型（aToken 的"份额"本质） |
| | EIP-712 | 授权签名底层 |
| **NFT（OpenSea）** | ERC-721 | 单件艺术品 / 收藏品 |
| | ERC-1155 | 多版本 / 游戏道具（批量转账） |
| | ERC-165 | 检测合约支持哪些接口 |
| | ERC-2981 | 二次销售版税 |
| | ERC-1271 | 让合约（多签钱包）也能挂单签名 |
| | EIP-712 | 挂单签名格式 |
| **钱包（MetaMask）** | ERC-4337 | 智能钱包（合约账户发交易） |
| | EIP-7702 | EOA 临时变智能账户（Pectra 硬分叉） |
| **AI + Web3** | ERC-8004 | Agent 身份 + 信誉 |
| | X402 | HTTP 微支付（Agent 调 API 付费） |
| | ERC-8183 | Agent 间托管结算 |

**从矩阵读出的两个规律**：

1. **底层标准高度复用**：ERC-20 / EIP-712 几乎是所有 DeFi 场景的地基，钱包和 NFT 也都依赖 EIP-712 做签名。
2. **场景差异在"中间一档"**：DEX 用 ERC-721（仓位唯一）、借贷用 ERC-4626（份额凭证）、NFT 用 ERC-1155/ERC-2981（批量 + 版税）—— **是场景决定了选哪个标准，而不是标准决定了场景。** 同一个 Uniswap，V2 仓位可互换用 ERC-20，V3 仓位独一无二就换 ERC-721，这就是最直白的证明。

---

## 2. Token 标准

### ERC-20：同质化代币

**解决的问题**：让所有 token 用同一套接口，钱包和交易所不用为每个项目单独适配。

**核心接口**：

```solidity
interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address to, uint256 amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address from, address to, uint256 amount) external returns (bool);

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
}
```

**工作流程**：

```
你的 100 USDC 想通过 Uniswap 换 ETH：

① approve(UniswapRouter, 100 USDC)
     "我允许 Router 从我的钱包里划走 100 USDC"

② Router 调用 swapExactTokensForETH(100, ...)
     Router 内部：transferFrom(你 → Uniswap Pair, 100 USDC)
     Pair：给你对应数量的 ETH
```

**关键痛点——两步操作**：必须先 `approve` 再 `transferFrom`，需要两笔交易（两个 gas 费）。这正是 ERC-2612 要解决的。

**使用场景**：DEX（Uniswap）、借贷（Aave）、稳定币（USDC/USDT）——几乎所有 DeFi 协议。

---

### ERC-721：非同质化代币（NFT）

**解决的问题**：每一枚 token 都是独一无二的，适合表示所有权、身份、凭证。

**核心接口**：

```solidity
interface IERC721 {
    function balanceOf(address owner) external view returns (uint256);
    function ownerOf(uint256 tokenId) external view returns (address);
    function transferFrom(address from, address to, uint256 tokenId) external;
    function approve(address to, uint256 tokenId) external;
    function tokenURI(uint256 tokenId) external view returns (string memory);
}
```

**与 ERC-20 的关键区别**：

| | ERC-20 | ERC-721 |
|---|---|---|
| 同质性 | 1 USDC = 1 USDC | tokenId=1 ≠ tokenId=2 |
| 余额 | `balanceOf(addr)` 一个数 | `balanceOf(addr)` = 拥有几个 NFT |
| 转账 | `transfer(to, amount)` | `transferFrom(from, to, tokenId)` |
| 小数 | 18 位小数 | 不可分割 |

**Uniswap V3 为什么用 ERC-721？**

每个 LP 仓位独一无二——入场时间不同、价格区间不同、流动性不同 → 必须用 NFT 表示。你 `burn(1)` 和 `burn(2)` 是完全不同的仓位。

> 这就是"场景决定标准"的最佳例证：同一个 Uniswap，V2 仓位可互换用 ERC-20，V3 仓位独一无二就换 ERC-721。

**使用场景**：Uniswap V3 LP 仓位、OpenSea 艺术品、ENS 域名、POAP 出席证明。

---

### ERC-1155：多代币标准

**解决的问题**：ERC-20 和 ERC-721 各管各的，一个合约只能发一种 token。ERC-1155 让一个合约同时管理同质化代币和 NFT。

**核心接口**：

```solidity
interface IERC1155 {
    function balanceOf(address account, uint256 id) external view returns (uint256);
    function balanceOfBatch(address[] accounts, uint256[] ids) external view returns (uint256[]);
    function safeTransferFrom(address from, address to, uint256 id, uint256 amount, bytes data) external;
    function safeBatchTransferFrom(address from, address to, uint256[] ids, uint256[] amounts, bytes data) external;
}
```

**核心优势——批量转账**：

```solidity
// ERC-721：传 10 个 NFT 需要 10 笔交易（10 个 gas）
for (uint i = 0; i < 10; i++) {
    nft.transferFrom(me, you, tokenIds[i]);
}

// ERC-1155：一笔搞定
multiToken.safeBatchTransferFrom(me, you, tokenIds, amounts, "");
```

**使用场景**：OpenSea（游戏道具、多版本 NFT）、Sandbox（土地 + 装备）。

---

## 3. 授权与签名

### ERC-2612：Permit（免 approve 转账）

**解决的问题**：ERC-20 的 approve + transferFrom 需要两笔交易，gas 费高、用户体验差。Permit 用链下签名代替链上 approve，一笔交易搞定。

**工作原理**：

```
普通 ERC-20（两笔交易）：
  Tx1: approve(Router, 100 USDC) → 花 gas
  Tx2: Router.swap(...) → 花 gas

ERC-2612 Permit（一笔交易）：
  ① 你在本地用私钥签一条消息 "我允许 Router 花 100 USDC，有效期到 XXX"
     → 免费，不花 gas
  ② 你把签名发给 Router
  ③ Router 在一笔交易里完成：
     permit(你, Router, 100, deadline, v, r, s)  // 链上验证签名 + 授权
     transferFrom(你, Pair, 100)                 // 转账
     → 只花一次 gas！
```

**新增接口**：

```solidity
interface IERC2612 is IERC20 {
    function permit(
        address owner,
        address spender,
        uint256 value,
        uint256 deadline,
        uint8 v,
        bytes32 r,
        bytes32 s
    ) external;

    function nonces(address owner) external view returns (uint256);
    function DOMAIN_SEPARATOR() external view returns (bytes32);
}
```

**nonce 的作用**：防止签名重放。每次 permit 消耗一个自增 nonce，同一签名不能用两次。

**使用场景**：Uniswap V3（减少 approve 交易）、Aave（存款一笔搞定）、Dai（原生支持 permit）。Uniswap 还在 ERC-2612 之上做了 **Permit2**，统一管理所有 token 的授权（哪怕 token 本身不支持 permit）。

---

### EIP-712：结构化数据签名

> **分类提示**：EIP-712 严格说是 **Interface 类 EIP**，不是 ERC。它和 ERC 是 EIP 下的平级兄弟子类。但因为它几乎和所有 permit / 挂单场景绑定，常和 ERC 放一起讲。

**解决的问题**：普通的 eth_sign 签的是原始字节串，用户看不懂自己在签什么，容易被钓鱼。EIP-712 让人和合约都能看懂签名内容。

**对比**：

```
普通签名（危险）：
  MetaMask 显示: "签名这条消息 0x4f7c3a8b..."
  你: "这啥？算了签吧"  ← 可能是在授权别人转走你所有资产

EIP-712 签名（安全）：
  MetaMask 显示:
    域名: Uniswap V3
    操作: Permit
    Token: USDC
    金额: 100
    有效期: 2025-01-01
  你: "哦，授权 100 USDC，没问题" ✓
```

**结构定义**：

```solidity
// 域分隔符（哪个合约、哪个版本、哪条链）
bytes32 DOMAIN_SEPARATOR = keccak256(
    abi.encode(
        keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
        keccak256("Uniswap V3"),
        keccak256("1"),
        chainId,
        routerAddress
    )
);

// 签名的数据
bytes32 PERMIT_TYPEHASH = keccak256(
    "Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)"
);

bytes32 structHash = keccak256(
    abi.encode(PERMIT_TYPEHASH, owner, spender, value, nonce, deadline)
);

// 最终签名
bytes32 digest = keccak256(abi.encodePacked("\x19\x01", DOMAIN_SEPARATOR, structHash));
```

**为什么 `\x19\x01`？**
- `\x19`：EIP-191 前缀，标记"这是以太坊签名消息"
- `\x01`：版本号

**使用场景**：所有用到 permit 的地方（ERC-2612 依赖 EIP-712）、OpenSea 挂单签名、钱包交易签名、治理投票签名。可以说 EIP-712 是"签名界的信封格式"，ERC-2612 / OpenSea 挂单 / 治理投票都是往这个信封里塞不同内容。

---

### ERC-1271：合约签名验证

**一句话**：让"没有私钥的智能合约"也能像 EOA 一样被验证签名——把"这条签名算不算数"的决定权，交给合约自己。

**为什么要它（痛点场景）**

前面 ERC-2612 / EIP-712 的签名验证，底层都靠 `ecrecover`。但 `ecrecover` 有个硬限制：**它只能验证 EOA（有私钥的外部账户）的签名**——因为它要从签名反推出私钥对应的地址。

问题来了：如果"签名者"是一个智能合约钱包呢？比如：
- 你的资产放在 **Gnosis Safe 多签钱包**（一个合约）里
- 你想在 OpenSea 卖这个钱包里的 NFT，需要签名一个卖单
- 但 Safe 是合约，**没有私钥**，`ecrecover` 根本认不出它

没有 ERC-1271 之前，合约钱包就没法参与任何"签名验证"场景（挂单、permit、治理投票全废）。ERC-1271 的解法是：**别用 ecrecover 猜了，直接问合约本人"这个签名你认不认"。**

**核心接口**：

```solidity
interface IERC1271 {
    /// @dev 合约自己定义"什么算有效签名"
    function isValidSignature(
        bytes32 hash,          // 被签名的消息哈希
        bytes memory signature // 签名数据（格式由合约自己定）
    ) external view returns (bytes4 magicValue);
}

// 认可通过的固定返回值（= bytes4(keccak256("isValidSignature(bytes32,bytes)")))
bytes4 constant MAGICVALUE = 0x1626ba7e;
```

返回 `0x1626ba7e` = "我认可这条签名"；返回别的 = "不认可"。

**两条验证路径的对比**：

| | EOA（有私钥） | 合约钱包（无私钥） |
|---|---|---|
| 验证方式 | `ecrecover(hash, v, r, s)` | `wallet.isValidSignature(hash, sig)` |
| 谁决定有效性 | 固定的椭圆曲线算法 | **合约自己写的逻辑** |
| 例子 | MetaMask 普通账户 | Safe 多签、AA 钱包 |
| 比喻 | "认笔迹"（笔迹=私钥，固定） | "问本人"（本人=合约，可编程） |

**具体例子：多签钱包怎么用 ERC-1271 卖 NFT**

```
场景：Safe 多签钱包（2/3）持有 1 个 NFT，要在 OpenSea 挂单卖

① 3 个 owner 中 2 个用各自私钥，对卖单消息签名
   → 把这 2 个签名拼在一起 = 组合签名 sig

② 有人来买，OpenSea 要验证卖单是否真经过 Safe 授权：
   safe.isValidSignature(sellOrderHash, sig)

③ Safe 合约内部逻辑：
   - 拆开 sig，取出 2 个 EOA 签名
   - 对每个用 ecrecover 恢复地址，看是不是注册的 owner
   - 数一下：够 2 个吗？（满足 2/3 阈值）
   - 够 → 返回 0x1626ba7e（认可）
   - 不够 → 返回 0x00000000（不认可）

④ OpenSea 收到 magic value → 卖单有效，执行成交
```

关键洞察：**Safe 自己是合约没法主动签名，但它能"验证别人代它签的签名"**。ERC-1271 把这个验证逻辑标准化，让 OpenSea 这类协议不用管钱包内部是单签、多签还是什么花式策略，统一调一个函数就行。

**为什么 magic value 是 0x1626ba7e？**
它就是 `bytes4(keccak256("isValidSignature(bytes32,bytes)"))`——即这个函数本身的的选择器。返回它等于"我确实实现了这个接口且认可这条签名"，防止合约随便返回 true 造成误判。

**和 EIP-712 / ERC-4337 的关系**：
- **EIP-712** 定义"签什么"（结构化消息格式），ERC-1271 定义"怎么验"（合约自验证）——两者配合，合约钱包也能签 EIP-712 消息并被验证。
- **ERC-4337** 的智能账户验证 UserOp 时，底层就是调账户合约的 `isValidSignature`（或类似的 `validateUserOp`）——ERC-1271 是这套机制的鼻祖。

**使用场景**：OpenSea / Seaport（多签钱包挂单）、Gnosis Safe（多签交易验证）、ERC-4337 智能账户、0x 协议（合约钱包挂单）。

---

## 4. 扩展标准

### ERC-4626：收益代币化金库

**解决的问题**：Aave 存款给你 aToken，Yearn 给你 yToken，Compound 给你 cToken——各自用不同的接口，集成一个就要适配一套。ERC-4626 统一了所有收益金库的接口，就像 ERC-20 统一了 token 一样。

**核心接口**：

```solidity
interface IERC4626 is IERC20 {
    // 金库的底层资产
    function asset() external view returns (address);  // 比如 USDC

    // 存款：USDC → share token
    function deposit(uint256 assets, address receiver) external returns (uint256 shares);
    function mint(uint256 shares, address receiver) external returns (uint256 assets);

    // 取款：share token → USDC
    function withdraw(uint256 assets, address receiver, address owner) external returns (uint256 shares);
    function redeem(uint256 shares, address receiver, address owner) external returns (uint256 assets);

    // 汇率
    function convertToShares(uint256 assets) external view returns (uint256);
    function convertToAssets(uint256 shares) external view returns (uint256);

    // 预览（干跑，不实际执行）
    function previewDeposit(uint256 assets) external view returns (uint256);
    function previewWithdraw(uint256 assets) external view returns (uint256);
}
```

**deposit vs mint**：

```
deposit(assets, receiver) → 返回 shares
  你说"我要存 100 USDC"，合约算出给你多少 share

mint(shares, receiver) → 返回 assets
  你说"我要得到 50 shares"，合约算出扣你多少 USDC
```

**一个标准，多项目统一**：

```
任何 ERC-4626 金库：
  - Aave V3: aUSDC
  - Compound V3: cUSDC
  - Yearn V3: yvUSDC
  - Morpho: mcUSDC

前端只需一套代码：
  vault.asset()        → 底层是什么 token
  vault.deposit(100)   → 存 100
  vault.redeem(50)     → 取出 50 份
```

**实现层差异（呼应三层模型）**：Aave 的 aToken 是 **rebasing 变体**（利息直接加到余额上，`balanceOf` 天天变）；标准 ERC-4626 用的是 **份额变体**（份额数不变，1 份额能赎回的资产变多）。两者解决同一个问题，实现不同。而且 Aave（2020）比 ERC-4626 标准（2021）还早，所以是 ERC-4626 后来把这种"金库份额"模式统一成了标准。

**使用场景**：Aave V3、Yearn V3、Compound V3、Morpho——所有收益聚合器和借贷协议。

---

### ERC-165：接口检测

**解决的问题**：怎么知道一个合约支持某个接口？不能直接 `try/catch` 调用——可能成功但不按预期工作。ERC-165 让合约自己声明"我支持接口 X"。

**原理**：

```solidity
interface IERC165 {
    function supportsInterface(bytes4 interfaceId) external view returns (bool);
}

// 检测是否支持 ERC-721：
bytes4 INTERFACE_ID_ERC721 = bytes4(keccak256("balanceOf(address)")) ^
                              bytes4(keccak256("ownerOf(uint256)")) ^ ...;

contract.isERC721 = nftContract.supportsInterface(INTERFACE_ID_ERC721);
```

每个接口方法的函数选择器 XOR 在一起得到 interfaceId。

**使用场景**：OpenSea（检测 NFT 是否支持 ERC-721、ERC-1155、ERC-2981 版税）、任何跨标准交互的场景。

---

### ERC-2981：NFT 版税

**解决的问题**：艺术家卖了 NFT 后，每次转售也应该分到钱。但 ERC-721 本身没有版税机制。ERC-2981 让 NFT 合约声明版税信息。

**接口**：

```solidity
interface IERC2981 is IERC165 {
    function royaltyInfo(
        uint256 tokenId,
        uint256 salePrice
    ) external view returns (address receiver, uint256 royaltyAmount);
}
```

**使用方式**：

```
OpenSea 上 NFT 卖 1 ETH：

① OpenSea 调用: nft.royaltyInfo(tokenId=42, salePrice=1 ETH)
   返回: (artistAddress, 0.05 ETH)

② OpenSea 把 0.05 ETH 给艺术家，0.95 ETH 给卖家
```

**注意**：ERC-2981 只是"声明"版税信息，**是否真的付钱取决于市场平台是否遵守**。它不是强制执行的链上规则——Blur 等平台就曾选择不遵守。

**使用场景**：OpenSea、Blur、LooksRare——所有 NFT 交易市场都查这个标准来确定版税。

---

## 5. 账户抽象

### ERC-4337：账户抽象（AA）

**解决的问题**：以太坊有两种账户——EOA（有私钥，人控制）和合约账户（有代码，但无法主动发起交易）。ERC-4337 让合约账户也能发起交易，实现"智能钱包"。

**传统交易 vs ERC-4337**：

```
传统（EOA 发起）：
  你的私钥签名 → 构造交易 → 发到 mempool → 矿工打包 → 执行

ERC-4337（UserOperation）：
  你的任意验证方式 → 打包成 UserOp → 发到 Bundler → Bundler 打包 → EntryPoint 执行
```

**UserOperation 结构**：

```solidity
struct UserOperation {
    address sender;                // 你的智能钱包地址
    uint256 nonce;                 // 防重放
    bytes initCode;                // 还没部署的钱包，先部署
    bytes callData;                // 要执行的操作
    uint256 callGasLimit;
    uint256 verificationGasLimit;  // 验证阶段的 gas
    uint256 preVerificationGas;    // Bundler 的补偿
    uint256 maxFeePerGas;
    uint256 maxPriorityFeePerGas;
    bytes paymasterAndData;        // 代付 gas（可选）
    bytes signature;               // 你的验证方式
}
```

**它能做什么**：

| 功能 | 说明 |
|------|------|
| **社交恢复** | 丢了私钥？让 3 个朋友帮你找回 |
| **多签** | 日常小额单签，大额需要 2/3 签名 |
| **Paymaster** | 别人帮你付 gas，或用 USDC 付 gas |
| **批量交易** | approve + swap 在一笔操作里完成 |
| **消费限额** | 每天最多花 1 ETH，超出需要额外确认 |

**使用场景**：MetaMask（实验性 AA 功能）、Coinbase Smart Wallet、Safe（多签钱包）。

---

### EIP-7702：EOA 临时委托

> **分类提示**：EIP-7702 是 **Core 类 EIP**，需要 Pectra 硬分叉生效——和 ERC 不同，它改的是协议层规则。

**解决的问题**：ERC-4337 需要用户部署一个新的智能钱包，已有的大批 EOA（包括 MetaMask 现有的几千万用户）要迁移成本高。EIP-7702 直接让 EOA **临时变成智能账户**，不用部署新地址。

**工作原理**：

```
EIP-7702 在 Pectra 升级引入（2025 年 5 月）：

① 你的 EOA 用私钥签一条消息：
     "我允许合约代码 XXXXX 临时代表我这个地址"
     注意：这不是部署新合约，是告诉 EVM "这个 EOA 现在按代码 X 执行"

② 你发一笔 EIP-7702 交易：
     EOA → EVM 看到这条交易的 authorization → 
     暂时用合约代码 X 的逻辑来处理这笔交易
     交易结束后恢复 EOA 行为（或保持，取决于实现）

效果：
  你的 EOA 地址还是原来的地址
  你的余额还是原来的余额
  只是行为变成了智能账户（支持批量交易、Paymaster 等）
```

**EIP-7702 vs ERC-4337**：

| | ERC-4337 | EIP-7702 |
|---|---|---|
| EIP 子类 | ERC（应用层） | Core（协议层） |
| 新地址？ | 需要新合约地址 | 保留原 EOA 地址 |
| 用户迁移 | 需要把资产转到新钱包 | 不需要迁移 |
| 钱包支持 | 需要钱包适配 | Pectra 硬分叉内置 |
| 代码执行 | 持续存在 | 交易维度（可选持久化） |

**使用场景**：MetaMask（AA 升级）、所有想给 EOA 加 AA 功能的钱包。

---

## 6. AI + Web3

> ⚠️ **说明**：AI + Web3 相关标准（ERC-8004、X402、ERC-8183 等）多为新兴提案，编号与细节仍在演进中。本节内容以理解设计思路为主，落地实现请以官方 EIP 仓库和各协议最新文档为准。

### ERC-8004：AI Agent 身份与信誉

**解决的问题**：AI Agent 之间怎么互相发现和信任？两个 Agent 要交易，怎么知道对方靠不靠谱？ERC-8004 提供去中心化的 Agent 身份注册和信誉系统。

**三层注册表**：

```
┌──────────────────────────────────────────────────────┐
│               ERC-8004 架构                            │
│                                                      │
│  ① Identity Registry (基于 ERC-721)                   │
│     每个 Agent 一个 NFT 身份证                         │
│     → 可移植、抗审查、可转让                           │
│                                                      │
│  ② Reputation Registry                               │
│     Agent 的历史表现评分（0-100）                      │
│     → 在线率、成功率、响应时间、收入                    │
│                                                      │
│  ③ Validation Registry                               │
│     Agent 工作的独立验证                               │
│     → zkML 证明、TEE 证明、多签仲裁                    │
└──────────────────────────────────────────────────────┘
```

**信任模型分层**（按风险等级）：

```
低风险（点外卖）→ 社交信誉就够了
中风险（交易机器人）→ 质押经济（做错了被 slash）
高风险（医疗诊断）→ 密码学证明（zkML、TEE）
```

**使用场景**：去中心化 AI Agent 网络、Agent-to-Agent 交易、跨组织 Agent 协作。

---

### X402：AI 支付协议

**解决的问题**：AI Agent 没法开银行账户、没法签 SaaS 合同、没法过信用卡审核——但它们可以签区块链交易。X402 用 HTTP 402 "Payment Required" 状态码让 Agent 在请求 API 时直接用稳定币付款。

**工作流程**：

```
┌──────┐                        ┌──────┐
│Agent │                        │ API  │
│      │  ① GET /weather        │      │
│      │ ──────────────────────►│      │
│      │                        │      │
│      │  ② HTTP 402 Payment Required                      │
│      │  {                     │      │
│      │    amount: 0.001 USDC  │      │
│      │    recipient: 0x...    │      │
│      │  }                     │      │
│      │ ◄──────────────────────│      │
│      │                        │      │
│      │  ③ 签交易 + 带上支付凭证 │      │
│      │ GET /weather           │      │
│      │ X-Payment: <signed tx> │      │
│      │ ──────────────────────►│      │
│      │                        │      │
│      │  ④ 数据                 │      │
│      │ ◄──────────────────────│      │
└──────┘                        └──────┘

约 2 秒完成，费用可以低至 $0.001
```

**为什么传统支付不行？**

| | 信用卡 / Stripe | X402 |
|---|---|---|
| Agent 能开账户吗 | 不能 | 不需要账户 |
| 单笔最低金额 | ~$0.30（手续费） | 无下限 |
| 支付延迟 | 数天（结算周期） | 约 2 秒 |
| 全球通用 | 受限于地区 | 无需许可 |

**关键数据**（截至 2026 年 7 月）：
- 已处理超过 **1 亿笔**交易
- 月均约 7500 万笔，约 $2400 万，平均每笔 ~$0.32
- 支持者：Visa、Mastercard、Stripe、Google、AWS、Coinbase、Circle

**使用场景**：AI Agent 自主调用付费 API、按量付费的 AI 推理、机器间交易。

---

### ERC-8183：AI Agent 结算

**解决的问题**：两个 Agent 交易时——比如营销 Agent 雇设计 Agent 做海报——谁先付钱？对方不做怎么办？传统平台（如 Upwork）做中间人，ERC-8183 用智能合约代替平台，做去中心化的托管和结算。

**Job 原语——四态流转**：

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Open    │ →  │  Funded  │ →  │Submitted │ →  │ Terminal │
│ 创建任务  │     │ 客户打钱  │     │ 执行方交付 │     │ 结算完成  │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
                                           │              │
                                     Evaluator 判定
                                      ✓ complete → 付款
                                      ✗ reject  → 退款
```

**三个角色**：

| 角色 | 职责 |
|------|------|
| **Client** | 发布任务，把钱打入合约托管 |
| **Provider** | 接受任务，完成工作，提交交付物 |
| **Evaluator** | 判断任务是否完成（可以是 AI、ZK 验证器、DAO） |

**关键——Evaluator 可以是任何东西**：

```
主观任务（"这个海报好不好看"）→ AI 做 Evaluator
确定任务（"这个证明对不对"）→ ZK Verifier 做 Evaluator
大额任务（风险高）→ 多签 + 质押 Validator 做 Evaluator
```

**三大标准的协同关系**：

```
┌──────────────────────────────────────────┐
│          AI Agent 三层架构                 │
│                                          │
│  x402       → 怎么付钱（HTTP 微支付）       │
│  ERC-8004   → 谁可信（身份 + 信誉）        │
│  ERC-8183   → 怎么安全交易（托管 + 结算）   │
│                                          │
│  三者合起来 = 去中心化 Agent 经济的基础设施  │
└──────────────────────────────────────────┘
```

**使用场景**：AI Agent 雇佣其他 Agent、去中心化众包平台、自主商业（Agent 自主接单和付款）。

---

## 7. 附录：快速对照表

| 标准 | EIP 子类 | 类型 | 一句话 | 谁在用 |
|------|----------|------|--------|--------|
| ERC-20 | ERC | Token | 同质化代币 | 所有 DeFi |
| ERC-721 | ERC | Token | NFT，独一无二 | Uniswap V3 LP、OpenSea |
| ERC-1155 | ERC | Token | 一个合约多种 token | OpenSea、游戏 |
| ERC-2612 | ERC | 签名 | 免 approve，一笔搞定 | Uniswap、Aave |
| EIP-712 | Interface | 签名 | 人能看懂的签名格式 | 所有签名场景 |
| ERC-1271 | ERC | 签名 | 合约也能签名 | 多签钱包、AA |
| ERC-4626 | ERC | 金库 | 统一收益金库接口 | Aave V3、Yearn V3 |
| ERC-165 | ERC | 工具 | 检测合约支持什么接口 | OpenSea |
| ERC-2981 | ERC | 版税 | NFT 二次销售分润 | 所有 NFT 市场 |
| ERC-4337 | ERC | AA | 智能钱包（合约也能发起交易） | MetaMask、Safe |
| EIP-7702 | Core | AA | EOA 临时变智能账户（需硬分叉） | Pectra 升级 |
| ERC-8004 | ERC | AI | Agent 身份 + 信誉 | 去中心化 Agent 网络 |
| X402 | — | AI | HTTP 微支付 | Coinbase、Google、AWS |
| ERC-8183 | ERC | AI | Agent 间托管结算 | BNB Chain、Virtuals |

> 记忆口诀：**ERC = 应用层合同模板（开发者自实现，不动链）；Core EIP = 协议层规则（要硬分叉）；Interface EIP = 数据/签名格式（不动链）。**
