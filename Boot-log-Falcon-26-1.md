
<pre>


U-Boot SPL 2026.01-gf54a664f7105-dirty (Jul 01 2026 - 19:53:43 -0400)
Bloblist at 72000 not found (err=-2)

U-Boot SPL 2026.01-gf54a664f7105-dirty (Jul 01 2026 - 19:53:43 -0400)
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
WDT:   Started watchdog@10d00200 with servicing every 1000ms (30s timeout)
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
NOTICE:  BL31: v2.14.0(release):QPDS26.1_REL_GSRD_PR
NOTICE:  BL31: Built : 19:52:47, Jul  1 2026


U-Boot 2026.01-gf54a664f7105-dirty (Jul 02 2026 - 07:29:05 -0400)axe5_falcon

CPU: Altera FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Falcon
DRAM:  2 GiB
Core:  51 devices, 24 uclasses, devicetree: separate
WDT:   Started watchdog@10d00200 with servicing every 1000ms (30s timeout)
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
Warning: ethernet@10830000 (eth2) using random MAC address - ca:1b:8f:d4:77:15
eth2: ethernet@10830000
Hit any key to stop autoboot: 0
1404928 bytes read in 245 ms (5.5 MiB/s)
..FPGA reconfiguration OK!
51173888 bytes read in 8580 ms (5.7 MiB/s)
26982 bytes read in 18 ms (1.4 MiB/s)
## Flattened Device Tree blob at 86000000
   Booting using the fdt blob at 0x86000000
Working FDT set to 86000000
   Loading Device Tree to 00000000feb17000, end 00000000feb20965 ... OK
