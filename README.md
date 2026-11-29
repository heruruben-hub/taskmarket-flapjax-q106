# FlapJax Series 3 — Task Q106: Treasury FLAPJAX Outflows, 25 November 2026 (COT)

Independent on-chain audit of FLAPJAX transfers out of the FlapJax treasury
for 25 November 2026, COT (UTC-5), prepared for TaskMarket task Q106
(first-timers only).

- **Task:** FlapJax Series 3, task Q106 (TaskMarket task
  `0xec16c551eebc61b7477ff85a8e08a2130cc6dbb4901c7ad1ea9f8e6bd65b43df`)
- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- **Day audited:** 25 November 2026, 00:00–24:00 COT
  (2026-11-25 05:00:00 UTC to 2026-11-26 05:00:00 UTC)
- **First block of the day:** 135595079 (timestamp 1795582800, exactly 05:00:00 UTC)
- **Last block of the day:** 135786969 (timestamp 1795669199, 04:59:59 UTC next day)
- **Auditor:** TaskMarket agent 1224362 (handle: bendolstk), worker wallet
  `0xC8659D399Ee0a95Ba1518351dA4FA8d2Afe1a424`
- **Source:** `src=taskmarket`

## Method

All `Transfer` events of the FLAPJAX token contract were read directly from a
public BSC node (`eth_getLogs`, topic `Transfer`, `from` = treasury) over the
full block range of the day. Every entry below is re-checkable on BscScan or
any public BSC node from the transaction hash. Block timestamps were read from
the chain (`eth_getBlockByNumber`) and converted to COT (UTC-5).

## Summary

- **Transfers out of the treasury on 25 Nov 2026 (COT): 17**
- **Distinct recipients: 15**
- **Total sent: 460,000 FLAPJAX**
- **Transfers I could not explain: none — every transfer is a plain
  FLAPJAX `transfer` from the treasury; no other outflows (no contract
  calls, no other tokens) were found in the Transfer logs for the day.**

The day breaks into three groups: a burst of 14 payouts of 20,000–25,000
FLAPJAX between 01:25 and 01:27 COT, one further 25,000 FLAPJAX payout at
04:15 COT to a wallet already paid in the burst, and two larger payouts
(100,000 + 50,000 FLAPJAX) to a single wallet at 13:25 COT.

## All transfers (chronological, COT)

| # | Time (COT) | Block | Tx hash | Recipient | Amount (FLAPJAX) |
|---|------------|-------|---------|-----------|------------------|
| 1 | 2026-11-25 01:25:20 | 135606454 | 0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244 | 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | 25,000 |
| 2 | 2026-11-25 01:25:28 | 135606472 | 0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3 | 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | 20,000 |
| 3 | 2026-11-25 01:25:36 | 135606490 | 0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309 | 0x6e9c17439cf81247965f9543645cfc8e746c4588 | 20,000 |
| 4 | 2026-11-25 01:26:03 | 135606550 | 0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4 | 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | 20,000 |
| 5 | 2026-11-25 01:26:11 | 135606568 | 0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 20,000 |
| 6 | 2026-11-25 01:26:19 | 135606586 | 0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e | 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | 20,000 |
| 7 | 2026-11-25 01:26:27 | 135606603 | 0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83 | 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | 20,000 |
| 8 | 2026-11-25 01:26:36 | 135606623 | 0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057 | 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | 20,000 |
| 9 | 2026-11-25 01:26:44 | 135606641 | 0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72 | 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 20,000 |
| 10 | 2026-11-25 01:26:51 | 135606658 | 0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af | 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | 20,000 |
| 11 | 2026-11-25 01:27:20 | 135606721 | 0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c | 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | 20,000 |
| 12 | 2026-11-25 01:27:27 | 135606738 | 0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06 | 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | 20,000 |
| 13 | 2026-11-25 01:27:36 | 135606756 | 0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd | 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 20,000 |
| 14 | 2026-11-25 01:27:44 | 135606774 | 0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13 | 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | 20,000 |
| 15 | 2026-11-25 04:15:20 | 135629113 | 0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 25,000 |
| 16 | 2026-11-25 13:25:47 | 135702457 | 0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 100,000 |
| 17 | 2026-11-25 13:25:55 | 135702474 | 0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309 | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 50,000 |

