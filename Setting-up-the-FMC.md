To enable testing and commissioning of the timing system, a timing FPGA mezzanine card (FMC) was designed and fabricated. The FMC has SFP, RJ45/HDMI, and U.FL connectors, and can act as either a timing master or endpoint, depending on the firmware uploaded onto the carrier board FPGA. The carrier board can be either an Enclustra PX3/AX3 or a Digilent Nexsys Video card. There are different firmware images which need to be used depending on which baseboard you have. 

The following instructions will allow you to set up and control the timing FMC. 

## Prerequisites:

### Hardware:

* Timing FMC hosted on an Enclustra Mars PM3 base board with an Enclustra Mars AX3 FPGA module or Digilent Nexsys Video card
* JTAG  cable
* Linux machine (for control and firmware uploads) running Alma9

```
N.B. Certain pc069c assembly builds are not compatible with the Digilent Nexys Video FPGA board.
```

### Firmware 
The FPGA images for each firmware release are stored in an online repository, which can be accessed via the firmware release repository: [DTS firmware releases](https://gitlab.cern.ch/dune-daq/timing/dune-timing-firmware/-/releases), by following the `Images` link labelled `dts_fw_vX.X.X_bitfiles`, where `vX.X.X` represents the desired firmware version.

#### Firmware version choice
Unless advised by the DTS, the latest release of the `DTS` firmware should be used from the online repository.

#### Firmware image choice
This section aims to describe the procedure for identifying the correct firmware image based on the available hardware devices, and required firmware functionality, e.g. master transmitting signal for detector electronics endpoint integration. The section is broken down in 3 parts which describe the mapping between `design`, `FMC`, `FPGA` labels used in the following section, and the available FMC and FPGA baseboard hardware options discussed in the text.

If you are still unsure which image to use after reading this section, please contact the development team via the #timing-integration Slack channel on the DUNE workspace to check which firmware image should be used.

##### `design` key-value pairs
The table below shows the identifiers of the firmware `design` required depending on whether a master or endpoint functionality is needed.

| design | Master block IO | Endpoint block IO | Address map path | firmware image prefix |
|-------|-----|------------|------------|------------|
| boreas| SFP TX/RX | LOCAL RX/TX | ${TIMING_SHARE}/config/etc/addrtab/v7xx/boreas_fmc/top_fmc.xml | boreas_`FMC`_`FPGA`_vX-X-X
| hades  | N/A  | SFP TX/RX | ${TIMING_SHARE}/config/etc/addrtab/v7xx/hades_fmc/top_fmc.xml | hades_`FMC`_`FPGA`_vX-X-X

For example, the firmware image for the `v7.8.0` `boreas` design on `pc069c` + `Digilent Nexys Video` is `boreas_pc069a_nexys_v7-8-0`_sha-8daeb69e_runner-qewjhu31a-project-19909-concurrent-2_260617_1211.tgz found at: [v7.8.0 boreas pc069a nexys image](https://pdts-fw.web.cern.ch/pdts-fw/index.php?p=tags%2Fv7.8.0%2Fpipeline15051939&view=boreas_pc069a_nexys_v7-8-0_sha-8daeb69e_runner-qewjhu31a-project-19909-concurrent-2_260617_1211.tgz).

##### `FMC` key-value pairs
| Key | Value|Notes| 
|-------|-----|-----|
| `pc053d`| FMC board versions pc053d/e| Not compatible with pc053a/b/c which is not supported.|
| `pc069a`  | FMC board versions pc069a/b/c |-|

##### `FPGA` key-value pairs
| Key | Value|Notes| 
|-------|-----|-----|
| `nexys`|Digilent Nexys Video (Artix-7 A200)|-|
| `enclustra`  | Enclustra Mars PM3 baseboard + AX3 (Artix-7 A35) FPGA module |-|

#### Loading firmware
Untar the directory and there will be a list of files including the firmware `.bit` file, and `.mcs` file for FPGA configuration memory programming.
Using Vivado or an alternative method, connect to the JTAG chain and program the FPGA with this firmware bit file. 

### Software

The DUNE DAQ software suite, provides a python-based command line tool, `dtsbutler`, which allows the timing FMC to be configured. The `CLI` is found in the [timing package](https://github.com/DUNE-DAQ/timing), whose version ultimately determines compatibility with a particular firmware release. The link to the correct version of the `timing` package can be found in the `Packages` section of the relevant firmware release. The `Package` link should follow the pattern `dts_fw_vX.X.X_software_timing_vY.Y.Y`. The DUNE DAQ version, vZ.Z.Z, which should be used with `vY.Y.Y` of `timing`, can be found in the `timing` `Release notes`, under `Supported DUNE DAQ version`.

Instructions for setting up a release work area can be found here: https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools/#creating-a-work-area. 

For user convenience, the commands to set up an area with the latest `timing` and corresponding DUNE DAQ release (at time of writing) can be found below:

```
mkdir timing_work # choose your own directory name
cd timing_work
source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
setup_dbt latest
# replace v5.6.0 with vZ.Z.Z as described in text
dbt-create fddaq-v5.6.0-a9 timing_fmc_dune_daq_v560 # choose your own directory name
cd timing_fmc_dune_daq_v560/sourcecode
git clone https://github.com/DUNE-DAQ/timing.git v7.4.0 # replace v7.4.0 with vY.Y.Y as described in text
cd ..
source env.sh
dbt-build
```


> 	You will need access to CVMFS to follow the above instructions. 

## FMC device network configuration
`WARNING`

Unless a specific IP address has been programmed on the FMC, RARP will be used to assign an IP address, i.e. the firwmare will use the Ethers file on the PC to assign IP addresses. You must edit this file to assign the MAC address of the baseboard (coming from the FMC UID) to the IP you wish to assign it to. If you do not have RARP installed then you have to specify the IP via the COM port that the board is plugged into.

`TODO: add PROM programming instructions`
## Setup the connections file

The timing firmware and software use [IPBus](https://ipbus.web.cern.ch/) for communication. For each timing device, an entry needs to be created in what is known as `connections` file (usually named `connections.xml`). This connection entry contains all the information the `timing` software needs to be able to correctly communicate with the `timing` device.

An example of a `connections` file is shown below, containing an entry for the firmware design `boreas` running on an `pc069a/b/c`. Each entry component is discussed in more detail below.

```
	<connections>
  	<connection id="BOREAS"             uri="ipbusudp-2.0://192.168.200.16:50001" address_table="file://${TIMING_SHARE}/config/etc/addrtab/v7xx/boreas_fmc/top_fmc.xml" />
	</connections>
```

### Connection entry components
* `id`: label for device, this is passed as an argument to the `timing` `CLI`, along with the path to the `connections.xml` file
* `uri`: network location of timing device; usually you will just need to edit the IP address following `ipbusudp-2.0://`
* `address_table`: a map of the firmware registers, and their addresses; this is firmware design specific and will the address maps are not compatible with one another


## Configuring the FMC for operation as a timing master
Run the following commands to configure the master block in designs which have one (e.g. `BOREAS`)
```
dtsbutler -c connections.xml io BOREAS reset #configure PLL, reset firmware logic
dtsbutler -c connections.xml mst PRIMARY synctime kSoftware #initialise the timestamp counter with current machine time
```

```
TODO: example command output
```

## Checking the FMC master status
Run the following commands to configure the master block in designs which have one (e.g. `BOREAS`)
```
dtsbutler -c connections.xml io BOREAS clk-status #print status of PLL and other IO components
dtsbutler -c connections.xml mst PRIMARY synctime kSoftware #print registers and counter values in master block
```

```
TODO: example command output
TODO: short text explaining key variables to check
```
## Configuring the endpoint block within a design which has one
Run the following commands to configure the master block in designs which have one (e.g. `hades`)

```
dtsbutler -c connections.xml io HADES reset #configure PLL, reset firmware logic
dtsbutler -c connections.xml ept HADES 0 enable -a 0x2 #enable the endpoint, and configure its address, in this example we use address 0x2
```
 
```
TODO: example command output
```
## Checking the endpoint block status
Check the status of the endpoint.

```
dtsbutler -c connections.xml io HADES clk-status #print status of PLL and other IO components
dtsbutler -c connections.xml ept HADES 0 status #print registers and counter values in endpoint block
```

```
TODO: example command output
TODO: short text explaining key variables to check
```