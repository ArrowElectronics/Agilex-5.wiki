
<pre>


U-Boot SPL 2025.01-g8f306de87f59-dirty (May 23 2025 - 06:33:32 -0400)
Reset state: Cold
MPU          1250000 kHz
L4 Main       400000 kHz
L4 sys free   100000 kHz
L4 MP         200000 kHz
L4 SP         100000 kHz
SDMMC          50000 kHz
is_ddr_csr_clkgen_locked: ddr csr io96b_0 clkgenA is successfully locked
io96b_cal_status: Calibration for IO96B instance 0x18400400 done at 0 msec!
init_mem_cal: Initial DDR calibration IO96B_0 succeed
DDR: Calibration success
io96b_mb_init: num_instance 1
io96b_mb_init: get memory interface IO96B 0
io96b_mb_init: IO96B 0 mem_interface 0: ip_type_ret: 0x1
io96b_mb_init: IO96B 0 mem_interface 0: instance_id_ret: 0x0
io96b_mb_init: IO96B 0: num_mem_interface: 0x1
LPDDR4: 1024 MiB
ecc_enable_status: ECC enable status: 0
DDR: size check success
DDR: firewall init success
DDR: init success
Bloblist at 72000 not found (err=-2)
WDT:   Not starting watchdog@10d00200
Trying to boot from MMC1
## Checking hash(es) for config board-0 ... OK
## Checking hash(es) for Image atf ... crc32+ OK
## Checking hash(es) for Image uboot ... crc32+ OK
## Checking hash(es) for Image fdt-0 ... crc32+ OK
NOTICE:  SOCFPGA: Boot Core = 0
NOTICE:  SOCFPGA: CPU ID = 0
NOTICE:  SOCFPGA: Setting CLUSTERECTRL_EL1
NOTICE:  BL31: v2.12.0(release):QPDS25.1_REL_GSRD_PR
NOTICE:  BL31: Built : 06:30:54, May 23 2025


U-Boot 2025.01-g8f306de87f59-dirty (May 23 2025 - 06:33:32 -0400)axe5_eagle

CPU:   Intel FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Eagle
DRAM:  1 GiB
Core:  47 devices, 24 uclasses, devicetree: separate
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
Net:   No ethernet found.
Hit any key to stop autoboot:  0
3104768 bytes read in 144 ms (20.6 MiB/s)
...FPGA reconfiguration OK!
46768640 bytes read in 2035 ms (21.9 MiB/s)
24717 bytes read in 13 ms (1.8 MiB/s)
## Flattened Device Tree blob at 86000000
   Booting using the fdt blob at 0x86000000
Working FDT set to 86000000
   Loading Device Tree to 00000000beb06000, end 00000000beb0f08c ... OK
