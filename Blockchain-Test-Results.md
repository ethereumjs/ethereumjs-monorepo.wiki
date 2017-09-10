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
| bcInvalidHeaderTest    | 2017-09-10 | 88 | 86 | 2 | ✖ |
| bcMultiChainTest       | 2017-09-08 | 36 | 18  | 18 | ✖ |
| bcRandomBlockhashTest  | 2017-09-08 | 384 | 362 | 22 | ✖ |
| bcStateTests           | 2017-09-10 | 32 | 24 | 8 | ✖ |
| bcTotalDifficultyTest  | 2017-09-08 | 40 | 40 | 0 | ✓ |
| bcUncleHeaderValiditiy | 2017-09-08 | 112 | 110 | 2 | ✖ |
| bcUncleTest            | 2017-09-08 | 96 | 96 | 0 | ✓ |
| bcValidBlockTest       | 2017-09-08 | 80 | 78 | 2 | ✖ |
| bcWalletTest           |            | | | | UNKNOWN |



## wip/metropolis Branch

| Folder                 | Date       | Total | Pass | Fail | Status |
| ---------------------- |:----------:| -----:| -----:| -----:| -----:|
| TransitionTests        |            |    | | | UNKNOWN |
| bcBlockGasLimitTest    |            |    | | | UNKNOWN |
| bcExploitTest          |            |    | | | UNKNOWN |
| bcForgedTest           |            | | | | UNKNOWN |
| bcForkStressTest       |            | | | | UNKNOWN |
| bcGasPricerTest        |            | | | | UNKNOWN |
| bcInvalidHeaderTest    |            | | | | UNKNOWN |
| bcMultiChainTest       |            | | | | UNKNOWN |
| bcRandomBlockhashTest  |            | | | | UNKNOWN |
| bcStateTests           |            | | | | UNKNOWN |
| bcTotalDifficultyTest  |            |    | | | UNKNOWN |
| bcUncleHeaderValiditiy |            | | | | UNKNOWN |
| bcUncleTest            |            | | | | UNKNOWN |
| bcValidBlockTest       |            |    | | | UNKNOWN |
| bcWalletTest           |            | | | | UNKNOWN |


Folders with test cases can be run with:

```
node ./tests/tester -b --dir='bcBlockGasLimitTest'`
```

Note: This only works once https://github.com/ethereumjs/ethereumjs-vm/pull/193 is merged.

``GeneralStateTests`` sub folder is not included in the table above. Please feel free to post test results anyway, will add a new table row.