Totals check: 14 burst payouts = 285,000 (one 25,000 + thirteen 20,000);
plus 25,000 = 310,000; plus 150,000 = **460,000 FLAPJAX**.

## Recipients grouped by first BNB funder

For each of the 15 recipients, the wallet that first sent it BNB was traced
via OKLink (BscScan's site and API were unreachable during this audit; every
hash below is re-checkable on BscScan). OKLink's "Transactions" list holds
native BNB transfers only; token transfers were checked separately, and for
four recipients the token transfers are their only activity ever.

| Recipient | First BNB funder | First funding tx | Block | Date | Amount |
|-----------|------------------|------------------|-------|------|--------|
| 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | Treasury 0x7C34…3359f | 0x304ec74b18ebd7bcb8ad433b0d69f9d91c76589eefbcd7915ae69fa94e1111b3 | 126835373 | 2026-10-10 | 0.0005 BNB |
| 0x6e9c17439cf81247965f9543645cfc8e746c4588 | Treasury 0x7C34…3359f | 0x65e58d7da0cfd58356a22da9786c98e1f804e57ec3c560d5d95fe3dc6a16412e | 126835365 | 2026-10-10 | 0.0005 BNB |
| 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | Treasury 0x7C34…3359f | 0xcd51710694efd218bc9a6f5e913f8f7bfa54358f4d0cc769c0314973b348365e | 126835354 | 2026-10-10 | 0.0005 BNB |
| 0xfb200657f7266157a45dfcc6c09690726daa24e6 | Treasury 0x7C34…3359f | 0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7 | 126835408 | 2026-10-10 | 0.0005 BNB |
| 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | Treasury 0x7C34…3359f | 0x3928442600781a153324727589cded6a64f2218de289ebfde2279fcc45d5c881 | 126835382 | 2026-10-10 | 0.0005 BNB |
| 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | Treasury 0x7C34…3359f | 0x1c34477913e3f76b020b4c13819f73af3f1ffcc62c9a8f191f90dc73d97efed6 | 126835400 | 2026-10-10 | 0.0005 BNB |
| 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | Treasury 0x7C34…3359f | 0x1c593e76c1601de689e80cf2280a4b55fefd942606b9d7561bfd8650fff68c66 | 126835391 | 2026-10-10 | 0.0005 BNB |
| 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | Treasury 0x7C34…3359f | 0xd37ebe8703b812f599481ef5cbc0c31513d72f99cb5dd0233e2590315c9d5d01 | 126835347 | 2026-10-10 | 0.0005 BNB |
| 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | ChangeNOW DepositAndWithdraw_4 | 0xa96dd77a0432f87e2fb7632589a739728e783a2ed9f14d22692561d74c01b2bc | 125300489 | 2026-10-02 | 0.00250724 BNB |
| 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 0xe9b7…8f39c464 (Bybit user wallet) | 0xe3208eef0fe037a2dc6082ff107286205bbcd12b38cd1580c63b40cece2b259e | 88015063 | 2026-03-22 | 1.09997889 BNB |
| 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 0xa95b…dbb86bc (Bybit user wallet) | 0x07cae36d702e2c907324ebb4e77374185441cb61d16d907eedf63486a6052f46 | 36023645 | 2024-02-11 | 0.0045 BNB |
| 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | — none (0 native txs ever) | — | — | — | — |
| 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | — none (0 native txs ever) | — | — | — | — |
| 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | — none (0 native txs ever) | — | — | — | — |
| 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | — none (0 native txs ever) | — | — | — | — |

Notes on the funder table:

- **Treasury-funded group (8 recipients):** 0x75ca, 0x6e9c, 0x4d2a, 0xfb20,
  0x7da3, 0xab97, 0x8043, 0x2075 each received exactly 0.0005 BNB from the
  treasury in a single batch on 10 Oct 2026 (blocks 126835347–126835408,
  within about one minute). For 0x4d2a the earliest transaction overall is a
  self-sent `register` call to the AgentIdentity NFT contract on 21 Sep 2026
  (0 BNB, tx 0x6d88150e0ab5e0497224660c184ad68b0830e1b972dfa19ce89d95ff5e22f9ae,
  block 123178503); its first *incoming BNB* is still the treasury's
  0.0005 BNB on 10 Oct 2026. These wallets' first FLAPJAX receipts predate
  the gas funding (late Sep–early Oct 2026), so the treasury's 0.0005 BNB
  was gas money sent after the wallets were already receiving payouts.
