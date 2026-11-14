# Assetrix Early Birds test-run report — Maneh

I ran a full test route for the Assetrix Early Birds programme from my test wallet, 0x8740A2eeF3c911b41F55c99e122B9760C12598b3, on Arbitrum Sepolia on 14 November 2026. I checked the route against the testnet guide at assetrix.org/testnet/guide, the protocol pages on assetrix.org covering the protocol, price corridor and redemption process, and White Paper 2.6, including the issuance fee in §6, closing and voting credits in §7.3 and §7.4, and voting in §9.1. The documented answers are in those materials, while each action below is verifiable through its linked transaction.

Before starting, I read the relevant values from the contracts. Backing per token was $0.005946501192767810, the mint price was $0.050374292, the issuance fee rate was 1.4%, the redemption fee was 0.9%, and the remaining test-funds daily allowance was $1,200,000, a shared limit in USD.

I ran the route by calling the protocol contracts directly from my test wallet, using exactly the calls made by the holder account’s buttons. This means every step is verifiable on the explorer. The wallet address above appears as the sender on every linked transaction.

![The test wallet on the explorer, showing the transactions of this run](wallet-transactions.jpg)

*The test wallet on the Arbitrum Sepolia explorer (Blockscout mirror of the same chain data), showing its transactions — the vote, close, redeemPosition, split and mint of this run among them.*

1. I made one draw from the test-funds faucet. It credited 10,000 tUSDC to my wallet, and the shared daily allowance fell by exactly 10,000, from $1,200,000 to $1,190,000, as described in the guide. The transaction is [the test-funds draw](https://sepolia.arbiscan.io/tx/0x19056872d48c98838aeeb5f4f277ff95dc6cdfb8b9619d73086faaa8ecfc367e).

2. I approved the required token amount in [the approval transaction](https://sepolia.arbiscan.io/tx/0xaa33b41b144feff73012cbd00bfb27daf56b620ffe90ad0e5019af904548cc50). I then deposited 1,000 tUSDC, opening position 22 in [the deposit transaction](https://sepolia.arbiscan.io/tx/0x5704f188e1387e7313f11aa0fbcb9dd41f421c44c1fa5506760a02484479a7fe). The position held 985.658716680752812 tUSDC of collateral and 19,561.455455421216534928 ASTRX, with a recorded cost basis of $0.050375163830567718.

The difference from the 1,000 deposited was exactly the two deductions quoted by the contract before signing: the 1.4% issuance fee, equal to 14 tUSDC, and a concentration surcharge of 0.341283319247188 tUSDC (0.0341283319247188%). The recorded cost basis was between the mint price read just before the deposit, $0.050374292, and just after it, $0.050376033, because the Phase 1 curve prices a tranche progressively rather than at one flat price.

3. I split position 22 into two in [the split transaction](https://sepolia.arbiscan.io/tx/0x736ba5fbce7bb1ee896334115e8a85c841baef635b490d2c6bb3c5de65f2103e). This produced positions 23 and 24. Each held exactly half of everything: 492.829358340376406 tUSDC and 9,780.727727710608267464 ASTRX, with the same currency and the same cost basis.

4. I redeemed position 23 in [the redemption transaction](https://sepolia.arbiscan.io/tx/0x4d37f4dfb2fbbfa451de79bde190d27b94f0d502d6d2cf7b3d817f63c4811264). It returned its full collateral of 492.829358340376406 tUSDC, with no fee taken. Redeeming a position pays its own collateral back in full. This differs from basket redemption of tokens, where the 0.9% redemption fee applies.

5. I closed position 24 in [the close transaction](https://sepolia.arbiscan.io/tx/0x2f6c8ae2f5970100995fed70f185cc8ba383ab88a25b934e73e35a7e90799680). The close issued all 9,780.727727710608267464 ASTRX in the position, with nothing withheld. Its cost basis, $0.050375163830567718, stood far above the backing per token, so the close was not dilutive. The voting-credit balance grew by the same 9,780.727727710608267464, as §7.3 and §7.4 describe. The closed collateral moved into the shared pool, and backing per token rose from $0.005946501192767810 to $0.005973382698488138.

6. I spent ten credits voting to keep the redemption fee at its current rung of 0.9% in [the voting transaction](https://sepolia.arbiscan.io/tx/0xdbe1c0840e15c2f93a7017324cd489886c6ee75442f2530c7780ddf546f63535). The current-cycle tally recorded 10 credits for and 0 against. My credit balance fell from 9,780.727727710608267464 to 9,770.727727710608267464. The credits were spent from my voter balance, and no tokens were burned: my ASTRX balance did not change in this step.

The less convenient parts were that withdrawing only part of a position took two transactions, a split first and then the redeem. Checking a vote also took care, because the contract keeps the running tally of the current voting cycle separate from the settled tally of the previous one. The previous cycle’s tally is the wrong place to look for a vote just cast.

At the end, I held 9,492.829358340376406 tUSDC (10,000 drawn, 1,000 deposited, 492.829358340376406 returned), 9,780.727727710608267464 ASTRX and 9,770.727727710608267464 voting credits, with no open positions. The seven transactions cost 0.00003215737569 ETH in gas in total. Every figure quoted by the documents behaved exactly as written, and I found no discrepancy between the documents and the contracts in this run.

#AssetrixEarlyBirds
