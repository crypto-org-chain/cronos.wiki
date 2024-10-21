https://github.com/crypto-org-chain/cronos/tree/main/testground

### Multiple Validators

1. Batch Transactions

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

    Results:
    <details><summary>Cluster</summary>Peek a boo!</details>
    <details><summary>M3 mbp</summary>Peek a boo!</details>

### Single Validator

## Laptop

### Single Validator
