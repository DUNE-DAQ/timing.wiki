## Vertical Drift COLDBOX (VDC)

### timing master and HSI
* `hardware`: AIDA 2020 TLU
    * UID/MAC: 54:10:ec:bb:94:26
    * IP : 10.73.137.84
    * JTAG : `Digilent/25163300153FA` connected to `np04-srv-030`
    * Control: np04 network
    * Location : VDC DAQ rack (near VDC)
* `firmware`: Boreas @ 50 MHz, https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=mr%2F41%2Fpipeline3141171&view=boreas_tlu_50_mhz_mr41_sha-7bc88600_runner-slu9p8x4-project-19909-concurrent-15_211019_1227.tgz
* `software`: `timing` - `v5.6.1`, `timinglibs` - `v1.3.1` (`DUNE DAQ v2.8.1`)
* `IPBus connection entry`: `PROD_MASTER_VDC`, `<connection id="PROD_MASTER_VDC"   uri="ipbusudp-2.0://10.73.137.84:50001"   address_table="file://${TIMING_SHARE}/config/etc/addrtab/v610/boreas_tlu/top_tlu.xml" />`
* `cold-start hardware layer configuration commands`: 
    1. `pdtbutler io PROD_MASTER_VDC reset` 
    2. `pdtbutler mst PROD_MASTER_VDC synctime`
* `reloading firmware`
    1. `ssh np04-srv-030.cern.ch`
    2. `source /nfs/sw/timing/tools/ipbb_env.sh`
    3. `wget https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=mr%2F41%2Fpipeline3141171&view=boreas_tlu_50_mhz_mr41_sha-7bc88600_runner-slu9p8x4-project-19909-concurrent-15_211019_1227.tgz`
    4. `tar -xf boreas_tlu_50_mhz_mr41_sha-7bc88600_runner-slu9p8x4-project-19909-concurrent-15_211019_1227.tgz`
    5. `ipb-prog vivado program 53FA boreas_tlu_50_mhz_mr41_sha-7bc88600_runner-slu9p8x4-project-19909-concurrent-15_211019_1227/boreas_tlu_50_mhz.bit`


## Horizontal Drift COLDBOX (HDC)

### timing master
* `hardware`: PC059 (fanout) board
    * UID/MAC: d8:80:39:d9:80:cf
    * IP : 192.168.200.32
    * JTAG : `Digilent/210299A1F4CB` connected to `np04-onl-001`
    * Control: np04-srv-012 timing network
    * Location : DAQ barrack
* `firmware`: Ouroboros @ 50 MHz, https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=tags%2Fv6.1.0%2Fpipeline3153701&view=ouroboros_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-17_211022_1208.tgz
* `software`: `timing` - `v5.6.1`, `timinglibs` - `v1.3.1` (`DUNE DAQ v2.8.1`)
* `IPBus connection entry`: `TERTIARY`, `<connection id="TERTIARY"          uri="ipbusudp-2.0://192.168.200.32:50001" address_table="file://${TIMING_SHARE}/config/etc/addrtab/v610/ouroboros_pc059/top_pc059.xml" />`
* `cold-start hardware layer configuration commands`: 
    1. `pdtbutler io TERTIARY reset` 
    2. `pdtbutler mst TERTIARY synctime`
* `reloading firmware`
    1. `ssh np04-onl-001.cern.ch`
    2. `source /nfs/sw/timing/tools/ipbb_env.sh`
    3. `wget https://pdts-fw.web.cern.ch/pdts-fw/ci/tags/v6.1.0/pipeline3153701/ouroboros_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-17_211022_1208.tgz`
    4. `tar -xf ouroboros_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-17_211022_1208.tgz`
    5. `ipb-prog vivado program F4CB ouroboros_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-17_211022_1208/ouroboros_pc059_50_mhz.bit`

## NP02 SSPs

### timing master
* `hardware`: PC059 (fanout) board
    * UID/MAC: d8:80:39:d9:24:91
    * IP : 192.168.200.67
    * JTAG : `Digilent/2516330014E4A` connected to `np04-onl-001`
    * Control: np04-srv-012 timing network
    * Location : DAQ barrack
* `firmware`: Fanout @ 50 MHz, https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=tags%2Fv6.1.0%2Fpipeline3153701&view=fanout_0_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-10_211022_1213.tgz
* `software`: `timing` - `v5.6.1`, `timinglibs` - `v1.3.1` (`DUNE DAQ v2.8.1`)
* `IPBus connection entry`: `PROD_FANOUT_2`, `<connection id="PROD_FANOUT_2"     uri="ipbusudp-2.0://192.168.200.67:50001" address_table="file://${TIMING_SHARE}/config/etc/addrtab/v610/fanout_pc059/top.xml" />`
* `cold-start hardware layer configuration commands`: 
    1. `pdtbutler io PROD_FANOUT_2 reset --fanout-mode 1` 
    2. `pdtbutler mst PROD_FANOUT_2 synctime`
* `reloading firmware`
    1. `ssh np04-onl-001.cern.ch`
    2. `source /nfs/sw/timing/tools/ipbb_env.sh`
    3. `wget https://pdts-fw.web.cern.ch/pdts-fw/ci/tags/v6.1.0/pipeline3153701/fanout_0_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-10_211022_1213.tgz`
    4. `tar -xf fanout_0_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-10_211022_1213.tgz`
    5. `ipb-prog vivado program 4E4A fanout_0_pc059_50_mhz_v6-1-0_sha-f1459b78_runner-slu9p8x4-project-19909-concurrent-10_211022_1213/fanout_0_pc059_50_mhz.bit`