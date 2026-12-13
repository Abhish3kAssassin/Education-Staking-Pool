# Education Staking Pool

Stake **LEARN** test tokens, earn a share of the pool’s rewards, and choose how much to give to a school library, computer lab, or scholarship fund. A sponsor reserve matches donations while funds last. Your original stake stays available for withdrawal.

This project began as an unfinished team prototype at the **EDU Chain Hackathon** at Assam down town University in August 2024. The implementation documented here was developed after the event.

> **Educational demo only.** LEARN runs on a local Hardhat blockchain. The optional SOL transfer uses Solana Devnet. All three education projects use demonstration accounts. No real institution receives funds.

## Quick start

Use Node.js 22 or 24 with npm. Extract the project ZIP and open a terminal in the directory containing `package.json`.

```sh
npm ci
npm start
```

Open [the dashboard](http://127.0.0.1:5173). The startup script launches Hardhat on port 8545, compiles and deploys the contracts, then starts Vite on port 5173. The dashboard uses a local test account automatically. You only need a wallet extension for the optional SOL transfer.

Press **Ctrl+C** to stop the demo. Restarting creates a fresh local chain and resets LEARN balances, stakes, and donation totals.

## Try a matched donation

1. Select **Get 1,000 test LEARN**. Each address can use the faucet once per deployment.
2. Enter **100** and select **Approve & stake**. Your available balance drops to 900 LEARN.
3. Select **Advance demo clock by 60 seconds**. This mines a block so you can see the updated rewards immediately.
4. Choose **School library**, set the donation slider to **25%**, and review the split.
5. Select **Claim rewards**. Check the project total to see your donation and the sponsor’s contribution.
6. Enter **100** and select **Withdraw** to recover your original stake. You can also withdraw part of it without losing accrued rewards.

### Where the tokens go

Suppose you have earned exactly **60 LEARN** and the sponsor has enough funds to match your donation.

| Allocation | Calculation | LEARN |
| --- | --- | ---: |
| Rewards you keep | 60 × 75% | 45 |
| Your donation | 60 × 25% | 15 |
| Sponsor contribution | 1 × 15 | 15 |
| **Total received by the library** | **15 + 15** | **30** |

Your 100 LEARN stake remains intact. The actual payout can change between preview and confirmation because the claim transaction mines another block.

## How staking works

The pool distributes **1 LEARN per second across all active stakers**. For example, if you hold 100 of the 400 LEARN staked for an entire minute, you earn 15 LEARN, assuming the reward reserve covers that minute.

| Setting | Value |
| --- | --- |
| Token | Learning Credit (LEARN), ERC-20 with 18 decimals |
| Initial reward reserve | 300,000 LEARN |
| Initial sponsor reserve | 100,000 LEARN |
| Donation range | 0% to 100% of each claim |
| Sponsor match | 1:1, capped at the remaining sponsor reserve |
| Local chain | Hardhat, chain ID 31337 |
| Local accounts | Account 0 is the staker. Accounts 1, 2, and 3 receive project funds. |

The contract records cumulative rewards per staked token. Before a deposit, withdrawal, or claim, it settles the caller’s share using their previous balance. This keeps new deposits from earning past rewards and avoids looping over all stakers.

- Emissions pause while the pool is empty and stop when the reward reserve runs out.
- If the sponsor reserve runs out, donations still reach the selected project.
- Integer division can leave tiny token balances in the contract.
- Use `stake()` for deposits. Direct ERC-20 transfers to the contract do not credit a stake, and the contract has no recovery function.

## Optional SOL contribution

The Solana panel sends native **Devnet SOL** to a wallet address you enter. It operates independently of the Solidity pool. SOL transfers do not earn LEARN, qualify for sponsor matching, or appear in local project totals. The app does not bridge tokens or stake SOL.

1. Enable Solana Devnet in a Phantom test wallet. Get test SOL from the [Solana faucet](https://faucet.solana.com/).
2. Enter a second test wallet address you control and an amount such as `0.01` SOL. The limit is 1 SOL per transfer, with up to nine decimal places. Leave enough test SOL for fees.
3. Select **Review test SOL transfer**. Verify the destination and amount before signing in Phantom.
4. Follow the Solana Explorer receipt to check confirmation. If a transfer is pending, check the receipt before retrying.

The app verifies the Devnet genesis hash before requesting a signature. Never enter a private key or recovery phrase into the dashboard.

## Developer reference

The frontend uses JavaScript, Vite, ethers.js, and @solana/web3.js. The contracts use Solidity 0.8.30 and OpenZeppelin Contracts.

| File | Responsibility |
| --- | --- |
| [EducationPool.sol](contracts/EducationPool.sol) | Stake accounting, reward claims, matching, and project totals |
| [LearnToken.sol](contracts/LearnToken.sol) | ERC-20 token and test faucet |
| [app.js](app.js) | Dashboard state and local contract transactions |
| [solana.js](solana.js) | Devnet validation, SOL transfers, and confirmation |
| [scripts/start.js](scripts/start.js) | Local node, deployment, and frontend startup |
| [scripts/deploy.js](scripts/deploy.js) | Deployment and generation of `public/local.json` |
| [Contract tests](test/pool.cjs) | Balances, reward timing, invalid inputs, claims, and reserve limits |
| [Solana tests](test/solana.cjs) | Offline transaction decoding and input validation |

### Contract calls

| Function | Purpose |
| --- | --- |
| `faucet()` | Collect 1,000 LEARN from the token contract once per address. |
| `stake(amount)` | Deposit approved LEARN in the token’s smallest units. |
| `withdraw(amount)` | Return part or all of the caller’s principal. |
| `earned(user)` | Read the user’s pending rewards. |
| `claim(project, donationBps)` | Distribute all pending rewards. Project IDs are 0 for the library, 1 for the lab, and 2 for scholarships. |
| `projects(id)` | Read the project recipient, cumulative donations, and cumulative matches. |

For example, `claim(0, 2500)` directs 25% of accrued rewards to the library. The contract accepts 0 to 10,000 basis points. The dashboard converts the slider percentage automatically.

### Tests and build

```sh
npm test
npm run build
```

The eight automated tests cover the Solidity pool and offline SOL transaction construction. They do not submit a live Phantom transaction. Use the Devnet walkthrough above to test signing and confirmation.

Run `npm start` at least once before building so the deployment configuration exists. The frontend bundle in `dist/` still needs the corresponding local blockchain running.

For manual startup, run `npm run chain` in one terminal. In a second terminal, run `npm run deploy` followed by `npm run dev`. Use this sequence instead of `npm start` when debugging individual steps.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Startup stops immediately | Check that ports 8545 and 5173 are free and that npm installed the dependencies. |
| Dashboard cannot find the pool | Restart the demo and reload the page. For manual startup, redeploy after restarting Hardhat. |
| Rewards look unchanged | Advance the demo clock. Check that you have an active stake and that rewards remain. |
| Faucet button is disabled | The local account has already collected its allocation. Restarting resets the entire local demo. |
| Phantom does not appear | Use a browser with Phantom enabled and a funded Devnet test wallet. |

## Limitations

The contracts have not been independently audited. Hardhat’s default accounts have publicly known keys, and anyone can create new addresses to collect additional faucet tokens. Keep the node on localhost and use test assets only.
