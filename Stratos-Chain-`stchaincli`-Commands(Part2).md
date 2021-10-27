
## Register Module

### Transactions


#### -[`create-resource-node`](#-create-resource-node)

Create a new resource node

```shell
Usage:
  stchaincli tx register create-resource-node [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for delegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"440467"},"msgs":[{"type":"register/MsgCreateResourceNode","value":{"network_id":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-resource4","identity":"","website":"","security_contact":"","details":""},"node_type":"1: computation"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3 --trust-node
height: 6
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"pub_key","value":"eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_resource_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: pub_key
      value: eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_resource_node
    - key: module
      value: register
info: ""
gaswanted: 440467
gasused: 438155
tx:
  msg:
  - network_id: sds://resourcenode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-resource4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: '1: computation'
  fee:
    amount: []
    gas: 440467
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      T1QrJ9VfhDjud3tu8Ql4ge/6CdOJAY2s4LpVoUVo5E5reNaEGBCwsBbKXH1qvKnAXV6mVl
      yAXKQ5BqT7DCEqxQ==
  memo: ""
timestamp: "2021-09-21T18:04:31Z"
```

Check if the new resource node in the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "14",
    "result": [
        {
            "network_id": "sds://resourcenode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resource4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "1: computation",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
    ...
      ]
}
```

</details>

<br>

#### -[`update-resource-node`](#-update-resource-node)

Update a resource node info

```shell
Usage:
  stchaincli tx register update-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-resource-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-type int             The value of node_type is determined by the three node types('storage', 'database'', and 'computation') and their arbitrary combinations.
                                  Suppose, we define:
                                        computation     = 1,
                                        database        = 2,
                                        storage         = 4,
                                  Then, their combinations:
                                        computation && database                         = 1 + 2 = 3,
                                        computation && storage                          = 1 + 4 = 5,
                                        database && storage                             = 2 + 4 = 6,
                                        computation && database && storage              = 1 + 2 + 4 = 7,
                                  As a result, the value of node_type should be one of the following digits:
                                        1:  "computation",
                                        2:  "database",
                                        3:  "computation/database",
                                        4:  "storage",
                                        5:  "computation/storage",
                                        6:  "database/storage",
                                        7:  "computation/database/storage"
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=7 --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"355375"},"msgs":[{"type":"register/MsgUpdateResourceNode","value":{"network_id":"sds://resourceNode1","description":{"moniker":"sds-resourceNode4","identity":"","website":"","security_contact":"","details":""},"node_type":"7","network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: "" 
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7 --trust-node
height: 338
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_resource_node"},{"key":"module","value":"register"}]},{"type":"update_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_resource_node
    - key: module
      value: register
  - type: update_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 355375
gasused: 354093
tx:
  msg:
  - network_id: sds://resourceNode1
    description:
      moniker: sds-resourceNode4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: "7"
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 355375
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      0WxDQ9a1CowrgSwjUHw9aVLResnfAyJ2Rn7f/VbeLXQjgaOh5qwuMkiYvHHtlljwdcrJj3
      R0zeOKoxNRVbOrLw==
  memo: ""
timestamp: "2021-09-21T19:47:44Z"
```

Check if the new resource node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "363",
    "result": [
        {
            "network_id": "sds://resourceNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resourceNode4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "7",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
        ...
      ]
}
```

</details>

<br>


#### -[`remove-resource-node`](#-remove-resource-node)

remove a resource node

```shell
Usage:
  stchaincli tx register remove-resource-node <resource_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-resource-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"345418"},"msgs":[{"type":"register/MsgRemoveResourceNode","value":{"resource_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1 --trust-node
height: 801
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: 0C08B8ABAA8A061094A9A7EE01
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_resource_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-38568376"},{"key":"unbonding_mature_time","value":"2021-09-21T22:32:24-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_resource_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-38568376"
    - key: unbonding_mature_time
      value: "2021-09-21T22:32:24-04:00"
info: ""
gaswanted: 345418
gasused: 344226
tx:
  msg:
  - resource_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 345418
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZKyB9BFHP+6eyOmZ5rKOwvEd/+zpDnlH80iQfp4SPhBdgUcJnjf3KIYfGjKQL/taylCTcF
      I54k9yuZy4j1s+bQ==
  memo: ""
timestamp: "2021-09-22T02:32:05Z"

```

Check if the resource node has benn removed from the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
  "height": "832",
  "result": [
    {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode2",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
      },
      "suspend": false,
      "status": 2,
      "tokens": "200000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode2",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode3",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Agogj/9LY3N9ZGRg+rkjMQgTRaJ6u7apKePI6TCX8NUY"
      },
      "suspend": false,
      "status": 2,
      "tokens": "30000000000",
      "owner_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "description": {
        "moniker": "sds://resourceNode3",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "4",
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```

</details>

<br>


#### -[`create-indexing-node`](#-create-indexing-node)

Create a new indexing node

```shell
Usage:
  stchaincli tx register create-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for create-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --pubkey string             The Bech32 encoded PubKey of the node
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"429140"},"msgs":[{"type":"register/MsgCreateIndexingNode","value":{"network_id":"sds://newIndexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-newIndexingNode1","identity":"","website":"","security_contact":"","details":""}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D --trust-node
height: 6
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_indexing_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_indexing_node
    - key: module
      value: register
info: ""
gaswanted: 429140
gasused: 426918
tx:
  msg:
  - network_id: sds://newIndexingNode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-newIndexingNode1
      identity: ""
      website: ""
      security_contact: ""
      details: ""
  fee:
    amount: []
    gas: 429140
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZPhZ0OOf8jr/8EwenTcRUO2S2h3D+EcBOpq5te/0cgF+xnA6snUYqqumubU/ycAqHzFUpN
      wM0lGrBlMZQaM+qQ==
  memo: ""
timestamp: "2021-09-22T13:16:42Z"
```

</details>
<br>

#### -[`indexing_node_reg_vote`](#-indexing_node_reg_vote)

Indexing nodes vote for the registration of a new indexing node

Note: a newly created indexing node needs 7 days to be voted by other active indexing nodes

```shell
Usage:
  stchaincli tx register indexing_node_reg_vote [flags]

Flags:
  -a, --account-number uint                The account number of the signing account (offline mode only)
  -b, --broadcast-mode string              Transaction broadcasting mode (sync|async|block) (default "sync")
      --candidate-network-address string    (default "The network address of the candidate PP node")
      --candidate-owner-address string      (default "The owner address of the candidate PP node")
      --dry-run                            ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                        Fees to pay along with transaction; eg: 10uatom
      --from string                        Name or address of private key with which to sign
      --gas string                         gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float               adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string                  Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                      Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                               help for indexing_node_reg_vote
      --indent                             Add indent to JSON response
      --keyring-backend string             Select keyring's backend (os|file|test) (default "os")
      --ledger                             Use a connected Ledger device
      --memo string                        Memo to send along with transaction
      --node string                        <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --opinion                            Opinion of the vote for the registration of Indexing node.
  -s, --sequence uint                      The sequence number of the signing account (offline mode only)
      --trust-node                         Trust connected full node (don't verify proofs for responses) (default true)
      --voter-network-address string        (default "The address of the PP node that made the vote.")
  -y, --yes                                Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34 --trust-node
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Here, we add up one more indexing node voting

```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user
0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 374807
{"chain_id":"test-chain","account_number":"0","sequence":"3","fee":{"amount":[],"gas":"374807"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: CEA81289CA8D4CE88CF902F6A6F0256436A03598E7FDD2EC9919F5B3DC0D218C
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check if the new indexing node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "59",
    "result": [
        {
            "network_id": "sds://newIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 0,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-newIndexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T12:59:17.716682594Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`update-indexing-node`](#-update-indexing-node)

Update indexing node info

```shell
Usage:
  stchaincli tx register update-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
gas estimate: 361570
{"chain_id":"test-chain","account_number":"0","sequence":"4","fee":{"amount":[],"gas":"361570"},"msgs":[{"type":"register/MsgUpdateIndexingNode","value":{"network_id":"sds://updatedIndexingNode1","description":{"moniker":"sds://indexingNode2","identity":"","website":"","security_contact":"","details":""},"network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ../stchaincli query tx 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83 --trust-node
height: 386
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_indexing_node"},{"key":"module","value":"register"}]},{"type":"update_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_indexing_node
    - key: module
      value: register
  - type: update_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 361570
gasused: 360288
tx:
  msg:
  - network_id: sds://updatedIndexingNode1
    description:
      moniker: sds://indexingNode2
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 361570
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      OtQSVTPs40pf5IfnY0KTmok73fkJywj9HUFM+Tb8mnINoWnmnk3K4+SNuniIZKptnf8+kZ
      j+Q/wGzp+ZoA1nGA==
  memo: ""
timestamp: "2021-09-22T13:48:29Z"

```

Check if the new indexing node info has been modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "387",
    "result": [
        {
            "network_id": "sds://updatedIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode2",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T13:16:47.931105673Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`remove-indexing-node`](#-remove-indexing-node)

Remove an indexing node

```shell
Usage:
  stchaincli tx register remove-indexing-node <indexing_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-indexing-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 339643
{"chain_id":"test-chain","account_number":"0","sequence":"5","fee":{"amount":[],"gas":"339643"},"msgs":[{"type":"register/MsgRemoveIndexingNode","value":{"indexing_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44 --trust-node
height: 434
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: 0C08B0EAAC8A0610C6FACE9C03
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_indexing_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-1002777777"},{"key":"unbonding_mature_time","value":"2021-09-22T09:52:48-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_indexing_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-1002777777"
    - key: unbonding_mature_time
      value: "2021-09-22T09:52:48-04:00"
info: ""
gaswanted: 339643
gasused: 338361
tx:
  msg:
  - indexing_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 339643
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      BKyLQlxYbntV2r0bVUzsb7LTMER62NNuJO5dtZLUYIFAbXzs6vUrYf0wZtIwbnsTw89saz
      ian5XAjsx/9fLe2g==
  memo: ""
timestamp: "2021-09-22T13:52:29Z"

```

Check if the indexing node has been removed from the indexing-node list using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "451",
    "result": [
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>

### Queries

#### [`get-resource-nodes`](#get-resource-nodes)

Query all resource nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-resource-nodes [flags]

Flags:
      --details string            The node's (optional) details
      --height int                Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                      help for get-resource-nodes
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
      --trust-node                Trust connected full node (don't verify proofs for responses)
      --website string            The node's (optional) website
```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'
```

Query by moniker:

```shell
stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

#### [`get-indexing-nodes`](#get-indexing-nodes)

Query all indexing nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-indexing-nodes [flags]

Flags:
      --height int          Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                help for get-indexing-nodes
      --indent              Add indent to JSON response
      --ledger              Use a connected Ledger device
      --moniker string      (optional) The name of the node
      --network-id string   (optional) The network id of the node
      --node string         <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node          Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-indexing-nodes --network-id="sds://indexingNode1;sds://indexingNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --network-id="sds://indexingNode0;sds://indexingNode0" --trust-node
'[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

Query by moniker:

```shell
stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1;sds://indexingeNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1" --trust-node
'[{"network_id":"sds://indexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"},"suspend":false,"status":2,"tokens":"20000000000","owner_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","description":{"moniker":"sds://indexingNode1","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

***

## Sds Module

### Transactions

#### -[`upload`](#-upload)

Create and sign a file upload tx

```shell
Usage:
  stchaincli tx sds upload [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --file-hash string         Hash of uploaded file
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for upload
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
      --uploader string          Uploader of file
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
./stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
{"chain_id":"test-chain","account_number":"1","sequence":"0","fee":{"amount":[],"gas":"346363"},"msgs":[{"type":"sds/MsgFileUpload","value":{"file_hash":"AQofwLgt07A1O1npA4juorc97sqHKVW0FOvJns0+PB8=","reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","uploader":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
./stchaincli query tx 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF --trust-node
height: 2250
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"FileUpload","attributes":[{"key":"reporter","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"uploader","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"file_hash","value":"010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f"}]},{"type":"message","attributes":[{"key":"action","value":"FileUploadTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: FileUpload
    attributes:
    - key: reporter
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: uploader
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: file_hash
      value: 010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f
  - type: message
    attributes:
    - key: action
      value: FileUploadTx
    - key: module
      value: sds
info: ""
gaswanted: 346363
gasused: 345204
tx:
  msg:
  - file_hash:
    - 1
    - 10
    - 31
    - 192
    - 184
    - 45
    - 211
    - 176
    - 53
    - 59
    - 89
    - 233
    - 3
    - 136
    - 238
    - 162
    - 183
    - 61
    - 238
    - 202
    - 135
    - 41
    - 85
    - 180
    - 20
    - 235
    - 201
    - 158
    - 205
    - 62
    - 60
    - 31
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    uploader: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 346363
  signatures:
  - |
    pubkey: stpub1addwnpepqw8sjp3pf30c2vefcrf9ccckhkrhyttrnzqfss7put0hjqn239v56mfh4x4
    signature: !!binary |
      jqRzHFN1tpxYFq+WQ+C+6JPAit+PLC1Lo80LUPS5kl4o4V6s7VLALtjgVlP3WWnxXd3vwL
      dI8am241lM3cO0GQ==
  memo: ""
timestamp: "2021-09-22T17:38:42Z"
```

</details>

<br>

#### -[`prepay`](#-prepay)

Create and sign a prepay tx

```shell
Usage:
  stchaincli tx sds prepay <from_address> <coins> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for prepay
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind#  ./stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 325912
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"325912"},"msgs":[{"type":"sds/MsgPrepay","value":{"sender":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","coins":[{"denom":"ustos","amount":"9000000000000"}]}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02 --trust-node
height: 1629
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"Prepay","attributes":[{"key":"reporter","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"coins","value":"9000000000000ustos"},{"key":"purchased","value":"346151175213"}]},{"type":"message","attributes":[{"key":"action","value":"SdsPrepayTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: Prepay
    attributes:
    - key: reporter
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: coins
      value: 9000000000000ustos
    - key: purchased
      value: "346151175213"
  - type: message
    attributes:
    - key: action
      value: SdsPrepayTx
    - key: module
      value: sds
info: ""
gaswanted: 325912
gasused: 324630
tx:
  msg:
  - sender: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    coins:
    - denom: ustos
      amount: "9000000000000"
  fee:
    amount: []
    gas: 325912
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      Kqa1HFhkl6xcLjt/Seqq0Ue3vD7dw6DrS//W8OyoKw4u1DnPs0m3QIpYqDtiw8ZxnvkwTr
      tv7qkOQWL5sdANmg==
  memo: ""
timestamp: "2021-09-22T16:07:48Z"

```

</details>

<br>

### Queries:

#### [`upload`](#upload)

Query uploaded file info by hash

```shell
Usage:
  stchaincli query sds upload <file_hash> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for upload
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
"FileInfo:{\n\t\tHeight:\t\t\t\t2250\n  \t\tReporter:\t\t\tst1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya\n  \t\tUploader:\t\t\tst1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml\n\t}"
```

</details>

<br>


#### [`prepay`](#prepay)

Query balance of prepayment in volume Pool

```shell
Usage:
  stchaincli query sds prepay <acct_addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for prepay
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
"9000000000000"

```

</details>

<br>

***

## Pot Module

### Transactions

#### -[`foundation-deposit`](#-foundation-deposit)
Deposit to foundation account


```shell
Usage:
  stchaincli tx pot foundation-deposit [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for foundation-deposit
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --gas=auto
```

Output:
```shell
root@f38e5afe8a41:/stchaind# ./stchaincli tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --gas=auto
gas estimate: 323098
{"chain_id":"test-chain-localnet","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"323098"},"msgs":[{"type":"pot/MsgFoundationDeposit","value":{"amount":{"denom":"ustos","amount":"400000000000000"},"from":"st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@f38e5afe8a41:/stchaind# ./stchaincli q tx 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55 --trust-node
height: 30
txhash: 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"foundation_deposit","attributes":[{"key":"amount","value":"400000000000000ustos"}]},{"type":"message","attributes":[{"key":"action","value":"foundation_deposit"},{"key":"module","value":"pot"},{"key":"sender","value":"st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: foundation_deposit
    attributes:
    - key: amount
      value: 400000000000000ustos
  - type: message
    attributes:
    - key: action
      value: foundation_deposit
    - key: module
      value: pot
    - key: sender
      value: st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x
info: ""
gaswanted: 323098
gasused: 321810
tx:
  msg:
  - amount:
      denom: ustos
      amount: "400000000000000"
    from: st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x
  fee:
    amount: []
    gas: 323098
  signatures:
  - |
    pubkey: stpub1addwnpepq0zdev3ejdpxaz8gvwuhxdqa9ca72n4y0efefnwhkv0x2qp6jx6vv7npy4l
    signature: !!binary |
      Urj9WfI4EokrSyotvcVezUz0g9bCaAVK3h0IHvykWzYs8+e+ieZnQohXFAsEJYo8ygmSU9
      GxdFvMafBfscrI1g==
  memo: ""
timestamp: "2021-10-04T16:29:06Z"
```
</details>
<br>

#### -[`report`](#-report)

Create and sign a pot volume report tx

```shell
Usage:
  stchaincli tx pot report [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --epoch string             the epoch when this PoT message reported.
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for report
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --nodes-volume string      a string of KEY-VALUE pairs. The KEY is 'node_address' and the VALUE is the proof of traffic of this node
      --reference string          the hash used as a reference to this PoT report
      --reporter-addr string     the node address of reporter
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
gas estimate: 596984
{"chain_id":"test-chain","account_number":"0","sequence":"7","fee":{"amount":[],"gas":"596984"},"msgs":[{"type":"pot/MsgVolumeReport","value":{"nodes_volume":[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}],"reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","report_epoch":"1","report_reference":"100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F","reporter_owner":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB --trust-node
height: 1786
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"volume_report"},{"key":"module","value":"pot"},{"key":"sender","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"}]},{"type":"volume_report","attributes":[{"key":"total_consumed_ozone","value":"500000000.000000000000000000"},{"key":"report_reference","value":"31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"},{"key":"report_epoch","value":"1"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: volume_report
    - key: module
      value: pot
    - key: sender
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
  - type: volume_report
    attributes:
    - key: total_consumed_ozone
      value: "500000000.000000000000000000"
    - key: report_reference
      value: "31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"
    - key: report_epoch
      value: "1"
info: ""
gaswanted: 596984
gasused: 594702
tx:
  msg:
  - nodes_volume:
    - node_address: st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
      node_volume: "500000000"
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    report_epoch: "1"
    report_reference: 100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F
    reporter_owner: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 596984
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      WhACsa5AnAdTl6MKUZLt0FuVOvg0DKLk8s6MCRv6J6ggFm5QzbXIVijtPd15nhRsgKmtBi
      T4+GX+7XXfmWo4fA==
  memo: ""
timestamp: "2021-09-22T16:34:54Z"
```

check volume report using query command

```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

Also, we can get a concise response from REST API

```http request
http://127.0.0.1:1317/pot/report/epoch/1
```
Response:
```json
{
    "height": "1819",
    "result": {
        "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
        "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
    }
}
```

</details>

<br>

#### -[`withdraw`](#-withdraw)

withdraw POT reward

```shell
Usage:
  stchaincli tx pot withdraw [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-address string      The address of the node to withdraw
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 331105
{"chain_id":"test-chain","account_number":"0","sequence":"10","fee":{"amount":[],"gas":"331105"},"msgs":[{"type":"pot/MsgWithdraw","value":{"amount":{"denom":"ustos","amount":"100"},"node_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784 --trust-node
height: 1875
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw"},{"key":"module","value":"pot"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"withdraw","attributes":[{"key":"amount","value":"100ustos"},{"key":"node_address","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"owner_address","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: withdraw
    - key: module
      value: pot
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: withdraw
    attributes:
    - key: amount
      value: 100ustos
    - key: node_address
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: owner_address
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
info: ""
gaswanted: 331105
gasused: 329823
tx:
  msg:
  - amount:
      denom: ustos
      amount: "100"
    node_address: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 331105
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      t0S0KQ+VPoq1ZqNfUvOB46i30xjJ/yKSmoBlQ58BrA4a+b3IDEZiQDvkv7D2rhKse8JjwR
      QOtYdPL113+vXV+A==
  memo: ""
timestamp: "2021-09-22T16:55:23Z"

```

</details>

<br>

### Query:

#### [`report`](#report)

Query volume report by epoch

```shell
Usage:
  stchaincli query pot report [flags]

Flags:
      --epoch string   the epoch when this PoT message reported.
      --height int     Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help           help for report
      --indent         Add indent to JSON response
      --ledger         Use a connected Ledger device
      --node string    <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node     Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

</details>

<br>

***
