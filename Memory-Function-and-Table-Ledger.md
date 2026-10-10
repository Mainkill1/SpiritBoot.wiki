# SpiritBoot function and table memory ledger

## Identities and interpretation

This ledger describes merged main `d4350b603452e029d0862fb48e7d4907e489e8ef`, reconstructed tree `1277f2b7bf45a0992ef56d45d55815396d46ac8d`. The fresh census has **1,438 compiler input-section extents, 4,298 COFF symbol records, 531 compiled object/source edges, and 34 table-size/declaration proofs**. Resident image backing remains **102 pages / 408 KiB**.

The export roots and conservative callback/direct-call model were recomputed from this exact build. These are static retention reasons, not runtime coverage or proof of final consumers. Compiler extents can include inlining, clones and padding; the full disjoint section partition accounts every shipped content byte exactly once. Aliases and shared page counts must not be added as extra bytes. A next-symbol span is never presented as `sizeof`.

INIT and resources are already discarded at the title checkpoint. Exported functions and asynchronous callbacks remain compatibility roots even when bounded traces do not observe them. Readonly tables may be placement candidates; mutable state and active stacks need RAM. See [[Resident-Memory-Comparison]] and [[Memory-Reference-Census]].

## Disjoint section accounting

| Section | Content bytes | Named extent/table union | Explicitly unattributed bytes | Resident backing |
| --- | ---: | ---: | ---: | ---: |
| .text | 328,884 | 316,844 | 12,040 | 324 KiB |
| .data | 2,064 | 0 | 2,064 | 4 KiB |
| .rdata | 25,864 | 12,854 | 13,010 | 28 KiB |
| .bss | 43,944 | 31,437 | 12,507 | 44 KiB |
| PAGE | 2,500 | 0 | 2,500 | 4 KiB |
| INIT | 89,664 | 35,102 | 54,562 | Already discarded |
| .rsrc | 2,760 | 0 | 2,760 | Already discarded |

One header page adds 4 KiB. The **495,680 section-content bytes** form a nonoverlapping partition. 86 resident section pages contain multiple proved extents, so deleting one function need not free any whole page.

## Complete emitted-extent ledger

