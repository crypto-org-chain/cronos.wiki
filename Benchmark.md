https://github.com/crypto-org-chain/cronos/tree/main/testground

## Multiple Validators

1. Batch Simple Transfer

    <details><summary>Options</summary>

    ```json
    {
      "validators": 3,
      "fullnodes": 0,
      "validator_generate_load": true,
      "num_accounts": 2400,
      "num_txs": 100,
      "batch_size": 100,
      "num_idle": 20,
      "config_patch": {
        "mempool": {
          "size": 10000
        },
        "consensus": {"timeout_commit": "20ms"}
      },
      "app_patch": {
        "mempool":{"max-txs": -1},
        "evm": {
          "block-stm-pre-estimate": false
        }
      },
      "genesis_patch": {
        "consensus": {
          "params": {
            "block": {
              "max_gas": "363000000"
            }
          }
        }
      }
    }
    ```

    </details>
    <details><summary>Cluster Result</summary>

      https://github.com/crypto-org-chain/cronos-testground/actions/runs/11433485496

      Average TPS from block 8 to 47: `7166.666666666667`.
      ```
      block 2 0 2024-10-21 05:03:13 0
      block 3 0 2024-10-21 05:03:14 0.0
      block 4 0 2024-10-21 05:03:15 0.0
      block 5 0 2024-10-21 05:03:15 0.0
      block 6 0 2024-10-21 05:03:16 0.0
      block 7 17200 2024-10-21 05:03:16 8600.0
      block 8 17200 2024-10-21 05:05:06 309.9099099099099
      block 9 17200 2024-10-21 05:05:08 456.6371681415929
      block 10 17200 2024-10-21 05:05:10 603.5087719298245
      block 11 17200 2024-10-21 05:05:12 593.1034482758621
      block 12 17200 2024-10-21 05:05:13 9828.57142857143
      block 13 17200 2024-10-21 05:05:16 8600.0
      block 14 17200 2024-10-21 05:05:18 8600.0
      block 15 17200 2024-10-21 05:05:20 8600.0
      block 16 17200 2024-10-21 05:05:22 7644.444444444444
      block 17 17200 2024-10-21 05:05:23 9828.57142857143
      block 18 17200 2024-10-21 05:05:27 7644.444444444444
      block 19 17200 2024-10-21 05:05:31 6254.545454545455
      block 20 17200 2024-10-21 05:05:34 5733.333333333333
      block 21 17200 2024-10-21 05:05:36 5292.307692307692
      block 22 17200 2024-10-21 05:05:38 6254.545454545455
      block 23 17200 2024-10-21 05:05:41 6880.0
      block 24 17200 2024-10-21 05:05:43 7644.444444444444
      block 25 17200 2024-10-21 05:05:45 7644.444444444444
      block 26 17200 2024-10-21 05:05:47 7644.444444444444
      block 27 17200 2024-10-21 05:05:48 9828.57142857143
      block 28 17200 2024-10-21 05:05:51 8600.0
      block 29 17200 2024-10-21 05:05:55 6880.0
      block 30 17200 2024-10-21 05:06:04 4047.0588235294117
      block 31 17200 2024-10-21 05:06:06 3822.222222222222
      block 32 17200 2024-10-21 05:06:08 4047.0588235294117
      block 33 17200 2024-10-21 05:06:11 4300.0
      block 34 17200 2024-10-21 05:06:13 7644.444444444444
      block 35 17200 2024-10-21 05:06:14 8600.0
      block 36 17200 2024-10-21 05:06:16 8600.0
      block 37 17200 2024-10-21 05:06:18 9828.57142857143
      block 38 17200 2024-10-21 05:06:21 8600.0
      block 39 17200 2024-10-21 05:06:26 5733.333333333333
      block 40 17200 2024-10-21 05:06:28 5733.333333333333
      block 41 17200 2024-10-21 05:06:30 5733.333333333333
      block 42 17200 2024-10-21 05:06:32 6254.545454545455
      block 43 17200 2024-10-21 05:06:34 8600.0
      block 44 17200 2024-10-21 05:06:37 7644.444444444444
      block 45 17200 2024-10-21 05:06:38 8600.0
      block 46 17200 2024-10-21 05:06:40 8600.0
      block 47 17200 2024-10-21 05:06:42 8600.0
      block 48 14800 2024-10-21 05:06:50 5107.692307692308
      block 49 0 2024-10-21 05:06:52 3514.285714285714
      block 50 0 2024-10-21 05:06:53 2461.5384615384614
      block 51 0 2024-10-21 05:06:54 1233.3333333333333
      ```

    </details>
    <details><summary>M3-MBP Docker Result</summary>

      ```
      block 2 0 2024-10-21 01:52:11 0
      block 3 0 2024-10-21 01:52:12 0.0
      block 4 0 2024-10-21 01:52:12 0.0
      block 5 0 2024-10-21 01:52:13 0.0
      block 6 17200 2024-10-21 01:52:14 5733.333333333333
      block 7 17200 2024-10-21 01:52:21 3822.222222222222
      block 8 17200 2024-10-21 01:52:35 2243.478260869565
      block 9 17200 2024-10-21 01:52:36 2991.304347826087
      block 10 17200 2024-10-21 01:52:38 2866.6666666666665
      block 11 17200 2024-10-21 01:52:39 3822.222222222222
      block 12 17200 2024-10-21 01:52:40 13760.0
      block 13 17200 2024-10-21 01:52:41 13760.0
      block 14 17200 2024-10-21 01:52:43 13760.0
      block 15 17200 2024-10-21 01:52:44 13760.0
      block 16 17200 2024-10-21 01:52:45 13760.0
      block 17 17200 2024-10-21 01:52:47 11466.666666666666
      block 18 17200 2024-10-21 01:52:48 13760.0
      block 19 16400 2024-10-21 01:52:49 13600.0
      ```

    </details>

## Single Validator

1. Batch Simple Transfer

   <details><summary>Options</summary>

      ```json
      {
        "validators": 1,
        "fullnodes": 0,
        "validator_generate_load": true,
        "num_accounts": 8000,
        "num_txs": 100,
        "batch_size": 100,
        "num_idle": 20,
        "config_patch": {
          "mempool": {
            "size": 10000
          },
          "consensus": {"timeout_commit": "20ms"}
        },
        "app_patch": {
          "mempool":{"max-txs": -1},
          "evm": {
            "block-stm-pre-estimate": false
          }
        },
        "genesis_patch": {
          "consensus": {
            "params": {
              "block": {
                "max_gas": "363000000"
              }
            }
          }
        }
      }
      ```

    </details>
    <details><summary>Cluster Result</summary>

    https://github.com/crypto-org-chain/cronos-testground/actions/runs/11434438714

    </details>
    <details><summary>M3-MBP Native Result</summary>
    <details>

1. Batch ERC20 Transfer

   <details><summary>Options</summary>

      ```json
      {
        "validators": 1,
        "fullnodes": 0,
        "validator_generate_load": true,
        "num_accounts": 8000,
        "num_txs": 100,
        "batch_size": 100,
        "num_idle": 20,
        "tx_type": "erc20-transfer",
        "config_patch": {
          "mempool": {
            "size": 10000
          },
          "consensus": {"timeout_commit": "20ms"}
        },
        "app_patch": {
          "mempool":{"max-txs": -1},
          "evm": {
            "block-stm-pre-estimate": false
          }
        },
        "genesis_patch": {
          "consensus": {
            "params": {
              "block": {
                "max_gas": "363000000"
              }
            }
          }
        }
      }
      ```
   </details>