
<pre>



U-Boot SPL 2024.04-35102-g135e53726d-dirty (Dec 18 2024 - 17:01:14 -0500)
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
NOTICE:  BL31: CPU ID = 0
NOTICE:  BL31: v2.11.0(release):QPDS24.3_REL_GSRD_PR
NOTICE:  BL31: Built : 13:26:08, Dec 17 2024


U-Boot 2024.04-35102-g135e53726d-dirty (Dec 18 2024 - 17:01:14 -0500)socfpga_agilex5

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
Warning: ethernet@10830000 (eth2) using random MAC address - ae:ae:71:fc:8b:67
eth2: ethernet@10830000
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr.uimg
2751 bytes read in 12 ms (223.6 KiB/s)
## Executing script at 81000000
crc32+ Trying to boot Linux from device mmc0
Found kernel in mmc0
40276698 bytes read in 1740 ms (22.1 MiB/s)
## Loading kernel from FIT Image at 82000000 ...
   Using 'board-0' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel' kernel subimage
     Description:  Linux Kernel
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x820000dc
     Data Size:    40247808 Bytes = 38.4 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x86000000
     Entry Point:  0x86000000
     Hash algo:    crc32
     Hash value:   439e4f50
   Verifying Hash Integrity ... crc32+ OK
## Loading fdt from FIT Image at 82000000 ...
   Using 'board-0' configuration
   Verifying Hash Integrity ... OK
   Trying 'fdt-0' fdt subimage
     Description:  socfpga_socdk
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x846623b8
     Data Size:    27024 Bytes = 26.4 KiB
     Architecture: AArch64
     Hash algo:    crc32
     Hash value:   bcdf47a8
   Verifying Hash Integrity ... crc32+ OK
   Booting using the fdt blob at 0x846623b8
Working FDT set to 846623b8
   Loading Kernel Image to 86000000
   Loading Device Tree to 00000000bfb15000, end 00000000bfb1e98f ... OK
Working FDT set to bfb15000
SF: Detected mt25qu02g with page size 256 Bytes, erase size 64 KiB, total 256 MiB
Enabling QSPI at Linux DTB...
Working FDT set to bfb15000
QSPI clock frequency updated
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU
RSU: Firmware or flash content not supporting RSU

Starting kernel ...

