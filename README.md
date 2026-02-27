# 📦 UUPS Upgradeable Box Contract

A beginner-friendly Solidity project demonstrating how to build and upgrade smart contracts using the **UUPS (Universal Upgradeable Proxy Standard)** pattern with OpenZeppelin and Foundry.

---

## 🧠 What This Project Does

This project deploys a simple "Box" contract that stores a number on-chain. It then demonstrates upgrading that contract to a new version — without changing the proxy address or losing stored data.

| Version | Capability                           |
| ------- | ------------------------------------ |
| BoxV1   | Read the stored number               |
| BoxV2   | Read **and write** the stored number |

---

## 🏗️ How UUPS Upgradeability Works

Instead of deploying one contract, you deploy two:

```
User → Proxy Contract (0xBBBB) ← permanent address, holds all storage
              ↓ delegatecall
       Implementation (BoxV1/V2) ← holds logic only
```

- The **Proxy** is what users always interact with. Its address never changes.
- The **Implementation** (BoxV1, BoxV2) holds the logic. It can be swapped out.
- `delegatecall` means the implementation's code runs inside the proxy's storage context.
- Upgrading simply updates a pointer inside the proxy — your data is preserved.

---

## 📁 Project Structure

```
├── src/
│   ├── BoxV1.sol          # V1: read-only number storage
│   └── BoxV2.sol          # V2: adds setNumber() write capability
├── script/
│   ├── DeployBox.s.sol    # Deploys BoxV1 + ERC1967Proxy
│   └── UpgradeBox.s.sol   # Upgrades proxy to point to BoxV2
└── README.md
```

---

## 🔑 Key Concepts

### Constructor + `_disableInitializers()`

```solidity
constructor() {
    _disableInitializers();
}
```

Locks the raw implementation contract so nobody can call `initialize()` directly on it and hijack ownership.

### `initialize()` instead of a constructor

```solidity
function initialize() public initializer {
    __Ownable_init(msg.sender);
}
```

Constructors don't work in upgradeable contracts because they write to the implementation's storage, not the proxy's. `initialize()` is a regular function called once through the proxy, so it correctly writes to the proxy's storage.

### `_authorizeUpgrade()`

```solidity
function _authorizeUpgrade(address newImplementation) internal override {}
```

Called automatically before any upgrade. In production, this should be protected with `onlyOwner` to prevent unauthorized upgrades.

### Storage Layout Safety

Variables must **never** be reordered or removed between versions. BoxV2 safely appends:

```
Slot 0: number  ← same in both V1 and V2 ✅
```

---

## 🚀 Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation)
- [Git](https://git-scm.com/)

### Install

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
forge install
```

### Build

```bash
forge build
```

### Test

```bash
forge test
```

### Deploy BoxV1

```bash
forge script script/DeployBox.s.sol --rpc-url <YOUR_RPC_URL> --broadcast
```

### Upgrade to BoxV2

```bash
forge script script/UpgradeBox.s.sol --rpc-url <YOUR_RPC_URL> --broadcast
```

---

## 📦 Dependencies

- [OpenZeppelin Contracts Upgradeable](https://github.com/OpenZeppelin/openzeppelin-contracts-upgradeable)
- [Foundry DevOps](https://github.com/Cyfrin/foundry-devops)
- [Forge Std](https://github.com/foundry-rs/forge-std)

---

## 📚 Learn More

- [OpenZeppelin UUPS Proxy Docs](https://docs.openzeppelin.com/contracts/5.x/api/proxy#UUPSUpgradeable)
- [EIP-1967: Standard Proxy Storage Slots](https://eips.ethereum.org/EIPS/eip-1967)
- [Foundry Book](https://book.getfoundry.sh/)

---

## 📝 License

MIT
