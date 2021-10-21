## Vertical Drift COLDBOX (VDC)

### timing master and HSI
* `hardware`: AIDA 2020 TLU
    * MAC: 54:10:ec:bb:94:26
    * IP : 10.73.137.84
    * JTAG : np04-srv-030
    * Control: np04 network
    * Location : VDC DAQ rack (near VDC)
* `firmware`: Boreas @ 50 MHz, https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=mr%2F41%2Fpipeline3141171&view=boreas_tlu_50_mhz_mr41_sha-7bc88600_runner-slu9p8x4-project-19909-concurrent-15_211019_1227.tgz
* `IPBus connection entry`: `PROD_MASTER_VDC`, `<connection id="PROD_MASTER_VDC"   uri="ipbusudp-2.0://10.73.137.84:50001"   address_table="file://${TIMING_SHARE}/config/etc/addrtab/v610/boreas_tlu/top_tlu.xml" />`