## Overview
SubWallet, Polkadot{.js} and Talisman extension allow DApp connect with them by public their interaction in object `injectedWeb3` of window browser.
- SubWallet (public with properties `subwallet-js`)
- Polkadot{.js} (public with properties `polkadot-js`)
- Talisman (public with properties `talisman`)
![SubConnect](https://github.com/Koniverse/SubConnect/wiki/images/SubConnect.png)

You can open `injectedWeb3` object in chrome devtools
![InjectWeb3DevTools](https://github.com/Koniverse/SubConnect/wiki/images/InjectWeb3DevTools.png)

## How to integrate wallet with DApp
- Check the activation of extension: 
  - When a wallet extension is active in browser it will modify `window.injectedWeb3` by add its interaction with specify name.
  - Example check SubWallet extension by these code: `window.injectedWeb3 && window.injectedWeb3['subwallet-js']`
- Enable intergate with DApp by method `enable()` of extension interaction object
  ```javascript
  const SubWalletExtension = window.injectedWeb3['subwallet-js']
  const extension = await SubWalletExtension.enable()
  ```
  After run these code extension will show popup confirmation popup to confirm integrate with DApp
- After enable, `extension` variable can contains these object
  - `accounts`: Allow get accounts data with 2 methods `get` `subscribe`.
  - `signer`: Allow to sign data with 2 methods: `signPayload`, `signRaw`.
  - `metadata`: Allow to get additional metadata list with method `get` and add/update with method `provide`.
  - `provider`: Allow to list with method `listProviders` and use provider with method `startProvider` and another methods `clone`, `connect`, `disconnect`, `on`, `send`, `subscribe`, `unsubscribe`
    
## Use with typescript
If DApp is writen with typescript you need to add package `@polkadot/extension-inject` to your package.json to get extensions interfaces
