
<pre>


U-Boot SPL 2025.07-g382e44325638-dirty (Mar 03 2026 - 21:25:55 -0500)
Reset state: Cold
MPU           800000 kHz
L4 Main       400000 kHz
L4 sys free   100000 kHz
L4 MP         200000 kHz
L4 SP         100000 kHz
SDMMC          50000 kHz
init_mem_cal: Initial DDR calibration IO96B_0 succeed
DDR: Calibration success
is_mailbox_spec_compatible: IOSSM mailbox version: 1
DDR4: 2048 MiB
DDR: size check success
DDR: firewall init success
DDR: init success
Bloblist at 72000 not found (err=-2)
WDT:   Not starting watchdog@10d00200
Trying to boot from MMC1
failed to set vqmmc-voltage to 3.3V
failed to set vqmmc-voltage to 3.3V
## Checking hash(es) for config board-0 ... OK
## Checking hash(es) for Image atf ... crc32+ OK
## Checking hash(es) for Image uboot ... crc32+ OK
## Checking hash(es) for Image fdt-0 ... crc32+ OK
NOTICE:  SOCFPGA: Boot Core = 0
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  SOCFPGA: Setting CLUSTERECTRL_EL1
NOTICE:  BL31: v2.13.0(release):QPDS25.3_REL_GSRD_PR
NOTICE:  BL31: Built : 11:22:42, Oct 19 2025


U-Boot 2025.07-g382e44325638-dirty (Mar 03 2026 - 21:25:55 -0500)axe5_falcon

CPU: Altera FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Falcon
DRAM:  2 GiB
Core:  51 devices, 24 uclasses, devicetree: separate
WDT:   Not starting watchdog@10d00200
WDT:   Not starting watchdog@10d00300
WDT:   Not starting watchdog@10d00400
WDT:   Not starting watchdog@10d00500
WDT:   Not starting watchdog@10d00600
MMC:   mmc0@10808000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1...
In:    serial0@10c02000
Out:   serial0@10c02000
Err:   serial0@10c02000
Net:
Warning: ethernet@10830000 (eth2) using random MAC address - 7a:9e:24:6a:9c:20
eth2: ethernet@10830000
Hit any key to stop autoboot:  0
3444736 bytes read in 593 ms (5.5 MiB/s)
....FPGA reconfiguration OK!
gpio: pin portb10 (gpio 34) value is 0
gpio: pin portb10 (gpio 34) value is 1
47030784 bytes read in 7972 ms (5.6 MiB/s)
27066 bytes read in 18 ms (1.4 MiB/s)
## Flattened Device Tree blob at 86000000
   Booting using the fdt blob at 0x86000000
Working FDT set to 86000000
   Loading Device Tree to 00000000feb16000, end 00000000feb1f9b9 ... OK
