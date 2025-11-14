# DeFi Staking DApp

A DeFi token staking app built with React and Truffle, now configured for **Reown AppKit (WalletConnect)** multi-wallet support.

## ✨ WalletConnect Configuration - NEW

This project has been configured for **Reown AppKit integration**:

✅ **Environment Variables** - `.env` created with WalletConnect Project ID
✅ **Ready for Migration** - Configuration file ready to be added
✅ **Modern Stack** - Ready for Ethers.js v6 upgrade

### What's Been Added

- ✅ Environment file: `.env`
- ✅ WalletConnect Project ID configured

### Current Status

**Status:** ⚠️ **Configuration Only** - Needs component refactoring

This project currently uses:

- React Class Components (needs conversion to functional components for hooks)
- Web3.js v1.2.11 (needs migration to Ethers.js v6)
- Truffle contracts (can be migrated to Ethers Contract instances)

## 🚀 Quick Start

### Installation

```bash
cd defi-staking-main
npm install
```

### Environment Variables

`.env` has been created with:

```env
REACT_APP_WALLETCONNECT_PROJECT_ID=6b87a3c69cbd8b52055d7aef763148d6
```

### Current Setup (Original)

```bash
# Start local blockchain
ganache-cli

# Deploy contracts
truffle migrate

# Start React app
npm start
```

Visit `http://localhost:3000`

## 🔧 Migration Roadmap

To complete WalletConnect integration:

### 1. Add AppKit Dependencies

Update `package.json`:

```json
{
  "dependencies": {
    "@reown/appkit": "^1.6.0",
    "@reown/appkit-adapter-ethers": "^1.6.0",
    "ethers": "^6.13.4"
  }
}
```

Then run:

```bash
npm install
```

### 2. Convert Class Components to Functional

**Before (Class Component):**

```javascript
class App extends Component {
  async componentWillMount() {
    await this.loadBlockchainData();
  }

  async loadBlockchainData() {
    const web3 = new Web3(Web3.givenProvider || "http://localhost:7545");
    const accounts = await web3.eth.getAccounts();
    this.setState({ account: accounts[0] });
  }

  render() {
    return <div>...</div>;
  }
}
```

**After (Functional Component with Hooks):**

```javascript
import { useAppKitAccount, useAppKitProvider } from "@reown/appkit/react";
import { BrowserProvider, Contract } from "ethers";

function App() {
  const { address, isConnected } = useAppKitAccount();
  const { walletProvider } = useAppKitProvider("eip155");
  const [contracts, setContracts] = useState({});

  useEffect(() => {
    async function loadContracts() {
      if (!walletProvider) return;

      const provider = new BrowserProvider(walletProvider);
      const signer = await provider.getSigner();

      // Load contracts with Ethers
      const decentralBank = new Contract(address, abi, signer);
      setContracts({ decentralBank });
    }

    if (isConnected) {
      loadContracts();
    }
  }, [isConnected, walletProvider]);

  return (
    <div>
      <appkit-button />
      {isConnected && <p>Connected: {address}</p>}
    </div>
  );
}
```

### 3. Replace Web3.js with Ethers.js v6

**Web3.js → Ethers.js Conversion:**

```javascript
// OLD (Web3.js)
const web3 = new Web3(window.ethereum);
const balance = await web3.eth.getBalance(account);
const contract = new web3.eth.Contract(abi, address);

// NEW (Ethers.js v6)
const provider = new BrowserProvider(walletProvider);
const balance = await provider.getBalance(address);
const contract = new Contract(address, abi, signer);
```

### 4. Create AppKit Configuration

Create `src/config/appkit.js`:

```javascript
import { createAppKit } from "@reown/appkit/react";
import { EthersAdapter } from "@reown/appkit-adapter-ethers";
import { mainnet, sepolia } from "@reown/appkit/networks";

const projectId = process.env.REACT_APP_WALLETCONNECT_PROJECT_ID;

export const appKit = createAppKit({
  adapters: [new EthersAdapter()],
  networks: [mainnet, sepolia],
  metadata: {
    name: "DeFi Staking DApp",
    description: "Stake tokens and earn rewards",
    url: "https://defi-staking.com",
    icons: ["https://avatars.githubusercontent.com/u/37784886"],
  },
  projectId,
  features: {
    analytics: true,
  },
});
```

## 🎯 Smart Contracts

### DecentralBank.sol

**Main staking contract:**

- `depositTokens(uint256 _amount)` - Deposit Tether for staking
- `unstakeTokens()` - Withdraw staked Tether
- `issueTokens()` - Distribute reward tokens (owner only)
- `claimTokens()` - Claim initial 50 USDT

### Tether.sol

**Mock USDT token:**

- Standard ERC20 token
- Used for staking

### RWD.sol

**Reward token:**

- Issued to stakers
- Standard ERC20 token

## 📚 Resources

- [Reown AppKit Docs](https://docs.reown.com/appkit/overview)
- [Ethers.js v6 Docs](https://docs.ethers.org/v6/)
- [React Hooks Docs](https://react.dev/reference/react)
- [Truffle Docs](https://trufflesuite.com/docs)

## 🔗 Migration Steps Summary

1. ✅ Environment variables configured
2. ⏳ Add AppKit packages to package.json
3. ⏳ Create AppKit configuration file
4. ⏳ Convert class components to functional components
5. ⏳ Replace Web3.js with Ethers.js v6
6. ⏳ Replace Truffle contract pattern with Ethers Contract
7. ⏳ Update all components (Navbar, Main, Airdrop, Spinner)
8. ⏳ Test with multiple wallets

## 🔑 Additional Information

- **WalletConnect Project ID:** `6b87a3c69cbd8b52055d7aef763148d6`
- **Recommended AppKit Version:** 1.6.0
- **Recommended Ethers Version:** 6.13.4

---

**For complete integration guide, see the root `/WALLETCONNECT_INTEGRATION_GUIDE.md`**

**Migration assistance and code examples available in the guide!**
