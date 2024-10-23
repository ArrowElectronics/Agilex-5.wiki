
<pre>


U-Boot SPL 2024.01-33547-g098abd8f13-dirty (Oct 23 2024 - 12:40:53 -0400)
Reset state: Cold
MPU           800000 kHz
L4 Main       400000 kHz
L4 sys free   100000 kHz
L4 MP         200000 kHz
L4 SP         100000 kHz
SDMMC          50000 kHz
init_mem_cal: Initial DDR calibration IO96B_0 succeed
io96b_mb_init: num_instance 1
io96b_mb_init: get memory interface IO96B 0
io96b_mb_req: Write 0x10001 to IOSSM_CMD_REQ_OFFSET 0x1840043c
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x10001
io96b_mb_req: IOSSM_CMD_RESPONSE_DATA_0_OFFSET 0x18400458: 0x20000000
io96b_mb_req: IOSSM_CMD_RESPONSE_DATA_1_OFFSET 0x18400454: 0x0
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x10001
io96b_mb_req: CMD_RESPONSE_READY 0x1840045c: 0x10000
io96b_mb_init: get response from memory interface IO96B 0
io96b_mb_init: IO96B 0: num_mem_interface: 0x1
io96b_mb_init: IO96B 0 mem_interface 0: ip_type_ret: 0x1
io96b_mb_init: IO96B 0 mem_interface 0: instance_id_ret: 0x0
DDR: Calibration success
io96b_mb_req: Write 0x20020002 to IOSSM_CMD_REQ_OFFSET 0x1840043c
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x30001
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x30001
io96b_mb_req: CMD_RESPONSE_READY 0x1840045c: 0x30000
io96b_mb_req: Write 0x20020004 to IOSSM_CMD_REQ_OFFSET 0x1840043c
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x1
io96b_mb_req: IOSSM_CMD_RESPONSE_DATA_0_OFFSET 0x18400458: 0x120
io96b_mb_req: IOSSM_CMD_RESPONSE_DATA_1_OFFSET 0x18400454: 0x8
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x1
io96b_mb_req: CMD_RESPONSE_READY 0x1840045c: 0x0
LPDDR4: 1024 MiB
io96b_mb_req: Write 0x20040102 to IOSSM_CMD_REQ_OFFSET 0x1840043c
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x1
io96b_mb_req: CMD_RESPONSE_STATUS 0x1840045c: 0x1
io96b_mb_req: CMD_RESPONSE_READY 0x1840045c: 0x0
ecc_enable_status: ECC enable status: 0
DDR: size check success
DDR: firewall init success
DDR: init success
QSPI: Reference clock at 500000 kHz
Trying to boot from MMC1
## Checking hash(es) for config board-0 ... OK
## Checking hash(es) for Image atf ... crc32+ OK
## Checking hash(es) for Image uboot ... crc32+ OK
## Checking hash(es) for Image fdt-0 ... crc32+ OK
WARNING: Data cache not enabled
NOTICE:  BL31: Boot Core = 0
NOTICE:  BL31: CPU ID = 81000000
NOTICE:  BL31: v2.10.1  (release):QPDS24.2_REL_GSRD_PR
NOTICE:  BL31: Built : 14:32:01, Oct 15 2024


U-Boot 2024.01-33547-g098abd8f13-dirty (Oct 23 2024 - 12:40:53 -0400)socfpga_agilex5

CPU:   Intel FPGA SoCFPGA Platform (ARMv8 64bit Cortex-A55/A76)
Model: SoCFPGA Agilex5 AXE5-Eagle
DRAM:  1 GiB
Core:  48 devices, 25 uclasses, devicetree: separate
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
Warning: ethernet@10830000 (eth2) using random MAC address - a6:cf:25:aa:5d:7d
eth2: ethernet@10830000
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr.uimg
2951 bytes read in 13 ms (221.7 KiB/s)
## Executing script at 81000000
crc32+ Trying to boot Linux from device mmc0
Found kernel in mmc0
Change the pullup values on EMAC2 HPS mii signals
Release Ethernet and USB PHYs from reset
9933066 bytes read in 442 ms (21.4 MiB/s)
## Loading kernel from FIT Image at 82000000 ...
   Using 'board-0' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel' kernel subimage
     Description:  Linux Kernel
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x820000dc
     Data Size:    9908472 Bytes = 9.4 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x86000000
     Entry Point:  0x86000000
     Hash algo:    crc32
     Hash value:   ecc5be21
   Verifying Hash Integrity ... crc32+ OK