Working FDT set to feb16000

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.12.33-g1439082ae241-dirty (soceds@soceds) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #3 SMP PREEMPT Mon Feb 16 15:29:08 EST 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Falcon
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xffbeedc0-0xffbf13ff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000ffffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] cma: Reserved 32 MiB at 0x00000000faa00000 on node -1
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 25 pages/cpu s61720 r8192 d32488 u102400
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait
[    0.000000] Dentry cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.000000] Inode-cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 524288
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 2MB
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000ff674000-0x00000000ff874000] (2MB)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=512 to nr_cpu_ids=4.
[    0.000000]  Trampoline variant of Tasks RCU enabled.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] RCU Tasks: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=4.
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] GICv3: GIC: Using split EOI/Deactivate mode
[    0.000000] GICv3: 544 SPIs implemented
[    0.000000] GICv3: 0 Extended SPIs implemented
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GICv3: GICv3 features: 16 PPIs
[    0.000000] GICv3: GICD_CTRL.DS=0, SCR_EL3.FIQ=0
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x000000001d060000
[    0.000000] ITS [mem 0x1d040000-0x1d05ffff]
[    0.000000] ITS@0x000000001d040000: allocated 8192 Devices @85050000 (indirect, esz 8, psz 64K, shr 1)
[    0.000000] ITS@0x000000001d040000: allocated 32768 Interrupt Collections @85060000 (flat, esz 2, psz 64K, shr 1)
[    0.000000] GICv3: using LPI property table @0x0000000085070000
[    0.000000] GICv3: CPU0: using allocated LPI pending table @0x0000000085080000
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] arch_timer: cp15 timer(s) running at 400.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0x7ffffffffffffff max_cycles: 0x5c4093a7d1, max_idle_ns: 440795210635 ns
[    0.000001] sched_clock: 59 bits at 400MHz, resolution 2ns, wraps every 4398046511103ns
[    0.000748] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.001623] Console: colour dummy device 80x25
[    0.001803] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001823] pid_max: default: 32768 minimum: 301
[    0.001931] LSM: initializing lsm=capability
[    0.002162] Mount-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.002200] Mountpoint-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.017168] rcu: Hierarchical SRCU implementation.
[    0.017178] rcu:     Max phase no-delay instances is 1000.
[    0.017521] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.017794] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.019526] EFI services will not be available.
[    0.019910] smp: Bringing up secondary CPUs ...
[    0.020919] Detected VIPT I-cache on CPU1
[    0.021053] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.021076] GICv3: CPU1: using allocated LPI pending table @0x0000000085090000
[    0.021144] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    5.093436] CPU2: failed to come online
[    5.093448] CPU2: failed in unknown state : 0x0
[   10.218877] CPU3: failed to come online
[   10.218886] CPU3: failed in unknown state : 0x0
[   10.218977] smp: Brought up 1 node, 2 CPUs
[   10.218987] SMP: Total of 2 processors activated.
[   10.218992] CPU: All CPU(s) started at EL2
[   10.219000] CPU features: detected: 32-bit EL0 Support
[   10.219004] CPU features: detected: 32-bit EL1 Support
[   10.219013] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[   10.219021] CPU features: detected: Common not Private translations
[   10.219026] CPU features: detected: CRC32 instructions
[   10.219039] CPU features: detected: RCpc load-acquire (LDAPR)
[   10.219044] CPU features: detected: LSE atomic instructions
[   10.219049] CPU features: detected: Privileged Access Never
[   10.219054] CPU features: detected: RAS Extension Support
[   10.219062] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[   10.219143] alternatives: applying system-wide alternatives
[   10.227423] Memory: 1937872K/2097152K available (18240K kernel code, 4904K rwdata, 12100K rodata, 10496K init, 746K bss, 122076K reserved, 32768K cma-reserved)
[   10.229323] devtmpfs: initialized
[   10.238190] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[   10.238225] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[   10.239376] 21072 pages in range for non-PLT usage
[   10.239386] 512592 pages in range for PLT usage
[   10.239789] pinctrl core: initialized pinctrl subsystem
[   10.242316] DMI not present or invalid.
[   10.246371] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[   10.248198] DMA: preallocated 256 KiB GFP_KERNEL pool for atomic allocations
[   10.249356] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[   10.250525] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[   10.250594] audit: initializing netlink subsys (disabled)
[   10.251234] audit: type=2000 audit(10.236:1): state=initialized audit_enabled=0 res=1
[   10.252849] thermal_sys: Registered thermal governor 'step_wise'
[   10.252860] thermal_sys: Registered thermal governor 'power_allocator'
[   10.252977] cpuidle: using governor menu
[   10.253291] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[   10.253384] ASID allocator initialised with 65536 entries
[   10.256369] Serial: AMBA PL011 UART driver
[   10.284646] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[   10.284662] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[   10.284670] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[   10.284675] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[   10.284682] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[   10.284687] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[   10.284693] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[   10.284698] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[   10.291456] ACPI: Interpreter disabled.
[   10.295893] iommu: Default domain type: Translated
[   10.295906] iommu: DMA domain TLB invalidation policy: strict mode
[   10.296746] SCSI subsystem initialized
[   10.297323] usbcore: registered new interface driver usbfs
[   10.297372] usbcore: registered new interface driver hub
[   10.297423] usbcore: registered new device driver usb
[   10.297601] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests (id=vbus)
[   10.298848] pps_core: LinuxPPS API ver. 1 registered
[   10.298855] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[   10.298876] PTP clock support registered
[   10.299028] EDAC MC: Ver: 3.0.0
[   10.299727] scmi_core: SCMI protocol bus registered
[   10.303750] FPGA manager framework
[   10.303888] Advanced Linux Sound Architecture Driver Initialized.
[   10.305427] vgaarb: loaded
[   10.306058] clocksource: Switched to clocksource arch_sys_counter
[   10.306498] VFS: Disk quotas dquot_6.6.0
[   10.306530] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[   10.306901] pnp: PnP ACPI: disabled
[   10.317754] NET: Registered PF_INET protocol family
[   10.318009] IP idents hash table entries: 32768 (order: 6, 262144 bytes, linear)
[   10.320348] tcp_listen_portaddr_hash hash table entries: 1024 (order: 2, 16384 bytes, linear)
[   10.320401] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[   10.320487] TCP established hash table entries: 16384 (order: 5, 131072 bytes, linear)
[   10.320648] TCP bind hash table entries: 16384 (order: 7, 524288 bytes, linear)
[   10.321457] TCP: Hash tables configured (established 16384 bind 16384)
[   10.321665] UDP hash table entries: 1024 (order: 3, 32768 bytes, linear)
[   10.321735] UDP-Lite hash table entries: 1024 (order: 3, 32768 bytes, linear)
[   10.321967] NET: Registered PF_UNIX/PF_LOCAL protocol family
[   10.322807] RPC: Registered named UNIX socket transport module.
[   10.322815] RPC: Registered udp transport module.
[   10.322820] RPC: Registered tcp transport module.
[   10.322824] RPC: Registered tcp-with-tls transport module.
[   10.322829] RPC: Registered tcp NFSv4.1 backchannel transport module.
[   10.322848] PCI: CLS 0 bytes, default 64
[   10.328771] kvm [1]: nv: 554 coarse grained trap handlers
[   10.329485] kvm [1]: IPA Size Limit: 40 bits
[   10.329543] kvm [1]: GICv3: no GICV resource entry
[   10.329552] kvm [1]: disabling GICv2 emulation
[   10.329610] kvm [1]: GIC system register CPU interface enabled
[   10.329625] kvm [1]: Cannot register interrupt 9
[   10.331391] Initialise system trusted keyrings
[   10.331756] workingset: timestamp_bits=42 max_order=19 bucket_order=0
[   10.332277] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[   10.332753] NFS: Registering the id_resolver key type
[   10.332797] Key type id_resolver registered
[   10.332803] Key type id_legacy registered
[   10.332836] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[   10.332845] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[   10.333098] 9p: Installing v9fs 9p2000 file system support
[   10.406939] Key type asymmetric registered
[   10.406954] Asymmetric key parser 'x509' registered
[   10.407045] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
[   10.407055] io scheduler mq-deadline registered
[   10.407063] io scheduler kyber registered
[   10.407128] io scheduler bfq registered
[   10.425107] ledtrig-cpu: registered to indicate activity on CPUs
[   10.471843] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[   10.475777] printk: legacy console [ttyS0] disabled
[   10.476170] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[   10.476265] printk: legacy console [ttyS0] enabled
[   11.625311] msm_serial: driver initialized
[   11.630009] SuperH (H)SCI(F) driver initialized
[   11.634811] STM32 USART driver initialized
[   11.640643] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x001c1fef)
[   11.651020] arm-smmu-v3 16000000.iommu: allocated 65536 entries for cmdq
[   11.658361] arm-smmu-v3 16000000.iommu: allocated 32768 entries for evtq
[   11.665757] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[   11.684727] loop: module loaded
[   11.690101] megasas: 07.727.03.00-rc1
[   11.704936] tun: Universal TUN/TAP device driver, 1.6
[   11.711554] thunder_xcv, ver 1.0
[   11.714888] thunder_bgx, ver 1.0
[   11.718187] nicpf, ver 1.0
[   11.722947] hns3: Hisilicon Ethernet Network Driver for Hip08 Family - version
[   11.730177] hns3: Copyright (c) 2017 Huawei Corporation.
[   11.735565] hclge is initializing
[   11.738936] e1000: Intel(R) PRO/1000 Network Driver
[   11.743811] e1000: Copyright (c) 1999-2006 Intel Corporation.
[   11.749601] e1000e: Intel(R) PRO/1000 Network Driver
[   11.754564] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[   11.760523] igb: Intel(R) Gigabit Ethernet Network Driver
[   11.765916] igb: Copyright (c) 2007-2014 Intel Corporation.
[   11.771553] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[   11.777812] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[   11.784250] sky2: driver version 1.30
[   11.791957] socfpga-dwmac 10830000.ethernet: Adding to iommu group 0
[   11.800128] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[   11.806776] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[   11.812958] socfpga-dwmac 10830000.ethernet: IRQ sfty not found
[   11.819174] socfpga-dwmac 10830000.ethernet: SMTG Hub Cross Timestamp supported
[   11.828043] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[   11.835225] socfpga-dwmac 10830000.ethernet:         XGMAC2
[   11.840198] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[   11.847667] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[   11.855131] socfpga-dwmac 10830000.ethernet: COE Type 1
[   11.860350] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[   11.867383] socfpga-dwmac 10830000.ethernet: TSO supported
[   11.872867] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[   11.880074] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[   11.887194] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[   11.893188] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[   11.899195] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[   11.915516] dwc2 10b00000.usb: Adding to iommu group 1
[   11.920965] dwc2 10b00000.usb: supply vusb_d not found, using dummy regulator
[   11.928276] dwc2 10b00000.usb: supply vusb_a not found, using dummy regulator
[   11.936038] dwc2 10b00000.usb: DWC OTG Controller
[   11.940814] dwc2 10b00000.usb: new USB bus registered, assigned bus number 1
[   11.947901] dwc2 10b00000.usb: irq 40, io mem 0x10b00000
[   11.954253] hub 1-0:1.0: USB hub found
[   11.958035] hub 1-0:1.0: 1 port detected
[   11.965237] usbcore: registered new interface driver usb-storage
[   11.976449] i2c_dev: i2c /dev entries driver
[   11.996665] sdhci: Secure Digital Host Controller Interface driver
[   12.002895] sdhci: Copyright(c) Pierre Ossman
[   12.008487] Synopsys Designware Multimedia Card Interface Driver
[   12.016149] sdhci-pltfm: SDHCI platform and OF driver helper
[   12.022168] sdhci-cdns 10808000.mmc0: Adding to iommu group 2
[   12.025985] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[   12.036357] usbcore: registered new interface driver usbhid
[   12.041965] usbhid: USB HID core driver
[   12.051238] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 (0,8000003f) counters available
[   12.065148] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[   12.069299] NET: Registered PF_PACKET protocol family
[   12.078223] 9pnet: Installing 9P2000 support
[   12.082610] Key type dns_resolver registered
[   12.102449] registered taskstats version 1
[   12.107454] Loading compiled-in X.509 certificates
[   12.124671] Demotion targets for Node 0: null
[   12.140958] mmc0: new high speed SDHC card at address 0007
[   12.142855] stratix10-svc firmware:svc: Adding to iommu group 3
[   12.151588] mmcblk0: mmc0:0007 SS08G 7.21 GiB
[   12.153713] stratix10-svc firmware:svc: Registered IRQ 50 for sip async operations
[   12.160477]  mmcblk0: p1 p2
[   12.175539] Intel Service Layer Driver Initialized
[   12.184657] of_cfs_init
[   12.187217] of_cfs_init: OK
[   12.190307] clk: Disabling unused clocks
[   12.194361] PM: genpd: Disabling unused power domains
[   12.199431] ALSA device list:
[   12.202414]   No soundcards found.
[   12.206212] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[   12.217064] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[   12.262111] usb 1-1: new high-speed USB device number 2 using dwc2
[   12.328442] EXT4-fs (mmcblk0p2): mounted filesystem 675867bc-2915-4f92-be7a-85ca684f30c1 r/w with ordered data mode. Quota mode: none.
[   12.340626] VFS: Mounted root (ext3 filesystem) on device 179:2.
[   12.377470] devtmpfs: mounted
[   12.391136] Freeing unused kernel memory: 10496K
[   12.396010] Run /sbin/init as init process
[   12.463361] hub 1-1:1.0: USB hub found
[   12.467253] hub 1-1:1.0: 4 ports detected
INIT: version 3.04 booting
Starting udev
[   13.742230] udevd[106]: starting version 3.2.12
[   13.754107] usb 1-1.1: new high-speed USB device number 3 using dwc2
[   13.905477] usb-storage 1-1.1:1.0: USB Mass Storage device detected
[   13.916674] scsi host0: usb-storage 1-1.1:1.0
[   14.438083] random: crng init done
[   14.518179] udevd[110]: starting eudev-3.2.12
[   14.931797] scsi 0:0:0:0: Direct-Access     PNY      PNY ELITE PSSD   0    PQ: 0 ANSI: 6
[   14.949187] sd 0:0:0:0: [sda] 1875385008 512-byte logical blocks: (960 GB/894 GiB)
[   14.957509] sd 0:0:0:0: [sda] Write Protect is off
[   14.963039] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[   14.995042]  sda: sda1
[   14.997823] sd 0:0:0:0: [sda] Attached SCSI disk
[   15.554447] EXT4-fs (mmcblk0p2): re-mounted 675867bc-2915-4f92-be7a-85ca684f30c1.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar  9 13:15:32 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5misc/rtc': No such file or directory
Configuring network interfaces... [   16.027599] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[   16.038107] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[   16.049009] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[   16.060876] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[   16.071202] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[   16.082642] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[   16.092945] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[   16.104323] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[   16.180867] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:03] driver [Micrel KSZ9031 Gigabit PHY] (irq=POLL)
[   16.191307] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[   16.198916] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[   16.208006] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[   16.214621] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[   20.307021] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.75, server 192.168.68.1
udhcpc: received DHCP NAK
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.77, server 192.168.68.1
udhcpc: lease of 192.168.68.77 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:




</pre>
