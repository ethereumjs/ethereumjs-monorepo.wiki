Results on master (9/19/2017): https://gist.github.com/jwasinger/996d5c68c53695083747fcb1d684aeb1

Results for running blockchain tests, feel free to add new results to the table.

## master Branch

| Folder                 | Date       | Total | Pass | Fail | Status |
| ---------------------- |:----------:| -----:| -----:| -----:| -----:|
| TransitionTests        |            |    | | | UNKNOWN |
| bcBlockGasLimitTest    | 2017-09-08 | 24 | 24 | 0 | ✓ |
| bcExploitTest          | 2017-09-08 | 16 | 16 | 0 | ✓ |
| bcForgedTest           | 2017-09-08 | 0  | 0  | 0 | ✓ |
| bcForkStressTest       | 2017-09-08 | 8  | 8  | 0 | ✓ |
| bcGasPricerTest        | 2017-09-08 | 12 | 12 | 0 | ✓ |
| bcInvalidHeaderTest    | 2017-09-10 | 88 | 86 | 2 | ✖ (3) |
| bcMultiChainTest       | 2017-09-10 | 36 | 34  | 2 | ✖ (2) |
| bcRandomBlockhashTest  | 2017-09-08 | 384 | 362 | 22 | ✖ (6) |
| bcStateTests           | 2017-09-13 | 32 | 24 | 8 | ✖ (1) |
| bcTotalDifficultyTest  | 2017-09-08 | 40 | 40 | 0 | ✓ |
| bcUncleHeaderValiditiy | 2017-09-08 | 112 | 110 | 2 | ✖ (5) |
| bcUncleTest            | 2017-09-08 | 96 | 96 | 0 | ✓ |
| bcValidBlockTest       | 2017-09-13 | 80 | 78 | 2 | ✖ (4) |
| bcWalletTest           |            | | | | UNKNOWN |

Failing test cases:

1) BLOCKHASH_Bounds, OOGStateCopyContainingDeletedContract, blockhashTests, suicideCoinbase
2) ChainAtoChainB_BlockHash
3) GasLimitHigherThan2p63m1
4) RecallSuicidedContractInOneBlock
5) gasLimitLTGasUsageUncle
6) randomStatetest218BC, randomStatetest240BC, randomStatetest255BC,...

## wip/metropolis Branch
#Blockchain test results 9/12/2017: https://gist.github.com/jwasinger/6972f35e916fb462e72cd3e81b4b1dd1
#Blockchain test results 9/19/2017: https://gist.github.com/holgerd77/8931567b9e3447db71b2a43c4e045b4c

| Folder                 | Date       | Total | Pass | Fail | Status |
| ---------------------- |:----------:| -----:| -----:| -----:| -----:|
| TransitionTests        |            |    | | | UNKNOWN |
| bcBlockGasLimitTest    | 2017-09-18 | 24 | 24 | 0 | ✓ |
| bcExploitTest          | 2017-09-18 | 16 | 16 | 0 | ✓ |
| bcForgedTest           | 2017-09-18 | 0  | 0  | 0 | ✓ |
| bcForkStressTest       | 2017-09-18 | 8  | 8  | 0 | ✓ |
| bcGasPricerTest        | 2017-09-18 | 12 | 10 | 2 | ✖ (1) |
| bcInvalidHeaderTest    | 2017-09-18 | 88 | 86 | 2 | ✖ |
| bcMultiChainTest       | 2017-09-18 | 36 | 34  | 2 | ✖ |
| bcRandomBlockhashTest  | 2017-09-18 | 384 | 362 | 22 | ✖ |
| bcStateTests           | 2017-09-18 | 32 | 24 | 8 | ✖ |
| bcTotalDifficultyTest  | 2017-09-18 | 40 | 38 | 2 | ✖ (2) |
| bcUncleHeaderValiditiy |            | | | | UNKNOWN |
| bcUncleTest            |            | | | | UNKNOWN |
| bcValidBlockTest       |            |    | | | UNKNOWN |
| bcWalletTest           |            | | | | UNKNOWN |

1) RPC_API_Test
2) sideChainWithNewMaxDifficultyStartingFromBlock3AfterBlock4

Folders with test cases can be run with:

```
node ./tests/tester -b --dir='bcBlockGasLimitTest'
```

Note: This only works once https://github.com/ethereumjs/ethereumjs-vm/pull/193 is merged.

``GeneralStateTests`` sub folder is not included in the table above. Please feel free to post test results anyway, will add a new table row.