## Loading fdt from FIT Image at 82000000 ...
   Using 'board-0' configuration
   Verifying Hash Integrity ... OK
   Trying 'fdt-0' fdt subimage
     Description:  socfpga_socdk
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x829732b0
     Data Size:    22728 Bytes = 22.2 KiB
     Architecture: AArch64
     Hash algo:    crc32
     Hash value:   acef8596
   Verifying Hash Integrity ... crc32+ OK
   Booting using the fdt blob at 0x829732b0
Working FDT set to 829732b0
   Uncompressing Kernel Image
   Loading Device Tree to 00000000bfb0c000, end 00000000bfb148c7 ... OK
Working FDT set to bfb0c000
SF: Detected mt25qu02g with page size 256 Bytes, erase size 64 KiB, total 256 MiB
Enabling QSPI at Linux DTB...
Working FDT set to bfb0c000
QSPI clock frequency updated
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.6.22+ (soceds@ubuntu) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #1 SMP PREEMPT Tue Oct 22 09:34:20 EDT 2024
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Eagle
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] earlycon: uart0 at MMIO32 0x0000000010c02000 (options '115200n8')
[    0.000000] printk: bootconsole [uart0] enabled
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] NUMA: NODE_DATA [mem 0xbfdecdc0-0xbfdeefff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000080000000-0x0000000081ffffff]
[    0.000000]   node   0: [mem 0x0000000082000000-0x00000000bfffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.1 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.4
[    0.000000] percpu: Embedded 22 pages/cpu s50664 r8192 d31256 u90112
[    0.000000] pcpu-alloc: s50664 r8192 d31256 u90112 alloc=22*4096
[    0.000000] pcpu-alloc: [0] 0 [0] 1 [0] 2 [0] 3
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: SYS_ID_AA64MMFR1_EL1[11:8]: forced to 0
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: Qualcomm erratum 1009, or ARM erratum 1286807, 2441009
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: console=uart1,115200 root=/dev/mmcblk0p2 rw init=/sbin/init rootwait earlycon panic=-1 nosmp kvm-arm.mode=nvhe loglevel=8\r
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 258048
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:byref_all(zero), heap alloc:off, heap free:off
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000baa00000-0x00000000bea00000] (64MB)
[    0.000000] Memory: 887936K/1048576K available (17152K kernel code, 4044K rwdata, 10140K rodata, 9024K init, 593K bss, 160640K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=256 to nr_cpu_ids=4.
[    0.000000]  Trampoline variant of Tasks RCU enabled.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] GICv3: GIC: Using split EOI/Deactivate mode
[    0.000000] GICv3: 544 SPIs implemented
[    0.000000] GICv3: 0 Extended SPIs implemented
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GICv3: GICv3 features: 16 PPIs
[    0.000000] GICv3: CPU0: found redistributor 0 region 0:0x000000001d060000
[    0.000000] ITS [mem 0x1d040000-0x1d05ffff]
[    0.000000] ITS@0x000000001d040000: allocated 8192 Devices @82040000 (indirect, esz 8, psz 64K, shr 1)
[    0.000000] ITS@0x000000001d040000: allocated 32768 Interrupt Collections @82050000 (flat, esz 2, psz 64K, shr 1)
[    0.000000] GICv3: using LPI property table @0x0000000082060000
[    0.000000] GICv3: CPU0: using allocated LPI pending table @0x0000000082070000
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000000] arch_timer: cp15 timer(s) running at 400.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0x7ffffffffffffff max_cycles: 0x5c4093a7d1, max_idle_ns: 440795210635 ns
[    0.000002] sched_clock: 59 bits at 400MHz, resolution 2ns, wraps every 4398046511103ns
[    0.009503] Console: colour dummy device 80x25
[    0.014102] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.024605] pid_max: default: 32768 minimum: 301
[    0.029336] LSM: initializing lsm=capability,integrity
[    0.034646] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.042037] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.051718] cacheinfo: Unable to detect cache hierarchy for CPU 0
[    0.059092] RCU Tasks: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1.
[    0.066255] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1.
[    0.074113] rcu: Hierarchical SRCU implementation.
[    0.078908] rcu:     Max phase no-delay instances is 1000.
[    0.084513] Platform MSI: msi-controller@1d040000 domain created
[    0.090659] PCI/MSI: /interrupt-controller@1d000000/msi-controller@1d040000 domain created
[    0.099002] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.106356] EFI services will not be available.
[    0.111268] smp: Bringing up secondary CPUs ...
[    0.115827] smp: Brought up 1 node, 1 CPU
[    0.119855] SMP: Total of 1 processors activated.
[    0.124570] CPU features: detected: 32-bit EL0 Support
[    0.129699] CPU features: detected: 32-bit EL1 Support
[    0.134829] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[    0.143408] CPU features: detected: Common not Private translations
[    0.149653] CPU features: detected: CRC32 instructions
[    0.154785] CPU features: detected: RCpc load-acquire (LDAPR)
[    0.160512] CPU features: detected: LSE atomic instructions
[    0.166069] CPU features: detected: Privileged Access Never
[    0.171623] CPU features: detected: RAS Extension Support
[    0.177014] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.184067] CPU: All CPU(s) started at EL2
[    0.188217] alternatives: applying system-wide alternatives
[    0.202901] devtmpfs: initialized
[    0.213356] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.223116] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.230493] pinctrl core: initialized pinctrl subsystem
[    0.238238] DMI not present or invalid.
[    0.243158] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.249815] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.256901] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.264657] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.272610] audit: initializing netlink subsys (disabled)
[    0.278219] audit: type=2000 audit(0.172:1): state=initialized audit_enabled=0 res=1
[    0.287329] thermal_sys: Registered thermal governor 'step_wise'
[    0.287343] thermal_sys: Registered thermal governor 'power_allocator'
[    0.293456] cpuidle: using governor menu
[    0.304161] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.310973] ASID allocator initialised with 65536 entries
[    0.318598] Serial: AMBA PL011 UART driver
[    0.342561] Modules: 22480 pages in range for non-PLT usage
[    0.342575] Modules: 514000 pages in range for PLT usage
[    0.349184] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[    0.361257] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[    0.367506] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[    0.374271] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[    0.380519] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.387282] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[    0.393529] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[    0.400292] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[    0.411025] ACPI: Interpreter disabled.
[    0.417676] iommu: Default domain type: Translated
[    0.422478] iommu: DMA domain TLB invalidation policy: strict mode
[    0.429040] SCSI subsystem initialized
[    0.432995] libata version 3.00 loaded.
[    0.437121] usbcore: registered new interface driver usbfs
[    0.442633] usbcore: registered new interface driver hub
[    0.447971] usbcore: registered new device driver usb
[    0.453177] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests
[    0.462128] pps_core: LinuxPPS API ver. 1 registered
[    0.467092] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.476207] PTP clock support registered
[    0.480316] EDAC MC: Ver: 3.0.0
[    0.484176] scmi_core: SCMI protocol bus registered
[    0.490028] FPGA manager framework
[    0.493551] Advanced Linux Sound Architecture Driver Initialized.
[    0.501007] vgaarb: loaded
[    0.504302] clocksource: Switched to clocksource arch_sys_counter
[    0.510824] VFS: Disk quotas dquot_6.6.0
[    0.514844] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.521984] pnp: PnP ACPI: disabled
[    0.533390] NET: Registered PF_INET protocol family
[    0.538557] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.547541] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.555920] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.563660] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.571472] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.579658] TCP: Hash tables configured (established 8192 bind 8192)
[    0.586169] UDP hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.592810] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.600056] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.606288] RPC: Registered named UNIX socket transport module.
[    0.612208] RPC: Registered udp transport module.
[    0.616903] RPC: Registered tcp transport module.
[    0.621594] RPC: Registered tcp-with-tls transport module.
[    0.627062] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.633520] PCI: CLS 0 bytes, default 64
[    0.638374] kvm [1]: IPA Size Limit: 40 bits
[    0.647662] kvm [1]: Hyp mode initialized successfully
[    0.654519] Initialise system trusted keyrings
[    0.659229] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.666131] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.672389] NFS: Registering the id_resolver key type
[    0.677476] Key type id_resolver registered
[    0.681653] Key type id_legacy registered
[    0.685685] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.692371] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.699777] 9p: Installing v9fs 9p2000 file system support
[    0.752885] Key type asymmetric registered
[    0.756987] Asymmetric key parser 'x509' registered
[    0.761952] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
[    0.769335] io scheduler mq-deadline registered
[    0.773859] io scheduler kyber registered
[    0.777920] io scheduler bfq registered
[    0.798506] EINJ: ACPI disabled.
[    0.839171] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.849692] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[    0.860515] SuperH (H)SCI(F) driver initialized
[    0.865759] msm_serial: driver initialized
[    0.879891] loop: module loaded
[    0.884469] megasas: 07.725.01.00-rc1
[    0.893006] spi-nor spi0.0: mt25qu02g (262144 Kbytes)
[    0.899014] 2 fixed-partitions partitions found on MTD device 108d2000.spi.0
[    0.906097] Creating 2 MTD partitions on "108d2000.spi.0":
[    0.911593] 0x000000000000-0x000003fe0000 : "Boot and fpga data"
[    0.919291] 0x000003fe0000-0x000010000000 : "Root Filesystem - JFFS2"
[    0.933947] tun: Universal TUN/TAP device driver, 1.6
[    0.940365] thunder_xcv, ver 1.0
[    0.943616] thunder_bgx, ver 1.0
[    0.946914] nicpf, ver 1.0
[    0.951452] hns3: Hisilicon Ethernet Network Driver for Hip08 Family - version
[    0.958667] hns3: Copyright (c) 2017 Huawei Corporation.
[    0.964019] hclge is initializing
[    0.967395] e1000: Intel(R) PRO/1000 Network Driver
[    0.972264] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    0.978028] e1000e: Intel(R) PRO/1000 Network Driver
[    0.982981] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    0.988924] igb: Intel(R) Gigabit Ethernet Network Driver
[    0.994311] igb: Copyright (c) 2007-2014 Intel Corporation.
[    0.999899] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.006149] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.012630] sky2: driver version 1.30
[    1.019381] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[    1.026023] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[    1.032329] socfpga-dwmac 10830000.ethernet: RX VLAN HW Stripping
[    1.038571] socfpga-dwmac 10830000.ethernet: SMTG Hub Cross Timestamp supported
[    1.046150] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.053283] socfpga-dwmac 10830000.ethernet:         XGMAC2
[    1.058244] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[    1.065706] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[    1.073172] socfpga-dwmac 10830000.ethernet: COE Type 1
[    1.078385] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[    1.085411] socfpga-dwmac 10830000.ethernet: TSO supported
[    1.090882] socfpga-dwmac 10830000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    1.098864] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.106066] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.113180] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[    1.119171] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[    1.125164] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[    1.172178] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.177733] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    1.187808] xhci-hcd xhci-hcd.0.auto: hcc params 0x0110ffcc hci version 0x110 quirks 0x0000008000000010
[    1.197297] xhci-hcd xhci-hcd.0.auto: irq 38, io mem 0x11000000
[    1.203444] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.208939] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    1.216583] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.1 Enhanced SuperSpeed
[    1.224733] hub 1-0:1.0: USB hub found
[    1.228545] hub 1-0:1.0: 1 port detected
[    1.232945] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.241622] hub 2-0:1.0: USB hub found
[    1.245421] hub 2-0:1.0: 1 port detected
[    1.250455] usbcore: registered new interface driver usb-storage
[    1.260975] i2c_dev: i2c /dev entries driver
[    1.278313] sdhci: Secure Digital Host Controller Interface driver
[    1.284542] sdhci: Copyright(c) Pierre Ossman
[    1.290021] Synopsys Designware Multimedia Card Interface Driver
[    1.297494] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.308220] ledtrig-cpu: registered to indicate activity on CPUs
[    1.316268] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[    1.323985] usbcore: registered new interface driver usbhid
[    1.329619] usbhid: USB HID core driver
[    1.340380] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[    1.351925] NET: Registered PF_PACKET protocol family
[    1.357664] 9pnet: Installing 9P2000 support
[    1.362611] Key type dns_resolver registered
[    1.380928] registered taskstats version 1
[    1.385306] Loading compiled-in X.509 certificates
[    1.398890] mmc0: new high speed SDHC card at address 0007
[    1.409690] mmcblk0: mmc0:0007 SS08G 7.21 GiB
[    1.423502]  mmcblk0: p1 p2
[    1.443162] input: gpio-keys as /devices/platform/gpio-keys/input/input0
[    1.450856] clk: Disabling unused clocks
[    1.454924] ALSA device list:
[    1.457945]   No soundcards found.
[    1.461600] Warning: unable to open an initial console.
[    1.470332] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    1.488338] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    1.508911] EXT4-fs (mmcblk0p2): mounted filesystem 7a703e5d-fc74-4416-b0ec-a51024348113 r/w with ordered data mode. Quota mode: none.
[    1.521051] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    1.535719] devtmpfs: mounted
[    1.545700] Freeing unused kernel memory: 9024K
[    1.550832] Run /sbin/init as init process
[    1.555008]   with arguments:
[    1.557974]     /sbin/init
[    1.560694]   with environment:
[    1.563822]     HOME=/
[    1.566304]     TERM=linux
[    1.652087] hub 1-1:1.0: USB hub found
[    1.656353] hub 1-1:1.0: 5 ports detected
[    1.844219] tmpfs: Unknown parameter 'mode'
[    2.096008] udevd[83]: starting version 3.2.12
[    2.380320] usb 1-1.2: new full-speed USB device number 3 using xhci-hcd
[    2.510944] input: Logitech USB Receiver as /devices/platform/soc/11000000.usb1/11000000.usb/xhci-hcd.0.auto/usb1/1-1/1-1.2/1-1.2:1.0/0003:046D:C534.0001/input/input1
[    2.601695] hid-generic 0003:046D:C534.0001: input: USB HID v1.11 Keyboard [Logitech USB Receiver] on usb-xhci-hcd.0.auto-1.2/input0
[    2.629700] input: Logitech USB Receiver Mouse as /devices/platform/soc/11000000.usb1/11000000.usb/xhci-hcd.0.auto/usb1/1-1/1-1.2/1-1.2:1.1/0003:046D:C534.0002/input/input2
[    2.662445] input: Logitech USB Receiver Consumer Control as /devices/platform/soc/11000000.usb1/11000000.usb/xhci-hcd.0.auto/usb1/1-1/1-1.2/1-1.2:1.1/0003:046D:C534.0002/input/input3
[    2.752673] input: Logitech USB Receiver System Control as /devices/platform/soc/11000000.usb1/11000000.usb/xhci-hcd.0.auto/usb1/1-1/1-1.2/1-1.2:1.1/0003:046D:C534.0002/input/input4
[    2.785387] hid-generic 0003:046D:C534.0002: input: USB HID v1.11 Mouse [Logitech USB Receiver] on usb-xhci-hcd.0.auto-1.2/input1
[    2.888308] usb 1-1.4: new high-speed USB device number 4 using xhci-hcd
[    3.002256] usb-storage 1-1.4:1.0: USB Mass Storage device detected
[    3.015814] scsi host0: usb-storage 1-1.4:1.0
[    3.104309] usb 1-1.5: new high-speed USB device number 5 using xhci-hcd
[    3.168310] random: crng init done
[    3.217916] udevd[87]: starting eudev-3.2.12
[    3.948523] EXT4-fs (mmcblk0p2): re-mounted 7a703e5d-fc74-4416-b0ec-a51024348113 r/w. Quota mode: none.
[    4.053780] scsi 0:0:0:0: Direct-Access     SanDisk  Cruzer Glide     1.27 PQ: 0 ANSI: 6
[    4.096915] sd 0:0:0:0: [sda] 31266816 512-byte logical blocks: (16.0 GB/14.9 GiB)
[    4.109253] sd 0:0:0:0: [sda] Write Protect is off
[    4.117098] sd 0:0:0:0: [sda] Mode Sense: 43 00 00 00
[    4.124761] sd 0:0:0:0: [sda] Write cache: disabled, read cache: enabled, doesn't support DPO or FUA
[    4.146906]  sda: sda1
[    4.152042] sd 0:0:0:0: [sda] Attached SCSI removable disk
[    4.494643] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[    4.504193] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[    4.513714] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[    4.523055] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[    4.532386] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[    4.541707] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[    4.551011] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[    4.560341] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    4.598648] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:01] driver [ADIN1300] (irq=POLL)
[    4.607530] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[    4.615118] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    4.624787] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[    4.633314] socfpga-dwmac 10830000.ethernet eth0: FPE workqueue start
[    4.639793] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii-id link mode
[    8.757445] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
[   11.376588] dw-apb-uart 10c02000.serial: failed to request DMA

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:



</pre>