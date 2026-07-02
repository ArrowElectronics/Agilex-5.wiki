

<pre>


U-Boot SPL 2026.01-g14eb3d155c2f-dirty (Jul 02 2026 - 13:39:01 -0400)
Bloblist at 72000 not found (err=-2)

U-Boot SPL 2026.01-g14eb3d155c2f-dirty (Jul 02 2026 - 13:39:01 -0400)
Reset state: Cold
MPU          1250000 kHz
L4 Main       400000 kHz
L4 sys free   100000 kHz
L4 MP         200000 kHz
L4 SP         100000 kHz
SDMMC          50000 kHz
init_mem_cal: Initial DDR calibration IO96B_0 succeed
DDR: Calibration success
is_mailbox_spec_compatible: IOSSM mailbox version: 1
LPDDR4: 1024 MiB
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


U-Boot 2026.01-g14eb3d155c2f-dirty (Jul 02 2026 - 13:39:01 -0400)axe5_eagle

CPU: Altera FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Eagle
DRAM:  1 GiB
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
Starting HPS SMMU test for SDM.
sdm_tbu_stream_ctrl_reg_1_sdm : 0x3
smmuSetBaseAddr()
smmu1_S_IDR1.secure : 0x0
smmuInitStreamTable()
main(): Installing Event Queue
main(): Installing Command Queue
Issue commands to invalidate TLBs
main(): Enabling SMMU (Non-secure only)
smmuEnableCommandProcessing
smmuEnableEventQueue
smmuEnableTranslation()
main(): Intializing a context descriptor
smmuInitBasicCD:: Created CD:
  0x0001e20a c0a00018
  0x00000000 00075002
  0x00000000 00000002
  0x00000000 00ff4400
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
main(): Initializing Stream Table entry as S1, referencing the context descriptor.
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a09
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
smmuInitBasicSTE:: Created STE:
  0x00000000 00074a0b
  0x0001b1c0 980000cc
  0x00283500 000f0000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
  0x00000000 00000000
main(): Finish Streme table setup
smmuAddCommand:: Command is:
 0x00000003
 0x0000000a
 0x00000000
 0x00000000
smmuAddCommand:: START: PROD = 0x0  COND = 0x0
after smmuQueueFull
after entry
after for_command
smmuAddCommand:: Command is:
 0x00000003
 0x0000000a
 0x00000000
 0x00000000
after flushing 0x74800 - 0x74810
smmu1_S_IDR1.secure : 0x0
after increase queue counter
after waiting command to process
smmuAddCommand:: END: PROD = 0x1  COND = 0x1
main(): Finish invalidate STE
smmuAddCommand:: Command is:
 0x00000046
 0x00000000
 0x00000000
 0x00000000
smmuAddCommand:: START: PROD = 0x1  COND = 0x1
after smmuQueueFull
after entry
after for_command
smmuAddCommand:: Command is:
 0x00000046
 0x00000000
 0x00000000
 0x00000000
after flushing 0x74810 - 0x74820
smmu1_S_IDR1.secure : 0x0
after increase queue counter
after waiting command to process
smmuAddCommand:: END: PROD = 0x2  COND = 0x2
main(): Finish SMMU setup
start to set up translation table
Successfully set up translation table
This is HPS test.
Net:
Warning: ethernet@10830000 (eth2) using random MAC address - 0a:6a:f1:9e:3a:f6
eth2: ethernet@10830000
Hit any key to stop autoboot: 0
3035136 bytes read in 516 ms (5.6 MiB/s)
...FPGA reconfiguration OK!
50510336 bytes read in 8467 ms (5.7 MiB/s)
27402 bytes read in 18 ms (1.5 MiB/s)
## Flattened Device Tree blob at 86000000
   Booting using the fdt blob at 0x86000000
Working FDT set to 86000000
   Loading Device Tree to 00000000beb16000, end 00000000beb1fb09 ... OK
