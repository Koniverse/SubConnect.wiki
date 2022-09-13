## Overview

Most extension wallets or mobile wallets (using in-app browser) will publish their wallet's object to websites. The Web DApps can use these objects to interact with specific wallets to authorize, get accounts and another wallet's information and sign the contract or transaction.

This article will guild you many way to integrate SubWallet with EVM DApps

## From Scratch

This section not only show you how to integrate wallets that support EVM Provider like SubWallet but also know more how a wallet and an EVM DApp work together

You need to follow these steps:

**1. Check wallet installation**

```jsx
const wallet = window.SubWallet;

if (!wallet || !wallet.isSubWallet) {
  console.warn('SubWallet is not installed');
}
```

If `wallet` is `undefined` mean SubWallet is not installed or activated

*Note: SubWalllet also publish EVM provider to `window.ethereum` if there are not any wallet use this variable when web page finish to load. We wait until page is loaded because we don’t wan’t to conflict with EVM wallets like MetaMask.*

**2. Enable DApp - Wallet connection**

```jsx
try {
  const accounts = await wallet.request('eth_requestAccounts')
} catch (e) {
    // Response an error with code 4001 when user rejects the request
  }
}
```

Another way to enable the wallet is just run `await wallet.enabled()`

There are some case after run this code:

- DApp not in authorized list: request will response after user confirm authorized popup
- DApp had been authorized: request will response instantly
- DApp is blocked or user cancel authorized popup: request will throw an error with code 4001
1. **Subscribe events**

Subscribe chain changed

```jsx
wallet.on('chainChanged', (chainId) => {
  // ChainId in hex format
  // Common action in almost EVM Dapp is reload browser
});
```

Subscribe accounts changed

```jsx
wallet.on('accountsChanged', (accounts) => {
  // Accounts is a can get from request('eth_accounts')
  // Common action in almost EVM Dapp is reload browser
});
```

4**. Fetch basic information and start to use app**

In before section you can enable wallet and get app accounts with `request('eth_requestAccounts')`. After wallet is enabled you also can use `request('eth_acounts')` to get the same thing.

```jsx
const accounts = await wallet.request('eth_acounts')
```

Not like MetaMask always response a list with one account, SubWallet will respond all authorized EVM list if you select All Account**,** substrate account or an account not in authorized list.

Most of EVM DApp will check wallet current chain to ensure that they can information from correct chain. Bellow is 2 ways to get chainId from the wallet

```jsx
const hexChainId = await wallet.request('eth_chainId') // get chainId in hex format
const decChainId = await wallet.request('net_version') // get chainId in decimal format
```

You can request wallet to add or change current network with method like `wallet_addEthereumChain` or `wallet_switchEthereumChain`
```jsx
wallet.request('wallet_switchEthereumChain', [
  {
    chainId: '0x504' // Hex format of 1287
  }
])
```