Working FDT set to feb17000

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.18.2-g232e81af478e (altera@BQ6BH74) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #3 SMP PREEMPT Wed Jul  1 18:32:31 EDT 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Falcon
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xffbf1b00-0xffbf417f]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000ffffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000ffffffff]
[    0.000000] cma: Reserved 128 MiB at 0x00000000f4a00000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 25 pages/cpu s62872 r8192 d31336 u102400
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GICv3 CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait
[    0.000000] printk: log buffer data + meta data: 131072 + 458752 = 589824 bytes
[    0.000000] Dentry cache hash table entries: 262144 (order: 9, 2097152 bytes, linear)
[    0.000000] Inode-cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 2MB
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000ff677000-0x00000000ff877000] (2MB)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 524288
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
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
[    0.000000] GICv3: GICD_CTLR.DS=0, SCR_EL3.FIQ=0
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x000000001d060000
[    0.000000] ITS [mem 0x1d040000-0x1d05ffff]
[    0.000000] ITS@0x000000001d040000: allocated 8192 Devices @85450000 (indirect, esz 8, psz 64K, shr 1)
[    0.000000] ITS@0x000000001d040000: allocated 32768 Interrupt Collections @85460000 (flat, esz 2, psz 64K, shr 1)
[    0.000000] GICv3: using LPI property table @0x0000000085470000
[    0.000000] GICv3: CPU0: using allocated LPI pending table @0x0000000085480000
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] arch_timer: cp15 timer running at 400.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0x7ffffffffffffff max_cycles: 0x5c4093a7d1, max_idle_ns: 440795210635 ns
[    0.000001] sched_clock: 59 bits at 400MHz, resolution 2ns, wraps every 4398046511103ns
[    0.000338] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.001573] Console: colour dummy device 80x25
[    0.001749] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001767] pid_max: default: 32768 minimum: 301
[    0.001936] LSM: initializing lsm=capability
[    0.002152] Mount-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.002178] Mountpoint-cache hash table entries: 4096 (order: 3, 32768 bytes, linear)
[    0.005791] rcu: Hierarchical SRCU implementation.
[    0.005800] rcu:     Max phase no-delay instances is 1000.
[    0.006170] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.006437] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.008151] EFI services will not be available.
[    0.008511] smp: Bringing up secondary CPUs ...
[    0.009448] Detected VIPT I-cache on CPU1
[    0.009649] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.009675] GICv3: CPU1: using allocated LPI pending table @0x0000000085490000
[    0.009752] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    5.094244] CPU2: failed to come online
[    5.094254] CPU2: failed in unknown state : 0x0
[   10.220363] CPU3: failed to come online
[   10.220371] CPU3: failed in unknown state : 0x0
[   10.220482] smp: Brought up 1 node, 2 CPUs
[   10.220492] SMP: Total of 2 processors activated.
[   10.220497] CPU: All CPU(s) started at EL2
[   10.220504] CPU features: detected: 32-bit EL0 Support
[   10.220509] CPU features: detected: 32-bit EL1 Support
[   10.220520] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[   10.220527] CPU features: detected: Common not Private translations
[   10.220532] CPU features: detected: CRC32 instructions
[   10.220549] CPU features: detected: RCpc load-acquire (LDAPR)
[   10.220555] CPU features: detected: LSE atomic instructions
[   10.220560] CPU features: detected: Privileged Access Never
[   10.220566] CPU features: detected: PMUv3
[   10.220571] CPU features: detected: RAS Extension Support
[   10.220588] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[   10.220656] alternatives: applying system-wide alternatives
[   10.229418] Memory: 1835528K/2097152K available (19264K kernel code, 5430K rwdata, 13312K rodata, 11776K init, 694K bss, 126096K reserved, 131072K cma-reserved)
[   10.231373] devtmpfs: initialized
[   10.241510] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[   10.241557] posixtimers hash table entries: 2048 (order: 3, 32768 bytes, linear)
[   10.241679] futex hash table entries: 1024 (65536 bytes on 1 NUMA nodes, total 64 KiB, linear).
[   10.243407] 20080 pages in range for non-PLT usage
[   10.243418] 511600 pages in range for PLT usage
[   10.243784] pinctrl core: initialized pinctrl subsystem
[   10.246779] DMI not present or invalid.
[   10.251121] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[   10.253078] DMA: preallocated 256 KiB GFP_KERNEL pool for atomic allocations
[   10.254302] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[   10.255536] DMA: preallocated 256 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[   10.255611] audit: initializing netlink subsys (disabled)
[   10.255906] audit: type=2000 audit(10.236:1): state=initialized audit_enabled=0 res=1
[   10.257777] thermal_sys: Registered thermal governor 'step_wise'
[   10.257787] thermal_sys: Registered thermal governor 'power_allocator'
[   10.257880] cpuidle: using governor menu
[   10.258204] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[   10.258331] ASID allocator initialised with 65536 entries
[   10.261680] Serial: AMBA PL011 UART driver
[   10.294071] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[   10.294089] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[   10.294097] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[   10.294101] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[   10.294108] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[   10.294112] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[   10.294119] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[   10.294123] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[   10.300460] ACPI: Interpreter disabled.
[   10.305486] iommu: Default domain type: Translated
[   10.305501] iommu: DMA domain TLB invalidation policy: strict mode
[   10.305984] gpio-regulator soc@0:regulator-1p8v: probe with driver gpio-regulator failed with error -12
[   10.306449] SCSI subsystem initialized
[   10.307074] usbcore: registered new interface driver usbfs
[   10.307134] usbcore: registered new interface driver hub
[   10.307184] usbcore: registered new device driver usb
[   10.307391] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests (id=vbus)
[   10.308719] pps_core: LinuxPPS API ver. 1 registered
[   10.308727] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[   10.308746] PTP clock support registered
[   10.308902] EDAC MC: Ver: 3.0.0
[   10.309569] scmi_core: SCMI protocol bus registered
[   10.310971] FPGA manager framework
[   10.312646] vgaarb: loaded
[   10.313267] clocksource: Switched to clocksource arch_sys_counter
[   10.313732] VFS: Disk quotas dquot_6.6.0
[   10.313763] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[   10.314328] pnp: PnP ACPI: disabled
[   10.324884] NET: Registered PF_INET protocol family
[   10.325138] IP idents hash table entries: 32768 (order: 6, 262144 bytes, linear)
[   10.327450] tcp_listen_portaddr_hash hash table entries: 1024 (order: 2, 16384 bytes, linear)
[   10.327497] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[   10.327590] TCP established hash table entries: 16384 (order: 5, 131072 bytes, linear)
[   10.327743] TCP bind hash table entries: 16384 (order: 7, 524288 bytes, linear)
[   10.328489] TCP: Hash tables configured (established 16384 bind 16384)
[   10.328663] UDP hash table entries: 1024 (order: 4, 65536 bytes, linear)
[   10.328763] UDP-Lite hash table entries: 1024 (order: 4, 65536 bytes, linear)
[   10.329052] NET: Registered PF_UNIX/PF_LOCAL protocol family
[   10.329784] RPC: Registered named UNIX socket transport module.
[   10.329793] RPC: Registered udp transport module.
[   10.329797] RPC: Registered tcp transport module.
[   10.329801] RPC: Registered tcp-with-tls transport module.
[   10.329806] RPC: Registered tcp NFSv4.1 backchannel transport module.
[   10.329831] PCI: CLS 0 bytes, default 64
[   10.335616] kvm [1]: nv: 568 coarse grained trap handlers
[   10.336378] kvm [1]: IPA Size Limit: 40 bits
[   10.336430] kvm [1]: GICv3: no GICV resource entry
[   10.336438] kvm [1]: disabling GICv2 emulation
[   10.336495] kvm [1]: GIC system register CPU interface enabled
[   10.336513] kvm [1]: Cannot register interrupt 9
[   10.338448] Initialise system trusted keyrings
[   10.338909] workingset: timestamp_bits=42 max_order=19 bucket_order=0
[   10.339443] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[   10.339889] NFS: Registering the id_resolver key type
[   10.339926] Key type id_resolver registered
[   10.339931] Key type id_legacy registered
[   10.339969] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[   10.339977] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[   10.340337] 9p: Installing v9fs 9p2000 file system support
[   10.416602] Key type asymmetric registered
[   10.416612] Asymmetric key parser 'x509' registered
[   10.416709] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 244)
[   10.416719] io scheduler mq-deadline registered
[   10.416727] io scheduler kyber registered
[   10.416795] io scheduler bfq registered
[   10.437067] ledtrig-cpu: registered to indicate activity on CPUs
[   10.488689] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[   10.493180] printk: legacy console [ttyS0] disabled
[   10.493742] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[   10.493850] printk: legacy console [ttyS0] enabled
[   11.663890] msm_serial: driver initialized
[   11.668630] SuperH (H)SCI(F) driver initialized
[   11.673503] STM32 USART driver initialized
[   11.679563] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x001c1fef)
[   11.689430] arm-smmu-v3 16000000.iommu: allocated 65536 entries for cmdq
[   11.696667] arm-smmu-v3 16000000.iommu: allocated 32768 entries for evtq
[   11.704022] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[   11.714645] platform firmware:svc: Adding to iommu group 0
[   11.720347] platform 10808000.mmc0: Adding to iommu group 1
[   11.726004] platform 10db0000.dma-controller: Adding to iommu group 2
[   11.732504] platform 10dc0000.dma-controller: Adding to iommu group 3
[   11.739115] platform 10b00000.usb: Adding to iommu group 4
[   11.744763] platform 10830000.ethernet: Adding to iommu group 5
[   11.752902] altera-vfr-drm 20008000.vfr: VFR registers mapped at 0x0000000020008000
[   11.760590] altera-vfr-drm 20008000.vfr: unexpected VID_PID 0xDEADBEEF (expected 0x6AF7024A)
[   11.779742] loop: module loaded
[   11.785610] megasas: 07.734.00.00-rc1
[   11.800850] tun: Universal TUN/TAP device driver, 1.6
[   11.807478] thunder_xcv, ver 1.0
[   11.810829] thunder_bgx, ver 1.0
[   11.814126] nicpf, ver 1.0
[   11.819117] e1000: Intel(R) PRO/1000 Network Driver
[   11.824011] e1000: Copyright (c) 1999-2006 Intel Corporation.
[   11.829834] e1000e: Intel(R) PRO/1000 Network Driver
[   11.834810] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[   11.840783] igb: Intel(R) Gigabit Ethernet Network Driver
[   11.846183] igb: Copyright (c) 2007-2014 Intel Corporation.
[   11.851805] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[   11.858062] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[   11.864544] sky2: driver version 1.30
[   11.872355] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[   11.878983] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[   11.885163] socfpga-dwmac 10830000.ethernet: IRQ sfty not found
[   11.891890] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[   11.899154] socfpga-dwmac 10830000.ethernet:         XGMAC2
[   11.904127] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[   11.911602] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[   11.919069] socfpga-dwmac 10830000.ethernet: COE Type 1
[   11.924287] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[   11.931319] socfpga-dwmac 10830000.ethernet: TSO supported
[   11.936797] socfpga-dwmac 10830000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[   11.944787] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[   11.951994] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[   11.959123] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[   11.965118] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[   11.971114] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[   11.988231] dwc2 10b00000.usb: supply vusb_d not found, using dummy regulator
[   11.995587] dwc2 10b00000.usb: supply vusb_a not found, using dummy regulator
[   12.003307] dwc2 10b00000.usb: DWC OTG Controller
[   12.008085] dwc2 10b00000.usb: new USB bus registered, assigned bus number 1
[   12.015181] dwc2 10b00000.usb: irq 40, io mem 0x10b00000
[   12.021569] hub 1-0:1.0: USB hub found
[   12.025383] hub 1-0:1.0: 1 port detected
[   12.032865] usbcore: registered new interface driver usb-storage
[   12.044679] i2c_dev: i2c /dev entries driver
[   12.063889] sdhci: Secure Digital Host Controller Interface driver
[   12.070097] sdhci: Copyright(c) Pierre Ossman
[   12.075747] Synopsys Designware Multimedia Card Interface Driver
[   12.083482] sdhci-pltfm: SDHCI platform and OF driver helper
[   12.094193] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[   12.103040] usbcore: registered new interface driver usbhid
[   12.108655] usbhid: USB HID core driver
[   12.118225] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 (0,8000003f) counters available
[   12.125278] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[   12.134619] NET: Registered PF_PACKET protocol family
[   12.140102] 9pnet: Installing 9P2000 support
[   12.144536] Key type dns_resolver registered
[   12.168921] registered taskstats version 1
[   12.173347] Loading compiled-in X.509 certificates
[   12.193686] Demotion targets for Node 0: null
[   12.210369] stratix10-svc firmware:svc: Registered IRQ 50 for sip async operations
[   12.231182] Intel Service Layer Driver Initialized
[   12.241697] of_cfs_init
[   12.244366] of_cfs_init: OK
[   12.247532] clk: Disabling unused clocks
[   12.251603] PM: genpd: Disabling unused power domains
[   12.257121] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[   12.263857] check access for rdinit=/init failed: -2, ignoring
[   12.269937] Waiting for root device /dev/mmcblk0p2...
[   12.275057] mmc0: new high speed SDHC card at address aaaa
[   12.281706] mmcblk0: mmc0:aaaa SK32G 29.7 GiB
[   12.289625]  mmcblk0: p1 p2
[   12.299185] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[   12.317314] usb 1-1: new high-speed USB device number 2 using dwc2
[   12.344156] EXT4-fs (mmcblk0p2): mounted filesystem fde51f44-410d-48be-ba0f-c2ead35fa90e r/w with ordered data mode. Quota mode: none.
[   12.356329] VFS: Mounted root (ext3 filesystem) on device 179:2.
[   12.370658] devtmpfs: mounted
[   12.382470] Freeing unused kernel memory: 11776K
[   12.387358] Run /sbin/init as init process
[   12.518609] hub 1-1:1.0: USB hub found
[   12.522531] hub 1-1:1.0: 4 ports detected
INIT: version 3.04 booting
[   12.805357] usb 1-1.3: new full-speed USB device number 3 using dwc2
[   12.920312] input: Logitech USB Receiver as /devices/platform/soc@0/10b00000.usb/usb1/1-1/1-1.3/1-1.3:1.0/0003:046D:C534.0001/input/input0
[   13.054349] hid-generic 0003:046D:C534.0001: input: USB HID v1.11 Keyboard [Logitech USB Receiver] on usb-10b00000.usb-1.3/input0
[   13.070826] input: Logitech USB Receiver Mouse as /devices/platform/soc@0/10b00000.usb/usb1/1-1/1-1.3/1-1.3:1.1/0003:046D:C534.0002/input/input1
[   13.084793] input: Logitech USB Receiver Consumer Control as /devices/platform/soc@0/10b00000.usb/usb1/1-1/1-1.3/1-1.3:1.1/0003:046D:C534.0002/input/input2
Starting udev
[   13.154035] input: Logitech USB Receiver System Control as /devices/platform/soc@0/10b00000.usb/usb1/1-1/1-1.3/1-1.3:1.1/0003:046D:C534.0002/input/input3
[   13.168304] hid-generic 0003:046D:C534.0002: input: USB HID v1.11 Mouse [Logitech USB Receiver] on usb-10b00000.usb-1.3/input1
[   13.699268] udevd[109]: starting version 3.2.12
[   13.961283] usb 1-1.1: new high-speed USB device number 4 using dwc2
[   14.089298] random: crng init done
[   14.108748] usb-storage 1-1.1:1.0: USB Mass Storage device detected
[   14.116083] scsi host0: usb-storage 1-1.1:1.0
[   14.175353] udevd[113]: starting eudev-3.2.12
[   14.981641] EXT4-fs (mmcblk0p2): re-mounted fde51f44-410d-48be-ba0f-c2ead35fa90e.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar  9 16:06:37 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
[   15.132043] scsi 0:0:0:0: Direct-Access     PNY      PNY ELITE PSSD   0    PQ: 0 ANSI: 6
[   15.145833] sd 0:0:0:0: [sda] 1875385008 512-byte logical blocks: (960 GB/894 GiB)
[   15.158040] sd 0:0:0:0: [sda] Write Protect is off
[   15.163651] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[   15.210589]  sda: sda1
[   15.213671] sd 0:0:0:0: [sda] Attached SCSI disk
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5
Configuring network interfaces... [   15.602258] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[   15.613686] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[   15.625481] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[   15.637324] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[   15.648238] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[   15.659239] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[   15.670965] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[   15.682881] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[   15.735906] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:03] driver [Micrel KSZ9031 Gigabit PHY] (irq=POLL)
[   15.749590] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[   15.759100] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[   15.768203] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[   15.774758] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[   19.862186] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.99, server 192.168.68.1
udhcpc: lease of 192.168.68.99 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:

</pre>