Deasserting all peripheral resets
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.6.37-g346486b5245f (soceds@soceds) (aarch64-none-linux-gnu-gcc (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 11.2.1 20220111, GNU ld (GNU Toolchain for the Arm Architecture 11.2-2022.02 (arm-11.14)) 2.37.20220122) #2 SMP PREEMPT Thu Dec 19 08:14:03 EST 2024
[    0.000000] KASLR disabled due to lack of seed
[    0.000000] Machine model: SoCFPGA Agilex5 Arrow AXE5-Eagle
[    0.000000] efi: UEFI not found.
[    0.000000] Reserved memory: created DMA memory pool at 0x0000000080000000, size 32 MiB
[    0.000000] OF: reserved mem: initialized node svcbuffer@0, compatible id shared-dma-pool
[    0.000000] OF: reserved mem: 0x0000000080000000..0x0000000081ffffff (32768 KiB) nomap non-reusable svcbuffer@0
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x0000000080000000-0x00000000bfffffff]
[    0.000000] NUMA: NODE_DATA [mem 0xbfde6dc0-0xbfde8fff]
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
[    0.000000] psci: SMC Calling Convention v1.5
[    0.000000] percpu: Embedded 22 pages/cpu s50728 r8192 d31192 u90112
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: GIC system register CPU interface
[    0.000000] CPU features: detected: Virtualization Host Extensions
[    0.000000] CPU features: detected: Qualcomm erratum 1009, or ARM erratum 1286807, 2441009
[    0.000000] CPU features: detected: ARM errata 1165522, 1319367, or 1530923
[    0.000000] alternatives: applying boot alternatives
[    0.000000] Kernel command line: bootargs console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait
[    0.000000] Unknown kernel command line parameters "bootargs", will be passed to user space.
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 258048
[    0.000000] Policy zone: DMA
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] software IO TLB: area num 4.
[    0.000000] software IO TLB: mapped [mem 0x00000000baa00000-0x00000000bea00000] (64MB)
[    0.000000] Memory: 889124K/1048576K available (16960K kernel code, 3784K rwdata, 9940K rodata, 8448K init, 593K bss, 159452K reserved, 0K cma-reserved)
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
[    0.000001] sched_clock: 59 bits at 400MHz, resolution 2ns, wraps every 4398046511103ns
[    0.001092] Console: colour dummy device 80x25
[    0.001234] Calibrating delay loop (skipped), value calculated using timer frequency.. 800.00 BogoMIPS (lpj=1600000)
[    0.001251] pid_max: default: 32768 minimum: 301
[    0.001344] LSM: initializing lsm=capability,integrity
[    0.001474] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.001494] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.004071] RCU Tasks: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1.
[    0.004166] RCU Tasks Trace: Setting shift to 2 and lim to 1 rcu_task_cb_adjust=1.
[    0.004395] rcu: Hierarchical SRCU implementation.
[    0.004401] rcu:     Max phase no-delay instances is 1000.
[    0.004707] Platform MSI: msi-controller@1d040000 domain created
[    0.004800] PCI/MSI: /interrupt-controller@1d000000/msi-controller@1d040000 domain created
[    0.004858] fsl-mc MSI: msi-controller@1d040000 domain created
[    0.005973] EFI services will not be available.
[    0.006284] smp: Bringing up secondary CPUs ...
[    0.007014] Detected VIPT I-cache on CPU1
[    0.007112] GICv3: CPU1: found redistributor 100 region 0:0x000000001d080000
[    0.007131] GICv3: CPU1: using allocated LPI pending table @0x0000000082080000
[    0.007191] CPU1: Booted secondary processor 0x0000000100 [0x412fd050]
[    0.008000] CPU features: detected: Spectre-v4
[    0.008019] CPU features: detected: Spectre-BHB
[    0.008039] Detected PIPT I-cache on CPU2
[    0.008100] GICv3: CPU2: found redistributor 200 region 0:0x000000001d0a0000
[    0.008113] GICv3: CPU2: using allocated LPI pending table @0x0000000082090000
[    0.008150] CPU2: Booted secondary processor 0x0000000200 [0x414fd0b1]
[    0.008868] Detected PIPT I-cache on CPU3
[    0.008904] GICv3: CPU3: found redistributor 300 region 0:0x000000001d0c0000
[    0.008913] GICv3: CPU3: using allocated LPI pending table @0x00000000820a0000
[    0.008943] CPU3: Booted secondary processor 0x0000000300 [0x414fd0b1]
[    0.009014] smp: Brought up 1 node, 4 CPUs
[    0.009022] SMP: Total of 4 processors activated.
[    0.009028] CPU features: detected: 32-bit EL0 Support
[    0.009032] CPU features: detected: Data cache clean to the PoU not required for I/D coherence
[    0.009036] CPU features: detected: Common not Private translations
[    0.009041] CPU features: detected: CRC32 instructions
[    0.009048] CPU features: detected: RCpc load-acquire (LDAPR)
[    0.009051] CPU features: detected: LSE atomic instructions
[    0.009055] CPU features: detected: Privileged Access Never
[    0.009058] CPU features: detected: RAS Extension Support
[    0.009063] CPU features: detected: Speculative Store Bypassing Safe (SSBS)
[    0.009207] CPU: All CPU(s) started at EL2
[    0.009210] alternatives: applying system-wide alternatives
[    0.016859] devtmpfs: initialized
[    0.022916] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.022949] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.023530] pinctrl core: initialized pinctrl subsystem
[    0.025386] DMI not present or invalid.
[    0.026624] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.027257] DMA: preallocated 128 KiB GFP_KERNEL pool for atomic allocations
[    0.027294] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.027327] DMA: preallocated 128 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.027382] audit: initializing netlink subsys (disabled)
[    0.027712] audit: type=2000 audit(0.024:1): state=initialized audit_enabled=0 res=1
[    0.028773] thermal_sys: Registered thermal governor 'step_wise'
[    0.028781] thermal_sys: Registered thermal governor 'power_allocator'
[    0.028868] cpuidle: using governor menu
[    0.029095] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.029189] ASID allocator initialised with 65536 entries
[    0.030803] Serial: AMBA PL011 UART driver
[    0.046622] Modules: 22784 pages in range for non-PLT usage
[    0.046634] Modules: 514304 pages in range for PLT usage
[    0.047673] HugeTLB: registered 1.00 GiB page size, pre-allocated 0 pages
[    0.047682] HugeTLB: 0 KiB vmemmap can be freed for a 1.00 GiB page
[    0.047688] HugeTLB: registered 32.0 MiB page size, pre-allocated 0 pages
[    0.047719] HugeTLB: 0 KiB vmemmap can be freed for a 32.0 MiB page
[    0.047725] HugeTLB: registered 2.00 MiB page size, pre-allocated 0 pages
[    0.047729] HugeTLB: 0 KiB vmemmap can be freed for a 2.00 MiB page
[    0.047733] HugeTLB: registered 64.0 KiB page size, pre-allocated 0 pages
[    0.047737] HugeTLB: 0 KiB vmemmap can be freed for a 64.0 KiB page
[    0.051242] ACPI: Interpreter disabled.
[    0.053351] iommu: Default domain type: Translated
[    0.053359] iommu: DMA domain TLB invalidation policy: strict mode
[    0.053697] SCSI subsystem initialized
[    0.054104] usbcore: registered new interface driver usbfs
[    0.054145] usbcore: registered new interface driver hub
[    0.054177] usbcore: registered new device driver usb
[    0.054308] usb_phy_generic usbphy: dummy supplies not allowed for exclusive requests
[    0.055187] pps_core: LinuxPPS API ver. 1 registered
[    0.055193] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.055205] PTP clock support registered
[    0.055373] EDAC MC: Ver: 3.0.0
[    0.057339] scmi_core: SCMI protocol bus registered
[    0.058203] FPGA manager framework
[    0.058283] Advanced Linux Sound Architecture Driver Initialized.
[    0.059382] vgaarb: loaded
[    0.059989] clocksource: Switched to clocksource arch_sys_counter
[    0.060274] VFS: Disk quotas dquot_6.6.0
[    0.060308] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    0.060509] pnp: PnP ACPI: disabled
[    0.066386] NET: Registered PF_INET protocol family
[    0.066654] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    0.067838] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.067887] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.067900] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.068020] TCP bind hash table entries: 8192 (order: 6, 262144 bytes, linear)
[    0.068920] TCP: Hash tables configured (established 8192 bind 8192)
[    0.069091] UDP hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.069122] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.069311] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.069913] RPC: Registered named UNIX socket transport module.
[    0.069919] RPC: Registered udp transport module.
[    0.069923] RPC: Registered tcp transport module.
[    0.069925] RPC: Registered tcp-with-tls transport module.
[    0.069929] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.069943] PCI: CLS 0 bytes, default 64
[    0.070738] kvm [1]: IPA Size Limit: 40 bits
[    0.070838] kvm [1]: VHE mode initialized successfully
[    0.072342] Initialise system trusted keyrings
[    0.072626] workingset: timestamp_bits=42 max_order=18 bucket_order=0
[    0.072984] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.073331] NFS: Registering the id_resolver key type
[    0.073363] Key type id_resolver registered
[    0.073367] Key type id_legacy registered
[    0.073391] nfs4filelayout_init: NFSv4 File Layout Driver Registering...
[    0.073398] nfs4flexfilelayout_init: NFSv4 Flexfile Layout Driver Registering...
[    0.073426] 9p: Installing v9fs 9p2000 file system support
[    0.103244] Key type asymmetric registered
[    0.103252] Asymmetric key parser 'x509' registered
[    0.103313] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
[    0.103321] io scheduler mq-deadline registered
[    0.103327] io scheduler kyber registered
[    0.103379] io scheduler bfq registered
[    0.117661] EINJ: ACPI disabled.
[    0.146140] Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
[    0.149171] printk: console [ttyS0] disabled
[    0.149475] 10c02000.serial: ttyS0 at MMIO 0x10c02000 (irq = 19, base_baud = 6250000) is a 16550A
[    0.149556] printk: console [ttyS0] enabled
[    1.305140] SuperH (H)SCI(F) driver initialized
[    1.309956] msm_serial: driver initialized
[    1.315022] arm-smmu-v3 16000000.iommu: ias 48-bit, oas 48-bit (features 0x000c1fef)
[    1.323291] arm-smmu-v3 16000000.iommu: allocated 262144 entries for cmdq
[    1.330627] arm-smmu-v3 16000000.iommu: allocated 131072 entries for evtq
[    1.344365] arm-smmu-v3 16000000.iommu: SMMU currently enabled! Resetting...
[    1.351491] arm-smmu-v3 16000000.iommu: msi_domain absent - falling back to wired irqs
[    1.365807] loop: module loaded
[    1.369951] megasas: 07.725.01.00-rc1
[    1.375762] spi-nor spi0.0: mt25qu02g (262144 Kbytes)
[    1.381876] 2 fixed-partitions partitions found on MTD device 108d2000.spi.0
[    1.388901] Creating 2 MTD partitions on "108d2000.spi.0":
[    1.394377] 0x000000000000-0x000003fe0000 : "Boot and fpga data"
[    1.401419] 0x000003fe0000-0x000010000000 : "Root Filesystem - JFFS2"
[    1.412255] tun: Universal TUN/TAP device driver, 1.6
[    1.417892] thunder_xcv, ver 1.0
[    1.421125] thunder_bgx, ver 1.0
[    1.424350] nicpf, ver 1.0
[    1.427560] hns3: Hisilicon Ethernet Network Driver for Hip08 Family - version
[    1.434758] hns3: Copyright (c) 2017 Huawei Corporation.
[    1.440064] hclge is initializing
[    1.443415] e1000: Intel(R) PRO/1000 Network Driver
[    1.448268] e1000: Copyright (c) 1999-2006 Intel Corporation.
[    1.453997] e1000e: Intel(R) PRO/1000 Network Driver
[    1.458937] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    1.464837] igb: Intel(R) Gigabit Ethernet Network Driver
[    1.470210] igb: Copyright (c) 2007-2014 Intel Corporation.
[    1.475772] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.482009] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.488047] sky2: driver version 1.30
[    1.492379] socfpga-dwmac 10830000.ethernet: Adding to iommu group 0
[    1.499329] socfpga-dwmac 10830000.ethernet: IRQ eth_wake_irq not found
[    1.505921] socfpga-dwmac 10830000.ethernet: IRQ eth_lpi not found
[    1.512157] socfpga-dwmac 10830000.ethernet: RX VLAN HW Stripping
[    1.518335] socfpga-dwmac 10830000.ethernet: SMTG Hub Cross Timestamp supported
[    1.525986] socfpga-dwmac 10830000.ethernet: User ID: 0x76, Synopsys ID: 0x31
[    1.533100] socfpga-dwmac 10830000.ethernet:         XGMAC2
[    1.538043] socfpga-dwmac 10830000.ethernet: DMA HW capability register supported
[    1.545491] socfpga-dwmac 10830000.ethernet: RX Checksum Offload Engine supported
[    1.552937] socfpga-dwmac 10830000.ethernet: COE Type 1
[    1.558135] socfpga-dwmac 10830000.ethernet: TX Checksum insertion supported
[    1.565147] socfpga-dwmac 10830000.ethernet: TSO supported
[    1.570605] socfpga-dwmac 10830000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    1.578579] socfpga-dwmac 10830000.ethernet: Enabled L3L4 Flow TC (entries=16)
[    1.585769] socfpga-dwmac 10830000.ethernet: Enabled RFS Flow TC (entries=10)
[    1.592873] socfpga-dwmac 10830000.ethernet: TSO feature enabled
[    1.598849] socfpga-dwmac 10830000.ethernet: SPH feature enabled
[    1.604830] socfpga-dwmac 10830000.ethernet: Using 40/40 bits DMA host/device width
[    1.620564] dwc3 11000000.usb: Adding to iommu group 1
[    1.654547] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.660070] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 1
[    1.667958] xhci-hcd xhci-hcd.0.auto: hcc params 0x0110ffcc hci version 0x110 quirks 0x0000008000000010
[    1.677396] xhci-hcd xhci-hcd.0.auto: irq 41, io mem 0x11000000
[    1.683440] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.688907] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 2
[    1.696540] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.1 Enhanced SuperSpeed
[    1.704585] hub 1-0:1.0: USB hub found
[    1.708358] hub 1-0:1.0: 1 port detected
[    1.712556] usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.720901] hub 2-0:1.0: USB hub found
[    1.724651] hub 2-0:1.0: 1 port detected
[    1.729096] usbcore: registered new interface driver usb-storage
[    1.736437] i2c_dev: i2c /dev entries driver
[    1.750542] sdhci: Secure Digital Host Controller Interface driver
[    1.756721] sdhci: Copyright(c) Pierre Ossman
[    1.761867] Synopsys Designware Multimedia Card Interface Driver
[    1.768930] sdhci-pltfm: SDHCI platform and OF driver helper
[    1.774811] sdhci-cdns 10808000.mmc0: Adding to iommu group 2
[    1.781678] ledtrig-cpu: registered to indicate activity on CPUs
[    1.789695] SMCCC: SOC_ID: ARCH_SOC_ID not implemented, skipping ....
[    1.797088] usbcore: registered new interface driver usbhid
[    1.802659] usbhid: USB HID core driver
[    1.809996] hw perfevents: enabled with armv8_pmuv3 PMU driver, 7 counters available
[    1.812011] mmc0: SDHCI controller on 10808000.mmc0 [10808000.mmc0] using ADMA 64-bit
[    1.822706] NET: Registered PF_PACKET protocol family
[    1.830723] 9pnet: Installing 9P2000 support
[    1.835069] Key type dns_resolver registered
[    1.849752] registered taskstats version 1
[    1.854082] Loading compiled-in X.509 certificates
[    1.869239] mmc0: new high speed SDHC card at address aaaa
[    1.877504] mmcblk0: mmc0:aaaa SK32G 29.7 GiB
[    1.881375] stratix10-svc soc@0:firmware:svc: Adding to iommu group 3
[    1.886599]  mmcblk0: p1 p2
[    1.891651] Intel Service Layer Driver Initialized
[    1.904942] input: gpio-keys as /devices/platform/gpio-keys/input/input0
[    1.912531] clk: Disabling unused clocks
[    1.916557] ALSA device list:
[    1.919531]   No soundcards found.
[    1.923246] dw-apb-uart 10c02000.serial: forbid DMA for kernel console
[    1.931278] EXT4-fs (mmcblk0p2): mounting ext3 file system using the ext4 subsystem
[    1.954307] EXT4-fs (mmcblk0p2): mounted filesystem a38dc33f-c233-4439-9195-cbdd663cf45e r/w with ordered data mode. Quota mode: none.
[    1.966437] VFS: Mounted root (ext3 filesystem) on device 179:2.
[    1.972010] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[    1.979371] devtmpfs: mounted
[    1.988747] Freeing unused kernel memory: 8448K
[    1.993650] Run /sbin/init as init process
INIT: version 3.04 booting
[    2.131887] hub 1-1:1.0: USB hub found
[    2.135729] hub 1-1:1.0: 5 ports detected
[    2.251144] tmpfs: Unknown parameter 'mode'
Starting udev
[    2.469529] udevd[113]: starting version 3.2.12
[    2.871976] usb 1-1.5: new high-speed USB device number 3 using xhci-hcd
[    3.535998] random: crng init done
[    3.567522] udevd[114]: starting eudev-3.2.12
[    3.984196] EXT4-fs (mmcblk0p2): re-mounted a38dc33f-c233-4439-9195-cbdd663cf45e r/w. Quota mode: none.
hwclock: can't open '/dev/misc/rtc': No such file or directory
Fri Mar  9 12:38:18 UTC 2018
hwclock: can't open '/dev/misc/rtc': No such file or directory
hwclock: can't open '/dev/misc/rtc': No such file or directory
INIT: Entering runlevel: 5
Configuring network interfaces... [    4.317259] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-0
[    4.325997] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-1
[    4.334579] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-2
[    4.343126] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-3
[    4.351738] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-4
[    4.360352] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-5
[    4.368978] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-6
[    4.377550] socfpga-dwmac 10830000.ethernet eth0: Register MEM_TYPE_PAGE_POOL RxQ-7
[    4.414117] socfpga-dwmac 10830000.ethernet eth0: PHY [stmmac-2:01] driver [ADIN1300] (irq=POLL)
[    4.422997] socfpga-dwmac 10830000.ethernet eth0: No Safety Features support found
[    4.430558] socfpga-dwmac 10830000.ethernet eth0: IEEE 1588-2008 Advanced Timestamp supported
[    4.439617] socfpga-dwmac 10830000.ethernet eth0: registered PTP clock
[    4.446510] socfpga-dwmac 10830000.ethernet eth0: FPE workqueue start
[    4.452950] socfpga-dwmac 10830000.ethernet eth0: configuring for phy/rgmii-id link mode
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting discover
[    8.544955] socfpga-dwmac 10830000.ethernet eth0: Link is Up - 1Gbps/Full - flow control rx/tx
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.68.70, server 192.168.68.1
udhcpc: lease of 192.168.68.70 obtained from 192.168.68.1, lease time 7200
/etc/udhcpc.d/50default: Adding DNS 192.168.1.254
/etc/udhcpc.d/50default: Adding DNS 192.168.68.1
done.
Starting OpenBSD Secure Shell server: sshd
done.
Starting syslogd/klogd: done

Poky (Yocto Project Reference Distro) 4.3.3 agilex5 /dev/ttyS0

agilex5 login:


</pre>