Working FDT set to beb06000

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.12.11-g78d104a9006e-dirty (soceds@soceds) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Fri May 23 11:45:23 EDT 2025
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Eagle
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] NODE_DATA(0) allocated [mem 0xbfdf3880-0xbfdf5ebf]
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
[    0.000000] percpu: Embedded 25 pages/cpu s61656 r8192 d32552 u102400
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
[    0.000000] software IO TLB: mapped [mem 0x00000000bc900000-0x00000000bca00000] (1MB)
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
[    0.001117] Console: colour dummy device 80x25
[    0.001278] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001293] pid_max: default: 32768 minimum: 301
[    0.001390] LSM: initializing lsm=capability
[    0.001589] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.001607] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.012628] rcu: Hierarchical SRCU implementation.
[    0.012636] rcu:     Max phase no-delay instances is 1000.
[    0.012895] Timer migration: 1 hierarchy levels; 8 children per group; 1 crossnode level
[    0.013115] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.014299] EFI services will not be available.
[    0.016080] smp: Bringing up secondary CPUs ...
[    0.024465] Detected VIPT I-cache on CPU1
[    0.024576] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.024591] GICv3: CPU1: using allocated LPI pending table @0x0000000085090000
[    0.024641] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.036354] CPU features: detected: Spectre-v4
[    0.036364] CPU features: detected: Spectre-BHB
[    0.036368] CPU features: detected: SSBS not fully self-synchronizing
[    0.036375] Detected PIPT I-cache on CPU2
[    0.036437] GICv3: CPU2: found redistributor 200 region 0:0x000000001d0a0000
[    0.036448] GICv3: CPU2: using allocated LPI pending table @0x00000000850a0000
[    0.036478] CPU2: Booted secondary processor 0x0000000200 [0x414fd0b1]
[    0.040665] Detected PIPT I-cache on CPU3
[    0.040710] GICv3: CPU3: found redistributor 300 region 0:0x000000001d0c0000
[    0.040720] GICv3: CPU3: using allocated LPI pending table @0x00000000850b0000
[    0.040745] CPU3: Booted secondary processor 0x0000000300 [0x414fd0b1]
[    0.040887] smp: Brought up 1 node, 4 CPUs
[    0.040895] SMP: Total of 4 processors activated.
[    0.040899] CPU: All CPU(s) started at EL2
[    0.040904] CPU features: detected: 32-bit EL0 Support
[    0.040909] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[    0.040913] CPU features: detected: Common not Private translations
[    0.040916] CPU features: detected: CRC32 instructions
[    0.040924] CPU features: detected: RCpc load-acquire (LDAPR)
[    0.040928] CPU features: detected: LSE atomic instructions
[    0.040932] CPU features: detected: Privileged Access Never
[    0.040934] CPU features: detected: RAS Extension Support
[    0.040938] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.041033] alternatives: applying system-wide alternatives
[    0.047889] CPU features: detected: Hardware dirty bit management on CPU2-3
[    0.048273] Memory: 909144K/1048576K available (18048K kernel code, 4904K rwdata, 12048K rodata, 10496K init, 745K bss, 101756K reserved, 32768K cma-reserved)
[    0.049452] devtmpfs: initialized
[    0.053324] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.053361] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.055539] 21136 pages in range for non-PLT usage
[    0.055543] 512656 pages in range for PLT usage
[    0.056089] pinctrl core: initialized pinctrl subsystem
[    0.057169] DMI not present or invalid.
[    0.059777] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.061207] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.061611] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.061859] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.061926] audit: initializing netlink subsys (disabled)
[    0.062233] audit: type=2000 audit(0.056:1): state=initialized audit_enabled=0 res=1
[    0.063133] thermal_sys: Registered thermal governor 'step_wise'
[    0.063138] thermal_sys: Registered thermal governor 'power_allocator'
[    0.063201] cpuidle: using governor menu
[    0.063485] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.063586] ASID allocator initialised with 65536 entries
[    0.065116] Serial: AMBA PL011 UART driver
[    0.074672] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[    0.074689] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[    0.074691] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[    0.074693] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[    0.074695] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.074696] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[    0.074699] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[    0.074701] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[    0.076529] ACPI: Interpreter disabled.
[    0.077508] iommu: Default domain type: Translated
[    0.077513] iommu: DMA domain TLB invalidation policy: strict mode
[    0.078089] SCSI subsystem initialized
[    0.078387] usbcore: registered new interface driver usbfs
[    0.078405] usbcore: registered new interface driver hub
[    0.078428] usbcore: registered new device driver usb
[    0.078600] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests (id=vbus)
[    0.079003] pps_core: LinuxPPS API ver. 1 registered
[    0.079007] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.079021] PTP clock support registered
[    0.079095] EDAC MC: Ver: 3.0.0
[    0.079473] scmi_core: SCMI protocol bus registered
[    0.079929] FPGA manager framework
[    0.080025] Advanced Linux Sound Architecture Driver Initialized.
[    0.081339] vgaarb: loaded
[    0.081999] clocksource: Switched to clocksource arch_sys_counter
[    0.082316] VFS: Disk quotas dquot_6.6.0
[    0.082351] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.082639] pnp: PnP ACPI: disabled
[    0.088199] NET: Registered PF_INET protocol family
[    0.088489] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.089611] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.089729] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.089745] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.089815] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.090754] TCP: Hash tables configured (established 8192 bind 8192)
[    0.090932] UDP hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.090964] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.091133] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.091694] RPC: Registered named UNIX socket transport module.
[    0.091701] RPC: Registered udp transport module.
[    0.091704] RPC: Registered tcp transport module.
[    0.091707] RPC: Registered tcp-with-tls transport module.
[    0.091711] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.091727] PCI: CLS 0 bytes, default 64
[    0.099696] kvm [1]: nv: 554 coarse grained trap handlers
[    0.100230] kvm [1]: IPA Size Limit: 40 bits
[    0.100296] kvm [1]: GICv3: no GICV resource entry
[    0.100303] kvm [1]: disabling GICv2 emulation
[    0.100346] kvm [1]: GIC system register CPU interface enabled
[    0.100359] kvm [1]: Cannot register interrupt 9
[    0.101916] Initialise system trusted keyrings
[    0.102468] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.103261] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.103657] NFS: Registering the id_resolver key type
[    0.103695] Key type id_resolver registered
[    0.103699] Key type id_legacy registered
[    0.103723] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.103729] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.103890] 9p: Installing v9fs 9p2000 file system support
[    0.151047] Key type asymmetric registered
[    0.151056] Asymmetric key parser 'x509' registered
[    0.151126] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
[    0.151135] io scheduler mq-deadline registered
[    0.151141] io scheduler kyber registered
[    0.151197] io scheduler bfq registered
[    0.161540] ledtrig-cpu: registered to indicate activity on CPUs
[    0.190281] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.193203] printk: legacy console [ttyS0] disabled
[    0.193493] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 18, base_baud = 6250000) is a 16550A
[    0.193581] printk: legacy console [ttyS0] enabled
[    1.379732] msm_serial: driver initialized
[    1.384045] SuperH (H)SCI(F) driver initialized
[    1.388637] STM32 USART driver initialized
[    1.393539] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x001c1fef)
[    1.403390] arm-smmu-v3 16000000.iommu: allocated 65536 entries for cmdq
[    1.410552] arm-smmu-v3 16000000.iommu: allocated 32768 entries for evtq
[    1.417717] arm-smmu-v3 16000000.iommu: SMMU currently enabled! Resetting...
[    1.424810] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[    1.439624] loop: module loaded
[    1.443970] megasas: 07.727.03.00-rc1
[    1.452604] tun: Universal TUN/TAP device driver, 1.6
[    1.458366] thunder_xcv, ver 1.0
[    1.461592] thunder_bgx, ver 1.0
[    1.464817] nicpf, ver 1.0
[    1.468021] hns3: Hisilicon Ethernet Network Driver for Hip08 Family - version
[    1.475217] hns3: Copyright (c) 2017 Huawei Corporation.
[    1.480581] hclge is initializing
[    1.483948] e1000: Intel(R) PRO/1000 Network Driver
[    1.488806] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    1.494535] e1000e: Intel(R) PRO/1000 Network Driver
[    1.499475] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    1.505373] igb: Intel(R) Gigabit Ethernet Network Driver
[    1.510747] igb: Copyright (c) 2007-2014 Intel Corporation.
[    1.516299] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.522537] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.528568] sky2: driver version 1.30
[    1.534372] socfpga-dwmac 10830000.ethernet: Adding to iommu group 0
[    1.541578] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[    1.548192] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[    1.554348] socfpga-dwmac 10830000.ethernet: IRQ sfty not found
[    1.560525] socfpga-dwmac 10830000.ethernet: SMTG Hub Cross Timestamp supported
[    1.568446] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.575570] socfpga-dwmac 10830000.ethernet:         XGMAC2
[    1.580524] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[    1.587974] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[    1.595419] socfpga-dwmac 10830000.ethernet: COE Type 1
[    1.600617] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[    1.607636] socfpga-dwmac 10830000.ethernet: TSO supported
[    1.613106] socfpga-dwmac 10830000.ethernet: device MAC address fa:6e:ba:8a:25:09
[    1.620562] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.627751] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.634851] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[    1.640828] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[    1.646806] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[    1.658706] dwc3 11000000.usb1: Adding to iommu group 1
[    1.688945] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.694504] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    1.702461] xhci-hcd xhci-hcd.0.auto: hcc params 0x0110ffcc hci version 0x110 quirks 0x0000808000000010
[    1.711901] xhci-hcd xhci-hcd.0.auto: irq 39, io mem 0x11000000
[    1.717985] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.723455] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    1.731084] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.1 Enhanced SuperSpeed
[    1.739689] hub 1-0:1.0: USB hub found
[    1.743457] hub 1-0:1.0: 1 port detected
[    1.747605] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.755936] hub 2-0:1.0: USB hub found
[    1.759688] hub 2-0:1.0: 1 port detected
[    1.764124] usbcore: registered new interface driver usb-storage
[    1.774297] i2c_dev: i2c /dev entries driver
[    1.788855] sdhci: Secure Digital Host Controller Interface driver
[    1.795069] sdhci: Copyright(c) Pierre Ossman
[    1.800201] Synopsys Designware Multimedia Card Interface Driver
[    1.807199] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.813128] sdhci-cdns 10808000.mmc0: Adding to iommu group 2
[    1.815513] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[    1.826540] usbcore: registered new interface driver usbhid
[    1.832141] usbhid: USB HID core driver
[    1.839475] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 (0,8000003f) counters available
[    1.854967] NET: Registered PF_PACKET protocol family
[    1.856138] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[    1.860153] 9pnet: Installing 9P2000 support
[    1.872199] Key type dns_resolver registered
[    1.887270] registered taskstats version 1
[    1.891724] Loading compiled-in X.509 certificates
[    1.905325] Demotion targets for Node 0: null
[    1.909859] mmc0: new high speed SDHC card at address 0007
[    1.917653] mmcblk0: mmc0:0007 SS08G 7.21 GiB
[    1.925537] stratix10-svc firmware:svc: Adding to iommu group 3
[    1.926944]  mmcblk0: p1 p2
[    1.934211] stratix10-svc firmware:svc: Registered IRQ 49 for sip async operations
[    1.954933] Intel Service Layer Driver Initialized
[    1.963936] of_cfs_init
[    1.966509] of_cfs_init: OK
[    1.969520] clk: Disabling unused clocks
[    1.973544] PM: genpd: Disabling unused power domains
[    1.978593] ALSA device list:
[    1.981555]   No soundcards found.
[    1.985308] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[    1.995328] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    1.998025] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    2.047355] EXT4-fs (mmcblk0p2): mounted filesystem de24c46b-42b9-4656-9539-329f465ffa74 r/w with ordered data mode. Quota mode: none.
[    2.059506] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    2.073829] devtmpfs: mounted
[    2.084150] Freeing unused kernel memory: 10496K
[    2.089121] Run /sbin/init as init process
[    2.154682] hub 1-1:1.0: USB hub found
[    2.158573] hub 1-1:1.0: 5 ports detected
INIT: version 3.04 booting
[    2.262156] usb 2-1: new SuperSpeed USB device number 2 using xhci-hcd
[    2.290500] hub 2-1:1.0: USB hub found
[    2.294382] hub 2-1:1.0: 4 ports detected
Starting udev
[    2.596842] udevd[110]: starting version 3.2.12
[    2.869991] usb 1-1.5: new high-speed USB device number 3 using xhci-hcd
[    4.297989] random: crng init done
[    4.339978] udevd[112]: starting eudev-3.2.12
[    4.698249] EXT4-fs (mmcblk0p2): re-mounted de24c46b-42b9-4656-9539-329f465ffa74 r/w. Quota mode: none.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar  9 12:34:56 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5
Configuring network interfaces... [    6.553904] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[    6.563744] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[    6.573958] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[    6.583615] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[    6.593659] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[    6.603870] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[    6.613343] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[    6.623597] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    6.660288] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:01] driver [ADIN1300] (irq=POLL)
[    6.669161] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[    6.676743] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    6.685918] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[    6.692507] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[   10.787446] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.50, server 192.168.68.1
udhcpc: lease of 192.168.68.50 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
  generating ssh RSA host key...
  generating ssh ECDSA host key...
  generating ssh ED25519 host key...
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login: [   33.682005] usb 1-1.4: new high-speed USB device number 4 using xhci-hcd
[   33.792879] usb-storage 1-1.4:1.0: USB Mass Storage device detected
[   33.804567] scsi host0: usb-storage 1-1.4:1.0
[   34.818646] scsi 0:0:0:0: Direct-Access     Generic  Mass-Storage     1.11 PQ: 0 ANSI: 2
[   35.590093] sd 0:0:0:0: [sda] 62333952 512-byte logical blocks: (31.9 GB/29.7 GiB)
[   35.597947] sd 0:0:0:0: [sda] Write Protect is off
[   35.603115] sd 0:0:0:0: [sda] No Caching mode page found
[   35.608422] sd 0:0:0:0: [sda] Assuming drive cache: write through
[   35.638936]  sda: sda1 sda2
[   35.642204] sd 0:0:0:0: [sda] Attached SCSI removable disk

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login: root
root@agilex5:~#


</pre>
