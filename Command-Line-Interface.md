```
MSRA ETH TOOLBOX OPTIONS:
  --nodename value                    Node name to identify server
  --silent                            Disable logging
  --logdir value                      Log directory
  --preplay.chainhead                 Enable chainhead driven preplaying
  --preplaydir.chainhead value        Log directory for chainhead driven preplay result (default: "/root/.ethereum/preplaydata/chainhead-driven")
  --cmpreuse                          Enable computation reuse
  --cmpreuse.check                    Enable computation reuse dirty write checking
  --taskbuilder.check                 Enable task builder debug log
  --txapplyperflog                    Enable tx perf measurement and log
  --perflog                           Enable block perf measurement and log
  --cmpreuse.log                      Enable computation reuse result logging
  --cmpreuse.log.dir value            Log directory for computation reuse result (default: "/root/.ethereum/cmpreuse")
  --cacherecord                       Enable cache record
```
```
  --groundrecord                      Enable ground record
  --preplayrecord                     Enable preplay record
  --datalogger value                  Comma separated list of data structures needs being logged
  --dataloggerdir.txpoolsnap value    Log directory for txpool snapshot (default: "/root/.ethereum/logdata/txpoolsnap")
  --dataloggerdir.txpoolio value      Log directory for tx in and out txpool (default: "/root/.ethereum/logdata/txpoolio")
  --dataloggerdir.insertchain value   Log directory for insertchain invoking (default: "/root/.ethereum/logdata/insertchain")
  --delayedBlockStats value           Collect stats about delayed blocks (default = 1, 0 to turn off, 2 for detailed info) (default: 1)
  --preplay                           Enable the Transaction Preplay service
  --feature                           Enable the Feature Collect service
  --reuseverify                       Enable the Reuse Verify service
  --parallelhasher value              The number of goroutines for parallelized hash and commit (default = 0, no parallelism) (default: 0)
  --parallelbloom                     Enable pipelined bloom creation
```
```
  --emulatordir value                 Emulator data directory, shared by Emulator Logger and Emulate Mode (default: "/root/.ethereum/emulatorLog")
  --emulatorlogger                    Enable the Emulator Logger service
  --emulatefrom value                 Enable the Emulate Mode, and set its start block (exclusive) (default: 9271712)
  --emulatefile value                 The log file for emulate mode to read, relative to emulatordir
  --generateemulatorlogfrom value     Generate emulator log from the given block number (inclusive) (default: 9271712)
  --generateemulatorlogto value       Generate emulator log to the given block number (exclusive) (default: 9271812)
  --parallelizereuse                  Parallelize reuse and real apply when apply (enable only when reuse mode)
  --warmupmissdetail                  Classify warmup miss of address and key by detail
  --reportmissdetail                  Report transactions' miss detail
  --reusetracer.check                 Enable reuse tracer checking
  --selfish                           Ignore GetNodeDataMsg for performance measurement
  --single-future                     Preplay in single future mode
```
```
  --no-trace                          Turn off trace
  --no-memoization                    Turn off memoization
  --no-warmuper                       Close warmuper during preplay
  --no-overmatching                   Close over matching during preplay
  --no-reuse                          Disable computation reuse in process
  --add-fastpath                      add mix/rw-tree before trace
  --detailtime                        measure detail time consumption in reuse
  --statefrom value                   print all state from the given block number (default: 0)
  --anconfigurl value                 TOML file from web to config allied nodes