| Symbol or aliases | Virtual start | Section | Emitted bytes | Owned definition candidates | Retention evidence |
| --- | --- | --- | ---: | --- | --- |
| _VfatDispatchRequest.lto_priv.0 | 0x840402c0 | .text | 10516 | drivers/filesystems/vfatfs/misc.c | direct-edge reachable from runtime root |
| _BootVgaInitializationKernelNG | 0x84072324 | INIT | 7177 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaDispatchPnp@8 | 0x840048d0 | .text | 5522 | drivers/storage/ide/atapi/pdo.c | address-taken / callback or conservative constant root |
| _PciIdeXDispatchPnp@8 | 0x8403748c | .text | 5081 | drivers/storage/ide/pciidex/pdo.c | address-taken / callback or conservative constant root |
| _AtaPortWorkerThread@4 | 0x84006bdc | .text | 3764 | drivers/storage/ide/atapi/portstate.c | address-taken / callback or conservative constant root |
| _IopParseDevice@40 | 0x8401c4c4 | .text | 3281 | ntoskrnl/io/iomgr/file.c | address-taken / callback or conservative constant root |
| _DoQuery.lto_priv.0 | 0x84010148 | .text | 3271 | drivers/filesystems/vfatfs/dir.c | direct-edge reachable from runtime root |
| _NtSetInformationFile@20 | 0x8402a95c | .text | 2824 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _PspExitThread@4 | 0x84039e78 | .text | 2818 | ntoskrnl/ps/kill.c | direct-edge reachable from runtime root |
| _VfatWrite | 0x84045034 | .text | 2816 | drivers/filesystems/vfatfs/rw.c | direct-edge reachable from runtime root |
| _ObpLookupObjectName@44 | 0x840341a8 | .text | 2671 | ntoskrnl/ob/obname.c | direct-edge reachable from runtime root |
| _ObInsertObject@24 | 0x840310b0 | .text | 2538 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _TransferPktComplete@12 | 0x8403eb04 | .text | 2285 | drivers/storage/class/classpnp/xferpkt.c | address-taken / callback or conservative constant root |
| _PartMgrPnp@8 | 0x84035990 | .text | 2171 | drivers/storage/partmgr/partmgr.c | address-taken / callback or conservative constant root |
| _RawDispatch@8 | 0x8403ac18 | .text | 2048 | ntoskrnl/io/iomgr/rawfs.c | address-taken / callback or conservative constant root |
| _wstreamout | 0x84050bdc | .text | 2040 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ClassDispatchPnp@8 | 0x8400b784 | .text | 2006 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _ObCreateObjectType@16.constprop.0 | 0x84030868 | .text | 2000 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _PartMgrDeviceControl@8 | 0x84035258 | .text | 1848 | drivers/storage/partmgr/partmgr.c | address-taken / callback or conservative constant root |
| _VfatMount.lto_priv.0 | 0x840436f0 | .text | 1761 | drivers/filesystems/vfatfs/fsctl.c | direct-edge reachable from runtime root |
| _vfatGetFCBForFile | 0x8404f814 | .text | 1752 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _NtWriteFile@36 | 0x8402bc68 | .text | 1664 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _streamout | 0x8404e71c | .text | 1606 | sdk/lib/crt/printf/streamout.c | direct-edge reachable from runtime root |
| _KeRemoveQueue@12 | 0x8401fac0 | .text | 1592 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| _VfatCommonRead | 0x8403fca0 | .text | 1565 | drivers/filesystems/vfatfs/rw.c | direct-edge reachable from runtime root |
| _DiskDeviceControl@8 | 0x8400ea8c | .text | 1482 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _KeWaitForMultipleObjects@32 | 0x84021930 | .text | 1463 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _ClassInterpretSenseInfo@28.constprop.0 | 0x8400c3b8 | .text | 1452 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _XdvdDispatchDirectoryControl@8 | 0x84047f9c | .text | 1431 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _IopDeviceFsIoControl@44 | 0x8401bd00 | .text | 1398 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _PspCreateThread@48.constprop.0 | 0x840397d0 | .text | 1381 | ntoskrnl/ps/thread.c | direct-edge reachable from runtime root |
| _AtaReqStartRequest.lto_priv.0 | 0x840089b8 | .text | 1356 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _XeLoadXbe.isra.0 | 0x8404a9a8 | .text | 1354 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NtQueryInformationFile@20 | 0x840291b0 | .text | 1352 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _NtReadFile@36 | 0x8402a130 | .text | 1290 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _XeNtDuplicateObject@12 | 0x8404b4a8 | .text | 1283 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XbScatterGather | 0x84046274 | .text | 1281 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeSetSystemTime@16.constprop.0 | 0x84020938 | .text | 1247 | ntoskrnl/ke/clock.c | direct-edge reachable from runtime root |
| _vfatFindDirSpace | 0x8404f340 | .text | 1235 | drivers/filesystems/vfatfs/dirwr.c | direct-edge reachable from runtime root |
| _KeWaitForSingleObject@20 | 0x84021ee8 | .text | 1203 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _NtQueryDirectoryFile@44 | 0x84028c14 | .text | 1195 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _NxcGetBlock.lto_priv.0 | 0x8402dad8 | .text | 1193 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _Phase1Initialization@4 | 0x84038eb8 | .text | 1137 | ntoskrnl/ex/init.c | address-taken / callback or conservative constant root |
| _DiskInitFdo@4 | 0x8400f66c | .text | 1135 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _ClassReadDriveCapacity@4 | 0x8400cb28 | .text | 1126 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _VfatSetAllocationSizeInformation | 0x840448e4 | .text | 1116 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _ClassSendSrbSynchronous@20 | 0x8400d48c | .text | 1114 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _XdvdResolvePath | 0x840491fc | .text | 1101 | drivers/filesystems/xdvdfs/xdvdfs.c | direct-edge reachable from runtime root |
| _KeBugCheckWithTf@24 | 0x8401de68 | .text | 1100 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _AtaPortSelectTimings | 0x84006670 | .text | 1030 | drivers/storage/ide/atapi/dev_timings.c | direct-edge reachable from runtime root |
| _ObpLookupEntryDirectory@20 | 0x84033da4 | .text | 1028 | ntoskrnl/ob/obdir.c | direct-edge reachable from runtime root |
| _NxVmAllocateVirtualMemory@20 | 0x8402d3fc | .text | 1015 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _AmdSetTransferMode | 0x8400399c | .text | 1013 | drivers/storage/ide/pciidex/chipset/amd.c | address-taken / callback or conservative constant root |
| _XeNtQueryDirectoryObject@24 | 0x8404c080 | .text | 1013 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoCreateDriver@8 | 0x8407461c | INIT | 992 | ntoskrnl/io/iomgr/driver.c | direct-edge reachable from runtime root |
| _ExCreateHandle@8 | 0x8401172c | .text | 988 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _KiTimerExpiration@16 | 0x84024ec4 | .text | 984 | ntoskrnl/ke/dpc.c | address-taken / callback or conservative constant root |
| _ObpCreateHandle@40 | 0x84032e58 | .text | 980 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _ObOpenObjectByName@28.constprop.0 | 0x84031ab0 | .text | 975 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _DiskSetCacheInformation@8 | 0x8400fc90 | .text | 955 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _DiskFdoProcessError@16 | 0x8400f05c | .text | 934 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _XcpPKDecPrivate@12 | 0x84047350 | .text | 930 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| @IofCompleteRequest@8 | 0x8401a7a0 | .text | 924 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _KeDelayExecutionThread@12 | 0x8401e72c | .text | 919 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _FsRtlIsNameInExpression@16.constprop.0 | 0x84014d18 | .text | 881 | ntoskrnl/fsrtl/name.c | direct-edge reachable from runtime root |
| _ObpDeleteNameCheck@4 | 0x840333b4 | .text | 870 | ntoskrnl/ob/obname.c | direct-edge reachable from runtime root |
| _NtQueryVolumeInformationFile@20 | 0x84029c44 | .text | 867 | ntoskrnl/io/iomgr/iofunc.c | address-taken / callback or conservative constant root |
| _DiskAddDevice@8 | 0x8400e710 | .text | 850 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _ObpParseSymbolicLink@40 | 0x84034c18 | .text | 836 | ntoskrnl/ob/oblink.c | address-taken / callback or conservative constant root |
| _NxkPageSupplyTakeRunRelocate | 0x8402f2bc | .text | 835 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _VfatCheckForDismount | 0x8403f6b4 | .text | 835 | drivers/filesystems/vfatfs/misc.c | direct-edge reachable from runtime root |
| _XdvdDispatchRead@8 | 0x84048acc | .text | 835 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _CcZeroData@16.constprop.0 | 0x8400a67c | .text | 832 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _PciPnpControl@8 | 0x84038870 | .text | 819 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _ReadVolumeLabel.lto_priv.0 | 0x8403b6fc | .text | 818 | drivers/filesystems/vfatfs/fsctl.c | direct-edge reachable from runtime root |
| _ObQueryNameString@16 | 0x84031e80 | .text | 800 | ntoskrnl/ob/obname.c | direct-edge reachable from runtime root |
| _NtSetTimer@28 | 0x8402b694 | .text | 799 | ntoskrnl/ex/timer.c | direct-edge reachable from runtime root |
| _HaliRegisterBusHandler@32 | 0x84016168 | .text | 798 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _ObpIncrementHandleCount@24 | 0x84033984 | .text | 769 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _IopCreateFile@64 | 0x8401b5e8 | .text | 763 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _VidBitBlt@12 | 0x8407546c | INIT | 752 | drivers/base/bootvid/common.c | direct-edge reachable from runtime root |
| _PataStartIo | 0x84036cf0 | .text | 749 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _KiDispatchInterrupt@0 | 0x840231a8 | .text | 747 | ntoskrnl/ke/i386/thrdini.c | direct-edge reachable from runtime root |
| _XcpModExp@20 | 0x84047064 | .text | 745 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _IopCreateDevice@32 | 0x8401b304 | .text | 740 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ClassCreateDeviceObject@20.constprop.0 | 0x8400b268 | .text | 737 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _HalpGetDmaAdapter@12 | 0x84016cd0 | .text | 736 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _ClassReadWrite@8 | 0x8400cf90 | .text | 732 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _IopCompleteRequest@20 | 0x8401b028 | .text | 732 | ntoskrnl/io/iomgr/irp.c | address-taken / callback or conservative constant root |
| @KeUpdateSystemTime@12 | 0x84021588 | .text | 732 | ntoskrnl/ke/time.c | direct-edge reachable from runtime root |
| _IoReadPartitionTableEx@8.constprop.0 | 0x84019f0c | .text | 721 | ntoskrnl/fstub/fstubex.c | direct-edge reachable from runtime root |
| _ServiceTransferRequest | 0x8403e1ac | .text | 709 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RawMountVolume@4 | 0x8403b418 | .text | 706 | ntoskrnl/io/iomgr/rawfs.c | direct-edge reachable from runtime root |
| _ClassCreateClose@8 | 0x8400afac | .text | 697 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _KeTrapFrameToContext@12.constprop.0 | 0x840212b4 | .text | 691 | ntoskrnl/ke/i386/exp.c | direct-edge reachable from runtime root |
| _VfatRead | 0x8404421c | .text | 687 | drivers/filesystems/vfatfs/rw.c | direct-edge reachable from runtime root |
| _AtaReqCompleteRequest.lto_priv.0 | 0x84007b4c | .text | 683 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| _PataProcessRequest | 0x840367b4 | .text | 680 | drivers/storage/ide/pciidex/chipset/pata_io.c | direct-edge reachable from runtime root |
| _VfatHasFileSystem.lto_priv.0 | 0x84043240 | .text | 672 | drivers/filesystems/vfatfs/fsctl.c | direct-edge reachable from runtime root |
| _XdvdDispatchFileSystemControl@8 | 0x84048534 | .text | 658 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _KeInitThread@36 | 0x8401ee3c | .text | 655 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _XeObCreateObject@16 | 0x8404ccf4 | .text | 654 | ntoskrnl/xb/obcreate.c | direct-edge reachable from runtime root |
| _PciIdeXAddDevice@8 | 0x84037200 | .text | 652 | drivers/storage/ide/pciidex/pciidex.c | address-taken / callback or conservative constant root |
| _NxcPinCommon.lto_priv.0 | 0x8402e18c | .text | 643 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _InitializeTransferPackets | 0x84018224 | .text | 634 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _PdoDispatchPnp@8 | 0x84038c24 | .text | 634 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _MmLockUnlockBufferPages@12 | 0x8402713c | .text | 632 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _XdvdDispatchCreate@8 | 0x84047cd8 | .text | 625 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| @KiDeferredReadyThread@4 | 0x84022a6c | .text | 624 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _KeContextToTrapFrame@20.constprop.0 | 0x8401e4c4 | .text | 616 | ntoskrnl/ke/i386/exp.c | direct-edge reachable from runtime root |
| _CcUninitializeCacheMap@12.constprop.0 | 0x8400a340 | .text | 614 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _WalkFatChain | 0x84045df0 | .text | 610 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _FATXAddEntry | 0x840142f4 | .text | 602 | drivers/filesystems/vfatfs/dirwr.c | address-taken / callback or conservative constant root |
| _vfatRenameEntry | 0x840507bc | .text | 585 | drivers/filesystems/vfatfs/dirwr.c | direct-edge reachable from runtime root |
| _XeHalReturnToFirmware@4 | 0x84049a20 | .text | 582 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _FATXGetNextDirEntry | 0x840146b0 | .text | 578 | drivers/filesystems/vfatfs/direntry.c | address-taken / callback or conservative constant root |
| _HalGetScatterGatherList@32 | 0x84015b14 | .text | 570 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _ClassInitialize@12.part.0 | 0x8400c120 | .text | 570 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _ExAcquireResourceSharedLite@8 | 0x8401127c | .text | 569 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _IoBuildDeviceIoControlRequest@36 | 0x84018c08 | .text | 567 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _NewTransferPacket | 0x84027c14 | .text | 565 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlUnwind@16 | 0x8403d8cc | .text | 563 | sdk/lib/rtl/i386/except.c | direct-edge reachable from runtime root |
| _CcInitializeCacheMap@20 | 0x84009f28 | .text | 561 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _XeObInsertObject@16 | 0x8404cf84 | .text | 560 | ntoskrnl/xb/obcreate.c | direct-edge reachable from runtime root |
| @KiInsertQueueApc@8 | 0x84023c4c | .text | 558 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _XeNtFreeVirtualMemory@12 | 0x8404b9ac | .text | 556 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _CcCopyWrite@20 | 0x84009bf8 | .text | 553 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _XeTranslateOa | 0x8404dc78 | .text | 552 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KiDeliverApc@12.constprop.0 | 0x84022cdc | .text | 548 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _AtaReqSendRequest | 0x84008494 | .text | 544 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _VfatQueryVolumeInformation.part.0 | 0x84043ffc | .text | 541 | drivers/filesystems/vfatfs/volume.c | direct-edge reachable from runtime root |
| _NxPoolPagesAlloc | 0x8402d048 | .text | 540 | ntoskrnl/xb/mm/poolpages.c | direct-edge reachable from runtime root |
| _HalpGrowMapBufferWorker@4 | 0x8401715c | .text | 538 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _ObpAllocateObject@24 | 0x840327ac | .text | 538 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _AttachAndStart.lto_priv.0 | 0x84071fe4 | INIT | 538 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _MmProbeAndLockPages@12 | 0x84027678 | .text | 538 | ntoskrnl/mm/ARM3/mdlsup.c | direct-edge reachable from runtime root |
| _NtCreateSymbolicLinkObject@16 | 0x84028448 | .text | 535 | ntoskrnl/ob/oblink.c | direct-edge reachable from runtime root |
| _IopDeleteFile@4 | 0x8401ba10 | .text | 533 | ntoskrnl/io/iomgr/file.c | address-taken / callback or conservative constant root |
| _MmAllocateSystemMemory@8 | 0x84026a44 | .text | 530 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _CcCopyRead@24 | 0x840099e4 | .text | 529 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _XeNtSetInformationFile@20 | 0x8404ca10 | .text | 524 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoBuildAsynchronousFsdRequest@24 | 0x84018a00 | .text | 519 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _ObReferenceObjectByHandle@24 | 0x840321a0 | .text | 508 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| @KiNpxHandler@12 | 0x84024118 | .text | 507 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _NtFlushBuffersFile@8 | 0x840287e0 | .text | 501 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _VfatCleanupFile.lto_priv.0 | 0x8403f9f8 | .text | 499 | drivers/filesystems/vfatfs/cleanup.c | direct-edge reachable from runtime root |
| _SetupReadWriteTransferPacket | 0x8403e5ac | .text | 495 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoConnectInterrupt@44.constprop.0 | 0x8401914c | .text | 489 | ntoskrnl/io/iomgr/irq.c | direct-edge reachable from runtime root |
| @KiSetPriorityThread@8 | 0x840248a4 | .text | 487 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _AtaDispatchScsi@8 | 0x84005e64 | .text | 479 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| _NxkSignalAndWaitForSingleObjectMode@20 | 0x8402f980 | .text | 478 | ntoskrnl/ob/obwait.c | direct-edge reachable from runtime root |
| _PataResetChannel | 0x84036a68 | .text | 477 | drivers/storage/ide/pciidex/chipset/pata_hw.c | address-taken / callback or conservative constant root |
| _FAT32FindAndMarkAvailableCluster | 0x84013eb0 | .text | 474 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| _ObpDeleteObject@8 | 0x8403371c | .text | 474 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _IopQueryDeviceInformation@24 | 0x8401d360 | .text | 464 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _ObReferenceObjectByName@32.constprop.0 | 0x8403239c | .text | 462 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _RetryTransferPacket | 0x8403ba68 | .text | 461 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _InbvDisplayString@4 | 0x84017fe8 | .text | 460 | ntoskrnl/inbv/inbv.c | direct-edge reachable from runtime root |
| _FscSetCacheSize@4 | 0x840153ec | .text | 459 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _NxcPagingIo | 0x8402dfc0 | .text | 458 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _IopCloseFile@20.part.0 | 0x8401ae5c | .text | 458 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _XdvdDispatchQueryInformation@8 | 0x840487c8 | .text | 457 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _vfatNewFCB | 0x84050304 | .text | 452 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _NxvCommitRange | 0x840302a0 | .text | 452 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _ClassDeviceControl@8 | 0x8400b54c | .text | 451 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _FdoEnumerateDevices.isra.0 | 0x84014a28 | .text | 450 | drivers/bus/pci/fdo.c | direct-edge reachable from runtime root |
| _ClassModeSense@16.constprop.0 | 0x8400c964 | .text | 449 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _FAT16FindAndMarkAvailableCluster | 0x84013968 | .text | 448 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| _XeNtQueryVirtualMemory@8 | 0x8404c72c | .text | 448 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ObCreateObject@36.constprop.0 | 0x840306a8 | .text | 447 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _XcpKeyTable@12 | 0x84046ea8 | .text | 444 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _ExpWorkerThreadEntryPoint@4 | 0x8401365c | .text | 443 | ntoskrnl/ex/work.c | address-taken / callback or conservative constant root |
| _NtCancelTimer@8 | 0x84027e7c | .text | 442 | ntoskrnl/ex/timer.c | direct-edge reachable from runtime root |
| _TranslateResourceList.lto_priv.0 | 0x840752b4 | INIT | 440 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _XcpVerifyPKCS1Signature@12 | 0x84047a38 | .text | 432 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _NxMmFreeContiguousMemory@4 | 0x8402c9d4 | .text | 429 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _NtSetSystemTime@8 | 0x8402b4e8 | .text | 427 | ntoskrnl/ex/time.c | direct-edge reachable from runtime root |
| _IoFreeMapRegisters@12 | 0x840198f4 | .text | 426 | hal/halx86/generic/dma.c | direct-edge reachable from runtime root |
| _A_SHAUpdate@12 | 0x840037f8 | .text | 417 | sdk/lib/cryptlib/sha1.c | direct-edge reachable from runtime root |
| _DiskGetCacheInformation@8 | 0x8400f404 | .text | 417 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaReqSetFixedAtaSenseData | 0x840086b4 | .text | 416 | drivers/storage/ide/atapi/satl.c | direct-edge reachable from runtime root |
| _CdromAddDevice@8 | 0x8400a9bc | .text | 415 | drivers/storage/class/nxcdrom/nxcdrom.c | address-taken / callback or conservative constant root |
| _vfatFCBInitializeCacheFromVolume | 0x8404f180 | .text | 413 | drivers/filesystems/vfatfs/dirwr.c | direct-edge reachable from runtime root |
| _EnsureChildDevNode.lto_priv.0 | 0x84073f90 | INIT | 413 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _NxcFlushBlock | 0x8402d7f4 | .text | 413 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _RtlTimeFieldsToTime@8 | 0x8403d2a0 | .text | 411 | sdk/lib/rtl/time.c | direct-edge reachable from runtime root |
| _XeThreadTrampoline@4.lto_priv.0 | 0x8404dadc | .text | 410 | ntoskrnl/xb/xbe.c | address-taken / callback or conservative constant root |
| _NxDrainShutdownNotifications | 0x8402c480 | .text | 409 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @ExReleaseResourceLite@4 | 0x840124a0 | .text | 408 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _NtYieldExecution@0 | 0x8402c2e8 | .text | 408 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _MmCreateKernelStackEx@12 | 0x84026d6c | .text | 407 | ntoskrnl/mm/ARM3/procsup.c | direct-edge reachable from runtime root |
| _VfatFlushVolume | 0x84042e94 | .text | 406 | drivers/filesystems/vfatfs/flush.c | direct-edge reachable from runtime root |
| _EnqueueFreeTransferPacket | 0x84010ee0 | .text | 406 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxMmAllocateContiguousMemoryEx@20 | 0x8402c6a8 | .text | 404 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| @KiTrap07Handler@4 | 0x840258a0 | .text | 400 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _KiInsertQueue@12 | 0x84023ac0 | .text | 394 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| @KiTrap13Handler@4 | 0x84026160 | .text | 392 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _ExAllocatePoolWithTag@12 | 0x840115a8 | .text | 388 | ntoskrnl/xb/mm/pool.c | address-taken / callback or conservative constant root |
| _ObpCloseHandle@8 | 0x84032be0 | .text | 388 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _XeNtProtectVirtualMemory@16 | 0x8404bd64 | .text | 387 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExQueryNonVolatileSetting@20 | 0x84012074 | .text | 384 | ntoskrnl/xb/eeprom.c | direct-edge reachable from runtime root |
| _VfatShutdown@8 | 0x84044d40 | .text | 384 | drivers/filesystems/vfatfs/shutdown.c | address-taken / callback or conservative constant root |
| _AtaCalculateTimings.constprop.0 | 0x84004028 | .text | 384 | drivers/storage/ide/pciidex/chipset/pata_generic.c | direct-edge reachable from runtime root |
| _RtlWalkFrameChain@12 | 0x8403dcc4 | .text | 383 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _IoCheckShareAccess@20 | 0x84018fcc | .text | 383 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _RtlpCallHandler | 0x8403de6c | .text | 382 | sdk/lib/rtl/i386/except.c | direct-edge reachable from runtime root |
| _SubmitTransferPacket | 0x8403e864 | .text | 382 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _vfatOpenRootFCB | 0x840504c8 | .text | 377 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _RtlFindClearBitsAndSet@12.constprop.0 | 0x8403c79c | .text | 375 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _RtlTimeToTimeFields@8 | 0x8403d43c | .text | 375 | sdk/lib/rtl/time.c | direct-edge reachable from runtime root |
| _AvSendTVEncoderOption@16 | 0x840091bc | .text | 374 | hal/halx86/xbox/av.c | direct-edge reachable from runtime root |
| _XcpHMAC@28 | 0x84046d30 | .text | 373 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _ExCreateHandleTable@4.constprop.0 | 0x84074130 | INIT | 373 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _NtQuerySymbolicLinkObject@12 | 0x840299cc | .text | 372 | ntoskrnl/ob/oblink.c | direct-edge reachable from runtime root |
| @KiSwapContextExit@8 | 0x84024c0c | .text | 371 | ntoskrnl/ke/i386/thrdini.c | direct-edge reachable from runtime root |
| _NxkEepromOpen.lto_priv.0 | 0x8402e56c | .text | 369 | ntoskrnl/xb/eeprom.c | direct-edge reachable from runtime root |
| _FAT32CountAvailableClusters | 0x84013d3c | .text | 369 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _VfatReadDiskPartial | 0x84044588 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c | direct-edge reachable from runtime root |
| _VfatWriteDiskPartial | 0x84045b34 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c | direct-edge reachable from runtime root |
| _MmMapIoSpace@16.constprop.0 | 0x840273ec | .text | 367 | ntoskrnl/mm/ARM3/iosup.c | direct-edge reachable from runtime root |
| _KeSetTimerEx@20 | 0x84020e4c | .text | 367 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _ClasspRetryRequestDpc@16 | 0x8400dce0 | .text | 366 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _vfatInitFCBFromDirEntry | 0x8404ffb4 | .text | 365 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _AtaReqDispatchRequest | 0x840080ec | .text | 361 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _MiReserveAlignedSystemPtes@12.constprop.0 | 0x84026894 | .text | 358 | ntoskrnl/mm/ARM3/syspte.c | direct-edge reachable from runtime root |
| _XdvdMatchName | 0x84048fc8 | .text | 355 | drivers/filesystems/xdvdfs/xdvdfs.c | direct-edge reachable from runtime root |
| @KiTrap0DHandler@4 | 0x84025cfc | .text | 353 | ntoskrnl/ke/i386/traphdlr.c | address-taken / callback or conservative constant root |
| _XcpPKEncPublic@12 | 0x840476f4 | .text | 352 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _FATXDelEntry | 0x84014550 | .text | 352 | drivers/filesystems/vfatfs/dirwr.c | address-taken / callback or conservative constant root |
| _InterpretCapacityData | 0x840184a0 | .text | 352 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeConnectInterrupt@4 | 0x8401e364 | .text | 351 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _NxkWaitForMultipleObjectsMode@24.part.0 | 0x8402fb60 | .text | 350 | ntoskrnl/ob/obwait.c | direct-edge reachable from runtime root |
| _HalpInitPhase1 | 0x84074444 | INIT | 348 | hal/halx86/xbox/halinit.c | direct-edge reachable from runtime root |
| _AtaDispatchDeviceControl@8 | 0x84004774 | .text | 347 | drivers/storage/ide/atapi/ioctl.c | address-taken / callback or conservative constant root |
| _NxkMmEnsureXboxWindows | 0x8402ec10 | .text | 345 | ntoskrnl/xb/mm/init.c | direct-edge reachable from runtime root |
| _NxPhyInitialize@8 | 0x8402cef0 | .text | 343 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _PsSuspendThread@8 | 0x8403963c | .text | 343 | ntoskrnl/ps/state.c | direct-edge reachable from runtime root |
| _VfatOpenFile.lto_priv.0 | 0x84043ea0 | .text | 340 | drivers/filesystems/vfatfs/create.c | direct-edge reachable from runtime root |
| _ApplyPalette.lto_priv.0 | 0x84003d94 | .text | 340 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _XeKeInsertQueueApc@16 | 0x8404a5ec | .text | 339 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _CdromDeviceControl@8 | 0x8400ab5c | .text | 336 | drivers/storage/class/nxcdrom/nxcdrom.c | address-taken / callback or conservative constant root |
| _FAT16CountAvailableClusters | 0x84013818 | .text | 335 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _ObpDecrementHandleCount@16 | 0x8403322c | .text | 331 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _RtlUnicodeStringToInteger@12 | 0x8403d68c | .text | 329 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoFreeAdapterChannel@4 | 0x84019718 | .text | 329 | hal/halx86/generic/dma.c | direct-edge reachable from runtime root |
| _KiDispatchException@20.constprop.0 | 0x84022fe4 | .text | 329 | ntoskrnl/ke/i386/exp.c | direct-edge reachable from runtime root |
| _NxpContigTakeSlot.lto_priv.0 | 0x8402fcfc | .text | 328 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _DesBlock | 0x8400e2f0 | .text | 326 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _CcSetFileSizes@8 | 0x8400a1f8 | .text | 326 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _IopPerformSynchronousRequest@28.constprop.0 | 0x8401d218 | .text | 325 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _KeGetBugMessageText@8 | 0x8401ece4 | .text | 325 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _AtaDeviceAnalyzeDmaError.isra.0 | 0x8400434c | .text | 324 | drivers/storage/ide/atapi/dev_error.c | direct-edge reachable from runtime root |
| _XeLoadSection@4 | 0x8404a864 | .text | 324 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxcFlushMap.lto_priv.0 | 0x8402d994 | .text | 323 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _VfatUpdateEntry | 0x84044ef0 | .text | 321 | drivers/filesystems/vfatfs/dirwr.c | direct-edge reachable from runtime root |
| @ExpWaitForResource@8 | 0x8401351c | .text | 319 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _PspDeleteThread@4 | 0x84039d38 | .text | 319 | ntoskrnl/ps/kill.c | address-taken / callback or conservative constant root |
| _AtaAddChannel@8 | 0x84003ee8 | .text | 318 | drivers/storage/ide/atapi/atapi.c | address-taken / callback or conservative constant root |
| _HalpScatterGatherAdapterControl@16 | 0x84017724 | .text | 316 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _RtlDispatchException@8 | 0x8403c388 | .text | 315 | sdk/lib/rtl/i386/except.c | direct-edge reachable from runtime root |
| _ClasspReleaseQueue | 0x8400dba4 | .text | 315 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _FAT32GetNextCluster | 0x8401408c | .text | 312 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| _XdvdDispatchQueryVolumeInformation@8 | 0x84048994 | .text | 312 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _KiTrap02Handler | 0x84025420 | .text | 309 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _KeSetBasePriorityThread@8 | 0x84020508 | .text | 309 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _FATXIsDirectoryEmpty | 0x840148f4 | .text | 308 | drivers/filesystems/vfatfs/direntry.c | address-taken / callback or conservative constant root |
| _BusSetData@20 | 0x8400986c | .text | 308 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _IoCreateStreamFileObject@8.constprop.0 | 0x840193f8 | .text | 307 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _vfatUpdateFCB | 0x84050a58 | .text | 306 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _HalpSetPCIData@24 | 0x84017860 | .text | 305 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| _XeNtQueryDirectoryFile@40 | 0x8404bf4c | .text | 305 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _BnMontMul | 0x84009438 | .text | 303 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _FAT32WriteCluster | 0x840141c4 | .text | 303 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| _VfatRenameChildFCB.lto_priv.0 | 0x840447b4 | .text | 303 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _ClassGetDescriptor@12 | 0x8400bfc0 | .text | 302 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _XePsCreateSystemThreadEx@40 | 0x8404d7a4 | .text | 302 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NtRemoveIoCompletion@20 | 0x8402a708 | .text | 302 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| _ObpCaptureObjectName@16 | 0x84032a60 | .text | 301 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _MiReleaseSystemPtes@12.constprop.0 | 0x84026768 | .text | 299 | ntoskrnl/mm/ARM3/syspte.c | direct-edge reachable from runtime root |
| _NxkMmRestoreInitPages | 0x8402ee90 | .text | 295 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxkRefurbSector | 0x8402f700 | .text | 295 | ntoskrnl/xb/refurb.c | direct-edge reachable from runtime root |
| _HalpGetPCIData@24 | 0x84016fb0 | .text | 294 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| _IoAllocateMdl@20.constprop.0 | 0x84018840 | .text | 293 | ntoskrnl/io/iomgr/iomdl.c | direct-edge reachable from runtime root |
| @ObfDereferenceDeviceMap@4 | 0x84032628 | .text | 292 | ntoskrnl/ob/devicemap.c | direct-edge reachable from runtime root |
| @KiTrap0EHandler@4 | 0x84025e60 | .text | 287 | ntoskrnl/ke/i386/traphdlr.c | address-taken / callback or conservative constant root |
| _XdvdEnumerateTable | 0x84048ea8 | .text | 287 | drivers/filesystems/xdvdfs/xdvdfs.c | direct-edge reachable from runtime root |
| _NtCreateTimer@16 | 0x84028660 | .text | 285 | ntoskrnl/ex/timer.c | direct-edge reachable from runtime root |
| _MmUnlockPages@4 | 0x84027a34 | .text | 284 | ntoskrnl/mm/ARM3/mdlsup.c | direct-edge reachable from runtime root |
| _XeObReferenceObjectByName@20 | 0x8404d440 | .text | 283 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoAllocateIrp@8 | 0x84018724 | .text | 282 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| @KiExitDispatcher@4 | 0x84023754 | .text | 282 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _ExAcquireResourceExclusiveLite@8 | 0x84011164 | .text | 280 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _VfatLockOrUnlockVolume.lto_priv.0 | 0x840434e0 | .text | 280 | drivers/filesystems/vfatfs/fsctl.c | direct-edge reachable from runtime root |
| @HalpClockInterruptHandler@4 | 0x840166ec | .text | 280 | hal/halx86/generic/timer.c | direct-edge reachable from runtime root |
| @KiRaiseSecurityCheckFailureHandler@4 | 0x84024440 | .text | 278 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XeObOpenObjectByPointer@12 | 0x8404d26c | .text | 278 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExSaveNonVolatileSetting@16 | 0x8401266c | .text | 277 | ntoskrnl/xb/eeprom.c | direct-edge reachable from runtime root |
| _NxMmSetAddressProtect@12 | 0x8402cda0 | .text | 276 | ntoskrnl/xb/mm/iospace.c | direct-edge reachable from runtime root |
| _MmMapLockedPagesSpecifyCache@24.constprop.0 | 0x8402755c | .text | 276 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @KiRetireDpcList@4 | 0x8402458c | .text | 275 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| _RtlExtendedMagicDivide@20 | 0x8403c688 | .text | 274 | sdk/lib/rtl/largeint.c | direct-edge reachable from runtime root |
| @KiInsertTreeTimer@12 | 0x84023f0c | .text | 272 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _AtaDeviceSetAddressingMode | 0x84004668 | .text | 267 | drivers/storage/ide/atapi/enum.c | direct-edge reachable from runtime root |
| _FAT16GetNextCluster | 0x84013b28 | .text | 266 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| _IopShutdownBaseFileSystems@4 | 0x8401d530 | .text | 266 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| _RawCheckForDismount@8 | 0x8403aacc | .text | 263 | ntoskrnl/io/iomgr/rawfs.c | direct-edge reachable from runtime root |
| _KeReleaseMutant@16 | 0x8401f7d0 | .text | 263 | ntoskrnl/ke/mutex.c | direct-edge reachable from runtime root |
| _FAT16WriteCluster | 0x84013c34 | .text | 262 | drivers/filesystems/vfatfs/fat.c | address-taken / callback or conservative constant root |
| @KiEoiHelper@4 | 0x8402364c | .text | 261 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _AtaReqDeviceQueueDispatchNextRequest | 0x84007fc0 | .text | 261 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NtCreateEvent@20 | 0x84028260 | .text | 260 | ntoskrnl/ex/event.c | direct-edge reachable from runtime root |
| _ClassSendDeviceIoControlSynchronous@28 | 0x8400d314 | .text | 260 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _NtQueryTimer@20 | 0x84029b40 | .text | 258 | ntoskrnl/ex/timer.c | direct-edge reachable from runtime root |
| @HalpApcInterruptHandler@4 | 0x840165e4 | .text | 258 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _NxMmPersistContiguousMemory@12 | 0x8402cc3c | .text | 257 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _SendQueryBusRelations.lto_priv.0 | 0x840750b8 | INIT | 257 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _IoSetShareAccess@16 | 0x8401a3f0 | .text | 257 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _IoRegisterFileSystem@4 | 0x84074a58 | INIT | 257 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| @KiTrap06Handler@4 | 0x840257a0 | .text | 254 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _NxkPageSupplyTakeZero@4.constprop.0 | 0x8402f600 | .text | 253 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _NxkIdeUnbindChannel | 0x8402e9fc | .text | 252 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcpBlockCryptCBC@28 | 0x84046bec | .text | 251 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _DiskStartFdo@4 | 0x8401004c | .text | 251 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _NtQueryMutant@20 | 0x840297e0 | .text | 250 | ntoskrnl/ex/mutant.c | direct-edge reachable from runtime root |
| _KeSaveFloatingPointState@4 | 0x8402040c | .text | 249 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeDisconnectInterrupt@4 | 0x8401eac4 | .text | 249 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _XeNtQueryFullAttributesFile@8 | 0x8404c4ac | .text | 249 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExpExpandResourceOwnerTable@8 | 0x84013188 | .text | 248 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _DesLoadTable | 0x8400e4d0 | .text | 248 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _A_SHAFinal@8 | 0x84003700 | .text | 248 | sdk/lib/cryptlib/sha1.c | direct-edge reachable from runtime root |
| _HalpXboxSmBusTransfer.lto_priv.0 | 0x84017c78 | .text | 247 | hal/halx86/xbox/smbus.c | direct-edge reachable from runtime root |
| _ClassSetMediaChangeState@12.constprop.0 | 0x8400d8e8 | .text | 247 | drivers/storage/class/classpnp/autorun.c | direct-edge reachable from runtime root |
| _SendStart.lto_priv.0 | 0x840751bc | INIT | 247 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _DiskReadWriteVerification@8 | 0x8400fb98 | .text | 246 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _KiDumpParameterImages@16.constprop.0 | 0x84023554 | .text | 245 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _NtQueueApcThread@20 | 0x84029fa8 | .text | 244 | ntoskrnl/ps/state.c | direct-edge reachable from runtime root |
| _ObpCloseHandleTableEntry@20 | 0x84032d64 | .text | 244 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _vfatPrepareTargetForRename.isra.0 | 0x84050644 | .text | 243 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _VfatBuildRequest@8 | 0x8403f5c0 | .text | 242 | drivers/filesystems/vfatfs/misc.c | address-taken / callback or conservative constant root |
| _CcFlushCache@16 | 0x84009e34 | .text | 241 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _KiAdjustQuantumThread@4 | 0x84022530 | .text | 241 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| @ExfAcquirePushLockShared@4 | 0x84012930 | .text | 240 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _AtaPortQueueEvent | 0x84006580 | .text | 240 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _XeNtCreateSemaphore@16 | 0x8404b278 | .text | 240 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IssueSyncIoControlRequest.constprop.0 | 0x8401db14 | .text | 238 | drivers/storage/partmgr/utils.c | direct-edge reachable from runtime root |
| _XeNtCreateEvent@16 | 0x8404afe8 | .text | 238 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NtQueryEvent@20 | 0x840290c0 | .text | 237 | ntoskrnl/ex/event.c | direct-edge reachable from runtime root |
| _NtQuerySemaphore@20 | 0x840298dc | .text | 237 | ntoskrnl/ex/sem.c | direct-edge reachable from runtime root |
| @KiUnlinkThread@8 | 0x840263d8 | .text | 237 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _AtaPortSendRequest | 0x84006a78 | .text | 236 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _RtlCharToInteger@12 | 0x8403bf7c | .text | 235 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _BuildResourceList.lto_priv.0 | 0x840096a4 | .text | 234 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| @KiServiceExit2@4 | 0x840247b8 | .text | 233 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XeNtDeleteFile@4 | 0x8404b3bc | .text | 233 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _vfatMakeFullName | 0x840501d0 | .text | 231 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _NtQueryIoCompletion@20 | 0x840296f8 | .text | 231 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| @KiSignalTimer@4 | 0x84024a8c | .text | 231 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _ExDestroyHandle@12 | 0x84011bf4 | .text | 229 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _NxMmClaimGpuInstanceMemory@8 | 0x8402c83c | .text | 229 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _HalpAllocateBusHandler@24.constprop.0 | 0x84074360 | INIT | 228 | hal/halx86/legacy/bussupp.c | direct-edge reachable from runtime root |
| _NtCreateIoCompletion@16 | 0x84028364 | .text | 228 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| _SetupDriveCapacityTransferPacket | 0x8403e4c8 | .text | 227 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KiDeliverUserApcs@0 | 0x84022f00 | .text | 227 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _KeSetEventBoostPriority@8 | 0x8402074c | .text | 226 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| _NtCreateDirectoryObject@12 | 0x8402817c | .text | 226 | ntoskrnl/ob/obdir.c | direct-edge reachable from runtime root |
| _AtaReqWaitForOutstandingIoToComplete | 0x84008f94 | .text | 225 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _KeSetEvent@12 | 0x84020668 | .text | 225 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| @ExfAcquirePushLockExclusive@4 | 0x84012850 | .text | 224 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _KeQueryPerformanceCounter@4 | 0x8401f660 | .text | 224 | hal/halx86/generic/timer.c | direct-edge reachable from runtime root |
| _MmDeleteKernelStackEx@12 | 0x84026f04 | .text | 223 | ntoskrnl/mm/ARM3/procsup.c | direct-edge reachable from runtime root |
| _ExFreePoolWithTag@8 | 0x84011cfc | .text | 222 | ntoskrnl/xb/mm/pool.c | direct-edge reachable from runtime root |
| _MmQueryStatistics@4 | 0x84027958 | .text | 220 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| @KiUnexpectedInterruptTailHandler@4 | 0x840262fc | .text | 219 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _LdrpAccessResource@16 | 0x840265c0 | .text | 219 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlAnsiStringToUnicodeString@12 | 0x8403bc98 | .text | 218 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _PartMgrAddDevice@8 | 0x84035180 | .text | 216 | drivers/storage/partmgr/partmgr.c | address-taken / callback or conservative constant root |
| _ClassClaimDevice@8 | 0x8400aed4 | .text | 215 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _ExpDeleteTimer@4 | 0x840130b0 | .text | 213 | ntoskrnl/ex/timer.c | address-taken / callback or conservative constant root |
| _CleanupTransferPacketToWorkingSetSize | 0x8400dfec | .text | 213 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _FscInvalidateIdleBlocks@0 | 0x84015314 | .text | 213 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _XeDismountNamedVolume | 0x840497fc | .text | 212 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _CcUnpinData@4 | 0x8400a5a8 | .text | 211 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _AtaReqFlushDeviceQueue | 0x84008258 | .text | 209 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _ClasspUpdateDiskProperties@8 | 0x8400df18 | .text | 209 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _XdvdDispatchClose@8 | 0x84047c04 | .text | 209 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| @KiSwapThread@8 | 0x84024d80 | .text | 209 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _RtlUnicodeStringToAnsiString@12 | 0x8403d5bc | .text | 208 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _VfatBlockDeviceIoControl.constprop.0 | 0x8403f4f0 | .text | 208 | drivers/filesystems/vfatfs/blockdev.c | direct-edge reachable from runtime root |
| _DoScroll.constprop.0 | 0x84010e10 | .text | 208 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _IoSynchronousPageWrite@20 | 0x8401a610 | .text | 208 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| @KiWaitTest@8 | 0x840264f0 | .text | 208 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _ClassAsynchronousCompletion@12 | 0x8400ae04 | .text | 206 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| @KiTrap03Handler@4 | 0x84025558 | .text | 205 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _VfatLockUserBuffer | 0x840435f8 | .text | 205 | drivers/filesystems/vfatfs/misc.c | direct-edge reachable from runtime root |
| _XdvdReadDirentTable | 0x8404912c | .text | 205 | drivers/filesystems/xdvdfs/xdvdfs.c | direct-edge reachable from runtime root |
| _VfatMoveEntry | 0x84043dd4 | .text | 204 | drivers/filesystems/vfatfs/dirwr.c | direct-edge reachable from runtime root |
| _AtaReqStartIo | 0x840088ec | .text | 204 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NtContinue@8 | 0x840280b0 | .text | 204 | ntoskrnl/ke/except.c | direct-edge reachable from runtime root |
| @KeWaitForGate@12.constprop.0 | 0x84021864 | .text | 203 | ntoskrnl/ke/gate.c | direct-edge reachable from runtime root |
| _NtReleaseSemaphore@12 | 0x8402a63c | .text | 201 | ntoskrnl/ex/sem.c | direct-edge reachable from runtime root |
| _XeUnloadSection@4 | 0x8404dea0 | .text | 201 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IopDeleteDevice@4 | 0x8401b8e4 | .text | 200 | ntoskrnl/io/iomgr/device.c | address-taken / callback or conservative constant root |
| @KiTrap01Handler@4 | 0x84025358 | .text | 200 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _AtaPortNotification | 0x8400645c | .text | 200 | drivers/storage/ide/atapi/portstate.c | address-taken / callback or conservative constant root |
| _NtWaitForSingleObject@12 | 0x8402bb0c | .text | 200 | ntoskrnl/ob/obwait.c | direct-edge reachable from runtime root |
| _MmFreeSystemMemory@8 | 0x84027004 | .text | 199 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _AtaPortIoTimer@8 | 0x84006368 | .text | 199 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| _IopUnloadDevice@4 | 0x8401d88c | .text | 198 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _StepLowMemRetry | 0x8403e79c | .text | 198 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _vfatGrabFCBFromTable | 0x8404feec | .text | 197 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _Ki386MapAddress@16 | 0x84074c2c | INIT | 196 | ntoskrnl/ke/i386/patpge.c | direct-edge reachable from runtime root |
| _FsRtlAreNamesEqual@16.constprop.0 | 0x84014c0c | .text | 196 | ntoskrnl/fsrtl/name.c | direct-edge reachable from runtime root |
| _IoAllocateDriverObjectExtension@16 | 0x84018658 | .text | 196 | ntoskrnl/io/iomgr/driver.c | direct-edge reachable from runtime root |
| _MmQueryAddressProtect@4 | 0x84027894 | .text | 195 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| @ExfReleasePushLock@4 | 0x84012ad0 | .text | 194 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _DiskGetPortGeometry | 0x8400f5a8 | .text | 194 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxPoolPagesFree | 0x8402d264 | .text | 194 | ntoskrnl/xb/mm/poolpages.c | direct-edge reachable from runtime root |
| _MiFreeInitializationCode@8 | 0x840266a4 | .text | 194 | ntoskrnl/mm/ARM3/sysldr.c | direct-edge reachable from runtime root |
| @KiRaiseAssertionHandler@4 | 0x84024314 | .text | 192 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XbSgCompletion@12 | 0x84046778 | .text | 192 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _KiDoBugCheckCallbacks@0 | 0x84023494 | .text | 192 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _VfatGetBasicInformation | 0x840430b4 | .text | 190 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _XeIoCreateDevice@24 | 0x84049e44 | .text | 190 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @KiChainedDispatch@8 | 0x84022624 | .text | 189 | ntoskrnl/ke/i386/irqobj.c | address-taken / callback or conservative constant root |
| _XeNtCreateMutant@12 | 0x8404b1b8 | .text | 189 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @KiTrap04Handler@4 | 0x84025628 | .text | 188 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _DiskReadDriveCapacity | 0x8400fadc | .text | 188 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _PreserveRow.constprop.0 | 0x84039448 | .text | 188 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _XeExQueryPoolBlockSize@4 | 0x8404992c | .text | 188 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @KiTrap00Handler@4 | 0x8402529c | .text | 187 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @KiTrap05Handler@4 | 0x840256e4 | .text | 187 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @ExfReleasePushLockShared@4 | 0x84012bd8 | .text | 186 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| @KiTrap10Handler@4 | 0x84026010 | .text | 186 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XeObReferenceObjectByHandle@12 | 0x8404d384 | .text | 186 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NtPulseEvent@8 | 0x84028b58 | .text | 185 | ntoskrnl/ex/event.c | direct-edge reachable from runtime root |
| _NtSetEvent@8 | 0x8402a8a0 | .text | 185 | ntoskrnl/ex/event.c | direct-edge reachable from runtime root |
| _VfatReadDisk.constprop.0 | 0x840444cc | .text | 185 | drivers/filesystems/vfatfs/blockdev.c | direct-edge reachable from runtime root |
| _PataPollingTimerDpc@16 | 0x840366d0 | .text | 184 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _NxkMmPublishPersistence@4 | 0x8402ed6c | .text | 183 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ExpCreateWorkerThread@8.constprop.0 | 0x840742a8 | INIT | 181 | ntoskrnl/ex/work.c | direct-edge reachable from runtime root |
| _VfatCloseFile | 0x8403fbec | .text | 180 | drivers/filesystems/vfatfs/close.c | direct-edge reachable from runtime root |
| _KiFlushNPXState@4 | 0x84023870 | .text | 180 | ntoskrnl/ke/i386/cpu.c | direct-edge reachable from runtime root |
| _XeIoSynchronousDeviceIoControlRequest@32 | 0x8404a30c | .text | 180 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IopFinalizeAsynchronousIo@24 | 0x8401c278 | .text | 180 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _KeStartThread@4 | 0x840210c8 | .text | 180 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| @HalEndSystemInterrupt2@8 | 0x8401593c | .text | 179 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _IoBuildPartialMdl@16 | 0x84018e40 | .text | 178 | ntoskrnl/io/iomgr/iomdl.c | direct-edge reachable from runtime root |
| _AtaStorageNotificationlDpc@16 | 0x840090e8 | .text | 177 | drivers/storage/ide/atapi/atapi.c | address-taken / callback or conservative constant root |
| _XeNtQuerySymbolicLinkObject@12 | 0x8404c644 | .text | 177 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeRestoreFloatingPointState@4 | 0x84020208 | .text | 176 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoDeleteDevice@4 | 0x84019594 | .text | 176 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _vfatDelFCBFromTable | 0x8404efe4 | .text | 175 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| @ExfWakePushLock@8 | 0x84012e88 | .text | 174 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _MmUnmapIoSpace@8 | 0x84074d38 | INIT | 174 | ntoskrnl/mm/ARM3/iosup.c | direct-edge reachable from runtime root |
| _KeInsertQueueDpc@12 | 0x8401f49c | .text | 174 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| _ExpTimerApcKernelRoutine@20 | 0x84013400 | .text | 173 | ntoskrnl/ex/timer.c | address-taken / callback or conservative constant root |
| _vfatAddFCBToTable | 0x8404eed8 | .text | 173 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _RtlCompareUnicodeString@12 | 0x8403c1b4 | .text | 173 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _RtlImageNtHeaderEx@20 | 0x8403cb20 | .text | 173 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _ExDeleteResourceLite@4 | 0x84011b08 | .text | 172 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _PataIsDevicePresent | 0x84036458 | .text | 172 | drivers/storage/ide/pciidex/chipset/pata_hw.c | direct-edge reachable from runtime root |
| _ExReadWriteRefurbInfo@12 | 0x8401229c | .text | 171 | ntoskrnl/xb/refurb.c | direct-edge reachable from runtime root |
| _PataLoadTaskFile | 0x84036540 | .text | 171 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _vfatMakeFCBFromDirEntry | 0x84050124 | .text | 171 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _PsSetCreateThreadNotifyRoutine@4 | 0x84039590 | .text | 171 | ntoskrnl/ps/psnotify.c | direct-edge reachable from runtime root |
| _GetNextClusterExtend | 0x84015740 | .text | 170 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _VfatFastIoQueryBasicInfo@20.lto_priv.0 | 0x84042c8c | .text | 169 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _KiSaveProcessorControlState@4 | 0x840246a0 | .text | 169 | ntoskrnl/ke/i386/cpu.c | direct-edge reachable from runtime root |
| __SEH3$_common_except_handler.constprop.0 | 0x8404e36c | .text | 168 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoGetRelatedDeviceObject@4 | 0x84019c10 | .text | 167 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IopAcquireFileObjectLock@16 | 0x8401abf4 | .text | 167 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _PataSaveTaskFile | 0x84036c48 | .text | 166 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _ExQueueWorkItem@8 | 0x840121f4 | .text | 165 | ntoskrnl/ex/work.c | direct-edge reachable from runtime root |
| _XdvdTargetRead.constprop.0 | 0x8404964c | .text | 165 | drivers/filesystems/xdvdfs/xdvdfs.c | direct-edge reachable from runtime root |
| _MmBuildMdlForNonPagedPool@4 | 0x84026c58 | .text | 165 | ntoskrnl/mm/ARM3/mdlsup.c | direct-edge reachable from runtime root |
| _KeCancelTimer@4 | 0x8401e2b4 | .text | 164 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _RtlDowncaseUnicodeString@12 | 0x8403c4dc | .text | 163 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _RtlStringCchPrintfExA.constprop.0 | 0x8403d158 | .text | 163 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaFdoFindNextDeviceByPath | 0x84006134 | .text | 162 | drivers/storage/ide/atapi/fdo.c | direct-edge reachable from runtime root |
| _DestroyTransferPacket | 0x8400e610 | .text | 162 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KiGetVectorDispatch@8 | 0x84023924 | .text | 162 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _FsdSystemTimeToDosDateTime | 0x84015640 | .text | 161 | drivers/filesystems/vfatfs/dir.c | direct-edge reachable from runtime root |
| _AtaPortFindDeviceForAction | 0x840062c4 | .text | 161 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _HalRegisterShutdownNotification@8 | 0x84015f70 | .text | 161 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlCompareString@12 | 0x8403c110 | .text | 161 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _KiContinue@12 | 0x840228dc | .text | 161 | ntoskrnl/ke/except.c | direct-edge reachable from runtime root |
| _IoSetIoCompletion@24 | 0x8401a350 | .text | 160 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| @KiDebugServiceHandler@4 | 0x840229cc | .text | 159 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _PciIdeChannelIsr@8 | 0x840370cc | .text | 159 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| @KiCompleteTimer@8.constprop.0 | 0x840227cc | .text | 159 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _XeOpenFile.lto_priv.0 | 0x8404d6b0 | .text | 159 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NxcShortWait | 0x8402e410 | .text | 159 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _ObpReferenceDeviceMap@0 | 0x84034fb0 | .text | 159 | ntoskrnl/ob/devicemap.c | direct-edge reachable from runtime root |
| _AtaDeviceHandleRequestSense.lto_priv.0 | 0x84004490 | .text | 158 | drivers/storage/ide/atapi/dev_error.c | direct-edge reachable from runtime root |
| _XeIoDeleteSymbolicLink@4 | 0x8404a014 | .text | 158 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _UpdateFileSize | 0x8403f3f4 | .text | 157 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _HalpTranslateSystemBusAddress@24 | 0x84017a30 | .text | 157 | hal/halx86/legacy/bus/sysbus.c | address-taken / callback or conservative constant root |
| _AtaReqDeviceQueueAddSrb.lto_priv.0 | 0x84007ebc | .text | 157 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NxkIdeStartRequest | 0x8402e8cc | .text | 156 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeKeInitializeInterrupt@28 | 0x8404a550 | .text | 156 | ntoskrnl/xb/interrupt.c | direct-edge reachable from runtime root |
| _IdeInitialize.lto_priv.0 | 0x84017e0c | .text | 156 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _VfatDoRequest@4 | 0x84042bd4 | .text | 156 | drivers/filesystems/vfatfs/misc.c | address-taken / callback or conservative constant root |
| _HalReadWritePCISpace@24 | 0x84015ed4 | .text | 156 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _DequeueFreeTransferPacketEx | 0x8400e238 | .text | 155 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _FsRtlpPostStackOverflow@16.constprop.0 | 0x8401526c | .text | 155 | ntoskrnl/fsrtl/stackovf.c | direct-edge reachable from runtime root |
| _ExpAllocateLowLevelTable@8 | 0x84012f38 | .text | 154 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _BnMulMod | 0x84009568 | .text | 154 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| @KiCheckForSListFault@4 | 0x84022730 | .text | 154 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XeKeSynchronizeExecution@12 | 0x8404a7c8 | .text | 154 | ntoskrnl/xb/interrupt.c | direct-edge reachable from runtime root |
| _AtaReqCopySatlBuffer.lto_priv.0 | 0x84007e20 | .text | 154 | drivers/storage/ide/atapi/satl.c | direct-edge reachable from runtime root |
| _IopStartNextPacketByKeyEx@12 | 0x8401d754 | .text | 153 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _VfatFastIoQueryStandardInfo@20.lto_priv.0 | 0x84042d48 | .text | 153 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _IopAbortInterruptedIrp@8 | 0x8401ab3c | .text | 153 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| @ExfUnblockPushLock@8 | 0x84012d60 | .text | 152 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _ExReleaseReadWriteLock@4 | 0x84012408 | .text | 152 | ntoskrnl/xb/rwlock.c | direct-edge reachable from runtime root |
| _PataCompleteCommand | 0x840362bc | .text | 152 | drivers/storage/ide/pciidex/chipset/pata_io.c | direct-edge reachable from runtime root |
| _TransferPacketRetryTimerDpc@16 | 0x8403ea6c | .text | 152 | drivers/storage/class/classpnp/retry.c | address-taken / callback or conservative constant root |
| _DesCryptBlock | 0x8400e438 | .text | 151 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _ClasspBuildDeviceMdl | 0x8400daa4 | .text | 151 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @KiInterruptTemplateHandler@8 | 0x84024080 | .text | 151 | ntoskrnl/ke/i386/irqobj.c | address-taken / callback or conservative constant root |
| _IoForwardIrpSynchronously@8 | 0x84019680 | .text | 151 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _RtlIntegerToChar@16 | 0x8403cc9c | .text | 150 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlImageDirectoryEntryToData@16.constprop.0 | 0x8403ca54 | .text | 150 | sdk/lib/rtl/image.c | direct-edge reachable from runtime root |
| _XeIoSynchronousFsdRequest@20 | 0x8404a3c0 | .text | 150 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ObpCaptureObjectCreateInformation@24 | 0x840329c8 | .text | 149 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _XeIoDismountVolume@4.part.0 | 0x8404a0b4 | .text | 149 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @KeSignalGateBoostPriority@4 | 0x84020fbc | .text | 149 | ntoskrnl/ke/gate.c | direct-edge reachable from runtime root |
| _RtlUpcaseUnicodeString@12 | 0x8403db18 | .text | 148 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _NxkShutdownAbortPowerRequest@0 | 0x8402f884 | .text | 148 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NtRaiseException@12 | 0x8402a09c | .text | 148 | ntoskrnl/ke/except.c | direct-edge reachable from runtime root |
| _NtWaitForSingleObjectEx@16 | 0x8402bbd4 | .text | 147 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlCaptureStackBackTrace@16 | 0x8403bee8 | .text | 147 | sdk/lib/rtl/exception.c | direct-edge reachable from runtime root |
| _KeFlushQueueApc@8 | 0x8401ebf0 | .text | 147 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _NtOpenDirectoryObject@12 | 0x84028a34 | .text | 147 | ntoskrnl/ob/obdir.c | direct-edge reachable from runtime root |
| _IopAttachDeviceToDeviceStackSafe@12 | 0x8401ad08 | .text | 146 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _ClasspAllocateReleaseQueueIrp | 0x8400da10 | .text | 146 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _NxpUnlink | 0x8403015c | .text | 145 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| @KiTrap09Handler@4 | 0x84025ab8 | .text | 145 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @KiTrap11Handler@4 | 0x840260cc | .text | 145 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _XeNtReleaseMutant@8 | 0x8404c97c | .text | 145 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IopStartNextPacketByKey@12 | 0x8401d6c4 | .text | 144 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _NxkPageSupplyTakeRun | 0x8402f22c | .text | 144 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| @KiTrap0AHandler@4 | 0x84025b4c | .text | 144 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @KiTrap0BHandler@4 | 0x84025bdc | .text | 144 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @KiTrap0CHandler@4 | 0x84025c6c | .text | 144 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| @KiTrap0FHandler@4 | 0x84025f80 | .text | 144 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _NxkMmSetPersistentPages | 0x8402efb8 | .text | 144 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalpPCIConfig@24 | 0x84017448 | .text | 144 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxkAllocateDevNode | 0x84074dec | INIT | 144 | ntoskrnl/xb/devnode.c | direct-edge reachable from runtime root |
| @ExfWaitForRundownProtectionRelease@4 | 0x84012df8 | .text | 143 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _AtaCtrlSetTransferMode | 0x840042bc | .text | 143 | drivers/storage/ide/pciidex/fdo.c | address-taken / callback or conservative constant root |
| _XeIoCreateFile@40 | 0x84049f04 | .text | 143 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoFreeIrp@4 | 0x84019864 | .text | 143 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| @KiInsertTimerTable@8 | 0x84023e7c | .text | 143 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _ObpIncrementHandleDataBase@12.constprop.0 | 0x84033c88 | .text | 142 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _NtOpenSymbolicLinkObject@12 | 0x84028ac8 | .text | 142 | ntoskrnl/ob/oblink.c | direct-edge reachable from runtime root |
| _KeAlertResumeThread@4 | 0x8401dc68 | .text | 142 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _PciAddDevice@8 | 0x84036fe0 | .text | 141 | drivers/bus/pci/pci.c | address-taken / callback or conservative constant root |
| _NxpReclaimEmptyBucketPages | 0x840300cc | .text | 141 | ntoskrnl/xb/mm/pool.c | direct-edge reachable from runtime root |
| _KeSuspendThread@4 | 0x8402117c | .text | 141 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _ExpLockHandleTableEntry@8 | 0x840132bc | .text | 140 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _VidResetDisplay@4.constprop.0 | 0x84045ca4 | .text | 140 | drivers/base/bootvid/console.c | direct-edge reachable from runtime root |
| _XeNtCreateFile@36 | 0x8404b0d8 | .text | 140 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _AtaPortEnumeratePort | 0x84006238 | .text | 139 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _KiInitializeContextThread@20.constprop.0 | 0x84023a34 | .text | 139 | ntoskrnl/ke/i386/thrdini.c | direct-edge reachable from runtime root |
| _RtlAppendUnicodeToString@8 | 0x8403be54 | .text | 138 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _OffsetToCluster | 0x840350f4 | .text | 137 | drivers/filesystems/vfatfs/rw.c | direct-edge reachable from runtime root |
| _XeNtOpenFile@24 | 0x8404bc88 | .text | 137 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ObpInsertEntryDirectory@12 | 0x84033d18 | .text | 137 | ntoskrnl/ob/obdir.c | direct-edge reachable from runtime root |
| _KeInitializeMutant@8 | 0x8401f168 | .text | 137 | ntoskrnl/ke/mutex.c | direct-edge reachable from runtime root |
| _KeRundownQueue@4 | 0x84020380 | .text | 137 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| __atoi64 | 0x8407578c | INIT | 137 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _BitBltPalette | 0x84072228 | INIT | 136 | ntoskrnl/inbv/bootanim.c | direct-edge reachable from runtime root |
| _IopStartNextPacket@8 | 0x8401d63c | .text | 136 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _TransferPacketQueueRetryDpc | 0x8403e9e4 | .text | 136 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlClearBits@12 | 0x8403c088 | .text | 136 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _RtlSetBits@12 | 0x8403cf7c | .text | 136 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _HalAllocateCommonBuffer@16 | 0x840157ec | .text | 135 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _CdromInitDevice@4 | 0x8400acac | .text | 135 | drivers/storage/class/nxcdrom/nxcdrom.c | address-taken / callback or conservative constant root |
| _KiTrap08Handler | 0x84025a30 | .text | 134 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _VfatFlushWriteThrough | 0x8404302c | .text | 134 | drivers/filesystems/vfatfs/flush.c | direct-edge reachable from runtime root |
| _NxpPhyReadReg | 0x8402fe90 | .text | 134 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _FsdDosDateTimeToSystemTime.isra.0 | 0x840155b8 | .text | 134 | drivers/filesystems/vfatfs/dir.c | direct-edge reachable from runtime root |
| _XbSgRelease | 0x84046838 | .text | 134 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeInterruptGetShadow.lto_priv.0 | 0x84049d9c | .text | 133 | ntoskrnl/xb/interrupt.c | direct-edge reachable from runtime root |
| _PataEnableInterrupts | 0x84036354 | .text | 133 | drivers/storage/ide/pciidex/chipset/pata_generic.c | address-taken / callback or conservative constant root |
| _vfatDestroyFCB | 0x8404f0cc | .text | 133 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _PspSystemThreadStartup@8 | 0x8403aa08 | .text | 133 | ntoskrnl/ps/thread.c | address-taken / callback or conservative constant root |
| _NtSetIoCompletion@20 | 0x8402b464 | .text | 132 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| _vfatReleaseFCB | 0x84050738 | .text | 131 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _BusGetData@20 | 0x840097b8 | .text | 131 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _NxPoolPagesSetMovable | 0x8402d328 | .text | 131 | ntoskrnl/xb/mm/poolpages.c | direct-edge reachable from runtime root |
| _RtlAppendUnicodeStringToString@8 | 0x8403bdd0 | .text | 131 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _IoFreeMdl@4 | 0x84019aa0 | .text | 131 | ntoskrnl/io/iomgr/iomdl.c | direct-edge reachable from runtime root |
| _VfatReadWritePartialCompletion@12 | 0x840446f8 | .text | 130 | drivers/filesystems/vfatfs/blockdev.c | address-taken / callback or conservative constant root |
| _NxpPhyUpdateLinkState | 0x8402ff18 | .text | 130 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _IoInitializeTimer@12.constprop.0 | 0x84019db0 | .text | 130 | ntoskrnl/io/iomgr/iotimer.c | direct-edge reachable from runtime root |
| _AtaDeviceLogEvent.lto_priv.0 | 0x84004530 | .text | 130 | drivers/storage/ide/atapi/dev_error.c | direct-edge reachable from runtime root |
| _XeObjectTypeToInternal | 0x8404d62c | .text | 130 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlNtStatusToDosError@4 | 0x8403ce50 | .text | 130 | sdk/lib/rtl/error.c | direct-edge reachable from runtime root |
| _XeObOpenObjectByName@16 | 0x8404d1e8 | .text | 130 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _VidSolidColorFill@20 | 0x84045d30 | .text | 129 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _NxpPhyWriteReg.constprop.0 | 0x8402ffd8 | .text | 129 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _AtaFdoFindDeviceByPath.constprop.0 | 0x840060b0 | .text | 129 | drivers/storage/ide/atapi/fdo.c | direct-edge reachable from runtime root |
| _IoCancelIrp@4 | 0x84018f48 | .text | 129 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _AvSetDisplayMode@24 | 0x84009334 | .text | 128 | hal/halx86/xbox/av.c | direct-edge reachable from runtime root |
| _KeRemoveQueueApc@4 | 0x840200f8 | .text | 128 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _IopParseFile@40 | 0x8401d198 | .text | 128 | ntoskrnl/io/iomgr/file.c | address-taken / callback or conservative constant root |
| _KeReleaseSemaphore@16 | 0x8401f924 | .text | 128 | ntoskrnl/ke/semphobj.c | direct-edge reachable from runtime root |
| _AtaReqThawQueue | 0x84008f14 | .text | 127 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _RtlCopyUnicodeString@8.part.0 | 0x8403c2a0 | .text | 126 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| @HalpEndSoftwareInterrupt2@8 | 0x84016c30 | .text | 126 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _RtlStringCbPrintfExA.constprop.0 | 0x84075038 | INIT | 126 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @ObpSetPermanentObject@8.constprop.0 | 0x84035050 | .text | 126 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _XeIoCreateSymbolicLink@8 | 0x84049f94 | .text | 126 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExReferenceCallBackBlock@4 | 0x84012348 | .text | 125 | ntoskrnl/ex/callback.c | direct-edge reachable from runtime root |
| _PciIdePreparePrdTable | 0x84037184 | .text | 124 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _WriteCluster | 0x84046054 | .text | 124 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _HalpValidPCISlot@8 | 0x84017ad4 | .text | 123 | hal/halx86/legacy/bus/pcibus.c | direct-edge reachable from runtime root |
| _AtaReqRemovePortRequest | 0x84008418 | .text | 122 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NtSuspendThread@8 | 0x8402b9ec | .text | 122 | ntoskrnl/ps/state.c | direct-edge reachable from runtime root |
| _XeKeQueryPerformanceCounter@0 | 0x8404a74c | .text | 122 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _InbvUpdateProgressBar@4 | 0x840745a0 | INIT | 121 | ntoskrnl/inbv/inbv.c | direct-edge reachable from runtime root |
| _HalpTranslateIsaBusAddress@24 | 0x840179b4 | .text | 121 | hal/halx86/legacy/bus/isabus.c | address-taken / callback or conservative constant root |
| _HalpAllocateArray@4 | 0x84016500 | .text | 121 | hal/halx86/legacy/bus/bushndlr.c | direct-edge reachable from runtime root |
| _HalpDismissIrq15Level@12 | 0x84016a3c | .text | 120 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _IoGetStackLimits@8 | 0x84019cb8 | .text | 120 | ntoskrnl/io/iomgr/util.c | direct-edge reachable from runtime root |
| _HalpDismissIrq15@12 | 0x840169c4 | .text | 119 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _KiDispatchExceptionFromTrapFrame@32 | 0x84023130 | .text | 119 | ntoskrnl/ke/i386/exp.c | direct-edge reachable from runtime root |
| _KeInsertByKeyDeviceQueue@12 | 0x8401f2e0 | .text | 118 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _FsRtlWorkerThread@4 | 0x840151f4 | .text | 117 | ntoskrnl/fsrtl/stackovf.c | address-taken / callback or conservative constant root |
| _rc4_crypt | 0x8404e5e0 | .text | 117 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _VfatFlushFile.lto_priv.0 | 0x84042e1c | .text | 117 | drivers/filesystems/vfatfs/flush.c | direct-edge reachable from runtime root |
| _IoStartPacket@16.constprop.0 | 0x8401a558 | .text | 117 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IopCleanupAfterException@16 | 0x8401ad9c | .text | 117 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _KeRemoveByKeyDeviceQueue@8 | 0x8401f9a4 | .text | 117 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _FsRtlStackOverflowRead@4 | 0x84015180 | .text | 116 | ntoskrnl/fsrtl/stackovf.c | address-taken / callback or conservative constant root |
| _RtlOemStringToUnicodeString@12.constprop.0 | 0x8403ced4 | .text | 116 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _NxvProtectToPte.lto_priv.0 | 0x840305e0 | .text | 116 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _IoCreateFile@56.constprop.0 | 0x84019384 | .text | 115 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _ClassDeviceControlDispatch@8 | 0x8400b710 | .text | 115 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _XdvdDispatchSetInformation@8 | 0x84048e10 | .text | 115 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _PspReapRoutine@4 | 0x8403a994 | .text | 115 | ntoskrnl/ps/kill.c | address-taken / callback or conservative constant root |
| @KiActivateWaiterQueue@4 | 0x840224bc | .text | 115 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| _MmUnmapLockedPages@8 | 0x84027b50 | .text | 115 | ntoskrnl/mm/ARM3/mdlsup.c | direct-edge reachable from runtime root |
| _NxkPageSupplyPin | 0x8402f0dc | .text | 114 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _PataPioDataOut | 0x8403665c | .text | 114 | drivers/storage/ide/pciidex/chipset/pata_io.c | direct-edge reachable from runtime root |
| _HalpDismissIrq07Level@12 | 0x84016878 | .text | 114 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _ClassSendIrpSynchronous@8 | 0x8400d418 | .text | 114 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _XeApcKernelTrampoline@20 | 0x84049728 | .text | 114 | ntoskrnl/xb/xbe.c | address-taken / callback or conservative constant root |
| _KeStackAttachProcess@8 | 0x84021054 | .text | 114 | ntoskrnl/ke/procobj.c | direct-edge reachable from runtime root |
| _BootAGPBUSInitialization | 0x840722b0 | INIT | 113 | Unavailable / LTO or assembly | only direct-edge INIT reachable |
| _HalpDismissIrq07@12 | 0x84016804 | .text | 113 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _RtlPrefixUnicodeString@12.constprop.0 | 0x84074fc4 | INIT | 113 | sdk/lib/rtl/unicode.c | only direct-edge INIT reachable |
| _KeAlertThread@8 | 0x8401dcf8 | .text | 113 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _NxpPushHead | 0x8403005c | .text | 111 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _XcpShaStore | 0x840479c8 | .text | 111 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _KiConnectVectorToInterrupt@8 | 0x8402286c | .text | 111 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _HalReadSMBusValue@16 | 0x84015e10 | .text | 111 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _MmGetPhysicalAddress@4 | 0x840270cc | .text | 111 | ntoskrnl/xb/mm/fault.c | direct-edge reachable from runtime root |
| _KePulseEvent@12 | 0x8401f58c | .text | 111 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| _ExAcquireReadWriteLockShared@4 | 0x840110f4 | .text | 110 | ntoskrnl/xb/rwlock.c | direct-edge reachable from runtime root |
| _AtaReqCompleteReadCapacity.lto_priv.0 | 0x84007adc | .text | 110 | drivers/storage/ide/atapi/satl.c | address-taken / callback or conservative constant root |
| _XeNamedObjectRoot | 0x8404aef4 | .text | 110 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NxvEnsureInit.lto_priv.0 | 0x840304cc | .text | 110 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _XeObReferenceObjectByPointer@8 | 0x8404d55c | .text | 110 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _PataPioDataIn | 0x840365ec | .text | 109 | drivers/storage/ide/pciidex/chipset/pata_io.c | direct-edge reachable from runtime root |
| _HalpXboxPowerAction.lto_priv.0 | 0x84017bd0 | .text | 109 | hal/halx86/xbox/reboot.c | direct-edge reachable from runtime root |
| _HalGetBusDataByOffset@24.constprop.0 | 0x84015a3c | .text | 109 | hal/halx86/legacy/bussupp.c | direct-edge reachable from runtime root |
| _XeKeConnectInterrupt@4 | 0x8404a458 | .text | 108 | ntoskrnl/xb/interrupt.c | direct-edge reachable from runtime root |
| _HalpDismissIrq13Level@12 | 0x84016958 | .text | 108 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _HalpDispatchInterrupt2 | 0x84016b80 | .text | 108 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _AtaFdoDeviceListInsert.constprop.0 | 0x84006044 | .text | 108 | drivers/storage/ide/atapi/fdo.c | direct-edge reachable from runtime root |
| @ExTimedWaitForUnblockPushLock@12.constprop.0 | 0x840127c8 | .text | 108 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _KiRaiseException@20 | 0x840243d4 | .text | 108 | ntoskrnl/ke/except.c | direct-edge reachable from runtime root |
| _ExpTimerDpcRoutine@16 | 0x840134b0 | .text | 107 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpDismissIrq13@12 | 0x840168ec | .text | 107 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _IopAllocateIrpMustSucceed@4 | 0x8401ac9c | .text | 107 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| @KiSelectNextThread@4 | 0x8402474c | .text | 107 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _RtlStringCbPrintfA.lto_priv.0.lto_priv.0, _RtlStringCbPrintfA.lto_priv.1.lto_priv.0 | 0x8403d05c | .text | 106 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ExInitializeResourceLite@4 | 0x84011ee4 | .text | 106 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _ExInitializeRundownProtectionCacheAware@8 | 0x84011f50 | .text | 106 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _NxkMmQueryRestored | 0x8402ee24 | .text | 106 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _CountAvailableClusters | 0x8400e100 | .text | 106 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _VfatGetStandardInformation | 0x84043174 | .text | 106 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _RtlGetCallersAddress@8 | 0x8403c984 | .text | 106 | sdk/lib/rtl/i386/except.c | direct-edge reachable from runtime root |
| _ClassReleaseQueueCompletion@12 | 0x8400d26c | .text | 106 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _ExpAllocateMidLevelTable@12.constprop.0 | 0x84012fd4 | .text | 106 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _IopTimerDispatch@16 | 0x8401d820 | .text | 106 | ntoskrnl/io/iomgr/iotimer.c | address-taken / callback or conservative constant root |
| _rc4_init | 0x8404e658 | .text | 105 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KiIdleLoop | 0x840239c8 | .text | 105 | ntoskrnl/ke/i386/thrdini.c | only direct-edge INIT reachable |
| @XeInterlockedPushEntrySList@8 | 0x84049cf8 | .text | 105 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _HalpDismissIrqLevel@12 | 0x84016b18 | .text | 104 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _XeResolveOrdinal.lto_priv.0 | 0x8404d928 | .text | 104 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlCreateUnicodeString@8 | 0x8403c320 | .text | 103 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _AtaReqSetFixedSenseData | 0x84008854 | .text | 103 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NxkShutdownNotifications@0 | 0x8402f918 | .text | 103 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoCreateSymbolicLink@8 | 0x8401952c | .text | 103 | ntoskrnl/io/iomgr/symlink.c | direct-edge reachable from runtime root |
| _mbtowc | 0x8404e548 | .text | 103 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlIntegerToUnicodeString@12 | 0x8403cd34 | .text | 102 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _NxvDecommitRange | 0x84030464 | .text | 102 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| @HalpApcInterrupt2ndEntry@4 | 0x8401657c | .text | 101 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _HalGetInterruptVector@24 | 0x84015aac | .text | 101 | hal/halx86/legacy/bussupp.c | direct-edge reachable from runtime root |
| _ClasspInitializeTimer | 0x8400db3c | .text | 101 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ExInitializeNPagedLookasideList@28.constprop.0 | 0x84011e30 | .text | 101 | ntoskrnl/ex/lookas.c | direct-edge reachable from runtime root |
| _NtResumeThread@8 | 0x8402a838 | .text | 101 | ntoskrnl/ps/state.c | direct-edge reachable from runtime root |
| _HaliTranslateBusAddress@24 | 0x84016490 | .text | 100 | hal/halx86/legacy/bussupp.c | address-taken / callback or conservative constant root |
| _HalpDismissIrqGeneric@12 | 0x84016ab4 | .text | 100 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _ObpFreeObjectNameBuffer@4 | 0x84033920 | .text | 100 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _ResolveDriver.lto_priv.0 | 0x84074f30 | INIT | 100 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _KeRemoveQueueDpc@4 | 0x84020178 | .text | 100 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| _PmWritableAlias | 0x840393e4 | .text | 99 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalpReadPCIConfig@20 | 0x840176b8 | .text | 99 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| _ClasspTimerTick@16 | 0x8400deb4 | .text | 99 | drivers/storage/class/classpnp/autorun.c | address-taken / callback or conservative constant root |
| _XeNtPulseEvent@8 | 0x8404bee8 | .text | 99 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _MmChangeKernelResourceSectionProtection@4 | 0x84026d08 | .text | 99 | ntoskrnl/mm/ARM3/sysldr.c | direct-edge reachable from runtime root |
| _FsRtlNotifyInitializeSync@4 | 0x8401508c | .text | 98 | ntoskrnl/fsrtl/notify.c | direct-edge reachable from runtime root |
| _AtaReqDeviceQueueCancelIo@8 | 0x84007f5c | .text | 98 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| @KiInterruptDispatch@8 | 0x8402401c | .text | 98 | ntoskrnl/ke/i386/irqobj.c | address-taken / callback or conservative constant root |
| _IopDeleteDriver@4 | 0x8401b9ac | .text | 98 | ntoskrnl/io/iomgr/driver.c | address-taken / callback or conservative constant root |
| _KeRevertToUserAffinityThread@0 | 0x8402031c | .text | 98 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _RtlGetVersion@4.constprop.0 | 0x8403c9f0 | .text | 97 | ntoskrnl/rtl/misc.c | direct-edge reachable from runtime root |
| _NxkIdeFinishRequest.constprop.0 | 0x8402e77c | .text | 97 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ClasspSendSynchronousCompletion@12 | 0x8400de50 | .text | 97 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _KeInsertQueueApc@16 | 0x8401f438 | .text | 97 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| @KiAcquireGuardedMutex@4 | 0x84022458 | .text | 97 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _KeResumeThread@4 | 0x840202b8 | .text | 97 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| @ExpOptimizePushLockList@8 | 0x840133a0 | .text | 96 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _XcpShaLoad | 0x84047968 | .text | 96 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _AtaDeviceQueueEmptyEvent | 0x840045b4 | .text | 96 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _RtlpDowncaseUnicodeChar@4 | 0x8403dff0 | .text | 96 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _IoUpdateShareAccess@8 | 0x8401a6e0 | .text | 96 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _IoRemoveShareAccess@8 | 0x8401a298 | .text | 96 | ntoskrnl/io/iomgr/file.c | direct-edge reachable from runtime root |
| _NxkMmEnsureMmioWindow | 0x8402ebb0 | .text | 95 | ntoskrnl/xb/mm/init.c | direct-edge reachable from runtime root |
| _NxMmQueryAllocationSize@4 | 0x8402cd40 | .text | 95 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _BuildEmptyResourceList.constprop.0 | 0x84073f30 | INIT | 95 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _RtlUnicodeStringToOemString@12.constprop.0 | 0x8403d7d8 | .text | 95 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _PsCreateSystemThread@28.constprop.0 | 0x84039504 | .text | 95 | ntoskrnl/ps/thread.c | direct-edge reachable from runtime root |
| _IopDereferenceVpbAndFree@4 | 0x8401bca0 | .text | 95 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| _NtDeviceIoControlFile@40 | 0x84028780 | .text | 95 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _strstr | 0x8404ee48 | .text | 95 | sdk/lib/crt/string/strstr.c | direct-edge reachable from runtime root |
| _ObReferenceProcessHandleTable@4 | 0x840325c8 | .text | 94 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _Ki386AllocateContiguousMemory@12.constprop.0 | 0x84074bcc | INIT | 93 | ntoskrnl/ke/i386/patpge.c | direct-edge reachable from runtime root |
| _XeNtFsControlFile@40 | 0x8404bbd8 | .text | 93 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlExtendedLargeIntegerDivide@16 | 0x8403c628 | .text | 93 | sdk/lib/rtl/largeint.c | direct-edge reachable from runtime root |
| @IofCallDriver@8 | 0x8401a740 | .text | 93 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _KeBoostPriorityThread@8 | 0x8401dd6c | .text | 93 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _KeForceResumeThread@4 | 0x8401ec84 | .text | 93 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _NxkShaResumedPass | 0x8402f828 | .text | 92 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _NxkIdeBindInterrupt | 0x8402e718 | .text | 92 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaChanEnableInterruptsSync | 0x840041a8 | .text | 92 | drivers/storage/ide/pciidex/fdo.c | direct-edge reachable from runtime root |
| _AtaPortOnResetNotification | 0x84006524 | .text | 92 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _HalPutScatterGatherList@12 | 0x84015db4 | .text | 92 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _IoRegisterDriverReinitialization@12.constprop.0 | 0x8401a1e0 | .text | 92 | ntoskrnl/io/iomgr/driver.c | direct-edge reachable from runtime root |
| _IoRegisterBootDriverReinitialization@12.constprop.0 | 0x840749fc | INIT | 92 | ntoskrnl/io/iomgr/driver.c | only direct-edge INIT reachable |
| _DisableWriteCache@8 | 0x8400e6b4 | .text | 92 | drivers/storage/class/disk/disk.c | address-taken / callback or conservative constant root |
| _NtWaitForMultipleObjectsEx@24 | 0x8402bab0 | .text | 92 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XcpSHAInit@4 | 0x840478cc | .text | 91 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _PataIdentifyDevice | 0x840363fc | .text | 91 | drivers/storage/ide/pciidex/chipset/pata_hw.c | address-taken / callback or conservative constant root |
| _ClassInitializeSrbLookasideList@8 | 0x8400c35c | .text | 91 | drivers/storage/class/classpnp/obsolete.c | direct-edge reachable from runtime root |
| _RtlAppendStringToString@8 | 0x8403bd74 | .text | 90 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _KeSetPriorityThread@8 | 0x84020884 | .text | 90 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| __vsnwprintf | 0x8404e4c8 | .text | 90 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _GetNextCluster | 0x840156e4 | .text | 89 | drivers/filesystems/vfatfs/fat.c | direct-edge reachable from runtime root |
| _vfatAttachFCBToFileObject | 0x8404ef88 | .text | 89 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _NtMakeTemporaryObject@4 | 0x840289d8 | .text | 89 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _XeIoQueryFileInformation@20 | 0x8404a194 | .text | 89 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeTestAlertThread@4 | 0x84021258 | .text | 89 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| __swprintf | 0x8404e414 | .text | 89 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalTranslateBusAddress@24 | 0x84016078 | .text | 88 | hal/halx86/legacy/bussupp.c | direct-edge reachable from runtime root |
| _RtlpUpcaseUnicodeChar@4 | 0x8403e154 | .text | 88 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| @XeInterlockedPopEntrySList@4 | 0x84049ca0 | .text | 88 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExpLookupHandleTableEntry@8 | 0x84013348 | .text | 87 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _NxMmCreateKernelStack@8 | 0x8402c924 | .text | 87 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _NxkPageSupplyTakeAny@4 | 0x8402f1d4 | .text | 87 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _IoInitializeIrp@12 | 0x84019d30 | .text | 87 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _sprintf | 0x8404e6c4 | .text | 87 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @ExfReleaseRundownProtectionEx@8 | 0x84012cd8 | .text | 86 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _BnReduce | 0x84009604 | .text | 86 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| @KiSwapContextEntry@8 | 0x84024bb4 | .text | 86 | ntoskrnl/ke/i386/thrdini.c | direct-edge reachable from runtime root |
| _AtaSleep | 0x84009078 | .text | 86 | drivers/storage/ide/pciidex/pciidex.c | direct-edge reachable from runtime root |
| _PartMgrReadWrite@8 | 0x8403620c | .text | 86 | drivers/storage/partmgr/partmgr.c | address-taken / callback or conservative constant root |
| _XeRtlEnterCriticalSection@4 | 0x8404d99c | .text | 86 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeSetSystemAffinityThread@4 | 0x840208e0 | .text | 86 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| __vsnprintf | 0x8404e470 | .text | 86 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| __strupr | 0x840758b4 | INIT | 86 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| __snprintf | 0x8407585c | INIT | 86 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NtClearEvent@4 | 0x84028038 | .text | 85 | ntoskrnl/ex/event.c | direct-edge reachable from runtime root |
| _NxMmDeleteKernelStack@8 | 0x8402c97c | .text | 85 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _HalpWritePCIConfig@20 | 0x84017b50 | .text | 85 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| _RtlpStringVPrintfWorkerW@20.constprop.0 | 0x8403e0fc | .text | 85 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlStringCchPrintfA.lto_priv.0, _RtlStringCchPrintfA.lto_priv.1 | 0x8403d100 | .text | 85 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlAnsiCharToUnicodeChar@4 | 0x8403bc40 | .text | 85 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _NxkEepromLoad | 0x8402e518 | .text | 84 | ntoskrnl/xb/eeprom.c | direct-edge reachable from runtime root |
| _SetPixel | 0x8403e474 | .text | 84 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _HalPutDmaAdapter@4 | 0x84015d60 | .text | 84 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| __SEH3$_GetFilterResult.constprop.0 | 0x8404e2b4 | .text | 84 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _InbvSolidColorFill@20.constprop.0 | 0x840181d0 | .text | 84 | ntoskrnl/inbv/inbv.c | direct-edge reachable from runtime root |
| @ObfDereferenceObject@4 | 0x8403274c | .text | 84 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _RtlUpcaseUnicodeToMultiByteN@20 | 0x8403dbac | .text | 84 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _XeNtCreateTimer@12 | 0x8404b368 | .text | 84 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoBuildSynchronousFsdRequest@28 | 0x84018ef4 | .text | 84 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _ObpReapObject@4 | 0x84034f5c | .text | 84 | ntoskrnl/ob/oblife.c | address-taken / callback or conservative constant root |
| _NxkPageSupplyReturn@4 | 0x8402f150 | .text | 83 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _AddArcChild.constprop.0 | 0x84071f08 | INIT | 83 | ntoskrnl/xb/nxldr-entry.c | only direct-edge INIT reachable |
| _XePsCreateSystemThread@20 | 0x8404d750 | .text | 83 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtCreateIoCompletion@16 | 0x8404b164 | .text | 83 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeInsertDeviceQueue@8 | 0x8401f358 | .text | 83 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _KeIpiGenericCall@8 | 0x84074b5c | INIT | 83 | ntoskrnl/ke/ipi.c | direct-edge reachable from runtime root |
| _XcpBlockCrypt@20 | 0x84046b98 | .text | 82 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _PataChannelIsr@8 | 0x84036268 | .text | 82 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _RtlStringCchPrintfExW.constprop.0 | 0x8403d1fc | .text | 82 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoQueueThreadIrp@4 | 0x84019e6c | .text | 82 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _KeRemoveDeviceQueue@4 | 0x8401fa1c | .text | 82 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _HalReadSMCTrayState@8 | 0x84015e80 | .text | 81 | hal/halx86/xbox/hal.c | direct-edge reachable from runtime root |
| _HalEnableSystemInterrupt@12 | 0x840158e8 | .text | 81 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _AtaDeviceQueueEvent | 0x84004614 | .text | 81 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _XePsQueryStatistics@4 | 0x8404d8d4 | .text | 81 | ntoskrnl/xb/psstats.c | direct-edge reachable from runtime root |
| _IopFreeMiniPacket@4 | 0x8401c348 | .text | 81 | ntoskrnl/io/iomgr/iocomp.c | direct-edge reachable from runtime root |
| _NxMmIsAddressValid@4 | 0x8402cba8 | .text | 80 | ntoskrnl/xb/mm/iospace.c | direct-edge reachable from runtime root |
| _NxkDeriveKey.lto_priv.0 | 0x8402e4c8 | .text | 80 | ntoskrnl/xb/titlekeys.c | direct-edge reachable from runtime root |
| _KeSetPriorityProcess@8 | 0x84020834 | .text | 80 | ntoskrnl/xb/procobj.c | direct-edge reachable from runtime root |
| _IsThereAChildOpened.lto_priv.0 | 0x8401dac4 | .text | 80 | drivers/filesystems/vfatfs/finfo.c | direct-edge reachable from runtime root |
| _IoStartNextPacket@8 | 0x8401a508 | .text | 80 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IopUpdateOperationCount.lto_priv.0.lto_priv.0, _IopUpdateOperationCount.lto_priv.1.lto_priv.0 | 0x8401d994 | .text | 80 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeRemoveEntryDeviceQueue@8 | 0x8401fa70 | .text | 80 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _VfatGetUserBuffer | 0x840431e0 | .text | 79 | drivers/filesystems/vfatfs/misc.c | direct-edge reachable from runtime root |
| _RtlUpperString@8 | 0x8403dc18 | .text | 79 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _CcPinRead@24.constprop.0 | 0x8400a198 | .text | 79 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _CdromReadWriteVerification@8 | 0x8400ad34 | .text | 79 | drivers/storage/class/nxcdrom/nxcdrom.c | address-taken / callback or conservative constant root |
| _XdvdDispatchDeviceControl@8 | 0x84047f4c | .text | 79 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _XeNtReadFile@32 | 0x8404c8ec | .text | 79 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtWriteFile@32 | 0x8404cc60 | .text | 79 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| __SEH3$_Unregister | 0x8404e31c | .text | 79 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _vfatSplitPathName | 0x84050a08 | .text | 78 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| @KfLowerIrql@4 | 0x840223cc | .text | 78 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _Mmi386MakeKernelPageTableGlobal | 0x84027bc4 | .text | 77 | ntoskrnl/mm/i386/page.c | direct-edge reachable from runtime root |
| _NxRemoveRegistration | 0x8402d3ac | .text | 77 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeNtCreateDirectoryObject@8 | 0x8404af98 | .text | 77 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtOpenDirectoryObject@8 | 0x8404bc38 | .text | 77 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtOpenSymbolicLinkObject@8 | 0x8404bd14 | .text | 77 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ObpChargeQuotaForObject@12 | 0x84032b90 | .text | 77 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _wctomb | 0x84050b8c | .text | 77 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _BnDoubleMod | 0x840093ec | .text | 76 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _NxkIdeIsr@8 | 0x8402e7e0 | .text | 76 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _vfatNameHash | 0x840502b8 | .text | 76 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _AtaReqPortQueueListDispatchNextRequest.lto_priv.0 | 0x8400838c | .text | 76 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _NxkIdeStartTimer.constprop.0 | 0x8402e968 | .text | 76 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeIoQueryVolumeInformation@20 | 0x8404a1f0 | .text | 76 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExInitializeReadWriteLock@4 | 0x84011e98 | .text | 75 | ntoskrnl/xb/rwlock.c | direct-edge reachable from runtime root |
| _AtaReadWriteCommand.lto_priv.0 | 0x84007a90 | .text | 75 | drivers/storage/ide/atapi/satl.c | direct-edge reachable from runtime root |
| _RtlUnicodeToMultiByteN@20 | 0x8403d838 | .text | 75 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _streamout_astring | 0x8404ed64 | .text | 75 | sdk/lib/crt/printf/streamout.c | direct-edge reachable from runtime root |
| _streamout_wstring | 0x8404edfc | .text | 75 | sdk/lib/crt/printf/streamout.c | direct-edge reachable from runtime root |
| _ExMapHandleToPointer@8 | 0x84012028 | .text | 74 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| @KiDebugHandler@16 | 0x84022980 | .text | 74 | ntoskrnl/ke/i386/traphdlr.c | direct-edge reachable from runtime root |
| _ExAcquireReadWriteLockExclusive@4 | 0x840110a8 | .text | 74 | ntoskrnl/xb/rwlock.c | direct-edge reachable from runtime root |
| _HalpGrowArray@8 | 0x84017110 | .text | 74 | hal/halx86/legacy/bus/bushndlr.c | direct-edge reachable from runtime root |
| _NxpPhyClearLock.lto_priv.0 | 0x8402fe44 | .text | 74 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _KeSynchronizeExecution@12 | 0x8402120c | .text | 74 | ntoskrnl/ke/i386/irqobj.c | direct-edge reachable from runtime root |
| _XobIsTitleType | 0x8404e000 | .text | 74 | ntoskrnl/xb/obcreate.c | direct-edge reachable from runtime root |
| _IopLockFileObject.constprop.0 | 0x8401c42c | .text | 73 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IopLockFileObject.constprop.1 | 0x8401c478 | .text | 73 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlpHandleDpcStackException@16 | 0x8403e0b0 | .text | 73 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _IoCreateDevice@28 | 0x84019338 | .text | 73 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IopDeleteIoCompletion@4 | 0x8401bc28 | .text | 73 | ntoskrnl/io/iomgr/iocomp.c | address-taken / callback or conservative constant root |
| _KiCheckForKernelApcDelivery@0 | 0x840226e4 | .text | 73 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _DesPermute | 0x8400e5c8 | .text | 72 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _IopUpdateTransferCount.lto_priv.0, _IopUpdateTransferCount.lto_priv.1 | 0x8401d9e4 | .text | 72 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _MiSetSystemCodeProtection@12 | 0x84074cf0 | INIT | 72 | ntoskrnl/mm/ARM3/sysldr.c | direct-edge reachable from runtime root |
| _BnSubtract | 0x8400965c | .text | 71 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _NxkIdeTimeout.constprop.0 | 0x8402e9b4 | .text | 71 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeIoStartNextPacketByKey@8 | 0x8404a298 | .text | 71 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NtUserIoApcDispatcher@12 | 0x8402ba68 | .text | 71 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _KeInitializeQueue@8 | 0x8401f220 | .text | 71 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| _FsRtlDoesNameContainWildCards@4 | 0x84014cd0 | .text | 70 | ntoskrnl/fsrtl/name.c | direct-edge reachable from runtime root |
| _AllocateDevNode.isra.0 | 0x84071f9c | INIT | 70 | ntoskrnl/xb/devtree.c | direct-edge reachable from runtime root |
| _XeKeInitializeApc@28 | 0x8404a508 | .text | 70 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeInsertHeadQueue@8 | 0x8401f3ac | .text | 70 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| _NxkMmDonateHeapPages | 0x8402eb68 | .text | 69 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _KiThreadStartup@0 | 0x84024e7c | .text | 69 | ntoskrnl/ke/i386/thrdini.c | address-taken / callback or conservative constant root |
| _RtlInitUnicodeString@8 | 0x8403cc54 | .text | 69 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _XeApcRundownTrampoline@4 | 0x8404979c | .text | 69 | ntoskrnl/xb/xbe.c | address-taken / callback or conservative constant root |
| _XeIoDismountVolumeByName@4 | 0x8404a14c | .text | 69 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IopCleanupFailedIrp@12 | 0x8401ae14 | .text | 69 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _KeQueryBasePriorityThread@4 | 0x8401f5fc | .text | 69 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _KeInsertQueue@8 | 0x8401f3f4 | .text | 68 | ntoskrnl/ke/queue.c | direct-edge reachable from runtime root |
| _NxMmMapIoSpace@12 | 0x8402cbf8 | .text | 67 | ntoskrnl/xb/mm/iospace.c | direct-edge reachable from runtime root |
| _NxkPageSupplyCanPin | 0x8402f048 | .text | 67 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcHMAC@28 | 0x8404697c | .text | 67 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcBlockCryptCBC@28 | 0x840468f8 | .text | 67 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ClassFindModePage@16.constprop.0 | 0x8400bf7c | .text | 67 | drivers/storage/class/classpnp/class.c | direct-edge reachable from runtime root |
| _PmChecksum.constprop.0 | 0x8403934c | .text | 67 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlMultiByteToUnicodeN@20 | 0x8403cdf8 | .text | 67 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _NxvFreePageAtPte | 0x84030560 | .text | 67 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _XeNtSetTimerEx@32 | 0x8404cc1c | .text | 67 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtWriteFileGather@32 | 0x8404ccb0 | .text | 67 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RawCompletionRoutine@12 | 0x8403abd4 | .text | 67 | ntoskrnl/io/iomgr/rawfs.c | address-taken / callback or conservative constant root |
| _IoGetDriverObjectExtension@8 | 0x84019bb4 | .text | 67 | ntoskrnl/io/iomgr/driver.c | direct-edge reachable from runtime root |
| @ExfReleaseRundownProtection@4 | 0x84012c94 | .text | 66 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _IdeInterrupt@0 | 0x84017ea8 | .text | 66 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _NxkIdeStartNext.constprop.0 | 0x8402e888 | .text | 66 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalWriteSMBusValue@16 | 0x840160d0 | .text | 66 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlMapGenericMask@8 | 0x8403cdb4 | .text | 66 | sdk/lib/rtl/access.c | direct-edge reachable from runtime root |
| _wcsstr | 0x8407593c | INIT | 66 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @ExfReleasePushLockExclusive@4 | 0x84012b94 | .text | 65 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| @HalpDispatchInterrupt2ndEntry@4 | 0x84016bec | .text | 65 | hal/halx86/pic/pic.c | address-taken / callback or conservative constant root |
| _RtlInitAnsiString@8 | 0x8403cc10 | .text | 65 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _AtaReqGetTagForRequest.lto_priv.0 | 0x84008348 | .text | 65 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _NxvAllocRegion | 0x8403025c | .text | 65 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _XcpSHAUpdate@12 | 0x84047928 | .text | 64 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCIReadUshortType1@16 | 0x84017558 | .text | 64 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCIWriteUshortType1@16 | 0x84017678 | .text | 64 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCISynchronizeType1@16 | 0x840175b8 | .text | 64 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| _AddMd.constprop.0 | 0x84071f5c | INIT | 64 | ntoskrnl/xb/nxldr-entry.c | only direct-edge INIT reachable |
| _XeNtReadFileScatter@32 | 0x8404c93c | .text | 64 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlEqualString@12 | 0x8403c580 | .text | 64 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _RtlEqualUnicodeString@12 | 0x8403c5c0 | .text | 64 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _IoReuseIrp@8.constprop.0 | 0x8401a2f8 | .text | 63 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _IoAcquireRemoveLockEx@20.constprop.0 | 0x84018600 | .text | 63 | ntoskrnl/io/iomgr/remlock.c | direct-edge reachable from runtime root |
| _MmAllocateContiguousMemorySpecifyCache@32.constprop.0 | 0x840269fc | .text | 63 | ntoskrnl/mm/ARM3/contmem.c | direct-edge reachable from runtime root |
| _RtlImageRvaToVa@16.constprop.0 | 0x8403cbd0 | .text | 63 | sdk/lib/rtl/image.c | direct-edge reachable from runtime root |
| _XeRtlTryEnterCriticalSection@4 | 0x8404da9c | .text | 63 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ExAllocatePoolWithQuotaTag@12 | 0x84011568 | .text | 63 | ntoskrnl/xb/mm/pool.c | direct-edge reachable from runtime root |
| _IoAllocateWorkItem@4 | 0x84018968 | .text | 63 | ntoskrnl/io/iomgr/iowork.c | direct-edge reachable from runtime root |
| _IoStartTimer@4 | 0x8401a5d0 | .text | 63 | ntoskrnl/io/iomgr/iotimer.c | direct-edge reachable from runtime root |
| _ExDereferenceCallBackBlock@8 | 0x84011bb4 | .text | 62 | ntoskrnl/ex/callback.c | direct-edge reachable from runtime root |
| _XcpDESKeyParity@8 | 0x84046cf0 | .text | 62 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _HalpPCIReadUcharType1@16 | 0x840174d8 | .text | 62 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCIReadUlongType1@16 | 0x84017518 | .text | 62 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCIWriteUcharType1@16 | 0x840175f8 | .text | 62 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpPCIWriteUlongType1@16 | 0x84017638 | .text | 62 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterruptLevel2 | 0x840173b8 | .text | 62 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _IopUnlockFileObject.lto_priv.0.lto_priv.0, _IopUnlockFileObject.lto_priv.1.lto_priv.0, _IopUnlockFileObject.lto_priv.2, _IopUnlockFileObject.lto_priv.3.lto_priv.0 | 0x8401d954 | .text | 62 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeBugCheckUnicodeToAnsi@12 | 0x8401de28 | .text | 62 | ntoskrnl/ke/bug.c | address-taken / callback or conservative constant root |
| _ExpAllocateTablePagedPool@8 | 0x84013040 | .text | 61 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| @ExReleaseFastMutex@4 | 0x840123c8 | .text | 61 | ntoskrnl/ex/fmutex.c | direct-edge reachable from runtime root |
| _AtaReqPreparePrdTable@16 | 0x840083d8 | .text | 61 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| _RtlpFreeMemory@8 | 0x8403e050 | .text | 61 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _IoGetAttachedDeviceReference@4 | 0x84019b44 | .text | 61 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IopWorkItemExCallback@8.lto_priv.0 | 0x8401da58 | .text | 60 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _CleanupTransferPacketToWorkingSetSizeWorker@12 | 0x8400e0c4 | .text | 60 | drivers/storage/class/classpnp/xferpkt.c | address-taken / callback or conservative constant root |
| _NxppSetRange | 0x840301f0 | .text | 60 | ntoskrnl/xb/mm/poolpages.c | direct-edge reachable from runtime root |
| _NxcLookupBlock | 0x8402df84 | .text | 60 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _NxvInsertRegion | 0x840305a4 | .text | 60 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _ExpFreeLowLevelTable@8 | 0x84013280 | .text | 59 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _XcpSHAFinal@8 | 0x84047890 | .text | 59 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _RtlCopyString@8 | 0x8403c264 | .text | 59 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _NxpPhyWaitForLinkUp | 0x8402ff9c | .text | 59 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _NxPhyGetLinkState@4 | 0x8402ceb4 | .text | 59 | hal/halx86/xbox/phy.c | direct-edge reachable from runtime root |
| _AtaPortSignalWorkerThread | 0x84006b64 | .text | 59 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _WriteToSMBus.constprop.0.isra.0 | 0x840460d0 | .text | 59 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _BusTranslate@24 | 0x840099a0 | .text | 59 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| @XobDereferenceObject@4 | 0x8404dfa0 | .text | 59 | ntoskrnl/xb/obcreate.c | direct-edge reachable from runtime root |
| _PataIssueSoftwareReset | 0x84036504 | .text | 58 | drivers/storage/ide/pciidex/chipset/pata_hw.c | direct-edge reachable from runtime root |
| _ClassReleaseRemoveLock@8 | 0x8400d2d8 | .text | 58 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _ObpDeferObjectDeletion@4 | 0x84033378 | .text | 58 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _XeIoSetIoCompletion@20 | 0x8404a23c | .text | 58 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _NxpAllocFailed | 0x8402fcc0 | .text | 58 | ntoskrnl/xb/mm/pool.c | direct-edge reachable from runtime root |
| _ExAllocateFromNPagedLookasideList | 0x840114f0 | .text | 57 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @HalRequestSoftwareInterrupt@4 | 0x84016014 | .text | 57 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _CcMapData@24.constprop.0 | 0x8400a15c | .text | 57 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _NxkSetDevNodeState.constprop.0 | 0x84074ea8 | INIT | 57 | ntoskrnl/xb/devnode.c | direct-edge reachable from runtime root |
| _ExAllocateFromNPagedLookasideList.lto_priv.0.lto_priv.0, _ExAllocateFromNPagedLookasideList.lto_priv.1.lto_priv.0 | 0x8401152c | .text | 57 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _PsTerminateSystemThread@4 | 0x84039794 | .text | 57 | ntoskrnl/ps/kill.c | direct-edge reachable from runtime root |
| _IoDetachDevice@4 | 0x84019644 | .text | 57 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| @ExAcquireRundownProtectionCacheAware@4 | 0x840114b8 | .text | 56 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _IdeStart@8 | 0x84017f24 | .text | 56 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _NxkEepromStore | 0x8402e6e0 | .text | 56 | ntoskrnl/xb/eeprom.c | direct-edge reachable from runtime root |
| _vfatDestroyCCB | 0x8404f094 | .text | 56 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _XeInterruptBindNative.constprop.0 | 0x84049d64 | .text | 56 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaCopyIdStringSafe | 0x84004204 | .text | 56 | drivers/storage/ide/atapi/enum.c | direct-edge reachable from runtime root |
| _ReadfromSMBus.constprop.0.isra.0 | 0x8403ba30 | .text | 56 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeHalGetInterruptVector@8 | 0x840499e8 | .text | 56 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeRtlLeaveCriticalSection@4 | 0x8404da3c | .text | 56 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _MmLockUnlockPhysicalPage@8 | 0x840273b4 | .text | 55 | ntoskrnl/xb/mm/api.c | direct-edge reachable from runtime root |
| _XcUpdateCrypto@8 | 0x84046b38 | .text | 55 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _HalpXboxSmBusReadByte | 0x84017c40 | .text | 55 | hal/halx86/xbox/smbus.c | direct-edge reachable from runtime root |
| _IopGetFileMode | 0x8401c39c | .text | 55 | ntoskrnl/io/iomgr/iofunc.c | direct-edge reachable from runtime root |
| _NxkMmClearPersistence | 0x8402eb30 | .text | 54 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlStringCbPrintfW.lto_priv.0.lto_priv.0, _RtlStringCbPrintfW.lto_priv.1, _RtlStringCbPrintfW.lto_priv.2, _RtlStringCbPrintfW.lto_priv.3.lto_priv.0, _RtlStringCbPrintfW.lto_priv.4.lto_priv.0 | 0x8403d0c8 | .text | 54 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NtSignalAndWaitForSingleObjectEx@20 | 0x8402b9b4 | .text | 54 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _RtlFreeAnsiString@4 | 0x8403c914 | .text | 54 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _RtlFreeUnicodeString@4 | 0x8403c94c | .text | 54 | sdk/lib/rtl/unicode.c | direct-edge reachable from runtime root |
| _IoQueueWorkItem@16 | 0x84019ec0 | .text | 54 | ntoskrnl/io/iomgr/iowork.c | direct-edge reachable from runtime root |
| @ExfInterlockedInsertTailList@12 | 0x84012a64 | .text | 53 | ntoskrnl/ex/interlocked.c | direct-edge reachable from runtime root |
| _NxkKdpStub@24.lto_priv.0 | 0x8402eaf8 | .text | 53 | ntoskrnl/xb/kd-release-stubs.c | direct-edge reachable from runtime root |
| _XcModExp@20 | 0x840469e8 | .text | 53 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcBlockCrypt@20 | 0x840468c0 | .text | 53 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeKeDisconnectInterrupt@4 | 0x8404a4c4 | .text | 53 | ntoskrnl/xb/interrupt.c | direct-edge reachable from runtime root |
| _HalpGetSystemInterruptVector@24 | 0x840170d8 | .text | 53 | hal/halx86/legacy/bus/sysbus.c | address-taken / callback or conservative constant root |
| @HalpLookupHandler@16 | 0x840173f8 | .text | 53 | hal/halx86/legacy/bus/bushndlr.c | direct-edge reachable from runtime root |
| _ClassAddDevice@8 | 0x8400adcc | .text | 53 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _KiSuspendThread@12 | 0x84024b7c | .text | 53 | ntoskrnl/ke/thrdobj.c | address-taken / callback or conservative constant root |
| @ExReleaseRundownProtectionCacheAware@4 | 0x84012638 | .text | 52 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _NxMmAllocateContiguousMemory@4 | 0x8402c674 | .text | 52 | ntoskrnl/xb/mm/contig.c | direct-edge reachable from runtime root |
| _RtlStringCchPrintfW.lto_priv.0, _RtlStringCchPrintfW.lto_priv.1, _RtlStringCchPrintfW.lto_priv.2 | 0x8403d250 | .text | 52 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlOemToUnicodeN@20 | 0x8403cf48 | .text | 52 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _RtlUnicodeToOemN@20 | 0x8403d898 | .text | 52 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| __SEH3$_FilterFunction.2 | 0x8404e128 | .text | 52 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _NxvPteToProtect.lto_priv.0 | 0x84030654 | .text | 52 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _RtlImageNtHeader@4 | 0x8403caec | .text | 52 | sdk/lib/rtl/image.c | direct-edge reachable from runtime root |
| _XeObMakeTemporaryObject@4 | 0x8404d1b4 | .text | 52 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtAllocateVirtualMemory@20 | 0x8404af64 | .text | 52 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @ExfInterlockedRemoveHeadList@8 | 0x84012a9c | .text | 51 | ntoskrnl/ex/interlocked.c | direct-edge reachable from runtime root |
| @XbExfInterlockedInsertHeadList@8 | 0x8404610c | .text | 51 | ntoskrnl/xb/exflist.c | direct-edge reachable from runtime root |
| @XbExfInterlockedInsertTailList@8 | 0x84046140 | .text | 51 | ntoskrnl/xb/exflist.c | direct-edge reachable from runtime root |
| @XbExfInterlockedRemoveHeadList@4 | 0x84046174 | .text | 51 | ntoskrnl/xb/exflist.c | direct-edge reachable from runtime root |
| _XeNtQueryEvent@8 | 0x8404c478 | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtQueryMutant@8 | 0x8404c5dc | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtQuerySemaphore@8 | 0x8404c610 | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtQueryTimer@8 | 0x8404c6f8 | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeNtQueryIoCompletion@8 | 0x8404c5a8 | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XepDecommitRange | 0x8404df6c | .text | 51 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeBugCheckEx@20 | 0x8401ddf4 | .text | 51 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _KeSetTimer@16 | 0x84020e18 | .text | 51 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _KiReadyThread@4 | 0x84024558 | .text | 50 | ntoskrnl/ke/thrdschd.c | direct-edge reachable from runtime root |
| _XeAllocTls.lto_priv.0 | 0x840496f4 | .text | 49 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _IoAttachDeviceToDeviceStackSafe@12 | 0x840189d0 | .text | 48 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IsDotOrDotDot | 0x8401da94 | .text | 48 | drivers/filesystems/vfatfs/string.c | direct-edge reachable from runtime root |
| _AtaPdoCompletionRoutine@12 | 0x840061d8 | .text | 48 | drivers/storage/ide/atapi/pdo.c | address-taken / callback or conservative constant root |
| _ClassSignalCompletion@12 | 0x8400d9e0 | .text | 48 | drivers/storage/class/classpnp/class.c | address-taken / callback or conservative constant root |
| _RtlClearAllBits@4 | 0x84074f94 | INIT | 48 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _IopSynchronousCompletion@12 | 0x8401d7f0 | .text | 48 | ntoskrnl/io/iomgr/irp.c | address-taken / callback or conservative constant root |
| @KefAcquireSpinLockAtDpcLevel@4, @KefReleaseSpinLockFromDpcLevel@4 | 0x8402239c | .text | 48 | hal/halx86/generic/spinlock.c, ntoskrnl/ke/spinlock.c | direct-edge reachable from runtime root |
| __invalid_parameter | 0x84075818 | INIT | 48 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IdeTimeout@0 | 0x84017f5c | .text | 47 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _PmSet.lto_priv.0 | 0x840393b4 | .text | 47 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NextCluster | 0x84027e4c | .text | 47 | drivers/filesystems/vfatfs/rw.c | direct-edge reachable from runtime root |
| _VidCleanUp@0 | 0x8407575c | INIT | 47 | drivers/base/bootvid/i386/xbox/bootvid.c | direct-edge reachable from runtime root |
| _HalDisableSystemInterrupt@8 | 0x840158b0 | .text | 47 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _ClassGlobalDispatch@8 | 0x8400c0f0 | .text | 47 | drivers/storage/class/classpnp/dispatch.c | address-taken / callback or conservative constant root |
| _ClassAcquireRemoveLockEx@16 | 0x8400ad9c | .text | 47 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _FsRtlPostPagingFileStackOverflow@12.constprop.0 | 0x84015120 | .text | 47 | ntoskrnl/fsrtl/stackovf.c | direct-edge reachable from runtime root |
| _NxppTestRange | 0x8403022c | .text | 47 | ntoskrnl/xb/mm/poolpages.c | direct-edge reachable from runtime root |
| _KeLeaveCriticalRegion@0 | 0x8401f55c | .text | 47 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _KeInitializeTimerEx@8 | 0x8401f2b0 | .text | 47 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| @KiAcquireFastMutex@4 | 0x84022428 | .text | 47 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _memcmp | 0x8404e5b0 | .text | 47 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _towlower | 0x8404eea8 | .text | 47 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @ExAcquireFastMutex@4 | 0x84011078 | .text | 46 | ntoskrnl/ex/fmutex.c | direct-edge reachable from runtime root |
| @ExfTryToWakePushLock@4 | 0x84012d30 | .text | 46 | ntoskrnl/ex/pushlock.c | direct-edge reachable from runtime root |
| _ExpDeleteMutant@4 | 0x84013080 | .text | 46 | ntoskrnl/ex/mutant.c | address-taken / callback or conservative constant root |
| _NxkPageSupplySetOwner | 0x8402f1a4 | .text | 46 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| _VfatStackOverflowRead@8 | 0x84044ec0 | .text | 46 | drivers/filesystems/vfatfs/rw.c | address-taken / callback or conservative constant root |
| _AtaReqStartCompletionDpc | 0x840088bc | .text | 46 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _PciCfgWrite16 | 0x84074ee4 | INIT | 46 | ntoskrnl/xb/pci.c | only direct-edge INIT reachable |
| __SEH3$_C_except_handler | 0x8404e070 | .text | 46 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FinallyFunction.7 | 0x8404e284 | .text | 46 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| @XeObfDereferenceObject@4 | 0x8404d5cc | .text | 46 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExInterlockedAddLargeInteger@16 | 0x84011fbc | .text | 45 | ntoskrnl/ex/interlocked.c | direct-edge reachable from runtime root |
| _FsRtlNotifyUninitializeSync@4 | 0x840150f0 | .text | 45 | ntoskrnl/fsrtl/notify.c | direct-edge reachable from runtime root |
| _IdeTimerDpc@16 | 0x84017f8c | .text | 45 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _PciRead | 0x84038ba4 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c | direct-edge reachable from runtime root |
| _PciWrite | 0x84038bd4 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c | direct-edge reachable from runtime root |
| _AtaPortCompleteInternalRequest | 0x84006208 | .text | 45 | drivers/storage/ide/atapi/portstate.c | address-taken / callback or conservative constant root |
| _FsRtlPostStackOverflow@12.constprop.0 | 0x84015150 | .text | 45 | ntoskrnl/fsrtl/stackovf.c | direct-edge reachable from runtime root |
| _ObReferenceObjectByPointer@16 | 0x8403256c | .text | 45 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _PciCfgWrite32 | 0x8403709c | .text | 45 | ntoskrnl/xb/pci.c | direct-edge reachable from runtime root |
| _NxHalEnableSystemInterrupt@8 | 0x8402c644 | .text | 45 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @XeObfReferenceObject@4 | 0x8404d5fc | .text | 45 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ObDereferenceProcessHandleTable@4 | 0x84031080 | .text | 45 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _NxkPageSupplyIsPinned | 0x8402f0b0 | .text | 44 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalFreeCommonBuffer@24 | 0x84015a10 | .text | 44 | hal/halx86/generic/dma.c | address-taken / callback or conservative constant root |
| _HalBeginSystemInterrupt@12 | 0x84015874 | .text | 44 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _IopDereferenceDeviceObject@8.constprop.0 | 0x8401bc74 | .text | 44 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _PsExitSpecialApc@20 | 0x84039564 | .text | 44 | ntoskrnl/ps/kill.c | address-taken / callback or conservative constant root |
| _RtlSprintf | 0x8403d030 | .text | 44 | ntoskrnl/xb/rtlprintf.c | direct-edge reachable from runtime root |
| _XeIoStartPacket@12 | 0x8404a2e0 | .text | 44 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _BnCompare | 0x840093c0 | .text | 43 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _PataPrepareIo | 0x84036788 | .text | 43 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _AtaCtrlCallStartController | 0x8400428c | .text | 43 | drivers/storage/ide/pciidex/fdo.c | direct-edge reachable from runtime root |
| _AtaPortMarkDeviceFailed | 0x84006430 | .text | 43 | drivers/storage/ide/atapi/portstate.c | direct-edge reachable from runtime root |
| _NxkIdeInitializeCompletion.constprop.0 | 0x84074e7c | INIT | 43 | Unavailable / LTO or assembly | only direct-edge INIT reachable |
| @IopInterlockedIncrementUlong@8.constprop.0 | 0x8401c3dc | .text | 43 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| _IoReleaseRemoveLockEx@12.constprop.0 | 0x8401a254 | .text | 43 | ntoskrnl/io/iomgr/remlock.c | direct-edge reachable from runtime root |
| @ObReferenceObjectSafe@4 | 0x8403259c | .text | 43 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _RtlSnprintf | 0x8403d004 | .text | 43 | ntoskrnl/xb/rtlprintf.c | direct-edge reachable from runtime root |
| _XeRtlInitializeCriticalSection@4 | 0x8404da10 | .text | 43 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoIsOperationSynchronous@4 | 0x84019e3c | .text | 43 | drivers/filesystems/vfatfs/misc.c, ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _KeResetEvent@4 | 0x840201dc | .text | 43 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| _InbvAcquireLock@0 | 0x84017fbc | .text | 42 | ntoskrnl/inbv/inbv.c | direct-edge reachable from runtime root |
| _IdeNext@0 | 0x84017eec | .text | 42 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _AtaPortTimeout | 0x84006ba0 | .text | 42 | drivers/storage/ide/atapi/portstate.c | address-taken / callback or conservative constant root |
| __SEH3$_CallFinally.constprop.0 | 0x8404e0a0 | .text | 42 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeReleaseMutex@8.constprop.0 | 0x8401f8d8 | .text | 42 | ntoskrnl/ke/mutex.c | direct-edge reachable from runtime root |
| _PciCfgAddress.lto_priv.0 | 0x84037070 | .text | 42 | ntoskrnl/xb/pci.c | direct-edge reachable from runtime root |
| _IopWorkItemCallback@4 | 0x8401da2c | .text | 42 | ntoskrnl/io/iomgr/iowork.c | address-taken / callback or conservative constant root |
| _vfatDirEntryGetFirstCluster | 0x8404f154 | .text | 41 | drivers/filesystems/vfatfs/direntry.c | direct-edge reachable from runtime root |
| _RtlVsprintf | 0x8403dc98 | .text | 41 | ntoskrnl/xb/rtlprintf.c | direct-edge reachable from runtime root |
| _KeInitializeMutex@8 | 0x8401f1f4 | .text | 41 | ntoskrnl/ke/mutex.c | direct-edge reachable from runtime root |
| _HalpXboxSmBusWriteByte | 0x84017d70 | .text | 40 | hal/halx86/xbox/smbus.c | direct-edge reachable from runtime root |
| _HalReturnToFirmware@4 | 0x84016050 | .text | 40 | hal/halx86/xbox/reboot.c | direct-edge reachable from runtime root |
| @KiSystemFatalException@8 | 0x84024e54 | .text | 40 | ntoskrnl/ke/i386/exp.c | direct-edge reachable from runtime root |
| _RtlVsnprintf | 0x8403dc70 | .text | 40 | ntoskrnl/xb/rtlprintf.c | direct-edge reachable from runtime root |
| _AuxDup.lto_priv.0 | 0x84072200 | INIT | 40 | ntoskrnl/xb/nxldr-entry.c | only direct-edge INIT reachable |
| _KeSetDisableBoostThread@8 | 0x84020640 | .text | 40 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| @KiUnwaitThread@12 | 0x840264c8 | .text | 40 | ntoskrnl/ke/wait.c | direct-edge reachable from runtime root |
| _streamout_char | 0x8404edd4 | .text | 40 | sdk/lib/crt/printf/streamout.c | direct-edge reachable from runtime root |
| _XcSHAUpdate@12 | 0x84046b10 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcRC4Key@12 | 0x84046ab0 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcRC4Crypt@12 | 0x84046a88 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcPKEncPublic@12 | 0x84046a48 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcPKDecPrivate@12 | 0x84046a20 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcVerifyPKCS1Signature@12 | 0x84046b70 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcKeyTable@12 | 0x840469c0 | .text | 39 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _VfatAcquireForCcFlush@8.lto_priv.0 | 0x8403f498 | .text | 39 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatAcquireForLazyWrite@8 | 0x8403f4c0 | .text | 39 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _ExFreeToNPagedLookasideList | 0x84011ddc | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalpXboxBlacklistedPCISlot | 0x84017ba8 | .text | 39 | hal/halx86/legacy/bus/pcibus.c | direct-edge reachable from runtime root |
| _AtaReqCompletionDpc@16 | 0x84007df8 | .text | 39 | drivers/storage/ide/atapi/scsi.c | address-taken / callback or conservative constant root |
| _IoGetDmaAdapter@12.constprop.0 | 0x84019b8c | .text | 39 | ntoskrnl/xb/pnpstubs.c | direct-edge reachable from runtime root |
| _IoInitializeRemoveLockEx@20.constprop.0 | 0x84019d88 | .text | 39 | ntoskrnl/io/iomgr/remlock.c | direct-edge reachable from runtime root |
| _ExFreeToNPagedLookasideList.lto_priv.0.lto_priv.0, _ExFreeToNPagedLookasideList.lto_priv.1.lto_priv.0 | 0x84011e04 | .text | 39 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _BusDriverEntryStub@8.lto_priv.0 | 0x84009790 | .text | 39 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.19 | 0x8404e100 | .text | 39 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| @ObDereferenceObjectEx@8 | 0x84031058 | .text | 39 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _RtlpAllocateMemory@8 | 0x8403de44 | .text | 39 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _KeAcquireInterruptSpinLock@4 | 0x8401dc20 | .text | 39 | ntoskrnl/ke/spinlock.c | direct-edge reachable from runtime root |
| _KeBugCheck@4 | 0x8401ddcc | .text | 39 | ntoskrnl/ke/bug.c | direct-edge reachable from runtime root |
| _DiskBootDriverReinit@12 | 0x8400ea64 | .text | 38 | drivers/storage/class/disk/disk.c | address-taken / callback or conservative constant root |
| _AtaCopyIdStringUnsafe | 0x8400423c | .text | 38 | drivers/storage/ide/atapi/enum.c | direct-edge reachable from runtime root |
| _BusGetDmaAdapter@12 | 0x8400983c | .text | 38 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _ObpDeleteSymbolicLink@4 | 0x840338f8 | .text | 38 | ntoskrnl/ob/oblink.c | address-taken / callback or conservative constant root |
| _RtlExtendedIntegerMultiply@12 | 0x8403c600 | .text | 38 | sdk/lib/rtl/largeint.c | direct-edge reachable from runtime root |
| _XeExAllocatePool@4 | 0x840498dc | .text | 38 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeQuerySystemTime@4 | 0x8401f748 | .text | 38 | ntoskrnl/ke/clock.c | direct-edge reachable from runtime root |
| _DefaultQueryInfoBufferCheck.lto_priv.0 | 0x8400e198 | .text | 37 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _DefaultQueryInfoBufferCheck.lto_priv.1 | 0x8400e1c0 | .text | 37 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _DefaultQueryInfoBufferCheck.lto_priv.2 | 0x8400e1e8 | .text | 37 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _DefaultQueryInfoBufferCheck.lto_priv.3 | 0x8400e210 | .text | 37 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoAttachDeviceToDeviceStack@8 | 0x840189a8 | .text | 37 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _IdeFinish@0 | 0x84017de4 | .text | 37 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _AtaCtrlAbortChannel | 0x84004264 | .text | 37 | drivers/storage/ide/pciidex/fdo.c | address-taken / callback or conservative constant root |
| @KeInitializeGuardedMutex@4.constprop.0 | 0x8401f140 | .text | 37 | ntoskrnl/ke/gmutex.c | direct-edge reachable from runtime root |
| _NxHalDisableSystemInterrupt@4 | 0x8402c61c | .text | 37 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _XeExAllocatePoolWithTag@8 | 0x84049904 | .text | 37 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _DefaultQueryInfoBufferCheck | 0x8400e170 | .text | 37 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeInitializeSemaphore@12 | 0x8401f268 | .text | 37 | ntoskrnl/ke/semphobj.c | direct-edge reachable from runtime root |
| @ExfAcquireRundownProtection@4 | 0x84012a20 | .text | 36 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _xHalTranslateBusAddress@24 | 0x84051448 | .text | 36 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _NxMmGetPhysicalAddress@4 | 0x8402cb84 | .text | 36 | ntoskrnl/xb/mm/iospace.c | direct-edge reachable from runtime root |
| _XbExpBugCheck | 0x840461a8 | .text | 36 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _streamout_char | 0x8404edb0 | .text | 36 | sdk/lib/crt/printf/streamout.c | direct-edge reachable from runtime root |
| _AtaReqDeviceQueueRemoveEntry | 0x840080c8 | .text | 35 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _I2CTransmitByteGetReturn.lto_priv.0, _I2CTransmitByteGetReturn.lto_priv.1 | 0x84017d98 | .text | 35 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxvFindRegion | 0x8403053c | .text | 35 | ntoskrnl/xb/mm/vm.c | direct-edge reachable from runtime root |
| _XobIsTitleObject | 0x8404dfdc | .text | 35 | ntoskrnl/xb/obcreate.c | direct-edge reachable from runtime root |
| _ObpValidateAccessMask@4 | 0x840350d0 | .text | 35 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _NxkPageSupplyIsFree | 0x8402f08c | .text | 34 | ntoskrnl/xb/mm/pagesupply.c | direct-edge reachable from runtime root |
| @HaliReferenceHandlerForBus@8 | 0x84016144 | .text | 34 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _XdvdDispatchWrite@8 | 0x84048e84 | .text | 34 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _IopInvalidDeviceRequest@8 | 0x8401c408 | .text | 34 | ntoskrnl/io/iomgr/driver.c | address-taken / callback or conservative constant root |
| _KeInitializeEvent@12 | 0x8401f104 | .text | 34 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| _ExSystemTimeToLocalTime@8 | 0x840127a4 | .text | 33 | ntoskrnl/ex/time.c | direct-edge reachable from runtime root |
| _PmHash.lto_priv.0 | 0x84039390 | .text | 33 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _xbv_malloc.lto_priv.0, _xbv_malloc.lto_priv.1, _xbv_malloc.lto_priv.2, _xbv_malloc.lto_priv.3 | 0x84051490 | .text | 33 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeFlushEntireTb@8 | 0x8401ebcc | .text | 33 | ntoskrnl/ke/i386/cpu.c | direct-edge reachable from runtime root |
| _KeReleaseInterruptSpinLock@8 | 0x8401f7ac | .text | 33 | ntoskrnl/ke/spinlock.c | direct-edge reachable from runtime root |
| _iswctype | 0x8404e524 | .text | 33 | sdk/lib/crt/string/iswctype_nt.c | direct-edge reachable from runtime root |
| _ExLocalTimeToSystemTime@8 | 0x84012008 | .text | 32 | ntoskrnl/ex/time.c | direct-edge reachable from runtime root |
| @HalExamineMBR@16.constprop.0 | 0x840159f0 | .text | 32 | ntoskrnl/fstub/disksup.c | direct-edge reachable from runtime root |
| _ExSizeOfRundownProtectionCacheAware@0 | 0x84012784 | .text | 31 | ntoskrnl/ex/rundown.c | direct-edge reachable from runtime root |
| _XcSHAFinal@8 | 0x84046ad8 | .text | 31 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcDESKeyParity@8 | 0x8404695c | .text | 31 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcCryptService@8 | 0x8404693c | .text | 31 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _NxkIdeResetComplete | 0x8402e82c | .text | 31 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _PataEnumerateChannel | 0x840363dc | .text | 31 | drivers/storage/ide/pciidex/chipset/pata_hw.c | address-taken / callback or conservative constant root |
| _ForwardIrpAndForget@8 | 0x84014bec | .text | 31 | drivers/storage/partmgr/utils.c | address-taken / callback or conservative constant root |
| _RtlpGetStackLimits@8 | 0x8403e090 | .text | 31 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| __SEH3$_FilterFunction.3 | 0x8404e1b0 | .text | 31 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.8 | 0x8404e24c | .text | 31 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _RtlClearBit@8 | 0x8403c068 | .text | 31 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _IoFreeWorkItem@4 | 0x84019b24 | .text | 31 | ntoskrnl/io/iomgr/iowork.c | direct-edge reachable from runtime root |
| _KeUnstackDetachProcess@4 | 0x84021568 | .text | 31 | ntoskrnl/ke/procobj.c | direct-edge reachable from runtime root |
| _NxkIdeSetHardwareIsr | 0x8402e84c | .text | 30 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _vfatFCBIsRoot | 0x8404f320 | .text | 30 | drivers/filesystems/vfatfs/fcb.c | direct-edge reachable from runtime root |
| _HalpSetTimerRollOver@4 | 0x84017994 | .text | 30 | hal/halx86/generic/timer.c | direct-edge reachable from runtime root |
| _HalpPCIReleaseSynchronzationType1@8 | 0x84017598 | .text | 30 | hal/halx86/legacy/bus/pcibus.c | address-taken / callback or conservative constant root |
| @KeAcquireQueuedSpinLock@4 | 0x8401dc48 | .text | 30 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| _ObDereferenceObjectDeferDelete@4 | 0x84031038 | .text | 30 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _XeIoAllocateIrp@4 | 0x84049e24 | .text | 30 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeInitializeDpc@12 | 0x8401f0e4 | .text | 30 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| @ExfInterlockedCompareExchange64@12 | 0x84012a44 | .text | 29 | ntoskrnl/ex/interlocked.c | direct-edge reachable from runtime root |
| _PmBit.lto_priv.0 | 0x8403932c | .text | 29 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalpGetAdapterMaximumPhysicalAddress@4 | 0x84016cb0 | .text | 29 | hal/halx86/generic/dma.c | direct-edge reachable from runtime root |
| @KeReleaseQueuedSpinLock@8 | 0x8401f904 | .text | 29 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| _ClassDispatchUnimplemented@8 | 0x8400bf5c | .text | 29 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _ObCloseHandle@8.constprop.0 | 0x84030688 | .text | 29 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _PdoDispatchDefault@8 | 0x84038c04 | .text | 29 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _XeIoStartNextPacket@4 | 0x8404a278 | .text | 29 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _ExFreePool@4 | 0x84011cdc | .text | 29 | ntoskrnl/xb/mm/pool.c | address-taken / callback or conservative constant root |
| _KeInitializeTimer@4 | 0x8401f290 | .text | 29 | ntoskrnl/ke/timerobj.c | direct-edge reachable from runtime root |
| _NtClose@4 | 0x84028090 | .text | 29 | ntoskrnl/ob/obhandle.c | direct-edge reachable from runtime root |
| _NxkIdeSetTimeout | 0x8402e86c | .text | 28 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaReqFreezeQueue | 0x8400832c | .text | 28 | drivers/storage/ide/atapi/scsi.c | direct-edge reachable from runtime root |
| _ExIsResourceAcquiredExclusiveLite@4 | 0x84011fec | .text | 27 | ntoskrnl/ex/resource.c | direct-edge reachable from runtime root |
| _InbvReleaseLock@0 | 0x840181b4 | .text | 27 | ntoskrnl/inbv/inbv.c | direct-edge reachable from runtime root |
| _ExUnlockHandleTableEntry@8 | 0x84012834 | .text | 27 | ntoskrnl/ex/handle.c | direct-edge reachable from runtime root |
| _XdvdDispatchCleanup@8 | 0x84047be8 | .text | 27 | drivers/filesystems/xdvdfs/xdvdfs.c | address-taken / callback or conservative constant root |
| _XeRtlEnterCriticalSectionAndRegion@4 | 0x8404d9f4 | .text | 27 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XeRtlLeaveCriticalSectionAndRegion@4 | 0x8404da74 | .text | 27 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RawShutdown@8 | 0x8403b6dc | .text | 27 | ntoskrnl/io/iomgr/rawfs.c | address-taken / callback or conservative constant root |
| _KeSetTimeIncrement@8 | 0x84074bb0 | INIT | 27 | ntoskrnl/ke/clock.c | only direct-edge INIT reachable |
| _isspace | 0x84075920 | INIT | 27 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @KeAcquireInStackQueuedSpinLockRaiseToSynch@8 | 0x8401dc04 | .text | 26 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| _HalWriteSMCScratchRegister@4 | 0x84016114 | .text | 26 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeQueryInterruptTime@0 | 0x8401f644 | .text | 26 | ntoskrnl/ke/clock.c | direct-edge reachable from runtime root |
| _PmImageBytes | 0x84074f14 | INIT | 25 | Unavailable / LTO or assembly | only direct-edge INIT reachable |
| _DesBit | 0x8400e2d4 | .text | 25 | ntoskrnl/xb/crypto.c | direct-edge reachable from runtime root |
| _RtlTestBit@8.constprop.0 | 0x8403d284 | .text | 25 | sdk/lib/rtl/bitmap.c | direct-edge reachable from runtime root |
| _IopFreeIrpKernelApc@20 | 0x8401c32c | .text | 25 | ntoskrnl/io/iomgr/irp.c | address-taken / callback or conservative constant root |
| _IopAbortIrpKernelApc@4 | 0x8401abd8 | .text | 25 | ntoskrnl/io/iomgr/irp.c | address-taken / callback or conservative constant root |
| _CdromStartDevice@4 | 0x8400ad84 | .text | 24 | drivers/storage/class/nxcdrom/nxcdrom.c | address-taken / callback or conservative constant root |
| _PdoDispatchPower@8 | 0x84038ea0 | .text | 24 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| @IoGetPagingIoPriority@4 | 0x84019bf8 | .text | 24 | ntoskrnl/io/iomgr/irp.c | direct-edge reachable from runtime root |
| _IoSetHardErrorOrVerifyDevice@8 | 0x8401a338 | .text | 24 | ntoskrnl/io/iomgr/util.c | direct-edge reachable from runtime root |
| @KeInitializeGate@4 | 0x8401f128 | .text | 24 | ntoskrnl/ke/gate.c | direct-edge reachable from runtime root |
| _XcSHAInit@4 | 0x84046af8 | .text | 23 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcPKGetKeyLen@4 | 0x84046a70 | .text | 23 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _VfatReleaseForCcFlush@8.lto_priv.0 | 0x84044780 | .text | 23 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.6 | 0x8404e210 | .text | 23 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.4 | 0x8404e1e0 | .text | 23 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _XeDbgPrompt@12 | 0x840497e4 | .text | 23 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _AtaStorageNotificationWorker@8 | 0x840090d0 | .text | 22 | drivers/storage/ide/atapi/atapi.c | address-taken / callback or conservative constant root |
| _AtaSwapIdString | 0x8400919c | .text | 22 | drivers/storage/ide/atapi/enum.c | direct-edge reachable from runtime root |
| _PspQueueApcSpecialApc@20 | 0x8403a97c | .text | 22 | ntoskrnl/ps/state.c | address-taken / callback or conservative constant root |
| _RtlUpperChar@4 | 0x8403dc00 | .text | 22 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _RtlLowerChar@4 | 0x8403cd9c | .text | 22 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _IoAcquireVpbSpinLock@4 | 0x84018640 | .text | 22 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| _KeInitializeDeviceQueue@4 | 0x8401f0cc | .text | 22 | ntoskrnl/ke/devqueue.c | direct-edge reachable from runtime root |
| _MmFreeContiguousMemorySpecifyCache@12 | 0x84026fec | .text | 22 | ntoskrnl/mm/ARM3/contmem.c | direct-edge reachable from runtime root |
| _XcpRC4Key@12 | 0x84047878 | .text | 21 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _XcpRC4Crypt@12 | 0x84047860 | .text | 21 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _PciIdeCheckInterrupt | 0x8403716c | .text | 21 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _NxkCaseInit.lto_priv.0 | 0x8402e4b0 | .text | 21 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RtlUpcaseUnicodeChar@4 | 0x8403db00 | .text | 21 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _RtlDowncaseUnicodeChar@4 | 0x8403c4c4 | .text | 21 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _IoReleaseCancelSpinLock@4 | 0x8401a23c | .text | 21 | ntoskrnl/io/iomgr/util.c | direct-edge reachable from runtime root |
| _IoReleaseVpbSpinLock@4 | 0x8401a280 | .text | 21 | ntoskrnl/io/iomgr/volume.c | direct-edge reachable from runtime root |
| @XbHalpIoReadPartitionTableStub@16 | 0x84046250 | .text | 20 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _READ_PORT_BUFFER_USHORT@12 | 0x8403aab8 | .text | 20 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _WRITE_PORT_BUFFER_USHORT@12 | 0x84045ddc | .text | 20 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _IoSetStartIoAttributes@12.constprop.0 | 0x8401a4f4 | .text | 20 | ntoskrnl/io/iomgr/device.c | direct-edge reachable from runtime root |
| _READ_PORT_BUFFER_UCHAR@12 | 0x8403aa90 | .text | 19 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _READ_PORT_BUFFER_ULONG@12 | 0x8403aaa4 | .text | 19 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _WRITE_PORT_BUFFER_UCHAR@12 | 0x84045db4 | .text | 19 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _WRITE_PORT_BUFFER_ULONG@12 | 0x84045dc8 | .text | 19 | hal/halx86/generic/portio.c | direct-edge reachable from runtime root |
| _I2CWriteBytetoRegister.isra.0 | 0x84017dd0 | .text | 19 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| __SEH3$_FilterFunction.11 | 0x8404e0d4 | .text | 19 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.21 | 0x8404e17c | .text | 19 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.8 | 0x8404e238 | .text | 19 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __isctype | 0x84075848 | INIT | 19 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _atol | 0x8407590c | INIT | 19 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoReadDiskSignature@12 | 0x84019ef8 | .text | 18 | ntoskrnl/fstub/fstubex.c | direct-edge reachable from runtime root |
| _VfatReleaseFromLazyWrite@4 | 0x840447a0 | .text | 18 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _I2CTransmitWord.isra.0 | 0x84017dbc | .text | 18 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KiUnexpectedInterrupt | 0x840262e8 | .text | 18 | ntoskrnl/ke/i386/irqobj.c | address-taken / callback or conservative constant root |
| @KeReleaseInStackQueuedSpinLock@4 | 0x8401f798 | .text | 17 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| _ObMakeTemporaryObject@4 | 0x84031a9c | .text | 17 | ntoskrnl/ob/oblife.c | direct-edge reachable from runtime root |
| _RtlMultiByteToUnicodeSize@12 | 0x8403ce3c | .text | 17 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _RtlUnicodeToMultiByteSize@12 | 0x8403d884 | .text | 17 | ntoskrnl/xb/nls-stubs.c | direct-edge reachable from runtime root |
| _XobShimDelete@4 | 0x8404e05c | .text | 17 | ntoskrnl/xb/obcreate.c | address-taken / callback or conservative constant root |
| __SEH3$_JumpToTarget.lto_priv.0 | 0x8404e308 | .text | 17 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @XbHalpExamineMBRStub@16 | 0x84046240 | .text | 15 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _AtaPortWorkerSignalDpc@16 | 0x84006bcc | .text | 15 | drivers/storage/ide/atapi/portstate.c | address-taken / callback or conservative constant root |
| _CcDeferWrite@24.constprop.0 | 0x84009e24 | .text | 15 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _AtaReqTerminateInvalidField.lto_priv.0 | 0x84008f04 | .text | 15 | drivers/storage/ide/atapi/satl.c | direct-edge reachable from runtime root |
| _VfatHandleDeferredWrite@8 | 0x84043230 | .text | 15 | drivers/filesystems/vfatfs/misc.c | address-taken / callback or conservative constant root |
| @HalClearSoftwareInterrupt@4 | 0x840158a0 | .text | 14 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _CcSetDirtyPinnedData@8.constprop.0 | 0x8400a1e8 | .text | 14 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| __SEH3$_FinallyFunction.3 | 0x8404e274 | .text | 14 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _XbExpStub_7@12 | 0x8404622c | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_11@12 | 0x840461cc | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_374@8 | 0x840461dc | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_375@8 | 0x840461ec | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_376@0 | 0x840461fc | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_377@8 | 0x8404620c | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XbExpStub_378@8 | 0x8404621c | .text | 13 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeRaiseIrqlToDpcLevel@0 | 0x8401f778 | .text | 13 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _KeRaiseIrqlToSynchLevel@0 | 0x8401f788 | .text | 13 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _XobShimClose@20 | 0x8404e04c | .text | 13 | ntoskrnl/xb/obcreate.c | address-taken / callback or conservative constant root |
| _KeIsExecutingDpc@0 | 0x8401f54c | .text | 13 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| _PataReadStatus | 0x84036a5c | .text | 12 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| @KfRaiseIrql@4 | 0x8402241c | .text | 12 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _AvSetSavedDataAddress@4 | 0x840093b4 | .text | 12 | hal/halx86/xbox/av.c | direct-edge reachable from runtime root |
| @ObfReferenceObject@4 | 0x840327a0 | .text | 12 | ntoskrnl/ob/obref.c | direct-edge reachable from runtime root |
| _XeRtlAssert@16 | 0x8404d990 | .text | 12 | ntoskrnl/xb/rtlassert.c | direct-edge reachable from runtime root |
| _XeRtlRip@12 | 0x8404da90 | .text | 12 | ntoskrnl/xb/rtlassert.c | direct-edge reachable from runtime root |
| _KeClearEvent@4 | 0x8401e358 | .text | 12 | ntoskrnl/ke/eventobj.c | direct-edge reachable from runtime root |
| _IdePoll@0 | 0x84017f18 | .text | 11 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _XeKeGetCurrentThread@0 | 0x8404a4fc | .text | 11 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| @XeInterlockedCompareExchange@12 | 0x84049c68 | .text | 11 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @XeInterlockedIncrement@4 | 0x84049c94 | .text | 11 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _XcpPKGetKeyLen@4 | 0x84047854 | .text | 10 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _XeEntryThunk@4.lto_priv.0 | 0x840498d0 | .text | 10 | ntoskrnl/xb/xbe.c | address-taken / callback or conservative constant root |
| _XeKeQueryInterruptTime@0 | 0x8404a740 | .text | 10 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| @XeInterlockedExchange@8 | 0x84049c80 | .text | 10 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeEnterCriticalRegion@0 | 0x8401ebc0 | .text | 10 | ntoskrnl/ke/apc.c | direct-edge reachable from runtime root |
| _HalpAcquireCmosSpinLock@0 | 0x840164f4 | .text | 9 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| @XeInterlockedDecrement@4 | 0x84049c74 | .text | 9 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _FscGetCacheSize@0 | 0x84015308 | .text | 9 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| @XbHalpIoSetPartitionInformationStub@16 | 0x84046264 | .text | 8 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| @XbHalpIoWritePartitionTableStub@20 | 0x8404626c | .text | 8 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _xHalInitPowerManagement@8 | 0x84051400 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalEndMirroring@4 | 0x840513dc | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalMirrorPhysicalMemory@16 | 0x8405140c | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalQueryBusSlots@16 | 0x84051414 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalSetSystemInformation@12 | 0x84051430 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalQuerySystemInformation@16 | 0x8405141c | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalRegisterBusHandler@32 | 0x84051428 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalAllocateMapRegisters@16 | 0x840513d4 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xKdSetupPciDeviceForDebugging@8 | 0x84051484 | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xKdReleasePciDeviceForDebugging@4 | 0x8405147c | .text | 8 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalGetInterruptTranslator@28 | 0x840513e8 | .text | 8 | ntoskrnl/fstub/translate.c | address-taken / callback or conservative constant root |
| _VfatAcquireForModWrite@16.lto_priv.0 | 0x8403f4e8 | .text | 8 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatReleaseForModWrite@12.lto_priv.0 | 0x84044798 | .text | 8 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _HaliQuerySystemInformation@16 | 0x84016138 | .text | 8 | hal/halx86/generic/sysinfo.c | address-taken / callback or conservative constant root |
| _HaliSetSystemInformation@12 | 0x84016488 | .text | 8 | hal/halx86/generic/sysinfo.c | address-taken / callback or conservative constant root |
| _HalpNoAdjustResourceList@12 | 0x84017430 | .text | 8 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _HalpNoAssignSlotResources@32 | 0x84017438 | .text | 8 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _HalEnableSecureTrayEject@0 | 0x840158e0 | .text | 8 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalInitiateShutdown@0 | 0x84015d50 | .text | 8 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _HalpReleaseCmosSpinLock@0 | 0x8401771c | .text | 8 | hal/halx86/generic/spinlock.c | direct-edge reachable from runtime root |
| _IoInvalidDeviceRequest@8 | 0x84019e34 | .text | 8 | ntoskrnl/xb/xbe.c | direct-edge reachable from runtime root |
| _KeQueryPerformanceFrequency@0 | 0x8401f740 | .text | 8 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _xHalVectorToIDTEntry@4 | 0x8405146c | .text | 7 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.6.lto_priv.0 | 0x8404e228 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.20.lto_priv.0 | 0x8404e164 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.27 | 0x8404e1a0 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.34 | 0x8404e1d8 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.20.lto_priv.1 | 0x8404e16c | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.13 | 0x8404e0e8 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.20.lto_priv.2 | 0x8404e174 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.6.lto_priv.1 | 0x8404e230 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.5 | 0x8404e1f8 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.11 | 0x8404e0cc | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.25 | 0x8404e198 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.31 | 0x8404e1d0 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.9 | 0x8404e26c | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.16 | 0x8404e0f8 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.23 | 0x8404e190 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| @XeInterlockedExchangeAdd@8 | 0x84049c8c | .text | 7 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| __SEH3$_FilterFunction.6 | 0x8404e200 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.20 | 0x8404e15c | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.27 | 0x8404e1a8 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.6 | 0x8404e208 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| __SEH3$_FilterFunction.13 | 0x8404e0f0 | .text | 7 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _xHalInitPnpDriver@0 | 0x840513f8 | .text | 6 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalStartMirroring@0 | 0x84051440 | .text | 6 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _NxkIdeCompletionDpc | 0x8402e774 | .text | 6 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _KeGetCurrentIrql@0 | 0x8401ee2c | .text | 6 | hal/halx86/pic/pic.c | direct-edge reachable from runtime root |
| _AvGetSavedDataAddress@0 | 0x840091b4 | .text | 6 | hal/halx86/xbox/av.c | direct-edge reachable from runtime root |
| _HalIsResetOrShutdownPending@0 | 0x84015d58 | .text | 6 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _IoGetConfigurationInformation@0 | 0x84019b84 | .text | 6 | ntoskrnl/io/iomgr/iorsrce.c | direct-edge reachable from runtime root |
| _KeQueryTimeIncrement@0 | 0x8401f770 | .text | 6 | ntoskrnl/ke/clock.c | direct-edge reachable from runtime root |
| _KeGetCurrentThread@0 | 0x8401ee34 | .text | 6 | ntoskrnl/ke/thrdobj.c | direct-edge reachable from runtime root |
| _xKdGetAcpiTablePhase@8 | 0x84051474 | .text | 5 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _MatchAll@16 | 0x8402669c | .text | 5 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _XcpCryptService@8 | 0x84046ce8 | .text | 5 | ntoskrnl/xb/crypto.c | address-taken / callback or conservative constant root |
| _VfatFastIoCheckIfPossible@32.lto_priv.0 | 0x84042c70 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoRead@32.lto_priv.0 | 0x84042de4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoWrite@32.lto_priv.0 | 0x84042e0c | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoLock@36.lto_priv.0 | 0x84042c84 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoUnlockSingle@28.lto_priv.0 | 0x84042e04 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoUnlockAll@16.lto_priv.0 | 0x84042df4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoUnlockAllByKey@20.lto_priv.0 | 0x84042dfc | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoDeviceControl@36.lto_priv.0 | 0x84042c7c | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoQueryNetworkOpenInfo@20.lto_priv.0 | 0x84042d38 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatMdlRead@28.lto_priv.0 | 0x840436c8 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatMdlReadComplete@12.lto_priv.0 | 0x840436d0 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatPrepareMdlWrite@28.lto_priv.0 | 0x84043ff4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatMdlWriteComplete@16.lto_priv.0 | 0x840436e0 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoReadCompressed@40.lto_priv.0 | 0x84042dec | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoWriteCompressed@40.lto_priv.0 | 0x84042e14 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatMdlReadCompleteCompressed@12.lto_priv.0 | 0x840436d8 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatMdlWriteCompleteCompressed@16.lto_priv.0 | 0x840436e8 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoQueryOpen@12.lto_priv.0 | 0x84042d40 | .text | 5 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _PciIdeXPdoCompletionRoutine@12 | 0x84038868 | .text | 5 | drivers/storage/ide/pciidex/pciidex.c | address-taken / callback or conservative constant root |
| _HalpNoBusData@24 | 0x84017440 | .text | 5 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _MmFlushImageSection@8.constprop.0 | 0x84026fe4 | .text | 5 | ntoskrnl/xb/mm/fault.c | direct-edge reachable from runtime root |
| _MmAllocateMappingAddress@8.constprop.0 | 0x84026a3c | .text | 5 | ntoskrnl/xb/mm/pool.c | direct-edge reachable from runtime root |
| _MmMapLockedPagesWithReservedMapping@16.constprop.0 | 0x84027670 | .text | 5 | ntoskrnl/mm/ARM3/mdlsup.c | direct-edge reachable from runtime root |
| _RtlCallVectoredExceptionHandlers@8 | 0x8403bee0 | .text | 5 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _RootPnpDriverEntry@8.lto_priv.0 | 0x8403bc38 | .text | 5 | ntoskrnl/xb/devnode.c | address-taken / callback or conservative constant root |
| @RtlUshortByteSwap@4 | 0x8403dc68 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c | direct-edge reachable from runtime root |
| @RtlUlongByteSwap@4 | 0x8403d5b4 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c | direct-edge reachable from runtime root |
| _MmCanFileBeTruncated@8 | 0x84026d00 | .text | 5 | ntoskrnl/xb/mm/fault.c | direct-edge reachable from runtime root |
| _CcCanIWrite@16 | 0x840099dc | .text | 5 | ntoskrnl/xb/mm/cache.c | direct-edge reachable from runtime root |
| _IopGetSetSecurityObject@32 | 0x8401c3d4 | .text | 5 | ntoskrnl/io/iomgr/file.c | address-taken / callback or conservative constant root |
| _IoAllocateErrorLogEntry@8 | 0x8401871c | .text | 5 | ntoskrnl/io/iomgr/error.c | direct-edge reachable from runtime root |
| @HaliReferenceBusHandler@4 | 0x84016140 | .text | 4 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| @HaliDereferenceBusHandler@4 | 0x84016130 | .text | 4 | hal/halx86/legacy/bus/bushndlr.c | address-taken / callback or conservative constant root |
| _xHalLocateHiberRanges@4, _IoWriteErrorLogEntry@4 | 0x84051408 | .text | 3 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| @XbHalpAssignDriveLettersStub@16 | 0x8404623c | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _xHalSetWakeEnable@4 | 0x8405143c | .text | 3 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| @xHalHandlerForBus@8 | 0x840513f4 | .text | 3 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xHalSetWakeAlarm@12 | 0x84051438 | .text | 3 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _xKdUnmapVirtualAddress@12 | 0x8405148c | .text | 3 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| _ExGetPreviousMode@0 | 0x84011e2c | .text | 3 | ntoskrnl/ex/sysinfo.c | direct-edge reachable from runtime root |
| _NxWarmU32 | 0x84074de8 | INIT | 3 | Unavailable / LTO or assembly | only direct-edge INIT reachable |
| _VfatAcquireFileForNtCreateSection@4.lto_priv.0 | 0x8403f494 | .text | 3 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatReleaseFileForNtCreateSection@4.lto_priv.0 | 0x8404477c | .text | 3 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _VfatFastIoDetachDevice@8.lto_priv.0 | 0x84042c78 | .text | 3 | drivers/filesystems/vfatfs/fastio.c | address-taken / callback or conservative constant root |
| _AtaCtrlDowngradeInterfaceSpeed | 0x840042b8 | .text | 3 | drivers/storage/ide/pciidex/fdo.c | address-taken / callback or conservative constant root |
| _PataAllocateSlot | 0x84036264 | .text | 3 | drivers/storage/ide/pciidex/chipset/pata_io.c | address-taken / callback or conservative constant root |
| _HalpBiosDisplayReset@0 | 0x840166e8 | .text | 3 | hal/halx86/legacy/nxkrnl-x86bios-stub.c | address-taken / callback or conservative constant root |
| _HaliHaltSystem@0 | 0x84016134 | .text | 3 | hal/halx86/pic/processor.c | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt0 | 0x84017378 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt1 | 0x8401737c | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt2 | 0x84017398 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt3 | 0x8401739c | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt4 | 0x840173a0 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt5 | 0x840173a4 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt6 | 0x840173a8 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt7 | 0x840173ac | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt8 | 0x840173b0 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt9 | 0x840173b4 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt10 | 0x84017380 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt11 | 0x84017384 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt12 | 0x84017388 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt13 | 0x8401738c | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt14 | 0x84017390 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _HalpHardwareInterrupt15 | 0x84017394 | .text | 3 | Unavailable / LTO or assembly | address-taken / callback or conservative constant root |
| _DiskDriverReinit@12 | 0x8400f058 | .text | 3 | drivers/storage/class/disk/disk.c | address-taken / callback or conservative constant root |
| _BusIfRef@4 | 0x84009868 | .text | 3 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _BusIfDeref@4 | 0x84009864 | .text | 3 | ntoskrnl/xb/devtree.c | address-taken / callback or conservative constant root |
| _RtlpCheckForActiveDebugger@0 | 0x8403dfec | .text | 3 | ntoskrnl/rtl/libsupp.c | direct-edge reachable from runtime root |
| _DbgPrint | 0x8400e16c | .text | 3 | sdk/lib/rtl/debug.c | direct-edge reachable from runtime root |
| _IoMarkIrpMustComplete@4 | 0x84019e68 | .text | 3 | Unavailable / LTO or assembly | direct-edge reachable from runtime root |
| _RawUnload@4 | 0x8403b6f8 | .text | 3 | ntoskrnl/io/iomgr/rawfs.c | address-taken / callback or conservative constant root |
| _KiSuspendRundown@4 | 0x84024b78 | .text | 3 | ntoskrnl/ke/thrdobj.c | address-taken / callback or conservative constant root |
| _KiSuspendNop@20 | 0x84024b74 | .text | 3 | ntoskrnl/ke/thrdobj.c | address-taken / callback or conservative constant root |
| _KeSetImportanceDpc@8, _NxMmUnmapIoSpace@8 | 0x84020830 | .text | 3 | ntoskrnl/ke/dpc.c | direct-edge reachable from runtime root |
| _xHalHaltSystem@0 | 0x840513f0 | .text | 2 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| @HalpTrap0DHandler@4 | 0x84017ad0 | .text | 2 | hal/halx86/legacy/nxkrnl-x86bios-stub.c | direct-edge reachable from runtime root |
| _xHalEndOfBoot@0 | 0x840513e4 | .text | 1 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |
| @xHalReferenceHandler@4 | 0x84051424 | .text | 1 | ntoskrnl/fstub/halstub.c | address-taken / callback or conservative constant root |

