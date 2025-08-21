> 📜 Presale Solidity Smart Contract
- [🔎 Purpose](#-purpose)
  - [TokenPreSale.sol](#tokenpresalesol)
  - [TestUSDT.sol & TestErc20Token.sol](#testusdtsol--testerc20tokensol)
  - [Features](#features)
- [🐉 Examples on BSC Testnet](#-examples-on-bsc-testnet)
  - [TokenPreSale.sol](#tokenpresalesol-1)
  - [TestUSDT.sol](#testusdtsol)
  - [TestErc20Token.sol](#testerc20tokensol)
- [💪 How to use it](#-how-to-use-it)
  - [How to create a new sale round](#how-to-create-a-new-sale-round)
  - [How to change sale round start and end time](#how-to-change-sale-round-start-and-end-time)
  - [How to change vesting start time](#how-to-change-vesting-start-time)
  - [How to change sale token address](#how-to-change-sale-token-address)
  - [How to change sale token price](#how-to-change-sale-token-price)
  - [How to enable / disable buy with Ethers functionality](#how-to-enable--disable-buy-with-ethers-functionality)
  - [How to enable / disable buy with USDT functionality](#how-to-enable--disable-buy-with-usdt-functionality)
  - [How to pause / unpause presale](#how-to-pause--unpause-presale)

# 🤝 Need help for deployment?
If you **need for deployment and use of this smart contract**, you can find my contacts on my GitHub profile page.

# 🔎 Purpose
## TokenPreSale.sol
This repository offers a smart contract to manage seed sales / pre-sales. It is written in Solidity for EVM blockchains (e.g. Ethereum, BSC, Arbitrium, ...).
## TestUSDT.sol & TestErc20Token.sol
This repository offers also other 2 bonus smart contracts to allow you to test TokenPreSale.sol on test nets 

## Features
- ✅ Manage a **pre-sale / seed sale**
- ✅ With only **one smart contract** is possible to **manage multiple sale rounds** for potentially multiple tokens
- ✅ **Configurable** sale round **start and end date time**
- ✅ **Configurable vesting start time, cliff and period**
- ✅ **Configurable number of tokens to be sold**
- ✅ Token claim is allowed only after the sale round is completed and can be configured also a cliff period (not mandatory) to allow claim in small portions over a certain period of time