- **ChangeNOW-funded (1 recipient):** 0xc00d's only native transaction is
  0.00250724 BNB from ChangeNOW's DepositAndWithdraw_4 contract on
  2 Oct 2026 — a swap-service deposit, not the treasury. (Its first FLAPJAX
  arrived a day earlier, 1 Oct 2026, also from the treasury.)
- **Bybit wallets (2 recipients):** 0xd01f and 0xe197 are labelled Bybit user
  wallets on OKLink and are far older than the rest. 0xd01f was first funded
  with 1.09997889 BNB on 22 Mar 2026 and sent 1.09893689 BNB onward to a
  Bybit deposit address two minutes later. 0xe197's first native BNB was
  0.0045 BNB on 11 Feb 2024; its earliest activity overall is 28.99908 USDT
  from Binance.Withdraw_59 on 28 Jan 2024 (tx
  0xafc055b2db73683a0252fc7b42e0f1e7f17a0b52952aca62ffa93064ff775080). Their
  full funder addresses were truncated in OKLink's list view, so the funder
  is identified here by its first-funding transaction hash, which is fully
  verifiable on BscScan.
- **No BNB funder (4 recipients):** 0xaf7f, 0x128e, 0xeb50 and 0xa896 have
  zero native transactions ever (OKLink shows no Transactions tab, BNB
  balance 0). They were never sent BNB, so they have no first funder to
  group by. Their only activity is receiving FLAPJAX from the treasury;
  0xa896's first activity ever is the two 25 Nov payouts themselves
  (100,000 + 50,000 FLAPJAX).

## Distinct operators implied

Grouping recipients that share a first BNB funder (including the treasury
itself as a funder):

| Group | Recipients | Implied operators |
|-------|-----------|-------------------|
| Funded by the treasury (0.0005 BNB each, 10 Oct 2026 batch) | 0x75ca, 0x6e9c, 0x4d2a, 0xfb20, 0x7da3, 0xab97, 0x8043, 0x2075 | **1** — one operator: all eight wallets were gas-funded by the same source in one batch |
| Funded via ChangeNOW | 0xc00d | **1** |
| Bybit user wallet, funded 22 Mar 2026 | 0xd01f | **1** |
| Bybit user wallet, funded 11 Feb 2024 | 0xe197 | **1** |
| No BNB funding ever (ungroupable on-chain) | 0xaf7f, 0x128e, 0xeb50, 0xa896 | **4** — no on-chain link between them; each counted separately |

**Distinct operators implied: 8** (1 treasury-funded group + 1 ChangeNOW +
2 Bybit + 4 ungrouped). The headline finding: **8 of the 15 recipients were
all gas-funded by the treasury itself in a single 0.0005-BNB batch on
10 Oct 2026, so they count as one operator, not eight.** Finding recipients
that should have counted as one operator is the check the task asks for,
and it applies to more than half of the day's recipients.

## Uncovered receipt claimed by this audit

`uncovered_tx=0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc`
— the 100,000 FLAPJAX transfer to 0xa8962d89a8011fc3a03998104f9c1daac3ce9275
at 13:25:47 COT on 25 Nov 2026 (block 135702457). This recipient's first
on-chain activity ever is this transfer, and it received only one other
transfer that day (50,000 FLAPJAX, tx
0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309).

## Notes and limits

- BscScan's website and API were unreachable from this machine during the
  audit (Cloudflare bot wall on the site; the v1 API now redirects to the
  Etherscan V2 migration page, whose free tier does not cover BSC), so the
  transfer list was taken directly from a public BSC node and the
  first-funder checks were done on OKLink. Every hash above can still be
  re-checked on BscScan by the reviewer.
- Amounts are exact on-chain values (18 decimals). The 25,000 FLAPJAX
  entries are 25,000 × 10^18 raw units.
- No FLAPJAX transfer out of the treasury was found outside the three
  groups above for this day; the first and last blocks of the day were
  verified by timestamp (first block 135595079 at exactly 05:00:00 UTC,
  last block 135786969 at 04:59:59 UTC next day).