## Table and state-size proofs

Sizes were freshly compiled from the matching production translation units with captured release64 flags (LTO disabled only to emit the audit constants). The two generated arrays use their exact declarations and the 32-bit ABI.

| Table/state object | Bytes | Section | Owned source and proof |
| --- | ---: | --- | --- |
| XeInterruptShadows | 4192 | .bss | ntoskrnl/xb/interrupt.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxcBlocks | 1360 | .bss | ntoskrnl/xb/mm/cache.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxContigInitial | 1024 | .bss | ntoskrnl/xb/mm/contig.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| PmSelected | 2048 | .bss | ntoskrnl/xb/mm/persistence.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| PmRestored | 2048 | .bss | ntoskrnl/xb/mm/persistence.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| PmStageDescriptors | 20200 | INIT | ntoskrnl/xb/mm/persistence.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxpPageState | 4096 | .bss | ntoskrnl/xb/mm/pool.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxpClassMap | 257 | .bss | ntoskrnl/xb/mm/pool.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxpFreeLists | 28 | .bss | ntoskrnl/xb/mm/pool.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| P0BootStackData | 12288 | .bss | ntoskrnl/xb/kistacks.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| KiDoubleFaultStackData | 4096 | .bss | ntoskrnl/xb/kistacks.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_00000102 | 128 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_40000002 | 144 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_40000370 | 4 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_40020056 | 4 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_400200af | 4 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80000001 | 156 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80000288 | 8 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80090300 | 288 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80092010 | 16 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80096004 | 4 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_80130001 | 20 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0000001 | 1644 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0000202 | 1584 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0020001 | 396 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0030001 | 48 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0030059 | 36 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c00a0001 | 216 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0130001 | 88 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| table_c0150001 | 156 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| error_table | 240 | .rdata | sdk/lib/rtl/error.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| VidpFontData | 1248 | .rdata | drivers/base/bootvid/fontdata.c; actual production TU sizeof compiled with captured current release64 flags; LTO disabled for emitted constant |
| NxkrnlNlsCase | 4870 | .rdata | Generated ntoskrnl/xb-nls.c; generated declaration unsigned char[4870] |
| NxkExportDirectory | 1552 | .rdata | Generated ntoskrnl/xb-exports.c; generated declaration ULONG[10+378], current32-bit ABI ULONG=4 |

