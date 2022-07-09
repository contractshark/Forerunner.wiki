
### Changeset
`
``patch
 CODE_OF_CONDUCT.md                     |   9 +
 CONTRIBUTING.md                        |  14 +
 LICENSE.TXT                            | 677 +++++++++++++++++++++++++
 NOTICE                                 |   9 +
 README-banxian.md                      |  86 ----
 README.md                              | 348 ++-----------
 README_go-ethereum.md                  | 348 +++++++++++++
 cmd/geth/config.go                     |   3 +
 cmd/geth/main.go                       |   3 +
 cmd/geth/usage.go                      |   3 +
 cmd/utils/flags.go                     |   3 +
 cmpreuse/TraceTrie.go                  |   3 +
 cmpreuse/cmpapply.go                   |   3 +
 cmpreuse/cmppreplay.go                 |   3 +
 cmpreuse/cmpreuse.go                   |   3 +
 cmpreuse/cmptypes/tracerTypes.go       |   3 +
 cmpreuse/cmptypes/types.go             |   3 +
 cmpreuse/realapply.go                  |   3 +
 cmpreuse/reuse.go                      |   3 +
 cmpreuse/reuseTracer.go                |   3 +
 cmpreuse/reuseTracerOpFuncs.go         |   3 +
 cmpreuse/reuseTracerOps.go             |   3 +
 cmpreuse/reuseTracerTransformations.go |   3 +
 cmpreuse/reuseTracerTypes.go           |   3 +
 cmpreuse/reuseTracerWorld.go           |   3 +
 cmpreuse/reuseTrie.go                  |   3 +
```

### core
```
 common/types.go                        |   3 +
 consensus/ethash/consensus.go          |   3 +
 consensus/misc/dao.go                  |   3 +
 core/block_validator.go                |   3 +
 core/blockchain.go                     |   3 +
 core/controller.go                     |   3 +
 core/emulator_hooks.go                 |   3 +
 core/events.go                         |   3 +
 core/exec_time_list.go                 |   3 +
 core/rawdb/accessors_chain.go          |   3 +
 core/rawdb/accessors_indexes.go        |   3 +
 core/rawdb/emulate_chain.go            |   3 +
 core/rawdb/freezer.go                  |   3 +
 core/rawdb/my_test.go                  |   3 +
 core/rawdb/schema.go                   |   3 +
 core/state/database.go                 |   3 +
 core/state/journal.go                  |   3 +
 core/state/rwhook.go                   |   3 +
 core/state/state_object.go             |   3 +
 core/state/statedb.go                  |   3 +
 core/state_processor.go                |   3 +
 core/state_transition.go               |   3 +
 core/tx_list.go                        |   3 +
 core/tx_pool.go                        |   3 +
 core/types/block.go                    |   3 +
 core/types/bloom9.go                   |   3 +
 core/types/gen_tx_json.go              |   3 +
 core/types/transaction.go              |   3 +
 core/types/transaction_test.go         |   3 +
 core/vm/contracts.go                   |   3 +
 core/vm/evm.go                         |   3 +
 core/vm/gas_table.go                   |   3 +
 core/vm/instructions.go                |   3 +
 core/vm/interface.go                   |   3 +
 core/vm/interpreter.go                 |   3 +
 core/vm/memory_table.go                |   3 +
 core/vm/stack.go                       |   3 +
 core/warmerup.go                       |   3 +
```

### Internal 
```
 emulator/async_consumer.go             |   3 +
 eth/protocol.go                        |   3 +
 eth/sync.go                            |   3 +
 internal/ethapi/api.go                 |   3 +
 internal/ethapi/backend.go             |   3 +
 internal/jsre/deps/bindata.go          |   3 +
 les/api_backend.go                     |   3 +
 light/trie.go                          |   3 +
 miner/worker.go                        |   3 +
 node/config.go                         |   3 +
 node/defaults.go                       |   3 +
 node/node.go                           |   3 +
 node/service.go                        |   3 +
```

### optipreplayer
```
 optipreplayer/aggregator.go            |   3 +
 optipreplayer/cache/global.go          |   3 +
 optipreplayer/cache/listen.go          |   3 +
 optipreplayer/cache/log.go             |   3 +
 optipreplayer/cache/preplay.go         |   3 +
 optipreplayer/cache/rpc.go             |   3 +
 optipreplayer/cache/types.go           |   3 +
 optipreplayer/collector.go             |   3 +
 optipreplayer/component.go             |   3 +
 optipreplayer/config/preplay_config.go |   3 +
 optipreplayer/copy.go                  |   3 +
 optipreplayer/executor.go              |   3 +
 optipreplayer/frame.go                 |   3 +
 optipreplayer/listener.go              |   3 +
 optipreplayer/miss_reporter.go         |   3 +
 optipreplayer/obsolete_preplayer.go    |   3 +
 optipreplayer/preplayer.go             |   3 +
 optipreplayer/task_builder.go          |   3 +
 optipreplayer/writer/conn.go           |   3 +
 optipreplayer/writer/file.go           |   3 +
 optipreplayer/writer/util.go           |   3 +
 optipreplayer/writer/writer.go         |   3 +
```
```
 p2p/peer.go                            |   3 +
 p2p/server.go                          |   3 +
 params/config.go                       |   3 +
 params/network_params.go               |   3 +
 reuseverify/reuse_verifier.go          |   3 +
 trie/encoding.go                       |   3 +
 trie/hasher.go                         |   3 +
 trie/secure_trie.go                    |   3 +
 trie/trie.go                           |   3 +
```


 108 files changed, 1391 insertions(+), 403 deletions(-)

```
 create mode 100644 CODE_OF_CONDUCT.md
 create mode 100644 CONTRIBUTING.md
 create mode 100644 LICENSE.TXT
 create mode 100644 NOTICE
 delete mode 100644 README-banxian.md
 create mode 100644 README_go-ethereum.md