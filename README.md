# web-3.0

A web app for sending Ether through MetaMask. Each transfer is also recorded in a Solidity smart contract with a message and a keyword, and the app shows the recorded transfers with a matching GIF.

## Features

- Connect a MetaMask wallet
- Send Ether with a message and a keyword
- Record the transfer details in the `Transactions` contract
- List recorded transfers, with links to Etherscan and a GIF from Giphy for the keyword

## Built with

- Client: React, Vite, Tailwind CSS, ethers, react-icons
- Contract: Solidity, Hardhat, ethers

## Project structure

- `client/src/context/TransactionContext.jsx`: wallet connection and contract calls
- `client/src/components/`: page sections
- `client/src/hooks/useFetch.js`: Giphy request
- `client/src/utils/`: contract address and ABI
- `smart_contract/contracts/Transactions.sol`: the contract
- `smart_contract/scripts/deploy.js`: deployment script

## Getting started

Client, which needs a browser with MetaMask:

```bash
cd client
npm install
npm run dev
```

Contract:

```bash
cd smart_contract
npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network ropsten
```

Ropsten has been shut down. To deploy, add a current test network to `smart_contract/hardhat.config.js` and use its name in the command. Then set the new address in `client/src/utils/constants.js`, and replace `client/src/utils/Transactions.json` if the contract has changed.

## Environment variables

Client, in `client/.env`:

- `VITE_GIPHY_API`: Giphy API key

Contract, set in the shell because the Hardhat config does not load a `.env` file:

- `ROPSTEN_URL`: RPC address of the network
- `ACCOUNT_KEY`: private key of the deploying account. Use a test account and never commit the key

## Status and limitations

- Learning project from 2022. It uses older library versions.
- The contract address in the client and the Etherscan links refer to Ropsten, so the app needs a new deployment and updated links.
- The contract only stores the details. The Ether is sent in a separate transaction, so a transfer can succeed without being recorded.
- `smart_contract/test/sample-test.js` is the Hardhat sample test for a `Greeter` contract that is not in this repository.

## Credits

The Krypto name and "kryptomastery" footer text come from the JavaScript Mastery tutorial project that this follows.