Working FDT set to beb16000

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.18.2-g232e81af478e (altera@BQ6BH74) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #4 SMP PREEMPT Thu Jul  2 13:44:02 EDT 2026
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Eagle
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xbfdf1180-0xbfdf37ff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000bfffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] cma: Reserved 32 MiB at 0x00000000bca00000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 25 pages/cpu s62488 r8192 d31720 u102400
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GICv3 CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait
[    0.000000] printk: log buffer data + meta data: 131072 + 458752 = 589824 bytes
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 1MB
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000bea16000-0x00000000beb16000] (1MB)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 262144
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
[    0.000233] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.001160] Console: colour dummy device 80x25
[    0.001329] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001344] pid_max: default: 32768 minimum: 301
[    0.001500] LSM: initializing lsm=capability
[    0.001682] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.001697] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.005052] rcu: Hierarchical SRCU implementation.
[    0.005058] rcu:     Max phase no-delay instances is 1000.
[    0.005360] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.005573] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.006701] EFI services will not be available.
[    0.007015] smp: Bringing up secondary CPUs ...
[    0.007757] Detected VIPT I-cache on CPU1
[    0.007920] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.007939] GICv3: CPU1: using allocated LPI pending table @0x0000000085490000
[    0.007997] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.008991] CPU features: detected: Spectre-v4
[    0.009008] CPU features: detected: Spectre-BHB
[    0.009015] CPU features: detected: SSBS not fully self-synchronizing
[    0.009018] Detected PIPT I-cache on CPU2
[    0.009095] GICv3: CPU2: found redistributor 200 region 0:0x000000001d0a0000
[    0.009106] GICv3: CPU2: using allocated LPI pending table @0x00000000854a0000
[    0.009150] CPU2: Booted secondary processor 0x0000000200 [0x414fd0b1]
[    0.009971] Detected PIPT I-cache on CPU3
[    0.010032] GICv3: CPU3: found redistributor 300 region 0:0x000000001d0c0000
[    0.010042] GICv3: CPU3: using allocated LPI pending table @0x00000000854b0000
[    0.010074] CPU3: Booted secondary processor 0x0000000300 [0x414fd0b1]
[    0.010195] smp: Brought up 1 node, 4 CPUs
[    0.010205] SMP: Total of 4 processors activated.
[    0.010209] CPU: All CPU(s) started at EL2
[    0.010213] CPU features: detected: 32-bit EL0 Support
[    0.010218] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[    0.010222] CPU features: detected: Common not Private translations
[    0.010226] CPU features: detected: CRC32 instructions
[    0.010235] CPU features: detected: RCpc load-acquire (LDAPR)
[    0.010240] CPU features: detected: LSE atomic instructions
[    0.010243] CPU features: detected: Privileged Access Never
[    0.010246] CPU features: detected: PMUv3
[    0.010249] CPU features: detected: RAS Extension Support
[    0.010256] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.010334] alternatives: applying system-wide alternatives
[    0.017598] CPU features: detected: Hardware dirty bit management on CPU2-3
[    0.018019] Memory: 906392K/1048576K available (18880K kernel code, 5422K rwdata, 13136K rodata, 11712K init, 694K bss, 104456K reserved, 32768K cma-reserved)
[    0.019297] devtmpfs: initialized
[    0.026680] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.026734] posixtimers hash table entries: 2048 (order: 3, 32768 bytes, linear)
[    0.027075] futex hash table entries: 1024 (65536 bytes on 1 NUMA nodes, total 64 KiB, linear).
[    0.029073] 20240 pages in range for non-PLT usage
[    0.029083] 511760 pages in range for PLT usage
[    0.029395] pinctrl core: initialized pinctrl subsystem
[    0.031629] DMI not present or invalid.
[    0.034886] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.036560] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.037421] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.038290] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.038348] audit: initializing netlink subsys (disabled)
[    0.038654] audit: type=2000 audit(0.032:1): state=initialized audit_enabled=0 res=1
[    0.040059] thermal_sys: Registered thermal governor 'step_wise'
[    0.040064] thermal_sys: Registered thermal governor 'power_allocator'
[    0.040137] cpuidle: using governor menu
[    0.040404] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.040510] ASID allocator initialised with 65536 entries
[    0.042927] Serial: AMBA PL011 UART driver
[    0.065581] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[    0.065598] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[    0.065604] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[    0.065607] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[    0.065611] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.065614] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[    0.065618] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[    0.065621] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[    0.070062] ACPI: Interpreter disabled.
[    0.074020] iommu: Default domain type: Translated
[    0.074044] iommu: DMA domain TLB invalidation policy: strict mode
[    0.074198] gpio-regulator soc@0:regulator-1p8v: probe with driver gpio-regulator failed with error -12
[    0.075828] SCSI subsystem initialized
[    0.076294] usbcore: registered new interface driver usbfs
[    0.076326] usbcore: registered new interface driver hub
[    0.076340] usbcore: registered new device driver usb
[    0.076528] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests (id=vbus)
[    0.077104] pps_core: LinuxPPS API ver. 1 registered
[    0.077107] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.077114] PTP clock support registered
[    0.077224] EDAC MC: Ver: 3.0.0
[    0.077689] scmi_core: SCMI protocol bus registered
[    0.078397] FPGA manager framework
[    0.079580] vgaarb: loaded
[    0.080366] clocksource: Switched to clocksource arch_sys_counter
[    0.080832] VFS: Disk quotas dquot_6.6.0
[    0.080869] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.081381] pnp: PnP ACPI: disabled
[    0.085158] NET: Registered PF_INET protocol family
[    0.085450] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.086308] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.086369] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.086384] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.086497] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.087502] TCP: Hash tables configured (established 8192 bind 8192)
[    0.087705] UDP hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.087819] UDP-Lite hash table entries: 512 (order: 3, 32768 bytes, linear)
[    0.088129] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.088801] RPC: Registered named UNIX socket transport module.
[    0.088809] RPC: Registered udp transport module.
[    0.088811] RPC: Registered tcp transport module.
[    0.088813] RPC: Registered tcp-with-tls transport module.
[    0.088814] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.088835] PCI: CLS 0 bytes, default 64
[    0.097240] kvm [1]: nv: 568 coarse grained trap handlers
[    0.097670] kvm [1]: IPA Size Limit: 40 bits
[    0.097785] kvm [1]: GICv3: no GICV resource entry
[    0.097796] kvm [1]: disabling GICv2 emulation
[    0.097838] kvm [1]: GIC system register CPU interface enabled
[    0.097853] kvm [1]: Cannot register interrupt 9
[    0.099303] Initialise system trusted keyrings
[    0.099721] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.100178] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.100576] NFS: Registering the id_resolver key type
[    0.100601] Key type id_resolver registered
[    0.100603] Key type id_legacy registered
[    0.100639] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.100644] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.100924] 9p: Installing v9fs 9p2000 file system support
[    0.124696] Key type asymmetric registered
[    0.124710] Asymmetric key parser 'x509' registered
[    0.124798] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 244)
[    0.124809] io scheduler mq-deadline registered
[    0.124814] io scheduler kyber registered
[    0.124878] io scheduler bfq registered
[    0.131847] ledtrig-cpu: registered to indicate activity on CPUs
[    0.145734] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.148681] printk: legacy console [ttyS0] disabled
[    0.148907] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[    0.148998] printk: legacy console [ttyS0] enabled
[    1.363701] msm_serial: driver initialized
[    1.368010] SuperH (H)SCI(F) driver initialized
[    1.372606] STM32 USART driver initialized
[    1.377542] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x001c1fef)
[    1.387086] arm-smmu-v3 16000000.iommu: allocated 65536 entries for cmdq
[    1.394161] arm-smmu-v3 16000000.iommu: allocated 32768 entries for evtq
[    1.401248] arm-smmu-v3 16000000.iommu: SMMU currently enabled! Resetting...
[    1.408338] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[    1.417143] platform firmware:svc: Adding to iommu group 0
[    1.422723] platform 10808000.mmc0: Adding to iommu group 1
[    1.428298] platform 10db0000.dma-controller: Adding to iommu group 2
[    1.434735] platform 10dc0000.dma-controller: Adding to iommu group 3
[    1.441232] platform 11000000.usb1: Adding to iommu group 4
[    1.446862] platform 10810000.ethernet: Adding to iommu group 5
[    1.452783] platform 10830000.ethernet: Adding to iommu group 6
[    1.467265] loop: module loaded
[    1.472090] megasas: 07.734.00.00-rc1
[    1.479760] tun: Universal TUN/TAP device driver, 1.6
[    1.485444] thunder_xcv, ver 1.0
[    1.488702] thunder_bgx, ver 1.0
[    1.491923] nicpf, ver 1.0
[    1.495294] e1000: Intel(R) PRO/1000 Network Driver
[    1.500159] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    1.505895] e1000e: Intel(R) PRO/1000 Network Driver
[    1.510834] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    1.516752] igb: Intel(R) Gigabit Ethernet Network Driver
[    1.522125] igb: Copyright (c) 2007-2014 Intel Corporation.
[    1.527681] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.533918] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.539963] sky2: driver version 1.30
[    1.544900] socfpga-dwmac 10810000.ethernet: IRQ eth_wake_irq not found
[    1.551502] socfpga-dwmac 10810000.ethernet: IRQ eth_lpi not found
[    1.557654] socfpga-dwmac 10810000.ethernet: IRQ sfty not found
[    1.563627] socfpga-dwmac 10810000.ethernet: "mac-mode" property used for gmii but differs to "phy-mode" of rgmii-id, and will be ignored. Please report.
[    1.578091] socfpga-dwmac 10810000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.585228] socfpga-dwmac 10810000.ethernet:         XGMAC2
[    1.590176] socfpga-dwmac 10810000.ethernet: DMA HW capability register supported
[    1.597626] socfpga-dwmac 10810000.ethernet: RX Checksum Offload Engine supported
[    1.605079] socfpga-dwmac 10810000.ethernet: COE Type 1
[    1.610278] socfpga-dwmac 10810000.ethernet: TX Checksum insertion supported
[    1.617291] socfpga-dwmac 10810000.ethernet: TSO supported
[    1.622749] socfpga-dwmac 10810000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    1.630725] socfpga-dwmac 10810000.ethernet: device MAC address ee:76:59:7e:02:4d
[    1.638174] socfpga-dwmac 10810000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.645366] socfpga-dwmac 10810000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.652467] socfpga-dwmac 10810000.ethernet: TSO feature enabled
[    1.658443] socfpga-dwmac 10810000.ethernet: SPH feature enabled
[    1.664421] socfpga-dwmac 10810000.ethernet: Using 40/40 bits DMA host/device width
[    1.675611] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[    1.682227] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[    1.688378] socfpga-dwmac 10830000.ethernet: IRQ sfty not found
[    1.694762] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.701877] socfpga-dwmac 10830000.ethernet:         XGMAC2
[    1.706820] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[    1.714269] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[    1.721714] socfpga-dwmac 10830000.ethernet: COE Type 1
[    1.726913] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[    1.733926] socfpga-dwmac 10830000.ethernet: TSO supported
[    1.739383] socfpga-dwmac 10830000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    1.747348] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.754533] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.761632] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[    1.767608] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[    1.773586] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[    1.812130] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.817667] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    1.825593] xhci-hcd xhci-hcd.0.auto: hcc params 0x0110ffcc hci version 0x110 quirks 0x0000808000000010
[    1.835021] xhci-hcd xhci-hcd.0.auto: irq 57, io mem 0x11000000
[    1.841098] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.846566] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    1.854202] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.1 Enhanced SuperSpeed
[    1.862579] hub 1-0:1.0: USB hub found
[    1.866354] hub 1-0:1.0: 1 port detected
[    1.870491] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.878814] hub 2-0:1.0: USB hub found
[    1.882559] hub 2-0:1.0: 1 port detected
[    1.887011] usbcore: registered new interface driver usb-storage
[    1.894668] i2c_dev: i2c /dev entries driver
[    1.903587] sdhci: Secure Digital Host Controller Interface driver
[    1.909801] sdhci: Copyright(c) Pierre Ossman
[    1.914521] Synopsys Designware Multimedia Card Interface Driver
[    1.920929] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.928461] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[    1.935703] usbcore: registered new interface driver usbhid
[    1.941273] usbhid: USB HID core driver
[    1.946938] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 (0,8000003f) counters available
[    1.958408] NET: Registered PF_PACKET protocol family
[    1.963637] 9pnet: Installing 9P2000 support
[    1.967989] Key type dns_resolver registered
[    1.970776] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[    1.977991] registered taskstats version 1
[    1.984554] Loading compiled-in X.509 certificates
[    1.994444] Demotion targets for Node 0: null
[    2.011875] stratix10-svc firmware:svc: Registered IRQ 67 for sip async operations
[    2.029897] Intel Service Layer Driver Initialized
[    2.038948] of_cfs_init
[    2.041742] of_cfs_init: OK
[    2.044838] clk: Disabling unused clocks
[    2.048872] PM: genpd: Disabling unused power domains
[    2.054303] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[    2.061016] check access for rdinit=/init failed: -2, ignoring
[    2.066970] Waiting for root device /dev/mmcblk0p2...
[    2.109262] mmc0: new high speed SDHC card at address aaaa
[    2.115755] mmcblk0: mmc0:aaaa SK32G 29.7 GiB
[    2.123424]  mmcblk0: p1 p2
[    2.124413] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    2.135089] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    2.179254] EXT4-fs (mmcblk0p2): mounted filesystem 15d8cf65-1d3c-48ea-8e1b-cf1fa77da03b r/w with ordered data mode. Quota mode: none.
[    2.191427] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    2.198568] devtmpfs: mounted
[    2.252157] Freeing unused kernel memory: 11712K
[    2.257201] Run /sbin/init as init process
[    2.277666] hub 1-1:1.0: USB hub found
[    2.281547] hub 1-1:1.0: 5 ports detected
[    2.388448] usb 2-1: new SuperSpeed USB device number 2 using xhci-hcd
[    2.417551] hub 2-1:1.0: USB hub found
[    2.421382] hub 2-1:1.0: 4 ports detected
INIT: version 3.04 booting
Starting udev
[    3.000663] usb 1-1.5: new high-speed USB device number 3 using xhci-hcd
[    3.168444] usb 2-1.2: new SuperSpeed USB device number 3 using xhci-hcd
[    3.190517] usb-storage 2-1.2:1.0: USB Mass Storage device detected
[    3.197503] scsi host0: usb-storage 2-1.2:1.0
[    3.524095] udevd[115]: starting version 3.2.12
[    4.229159] scsi 0:0:0:0: Direct-Access     PNY      PNY ELITE PSSD   0    PQ: 0 ANSI: 6
[    4.238676] sd 0:0:0:0: [sda] 1875385008 512-byte logical blocks: (960 GB/894 GiB)
[    4.246482] sd 0:0:0:0: [sda] Write Protect is off
[    4.251520] sd 0:0:0:0: [sda] Write cache: enabled, read cache: enabled, doesn't support DPO or FUA
[    4.300871]  sda: sda1
[    4.303407] sd 0:0:0:0: [sda] Attached SCSI disk
[    4.588350] random: crng init done
[    4.656832] udevd[120]: starting eudev-3.2.12
[    5.732392] EXT4-fs (mmcblk0p2): re-mounted 15d8cf65-1d3c-48ea-8e1b-cf1fa77da03b.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar  9 12:35:27 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5misc/rtc': No such file or directory
Configuring network interfaces... [    6.089303] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-0
[    6.099757] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-1
[    6.110085] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-2
[    6.120801] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-3
[    6.130691] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-4
[    6.141446] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-5
[    6.151411] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-6
[    6.162178] socfpga-dwmac 10830000.ethernet eth1: Register MEM_TYPE_PAGE_POOL RxQ-7
[    6.198591] socfpga-dwmac 10830000.ethernet eth1: PHY [stmmac-2:01] driver [ADIN1300] (irq=POLL)
[    6.207371] ADIN1300 stmmac-2:01: No translation available for devad: 3 reg: 0001
[    6.216057] socfpga-dwmac 10830000.ethernet eth1: No Safety Features support found
[    6.224577] socfpga-dwmac 10830000.ethernet eth1: IEEE 1588-2008 Advanced Timestamp supported
[    6.233814] socfpga-dwmac 10830000.ethernet eth1: registered PTP clock
[    6.240407] socfpga-dwmac 10830000.ethernet eth1: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[   10.341296] socfpga-dwmac 10830000.ethernet eth1: Link is Up - 1Gbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.52, server 192.168.68.1
udhcpc: lease of 192.168.68.52 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:



</pre>