## Lifetime and removal limits

The 20,200-byte boot persistence descriptor table is already INIT. The 12,288-byte boot-named stack becomes the idle stack and stays live. Fault stacks, writable cache/allocator metadata and pin state cannot become ROM-only objects. The Unicode/status/font tables are readonly placement candidates, with valid lifetime, relocation and access-cost checks still required.

The initial root-absence estimate (218 symbol records / 1,932 inferred bytes) included assembly labels/data and is retained only as historical research. It is not a current exact removable-code total. No large dead-code deletion is established.

The storage seal removes seven public PnP/AddDevice routes, but persistent class dispatch/init copies, channel interfaces, IDE timers, DPCs, retry and I/O completion callbacks remain. Ten explicitly retained storage roots total 17,887 gross compiler input-section extent bytes in this merged tree (potentially including padding). That gross subtotal is not a reclaimable-page estimate. The full lifetime audit is summarized in [[Memory-Lifetime-and-Reduction-Plan]].

## Additional exact object and page proofs

[[Memory-Resident-Page-Atlas]] extends this same build with fourteen more exact global sizes, giving 48 global/table proofs plus four runtime structure-body proofs. It shows every resident image page and matched live physical address. [[Memory-Runtime-Physical-Owners]] accounts current main's complete unavailable physical backing separately from the static image. The additional structure sizes are not new allocations, and the page ledger does not assert every linked function is exercised or removable.

The next extension, [[Memory-Additional-Table-Lifetimes]], proves eleven more globals and four structure bodies. The current page atlas includes all 59 global/table proofs, with 367,003 known resident content bytes and 36,253 unresolved. [[Memory-Allocation-Object-Ledger]] supplies every captured live small allocation and backend run; [[Memory-Interrupt-Vector-Lifetimes]] supplies the assembly-domain audit.
