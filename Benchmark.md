https://github.com/crypto-org-chain/cronos/tree/main/testground

## Multiple Validators

1. Batch Simple Transfer

    <details><summary>Options</summary>

    ```json
    {
      "validators": 3,
      "fullnodes": 0,
      "validator_generate_load": true,
      "num_accounts": 800,
      "num_txs": 100,
      "batch_size": 100,
      "num_idle": 20,
      "config_patch": {
        "mempool": {
          "size": 10000
        },
        "consensus": {"timeout_commit": "200ms"}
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
    <details><summary>Cluster Result</summary>Peek a boo!</details>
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
          "consensus": {"timeout_commit": "200ms"}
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
    <details><summary>Cluster Result</summary>Peek a boo!</details>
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