# Wakanda Elections – smart contracts

Solidity smart contracts for a fictional election on the Ethereum blockchain: one contract counts the votes, and the other is the WKND token used by voters.

Built in 2022. The web app that uses them is in a separate repository: [wakanda-elections-fe](https://github.com/AlexCoja/wakanda-elections-fe).

## Contracts

### `WakandaElections.sol`

| Function | What it does |
|---|---|
| `injectProposalNames(names)` | Adds candidates to the election |
| `vote(index)` | Casts a vote. Each address can vote only once |
| `winningCandidates()` | Returns the leading candidates with their votes |
| `isNewChallenger()` | Checks the candidate in third place |

After a vote, the contract can emit a `NewChallenger` event, so an app can react to changes in the ranking.

### `WakandaToken.sol`

The WKND token, with the standard ERC-20 functions: `transfer`, `transferFrom`, `approve`, `allowance` and `balanceOf`. The supply is 100 WKND with 18 decimals, and is created by calling `TokenWKND()` after deployment.

## Built with

- **Solidity 0.8.15**
- **Truffle** for compiling, migrations and local testing

## Run it locally

You need Node.js and Yarn. No wallet or test network is needed, because Truffle starts a local blockchain for you.

1. Install the packages:

   ```bash
   yarn install
   ```

2. Compile the contracts:

   ```bash
   npx truffle compile
   ```

3. Start a local blockchain with a console:

   ```bash
   npx truffle develop
   ```

4. In that console, deploy the election and try a vote:

   ```js
   migrate --reset
   const election = await WakandaElections.deployed()
   await election.injectProposalNames(['Candidate A', 'Candidate B', 'Candidate C'])
   await election.vote(1)
   await election.winningCandidates.call()
   ```

The migrations deploy only the election contract. The token has to be deployed separately.

## Project structure

```
contracts/            Solidity contracts
migrations/           Deployment scripts
build/contracts/      Compiled contracts and ABIs
truffle-config.js     Compiler and network settings
```

## Project status

This is a demo project from 2022 and is no longer maintained. The election contract was deployed to the Ropsten test network, which has been shut down.

## Known limitations

These contracts are a demo and are **not ready for real use**:

- Anyone can add candidates or create the token supply, because these functions have no owner check.
- `winningCandidates()` can leave second or third place empty when the lead changes while it counts the votes.
- There are no automated tests.

## Author

**Aleksandar Ličanin** – [aleksandarlicanin.com](https://www.aleksandarlicanin.com) · [LinkedIn](https://www.linkedin.com/in/aleksandar-li%C4%8Danin-3aaa21164/)
