# Awesome NAS

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-nas?label=last%20update)](README.md)
![Repositories](https://img.shields.io/badge/repositories-110-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-nas?color=blue)](https://github.com/abordage/awesome-nas/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-79,380-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-nas)](LICENSE)

**Automated. Curated. Ranked.**

NAS operating systems, vendor tools, storage stacks, and related utilities. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

The list selects live projects by topic and activity. Repository code, dependencies, and behavior are not checked for security or vulnerabilities. Evaluate a project yourself before installing or connecting it.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

<details>
<summary>Contents</summary>

- [Operating Systems](#operating-systems)
- [Synology](#synology)
  - [DSM](#synology--dsm)
  - [Packages](#synology--packages)
  - [Drivers](#synology--drivers)
  - [Loaders](#synology--loaders)
  - [Clients](#synology--clients)
- [TrueNAS](#truenas)
- [Unraid](#unraid)
- [OpenMediaVault](#openmediavault)
- [QNAP](#qnap)
- [Storage](#storage)
- [Other Hardware](#other-hardware)

</details>


## Operating Systems

- Builds FnNAS images for Amlogic, Allwinner, and Rockchip boards [ophub/fnnas](https://github.com/ophub/fnnas) ☆`3,550`
- Turns a Pi, old PC, or VM into storage for retro computers [retronas/retronas](https://github.com/retronas/retronas) ☆`1,447`
- Configures Debian as a NAS with shares, RAID, and Docker [kekylin/debnas](https://github.com/kekylin/debnas) ☆`1,194`
- Modular OS for small home servers and homelabs [mos-nas/mos-releases](https://github.com/mos-nas/mos-releases) ☆`726`
- Linux NAS built on Btrfs [rockstor/rockstor-core](https://github.com/rockstor/rockstor-core) ☆`610`
- NAS appliance on NixOS and bcachefs [nasty-project/nasty](https://github.com/nasty-project/nasty) ☆`475`
- Notes on replicating Unraid features with Linux tools [TheLinuxGuy/free-unraid](https://github.com/TheLinuxGuy/free-unraid) ☆`113`
- Sets up a NAS on a Raspberry Pi [timoknapp/rpi-nas](https://github.com/timoknapp/rpi-nas) ☆`87`
- Registry of Rock-on apps for Rockstor [rockstor/rockon-registry](https://github.com/rockstor/rockon-registry) ☆`50`
- Kiwi-ng config that builds Rockstor installers [rockstor/rockstor-installer](https://github.com/rockstor/rockstor-installer) ☆`49`
## Synology


<a id="synology--dsm"></a>
**DSM**

- Adds drives to the DSM compatible-drive database [007revad/Synology_HDD_db](https://github.com/007revad/Synology_HDD_db) ☆`6,092`
- Runs DSM inside a Docker container [vdsm/virtual-dsm](https://github.com/vdsm/virtual-dsm) ☆`4,054`
- Creates an M.2 volume on a Synology NAS [007revad/Synology_M2_volume](https://github.com/007revad/Synology_M2_volume) ☆`1,463`
- Installs Video Station on DSM 7.2.2 and later [007revad/Video_Station_for_DSM_722](https://github.com/007revad/Video_Station_for_DSM_722) ☆`1,274`
- Moves DSM packages between volumes [007revad/Synology_app_mover](https://github.com/007revad/Synology_app_mover) ☆`1,177`
- Patches face recognition in Synology Photos [jinlife/Synology_Photos_Face_Patch](https://github.com/jinlife/Synology_Photos_Face_Patch) ☆`857`
- Allows volumes on third-party M.2 drives [007revad/Synology_enable_M2_volume](https://github.com/007revad/Synology_enable_M2_volume) ☆`796`
- Cloudflare DDNS for DSM 7 and SRM [mrikirill/SynologyDDNSCloudflareMultidomain](https://github.com/mrikirill/SynologyDDNSCloudflareMultidomain) ☆`535`
- Enables dedup on unsupported SSDs and models [007revad/Synology_enable_Deduplication](https://github.com/007revad/Synology_enable_Deduplication) ☆`350`
- Updates Docker on Synology to a newer release [telnetdoogie-labs/synology-docker](https://github.com/telnetdoogie-labs/synology-docker) ☆`288`
- Shows SMART test progress and drive attributes [007revad/Synology_SMART_info](https://github.com/007revad/Synology_SMART_info) ☆`155`
- Manages shared-folder permissions in DSM [XPEnology-Community/SimplePermissionManager](https://github.com/XPEnology-Community/SimplePermissionManager) ☆`170`
- Installs Homebrew and base packages on DSM [MrCee/Synology-Homebrew](https://github.com/MrCee/Synology-Homebrew) ☆`137`
- Installs transcoding modules on DS425+ and DS225+ [007revad/Transcode_for_x25](https://github.com/007revad/Transcode_for_x25) ☆`130`
- Enables M.2 PCIe cards on unsupported models [007revad/Synology_enable_M2_card](https://github.com/007revad/Synology_enable_M2_card) ☆`117`
- Reads Synology drives on a regular computer [007revad/Synology_Recover_Data](https://github.com/007revad/Synology_Recover_Data) ☆`100`
- Enables IPv6 on the Container Manager bridge [007revad/Synology_ContainerManager_IPv6](https://github.com/007revad/Synology_ContainerManager_IPv6) ☆`93`
- Enables an unsupported expansion unit [007revad/Synology_enable_eunit](https://github.com/007revad/Synology_enable_eunit) ☆`82`
- Reinstalls the same DSM version without data loss [007revad/Synology_DSM_reinstall](https://github.com/007revad/Synology_DSM_reinstall) ☆`69`
- Clears a critical drive error so DSM accepts it [007revad/Synology_Clear_Drive_Error](https://github.com/007revad/Synology_Clear_Drive_Error) ☆`66`
- Installs Debian 13 on selected Plus models [rylos/synodeb](https://github.com/rylos/synodeb) ☆`60`
- Backs up and exports DSM configuration [007revad/Synology_Config_Backup](https://github.com/007revad/Synology_Config_Backup) ☆`57`
- Exports container settings as JSON files [007revad/Synology_Docker_Export](https://github.com/007revad/Synology_Docker_Export) ☆`53`
- Switches SHR and RAID Group and enables RAID F1 [007revad/Synology_SHR_switch](https://github.com/007revad/Synology_SHR_switch) ☆`50`
- Backs up Plex data on DSM 6 and DSM 7 [007revad/Synology_Plex_Backup](https://github.com/007revad/Synology_Plex_Backup) ☆`48`
- Reads Synology CPU temperature over SSH [007revad/Synology_CPU_temperature](https://github.com/007revad/Synology_CPU_temperature) ☆`43`
- Removes core dumps left by crashed processes [007revad/Synology_Cleanup_Coredumps](https://github.com/007revad/Synology_Cleanup_Coredumps) ☆`42`
- DSM 7 package for browsing system logs [toafez/LogAnalysis](https://github.com/toafez/LogAnalysis) ☆`57`
- Scripts that make the DSM command line usable [wkoszek/synology](https://github.com/wkoszek/synology) ☆`55`

<a id="synology--packages"></a>
**Packages**

- Cross-builds native packages for Synology NAS [SynoCommunity/spksrc](https://github.com/SynoCommunity/spksrc) ☆`3,243`
- CSI driver that provisions volumes from a Synology NAS [SynologyOpenSource/synology-csi](https://github.com/SynologyOpenSource/synology-csi) ☆`714`
- Package repository server for SynoCommunity [SynoCommunity/spkrepo](https://github.com/SynoCommunity/spkrepo) ☆`213`
- Self-hosted SPK repository for DSM 7 [tbc0309/sspks-imnks](https://github.com/tbc0309/sspks-imnks) ☆`100`
- Helm chart for the Synology CSI driver [christian-schlichtherle/synology-csi-chart](https://github.com/christian-schlichtherle/synology-csi-chart) ☆`69`

<a id="synology--drivers"></a>
**Drivers**

- DSM driver for Realtek USB 2.5GbE adapters [bb-qq/r8152](https://github.com/bb-qq/r8152) ☆`3,177`
- NVIDIA driver for DiskStation models [pdbear/syno_nvidia_gpu_driver](https://github.com/pdbear/syno_nvidia_gpu_driver) ☆`340`

<a id="synology--loaders"></a>
**Loaders**

- Redpill recovery loader for DSM on ordinary PCs [RROrg/rr](https://github.com/RROrg/rr) ☆`8,901`
- Redpill loader for DSM 7.x on x86-64 hardware [AuxXxilium/arc](https://github.com/AuxXxilium/arc) ☆`3,644`
- DSM app that manages the Arc loader [AuxXxilium/arc-control](https://github.com/AuxXxilium/arc-control) ☆`85`
- Utilities for XPEnology setups [AuxXxilium/arc-utils](https://github.com/AuxXxilium/arc-utils) ☆`82`

<a id="synology--clients"></a>
**Clients**

- Python wrapper around the DSM API [N4S4/synology-api](https://github.com/N4S4/synology-api) ☆`618`
- Node.js wrapper and CLI for the DSM REST API [kwent/syno](https://github.com/kwent/syno) ☆`326`
- CLI that audits and repairs DSM 7 from the terminal [akari-sora/synology-nas-cli](https://github.com/akari-sora/synology-nas-cli) ☆`161`
- Decrypts Synology Cloud Sync files [anojht/synology-cloud-sync-decrypt-tool](https://github.com/anojht/synology-cloud-sync-decrypt-tool) ☆`143`
- Reads a Hyper Backup archive without the NAS [YordiLorenzo/hbkit](https://github.com/YordiLorenzo/hbkit) ☆`89`
## TrueNAS

- Middleware for TrueNAS CORE, Enterprise, and SCALE [truenas/middleware](https://github.com/truenas/middleware) ☆`2,636`
- CSI driver for TrueNAS and other storage [democratic-csi/democratic-csi](https://github.com/democratic-csi/democratic-csi) ☆`1,355`
- Web interface for TrueNAS [truenas/webui](https://github.com/truenas/webui) ☆`553`
- Build system for TrueNAS SCALE [truenas/scale-build](https://github.com/truenas/scale-build) ☆`524`
- Docker Compose app catalog for TrueNAS [truenas/apps](https://github.com/truenas/apps) ☆`432`
- Serves TrueNAS block storage to Proxmox VE [truenas/truenas-proxmox-plugin](https://github.com/truenas/truenas-proxmox-plugin) ☆`485`
- Spins down TrueNAS disks after idle time [ngandrass/truenas-spindown-timer](https://github.com/ngandrass/truenas-spindown-timer) ☆`424`
- App charts catalog for TrueNAS SCALE [truenas/charts](https://github.com/truenas/charts) ☆`345`
- Documentation hub for TrueNAS [truenas/documentation](https://github.com/truenas/documentation) ☆`202`
- FreeBSD base used by TrueNAS CORE [truenas/os](https://github.com/truenas/os) ☆`237`
- Exports SCALE metrics to Prometheus [Supporterino/truenas-graphite-to-prometheus](https://github.com/Supporterino/truenas-graphite-to-prometheus) ☆`218`
- CSI driver for TrueNAS storage [truenas/truenas-csi](https://github.com/truenas/truenas-csi) ☆`131`
- Python bindings for libzfs [truenas/py-libzfs](https://github.com/truenas/py-libzfs) ☆`98`
- Ansible collection for managing TrueNAS [arensb/ansible-truenas](https://github.com/arensb/ansible-truenas) ☆`113`
- ZFS replication used by TrueNAS [truenas/zettarepl](https://github.com/truenas/zettarepl) ☆`87`
- Python wrapper around smartctl [truenas/py-SMART](https://github.com/truenas/py-SMART) ☆`98`
- Websocket client and midclt for TrueNAS [truenas/api_client](https://github.com/truenas/api_client) ☆`73`
- Updates TrueNAS apps on a schedule [marvinvr/truenas-auto-update](https://github.com/marvinvr/truenas-auto-update) ☆`56`
- Fan control and maintenance scripts for TrueNAS [dak180/TrueNAS-Scripts](https://github.com/dak180/TrueNAS-Scripts) ☆`63`
## Unraid

- Moves files between disks in an Unraid array [jbrodriguez/unbalance](https://github.com/jbrodriguez/unbalance) ☆`260`
- Community Applications templates for Unraid [selfhosters/unRAID-CA-templates](https://github.com/selfhosters/unRAID-CA-templates) ☆`211`
- Builds recovery docs from a live Unraid host [stephondoestech/unraid-config-guardian](https://github.com/stephondoestech/unraid-config-guardian) ☆`171`
- Manages Unraid over GraphQL through MCP tools [dinglebear-ai/unraid](https://github.com/dinglebear-ai/unraid) ☆`158`
- API, Connect, and UI for Unraid [unraid/api](https://github.com/unraid/api) ☆`125`
- Simplified Chinese translation of the Unraid UI [unraid/lang-zh_CN](https://github.com/unraid/lang-zh_CN) ☆`113`
- Tailscale plugin that works with the array stopped [dkaser/unraid-tailscale](https://github.com/dkaser/unraid-tailscale) ☆`109`
- REST, Prometheus, and MCP control of Unraid [tinkerologie/unraid-management-agent](https://github.com/tinkerologie/unraid-management-agent) ☆`87`
- Backs up Unraid containers, VMs, and ZFS datasets [tinkerologie/vault](https://github.com/tinkerologie/vault) ☆`69`
- Grafana and InfluxDB monitoring stack for Unraid [testdasi/grafana-unraid-stack](https://github.com/testdasi/grafana-unraid-stack) ☆`90`
- Docker templates maintained for Unraid [unraid/docker-templates](https://github.com/unraid/docker-templates) ☆`46`
- REST metrics API for Unraid dashboards [NebN/unraid-simple-monitoring-api](https://github.com/NebN/unraid-simple-monitoring-api) ☆`67`
- Converts Community Applications templates to Compose [llalon/unraid-plugin-composerize](https://github.com/llalon/unraid-plugin-composerize) ☆`54`
## OpenMediaVault

- Network-attached storage based on Debian [openmediavault/openmediavault](https://github.com/openmediavault/openmediavault) ☆`7,172`
- SnapRAID sync, scrub, and mail for Linux and OMV [auanasgheps/snapraid-aio-script](https://github.com/auanasgheps/snapraid-aio-script) ☆`374`
- Community Kubernetes recipes for OMV [openmediavault/openmediavault-k8s-recipes](https://github.com/openmediavault/openmediavault-k8s-recipes) ☆`97`
## QNAP

- Creates an autorun environment on QNAP NAS [OneCDOnly/create-autorun](https://github.com/OneCDOnly/create-autorun) ☆`189`
- Mini package manager for QNAP NAS [OneCDOnly/sherpa](https://github.com/OneCDOnly/sherpa) ☆`140`
- Kernel module for the ITE8528 controller on QNAP [0xGiddi/qnap8528](https://github.com/0xGiddi/qnap8528) ☆`102`
- Rescues a QuTS hero ZFS pool with bad metadata [st771207/qnap-zfs-rescue](https://github.com/st771207/qnap-zfs-rescue) ☆`120`
- Python API for QNAP system statistics [colinodell/python-qnapstats](https://github.com/colinodell/python-qnapstats) ☆`88`
- CSI driver for QNAP NAS volumes [qnap-dev/QNAP-CSI-PlugIn](https://github.com/qnap-dev/QNAP-CSI-PlugIn) ☆`72`
- Decrypts Hybrid Backup Sync backup files [mark-s/QnapBackupDecryptor](https://github.com/mark-s/QnapBackupDecryptor) ☆`51`
- Python module for the QNAP LCD and panel keys [bkram/qnapdisplay](https://github.com/bkram/qnapdisplay) ☆`64`
## Storage

- Union filesystem that pools disks of mixed sizes [trapexit/mergerfs](https://github.com/trapexit/mergerfs) ☆`6,037`
- Parity for disk arrays with recovery from six failures [amadvance/snapraid](https://github.com/amadvance/snapraid) ☆`2,616`
- Cockpit plugin for Samba, NFS, iSCSI, and S3 [45Drives/cockpit-file-sharing](https://github.com/45Drives/cockpit-file-sharing) ☆`1,031`
- File browser for a NAS host in Cockpit [45Drives/cockpit-navigator](https://github.com/45Drives/cockpit-navigator) ☆`753`
- Maintenance tools for a mergerfs pool [trapexit/mergerfs-tools](https://github.com/trapexit/mergerfs-tools) ☆`502`
- Cockpit plugin for NAS users and groups [45Drives/cockpit-identities](https://github.com/45Drives/cockpit-identities) ☆`240`
- GUI over SnapRAID command-line operations [Smurf-IV/Elucidate](https://github.com/Smurf-IV/Elucidate) ☆`254`
- SnapRAID daemon with a REST API and web UI [amadvance/snapraid-daemon](https://github.com/amadvance/snapraid-daemon) ☆`150`
- Moves files from a cache disk into mergerfs [monstermuffin/mergerfs-cache-mover](https://github.com/monstermuffin/mergerfs-cache-mover) ☆`99`
- Storage benchmark plugin for Cockpit [45Drives/cockpit-benchmark](https://github.com/45Drives/cockpit-benchmark) ☆`70`
## Other Hardware

- Controls LEDs on UGREEN DX and DXP NAS [miskcoo/ugreen_leds_controller](https://github.com/miskcoo/ugreen_leds_controller) ☆`684`
- Linux driver for ASUSTOR buttons and LEDs [mafredri/asustor-platform-driver](https://github.com/mafredri/asustor-platform-driver) ☆`109`


---

## 🏆 Top 25 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1. Redpill recovery loader for DSM on ordinary PCs [RROrg/rr](https://github.com/RROrg/rr) ☆`8,901`
1. Network-attached storage based on Debian [openmediavault/openmediavault](https://github.com/openmediavault/openmediavault) ☆`7,172`
1. Adds drives to the DSM compatible-drive database [007revad/Synology_HDD_db](https://github.com/007revad/Synology_HDD_db) ☆`6,092`
1. Union filesystem that pools disks of mixed sizes [trapexit/mergerfs](https://github.com/trapexit/mergerfs) ☆`6,037`
1. Runs DSM inside a Docker container [vdsm/virtual-dsm](https://github.com/vdsm/virtual-dsm) ☆`4,054`
1. Redpill loader for DSM 7.x on x86-64 hardware [AuxXxilium/arc](https://github.com/AuxXxilium/arc) ☆`3,644`
1. Builds FnNAS images for Amlogic, Allwinner, and Rockchip boards [ophub/fnnas](https://github.com/ophub/fnnas) ☆`3,550`
1. Cross-builds native packages for Synology NAS [SynoCommunity/spksrc](https://github.com/SynoCommunity/spksrc) ☆`3,243`
1. DSM driver for Realtek USB 2.5GbE adapters [bb-qq/r8152](https://github.com/bb-qq/r8152) ☆`3,177`
1. Middleware for TrueNAS CORE, Enterprise, and SCALE [truenas/middleware](https://github.com/truenas/middleware) ☆`2,636`
1. Parity for disk arrays with recovery from six failures [amadvance/snapraid](https://github.com/amadvance/snapraid) ☆`2,616`
1. Creates an M.2 volume on a Synology NAS [007revad/Synology_M2_volume](https://github.com/007revad/Synology_M2_volume) ☆`1,463`
1. Turns a Pi, old PC, or VM into storage for retro computers [retronas/retronas](https://github.com/retronas/retronas) ☆`1,447`
1. CSI driver for TrueNAS and other storage [democratic-csi/democratic-csi](https://github.com/democratic-csi/democratic-csi) ☆`1,355`
1. Installs Video Station on DSM 7.2.2 and later [007revad/Video_Station_for_DSM_722](https://github.com/007revad/Video_Station_for_DSM_722) ☆`1,274`
1. Configures Debian as a NAS with shares, RAID, and Docker [kekylin/debnas](https://github.com/kekylin/debnas) ☆`1,194`
1. Moves DSM packages between volumes [007revad/Synology_app_mover](https://github.com/007revad/Synology_app_mover) ☆`1,177`
1. Cockpit plugin for Samba, NFS, iSCSI, and S3 [45Drives/cockpit-file-sharing](https://github.com/45Drives/cockpit-file-sharing) ☆`1,031`
1. Patches face recognition in Synology Photos [jinlife/Synology_Photos_Face_Patch](https://github.com/jinlife/Synology_Photos_Face_Patch) ☆`857`
1. Allows volumes on third-party M.2 drives [007revad/Synology_enable_M2_volume](https://github.com/007revad/Synology_enable_M2_volume) ☆`796`
1. File browser for a NAS host in Cockpit [45Drives/cockpit-navigator](https://github.com/45Drives/cockpit-navigator) ☆`753`
1. Modular OS for small home servers and homelabs [mos-nas/mos-releases](https://github.com/mos-nas/mos-releases) ☆`726`
1. CSI driver that provisions volumes from a Synology NAS [SynologyOpenSource/synology-csi](https://github.com/SynologyOpenSource/synology-csi) ☆`714`
1. Controls LEDs on UGREEN DX and DXP NAS [miskcoo/ugreen_leds_controller](https://github.com/miskcoo/ugreen_leds_controller) ☆`684`
1. Python wrapper around the DSM API [N4S4/synology-api](https://github.com/N4S4/synology-api) ☆`618`




## Related

- [awesome-selfhosted](https://github.com/abordage/awesome-selfhosted) - Software you run on your own iron instead of SaaS

## Contributing

Please see [CONTRIBUTING](.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

- [AwesomeDog/awesome-nas](https://github.com/AwesomeDog/awesome-nas)
- [awesome-nas/awesome-nas](https://github.com/awesome-nas/awesome-nas)
- [franklai/synology-resources](https://github.com/franklai/synology-resources)
- [TWO-ICE/Awesome-NAS-Docker](https://github.com/TWO-ICE/Awesome-NAS-Docker)
- [All Contributors](https://github.com/abordage/awesome-nas/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
