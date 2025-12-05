

<pre>

U-Boot SPL 2025.07-g1a3beeb02220-dirty (Nov 18 2025 - 10:07:04 -0500)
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
NOTICE:  BL31: Built : 21:24:28, Nov 16 2025


U-Boot 2025.07-ga1a6d1b51410-dirty (Nov 18 2025 - 17:11:26 -0500)axe5_eagle

CPU: Altera FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Eagle
DRAM:  1 GiB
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
Warning: ethernet@10830000 (eth2) using random MAC address - 6a:57:93:f6:0e:46
eth2: ethernet@10830000
Hit any key to stop autoboot:  0
3256320 bytes read in 557 ms (5.6 MiB/s)
....FPGA reconfiguration OK!
47098368 bytes read in 7900 ms (5.7 MiB/s)
27486 bytes read in 19 ms (1.4 MiB/s)
## Flattened Device Tree blob at 86000000
   Booting using the fdt blob at 0x86000000
Working FDT set to 86000000
   Loading Device Tree to 00000000beb16000, end 00000000beb1fb5d ... OK
Working FDT set to beb16000

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.12.33-g2829e59302e9-dirty (soceds@soceds) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Tue Nov 18 17:34:11 EST 2025
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Eagle
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xbfdef480-0xbfdf1abf]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000bfffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] cma: Reserved 32 MiB at 0x00000000bca00000 on node -1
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
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 262144
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] software IO TLB: SWIOTLB bounce buffer size adjusted to 1MB
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000bea16000-0x00000000beb16000] (1MB)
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
[    0.000528] clocksource: timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604467 ns
[    0.001225] Console: colour dummy device 80x25
[    0.001390] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001406] pid_max: default: 32768 minimum: 301
[    0.001504] LSM: initializing lsm=capability
[    0.001696] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.001710] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.016911] rcu: Hierarchical SRCU implementation.
[    0.016918] rcu:     Max phase no-delay instances is 1000.
[    0.017175] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.020198] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.021404] EFI services will not be available.
[    0.024121] smp: Bringing up secondary CPUs ...
[    0.028521] Detected VIPT I-cache on CPU1
[    0.028658] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.028676] GICv3: CPU1: using allocated LPI pending table @0x0000000085090000
[    0.028743] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.032687] CPU features: detected: Spectre-v4
[    0.032697] CPU features: detected: Spectre-BHB
[    0.032702] CPU features: detected: SSBS not fully self-synchronizing
[    0.032705] Detected PIPT I-cache on CPU2
[    0.032763] GICv3: CPU2: found redistributor 200 region 0:0x000000001d0a0000
[    0.032774] GICv3: CPU2: using allocated LPI pending table @0x00000000850a0000
[    0.032809] CPU2: Booted secondary processor 0x0000000200 [0x414fd0b1]
[    0.040625] Detected PIPT I-cache on CPU3
[    0.040665] GICv3: CPU3: found redistributor 300 region 0:0x000000001d0c0000
[    0.040675] GICv3: CPU3: using allocated LPI pending table @0x00000000850b0000
[    0.040703] CPU3: Booted secondary processor 0x0000000300 [0x414fd0b1]
[    0.040854] smp: Brought up 1 node, 4 CPUs
[    0.040862] SMP: Total of 4 processors activated.
[    0.040865] CPU: All CPU(s) started at EL2
[    0.040870] CPU features: detected: 32-bit EL0 Support
[    0.040873] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[    0.040879] CPU features: detected: Common not Private translations
[    0.040884] CPU features: detected: CRC32 instructions
[    0.040891] CPU features: detected: RCpc load-acquire (LDAPR)
[    0.040894] CPU features: detected: LSE atomic instructions
[    0.040898] CPU features: detected: Privileged Access Never
[    0.040900] CPU features: detected: RAS Extension Support
[    0.040905] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.040989] alternatives: applying system-wide alternatives
[    0.047846] CPU features: detected: Hardware dirty bit management on CPU2-3
[    0.048273] Memory: 909764K/1048576K available (18304K kernel code, 4906K rwdata, 12104K rodata, 10496K init, 746K bss, 101136K reserved, 32768K cma-reserved)
[    0.049538] devtmpfs: initialized
[    0.053892] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.053919] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.056433] 21056 pages in range for non-PLT usage
[    0.056440] 512576 pages in range for PLT usage
[    0.056932] pinctrl core: initialized pinctrl subsystem
[    0.058205] DMI not present or invalid.
[    0.060575] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.062144] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.062560] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.063339] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.063404] audit: initializing netlink subsys (disabled)
[    0.064035] audit: type=2000 audit(0.056:1): state=initialized audit_enabled=0 res=1
[    0.065379] thermal_sys: Registered thermal governor 'step_wise'
[    0.065386] thermal_sys: Registered thermal governor 'power_allocator'
[    0.065474] cpuidle: using governor menu
[    0.065704] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.065793] ASID allocator initialised with 65536 entries
[    0.067213] Serial: AMBA PL011 UART driver
[    0.078472] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[    0.078482] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[    0.078485] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[    0.078486] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[    0.078488] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.078490] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[    0.078492] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[    0.078493] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[    0.081874] ACPI: Interpreter disabled.
[    0.083141] iommu: Default domain type: Translated
[    0.083157] iommu: DMA domain TLB invalidation policy: strict mode
[    0.085542] SCSI subsystem initialized
[    0.085954] usbcore: registered new interface driver usbfs
[    0.085984] usbcore: registered new interface driver hub
[    0.085998] usbcore: registered new device driver usb
[    0.086186] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests (id=vbus)
[    0.086689] pps_core: LinuxPPS API ver. 1 registered
[    0.086692] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.086699] PTP clock support registered
[    0.086809] EDAC MC: Ver: 3.0.0
[    0.087221] scmi_core: SCMI protocol bus registered
[    0.087772] FPGA manager framework
[    0.087833] Advanced Linux Sound Architecture Driver Initialized.
[    0.089034] vgaarb: loaded
[    0.089734] clocksource: Switched to clocksource arch_sys_counter
[    0.090097] VFS: Disk quotas dquot_6.6.0
[    0.090134] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.090402] pnp: PnP ACPI: disabled
[    0.096235] NET: Registered PF_INET protocol family
[    0.096441] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.097509] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.097626] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.097642] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.097747] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.098742] TCP: Hash tables configured (established 8192 bind 8192)
[    0.098911] UDP hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.098940] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.099112] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.099699] RPC: Registered named UNIX socket transport module.
[    0.099706] RPC: Registered udp transport module.
[    0.099709] RPC: Registered tcp transport module.
[    0.099712] RPC: Registered tcp-with-tls transport module.
[    0.099717] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.099734] PCI: CLS 0 bytes, default 64
[    0.108109] kvm [1]: nv: 554 coarse grained trap handlers
[    0.108715] kvm [1]: IPA Size Limit: 40 bits
[    0.108790] kvm [1]: GICv3: no GICV resource entry
[    0.108797] kvm [1]: disabling GICv2 emulation
[    0.108839] kvm [1]: GIC system register CPU interface enabled
[    0.108850] kvm [1]: Cannot register interrupt 9
[    0.110490] Initialise system trusted keyrings
[    0.110900] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.111310] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.111700] NFS: Registering the id_resolver key type
[    0.111733] Key type id_resolver registered
[    0.111737] Key type id_legacy registered
[    0.111764] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.111770] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.111930] 9p: Installing v9fs 9p2000 file system support
[    0.159213] Key type asymmetric registered
[    0.159225] Asymmetric key parser 'x509' registered
[    0.159293] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
[    0.159303] io scheduler mq-deadline registered
[    0.159309] io scheduler kyber registered
[    0.159363] io scheduler bfq registered
[    0.172010] ledtrig-cpu: registered to indicate activity on CPUs
[    0.203389] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.206441] printk: legacy console [ttyS0] disabled
[    0.206726] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[    0.206807] printk: legacy console [ttyS0] enabled
[    1.402565] msm_serial: driver initialized
[    1.406907] SuperH (H)SCI(F) driver initialized
[    1.411486] STM32 USART driver initialized
[    1.416485] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x001c1fef)
[    1.426760] arm-smmu-v3 16000000.iommu: allocated 65536 entries for cmdq
[    1.433922] arm-smmu-v3 16000000.iommu: allocated 32768 entries for evtq
[    1.441040] arm-smmu-v3 16000000.iommu: SMMU currently enabled! Resetting...
[    1.448141] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[    1.463572] loop: module loaded
[    1.468189] megasas: 07.727.03.00-rc1
[    1.476991] tun: Universal TUN/TAP device driver, 1.6
[    1.482846] thunder_xcv, ver 1.0
[    1.486090] thunder_bgx, ver 1.0
[    1.489323] nicpf, ver 1.0
[    1.492719] hns3: Hisilicon Ethernet Network Driver for Hip08 Family - version
[    1.499929] hns3: Copyright (c) 2017 Huawei Corporation.
[    1.505249] hclge is initializing
[    1.508644] e1000: Intel(R) PRO/1000 Network Driver
[    1.513501] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    1.519248] e1000e: Intel(R) PRO/1000 Network Driver
[    1.524188] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    1.530098] igb: Intel(R) Gigabit Ethernet Network Driver
[    1.535470] igb: Copyright (c) 2007-2014 Intel Corporation.
[    1.541034] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.547273] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.553312] sky2: driver version 1.30
[    1.559430] socfpga-dwmac 10810000.ethernet: Adding to iommu group 0
[    1.566511] socfpga-dwmac 10810000.ethernet: IRQ eth_wake_irq not found
[    1.573113] socfpga-dwmac 10810000.ethernet: IRQ eth_lpi not found
[    1.579269] socfpga-dwmac 10810000.ethernet: IRQ sfty not found
[    1.585433] socfpga-dwmac 10810000.ethernet: SMTG Hub Cross Timestamp supported
[    1.593349] socfpga-dwmac 10810000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.600479] socfpga-dwmac 10810000.ethernet:         XGMAC2
[    1.605431] socfpga-dwmac 10810000.ethernet: DMA HW capability register supported
[    1.612886] socfpga-dwmac 10810000.ethernet: RX Checksum Offload Engine supported
[    1.620333] socfpga-dwmac 10810000.ethernet: COE Type 1
[    1.625532] socfpga-dwmac 10810000.ethernet: TX Checksum insertion supported
[    1.632547] socfpga-dwmac 10810000.ethernet: TSO supported
[    1.638026] socfpga-dwmac 10810000.ethernet: device MAC address 36:cb:5f:14:88:2a
[    1.645478] socfpga-dwmac 10810000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.652666] socfpga-dwmac 10810000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.659769] socfpga-dwmac 10810000.ethernet: TSO feature enabled
[    1.665749] socfpga-dwmac 10810000.ethernet: SPH feature enabled
[    1.671730] socfpga-dwmac 10810000.ethernet: Using 40/40 bits DMA host/device width
[    1.682894] socfpga-dwmac 10830000.ethernet: Adding to iommu group 1
[    1.689779] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[    1.696376] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[    1.702529] socfpga-dwmac 10830000.ethernet: IRQ sfty not found
[    1.708571] socfpga-dwmac 10830000.ethernet: SMTG Hub Cross Timestamp supported
[    1.716099] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.723205] socfpga-dwmac 10830000.ethernet:         XGMAC2
[    1.728148] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[    1.735597] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[    1.743044] socfpga-dwmac 10830000.ethernet: COE Type 1
[    1.748243] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[    1.755258] socfpga-dwmac 10830000.ethernet: TSO supported
[    1.760719] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.767917] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.775020] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[    1.780997] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[    1.786976] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[    1.797953] dwc3 11000000.usb1: Adding to iommu group 2
[    1.828905] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.834447] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    1.842393] xhci-hcd xhci-hcd.0.auto: hcc params 0x0110ffcc hci version 0x110 quirks 0x0000808000000010
[    1.851827] xhci-hcd xhci-hcd.0.auto: irq 57, io mem 0x11000000
[    1.857883] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.863346] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    1.870979] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.1 Enhanced SuperSpeed
[    1.879051] hub 1-0:1.0: USB hub found
[    1.882831] hub 1-0:1.0: 1 port detected
[    1.886963] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.895329] hub 2-0:1.0: USB hub found
[    1.899076] hub 2-0:1.0: 1 port detected
[    1.903591] usbcore: registered new interface driver usb-storage
[    1.911227] i2c_dev: i2c /dev entries driver
[    1.921434] sdhci: Secure Digital Host Controller Interface driver
[    1.927659] sdhci: Copyright(c) Pierre Ossman
[    1.932367] Synopsys Designware Multimedia Card Interface Driver
[    1.938780] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.944651] sdhci-cdns 10808000.mmc0: Adding to iommu group 3
[    1.945692] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[    1.957822] usbcore: registered new interface driver usbhid
[    1.963387] usbhid: USB HID core driver
[    1.970111] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 (0,8000003f) counters available
[    1.983947] NET: Registered PF_PACKET protocol family
[    1.985879] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[    1.989167] 9pnet: Installing 9P2000 support
[    2.001162] Key type dns_resolver registered
[    2.011012] registered taskstats version 1
[    2.015514] Loading compiled-in X.509 certificates
[    2.024855] Demotion targets for Node 0: null
[    2.048972] stratix10-svc firmware:svc: Adding to iommu group 4
[    2.057916] stratix10-svc firmware:svc: Registered IRQ 67 for sip async operations
[    2.073144] mmc0: new high speed SD card at address e624
[    2.077020] Intel Service Layer Driver Initialized
[    2.084907] mmcblk0: mmc0:e624 SU02G 1.84 GiB
[    2.088342] of_cfs_init
[    2.091929] of_cfs_init: OK
[    2.093743]  mmcblk0: p1 p2
[    2.095059] clk: Disabling unused clocks
[    2.101513] PM: genpd: Disabling unused power domains
[    2.106557] ALSA device list:
[    2.109511]   No soundcards found.
[    2.113393] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[    2.122365] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    2.133757] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    2.173474] EXT4-fs (mmcblk0p2): mounted filesystem a38dc33f-c233-4439-9195-cbdd663cf45e r/w with ordered data mode. Quota mode: none.
[    2.185621] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    2.216475] devtmpfs: mounted
[    2.265684] Freeing unused kernel memory: 10496K
[    2.270634] Run /sbin/init as init process
[    2.286576] hub 1-1:1.0: USB hub found
[    2.290475] hub 1-1:1.0: 5 ports detected
[    2.397803] usb 2-1: new SuperSpeed USB device number 2 using xhci-hcd
[    2.426408] hub 2-1:1.0: USB hub found
[    2.430217] hub 2-1:1.0: 4 ports detected
INIT: version 3.04 booting
[    2.993823] usb 1-1.5: new high-speed USB device number 3 using xhci-hcd
Starting udev
[    3.570969] udevd[114]: starting version 3.2.12
[    4.741736] random: crng init done
[    4.818527] udevd[115]: starting eudev-3.2.12
[    5.626105] EXT4-fs (mmcblk0p2): re-mounted a38dc33f-c233-4439-9195-cbdd663cf45e.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar 16 22:40:23 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5
Configuring network interfaces... [    5.977268] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[    5.986749] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[    5.995404] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[    6.004359] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[    6.012854] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[    6.021536] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[    6.030228] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[    6.039225] socfpga-dwmac 10810000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    6.075901] socfpga-dwmac 10810000.ethernet eth0: PHY [stmmac-0:01] driver [ADIN1300] (irq=POLL)
[    6.084807] socfpga-dwmac 10810000.ethernet eth0: No Safety Features support found
[    6.092374] socfpga-dwmac 10810000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    6.101535] socfpga-dwmac 10810000.ethernet eth0: registered PTP clock
[    6.108098] socfpga-dwmac 10810000.ethernet eth0: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
[    8.163170] socfpga-dwmac 10810000.ethernet eth0: Link is Up - 100Mbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.105, server 192.168.68.1
udhcpc: lease of 192.168.68.105 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:



</pre>

