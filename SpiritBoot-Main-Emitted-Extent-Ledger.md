# SpiritBoot plain main: complete exact emitted-extent ledger

This is the primary code-size removal target. Product main was verified remotely at **`f60f8de605cbbdce2f22e4bc3489e1c1487dcb59`** on 2026-10-10. The retained plain-main firmware/census pair binds reconstructed source tree **`6e7666c73c916a235d29ec793dc9ee0920df299b`** to flash SHA256 **`75bee35302ea9b004f1e6fc1ea9d1e5857985c96489635c56b7461a46849ca73`**. Ordered patches end at 0058; the optional ROM and pool-refill candidates are excluded. No new build or gameplay qualification was run to produce this static inventory.

The **1,438 nonzero compiler input-section extents** below come from retained COFF auxiliary lengths in the exact unstripped PE. They are not next-symbol distances. Aliases share a body; inlined code and compiler padding can belong to the containing extent. Owned definition labels are historical source candidates matched to the names, not a newly proved current callback/lifetime graph. No entry size alone establishes removable bytes or freed pages.

The text section is **328,932 bytes**: **316,892 bytes** belong to the disjoint compiler-extent union, and **12,040 bytes** remain data/assembly/alignment without this extent attribution. This is 48 bytes larger than the older d4350b60 ledger, which remains a separately versioned historical page. The measured resident image is **102 RAM pages / 408 KiB**. INIT/resources are already discarded at the matching completed guest checkpoint.

Companions: [[Retail-5838-Public-API-Comparison]], [[SpiritBoot-Main-Physical-Ownership]], [[Memory-Reduction-Targets]]. Optional candidate: [[SpiritBoot-Latest-Candidate-Extent-Ledger]].

## Disjoint section reconciliation

| Section | Contents bytes | Compiler-extent union | Remaining data/assembly/alignment |
| --- | --- | --- | --- |
| .text | 328932 | 316892 | 12040 |
| .data | 2064 | 0 | 2064 |
| .rdata | 25864 | 0 | 25864 |
| .bss | 43944 | 0 | 43944 |
| PAGE | 2500 | 0 | 2500 |
| INIT | 89664 | 14902 | 74762 |
| .rsrc | 2760 | 0 | 2760 |

A zero function-extent union in a data section means this **function** extraction did not type its objects; it does not mean the section is empty or unowned. Declaration/sizeof proofs are retained in [[Memory-Function-and-Table-Ledger]] and [[SpiritBoot-BIOS-Size-and-Layout]] with their exact historical revision scopes. Full section bytes still reconcile.

## Every emitted extent

| Symbol / aliases | Virtual start | Section | Exact emitted bytes | Owned source-definition candidate (historical label) |
| --- | --- | --- | --- | --- |
| _VfatDispatchRequest.lto_priv.0 | 0x840402f0 | .text | 10516 | drivers/filesystems/vfatfs/misc.c |
| _BootVgaInitializationKernelNG | 0x84072324 | INIT | 7177 | not established |
| _AtaDispatchPnp@8 | 0x840048d0 | .text | 5522 | drivers/storage/ide/atapi/pdo.c |
| _PciIdeXDispatchPnp@8 | 0x840374bc | .text | 5081 | drivers/storage/ide/pciidex/pdo.c |
| _AtaPortWorkerThread@4 | 0x84006bdc | .text | 3764 | drivers/storage/ide/atapi/portstate.c |
| _IopParseDevice@40 | 0x8401c4d4 | .text | 3281 | ntoskrnl/io/iomgr/file.c |
| _DoQuery.lto_priv.0 | 0x84010148 | .text | 3271 | drivers/filesystems/vfatfs/dir.c |
| _NtSetInformationFile@20 | 0x8402a98c | .text | 2824 | ntoskrnl/io/iomgr/iofunc.c |
| _PspExitThread@4 | 0x84039ea8 | .text | 2818 | ntoskrnl/ps/kill.c |
| _VfatWrite | 0x84045064 | .text | 2816 | drivers/filesystems/vfatfs/rw.c |
| _ObpLookupObjectName@44 | 0x840341d8 | .text | 2671 | ntoskrnl/ob/obname.c |
| _ObInsertObject@24 | 0x840310e0 | .text | 2538 | ntoskrnl/ob/obhandle.c |
| _TransferPktComplete@12 | 0x8403eb34 | .text | 2285 | drivers/storage/class/classpnp/xferpkt.c |
| _PartMgrPnp@8 | 0x840359c0 | .text | 2171 | drivers/storage/partmgr/partmgr.c |
| _RawDispatch@8 | 0x8403ac48 | .text | 2048 | ntoskrnl/io/iomgr/rawfs.c |
| _wstreamout | 0x84050c0c | .text | 2040 | not established |
| _ClassDispatchPnp@8 | 0x8400b784 | .text | 2006 | drivers/storage/class/classpnp/class.c |
| _ObCreateObjectType@16.constprop.0 | 0x84030898 | .text | 2000 | ntoskrnl/ob/oblife.c |
| _PartMgrDeviceControl@8 | 0x84035288 | .text | 1848 | drivers/storage/partmgr/partmgr.c |
| _VfatMount.lto_priv.0 | 0x84043720 | .text | 1761 | drivers/filesystems/vfatfs/fsctl.c |
| _vfatGetFCBForFile | 0x8404f844 | .text | 1752 | drivers/filesystems/vfatfs/fcb.c |
| _NtWriteFile@36 | 0x8402bc98 | .text | 1664 | ntoskrnl/io/iomgr/iofunc.c |
| _streamout | 0x8404e74c | .text | 1606 | sdk/lib/crt/printf/streamout.c |
| _KeRemoveQueue@12 | 0x8401faf0 | .text | 1592 | ntoskrnl/ke/queue.c |
| _VfatCommonRead | 0x8403fcd0 | .text | 1565 | drivers/filesystems/vfatfs/rw.c |
| _DiskDeviceControl@8 | 0x8400ea8c | .text | 1482 | not established |
| _KeWaitForMultipleObjects@32 | 0x84021960 | .text | 1463 | ntoskrnl/ke/wait.c |
| _ClassInterpretSenseInfo@28.constprop.0 | 0x8400c3b8 | .text | 1452 | drivers/storage/class/classpnp/class.c |
| _XdvdDispatchDirectoryControl@8 | 0x84047fcc | .text | 1431 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _IopDeviceFsIoControl@44 | 0x8401bd10 | .text | 1398 | ntoskrnl/io/iomgr/iofunc.c |
| _PspCreateThread@48.constprop.0 | 0x84039800 | .text | 1381 | ntoskrnl/ps/thread.c |
| _AtaReqStartRequest.lto_priv.0 | 0x840089b8 | .text | 1356 | drivers/storage/ide/atapi/scsi.c |
| _XeLoadXbe.isra.0 | 0x8404a9d8 | .text | 1354 | ntoskrnl/xb/xbe.c |
| _NtQueryInformationFile@20 | 0x840291e0 | .text | 1352 | ntoskrnl/io/iomgr/iofunc.c |
| _NtReadFile@36 | 0x8402a160 | .text | 1290 | ntoskrnl/io/iomgr/iofunc.c |
| _XeNtDuplicateObject@12 | 0x8404b4d8 | .text | 1283 | ntoskrnl/xb/xbe.c |
| _XbScatterGather | 0x840462a4 | .text | 1281 | not established |
| _KeSetSystemTime@16.constprop.0 | 0x84020968 | .text | 1247 | ntoskrnl/ke/clock.c |
| _vfatFindDirSpace | 0x8404f370 | .text | 1235 | drivers/filesystems/vfatfs/dirwr.c |
| _KeWaitForSingleObject@20 | 0x84021f18 | .text | 1203 | ntoskrnl/ke/wait.c |
| _NtQueryDirectoryFile@44 | 0x84028c44 | .text | 1195 | ntoskrnl/io/iomgr/iofunc.c |
| _NxcGetBlock.lto_priv.0 | 0x8402db08 | .text | 1193 | ntoskrnl/xb/mm/cache.c |
| _Phase1Initialization@4 | 0x84038ee8 | .text | 1137 | ntoskrnl/ex/init.c |
| _DiskInitFdo@4 | 0x8400f66c | .text | 1135 | not established |
| _ClassReadDriveCapacity@4 | 0x8400cb28 | .text | 1126 | drivers/storage/class/classpnp/class.c |
| _VfatSetAllocationSizeInformation | 0x84044914 | .text | 1116 | drivers/filesystems/vfatfs/finfo.c |
| _ClassSendSrbSynchronous@20 | 0x8400d48c | .text | 1114 | drivers/storage/class/classpnp/class.c |
| _XdvdResolvePath | 0x8404922c | .text | 1101 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KeBugCheckWithTf@24 | 0x8401de78 | .text | 1100 | ntoskrnl/ke/bug.c |
| _AtaPortSelectTimings | 0x84006670 | .text | 1030 | drivers/storage/ide/atapi/dev_timings.c |
| _ObpLookupEntryDirectory@20 | 0x84033dd4 | .text | 1028 | ntoskrnl/ob/obdir.c |
| _NxVmAllocateVirtualMemory@20 | 0x8402d42c | .text | 1015 | ntoskrnl/xb/mm/vm.c |
| _AmdSetTransferMode | 0x8400399c | .text | 1013 | drivers/storage/ide/pciidex/chipset/amd.c |
| _XeNtQueryDirectoryObject@24 | 0x8404c0b0 | .text | 1013 | ntoskrnl/xb/xbe.c |
| _IoCreateDriver@8 | 0x8407461c | INIT | 992 | ntoskrnl/io/iomgr/driver.c |
| _ExCreateHandle@8 | 0x8401172c | .text | 988 | ntoskrnl/ex/handle.c |
| _KiTimerExpiration@16 | 0x84024ef4 | .text | 984 | ntoskrnl/ke/dpc.c |
| _ObpCreateHandle@40 | 0x84032e88 | .text | 980 | ntoskrnl/ob/obhandle.c |
| _ObOpenObjectByName@28.constprop.0 | 0x84031ae0 | .text | 975 | ntoskrnl/ob/obhandle.c |
| _DiskSetCacheInformation@8 | 0x8400fc90 | .text | 955 | not established |
| _DiskFdoProcessError@16 | 0x8400f05c | .text | 934 | not established |
| _XcpPKDecPrivate@12 | 0x84047380 | .text | 930 | ntoskrnl/xb/crypto.c |
| @IofCompleteRequest@8 | 0x8401a7b0 | .text | 924 | ntoskrnl/io/iomgr/irp.c |
| _KeDelayExecutionThread@12 | 0x8401e738 | .text | 919 | ntoskrnl/ke/wait.c |
| _FsRtlIsNameInExpression@16.constprop.0 | 0x84014d18 | .text | 881 | ntoskrnl/fsrtl/name.c |
| _ObpDeleteNameCheck@4 | 0x840333e4 | .text | 870 | ntoskrnl/ob/obname.c |
| _NtQueryVolumeInformationFile@20 | 0x84029c74 | .text | 867 | ntoskrnl/io/iomgr/iofunc.c |
| _DiskAddDevice@8 | 0x8400e710 | .text | 850 | not established |
| _ObpParseSymbolicLink@40 | 0x84034c48 | .text | 836 | ntoskrnl/ob/oblink.c |
| _NxkPageSupplyTakeRunRelocate | 0x8402f2ec | .text | 835 | ntoskrnl/xb/mm/pagesupply.c |
| _VfatCheckForDismount | 0x8403f6e4 | .text | 835 | drivers/filesystems/vfatfs/misc.c |
| _XdvdDispatchRead@8 | 0x84048afc | .text | 835 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _CcZeroData@16.constprop.0 | 0x8400a67c | .text | 832 | ntoskrnl/xb/mm/cache.c |
| _PciPnpControl@8 | 0x840388a0 | .text | 819 | not established |
| _ReadVolumeLabel.lto_priv.0 | 0x8403b72c | .text | 818 | drivers/filesystems/vfatfs/fsctl.c |
| _ObQueryNameString@16 | 0x84031eb0 | .text | 800 | ntoskrnl/ob/obname.c |
| _NtSetTimer@28 | 0x8402b6c4 | .text | 799 | ntoskrnl/ex/timer.c |
| _HaliRegisterBusHandler@32 | 0x84016178 | .text | 798 | hal/halx86/legacy/bus/bushndlr.c |
| _ObpIncrementHandleCount@24 | 0x840339b4 | .text | 769 | ntoskrnl/ob/obhandle.c |
| _IopCreateFile@64 | 0x8401b5f8 | .text | 763 | ntoskrnl/io/iomgr/file.c |
| _VidBitBlt@12 | 0x8407546c | INIT | 752 | drivers/base/bootvid/common.c |
| _PataStartIo | 0x84036d20 | .text | 749 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _KiDispatchInterrupt@0 | 0x840231d8 | .text | 747 | ntoskrnl/ke/i386/thrdini.c |
| _XcpModExp@20 | 0x84047094 | .text | 745 | ntoskrnl/xb/crypto.c |
| _IopCreateDevice@32 | 0x8401b314 | .text | 740 | not established |
| _ClassCreateDeviceObject@20.constprop.0 | 0x8400b268 | .text | 737 | drivers/storage/class/classpnp/class.c |
| _HalpGetDmaAdapter@12 | 0x84016ce0 | .text | 736 | hal/halx86/generic/dma.c |
| _ClassReadWrite@8 | 0x8400cf90 | .text | 732 | drivers/storage/class/classpnp/class.c |
| _IopCompleteRequest@20 | 0x8401b038 | .text | 732 | ntoskrnl/io/iomgr/irp.c |
| @KeUpdateSystemTime@12 | 0x840215b8 | .text | 732 | ntoskrnl/ke/time.c |
| _IoReadPartitionTableEx@8.constprop.0 | 0x84019f1c | .text | 721 | ntoskrnl/fstub/fstubex.c |
| _ServiceTransferRequest | 0x8403e1dc | .text | 709 | not established |
| _RawMountVolume@4 | 0x8403b448 | .text | 706 | ntoskrnl/io/iomgr/rawfs.c |
| _ClassCreateClose@8 | 0x8400afac | .text | 697 | not established |
| _KeTrapFrameToContext@12.constprop.0 | 0x840212e4 | .text | 691 | ntoskrnl/ke/i386/exp.c |
| _VfatRead | 0x8404424c | .text | 687 | drivers/filesystems/vfatfs/rw.c |
| _AtaReqCompleteRequest.lto_priv.0 | 0x84007b4c | .text | 683 | drivers/storage/ide/atapi/scsi.c |
| _PataProcessRequest | 0x840367e4 | .text | 680 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _VfatHasFileSystem.lto_priv.0 | 0x84043270 | .text | 672 | drivers/filesystems/vfatfs/fsctl.c |
| _XdvdDispatchFileSystemControl@8 | 0x84048564 | .text | 658 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KeInitThread@36 | 0x8401ee6c | .text | 655 | ntoskrnl/ke/thrdobj.c |
| _XeObCreateObject@16 | 0x8404cd24 | .text | 654 | ntoskrnl/xb/obcreate.c |
| _PciIdeXAddDevice@8 | 0x84037230 | .text | 652 | drivers/storage/ide/pciidex/pciidex.c |
| _NxcPinCommon.lto_priv.0 | 0x8402e1bc | .text | 643 | ntoskrnl/xb/mm/cache.c |
| _InitializeTransferPackets | 0x84018234 | .text | 634 | not established |
| _PdoDispatchPnp@8 | 0x84038c54 | .text | 634 | ntoskrnl/xb/devtree.c |
| _MmLockUnlockBufferPages@12 | 0x8402716c | .text | 632 | ntoskrnl/xb/mm/api.c |
| _XdvdDispatchCreate@8 | 0x84047d08 | .text | 625 | drivers/filesystems/xdvdfs/xdvdfs.c |
| @KiDeferredReadyThread@4 | 0x84022a9c | .text | 624 | ntoskrnl/ke/thrdschd.c |
| _KeContextToTrapFrame@20.constprop.0 | 0x8401e4d0 | .text | 616 | ntoskrnl/ke/i386/exp.c |
| _CcUninitializeCacheMap@12.constprop.0 | 0x8400a340 | .text | 614 | ntoskrnl/xb/mm/cache.c |
| _WalkFatChain | 0x84045e20 | .text | 610 | drivers/filesystems/vfatfs/fat.c |
| _FATXAddEntry | 0x840142f4 | .text | 602 | drivers/filesystems/vfatfs/dirwr.c |
| _vfatRenameEntry | 0x840507ec | .text | 585 | drivers/filesystems/vfatfs/dirwr.c |
| _XeHalReturnToFirmware@4 | 0x84049a50 | .text | 582 | ntoskrnl/xb/xbe.c |
| _FATXGetNextDirEntry | 0x840146b0 | .text | 578 | drivers/filesystems/vfatfs/direntry.c |
| _HalGetScatterGatherList@32 | 0x84015b24 | .text | 570 | hal/halx86/generic/dma.c |
| _ClassInitialize@12.part.0 | 0x8400c120 | .text | 570 | drivers/storage/class/classpnp/class.c |
| _ExAcquireResourceSharedLite@8 | 0x8401127c | .text | 569 | ntoskrnl/ex/resource.c |
| _IoBuildDeviceIoControlRequest@36 | 0x84018c18 | .text | 567 | ntoskrnl/io/iomgr/irp.c |
| _NewTransferPacket | 0x84027c44 | .text | 565 | not established |
| _RtlUnwind@16 | 0x8403d8fc | .text | 563 | sdk/lib/rtl/i386/except.c |
| _CcInitializeCacheMap@20 | 0x84009f28 | .text | 561 | ntoskrnl/xb/mm/cache.c |
| _XeObInsertObject@16 | 0x8404cfb4 | .text | 560 | ntoskrnl/xb/obcreate.c |
| @KiInsertQueueApc@8 | 0x84023c7c | .text | 558 | ntoskrnl/ke/apc.c |
| _XeNtFreeVirtualMemory@12 | 0x8404b9dc | .text | 556 | ntoskrnl/xb/xbe.c |
| _CcCopyWrite@20 | 0x84009bf8 | .text | 553 | ntoskrnl/xb/mm/cache.c |
| _XeTranslateOa | 0x8404dca8 | .text | 552 | ntoskrnl/xb/xbe.c |
| _KiDeliverApc@12.constprop.0 | 0x84022d0c | .text | 548 | ntoskrnl/ke/apc.c |
| _AtaReqSendRequest | 0x84008494 | .text | 544 | drivers/storage/ide/atapi/scsi.c |
| _VfatQueryVolumeInformation.part.0 | 0x8404402c | .text | 541 | drivers/filesystems/vfatfs/volume.c |
| _NxPoolPagesAlloc | 0x8402d078 | .text | 540 | ntoskrnl/xb/mm/poolpages.c |
| _HalpGrowMapBufferWorker@4 | 0x8401716c | .text | 538 | hal/halx86/generic/dma.c |
| _ObpAllocateObject@24 | 0x840327dc | .text | 538 | ntoskrnl/ob/oblife.c |
| _AttachAndStart.lto_priv.0 | 0x84071fe4 | INIT | 538 | ntoskrnl/xb/devtree.c |
| _MmProbeAndLockPages@12 | 0x840276a8 | .text | 538 | ntoskrnl/mm/ARM3/mdlsup.c |
| _NtCreateSymbolicLinkObject@16 | 0x84028478 | .text | 535 | ntoskrnl/ob/oblink.c |
| _IopDeleteFile@4 | 0x8401ba20 | .text | 533 | ntoskrnl/io/iomgr/file.c |
| _MmAllocateSystemMemory@8 | 0x84026a74 | .text | 530 | ntoskrnl/xb/mm/api.c |
| _CcCopyRead@24 | 0x840099e4 | .text | 529 | ntoskrnl/xb/mm/cache.c |
| _XeNtSetInformationFile@20 | 0x8404ca40 | .text | 524 | ntoskrnl/xb/xbe.c |
| _IoBuildAsynchronousFsdRequest@24 | 0x84018a10 | .text | 519 | ntoskrnl/io/iomgr/irp.c |
| _ObReferenceObjectByHandle@24 | 0x840321d0 | .text | 508 | ntoskrnl/ob/obref.c |
| @KiNpxHandler@12 | 0x84024148 | .text | 507 | ntoskrnl/ke/i386/traphdlr.c |
| _NtFlushBuffersFile@8 | 0x84028810 | .text | 501 | ntoskrnl/io/iomgr/iofunc.c |
| _VfatCleanupFile.lto_priv.0 | 0x8403fa28 | .text | 499 | drivers/filesystems/vfatfs/cleanup.c |
| _SetupReadWriteTransferPacket | 0x8403e5dc | .text | 495 | not established |
| _IoConnectInterrupt@44.constprop.0 | 0x8401915c | .text | 489 | ntoskrnl/io/iomgr/irq.c |
| @KiSetPriorityThread@8 | 0x840248d4 | .text | 487 | ntoskrnl/ke/thrdschd.c |
| _AtaDispatchScsi@8 | 0x84005e64 | .text | 479 | drivers/storage/ide/atapi/scsi.c |
| _NxkSignalAndWaitForSingleObjectMode@20 | 0x8402f9b0 | .text | 478 | ntoskrnl/ob/obwait.c |
| _PataResetChannel | 0x84036a98 | .text | 477 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _FAT32FindAndMarkAvailableCluster | 0x84013eb0 | .text | 474 | drivers/filesystems/vfatfs/fat.c |
| _ObpDeleteObject@8 | 0x8403374c | .text | 474 | ntoskrnl/ob/oblife.c |
| _IopQueryDeviceInformation@24 | 0x8401d370 | .text | 464 | ntoskrnl/io/iomgr/iofunc.c |
| _ObReferenceObjectByName@32.constprop.0 | 0x840323cc | .text | 462 | ntoskrnl/ob/obref.c |
| _RetryTransferPacket | 0x8403ba98 | .text | 461 | not established |
| _InbvDisplayString@4 | 0x84017ff8 | .text | 460 | ntoskrnl/inbv/inbv.c |
| _FscSetCacheSize@4 | 0x840153ec | .text | 459 | ntoskrnl/xb/mm/cache.c |
| _NxcPagingIo | 0x8402dff0 | .text | 458 | ntoskrnl/xb/mm/cache.c |
| _IopCloseFile@20.part.0 | 0x8401ae6c | .text | 458 | ntoskrnl/io/iomgr/file.c |
| _XdvdDispatchQueryInformation@8 | 0x840487f8 | .text | 457 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _vfatNewFCB | 0x84050334 | .text | 452 | drivers/filesystems/vfatfs/fcb.c |
| _NxvCommitRange | 0x840302d0 | .text | 452 | ntoskrnl/xb/mm/vm.c |
| _ClassDeviceControl@8 | 0x8400b54c | .text | 451 | drivers/storage/class/classpnp/class.c |
| _FdoEnumerateDevices.isra.0 | 0x84014a28 | .text | 450 | drivers/bus/pci/fdo.c |
| _ClassModeSense@16.constprop.0 | 0x8400c964 | .text | 449 | drivers/storage/class/classpnp/class.c |
| _FAT16FindAndMarkAvailableCluster | 0x84013968 | .text | 448 | drivers/filesystems/vfatfs/fat.c |
| _XeNtQueryVirtualMemory@8 | 0x8404c75c | .text | 448 | ntoskrnl/xb/xbe.c |
| _ObCreateObject@36.constprop.0 | 0x840306d8 | .text | 447 | ntoskrnl/ob/oblife.c |
| _XcpKeyTable@12 | 0x84046ed8 | .text | 444 | ntoskrnl/xb/crypto.c |
| _ExpWorkerThreadEntryPoint@4 | 0x8401365c | .text | 443 | ntoskrnl/ex/work.c |
| _NtCancelTimer@8 | 0x84027eac | .text | 442 | ntoskrnl/ex/timer.c |
| _TranslateResourceList.lto_priv.0 | 0x840752b4 | INIT | 440 | ntoskrnl/xb/devtree.c |
| _XcpVerifyPKCS1Signature@12 | 0x84047a68 | .text | 432 | ntoskrnl/xb/crypto.c |
| _NxMmFreeContiguousMemory@4 | 0x8402ca04 | .text | 429 | ntoskrnl/xb/mm/contig.c |
| _NtSetSystemTime@8 | 0x8402b518 | .text | 427 | ntoskrnl/ex/time.c |
| _IoFreeMapRegisters@12 | 0x84019904 | .text | 426 | hal/halx86/generic/dma.c |
| _A_SHAUpdate@12 | 0x840037f8 | .text | 417 | sdk/lib/cryptlib/sha1.c |
| _DiskGetCacheInformation@8 | 0x8400f404 | .text | 417 | not established |
| _AtaReqSetFixedAtaSenseData | 0x840086b4 | .text | 416 | drivers/storage/ide/atapi/satl.c |
| _CdromAddDevice@8 | 0x8400a9bc | .text | 415 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _vfatFCBInitializeCacheFromVolume | 0x8404f1b0 | .text | 413 | drivers/filesystems/vfatfs/dirwr.c |
| _EnsureChildDevNode.lto_priv.0 | 0x84073f90 | INIT | 413 | ntoskrnl/xb/devtree.c |
| _NxcFlushBlock | 0x8402d824 | .text | 413 | ntoskrnl/xb/mm/cache.c |
| _RtlTimeFieldsToTime@8 | 0x8403d2d0 | .text | 411 | sdk/lib/rtl/time.c |
| _XeThreadTrampoline@4.lto_priv.0 | 0x8404db0c | .text | 410 | ntoskrnl/xb/xbe.c |
| _NxDrainShutdownNotifications | 0x8402c4b0 | .text | 409 | not established |
| @ExReleaseResourceLite@4 | 0x840124a0 | .text | 408 | ntoskrnl/ex/resource.c |
| _NtYieldExecution@0 | 0x8402c318 | .text | 408 | ntoskrnl/ke/thrdschd.c |
| _MmCreateKernelStackEx@12 | 0x84026d9c | .text | 407 | ntoskrnl/mm/ARM3/procsup.c |
| _VfatFlushVolume | 0x84042ec4 | .text | 406 | drivers/filesystems/vfatfs/flush.c |
| _EnqueueFreeTransferPacket | 0x84010ee0 | .text | 406 | not established |
| _NxMmAllocateContiguousMemoryEx@20 | 0x8402c6d8 | .text | 404 | ntoskrnl/xb/mm/contig.c |
| @KiTrap07Handler@4 | 0x840258d0 | .text | 400 | ntoskrnl/ke/i386/traphdlr.c |
| _KiInsertQueue@12 | 0x84023af0 | .text | 394 | ntoskrnl/ke/queue.c |
| @KiTrap13Handler@4 | 0x84026190 | .text | 392 | ntoskrnl/ke/i386/traphdlr.c |
| _ExAllocatePoolWithTag@12 | 0x840115a8 | .text | 388 | ntoskrnl/xb/mm/pool.c |
| _ObpCloseHandle@8 | 0x84032c10 | .text | 388 | ntoskrnl/ob/obhandle.c |
| _XeNtProtectVirtualMemory@16 | 0x8404bd94 | .text | 387 | ntoskrnl/xb/xbe.c |
| _ExQueryNonVolatileSetting@20 | 0x84012074 | .text | 384 | ntoskrnl/xb/eeprom.c |
| _VfatShutdown@8 | 0x84044d70 | .text | 384 | drivers/filesystems/vfatfs/shutdown.c |
| _AtaCalculateTimings.constprop.0 | 0x84004028 | .text | 384 | drivers/storage/ide/pciidex/chipset/pata_generic.c |
| _RtlWalkFrameChain@12 | 0x8403dcf4 | .text | 383 | ntoskrnl/rtl/libsupp.c |
| _IoCheckShareAccess@20 | 0x84018fdc | .text | 383 | ntoskrnl/io/iomgr/file.c |
| _RtlpCallHandler | 0x8403de9c | .text | 382 | sdk/lib/rtl/i386/except.c |
| _SubmitTransferPacket | 0x8403e894 | .text | 382 | not established |
| _vfatOpenRootFCB | 0x840504f8 | .text | 377 | drivers/filesystems/vfatfs/fcb.c |
| _RtlFindClearBitsAndSet@12.constprop.0 | 0x8403c7cc | .text | 375 | sdk/lib/rtl/bitmap.c |
| _RtlTimeToTimeFields@8 | 0x8403d46c | .text | 375 | sdk/lib/rtl/time.c |
| _AvSendTVEncoderOption@16 | 0x840091bc | .text | 374 | hal/halx86/xbox/av.c |
| _XcpHMAC@28 | 0x84046d60 | .text | 373 | ntoskrnl/xb/crypto.c |
| _ExCreateHandleTable@4.constprop.0 | 0x84074130 | INIT | 373 | ntoskrnl/ex/handle.c |
| _NtQuerySymbolicLinkObject@12 | 0x840299fc | .text | 372 | ntoskrnl/ob/oblink.c |
| @KiSwapContextExit@8 | 0x84024c3c | .text | 371 | ntoskrnl/ke/i386/thrdini.c |
| _NxkEepromOpen.lto_priv.0 | 0x8402e59c | .text | 369 | ntoskrnl/xb/eeprom.c |
| _FAT32CountAvailableClusters | 0x84013d3c | .text | 369 | drivers/filesystems/vfatfs/fat.c |
| _VfatReadDiskPartial | 0x840445b8 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c |
| _VfatWriteDiskPartial | 0x84045b64 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c |
| _MmMapIoSpace@16.constprop.0 | 0x8402741c | .text | 367 | ntoskrnl/mm/ARM3/iosup.c |
| _KeSetTimerEx@20 | 0x84020e7c | .text | 367 | ntoskrnl/ke/timerobj.c |
| _ClasspRetryRequestDpc@16 | 0x8400dce0 | .text | 366 | drivers/storage/class/classpnp/class.c |
| _vfatInitFCBFromDirEntry | 0x8404ffe4 | .text | 365 | drivers/filesystems/vfatfs/fcb.c |
| _AtaReqDispatchRequest | 0x840080ec | .text | 361 | drivers/storage/ide/atapi/scsi.c |
| _MiReserveAlignedSystemPtes@12.constprop.0 | 0x840268c4 | .text | 358 | ntoskrnl/mm/ARM3/syspte.c |
| _XdvdMatchName | 0x84048ff8 | .text | 355 | drivers/filesystems/xdvdfs/xdvdfs.c |
| @KiTrap0DHandler@4 | 0x84025d2c | .text | 353 | ntoskrnl/ke/i386/traphdlr.c |
| _XcpPKEncPublic@12 | 0x84047724 | .text | 352 | ntoskrnl/xb/crypto.c |
| _FATXDelEntry | 0x84014550 | .text | 352 | drivers/filesystems/vfatfs/dirwr.c |
| _InterpretCapacityData | 0x840184b0 | .text | 352 | not established |
| _NxkWaitForMultipleObjectsMode@24.part.0 | 0x8402fb90 | .text | 350 | ntoskrnl/ob/obwait.c |
| _HalpInitPhase1 | 0x84074444 | INIT | 348 | hal/halx86/xbox/halinit.c |
| _AtaDispatchDeviceControl@8 | 0x84004774 | .text | 347 | drivers/storage/ide/atapi/ioctl.c |
| _KeConnectInterrupt@4 | 0x8401e374 | .text | 346 | ntoskrnl/ke/i386/irqobj.c |
| _NxkMmEnsureXboxWindows | 0x8402ec40 | .text | 345 | ntoskrnl/xb/mm/init.c |
| _NxPhyInitialize@8 | 0x8402cf20 | .text | 343 | hal/halx86/xbox/phy.c |
| _PsSuspendThread@8 | 0x8403966c | .text | 343 | ntoskrnl/ps/state.c |
| _VfatOpenFile.lto_priv.0 | 0x84043ed0 | .text | 340 | drivers/filesystems/vfatfs/create.c |
| _ApplyPalette.lto_priv.0 | 0x84003d94 | .text | 340 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _XeKeInsertQueueApc@16 | 0x8404a61c | .text | 339 | ntoskrnl/xb/xbe.c |
| _CdromDeviceControl@8 | 0x8400ab5c | .text | 336 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _FAT16CountAvailableClusters | 0x84013818 | .text | 335 | drivers/filesystems/vfatfs/fat.c |
| _ObpDecrementHandleCount@16 | 0x8403325c | .text | 331 | ntoskrnl/ob/obhandle.c |
| _RtlUnicodeStringToInteger@12 | 0x8403d6bc | .text | 329 | not established |
| _IoFreeAdapterChannel@4 | 0x84019728 | .text | 329 | hal/halx86/generic/dma.c |
| _KiDispatchException@20.constprop.0 | 0x84023014 | .text | 329 | ntoskrnl/ke/i386/exp.c |
| _NxpContigTakeSlot.lto_priv.0 | 0x8402fd2c | .text | 328 | ntoskrnl/xb/mm/contig.c |
| _DesBlock | 0x8400e2f0 | .text | 326 | ntoskrnl/xb/crypto.c |
| _CcSetFileSizes@8 | 0x8400a1f8 | .text | 326 | ntoskrnl/xb/mm/cache.c |
| _IopPerformSynchronousRequest@28.constprop.0 | 0x8401d228 | .text | 325 | ntoskrnl/io/iomgr/iofunc.c |
| _KeGetBugMessageText@8 | 0x8401ed14 | .text | 325 | ntoskrnl/ke/bug.c |
| _AtaDeviceAnalyzeDmaError.isra.0 | 0x8400434c | .text | 324 | drivers/storage/ide/atapi/dev_error.c |
| _XeLoadSection@4 | 0x8404a894 | .text | 324 | not established |
| _NxcFlushMap.lto_priv.0 | 0x8402d9c4 | .text | 323 | ntoskrnl/xb/mm/cache.c |
| _VfatUpdateEntry | 0x84044f20 | .text | 321 | drivers/filesystems/vfatfs/dirwr.c |
| @ExpWaitForResource@8 | 0x8401351c | .text | 319 | ntoskrnl/ex/resource.c |
| _PspDeleteThread@4 | 0x84039d68 | .text | 319 | ntoskrnl/ps/kill.c |
| _AtaAddChannel@8 | 0x84003ee8 | .text | 318 | drivers/storage/ide/atapi/atapi.c |
| _HalpScatterGatherAdapterControl@16 | 0x84017734 | .text | 316 | hal/halx86/generic/dma.c |
| _RtlDispatchException@8 | 0x8403c3b8 | .text | 315 | sdk/lib/rtl/i386/except.c |
| _ClasspReleaseQueue | 0x8400dba4 | .text | 315 | drivers/storage/class/classpnp/class.c |
| _FAT32GetNextCluster | 0x8401408c | .text | 312 | drivers/filesystems/vfatfs/fat.c |
| _XdvdDispatchQueryVolumeInformation@8 | 0x840489c4 | .text | 312 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KiTrap02Handler | 0x84025450 | .text | 309 | ntoskrnl/ke/i386/traphdlr.c |
| _KeSetBasePriorityThread@8 | 0x84020538 | .text | 309 | ntoskrnl/ke/thrdobj.c |
| _FATXIsDirectoryEmpty | 0x840148f4 | .text | 308 | drivers/filesystems/vfatfs/direntry.c |
| _BusSetData@20 | 0x8400986c | .text | 308 | ntoskrnl/xb/devtree.c |
| _IoCreateStreamFileObject@8.constprop.0 | 0x84019408 | .text | 307 | ntoskrnl/io/iomgr/file.c |
| _vfatUpdateFCB | 0x84050a88 | .text | 306 | drivers/filesystems/vfatfs/fcb.c |
| _HalpSetPCIData@24 | 0x84017870 | .text | 305 | hal/halx86/legacy/bus/pcibus.c |
| _XeNtQueryDirectoryFile@40 | 0x8404bf7c | .text | 305 | ntoskrnl/xb/xbe.c |
| _BnMontMul | 0x84009438 | .text | 303 | ntoskrnl/xb/crypto.c |
| _FAT32WriteCluster | 0x840141c4 | .text | 303 | drivers/filesystems/vfatfs/fat.c |
| _VfatRenameChildFCB.lto_priv.0 | 0x840447e4 | .text | 303 | drivers/filesystems/vfatfs/finfo.c |
| _ClassGetDescriptor@12 | 0x8400bfc0 | .text | 302 | drivers/storage/class/classpnp/class.c |
| _XePsCreateSystemThreadEx@40 | 0x8404d7d4 | .text | 302 | ntoskrnl/xb/xbe.c |
| _NtRemoveIoCompletion@20 | 0x8402a738 | .text | 302 | ntoskrnl/io/iomgr/iocomp.c |
| _ObpCaptureObjectName@16 | 0x84032a90 | .text | 301 | ntoskrnl/ob/oblife.c |
| _MiReleaseSystemPtes@12.constprop.0 | 0x84026798 | .text | 299 | ntoskrnl/mm/ARM3/syspte.c |
| _NxkMmRestoreInitPages | 0x8402eec0 | .text | 295 | not established |
| _NxkRefurbSector | 0x8402f730 | .text | 295 | ntoskrnl/xb/refurb.c |
| _HalpGetPCIData@24 | 0x84016fc0 | .text | 294 | hal/halx86/legacy/bus/pcibus.c |
| _IoAllocateMdl@20.constprop.0 | 0x84018850 | .text | 293 | ntoskrnl/io/iomgr/iomdl.c |
| @ObfDereferenceDeviceMap@4 | 0x84032658 | .text | 292 | ntoskrnl/ob/devicemap.c |
| _KeDisconnectInterrupt@4 | 0x8401ead0 | .text | 288 | ntoskrnl/ke/i386/irqobj.c |
| @KiTrap0EHandler@4 | 0x84025e90 | .text | 287 | ntoskrnl/ke/i386/traphdlr.c |
| _XdvdEnumerateTable | 0x84048ed8 | .text | 287 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _NtCreateTimer@16 | 0x84028690 | .text | 285 | ntoskrnl/ex/timer.c |
| _MmUnlockPages@4 | 0x84027a64 | .text | 284 | ntoskrnl/mm/ARM3/mdlsup.c |
| _XeObReferenceObjectByName@20 | 0x8404d470 | .text | 283 | ntoskrnl/xb/xbe.c |
| _IoAllocateIrp@8 | 0x84018734 | .text | 282 | ntoskrnl/io/iomgr/irp.c |
| @KiExitDispatcher@4 | 0x84023784 | .text | 282 | ntoskrnl/ke/wait.c |
| _ExAcquireResourceExclusiveLite@8 | 0x84011164 | .text | 280 | ntoskrnl/ex/resource.c |
| _VfatLockOrUnlockVolume.lto_priv.0 | 0x84043510 | .text | 280 | drivers/filesystems/vfatfs/fsctl.c |
| @HalpClockInterruptHandler@4 | 0x840166fc | .text | 280 | hal/halx86/generic/timer.c |
| @KiRaiseSecurityCheckFailureHandler@4 | 0x84024470 | .text | 278 | ntoskrnl/ke/i386/traphdlr.c |
| _XeObOpenObjectByPointer@12 | 0x8404d29c | .text | 278 | ntoskrnl/xb/xbe.c |
| _ExSaveNonVolatileSetting@16 | 0x8401266c | .text | 277 | ntoskrnl/xb/eeprom.c |
| _NxMmSetAddressProtect@12 | 0x8402cdd0 | .text | 276 | ntoskrnl/xb/mm/iospace.c |
| _MmMapLockedPagesSpecifyCache@24.constprop.0 | 0x8402758c | .text | 276 | not established |
| @KiRetireDpcList@4 | 0x840245bc | .text | 275 | ntoskrnl/ke/dpc.c |
| _RtlExtendedMagicDivide@20 | 0x8403c6b8 | .text | 274 | sdk/lib/rtl/largeint.c |
| @KiInsertTreeTimer@12 | 0x84023f3c | .text | 272 | ntoskrnl/ke/timerobj.c |
| _AtaDeviceSetAddressingMode | 0x84004668 | .text | 267 | drivers/storage/ide/atapi/enum.c |
| _FAT16GetNextCluster | 0x84013b28 | .text | 266 | drivers/filesystems/vfatfs/fat.c |
| _IopShutdownBaseFileSystems@4 | 0x8401d540 | .text | 266 | ntoskrnl/io/iomgr/volume.c |
| _RawCheckForDismount@8 | 0x8403aafc | .text | 263 | ntoskrnl/io/iomgr/rawfs.c |
| _KeReleaseMutant@16 | 0x8401f800 | .text | 263 | ntoskrnl/ke/mutex.c |
| _FAT16WriteCluster | 0x84013c34 | .text | 262 | drivers/filesystems/vfatfs/fat.c |
| @KiEoiHelper@4 | 0x8402367c | .text | 261 | ntoskrnl/ke/i386/traphdlr.c |
| _AtaReqDeviceQueueDispatchNextRequest | 0x84007fc0 | .text | 261 | drivers/storage/ide/atapi/scsi.c |
| _NtCreateEvent@20 | 0x84028290 | .text | 260 | ntoskrnl/ex/event.c |
| _ClassSendDeviceIoControlSynchronous@28 | 0x8400d314 | .text | 260 | drivers/storage/class/classpnp/class.c |
| _NtQueryTimer@20 | 0x84029b70 | .text | 258 | ntoskrnl/ex/timer.c |
| @HalpApcInterruptHandler@4 | 0x840165f4 | .text | 258 | hal/halx86/pic/pic.c |
| _NxMmPersistContiguousMemory@12 | 0x8402cc6c | .text | 257 | ntoskrnl/xb/mm/contig.c |
| _SendQueryBusRelations.lto_priv.0 | 0x840750b8 | INIT | 257 | ntoskrnl/xb/devtree.c |
| _IoSetShareAccess@16 | 0x8401a400 | .text | 257 | ntoskrnl/io/iomgr/file.c |
| _IoRegisterFileSystem@4 | 0x84074a58 | INIT | 257 | ntoskrnl/io/iomgr/volume.c |
| @KiTrap06Handler@4 | 0x840257d0 | .text | 254 | ntoskrnl/ke/i386/traphdlr.c |
| _NxkPageSupplyTakeZero@4.constprop.0 | 0x8402f630 | .text | 253 | ntoskrnl/xb/mm/pagesupply.c |
| _NxkIdeUnbindChannel | 0x8402ea2c | .text | 252 | not established |
| _XcpBlockCryptCBC@28 | 0x84046c1c | .text | 251 | ntoskrnl/xb/crypto.c |
| _DiskStartFdo@4 | 0x8401004c | .text | 251 | not established |
| _NtQueryMutant@20 | 0x84029810 | .text | 250 | ntoskrnl/ex/mutant.c |
| _KeSaveFloatingPointState@4 | 0x8402043c | .text | 249 | not established |
| _XeNtQueryFullAttributesFile@8 | 0x8404c4dc | .text | 249 | ntoskrnl/xb/xbe.c |
| _ExpExpandResourceOwnerTable@8 | 0x84013188 | .text | 248 | ntoskrnl/ex/resource.c |
| _DesLoadTable | 0x8400e4d0 | .text | 248 | ntoskrnl/xb/crypto.c |
| _A_SHAFinal@8 | 0x84003700 | .text | 248 | sdk/lib/cryptlib/sha1.c |
| _HalpXboxSmBusTransfer.lto_priv.0 | 0x84017c88 | .text | 247 | hal/halx86/xbox/smbus.c |
| _ClassSetMediaChangeState@12.constprop.0 | 0x8400d8e8 | .text | 247 | drivers/storage/class/classpnp/autorun.c |
| _SendStart.lto_priv.0 | 0x840751bc | INIT | 247 | ntoskrnl/xb/devtree.c |
| _DiskReadWriteVerification@8 | 0x8400fb98 | .text | 246 | not established |
| _KiDumpParameterImages@16.constprop.0 | 0x84023584 | .text | 245 | ntoskrnl/ke/bug.c |
| _NtQueueApcThread@20 | 0x84029fd8 | .text | 244 | ntoskrnl/ps/state.c |
| _ObpCloseHandleTableEntry@20 | 0x84032d94 | .text | 244 | ntoskrnl/ob/obhandle.c |
| _vfatPrepareTargetForRename.isra.0 | 0x84050674 | .text | 243 | drivers/filesystems/vfatfs/finfo.c |
| _VfatBuildRequest@8 | 0x8403f5f0 | .text | 242 | drivers/filesystems/vfatfs/misc.c |
| _CcFlushCache@16 | 0x84009e34 | .text | 241 | ntoskrnl/xb/mm/cache.c |
| _KiAdjustQuantumThread@4 | 0x84022560 | .text | 241 | ntoskrnl/ke/thrdschd.c |
| @ExfAcquirePushLockShared@4 | 0x84012930 | .text | 240 | ntoskrnl/ex/pushlock.c |
| _AtaPortQueueEvent | 0x84006580 | .text | 240 | drivers/storage/ide/atapi/portstate.c |
| _XeNtCreateSemaphore@16 | 0x8404b2a8 | .text | 240 | ntoskrnl/xb/xbe.c |
| _IssueSyncIoControlRequest.constprop.0 | 0x8401db24 | .text | 238 | drivers/storage/partmgr/utils.c |
| _XeNtCreateEvent@16 | 0x8404b018 | .text | 238 | ntoskrnl/xb/xbe.c |
| _NtQueryEvent@20 | 0x840290f0 | .text | 237 | ntoskrnl/ex/event.c |
| _NtQuerySemaphore@20 | 0x8402990c | .text | 237 | ntoskrnl/ex/sem.c |
| @KiUnlinkThread@8 | 0x84026408 | .text | 237 | ntoskrnl/ke/wait.c |
| _AtaPortSendRequest | 0x84006a78 | .text | 236 | drivers/storage/ide/atapi/portstate.c |
| _RtlCharToInteger@12 | 0x8403bfac | .text | 235 | not established |
| _BuildResourceList.lto_priv.0 | 0x840096a4 | .text | 234 | ntoskrnl/xb/devtree.c |
| @KiServiceExit2@4 | 0x840247e8 | .text | 233 | ntoskrnl/ke/i386/traphdlr.c |
| _XeNtDeleteFile@4 | 0x8404b3ec | .text | 233 | ntoskrnl/xb/xbe.c |
| _vfatMakeFullName | 0x84050200 | .text | 231 | drivers/filesystems/vfatfs/fcb.c |
| _NtQueryIoCompletion@20 | 0x84029728 | .text | 231 | ntoskrnl/io/iomgr/iocomp.c |
| @KiSignalTimer@4 | 0x84024abc | .text | 231 | ntoskrnl/ke/timerobj.c |
| _ExDestroyHandle@12 | 0x84011bf4 | .text | 229 | ntoskrnl/ex/handle.c |
| _NxMmClaimGpuInstanceMemory@8 | 0x8402c86c | .text | 229 | ntoskrnl/xb/mm/contig.c |
| _HalpAllocateBusHandler@24.constprop.0 | 0x84074360 | INIT | 228 | hal/halx86/legacy/bussupp.c |
| _NtCreateIoCompletion@16 | 0x84028394 | .text | 228 | ntoskrnl/io/iomgr/iocomp.c |
| _SetupDriveCapacityTransferPacket | 0x8403e4f8 | .text | 227 | not established |
| _KiDeliverUserApcs@0 | 0x84022f30 | .text | 227 | ntoskrnl/ke/apc.c |
| _KeSetEventBoostPriority@8 | 0x8402077c | .text | 226 | ntoskrnl/ke/eventobj.c |
| _NtCreateDirectoryObject@12 | 0x840281ac | .text | 226 | ntoskrnl/ob/obdir.c |
| _AtaReqWaitForOutstandingIoToComplete | 0x84008f94 | .text | 225 | drivers/storage/ide/atapi/scsi.c |
| _KeSetEvent@12 | 0x84020698 | .text | 225 | ntoskrnl/ke/eventobj.c |
| @ExfAcquirePushLockExclusive@4 | 0x84012850 | .text | 224 | ntoskrnl/ex/pushlock.c |
| _KeQueryPerformanceCounter@4 | 0x8401f690 | .text | 224 | hal/halx86/generic/timer.c |
| _MmDeleteKernelStackEx@12 | 0x84026f34 | .text | 223 | ntoskrnl/mm/ARM3/procsup.c |
| _ExFreePoolWithTag@8 | 0x84011cfc | .text | 222 | ntoskrnl/xb/mm/pool.c |
| _MmQueryStatistics@4 | 0x84027988 | .text | 220 | ntoskrnl/xb/mm/api.c |
| @KiUnexpectedInterruptTailHandler@4 | 0x8402632c | .text | 219 | ntoskrnl/ke/i386/irqobj.c |
| _LdrpAccessResource@16 | 0x840265f0 | .text | 219 | not established |
| _RtlAnsiStringToUnicodeString@12 | 0x8403bcc8 | .text | 218 | sdk/lib/rtl/unicode.c |
| _PartMgrAddDevice@8 | 0x840351b0 | .text | 216 | drivers/storage/partmgr/partmgr.c |
| _ClassClaimDevice@8 | 0x8400aed4 | .text | 215 | drivers/storage/class/classpnp/class.c |
| _ExpDeleteTimer@4 | 0x840130b0 | .text | 213 | ntoskrnl/ex/timer.c |
| _CleanupTransferPacketToWorkingSetSize | 0x8400dfec | .text | 213 | not established |
| _FscInvalidateIdleBlocks@0 | 0x84015314 | .text | 213 | ntoskrnl/xb/mm/cache.c |
| _XeDismountNamedVolume | 0x8404982c | .text | 212 | ntoskrnl/xb/xbe.c |
| _CcUnpinData@4 | 0x8400a5a8 | .text | 211 | ntoskrnl/xb/mm/cache.c |
| _AtaReqFlushDeviceQueue | 0x84008258 | .text | 209 | drivers/storage/ide/atapi/scsi.c |
| _ClasspUpdateDiskProperties@8 | 0x8400df18 | .text | 209 | drivers/storage/class/classpnp/class.c |
| _XdvdDispatchClose@8 | 0x84047c34 | .text | 209 | drivers/filesystems/xdvdfs/xdvdfs.c |
| @KiSwapThread@8 | 0x84024db0 | .text | 209 | ntoskrnl/ke/thrdschd.c |
| _RtlUnicodeStringToAnsiString@12 | 0x8403d5ec | .text | 208 | sdk/lib/rtl/unicode.c |
| _VfatBlockDeviceIoControl.constprop.0 | 0x8403f520 | .text | 208 | drivers/filesystems/vfatfs/blockdev.c |
| _DoScroll.constprop.0 | 0x84010e10 | .text | 208 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _IoSynchronousPageWrite@20 | 0x8401a620 | .text | 208 | ntoskrnl/io/iomgr/iofunc.c |
| @KiWaitTest@8 | 0x84026520 | .text | 208 | ntoskrnl/ke/wait.c |
| _ClassAsynchronousCompletion@12 | 0x8400ae04 | .text | 206 | drivers/storage/class/classpnp/class.c |
| @KiTrap03Handler@4 | 0x84025588 | .text | 205 | ntoskrnl/ke/i386/traphdlr.c |
| _VfatLockUserBuffer | 0x84043628 | .text | 205 | drivers/filesystems/vfatfs/misc.c |
| _XdvdReadDirentTable | 0x8404915c | .text | 205 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _VfatMoveEntry | 0x84043e04 | .text | 204 | drivers/filesystems/vfatfs/dirwr.c |
| _AtaReqStartIo | 0x840088ec | .text | 204 | drivers/storage/ide/atapi/scsi.c |
| _NtContinue@8 | 0x840280e0 | .text | 204 | ntoskrnl/ke/except.c |
| @KeWaitForGate@12.constprop.0 | 0x84021894 | .text | 203 | ntoskrnl/ke/gate.c |
| _NtReleaseSemaphore@12 | 0x8402a66c | .text | 201 | ntoskrnl/ex/sem.c |
| _XeUnloadSection@4 | 0x8404ded0 | .text | 201 | not established |
| _IopDeleteDevice@4 | 0x8401b8f4 | .text | 200 | ntoskrnl/io/iomgr/device.c |
| @KiTrap01Handler@4 | 0x84025388 | .text | 200 | ntoskrnl/ke/i386/traphdlr.c |
| _AtaPortNotification | 0x8400645c | .text | 200 | drivers/storage/ide/atapi/portstate.c |
| _NtWaitForSingleObject@12 | 0x8402bb3c | .text | 200 | ntoskrnl/ob/obwait.c |
| _MmFreeSystemMemory@8 | 0x84027034 | .text | 199 | ntoskrnl/xb/mm/api.c |
| _AtaPortIoTimer@8 | 0x84006368 | .text | 199 | drivers/storage/ide/atapi/scsi.c |
| _IopUnloadDevice@4 | 0x8401d89c | .text | 198 | ntoskrnl/io/iomgr/device.c |
| _StepLowMemRetry | 0x8403e7cc | .text | 198 | not established |
| _vfatGrabFCBFromTable | 0x8404ff1c | .text | 197 | drivers/filesystems/vfatfs/fcb.c |
| _Ki386MapAddress@16 | 0x84074c2c | INIT | 196 | ntoskrnl/ke/i386/patpge.c |
| _FsRtlAreNamesEqual@16.constprop.0 | 0x84014c0c | .text | 196 | ntoskrnl/fsrtl/name.c |
| _IoAllocateDriverObjectExtension@16 | 0x84018668 | .text | 196 | ntoskrnl/io/iomgr/driver.c |
| _MmQueryAddressProtect@4 | 0x840278c4 | .text | 195 | ntoskrnl/xb/mm/api.c |
| @ExfReleasePushLock@4 | 0x84012ad0 | .text | 194 | ntoskrnl/ex/pushlock.c |
| _DiskGetPortGeometry | 0x8400f5a8 | .text | 194 | not established |
| _NxPoolPagesFree | 0x8402d294 | .text | 194 | ntoskrnl/xb/mm/poolpages.c |
| _MiFreeInitializationCode@8 | 0x840266d4 | .text | 194 | ntoskrnl/mm/ARM3/sysldr.c |
| @KiRaiseAssertionHandler@4 | 0x84024344 | .text | 192 | ntoskrnl/ke/i386/traphdlr.c |
| _XbSgCompletion@12 | 0x840467a8 | .text | 192 | not established |
| _KiDoBugCheckCallbacks@0 | 0x840234c4 | .text | 192 | ntoskrnl/ke/bug.c |
| _VfatGetBasicInformation | 0x840430e4 | .text | 190 | drivers/filesystems/vfatfs/finfo.c |
| _XeIoCreateDevice@24 | 0x84049e74 | .text | 190 | ntoskrnl/xb/xbe.c |
| @KiChainedDispatch@8 | 0x84022654 | .text | 189 | ntoskrnl/ke/i386/irqobj.c |
| _XeNtCreateMutant@12 | 0x8404b1e8 | .text | 189 | ntoskrnl/xb/xbe.c |
| @KiTrap04Handler@4 | 0x84025658 | .text | 188 | ntoskrnl/ke/i386/traphdlr.c |
| _DiskReadDriveCapacity | 0x8400fadc | .text | 188 | not established |
| _PreserveRow.constprop.0 | 0x84039478 | .text | 188 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _XeExQueryPoolBlockSize@4 | 0x8404995c | .text | 188 | not established |
| @KiTrap00Handler@4 | 0x840252cc | .text | 187 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap05Handler@4 | 0x84025714 | .text | 187 | ntoskrnl/ke/i386/traphdlr.c |
| @ExfReleasePushLockShared@4 | 0x84012bd8 | .text | 186 | ntoskrnl/ex/pushlock.c |
| @KiTrap10Handler@4 | 0x84026040 | .text | 186 | ntoskrnl/ke/i386/traphdlr.c |
| _XeObReferenceObjectByHandle@12 | 0x8404d3b4 | .text | 186 | ntoskrnl/xb/xbe.c |
| _NtPulseEvent@8 | 0x84028b88 | .text | 185 | ntoskrnl/ex/event.c |
| _NtSetEvent@8 | 0x8402a8d0 | .text | 185 | ntoskrnl/ex/event.c |
| _VfatReadDisk.constprop.0 | 0x840444fc | .text | 185 | drivers/filesystems/vfatfs/blockdev.c |
| _PataPollingTimerDpc@16 | 0x84036700 | .text | 184 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _NxkMmPublishPersistence@4 | 0x8402ed9c | .text | 183 | not established |
| _ExpCreateWorkerThread@8.constprop.0 | 0x840742a8 | INIT | 181 | ntoskrnl/ex/work.c |
| _VfatCloseFile | 0x8403fc1c | .text | 180 | drivers/filesystems/vfatfs/close.c |
| _KiFlushNPXState@4 | 0x840238a0 | .text | 180 | ntoskrnl/ke/i386/cpu.c |
| _XeIoSynchronousDeviceIoControlRequest@32 | 0x8404a33c | .text | 180 | ntoskrnl/xb/xbe.c |
| _IopFinalizeAsynchronousIo@24 | 0x8401c288 | .text | 180 | ntoskrnl/io/iomgr/iofunc.c |
| _KeStartThread@4 | 0x840210f8 | .text | 180 | ntoskrnl/ke/thrdobj.c |
| @HalEndSystemInterrupt2@8 | 0x8401594c | .text | 179 | hal/halx86/pic/pic.c |
| _IoBuildPartialMdl@16 | 0x84018e50 | .text | 178 | ntoskrnl/io/iomgr/iomdl.c |
| _AtaStorageNotificationlDpc@16 | 0x840090e8 | .text | 177 | drivers/storage/ide/atapi/atapi.c |
| _XeNtQuerySymbolicLinkObject@12 | 0x8404c674 | .text | 177 | ntoskrnl/xb/xbe.c |
| _KeRestoreFloatingPointState@4 | 0x84020238 | .text | 176 | not established |
| _IoDeleteDevice@4 | 0x840195a4 | .text | 176 | ntoskrnl/io/iomgr/device.c |
| _vfatDelFCBFromTable | 0x8404f014 | .text | 175 | drivers/filesystems/vfatfs/fcb.c |
| @ExfWakePushLock@8 | 0x84012e88 | .text | 174 | ntoskrnl/ex/pushlock.c |
| _MmUnmapIoSpace@8 | 0x84074d38 | INIT | 174 | ntoskrnl/mm/ARM3/iosup.c |
| _KeInsertQueueDpc@12 | 0x8401f4cc | .text | 174 | ntoskrnl/ke/dpc.c |
| _ExpTimerApcKernelRoutine@20 | 0x84013400 | .text | 173 | ntoskrnl/ex/timer.c |
| _vfatAddFCBToTable | 0x8404ef08 | .text | 173 | drivers/filesystems/vfatfs/fcb.c |
| _RtlCompareUnicodeString@12 | 0x8403c1e4 | .text | 173 | sdk/lib/rtl/unicode.c |
| _RtlImageNtHeaderEx@20 | 0x8403cb50 | .text | 173 | ntoskrnl/rtl/libsupp.c |
| _ExDeleteResourceLite@4 | 0x84011b08 | .text | 172 | ntoskrnl/ex/resource.c |
| _PataIsDevicePresent | 0x84036488 | .text | 172 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ExReadWriteRefurbInfo@12 | 0x8401229c | .text | 171 | ntoskrnl/xb/refurb.c |
| _PataLoadTaskFile | 0x84036570 | .text | 171 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _vfatMakeFCBFromDirEntry | 0x84050154 | .text | 171 | drivers/filesystems/vfatfs/fcb.c |
| _PsSetCreateThreadNotifyRoutine@4 | 0x840395c0 | .text | 171 | ntoskrnl/ps/psnotify.c |
| _GetNextClusterExtend | 0x84015740 | .text | 170 | drivers/filesystems/vfatfs/fat.c |
| _VfatFastIoQueryBasicInfo@20.lto_priv.0 | 0x84042cbc | .text | 169 | drivers/filesystems/vfatfs/fastio.c |
| _KiSaveProcessorControlState@4 | 0x840246d0 | .text | 169 | ntoskrnl/ke/i386/cpu.c |
| __SEH3$_common_except_handler.constprop.0 | 0x8404e39c | .text | 168 | not established |
| _IoGetRelatedDeviceObject@4 | 0x84019c20 | .text | 167 | ntoskrnl/io/iomgr/device.c |
| _IopAcquireFileObjectLock@16 | 0x8401ac04 | .text | 167 | ntoskrnl/io/iomgr/file.c |
| _PataSaveTaskFile | 0x84036c78 | .text | 166 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _ExQueueWorkItem@8 | 0x840121f4 | .text | 165 | ntoskrnl/ex/work.c |
| _XdvdTargetRead.constprop.0 | 0x8404967c | .text | 165 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _MmBuildMdlForNonPagedPool@4 | 0x84026c88 | .text | 165 | ntoskrnl/mm/ARM3/mdlsup.c |
| _KeCancelTimer@4 | 0x8401e2c4 | .text | 164 | ntoskrnl/ke/timerobj.c |
| _RtlDowncaseUnicodeString@12 | 0x8403c50c | .text | 163 | sdk/lib/rtl/unicode.c |
| _RtlStringCchPrintfExA.constprop.0 | 0x8403d188 | .text | 163 | not established |
| _AtaFdoFindNextDeviceByPath | 0x84006134 | .text | 162 | drivers/storage/ide/atapi/fdo.c |
| _DestroyTransferPacket | 0x8400e610 | .text | 162 | not established |
| _KiGetVectorDispatch@8 | 0x84023954 | .text | 162 | ntoskrnl/ke/i386/irqobj.c |
| _FsdSystemTimeToDosDateTime | 0x84015640 | .text | 161 | drivers/filesystems/vfatfs/dir.c |
| _AtaPortFindDeviceForAction | 0x840062c4 | .text | 161 | drivers/storage/ide/atapi/portstate.c |
| _HalRegisterShutdownNotification@8 | 0x84015f80 | .text | 161 | not established |
| _RtlCompareString@12 | 0x8403c140 | .text | 161 | sdk/lib/rtl/unicode.c |
| _KiContinue@12 | 0x8402290c | .text | 161 | ntoskrnl/ke/except.c |
| _IoSetIoCompletion@24 | 0x8401a360 | .text | 160 | ntoskrnl/io/iomgr/iocomp.c |
| @KiDebugServiceHandler@4 | 0x840229fc | .text | 159 | ntoskrnl/ke/i386/traphdlr.c |
| _PciIdeChannelIsr@8 | 0x840370fc | .text | 159 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| @KiCompleteTimer@8.constprop.0 | 0x840227fc | .text | 159 | ntoskrnl/ke/timerobj.c |
| _XeOpenFile.lto_priv.0 | 0x8404d6e0 | .text | 159 | ntoskrnl/xb/xbe.c |
| _NxcShortWait | 0x8402e440 | .text | 159 | ntoskrnl/xb/mm/cache.c |
| _ObpReferenceDeviceMap@0 | 0x84034fe0 | .text | 159 | ntoskrnl/ob/devicemap.c |
| _AtaDeviceHandleRequestSense.lto_priv.0 | 0x84004490 | .text | 158 | drivers/storage/ide/atapi/dev_error.c |
| _XeIoDeleteSymbolicLink@4 | 0x8404a044 | .text | 158 | ntoskrnl/xb/xbe.c |
| _UpdateFileSize | 0x8403f424 | .text | 157 | drivers/filesystems/vfatfs/finfo.c |
| _HalpTranslateSystemBusAddress@24 | 0x84017a40 | .text | 157 | hal/halx86/legacy/bus/sysbus.c |
| _AtaReqDeviceQueueAddSrb.lto_priv.0 | 0x84007ebc | .text | 157 | drivers/storage/ide/atapi/scsi.c |
| _NxkIdeStartRequest | 0x8402e8fc | .text | 156 | not established |
| _XeKeInitializeInterrupt@28 | 0x8404a580 | .text | 156 | ntoskrnl/xb/interrupt.c |
| _IdeInitialize.lto_priv.0 | 0x84017e1c | .text | 156 | not established |
| _VfatDoRequest@4 | 0x84042c04 | .text | 156 | drivers/filesystems/vfatfs/misc.c |
| _HalReadWritePCISpace@24 | 0x84015ee4 | .text | 156 | ntoskrnl/xb/xbe.c |
| _DequeueFreeTransferPacketEx | 0x8400e238 | .text | 155 | not established |
| _FsRtlpPostStackOverflow@16.constprop.0 | 0x8401526c | .text | 155 | ntoskrnl/fsrtl/stackovf.c |
| _ExpAllocateLowLevelTable@8 | 0x84012f38 | .text | 154 | ntoskrnl/ex/handle.c |
| _BnMulMod | 0x84009568 | .text | 154 | ntoskrnl/xb/crypto.c |
| @KiCheckForSListFault@4 | 0x84022760 | .text | 154 | ntoskrnl/ke/i386/traphdlr.c |
| _XeKeSynchronizeExecution@12 | 0x8404a7f8 | .text | 154 | ntoskrnl/xb/interrupt.c |
| _AtaReqCopySatlBuffer.lto_priv.0 | 0x84007e20 | .text | 154 | drivers/storage/ide/atapi/satl.c |
| _IopStartNextPacketByKeyEx@12 | 0x8401d764 | .text | 153 | ntoskrnl/io/iomgr/device.c |
| _VfatFastIoQueryStandardInfo@20.lto_priv.0 | 0x84042d78 | .text | 153 | drivers/filesystems/vfatfs/fastio.c |
| _IopAbortInterruptedIrp@8 | 0x8401ab4c | .text | 153 | ntoskrnl/io/iomgr/irp.c |
| @ExfUnblockPushLock@8 | 0x84012d60 | .text | 152 | ntoskrnl/ex/pushlock.c |
| _ExReleaseReadWriteLock@4 | 0x84012408 | .text | 152 | ntoskrnl/xb/rwlock.c |
| _PataCompleteCommand | 0x840362ec | .text | 152 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _TransferPacketRetryTimerDpc@16 | 0x8403ea9c | .text | 152 | drivers/storage/class/classpnp/retry.c |
| _DesCryptBlock | 0x8400e438 | .text | 151 | ntoskrnl/xb/crypto.c |
| _ClasspBuildDeviceMdl | 0x8400daa4 | .text | 151 | not established |
| @KiInterruptTemplateHandler@8 | 0x840240b0 | .text | 151 | ntoskrnl/ke/i386/irqobj.c |
| _IoForwardIrpSynchronously@8 | 0x84019690 | .text | 151 | ntoskrnl/io/iomgr/irp.c |
| _RtlIntegerToChar@16 | 0x8403cccc | .text | 150 | not established |
| _RtlImageDirectoryEntryToData@16.constprop.0 | 0x8403ca84 | .text | 150 | sdk/lib/rtl/image.c |
| _XeIoSynchronousFsdRequest@20 | 0x8404a3f0 | .text | 150 | ntoskrnl/xb/xbe.c |
| _ObpCaptureObjectCreateInformation@24 | 0x840329f8 | .text | 149 | ntoskrnl/ob/oblife.c |
| _XeIoDismountVolume@4.part.0 | 0x8404a0e4 | .text | 149 | ntoskrnl/xb/xbe.c |
| @KeSignalGateBoostPriority@4 | 0x84020fec | .text | 149 | ntoskrnl/ke/gate.c |
| _RtlUpcaseUnicodeString@12 | 0x8403db48 | .text | 148 | sdk/lib/rtl/unicode.c |
| _NxkShutdownAbortPowerRequest@0 | 0x8402f8b4 | .text | 148 | not established |
| _NtRaiseException@12 | 0x8402a0cc | .text | 148 | ntoskrnl/ke/except.c |
| _NtWaitForSingleObjectEx@16 | 0x8402bc04 | .text | 147 | ntoskrnl/xb/xbe.c |
| _RtlCaptureStackBackTrace@16 | 0x8403bf18 | .text | 147 | sdk/lib/rtl/exception.c |
| _KeFlushQueueApc@8 | 0x8401ec20 | .text | 147 | ntoskrnl/ke/apc.c |
| _NtOpenDirectoryObject@12 | 0x84028a64 | .text | 147 | ntoskrnl/ob/obdir.c |
| _IopAttachDeviceToDeviceStackSafe@12 | 0x8401ad18 | .text | 146 | ntoskrnl/io/iomgr/device.c |
| _ClasspAllocateReleaseQueueIrp | 0x8400da10 | .text | 146 | drivers/storage/class/classpnp/class.c |
| _NxpUnlink | 0x8403018c | .text | 145 | ntoskrnl/xb/mm/pagesupply.c |
| @KiTrap09Handler@4 | 0x84025ae8 | .text | 145 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap11Handler@4 | 0x840260fc | .text | 145 | ntoskrnl/ke/i386/traphdlr.c |
| _XeNtReleaseMutant@8 | 0x8404c9ac | .text | 145 | ntoskrnl/xb/xbe.c |
| _IopStartNextPacketByKey@12 | 0x8401d6d4 | .text | 144 | ntoskrnl/io/iomgr/device.c |
| _NxkPageSupplyTakeRun | 0x8402f25c | .text | 144 | ntoskrnl/xb/mm/pagesupply.c |
| @KiTrap0AHandler@4 | 0x84025b7c | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0BHandler@4 | 0x84025c0c | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0CHandler@4 | 0x84025c9c | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0FHandler@4 | 0x84025fb0 | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| _NxkMmSetPersistentPages | 0x8402efe8 | .text | 144 | not established |
| _HalpPCIConfig@24 | 0x84017458 | .text | 144 | not established |
| _NxkAllocateDevNode | 0x84074dec | INIT | 144 | ntoskrnl/xb/devnode.c |
| @ExfWaitForRundownProtectionRelease@4 | 0x84012df8 | .text | 143 | ntoskrnl/ex/rundown.c |
| _AtaCtrlSetTransferMode | 0x840042bc | .text | 143 | drivers/storage/ide/pciidex/fdo.c |
| _XeIoCreateFile@40 | 0x84049f34 | .text | 143 | ntoskrnl/xb/xbe.c |
| _IoFreeIrp@4 | 0x84019874 | .text | 143 | ntoskrnl/io/iomgr/irp.c |
| @KiInsertTimerTable@8 | 0x84023eac | .text | 143 | ntoskrnl/ke/timerobj.c |
| _ObpIncrementHandleDataBase@12.constprop.0 | 0x84033cb8 | .text | 142 | ntoskrnl/ob/obhandle.c |
| _NtOpenSymbolicLinkObject@12 | 0x84028af8 | .text | 142 | ntoskrnl/ob/oblink.c |
| _KeAlertResumeThread@4 | 0x8401dc78 | .text | 142 | ntoskrnl/ke/thrdobj.c |
| _PciAddDevice@8 | 0x84037010 | .text | 141 | drivers/bus/pci/pci.c |
| _NxpReclaimEmptyBucketPages | 0x840300fc | .text | 141 | ntoskrnl/xb/mm/pool.c |
| _KeSuspendThread@4 | 0x840211ac | .text | 141 | ntoskrnl/ke/thrdobj.c |
| _ExpLockHandleTableEntry@8 | 0x840132bc | .text | 140 | ntoskrnl/ex/handle.c |
| _VidResetDisplay@4.constprop.0 | 0x84045cd4 | .text | 140 | drivers/base/bootvid/console.c |
| _XeNtCreateFile@36 | 0x8404b108 | .text | 140 | ntoskrnl/xb/xbe.c |
| _AtaPortEnumeratePort | 0x84006238 | .text | 139 | drivers/storage/ide/atapi/portstate.c |
| _KiInitializeContextThread@20.constprop.0 | 0x84023a64 | .text | 139 | ntoskrnl/ke/i386/thrdini.c |
| _RtlAppendUnicodeToString@8 | 0x8403be84 | .text | 138 | sdk/lib/rtl/unicode.c |
| _OffsetToCluster | 0x84035124 | .text | 137 | drivers/filesystems/vfatfs/rw.c |
| _XeNtOpenFile@24 | 0x8404bcb8 | .text | 137 | ntoskrnl/xb/xbe.c |
| _ObpInsertEntryDirectory@12 | 0x84033d48 | .text | 137 | ntoskrnl/ob/obdir.c |
| _KeInitializeMutant@8 | 0x8401f198 | .text | 137 | ntoskrnl/ke/mutex.c |
| _KeRundownQueue@4 | 0x840203b0 | .text | 137 | ntoskrnl/ke/queue.c |
| __atoi64 | 0x8407578c | INIT | 137 | not established |
| _BitBltPalette | 0x84072228 | INIT | 136 | ntoskrnl/inbv/bootanim.c |
| _IopStartNextPacket@8 | 0x8401d64c | .text | 136 | ntoskrnl/io/iomgr/device.c |
| _TransferPacketQueueRetryDpc | 0x8403ea14 | .text | 136 | not established |
| _RtlClearBits@12 | 0x8403c0b8 | .text | 136 | sdk/lib/rtl/bitmap.c |
| _RtlSetBits@12 | 0x8403cfac | .text | 136 | sdk/lib/rtl/bitmap.c |
| _HalAllocateCommonBuffer@16 | 0x840157ec | .text | 135 | hal/halx86/generic/dma.c |
| _CdromInitDevice@4 | 0x8400acac | .text | 135 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _KiTrap08Handler | 0x84025a60 | .text | 134 | ntoskrnl/ke/i386/traphdlr.c |
| _VfatFlushWriteThrough | 0x8404305c | .text | 134 | drivers/filesystems/vfatfs/flush.c |
| _NxpPhyReadReg | 0x8402fec0 | .text | 134 | hal/halx86/xbox/phy.c |
| _FsdDosDateTimeToSystemTime.isra.0 | 0x840155b8 | .text | 134 | drivers/filesystems/vfatfs/dir.c |
| _XbSgRelease | 0x84046868 | .text | 134 | not established |
| _XeInterruptGetShadow.lto_priv.0 | 0x84049dcc | .text | 133 | ntoskrnl/xb/interrupt.c |
| _PataEnableInterrupts | 0x84036384 | .text | 133 | drivers/storage/ide/pciidex/chipset/pata_generic.c |
| _vfatDestroyFCB | 0x8404f0fc | .text | 133 | drivers/filesystems/vfatfs/fcb.c |
| _PspSystemThreadStartup@8 | 0x8403aa38 | .text | 133 | ntoskrnl/ps/thread.c |
| _NtSetIoCompletion@20 | 0x8402b494 | .text | 132 | ntoskrnl/io/iomgr/iocomp.c |
| _vfatReleaseFCB | 0x84050768 | .text | 131 | drivers/filesystems/vfatfs/fcb.c |
| _BusGetData@20 | 0x840097b8 | .text | 131 | ntoskrnl/xb/devtree.c |
| _NxPoolPagesSetMovable | 0x8402d358 | .text | 131 | ntoskrnl/xb/mm/poolpages.c |
| _RtlAppendUnicodeStringToString@8 | 0x8403be00 | .text | 131 | sdk/lib/rtl/unicode.c |
| _IoFreeMdl@4 | 0x84019ab0 | .text | 131 | ntoskrnl/io/iomgr/iomdl.c |
| _VfatReadWritePartialCompletion@12 | 0x84044728 | .text | 130 | drivers/filesystems/vfatfs/blockdev.c |
| _NxpPhyUpdateLinkState | 0x8402ff48 | .text | 130 | hal/halx86/xbox/phy.c |
| _IoInitializeTimer@12.constprop.0 | 0x84019dc0 | .text | 130 | ntoskrnl/io/iomgr/iotimer.c |
| _AtaDeviceLogEvent.lto_priv.0 | 0x84004530 | .text | 130 | drivers/storage/ide/atapi/dev_error.c |
| _XeObjectTypeToInternal | 0x8404d65c | .text | 130 | ntoskrnl/xb/xbe.c |
| _RtlNtStatusToDosError@4 | 0x8403ce80 | .text | 130 | sdk/lib/rtl/error.c |
| _XeObOpenObjectByName@16 | 0x8404d218 | .text | 130 | ntoskrnl/xb/xbe.c |
| _VidSolidColorFill@20 | 0x84045d60 | .text | 129 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _NxpPhyWriteReg.constprop.0 | 0x84030008 | .text | 129 | hal/halx86/xbox/phy.c |
| _AtaFdoFindDeviceByPath.constprop.0 | 0x840060b0 | .text | 129 | drivers/storage/ide/atapi/fdo.c |
| _IoCancelIrp@4 | 0x84018f58 | .text | 129 | ntoskrnl/io/iomgr/irp.c |
| _AvSetDisplayMode@24 | 0x84009334 | .text | 128 | hal/halx86/xbox/av.c |
| _KeRemoveQueueApc@4 | 0x84020128 | .text | 128 | ntoskrnl/ke/apc.c |
| _IopParseFile@40 | 0x8401d1a8 | .text | 128 | ntoskrnl/io/iomgr/file.c |
| _KeReleaseSemaphore@16 | 0x8401f954 | .text | 128 | ntoskrnl/ke/semphobj.c |
| _AtaReqThawQueue | 0x84008f14 | .text | 127 | drivers/storage/ide/atapi/scsi.c |
| _RtlCopyUnicodeString@8.part.0 | 0x8403c2d0 | .text | 126 | sdk/lib/rtl/unicode.c |
| @HalpEndSoftwareInterrupt2@8 | 0x84016c40 | .text | 126 | hal/halx86/pic/pic.c |
| _RtlStringCbPrintfExA.constprop.0 | 0x84075038 | INIT | 126 | not established |
| @ObpSetPermanentObject@8.constprop.0 | 0x84035080 | .text | 126 | ntoskrnl/ob/oblife.c |
| _XeIoCreateSymbolicLink@8 | 0x84049fc4 | .text | 126 | ntoskrnl/xb/xbe.c |
| _ExReferenceCallBackBlock@4 | 0x84012348 | .text | 125 | ntoskrnl/ex/callback.c |
| _PciIdePreparePrdTable | 0x840371b4 | .text | 124 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _WriteCluster | 0x84046084 | .text | 124 | drivers/filesystems/vfatfs/fat.c |
| _HalpValidPCISlot@8 | 0x84017ae4 | .text | 123 | hal/halx86/legacy/bus/pcibus.c |
| _AtaReqRemovePortRequest | 0x84008418 | .text | 122 | drivers/storage/ide/atapi/scsi.c |
| _NtSuspendThread@8 | 0x8402ba1c | .text | 122 | ntoskrnl/ps/state.c |
| _XeKeQueryPerformanceCounter@0 | 0x8404a77c | .text | 122 | not established |
| _InbvUpdateProgressBar@4 | 0x840745a0 | INIT | 121 | ntoskrnl/inbv/inbv.c |
| _HalpTranslateIsaBusAddress@24 | 0x840179c4 | .text | 121 | hal/halx86/legacy/bus/isabus.c |
| _HalpAllocateArray@4 | 0x84016510 | .text | 121 | hal/halx86/legacy/bus/bushndlr.c |
| _HalpDismissIrq15Level@12 | 0x84016a4c | .text | 120 | hal/halx86/pic/pic.c |
| _IoGetStackLimits@8 | 0x84019cc8 | .text | 120 | ntoskrnl/io/iomgr/util.c |
| _HalpDismissIrq15@12 | 0x840169d4 | .text | 119 | hal/halx86/pic/pic.c |
| _KiDispatchExceptionFromTrapFrame@32 | 0x84023160 | .text | 119 | ntoskrnl/ke/i386/exp.c |
| _KeInsertByKeyDeviceQueue@12 | 0x8401f310 | .text | 118 | ntoskrnl/ke/devqueue.c |
| _FsRtlWorkerThread@4 | 0x840151f4 | .text | 117 | ntoskrnl/fsrtl/stackovf.c |
| _rc4_crypt | 0x8404e610 | .text | 117 | not established |
| _VfatFlushFile.lto_priv.0 | 0x84042e4c | .text | 117 | drivers/filesystems/vfatfs/flush.c |
| _IoStartPacket@16.constprop.0 | 0x8401a568 | .text | 117 | ntoskrnl/io/iomgr/device.c |
| _IopCleanupAfterException@16 | 0x8401adac | .text | 117 | ntoskrnl/io/iomgr/iofunc.c |
| _KeRemoveByKeyDeviceQueue@8 | 0x8401f9d4 | .text | 117 | ntoskrnl/ke/devqueue.c |
| _FsRtlStackOverflowRead@4 | 0x84015180 | .text | 116 | ntoskrnl/fsrtl/stackovf.c |
| _RtlOemStringToUnicodeString@12.constprop.0 | 0x8403cf04 | .text | 116 | sdk/lib/rtl/unicode.c |
| _NxvProtectToPte.lto_priv.0 | 0x84030610 | .text | 116 | ntoskrnl/xb/mm/vm.c |
| _IoCreateFile@56.constprop.0 | 0x84019394 | .text | 115 | ntoskrnl/io/iomgr/file.c |
| _ClassDeviceControlDispatch@8 | 0x8400b710 | .text | 115 | drivers/storage/class/classpnp/class.c |
| _XdvdDispatchSetInformation@8 | 0x84048e40 | .text | 115 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _PspReapRoutine@4 | 0x8403a9c4 | .text | 115 | ntoskrnl/ps/kill.c |
| @KiActivateWaiterQueue@4 | 0x840224ec | .text | 115 | ntoskrnl/ke/queue.c |
| _MmUnmapLockedPages@8 | 0x84027b80 | .text | 115 | ntoskrnl/mm/ARM3/mdlsup.c |
| _NxkPageSupplyPin | 0x8402f10c | .text | 114 | not established |
| _PataPioDataOut | 0x8403668c | .text | 114 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _HalpDismissIrq07Level@12 | 0x84016888 | .text | 114 | hal/halx86/pic/pic.c |
| _ClassSendIrpSynchronous@8 | 0x8400d418 | .text | 114 | drivers/storage/class/classpnp/class.c |
| _XeApcKernelTrampoline@20 | 0x84049758 | .text | 114 | ntoskrnl/xb/xbe.c |
| _KeStackAttachProcess@8 | 0x84021084 | .text | 114 | ntoskrnl/ke/procobj.c |
| _BootAGPBUSInitialization | 0x840722b0 | INIT | 113 | not established |
| _HalpDismissIrq07@12 | 0x84016814 | .text | 113 | hal/halx86/pic/pic.c |
| _RtlPrefixUnicodeString@12.constprop.0 | 0x84074fc4 | INIT | 113 | sdk/lib/rtl/unicode.c |
| _KeAlertThread@8 | 0x8401dd08 | .text | 113 | ntoskrnl/ke/thrdobj.c |
| _NxpPushHead | 0x8403008c | .text | 111 | ntoskrnl/xb/mm/pagesupply.c |
| _XcpShaStore | 0x840479f8 | .text | 111 | ntoskrnl/xb/crypto.c |
| _KiConnectVectorToInterrupt@8 | 0x8402289c | .text | 111 | ntoskrnl/ke/i386/irqobj.c |
| _HalReadSMBusValue@16 | 0x84015e20 | .text | 111 | ntoskrnl/xb/xbe.c |
| _MmGetPhysicalAddress@4 | 0x840270fc | .text | 111 | ntoskrnl/xb/mm/fault.c |
| _KePulseEvent@12 | 0x8401f5bc | .text | 111 | ntoskrnl/ke/eventobj.c |
| _ExAcquireReadWriteLockShared@4 | 0x840110f4 | .text | 110 | ntoskrnl/xb/rwlock.c |
| _AtaReqCompleteReadCapacity.lto_priv.0 | 0x84007adc | .text | 110 | drivers/storage/ide/atapi/satl.c |
| _XeNamedObjectRoot | 0x8404af24 | .text | 110 | ntoskrnl/xb/xbe.c |
| _NxvEnsureInit.lto_priv.0 | 0x840304fc | .text | 110 | ntoskrnl/xb/mm/vm.c |
| _XeObReferenceObjectByPointer@8 | 0x8404d58c | .text | 110 | ntoskrnl/xb/xbe.c |
| _PataPioDataIn | 0x8403661c | .text | 109 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _HalpXboxPowerAction.lto_priv.0 | 0x84017be0 | .text | 109 | hal/halx86/xbox/reboot.c |
| _HalGetBusDataByOffset@24.constprop.0 | 0x84015a4c | .text | 109 | hal/halx86/legacy/bussupp.c |
| _XeKeConnectInterrupt@4 | 0x8404a488 | .text | 108 | ntoskrnl/xb/interrupt.c |
| _HalpDismissIrq13Level@12 | 0x84016968 | .text | 108 | hal/halx86/pic/pic.c |
| _HalpDispatchInterrupt2 | 0x84016b90 | .text | 108 | hal/halx86/pic/pic.c |
| _AtaFdoDeviceListInsert.constprop.0 | 0x84006044 | .text | 108 | drivers/storage/ide/atapi/fdo.c |
| @ExTimedWaitForUnblockPushLock@12.constprop.0 | 0x840127c8 | .text | 108 | ntoskrnl/ex/pushlock.c |
| _KiRaiseException@20 | 0x84024404 | .text | 108 | ntoskrnl/ke/except.c |
| _ExpTimerDpcRoutine@16 | 0x840134b0 | .text | 107 | not established |
| _HalpDismissIrq13@12 | 0x840168fc | .text | 107 | hal/halx86/pic/pic.c |
| _IopAllocateIrpMustSucceed@4 | 0x8401acac | .text | 107 | ntoskrnl/io/iomgr/irp.c |
| @KiSelectNextThread@4 | 0x8402477c | .text | 107 | ntoskrnl/ke/thrdschd.c |
| _RtlStringCbPrintfA.lto_priv.0.lto_priv.0;_RtlStringCbPrintfA.lto_priv.1.lto_priv.0 | 0x8403d08c | .text | 106 | not established |
| _ExInitializeResourceLite@4 | 0x84011ee4 | .text | 106 | ntoskrnl/ex/resource.c |
| _ExInitializeRundownProtectionCacheAware@8 | 0x84011f50 | .text | 106 | ntoskrnl/ex/rundown.c |
| _NxkMmQueryRestored | 0x8402ee54 | .text | 106 | not established |
| _CountAvailableClusters | 0x8400e100 | .text | 106 | drivers/filesystems/vfatfs/fat.c |
| _VfatGetStandardInformation | 0x840431a4 | .text | 106 | drivers/filesystems/vfatfs/finfo.c |
| _RtlGetCallersAddress@8 | 0x8403c9b4 | .text | 106 | sdk/lib/rtl/i386/except.c |
| _ClassReleaseQueueCompletion@12 | 0x8400d26c | .text | 106 | drivers/storage/class/classpnp/class.c |
| _ExpAllocateMidLevelTable@12.constprop.0 | 0x84012fd4 | .text | 106 | ntoskrnl/ex/handle.c |
| _IopTimerDispatch@16 | 0x8401d830 | .text | 106 | ntoskrnl/io/iomgr/iotimer.c |
| _rc4_init | 0x8404e688 | .text | 105 | not established |
| _KiIdleLoop | 0x840239f8 | .text | 105 | ntoskrnl/ke/i386/thrdini.c |
| @XeInterlockedPushEntrySList@8 | 0x84049d28 | .text | 105 | ntoskrnl/xb/xbe.c |
| _HalpDismissIrqLevel@12 | 0x84016b28 | .text | 104 | hal/halx86/pic/pic.c |
| _XeResolveOrdinal.lto_priv.0 | 0x8404d958 | .text | 104 | ntoskrnl/xb/xbe.c |
| _RtlCreateUnicodeString@8 | 0x8403c350 | .text | 103 | sdk/lib/rtl/unicode.c |
| _AtaReqSetFixedSenseData | 0x84008854 | .text | 103 | drivers/storage/ide/atapi/scsi.c |
| _NxkShutdownNotifications@0 | 0x8402f948 | .text | 103 | not established |
| _IoCreateSymbolicLink@8 | 0x8401953c | .text | 103 | ntoskrnl/io/iomgr/symlink.c |
| _mbtowc | 0x8404e578 | .text | 103 | not established |
| _RtlIntegerToUnicodeString@12 | 0x8403cd64 | .text | 102 | sdk/lib/rtl/unicode.c |
| _NxvDecommitRange | 0x84030494 | .text | 102 | ntoskrnl/xb/mm/vm.c |
| @HalpApcInterrupt2ndEntry@4 | 0x8401658c | .text | 101 | hal/halx86/pic/pic.c |
| _HalGetInterruptVector@24 | 0x84015abc | .text | 101 | hal/halx86/legacy/bussupp.c |
| _ClasspInitializeTimer | 0x8400db3c | .text | 101 | not established |
| _ExInitializeNPagedLookasideList@28.constprop.0 | 0x84011e30 | .text | 101 | ntoskrnl/ex/lookas.c |
| _NtResumeThread@8 | 0x8402a868 | .text | 101 | ntoskrnl/ps/state.c |
| _HaliTranslateBusAddress@24 | 0x840164a0 | .text | 100 | hal/halx86/legacy/bussupp.c |
| _HalpDismissIrqGeneric@12 | 0x84016ac4 | .text | 100 | hal/halx86/pic/pic.c |
| _ObpFreeObjectNameBuffer@4 | 0x84033950 | .text | 100 | ntoskrnl/ob/oblife.c |
| _ResolveDriver.lto_priv.0 | 0x84074f30 | INIT | 100 | ntoskrnl/xb/devtree.c |
| _KeRemoveQueueDpc@4 | 0x840201a8 | .text | 100 | ntoskrnl/ke/dpc.c |
| _PmWritableAlias | 0x84039414 | .text | 99 | not established |
| _HalpReadPCIConfig@20 | 0x840176c8 | .text | 99 | hal/halx86/legacy/bus/pcibus.c |
| _ClasspTimerTick@16 | 0x8400deb4 | .text | 99 | drivers/storage/class/classpnp/autorun.c |
| _XeNtPulseEvent@8 | 0x8404bf18 | .text | 99 | ntoskrnl/xb/xbe.c |
| _MmChangeKernelResourceSectionProtection@4 | 0x84026d38 | .text | 99 | ntoskrnl/mm/ARM3/sysldr.c |
| _FsRtlNotifyInitializeSync@4 | 0x8401508c | .text | 98 | ntoskrnl/fsrtl/notify.c |
| _AtaReqDeviceQueueCancelIo@8 | 0x84007f5c | .text | 98 | drivers/storage/ide/atapi/scsi.c |
| @KiInterruptDispatch@8 | 0x8402404c | .text | 98 | ntoskrnl/ke/i386/irqobj.c |
| _IopDeleteDriver@4 | 0x8401b9bc | .text | 98 | ntoskrnl/io/iomgr/driver.c |
| _KeRevertToUserAffinityThread@0 | 0x8402034c | .text | 98 | ntoskrnl/ke/thrdobj.c |
| _RtlGetVersion@4.constprop.0 | 0x8403ca20 | .text | 97 | ntoskrnl/rtl/misc.c |
| _NxkIdeFinishRequest.constprop.0 | 0x8402e7ac | .text | 97 | not established |
| _ClasspSendSynchronousCompletion@12 | 0x8400de50 | .text | 97 | drivers/storage/class/classpnp/class.c |
| _KeInsertQueueApc@16 | 0x8401f468 | .text | 97 | ntoskrnl/ke/apc.c |
| @KiAcquireGuardedMutex@4 | 0x84022488 | .text | 97 | ntoskrnl/ke/wait.c |
| _KeResumeThread@4 | 0x840202e8 | .text | 97 | ntoskrnl/ke/thrdobj.c |
| @ExpOptimizePushLockList@8 | 0x840133a0 | .text | 96 | ntoskrnl/ex/pushlock.c |
| _XcpShaLoad | 0x84047998 | .text | 96 | ntoskrnl/xb/crypto.c |
| _AtaDeviceQueueEmptyEvent | 0x840045b4 | .text | 96 | drivers/storage/ide/atapi/scsi.c |
| _RtlpDowncaseUnicodeChar@4 | 0x8403e020 | .text | 96 | ntoskrnl/xb/nls-stubs.c |
| _IoUpdateShareAccess@8 | 0x8401a6f0 | .text | 96 | ntoskrnl/io/iomgr/file.c |
| _IoRemoveShareAccess@8 | 0x8401a2a8 | .text | 96 | ntoskrnl/io/iomgr/file.c |
| _NxkMmEnsureMmioWindow | 0x8402ebe0 | .text | 95 | ntoskrnl/xb/mm/init.c |
| _NxMmQueryAllocationSize@4 | 0x8402cd70 | .text | 95 | ntoskrnl/xb/mm/contig.c |
| _BuildEmptyResourceList.constprop.0 | 0x84073f30 | INIT | 95 | ntoskrnl/xb/devtree.c |
| _RtlUnicodeStringToOemString@12.constprop.0 | 0x8403d808 | .text | 95 | sdk/lib/rtl/unicode.c |
| _PsCreateSystemThread@28.constprop.0 | 0x84039534 | .text | 95 | ntoskrnl/ps/thread.c |
| _IopDereferenceVpbAndFree@4 | 0x8401bcb0 | .text | 95 | ntoskrnl/io/iomgr/volume.c |
| _NtDeviceIoControlFile@40 | 0x840287b0 | .text | 95 | ntoskrnl/io/iomgr/iofunc.c |
| _strstr | 0x8404ee78 | .text | 95 | sdk/lib/crt/string/strstr.c |
| _ObReferenceProcessHandleTable@4 | 0x840325f8 | .text | 94 | ntoskrnl/ob/obhandle.c |
| _Ki386AllocateContiguousMemory@12.constprop.0 | 0x84074bcc | INIT | 93 | ntoskrnl/ke/i386/patpge.c |
| _XeNtFsControlFile@40 | 0x8404bc08 | .text | 93 | ntoskrnl/xb/xbe.c |
| _RtlExtendedLargeIntegerDivide@16 | 0x8403c658 | .text | 93 | sdk/lib/rtl/largeint.c |
| @IofCallDriver@8 | 0x8401a750 | .text | 93 | ntoskrnl/io/iomgr/irp.c |
| _KeBoostPriorityThread@8 | 0x8401dd7c | .text | 93 | ntoskrnl/ke/thrdobj.c |
| _KeForceResumeThread@4 | 0x8401ecb4 | .text | 93 | ntoskrnl/ke/thrdobj.c |
| _NxkShaResumedPass | 0x8402f858 | .text | 92 | ntoskrnl/xb/crypto.c |
| _NxkIdeBindInterrupt | 0x8402e748 | .text | 92 | not established |
| _AtaChanEnableInterruptsSync | 0x840041a8 | .text | 92 | drivers/storage/ide/pciidex/fdo.c |
| _AtaPortOnResetNotification | 0x84006524 | .text | 92 | drivers/storage/ide/atapi/portstate.c |
| _HalPutScatterGatherList@12 | 0x84015dc4 | .text | 92 | hal/halx86/generic/dma.c |
| _IoRegisterDriverReinitialization@12.constprop.0 | 0x8401a1f0 | .text | 92 | ntoskrnl/io/iomgr/driver.c |
| _IoRegisterBootDriverReinitialization@12.constprop.0 | 0x840749fc | INIT | 92 | ntoskrnl/io/iomgr/driver.c |
| _DisableWriteCache@8 | 0x8400e6b4 | .text | 92 | drivers/storage/class/disk/disk.c |
| _NtWaitForMultipleObjectsEx@24 | 0x8402bae0 | .text | 92 | ntoskrnl/xb/xbe.c |
| _XcpSHAInit@4 | 0x840478fc | .text | 91 | not established |
| _PataIdentifyDevice | 0x8403642c | .text | 91 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ClassInitializeSrbLookasideList@8 | 0x8400c35c | .text | 91 | drivers/storage/class/classpnp/obsolete.c |
| _RtlAppendStringToString@8 | 0x8403bda4 | .text | 90 | sdk/lib/rtl/unicode.c |
| _KeSetPriorityThread@8 | 0x840208b4 | .text | 90 | ntoskrnl/ke/thrdobj.c |
| __vsnwprintf | 0x8404e4f8 | .text | 90 | not established |
| _GetNextCluster | 0x840156e4 | .text | 89 | drivers/filesystems/vfatfs/fat.c |
| _vfatAttachFCBToFileObject | 0x8404efb8 | .text | 89 | drivers/filesystems/vfatfs/fcb.c |
| _NtMakeTemporaryObject@4 | 0x84028a08 | .text | 89 | ntoskrnl/ob/oblife.c |
| _XeIoQueryFileInformation@20 | 0x8404a1c4 | .text | 89 | ntoskrnl/xb/xbe.c |
| _KeTestAlertThread@4 | 0x84021288 | .text | 89 | ntoskrnl/ke/thrdobj.c |
| __swprintf | 0x8404e444 | .text | 89 | not established |
| _HalTranslateBusAddress@24 | 0x84016088 | .text | 88 | hal/halx86/legacy/bussupp.c |
| _RtlpUpcaseUnicodeChar@4 | 0x8403e184 | .text | 88 | ntoskrnl/xb/nls-stubs.c |
| @XeInterlockedPopEntrySList@4 | 0x84049cd0 | .text | 88 | ntoskrnl/xb/xbe.c |
| _ExpLookupHandleTableEntry@8 | 0x84013348 | .text | 87 | ntoskrnl/ex/handle.c |
| _NxMmCreateKernelStack@8 | 0x8402c954 | .text | 87 | ntoskrnl/xb/mm/api.c |
| _NxkPageSupplyTakeAny@4 | 0x8402f204 | .text | 87 | ntoskrnl/xb/mm/pagesupply.c |
| _IoInitializeIrp@12 | 0x84019d40 | .text | 87 | ntoskrnl/io/iomgr/irp.c |
| _sprintf | 0x8404e6f4 | .text | 87 | not established |
| @ExfReleaseRundownProtectionEx@8 | 0x84012cd8 | .text | 86 | ntoskrnl/ex/rundown.c |
| _BnReduce | 0x84009604 | .text | 86 | ntoskrnl/xb/crypto.c |
| @KiSwapContextEntry@8 | 0x84024be4 | .text | 86 | ntoskrnl/ke/i386/thrdini.c |
| _AtaSleep | 0x84009078 | .text | 86 | drivers/storage/ide/pciidex/pciidex.c |
| _PartMgrReadWrite@8 | 0x8403623c | .text | 86 | drivers/storage/partmgr/partmgr.c |
| _XeRtlEnterCriticalSection@4 | 0x8404d9cc | .text | 86 | not established |
| _KeSetSystemAffinityThread@4 | 0x84020910 | .text | 86 | ntoskrnl/ke/thrdobj.c |
| __vsnprintf | 0x8404e4a0 | .text | 86 | not established |
| __strupr | 0x840758b4 | INIT | 86 | not established |
| __snprintf | 0x8407585c | INIT | 86 | not established |
| _NtClearEvent@4 | 0x84028068 | .text | 85 | ntoskrnl/ex/event.c |
| _NxMmDeleteKernelStack@8 | 0x8402c9ac | .text | 85 | ntoskrnl/xb/mm/api.c |
| _HalpWritePCIConfig@20 | 0x84017b60 | .text | 85 | hal/halx86/legacy/bus/pcibus.c |
| _RtlpStringVPrintfWorkerW@20.constprop.0 | 0x8403e12c | .text | 85 | not established |
| _RtlStringCchPrintfA.lto_priv.0;_RtlStringCchPrintfA.lto_priv.1 | 0x8403d130 | .text | 85 | not established |
| _RtlAnsiCharToUnicodeChar@4 | 0x8403bc70 | .text | 85 | sdk/lib/rtl/unicode.c |
| _NxkEepromLoad | 0x8402e548 | .text | 84 | ntoskrnl/xb/eeprom.c |
| _SetPixel | 0x8403e4a4 | .text | 84 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _HalPutDmaAdapter@4 | 0x84015d70 | .text | 84 | hal/halx86/generic/dma.c |
| __SEH3$_GetFilterResult.constprop.0 | 0x8404e2e4 | .text | 84 | not established |
| _InbvSolidColorFill@20.constprop.0 | 0x840181e0 | .text | 84 | ntoskrnl/inbv/inbv.c |
| @ObfDereferenceObject@4 | 0x8403277c | .text | 84 | ntoskrnl/ob/obref.c |
| _RtlUpcaseUnicodeToMultiByteN@20 | 0x8403dbdc | .text | 84 | ntoskrnl/xb/nls-stubs.c |
| _XeNtCreateTimer@12 | 0x8404b398 | .text | 84 | ntoskrnl/xb/xbe.c |
| _IoBuildSynchronousFsdRequest@28 | 0x84018f04 | .text | 84 | ntoskrnl/io/iomgr/irp.c |
| _ObpReapObject@4 | 0x84034f8c | .text | 84 | ntoskrnl/ob/oblife.c |
| _NxkPageSupplyReturn@4 | 0x8402f180 | .text | 83 | ntoskrnl/xb/mm/pagesupply.c |
| _AddArcChild.constprop.0 | 0x84071f08 | INIT | 83 | ntoskrnl/xb/nxldr-entry.c |
| _XePsCreateSystemThread@20 | 0x8404d780 | .text | 83 | ntoskrnl/xb/xbe.c |
| _XeNtCreateIoCompletion@16 | 0x8404b194 | .text | 83 | ntoskrnl/xb/xbe.c |
| _KeInsertDeviceQueue@8 | 0x8401f388 | .text | 83 | ntoskrnl/ke/devqueue.c |
| _KeIpiGenericCall@8 | 0x84074b5c | INIT | 83 | ntoskrnl/ke/ipi.c |
| _XcpBlockCrypt@20 | 0x84046bc8 | .text | 82 | ntoskrnl/xb/crypto.c |
| _PataChannelIsr@8 | 0x84036298 | .text | 82 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _RtlStringCchPrintfExW.constprop.0 | 0x8403d22c | .text | 82 | not established |
| _IoQueueThreadIrp@4 | 0x84019e7c | .text | 82 | ntoskrnl/io/iomgr/irp.c |
| _KeRemoveDeviceQueue@4 | 0x8401fa4c | .text | 82 | ntoskrnl/ke/devqueue.c |
| _HalReadSMCTrayState@8 | 0x84015e90 | .text | 81 | hal/halx86/xbox/hal.c |
| _HalEnableSystemInterrupt@12 | 0x840158f8 | .text | 81 | hal/halx86/pic/pic.c |
| _AtaDeviceQueueEvent | 0x84004614 | .text | 81 | drivers/storage/ide/atapi/portstate.c |
| _XePsQueryStatistics@4 | 0x8404d904 | .text | 81 | ntoskrnl/xb/psstats.c |
| _IopFreeMiniPacket@4 | 0x8401c358 | .text | 81 | ntoskrnl/io/iomgr/iocomp.c |
| _NxMmIsAddressValid@4 | 0x8402cbd8 | .text | 80 | ntoskrnl/xb/mm/iospace.c |
| _NxkDeriveKey.lto_priv.0 | 0x8402e4f8 | .text | 80 | ntoskrnl/xb/titlekeys.c |
| _KeSetPriorityProcess@8 | 0x84020864 | .text | 80 | ntoskrnl/xb/procobj.c |
| _IsThereAChildOpened.lto_priv.0 | 0x8401dad4 | .text | 80 | drivers/filesystems/vfatfs/finfo.c |
| _IoStartNextPacket@8 | 0x8401a518 | .text | 80 | ntoskrnl/io/iomgr/device.c |
| _IopUpdateOperationCount.lto_priv.0.lto_priv.0;_IopUpdateOperationCount.lto_priv.1.lto_priv.0 | 0x8401d9a4 | .text | 80 | not established |
| _KeRemoveEntryDeviceQueue@8 | 0x8401faa0 | .text | 80 | ntoskrnl/ke/devqueue.c |
| _VfatGetUserBuffer | 0x84043210 | .text | 79 | drivers/filesystems/vfatfs/misc.c |
| _RtlUpperString@8 | 0x8403dc48 | .text | 79 | sdk/lib/rtl/unicode.c |
| _CcPinRead@24.constprop.0 | 0x8400a198 | .text | 79 | ntoskrnl/xb/mm/cache.c |
| _CdromReadWriteVerification@8 | 0x8400ad34 | .text | 79 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _XdvdDispatchDeviceControl@8 | 0x84047f7c | .text | 79 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _XeNtReadFile@32 | 0x8404c91c | .text | 79 | ntoskrnl/xb/xbe.c |
| _XeNtWriteFile@32 | 0x8404cc90 | .text | 79 | ntoskrnl/xb/xbe.c |
| __SEH3$_Unregister | 0x8404e34c | .text | 79 | not established |
| _vfatSplitPathName | 0x84050a38 | .text | 78 | drivers/filesystems/vfatfs/fcb.c |
| @KfLowerIrql@4 | 0x840223fc | .text | 78 | hal/halx86/pic/pic.c |
| _Mmi386MakeKernelPageTableGlobal | 0x84027bf4 | .text | 77 | ntoskrnl/mm/i386/page.c |
| _NxRemoveRegistration | 0x8402d3dc | .text | 77 | not established |
| _XeNtCreateDirectoryObject@8 | 0x8404afc8 | .text | 77 | ntoskrnl/xb/xbe.c |
| _XeNtOpenDirectoryObject@8 | 0x8404bc68 | .text | 77 | ntoskrnl/xb/xbe.c |
| _XeNtOpenSymbolicLinkObject@8 | 0x8404bd44 | .text | 77 | ntoskrnl/xb/xbe.c |
| _ObpChargeQuotaForObject@12 | 0x84032bc0 | .text | 77 | ntoskrnl/ob/obhandle.c |
| _wctomb | 0x84050bbc | .text | 77 | not established |
| _BnDoubleMod | 0x840093ec | .text | 76 | ntoskrnl/xb/crypto.c |
| _NxkIdeIsr@8 | 0x8402e810 | .text | 76 | not established |
| _vfatNameHash | 0x840502e8 | .text | 76 | drivers/filesystems/vfatfs/fcb.c |
| _AtaReqPortQueueListDispatchNextRequest.lto_priv.0 | 0x8400838c | .text | 76 | not established |
| _NxkIdeStartTimer.constprop.0 | 0x8402e998 | .text | 76 | not established |
| _XeIoQueryVolumeInformation@20 | 0x8404a220 | .text | 76 | ntoskrnl/xb/xbe.c |
| _ExInitializeReadWriteLock@4 | 0x84011e98 | .text | 75 | ntoskrnl/xb/rwlock.c |
| _AtaReadWriteCommand.lto_priv.0 | 0x84007a90 | .text | 75 | drivers/storage/ide/atapi/satl.c |
| _RtlUnicodeToMultiByteN@20 | 0x8403d868 | .text | 75 | ntoskrnl/xb/nls-stubs.c |
| _streamout_astring | 0x8404ed94 | .text | 75 | sdk/lib/crt/printf/streamout.c |
| _streamout_wstring | 0x8404ee2c | .text | 75 | sdk/lib/crt/printf/streamout.c |
| _ExMapHandleToPointer@8 | 0x84012028 | .text | 74 | ntoskrnl/ex/handle.c |
| @KiDebugHandler@16 | 0x840229b0 | .text | 74 | ntoskrnl/ke/i386/traphdlr.c |
| _ExAcquireReadWriteLockExclusive@4 | 0x840110a8 | .text | 74 | ntoskrnl/xb/rwlock.c |
| _HalpGrowArray@8 | 0x84017120 | .text | 74 | hal/halx86/legacy/bus/bushndlr.c |
| _NxpPhyClearLock.lto_priv.0 | 0x8402fe74 | .text | 74 | hal/halx86/xbox/phy.c |
| _KeSynchronizeExecution@12 | 0x8402123c | .text | 74 | ntoskrnl/ke/i386/irqobj.c |
| _XobIsTitleType | 0x8404e030 | .text | 74 | ntoskrnl/xb/obcreate.c |
| _IopLockFileObject.constprop.0 | 0x8401c43c | .text | 73 | not established |
| _IopLockFileObject.constprop.1 | 0x8401c488 | .text | 73 | not established |
| _RtlpHandleDpcStackException@16 | 0x8403e0e0 | .text | 73 | ntoskrnl/rtl/libsupp.c |
| _IoCreateDevice@28 | 0x84019348 | .text | 73 | ntoskrnl/io/iomgr/device.c |
| _IopDeleteIoCompletion@4 | 0x8401bc38 | .text | 73 | ntoskrnl/io/iomgr/iocomp.c |
| _KiCheckForKernelApcDelivery@0 | 0x84022714 | .text | 73 | ntoskrnl/ke/apc.c |
| _DesPermute | 0x8400e5c8 | .text | 72 | ntoskrnl/xb/crypto.c |
| _IopUpdateTransferCount.lto_priv.0;_IopUpdateTransferCount.lto_priv.1 | 0x8401d9f4 | .text | 72 | not established |
| _MiSetSystemCodeProtection@12 | 0x84074cf0 | INIT | 72 | ntoskrnl/mm/ARM3/sysldr.c |
| _BnSubtract | 0x8400965c | .text | 71 | ntoskrnl/xb/crypto.c |
| _NxkIdeTimeout.constprop.0 | 0x8402e9e4 | .text | 71 | not established |
| _XeIoStartNextPacketByKey@8 | 0x8404a2c8 | .text | 71 | ntoskrnl/xb/xbe.c |
| _NtUserIoApcDispatcher@12 | 0x8402ba98 | .text | 71 | not established |
| _KeInitializeQueue@8 | 0x8401f250 | .text | 71 | ntoskrnl/ke/queue.c |
| _FsRtlDoesNameContainWildCards@4 | 0x84014cd0 | .text | 70 | ntoskrnl/fsrtl/name.c |
| _AllocateDevNode.isra.0 | 0x84071f9c | INIT | 70 | ntoskrnl/xb/devtree.c |
| _XeKeInitializeApc@28 | 0x8404a538 | .text | 70 | ntoskrnl/xb/xbe.c |
| _KeInsertHeadQueue@8 | 0x8401f3dc | .text | 70 | ntoskrnl/ke/queue.c |
| _NxkMmDonateHeapPages | 0x8402eb98 | .text | 69 | ntoskrnl/xb/mm/contig.c |
| _KiThreadStartup@0 | 0x84024eac | .text | 69 | ntoskrnl/ke/i386/thrdini.c |
| _RtlInitUnicodeString@8 | 0x8403cc84 | .text | 69 | sdk/lib/rtl/unicode.c |
| _XeApcRundownTrampoline@4 | 0x840497cc | .text | 69 | ntoskrnl/xb/xbe.c |
| _XeIoDismountVolumeByName@4 | 0x8404a17c | .text | 69 | ntoskrnl/xb/xbe.c |
| _IopCleanupFailedIrp@12 | 0x8401ae24 | .text | 69 | ntoskrnl/io/iomgr/irp.c |
| _KeQueryBasePriorityThread@4 | 0x8401f62c | .text | 69 | ntoskrnl/ke/thrdobj.c |
| _KeInsertQueue@8 | 0x8401f424 | .text | 68 | ntoskrnl/ke/queue.c |
| _NxMmMapIoSpace@12 | 0x8402cc28 | .text | 67 | ntoskrnl/xb/mm/iospace.c |
| _NxkPageSupplyCanPin | 0x8402f078 | .text | 67 | not established |
| _XcHMAC@28 | 0x840469ac | .text | 67 | not established |
| _XcBlockCryptCBC@28 | 0x84046928 | .text | 67 | not established |
| _ClassFindModePage@16.constprop.0 | 0x8400bf7c | .text | 67 | drivers/storage/class/classpnp/class.c |
| _PmChecksum.constprop.0 | 0x8403937c | .text | 67 | not established |
| _RtlMultiByteToUnicodeN@20 | 0x8403ce28 | .text | 67 | ntoskrnl/xb/nls-stubs.c |
| _NxvFreePageAtPte | 0x84030590 | .text | 67 | ntoskrnl/xb/mm/vm.c |
| _XeNtSetTimerEx@32 | 0x8404cc4c | .text | 67 | ntoskrnl/xb/xbe.c |
| _XeNtWriteFileGather@32 | 0x8404cce0 | .text | 67 | not established |
| _RawCompletionRoutine@12 | 0x8403ac04 | .text | 67 | ntoskrnl/io/iomgr/rawfs.c |
| _IoGetDriverObjectExtension@8 | 0x84019bc4 | .text | 67 | ntoskrnl/io/iomgr/driver.c |
| @ExfReleaseRundownProtection@4 | 0x84012c94 | .text | 66 | ntoskrnl/ex/rundown.c |
| _IdeInterrupt@0 | 0x84017eb8 | .text | 66 | not established |
| _NxkIdeStartNext.constprop.0 | 0x8402e8b8 | .text | 66 | not established |
| _HalWriteSMBusValue@16 | 0x840160e0 | .text | 66 | ntoskrnl/xb/xbe.c |
| _RtlMapGenericMask@8 | 0x8403cde4 | .text | 66 | sdk/lib/rtl/access.c |
| _wcsstr | 0x8407593c | INIT | 66 | not established |
| @ExfReleasePushLockExclusive@4 | 0x84012b94 | .text | 65 | ntoskrnl/ex/pushlock.c |
| @HalpDispatchInterrupt2ndEntry@4 | 0x84016bfc | .text | 65 | hal/halx86/pic/pic.c |
| _RtlInitAnsiString@8 | 0x8403cc40 | .text | 65 | sdk/lib/rtl/unicode.c |
| _AtaReqGetTagForRequest.lto_priv.0 | 0x84008348 | .text | 65 | drivers/storage/ide/atapi/scsi.c |
| _NxvAllocRegion | 0x8403028c | .text | 65 | ntoskrnl/xb/mm/vm.c |
| _XcpSHAUpdate@12 | 0x84047958 | .text | 64 | not established |
| _HalpPCIReadUshortType1@16 | 0x84017568 | .text | 64 | not established |
| _HalpPCIWriteUshortType1@16 | 0x84017688 | .text | 64 | not established |
| _HalpPCISynchronizeType1@16 | 0x840175c8 | .text | 64 | hal/halx86/legacy/bus/pcibus.c |
| _AddMd.constprop.0 | 0x84071f5c | INIT | 64 | ntoskrnl/xb/nxldr-entry.c |
| _XeNtReadFileScatter@32 | 0x8404c96c | .text | 64 | not established |
| _RtlEqualString@12 | 0x8403c5b0 | .text | 64 | sdk/lib/rtl/unicode.c |
| _RtlEqualUnicodeString@12 | 0x8403c5f0 | .text | 64 | sdk/lib/rtl/unicode.c |
| _IoReuseIrp@8.constprop.0 | 0x8401a308 | .text | 63 | ntoskrnl/io/iomgr/irp.c |
| _IoAcquireRemoveLockEx@20.constprop.0 | 0x84018610 | .text | 63 | ntoskrnl/io/iomgr/remlock.c |
| _MmAllocateContiguousMemorySpecifyCache@32.constprop.0 | 0x84026a2c | .text | 63 | ntoskrnl/mm/ARM3/contmem.c |
| _RtlImageRvaToVa@16.constprop.0 | 0x8403cc00 | .text | 63 | sdk/lib/rtl/image.c |
| _XeRtlTryEnterCriticalSection@4 | 0x8404dacc | .text | 63 | not established |
| _ExAllocatePoolWithQuotaTag@12 | 0x84011568 | .text | 63 | ntoskrnl/xb/mm/pool.c |
| _IoAllocateWorkItem@4 | 0x84018978 | .text | 63 | ntoskrnl/io/iomgr/iowork.c |
| _IoStartTimer@4 | 0x8401a5e0 | .text | 63 | ntoskrnl/io/iomgr/iotimer.c |
| _ExDereferenceCallBackBlock@8 | 0x84011bb4 | .text | 62 | ntoskrnl/ex/callback.c |
| _XcpDESKeyParity@8 | 0x84046d20 | .text | 62 | ntoskrnl/xb/crypto.c |
| _HalpPCIReadUcharType1@16 | 0x840174e8 | .text | 62 | not established |
| _HalpPCIReadUlongType1@16 | 0x84017528 | .text | 62 | not established |
| _HalpPCIWriteUcharType1@16 | 0x84017608 | .text | 62 | not established |
| _HalpPCIWriteUlongType1@16 | 0x84017648 | .text | 62 | not established |
| _HalpHardwareInterruptLevel2 | 0x840173c8 | .text | 62 | hal/halx86/pic/pic.c |
| _IopUnlockFileObject.lto_priv.0.lto_priv.0;_IopUnlockFileObject.lto_priv.1.lto_priv.0;_IopUnlockFileObject.lto_priv.2;_IopUnlockFileObject.lto_priv.3.lto_priv.0 | 0x8401d964 | .text | 62 | not established |
| _KeBugCheckUnicodeToAnsi@12 | 0x8401de38 | .text | 62 | ntoskrnl/ke/bug.c |
| _ExpAllocateTablePagedPool@8 | 0x84013040 | .text | 61 | ntoskrnl/ex/handle.c |
| @ExReleaseFastMutex@4 | 0x840123c8 | .text | 61 | ntoskrnl/ex/fmutex.c |
| _AtaReqPreparePrdTable@16 | 0x840083d8 | .text | 61 | drivers/storage/ide/atapi/scsi.c |
| _RtlpFreeMemory@8 | 0x8403e080 | .text | 61 | ntoskrnl/rtl/libsupp.c |
| _IoGetAttachedDeviceReference@4 | 0x84019b54 | .text | 61 | ntoskrnl/io/iomgr/device.c |
| _IopWorkItemExCallback@8.lto_priv.0 | 0x8401da68 | .text | 60 | not established |
| _CleanupTransferPacketToWorkingSetSizeWorker@12 | 0x8400e0c4 | .text | 60 | drivers/storage/class/classpnp/xferpkt.c |
| _NxppSetRange | 0x84030220 | .text | 60 | ntoskrnl/xb/mm/poolpages.c |
| _NxcLookupBlock | 0x8402dfb4 | .text | 60 | ntoskrnl/xb/mm/cache.c |
| _NxvInsertRegion | 0x840305d4 | .text | 60 | ntoskrnl/xb/mm/vm.c |
| _ExpFreeLowLevelTable@8 | 0x84013280 | .text | 59 | ntoskrnl/ex/handle.c |
| _XcpSHAFinal@8 | 0x840478c0 | .text | 59 | not established |
| _RtlCopyString@8 | 0x8403c294 | .text | 59 | sdk/lib/rtl/unicode.c |
| _NxpPhyWaitForLinkUp | 0x8402ffcc | .text | 59 | hal/halx86/xbox/phy.c |
| _NxPhyGetLinkState@4 | 0x8402cee4 | .text | 59 | hal/halx86/xbox/phy.c |
| _AtaPortSignalWorkerThread | 0x84006b64 | .text | 59 | drivers/storage/ide/atapi/portstate.c |
| _WriteToSMBus.constprop.0.isra.0 | 0x84046100 | .text | 59 | not established |
| _BusTranslate@24 | 0x840099a0 | .text | 59 | ntoskrnl/xb/devtree.c |
| @XobDereferenceObject@4 | 0x8404dfd0 | .text | 59 | ntoskrnl/xb/obcreate.c |
| _PataIssueSoftwareReset | 0x84036534 | .text | 58 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ClassReleaseRemoveLock@8 | 0x8400d2d8 | .text | 58 | not established |
| _ObpDeferObjectDeletion@4 | 0x840333a8 | .text | 58 | ntoskrnl/ob/obref.c |
| _XeIoSetIoCompletion@20 | 0x8404a26c | .text | 58 | ntoskrnl/xb/xbe.c |
| _NxpAllocFailed | 0x8402fcf0 | .text | 58 | ntoskrnl/xb/mm/pool.c |
| _ExAllocateFromNPagedLookasideList | 0x840114f0 | .text | 57 | not established |
| @HalRequestSoftwareInterrupt@4 | 0x84016024 | .text | 57 | hal/halx86/pic/pic.c |
| _CcMapData@24.constprop.0 | 0x8400a15c | .text | 57 | ntoskrnl/xb/mm/cache.c |
| _NxkSetDevNodeState.constprop.0 | 0x84074ea8 | INIT | 57 | ntoskrnl/xb/devnode.c |
| _ExAllocateFromNPagedLookasideList.lto_priv.0.lto_priv.0;_ExAllocateFromNPagedLookasideList.lto_priv.1.lto_priv.0 | 0x8401152c | .text | 57 | not established |
| _PsTerminateSystemThread@4 | 0x840397c4 | .text | 57 | ntoskrnl/ps/kill.c |
| _IoDetachDevice@4 | 0x84019654 | .text | 57 | ntoskrnl/io/iomgr/device.c |
| @ExAcquireRundownProtectionCacheAware@4 | 0x840114b8 | .text | 56 | ntoskrnl/ex/rundown.c |
| _IdeStart@8 | 0x84017f34 | .text | 56 | not established |
| _NxkEepromStore | 0x8402e710 | .text | 56 | ntoskrnl/xb/eeprom.c |
| _vfatDestroyCCB | 0x8404f0c4 | .text | 56 | drivers/filesystems/vfatfs/fcb.c |
| _XeInterruptBindNative.constprop.0 | 0x84049d94 | .text | 56 | not established |
| _AtaCopyIdStringSafe | 0x84004204 | .text | 56 | drivers/storage/ide/atapi/enum.c |
| _ReadfromSMBus.constprop.0.isra.0 | 0x8403ba60 | .text | 56 | not established |
| _XeHalGetInterruptVector@8 | 0x84049a18 | .text | 56 | ntoskrnl/xb/xbe.c |
| _XeRtlLeaveCriticalSection@4 | 0x8404da6c | .text | 56 | not established |
| _MmLockUnlockPhysicalPage@8 | 0x840273e4 | .text | 55 | ntoskrnl/xb/mm/api.c |
| _XcUpdateCrypto@8 | 0x84046b68 | .text | 55 | ntoskrnl/xb/crypto.c |
| _HalpXboxSmBusReadByte | 0x84017c50 | .text | 55 | hal/halx86/xbox/smbus.c |
| _IopGetFileMode | 0x8401c3ac | .text | 55 | ntoskrnl/io/iomgr/iofunc.c |
| _NxkMmClearPersistence | 0x8402eb60 | .text | 54 | not established |
| _RtlStringCbPrintfW.lto_priv.0.lto_priv.0;_RtlStringCbPrintfW.lto_priv.1;_RtlStringCbPrintfW.lto_priv.2;_RtlStringCbPrintfW.lto_priv.3.lto_priv.0;_RtlStringCbPrintfW.lto_priv.4.lto_priv.0 | 0x8403d0f8 | .text | 54 | not established |
| _NtSignalAndWaitForSingleObjectEx@20 | 0x8402b9e4 | .text | 54 | ntoskrnl/xb/xbe.c |
| _RtlFreeAnsiString@4 | 0x8403c944 | .text | 54 | sdk/lib/rtl/unicode.c |
| _RtlFreeUnicodeString@4 | 0x8403c97c | .text | 54 | sdk/lib/rtl/unicode.c |
| _IoQueueWorkItem@16 | 0x84019ed0 | .text | 54 | ntoskrnl/io/iomgr/iowork.c |
| @ExfInterlockedInsertTailList@12 | 0x84012a64 | .text | 53 | ntoskrnl/ex/interlocked.c |
| _NxkKdpStub@24.lto_priv.0 | 0x8402eb28 | .text | 53 | ntoskrnl/xb/kd-release-stubs.c |
| _XcModExp@20 | 0x84046a18 | .text | 53 | not established |
| _XcBlockCrypt@20 | 0x840468f0 | .text | 53 | not established |
| _XeKeDisconnectInterrupt@4 | 0x8404a4f4 | .text | 53 | ntoskrnl/xb/interrupt.c |
| _HalpGetSystemInterruptVector@24 | 0x840170e8 | .text | 53 | hal/halx86/legacy/bus/sysbus.c |
| _HalBeginSystemInterrupt@12 | 0x84015874 | .text | 53 | hal/halx86/pic/pic.c |
| @HalpLookupHandler@16 | 0x84017408 | .text | 53 | hal/halx86/legacy/bus/bushndlr.c |
| _ClassAddDevice@8 | 0x8400adcc | .text | 53 | drivers/storage/class/classpnp/class.c |
| _KiSuspendThread@12 | 0x84024bac | .text | 53 | ntoskrnl/ke/thrdobj.c |
| @ExReleaseRundownProtectionCacheAware@4 | 0x84012638 | .text | 52 | ntoskrnl/ex/rundown.c |
| _NxMmAllocateContiguousMemory@4 | 0x8402c6a4 | .text | 52 | ntoskrnl/xb/mm/contig.c |
| _HalDisableSystemInterrupt@8 | 0x840158bc | .text | 52 | hal/halx86/pic/pic.c |
| _RtlStringCchPrintfW.lto_priv.0;_RtlStringCchPrintfW.lto_priv.1;_RtlStringCchPrintfW.lto_priv.2 | 0x8403d280 | .text | 52 | not established |
| _RtlOemToUnicodeN@20 | 0x8403cf78 | .text | 52 | ntoskrnl/xb/nls-stubs.c |
| _RtlUnicodeToOemN@20 | 0x8403d8c8 | .text | 52 | ntoskrnl/xb/nls-stubs.c |
| __SEH3$_FilterFunction.2 | 0x8404e158 | .text | 52 | not established |
| _NxvPteToProtect.lto_priv.0 | 0x84030684 | .text | 52 | ntoskrnl/xb/mm/vm.c |
| _RtlImageNtHeader@4 | 0x8403cb1c | .text | 52 | sdk/lib/rtl/image.c |
| _XeObMakeTemporaryObject@4 | 0x8404d1e4 | .text | 52 | ntoskrnl/xb/xbe.c |
| _XeNtAllocateVirtualMemory@20 | 0x8404af94 | .text | 52 | ntoskrnl/xb/xbe.c |
| @ExfInterlockedRemoveHeadList@8 | 0x84012a9c | .text | 51 | ntoskrnl/ex/interlocked.c |
| @XbExfInterlockedInsertHeadList@8 | 0x8404613c | .text | 51 | ntoskrnl/xb/exflist.c |
| @XbExfInterlockedInsertTailList@8 | 0x84046170 | .text | 51 | ntoskrnl/xb/exflist.c |
| @XbExfInterlockedRemoveHeadList@4 | 0x840461a4 | .text | 51 | ntoskrnl/xb/exflist.c |
| _XeNtQueryEvent@8 | 0x8404c4a8 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryMutant@8 | 0x8404c60c | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQuerySemaphore@8 | 0x8404c640 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryTimer@8 | 0x8404c728 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryIoCompletion@8 | 0x8404c5d8 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XepDecommitRange | 0x8404df9c | .text | 51 | ntoskrnl/xb/xbe.c |
| _KeBugCheckEx@20 | 0x8401de04 | .text | 51 | ntoskrnl/ke/bug.c |
| _KeSetTimer@16 | 0x84020e48 | .text | 51 | ntoskrnl/ke/timerobj.c |
| _KiReadyThread@4 | 0x84024588 | .text | 50 | ntoskrnl/ke/thrdschd.c |
| _XeAllocTls.lto_priv.0 | 0x84049724 | .text | 49 | ntoskrnl/xb/xbe.c |
| _IoAttachDeviceToDeviceStackSafe@12 | 0x840189e0 | .text | 48 | ntoskrnl/io/iomgr/device.c |
| _IsDotOrDotDot | 0x8401daa4 | .text | 48 | drivers/filesystems/vfatfs/string.c |
| _AtaPdoCompletionRoutine@12 | 0x840061d8 | .text | 48 | drivers/storage/ide/atapi/pdo.c |
| _ClassSignalCompletion@12 | 0x8400d9e0 | .text | 48 | drivers/storage/class/classpnp/class.c |
| _RtlClearAllBits@4 | 0x84074f94 | INIT | 48 | sdk/lib/rtl/bitmap.c |
| _IopSynchronousCompletion@12 | 0x8401d800 | .text | 48 | ntoskrnl/io/iomgr/irp.c |
| @KefAcquireSpinLockAtDpcLevel@4;@KefReleaseSpinLockFromDpcLevel@4 | 0x840223cc | .text | 48 | hal/halx86/generic/spinlock.c;ntoskrnl/ke/spinlock.c |
| __invalid_parameter | 0x84075818 | INIT | 48 | not established |
| _IdeTimeout@0 | 0x84017f6c | .text | 47 | not established |
| _PmSet.lto_priv.0 | 0x840393e4 | .text | 47 | not established |
| _NextCluster | 0x84027e7c | .text | 47 | drivers/filesystems/vfatfs/rw.c |
| _VidCleanUp@0 | 0x8407575c | INIT | 47 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _ClassGlobalDispatch@8 | 0x8400c0f0 | .text | 47 | drivers/storage/class/classpnp/dispatch.c |
| _ClassAcquireRemoveLockEx@16 | 0x8400ad9c | .text | 47 | not established |
| _FsRtlPostPagingFileStackOverflow@12.constprop.0 | 0x84015120 | .text | 47 | ntoskrnl/fsrtl/stackovf.c |
| _NxppTestRange | 0x8403025c | .text | 47 | ntoskrnl/xb/mm/poolpages.c |
| _KeLeaveCriticalRegion@0 | 0x8401f58c | .text | 47 | ntoskrnl/ke/apc.c |
| _KeInitializeTimerEx@8 | 0x8401f2e0 | .text | 47 | ntoskrnl/ke/timerobj.c |
| @KiAcquireFastMutex@4 | 0x84022458 | .text | 47 | ntoskrnl/ke/wait.c |
| _memcmp | 0x8404e5e0 | .text | 47 | not established |
| _towlower | 0x8404eed8 | .text | 47 | not established |
| @ExAcquireFastMutex@4 | 0x84011078 | .text | 46 | ntoskrnl/ex/fmutex.c |
| @ExfTryToWakePushLock@4 | 0x84012d30 | .text | 46 | ntoskrnl/ex/pushlock.c |
| _ExpDeleteMutant@4 | 0x84013080 | .text | 46 | ntoskrnl/ex/mutant.c |
| _NxkPageSupplySetOwner | 0x8402f1d4 | .text | 46 | ntoskrnl/xb/mm/pagesupply.c |
| _VfatStackOverflowRead@8 | 0x84044ef0 | .text | 46 | drivers/filesystems/vfatfs/rw.c |
| _AtaReqStartCompletionDpc | 0x840088bc | .text | 46 | drivers/storage/ide/atapi/scsi.c |
| _PciCfgWrite16 | 0x84074ee4 | INIT | 46 | ntoskrnl/xb/pci.c |
| __SEH3$_C_except_handler | 0x8404e0a0 | .text | 46 | not established |
| __SEH3$_FinallyFunction.7 | 0x8404e2b4 | .text | 46 | not established |
| @XeObfDereferenceObject@4 | 0x8404d5fc | .text | 46 | ntoskrnl/xb/xbe.c |
| _ExInterlockedAddLargeInteger@16 | 0x84011fbc | .text | 45 | ntoskrnl/ex/interlocked.c |
| _FsRtlNotifyUninitializeSync@4 | 0x840150f0 | .text | 45 | ntoskrnl/fsrtl/notify.c |
| _IdeTimerDpc@16 | 0x84017f9c | .text | 45 | not established |
| _PciRead | 0x84038bd4 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c |
| _PciWrite | 0x84038c04 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c |
| _AtaPortCompleteInternalRequest | 0x84006208 | .text | 45 | drivers/storage/ide/atapi/portstate.c |
| _FsRtlPostStackOverflow@12.constprop.0 | 0x84015150 | .text | 45 | ntoskrnl/fsrtl/stackovf.c |
| _ObReferenceObjectByPointer@16 | 0x8403259c | .text | 45 | ntoskrnl/ob/obref.c |
| _PciCfgWrite32 | 0x840370cc | .text | 45 | ntoskrnl/xb/pci.c |
| _NxHalEnableSystemInterrupt@8 | 0x8402c674 | .text | 45 | ntoskrnl/xb/xbe.c |
| @XeObfReferenceObject@4 | 0x8404d62c | .text | 45 | ntoskrnl/xb/xbe.c |
| _ObDereferenceProcessHandleTable@4 | 0x840310b0 | .text | 45 | ntoskrnl/ob/obhandle.c |
| _NxkPageSupplyIsPinned | 0x8402f0e0 | .text | 44 | not established |
| _HalFreeCommonBuffer@24 | 0x84015a20 | .text | 44 | hal/halx86/generic/dma.c |
| _IopDereferenceDeviceObject@8.constprop.0 | 0x8401bc84 | .text | 44 | ntoskrnl/io/iomgr/device.c |
| _PsExitSpecialApc@20 | 0x84039594 | .text | 44 | ntoskrnl/ps/kill.c |
| _RtlSprintf | 0x8403d060 | .text | 44 | ntoskrnl/xb/rtlprintf.c |
| _XeIoStartPacket@12 | 0x8404a310 | .text | 44 | ntoskrnl/xb/xbe.c |
| _BnCompare | 0x840093c0 | .text | 43 | ntoskrnl/xb/crypto.c |
| _PataPrepareIo | 0x840367b8 | .text | 43 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _AtaCtrlCallStartController | 0x8400428c | .text | 43 | drivers/storage/ide/pciidex/fdo.c |
| _AtaPortMarkDeviceFailed | 0x84006430 | .text | 43 | drivers/storage/ide/atapi/portstate.c |
| _NxkIdeInitializeCompletion.constprop.0 | 0x84074e7c | INIT | 43 | not established |
| @IopInterlockedIncrementUlong@8.constprop.0 | 0x8401c3ec | .text | 43 | ntoskrnl/io/iomgr/volume.c |
| _IoReleaseRemoveLockEx@12.constprop.0 | 0x8401a264 | .text | 43 | ntoskrnl/io/iomgr/remlock.c |
| @ObReferenceObjectSafe@4 | 0x840325cc | .text | 43 | ntoskrnl/ob/obref.c |
| _RtlSnprintf | 0x8403d034 | .text | 43 | ntoskrnl/xb/rtlprintf.c |
| _XeRtlInitializeCriticalSection@4 | 0x8404da40 | .text | 43 | not established |
| _IoIsOperationSynchronous@4 | 0x84019e4c | .text | 43 | drivers/filesystems/vfatfs/misc.c;ntoskrnl/io/iomgr/irp.c |
| _KeResetEvent@4 | 0x8402020c | .text | 43 | ntoskrnl/ke/eventobj.c |
| _InbvAcquireLock@0 | 0x84017fcc | .text | 42 | ntoskrnl/inbv/inbv.c |
| _IdeNext@0 | 0x84017efc | .text | 42 | not established |
| _AtaPortTimeout | 0x84006ba0 | .text | 42 | drivers/storage/ide/atapi/portstate.c |
| __SEH3$_CallFinally.constprop.0 | 0x8404e0d0 | .text | 42 | not established |
| _KeReleaseMutex@8.constprop.0 | 0x8401f908 | .text | 42 | ntoskrnl/ke/mutex.c |
| _PciCfgAddress.lto_priv.0 | 0x840370a0 | .text | 42 | ntoskrnl/xb/pci.c |
| _IopWorkItemCallback@4 | 0x8401da3c | .text | 42 | ntoskrnl/io/iomgr/iowork.c |
| _vfatDirEntryGetFirstCluster | 0x8404f184 | .text | 41 | drivers/filesystems/vfatfs/direntry.c |
| _RtlVsprintf | 0x8403dcc8 | .text | 41 | ntoskrnl/xb/rtlprintf.c |
| _KeInitializeMutex@8 | 0x8401f224 | .text | 41 | ntoskrnl/ke/mutex.c |
| _HalpXboxSmBusWriteByte | 0x84017d80 | .text | 40 | hal/halx86/xbox/smbus.c |
| _HalReturnToFirmware@4 | 0x84016060 | .text | 40 | hal/halx86/xbox/reboot.c |
| @KiSystemFatalException@8 | 0x84024e84 | .text | 40 | ntoskrnl/ke/i386/exp.c |
| _RtlVsnprintf | 0x8403dca0 | .text | 40 | ntoskrnl/xb/rtlprintf.c |
| _AuxDup.lto_priv.0 | 0x84072200 | INIT | 40 | ntoskrnl/xb/nxldr-entry.c |
| _KeSetDisableBoostThread@8 | 0x84020670 | .text | 40 | ntoskrnl/ke/thrdobj.c |
| @KiUnwaitThread@12 | 0x840264f8 | .text | 40 | ntoskrnl/ke/wait.c |
| _streamout_char | 0x8404ee04 | .text | 40 | sdk/lib/crt/printf/streamout.c |
| _XcSHAUpdate@12 | 0x84046b40 | .text | 39 | not established |
| _XcRC4Key@12 | 0x84046ae0 | .text | 39 | not established |
| _XcRC4Crypt@12 | 0x84046ab8 | .text | 39 | not established |
| _XcPKEncPublic@12 | 0x84046a78 | .text | 39 | not established |
| _XcPKDecPrivate@12 | 0x84046a50 | .text | 39 | not established |
| _XcVerifyPKCS1Signature@12 | 0x84046ba0 | .text | 39 | not established |
| _XcKeyTable@12 | 0x840469f0 | .text | 39 | not established |
| _VfatAcquireForCcFlush@8.lto_priv.0 | 0x8403f4c8 | .text | 39 | drivers/filesystems/vfatfs/fastio.c |
| _VfatAcquireForLazyWrite@8 | 0x8403f4f0 | .text | 39 | drivers/filesystems/vfatfs/fastio.c |
| _ExFreeToNPagedLookasideList | 0x84011ddc | .text | 39 | not established |
| _HalpXboxBlacklistedPCISlot | 0x84017bb8 | .text | 39 | hal/halx86/legacy/bus/pcibus.c |
| _AtaReqCompletionDpc@16 | 0x84007df8 | .text | 39 | drivers/storage/ide/atapi/scsi.c |
| _IoGetDmaAdapter@12.constprop.0 | 0x84019b9c | .text | 39 | ntoskrnl/xb/pnpstubs.c |
| _IoInitializeRemoveLockEx@20.constprop.0 | 0x84019d98 | .text | 39 | ntoskrnl/io/iomgr/remlock.c |
| _ExFreeToNPagedLookasideList.lto_priv.0.lto_priv.0;_ExFreeToNPagedLookasideList.lto_priv.1.lto_priv.0 | 0x84011e04 | .text | 39 | not established |
| _BusDriverEntryStub@8.lto_priv.0 | 0x84009790 | .text | 39 | ntoskrnl/xb/devtree.c |
| __SEH3$_FilterFunction.19 | 0x8404e130 | .text | 39 | not established |
| @ObDereferenceObjectEx@8 | 0x84031088 | .text | 39 | ntoskrnl/ob/obref.c |
| _RtlpAllocateMemory@8 | 0x8403de74 | .text | 39 | ntoskrnl/rtl/libsupp.c |
| _KeAcquireInterruptSpinLock@4 | 0x8401dc30 | .text | 39 | ntoskrnl/ke/spinlock.c |
| _KeBugCheck@4 | 0x8401dddc | .text | 39 | ntoskrnl/ke/bug.c |
| _DiskBootDriverReinit@12 | 0x8400ea64 | .text | 38 | drivers/storage/class/disk/disk.c |
| _AtaCopyIdStringUnsafe | 0x8400423c | .text | 38 | drivers/storage/ide/atapi/enum.c |
| _BusGetDmaAdapter@12 | 0x8400983c | .text | 38 | ntoskrnl/xb/devtree.c |
| _ObpDeleteSymbolicLink@4 | 0x84033928 | .text | 38 | ntoskrnl/ob/oblink.c |
| _RtlExtendedIntegerMultiply@12 | 0x8403c630 | .text | 38 | sdk/lib/rtl/largeint.c |
| _XeExAllocatePool@4 | 0x8404990c | .text | 38 | ntoskrnl/xb/xbe.c |
| _KeQuerySystemTime@4 | 0x8401f778 | .text | 38 | ntoskrnl/ke/clock.c |
| _DefaultQueryInfoBufferCheck.lto_priv.0 | 0x8400e198 | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.1 | 0x8400e1c0 | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.2 | 0x8400e1e8 | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.3 | 0x8400e210 | .text | 37 | not established |
| _IoAttachDeviceToDeviceStack@8 | 0x840189b8 | .text | 37 | ntoskrnl/io/iomgr/device.c |
| _IdeFinish@0 | 0x84017df4 | .text | 37 | not established |
| _AtaCtrlAbortChannel | 0x84004264 | .text | 37 | drivers/storage/ide/pciidex/fdo.c |
| @KeInitializeGuardedMutex@4.constprop.0 | 0x8401f170 | .text | 37 | ntoskrnl/ke/gmutex.c |
| _NxHalDisableSystemInterrupt@4 | 0x8402c64c | .text | 37 | ntoskrnl/xb/xbe.c |
| _XeExAllocatePoolWithTag@8 | 0x84049934 | .text | 37 | ntoskrnl/xb/xbe.c |
| _DefaultQueryInfoBufferCheck | 0x8400e170 | .text | 37 | not established |
| _KeInitializeSemaphore@12 | 0x8401f298 | .text | 37 | ntoskrnl/ke/semphobj.c |
| @ExfAcquireRundownProtection@4 | 0x84012a20 | .text | 36 | ntoskrnl/ex/rundown.c |
| _xHalTranslateBusAddress@24 | 0x84051478 | .text | 36 | ntoskrnl/fstub/halstub.c |
| _NxMmGetPhysicalAddress@4 | 0x8402cbb4 | .text | 36 | ntoskrnl/xb/mm/iospace.c |
| _XbExpBugCheck | 0x840461d8 | .text | 36 | not established |
| _streamout_char | 0x8404ede0 | .text | 36 | sdk/lib/crt/printf/streamout.c |
| _AtaReqDeviceQueueRemoveEntry | 0x840080c8 | .text | 35 | not established |
| _I2CTransmitByteGetReturn.lto_priv.0;_I2CTransmitByteGetReturn.lto_priv.1 | 0x84017da8 | .text | 35 | not established |
| _NxvFindRegion | 0x8403056c | .text | 35 | ntoskrnl/xb/mm/vm.c |
| _XobIsTitleObject | 0x8404e00c | .text | 35 | ntoskrnl/xb/obcreate.c |
| _ObpValidateAccessMask@4 | 0x84035100 | .text | 35 | ntoskrnl/ob/obhandle.c |
| _NxkPageSupplyIsFree | 0x8402f0bc | .text | 34 | ntoskrnl/xb/mm/pagesupply.c |
| @HaliReferenceHandlerForBus@8 | 0x84016154 | .text | 34 | hal/halx86/legacy/bus/bushndlr.c |
| _XdvdDispatchWrite@8 | 0x84048eb4 | .text | 34 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _IopInvalidDeviceRequest@8 | 0x8401c418 | .text | 34 | ntoskrnl/io/iomgr/driver.c |
| _KeInitializeEvent@12 | 0x8401f134 | .text | 34 | ntoskrnl/ke/eventobj.c |
| _ExSystemTimeToLocalTime@8 | 0x840127a4 | .text | 33 | ntoskrnl/ex/time.c |
| _PmHash.lto_priv.0 | 0x840393c0 | .text | 33 | not established |
| _xbv_malloc.lto_priv.0;_xbv_malloc.lto_priv.1;_xbv_malloc.lto_priv.2;_xbv_malloc.lto_priv.3 | 0x840514c0 | .text | 33 | not established |
| _KeFlushEntireTb@8 | 0x8401ebfc | .text | 33 | ntoskrnl/ke/i386/cpu.c |
| _KeReleaseInterruptSpinLock@8 | 0x8401f7dc | .text | 33 | ntoskrnl/ke/spinlock.c |
| _iswctype | 0x8404e554 | .text | 33 | sdk/lib/crt/string/iswctype_nt.c |
| _ExLocalTimeToSystemTime@8 | 0x84012008 | .text | 32 | ntoskrnl/ex/time.c |
| @HalExamineMBR@16.constprop.0 | 0x84015a00 | .text | 32 | ntoskrnl/fstub/disksup.c |
| _ExSizeOfRundownProtectionCacheAware@0 | 0x84012784 | .text | 31 | ntoskrnl/ex/rundown.c |
| _XcSHAFinal@8 | 0x84046b08 | .text | 31 | not established |
| _XcDESKeyParity@8 | 0x8404698c | .text | 31 | not established |
| _XcCryptService@8 | 0x8404696c | .text | 31 | not established |
| _NxkIdeResetComplete | 0x8402e85c | .text | 31 | not established |
| _PataEnumerateChannel | 0x8403640c | .text | 31 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ForwardIrpAndForget@8 | 0x84014bec | .text | 31 | drivers/storage/partmgr/utils.c |
| _RtlpGetStackLimits@8 | 0x8403e0c0 | .text | 31 | ntoskrnl/rtl/libsupp.c |
| __SEH3$_FilterFunction.3 | 0x8404e1e0 | .text | 31 | not established |
| __SEH3$_FilterFunction.8 | 0x8404e27c | .text | 31 | not established |
| _RtlClearBit@8 | 0x8403c098 | .text | 31 | sdk/lib/rtl/bitmap.c |
| _IoFreeWorkItem@4 | 0x84019b34 | .text | 31 | ntoskrnl/io/iomgr/iowork.c |
| _KeUnstackDetachProcess@4 | 0x84021598 | .text | 31 | ntoskrnl/ke/procobj.c |
| _NxkIdeSetHardwareIsr | 0x8402e87c | .text | 30 | not established |
| _vfatFCBIsRoot | 0x8404f350 | .text | 30 | drivers/filesystems/vfatfs/fcb.c |
| _HalpSetTimerRollOver@4 | 0x840179a4 | .text | 30 | hal/halx86/generic/timer.c |
| _HalpPCIReleaseSynchronzationType1@8 | 0x840175a8 | .text | 30 | hal/halx86/legacy/bus/pcibus.c |
| @KeAcquireQueuedSpinLock@4 | 0x8401dc58 | .text | 30 | hal/halx86/generic/spinlock.c |
| _ObDereferenceObjectDeferDelete@4 | 0x84031068 | .text | 30 | ntoskrnl/ob/obref.c |
| _XeIoAllocateIrp@4 | 0x84049e54 | .text | 30 | ntoskrnl/xb/xbe.c |
| _KeInitializeDpc@12 | 0x8401f114 | .text | 30 | ntoskrnl/ke/dpc.c |
| @ExfInterlockedCompareExchange64@12 | 0x84012a44 | .text | 29 | ntoskrnl/ex/interlocked.c |
| _PmBit.lto_priv.0 | 0x8403935c | .text | 29 | not established |
| _HalpGetAdapterMaximumPhysicalAddress@4 | 0x84016cc0 | .text | 29 | hal/halx86/generic/dma.c |
| @KeReleaseQueuedSpinLock@8 | 0x8401f934 | .text | 29 | hal/halx86/generic/spinlock.c |
| _ClassDispatchUnimplemented@8 | 0x8400bf5c | .text | 29 | not established |
| _ObCloseHandle@8.constprop.0 | 0x840306b8 | .text | 29 | ntoskrnl/ob/obhandle.c |
| _PdoDispatchDefault@8 | 0x84038c34 | .text | 29 | ntoskrnl/xb/devtree.c |
| _XeIoStartNextPacket@4 | 0x8404a2a8 | .text | 29 | ntoskrnl/xb/xbe.c |
| _ExFreePool@4 | 0x84011cdc | .text | 29 | ntoskrnl/xb/mm/pool.c |
| _KeInitializeTimer@4 | 0x8401f2c0 | .text | 29 | ntoskrnl/ke/timerobj.c |
| _NtClose@4 | 0x840280c0 | .text | 29 | ntoskrnl/ob/obhandle.c |
| _NxkIdeSetTimeout | 0x8402e89c | .text | 28 | not established |
| _AtaReqFreezeQueue | 0x8400832c | .text | 28 | drivers/storage/ide/atapi/scsi.c |
| _ExIsResourceAcquiredExclusiveLite@4 | 0x84011fec | .text | 27 | ntoskrnl/ex/resource.c |
| _InbvReleaseLock@0 | 0x840181c4 | .text | 27 | ntoskrnl/inbv/inbv.c |
| _ExUnlockHandleTableEntry@8 | 0x84012834 | .text | 27 | ntoskrnl/ex/handle.c |
| _XdvdDispatchCleanup@8 | 0x84047c18 | .text | 27 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _XeRtlEnterCriticalSectionAndRegion@4 | 0x8404da24 | .text | 27 | not established |
| _XeRtlLeaveCriticalSectionAndRegion@4 | 0x8404daa4 | .text | 27 | not established |
| _RawShutdown@8 | 0x8403b70c | .text | 27 | ntoskrnl/io/iomgr/rawfs.c |
| _KeSetTimeIncrement@8 | 0x84074bb0 | INIT | 27 | ntoskrnl/ke/clock.c |
| _isspace | 0x84075920 | INIT | 27 | not established |
| @KeAcquireInStackQueuedSpinLockRaiseToSynch@8 | 0x8401dc14 | .text | 26 | hal/halx86/generic/spinlock.c |
| _HalWriteSMCScratchRegister@4 | 0x84016124 | .text | 26 | ntoskrnl/xb/xbe.c |
| _KeQueryInterruptTime@0 | 0x8401f674 | .text | 26 | ntoskrnl/ke/clock.c |
| _PmImageBytes | 0x84074f14 | INIT | 25 | not established |
| _DesBit | 0x8400e2d4 | .text | 25 | ntoskrnl/xb/crypto.c |
| _RtlTestBit@8.constprop.0 | 0x8403d2b4 | .text | 25 | sdk/lib/rtl/bitmap.c |
| _IopFreeIrpKernelApc@20 | 0x8401c33c | .text | 25 | ntoskrnl/io/iomgr/irp.c |
| _IopAbortIrpKernelApc@4 | 0x8401abe8 | .text | 25 | ntoskrnl/io/iomgr/irp.c |
| _CdromStartDevice@4 | 0x8400ad84 | .text | 24 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _PdoDispatchPower@8 | 0x84038ed0 | .text | 24 | ntoskrnl/xb/devtree.c |
| @IoGetPagingIoPriority@4 | 0x84019c08 | .text | 24 | ntoskrnl/io/iomgr/irp.c |
| _IoSetHardErrorOrVerifyDevice@8 | 0x8401a348 | .text | 24 | ntoskrnl/io/iomgr/util.c |
| @KeInitializeGate@4 | 0x8401f158 | .text | 24 | ntoskrnl/ke/gate.c |
| _XcSHAInit@4 | 0x84046b28 | .text | 23 | not established |
| _XcPKGetKeyLen@4 | 0x84046aa0 | .text | 23 | not established |
| _VfatReleaseForCcFlush@8.lto_priv.0 | 0x840447b0 | .text | 23 | drivers/filesystems/vfatfs/fastio.c |
| __SEH3$_FilterFunction.6 | 0x8404e240 | .text | 23 | not established |
| __SEH3$_FilterFunction.4 | 0x8404e210 | .text | 23 | not established |
| _XeDbgPrompt@12 | 0x84049814 | .text | 23 | not established |
| _AtaStorageNotificationWorker@8 | 0x840090d0 | .text | 22 | drivers/storage/ide/atapi/atapi.c |
| _AtaSwapIdString | 0x8400919c | .text | 22 | drivers/storage/ide/atapi/enum.c |
| _PspQueueApcSpecialApc@20 | 0x8403a9ac | .text | 22 | ntoskrnl/ps/state.c |
| _RtlUpperChar@4 | 0x8403dc30 | .text | 22 | ntoskrnl/xb/nls-stubs.c |
| _RtlLowerChar@4 | 0x8403cdcc | .text | 22 | ntoskrnl/xb/nls-stubs.c |
| _IoAcquireVpbSpinLock@4 | 0x84018650 | .text | 22 | ntoskrnl/io/iomgr/volume.c |
| _KeInitializeDeviceQueue@4 | 0x8401f0fc | .text | 22 | ntoskrnl/ke/devqueue.c |
| _MmFreeContiguousMemorySpecifyCache@12 | 0x8402701c | .text | 22 | ntoskrnl/mm/ARM3/contmem.c |
| _XcpRC4Key@12 | 0x840478a8 | .text | 21 | ntoskrnl/xb/crypto.c |
| _XcpRC4Crypt@12 | 0x84047890 | .text | 21 | ntoskrnl/xb/crypto.c |
| _PciIdeCheckInterrupt | 0x8403719c | .text | 21 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _NxkCaseInit.lto_priv.0 | 0x8402e4e0 | .text | 21 | not established |
| _RtlUpcaseUnicodeChar@4 | 0x8403db30 | .text | 21 | ntoskrnl/xb/nls-stubs.c |
| _RtlDowncaseUnicodeChar@4 | 0x8403c4f4 | .text | 21 | ntoskrnl/xb/nls-stubs.c |
| _IoReleaseCancelSpinLock@4 | 0x8401a24c | .text | 21 | ntoskrnl/io/iomgr/util.c |
| _IoReleaseVpbSpinLock@4 | 0x8401a290 | .text | 21 | ntoskrnl/io/iomgr/volume.c |
| @XbHalpIoReadPartitionTableStub@16 | 0x84046280 | .text | 20 | not established |
| _READ_PORT_BUFFER_USHORT@12 | 0x8403aae8 | .text | 20 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_USHORT@12 | 0x84045e0c | .text | 20 | hal/halx86/generic/portio.c |
| _IoSetStartIoAttributes@12.constprop.0 | 0x8401a504 | .text | 20 | ntoskrnl/io/iomgr/device.c |
| _READ_PORT_BUFFER_UCHAR@12 | 0x8403aac0 | .text | 19 | hal/halx86/generic/portio.c |
| _READ_PORT_BUFFER_ULONG@12 | 0x8403aad4 | .text | 19 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_UCHAR@12 | 0x84045de4 | .text | 19 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_ULONG@12 | 0x84045df8 | .text | 19 | hal/halx86/generic/portio.c |
| _I2CWriteBytetoRegister.isra.0 | 0x84017de0 | .text | 19 | not established |
| __SEH3$_FilterFunction.11 | 0x8404e104 | .text | 19 | not established |
| __SEH3$_FilterFunction.21 | 0x8404e1ac | .text | 19 | not established |
| __SEH3$_FilterFunction.8 | 0x8404e268 | .text | 19 | not established |
| __isctype | 0x84075848 | INIT | 19 | not established |
| _atol | 0x8407590c | INIT | 19 | not established |
| _IoReadDiskSignature@12 | 0x84019f08 | .text | 18 | ntoskrnl/fstub/fstubex.c |
| _VfatReleaseFromLazyWrite@4 | 0x840447d0 | .text | 18 | drivers/filesystems/vfatfs/fastio.c |
| _I2CTransmitWord.isra.0 | 0x84017dcc | .text | 18 | not established |
| _KiUnexpectedInterrupt | 0x84026318 | .text | 18 | ntoskrnl/ke/i386/irqobj.c |
| @KeReleaseInStackQueuedSpinLock@4 | 0x8401f7c8 | .text | 17 | hal/halx86/generic/spinlock.c |
| _ObMakeTemporaryObject@4 | 0x84031acc | .text | 17 | ntoskrnl/ob/oblife.c |
| _RtlMultiByteToUnicodeSize@12 | 0x8403ce6c | .text | 17 | ntoskrnl/xb/nls-stubs.c |
| _RtlUnicodeToMultiByteSize@12 | 0x8403d8b4 | .text | 17 | ntoskrnl/xb/nls-stubs.c |
| _XobShimDelete@4 | 0x8404e08c | .text | 17 | ntoskrnl/xb/obcreate.c |
| __SEH3$_JumpToTarget.lto_priv.0 | 0x8404e338 | .text | 17 | not established |
| @XbHalpExamineMBRStub@16 | 0x84046270 | .text | 15 | not established |
| _AtaPortWorkerSignalDpc@16 | 0x84006bcc | .text | 15 | drivers/storage/ide/atapi/portstate.c |
| _CcDeferWrite@24.constprop.0 | 0x84009e24 | .text | 15 | ntoskrnl/xb/mm/cache.c |
| _AtaReqTerminateInvalidField.lto_priv.0 | 0x84008f04 | .text | 15 | drivers/storage/ide/atapi/satl.c |
| _VfatHandleDeferredWrite@8 | 0x84043260 | .text | 15 | drivers/filesystems/vfatfs/misc.c |
| @HalClearSoftwareInterrupt@4 | 0x840158ac | .text | 14 | hal/halx86/pic/pic.c |
| _CcSetDirtyPinnedData@8.constprop.0 | 0x8400a1e8 | .text | 14 | ntoskrnl/xb/mm/cache.c |
| __SEH3$_FinallyFunction.3 | 0x8404e2a4 | .text | 14 | not established |
| _XbExpStub_7@12 | 0x8404625c | .text | 13 | not established |
| _XbExpStub_11@12 | 0x840461fc | .text | 13 | not established |
| _XbExpStub_374@8 | 0x8404620c | .text | 13 | not established |
| _XbExpStub_375@8 | 0x8404621c | .text | 13 | not established |
| _XbExpStub_376@0 | 0x8404622c | .text | 13 | not established |
| _XbExpStub_377@8 | 0x8404623c | .text | 13 | not established |
| _XbExpStub_378@8 | 0x8404624c | .text | 13 | not established |
| _KeRaiseIrqlToDpcLevel@0 | 0x8401f7a8 | .text | 13 | hal/halx86/pic/pic.c |
| _KeRaiseIrqlToSynchLevel@0 | 0x8401f7b8 | .text | 13 | hal/halx86/pic/pic.c |
| _XobShimClose@20 | 0x8404e07c | .text | 13 | ntoskrnl/xb/obcreate.c |
| _KeIsExecutingDpc@0 | 0x8401f57c | .text | 13 | ntoskrnl/ke/dpc.c |
| _PataReadStatus | 0x84036a8c | .text | 12 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| @KfRaiseIrql@4 | 0x8402244c | .text | 12 | hal/halx86/pic/pic.c |
| _AvSetSavedDataAddress@4 | 0x840093b4 | .text | 12 | hal/halx86/xbox/av.c |
| @ObfReferenceObject@4 | 0x840327d0 | .text | 12 | ntoskrnl/ob/obref.c |
| _XeRtlAssert@16 | 0x8404d9c0 | .text | 12 | ntoskrnl/xb/rtlassert.c |
| _XeRtlRip@12 | 0x8404dac0 | .text | 12 | ntoskrnl/xb/rtlassert.c |
| _KeClearEvent@4 | 0x8401e368 | .text | 12 | ntoskrnl/ke/eventobj.c |
| _IdePoll@0 | 0x84017f28 | .text | 11 | not established |
| _XeKeGetCurrentThread@0 | 0x8404a52c | .text | 11 | ntoskrnl/xb/xbe.c |
| @XeInterlockedCompareExchange@12 | 0x84049c98 | .text | 11 | not established |
| @XeInterlockedIncrement@4 | 0x84049cc4 | .text | 11 | not established |
| _XcpPKGetKeyLen@4 | 0x84047884 | .text | 10 | ntoskrnl/xb/crypto.c |
| _XeEntryThunk@4.lto_priv.0 | 0x84049900 | .text | 10 | ntoskrnl/xb/xbe.c |
| _XeKeQueryInterruptTime@0 | 0x8404a770 | .text | 10 | not established |
| @XeInterlockedExchange@8 | 0x84049cb0 | .text | 10 | not established |
| _KeEnterCriticalRegion@0 | 0x8401ebf0 | .text | 10 | ntoskrnl/ke/apc.c |
| _HalpAcquireCmosSpinLock@0 | 0x84016504 | .text | 9 | hal/halx86/generic/spinlock.c |
| @XeInterlockedDecrement@4 | 0x84049ca4 | .text | 9 | not established |
| _FscGetCacheSize@0 | 0x84015308 | .text | 9 | ntoskrnl/xb/mm/cache.c |
| @XbHalpIoSetPartitionInformationStub@16 | 0x84046294 | .text | 8 | not established |
| @XbHalpIoWritePartitionTableStub@20 | 0x8404629c | .text | 8 | not established |
| _xHalInitPowerManagement@8 | 0x84051430 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalEndMirroring@4 | 0x8405140c | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalMirrorPhysicalMemory@16 | 0x8405143c | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalQueryBusSlots@16 | 0x84051444 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalSetSystemInformation@12 | 0x84051460 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalQuerySystemInformation@16 | 0x8405144c | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalRegisterBusHandler@32 | 0x84051458 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalAllocateMapRegisters@16 | 0x84051404 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xKdSetupPciDeviceForDebugging@8 | 0x840514b4 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xKdReleasePciDeviceForDebugging@4 | 0x840514ac | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalGetInterruptTranslator@28 | 0x84051418 | .text | 8 | ntoskrnl/fstub/translate.c |
| _VfatAcquireForModWrite@16.lto_priv.0 | 0x8403f518 | .text | 8 | drivers/filesystems/vfatfs/fastio.c |
| _VfatReleaseForModWrite@12.lto_priv.0 | 0x840447c8 | .text | 8 | drivers/filesystems/vfatfs/fastio.c |
| _HaliQuerySystemInformation@16 | 0x84016148 | .text | 8 | hal/halx86/generic/sysinfo.c |
| _HaliSetSystemInformation@12 | 0x84016498 | .text | 8 | hal/halx86/generic/sysinfo.c |
| _HalpNoAdjustResourceList@12 | 0x84017440 | .text | 8 | hal/halx86/legacy/bus/bushndlr.c |
| _HalpNoAssignSlotResources@32 | 0x84017448 | .text | 8 | hal/halx86/legacy/bus/bushndlr.c |
| _HalEnableSecureTrayEject@0 | 0x840158f0 | .text | 8 | not established |
| _HalInitiateShutdown@0 | 0x84015d60 | .text | 8 | not established |
| _HalpReleaseCmosSpinLock@0 | 0x8401772c | .text | 8 | hal/halx86/generic/spinlock.c |
| _IoInvalidDeviceRequest@8 | 0x84019e44 | .text | 8 | ntoskrnl/xb/xbe.c |
| _KeQueryPerformanceFrequency@0 | 0x8401f770 | .text | 8 | not established |
| _xHalVectorToIDTEntry@4 | 0x8405149c | .text | 7 | ntoskrnl/fstub/halstub.c |
| __SEH3$_FilterFunction.6.lto_priv.0 | 0x8404e258 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.0 | 0x8404e194 | .text | 7 | not established |
| __SEH3$_FilterFunction.27 | 0x8404e1d0 | .text | 7 | not established |
| __SEH3$_FilterFunction.34 | 0x8404e208 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.1 | 0x8404e19c | .text | 7 | not established |
| __SEH3$_FilterFunction.13 | 0x8404e118 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.2 | 0x8404e1a4 | .text | 7 | not established |
| __SEH3$_FilterFunction.6.lto_priv.1 | 0x8404e260 | .text | 7 | not established |
| __SEH3$_FilterFunction.5 | 0x8404e228 | .text | 7 | not established |
| __SEH3$_FilterFunction.11 | 0x8404e0fc | .text | 7 | not established |
| __SEH3$_FilterFunction.25 | 0x8404e1c8 | .text | 7 | not established |
| __SEH3$_FilterFunction.31 | 0x8404e200 | .text | 7 | not established |
| __SEH3$_FilterFunction.9 | 0x8404e29c | .text | 7 | not established |
| __SEH3$_FilterFunction.16 | 0x8404e128 | .text | 7 | not established |
| __SEH3$_FilterFunction.23 | 0x8404e1c0 | .text | 7 | not established |
| @XeInterlockedExchangeAdd@8 | 0x84049cbc | .text | 7 | not established |
| __SEH3$_FilterFunction.6 | 0x8404e230 | .text | 7 | not established |
| __SEH3$_FilterFunction.20 | 0x8404e18c | .text | 7 | not established |
| __SEH3$_FilterFunction.27 | 0x8404e1d8 | .text | 7 | not established |
| __SEH3$_FilterFunction.6 | 0x8404e238 | .text | 7 | not established |
| __SEH3$_FilterFunction.13 | 0x8404e120 | .text | 7 | not established |
| _xHalInitPnpDriver@0 | 0x84051428 | .text | 6 | ntoskrnl/fstub/halstub.c |
| _xHalStartMirroring@0 | 0x84051470 | .text | 6 | ntoskrnl/fstub/halstub.c |
| _NxkIdeCompletionDpc | 0x8402e7a4 | .text | 6 | not established |
| _KeGetCurrentIrql@0 | 0x8401ee5c | .text | 6 | hal/halx86/pic/pic.c |
| _AvGetSavedDataAddress@0 | 0x840091b4 | .text | 6 | hal/halx86/xbox/av.c |
| _HalIsResetOrShutdownPending@0 | 0x84015d68 | .text | 6 | not established |
| _IoGetConfigurationInformation@0 | 0x84019b94 | .text | 6 | ntoskrnl/io/iomgr/iorsrce.c |
| _KeQueryTimeIncrement@0 | 0x8401f7a0 | .text | 6 | ntoskrnl/ke/clock.c |
| _KeGetCurrentThread@0 | 0x8401ee64 | .text | 6 | ntoskrnl/ke/thrdobj.c |
| _xKdGetAcpiTablePhase@8 | 0x840514a4 | .text | 5 | ntoskrnl/fstub/halstub.c |
| _MatchAll@16 | 0x840266cc | .text | 5 | ntoskrnl/fstub/halstub.c |
| _XcpCryptService@8 | 0x84046d18 | .text | 5 | ntoskrnl/xb/crypto.c |
| _VfatFastIoCheckIfPossible@32.lto_priv.0 | 0x84042ca0 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoRead@32.lto_priv.0 | 0x84042e14 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoWrite@32.lto_priv.0 | 0x84042e3c | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoLock@36.lto_priv.0 | 0x84042cb4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockSingle@28.lto_priv.0 | 0x84042e34 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockAll@16.lto_priv.0 | 0x84042e24 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockAllByKey@20.lto_priv.0 | 0x84042e2c | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoDeviceControl@36.lto_priv.0 | 0x84042cac | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoQueryNetworkOpenInfo@20.lto_priv.0 | 0x84042d68 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlRead@28.lto_priv.0 | 0x840436f8 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlReadComplete@12.lto_priv.0 | 0x84043700 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatPrepareMdlWrite@28.lto_priv.0 | 0x84044024 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlWriteComplete@16.lto_priv.0 | 0x84043710 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoReadCompressed@40.lto_priv.0 | 0x84042e1c | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoWriteCompressed@40.lto_priv.0 | 0x84042e44 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlReadCompleteCompressed@12.lto_priv.0 | 0x84043708 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlWriteCompleteCompressed@16.lto_priv.0 | 0x84043718 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoQueryOpen@12.lto_priv.0 | 0x84042d70 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _PciIdeXPdoCompletionRoutine@12 | 0x84038898 | .text | 5 | drivers/storage/ide/pciidex/pciidex.c |
| _HalpNoBusData@24 | 0x84017450 | .text | 5 | hal/halx86/legacy/bus/bushndlr.c |
| _MmFlushImageSection@8.constprop.0 | 0x84027014 | .text | 5 | ntoskrnl/xb/mm/fault.c |
| _MmAllocateMappingAddress@8.constprop.0 | 0x84026a6c | .text | 5 | ntoskrnl/xb/mm/pool.c |
| _MmMapLockedPagesWithReservedMapping@16.constprop.0 | 0x840276a0 | .text | 5 | ntoskrnl/mm/ARM3/mdlsup.c |
| _RtlCallVectoredExceptionHandlers@8 | 0x8403bf10 | .text | 5 | ntoskrnl/rtl/libsupp.c |
| _RootPnpDriverEntry@8.lto_priv.0 | 0x8403bc68 | .text | 5 | ntoskrnl/xb/devnode.c |
| @RtlUshortByteSwap@4 | 0x8403dc98 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c |
| @RtlUlongByteSwap@4 | 0x8403d5e4 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c |
| _MmCanFileBeTruncated@8 | 0x84026d30 | .text | 5 | ntoskrnl/xb/mm/fault.c |
| _CcCanIWrite@16 | 0x840099dc | .text | 5 | ntoskrnl/xb/mm/cache.c |
| _IopGetSetSecurityObject@32 | 0x8401c3e4 | .text | 5 | ntoskrnl/io/iomgr/file.c |
| _IoAllocateErrorLogEntry@8 | 0x8401872c | .text | 5 | ntoskrnl/io/iomgr/error.c |
| @HaliReferenceBusHandler@4 | 0x84016150 | .text | 4 | hal/halx86/legacy/bus/bushndlr.c |
| @HaliDereferenceBusHandler@4 | 0x84016140 | .text | 4 | hal/halx86/legacy/bus/bushndlr.c |
| _xHalLocateHiberRanges@4;_IoWriteErrorLogEntry@4 | 0x84051438 | .text | 3 | ntoskrnl/fstub/halstub.c |
| @XbHalpAssignDriveLettersStub@16 | 0x8404626c | .text | 3 | not established |
| _xHalSetWakeEnable@4 | 0x8405146c | .text | 3 | ntoskrnl/fstub/halstub.c |
| @xHalHandlerForBus@8 | 0x84051424 | .text | 3 | ntoskrnl/fstub/halstub.c |
| _xHalSetWakeAlarm@12 | 0x84051468 | .text | 3 | ntoskrnl/fstub/halstub.c |
| _xKdUnmapVirtualAddress@12 | 0x840514bc | .text | 3 | ntoskrnl/fstub/halstub.c |
| _ExGetPreviousMode@0 | 0x84011e2c | .text | 3 | ntoskrnl/ex/sysinfo.c |
| _NxWarmU32 | 0x84074de8 | INIT | 3 | not established |
| _VfatAcquireFileForNtCreateSection@4.lto_priv.0 | 0x8403f4c4 | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _VfatReleaseFileForNtCreateSection@4.lto_priv.0 | 0x840447ac | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoDetachDevice@8.lto_priv.0 | 0x84042ca8 | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _AtaCtrlDowngradeInterfaceSpeed | 0x840042b8 | .text | 3 | drivers/storage/ide/pciidex/fdo.c |
| _PataAllocateSlot | 0x84036294 | .text | 3 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _HalpBiosDisplayReset@0 | 0x840166f8 | .text | 3 | hal/halx86/legacy/nxkrnl-x86bios-stub.c |
| _HaliHaltSystem@0 | 0x84016144 | .text | 3 | hal/halx86/pic/processor.c |
| _HalpHardwareInterrupt0 | 0x84017388 | .text | 3 | not established |
| _HalpHardwareInterrupt1 | 0x8401738c | .text | 3 | not established |
| _HalpHardwareInterrupt2 | 0x840173a8 | .text | 3 | not established |
| _HalpHardwareInterrupt3 | 0x840173ac | .text | 3 | not established |
| _HalpHardwareInterrupt4 | 0x840173b0 | .text | 3 | not established |
| _HalpHardwareInterrupt5 | 0x840173b4 | .text | 3 | not established |
| _HalpHardwareInterrupt6 | 0x840173b8 | .text | 3 | not established |
| _HalpHardwareInterrupt7 | 0x840173bc | .text | 3 | not established |
| _HalpHardwareInterrupt8 | 0x840173c0 | .text | 3 | not established |
| _HalpHardwareInterrupt9 | 0x840173c4 | .text | 3 | not established |
| _HalpHardwareInterrupt10 | 0x84017390 | .text | 3 | not established |
| _HalpHardwareInterrupt11 | 0x84017394 | .text | 3 | not established |
| _HalpHardwareInterrupt12 | 0x84017398 | .text | 3 | not established |
| _HalpHardwareInterrupt13 | 0x8401739c | .text | 3 | not established |
| _HalpHardwareInterrupt14 | 0x840173a0 | .text | 3 | not established |
| _HalpHardwareInterrupt15 | 0x840173a4 | .text | 3 | not established |
| _DiskDriverReinit@12 | 0x8400f058 | .text | 3 | drivers/storage/class/disk/disk.c |
| _BusIfRef@4 | 0x84009868 | .text | 3 | ntoskrnl/xb/devtree.c |
| _BusIfDeref@4 | 0x84009864 | .text | 3 | ntoskrnl/xb/devtree.c |
| _RtlpCheckForActiveDebugger@0 | 0x8403e01c | .text | 3 | ntoskrnl/rtl/libsupp.c |
| _DbgPrint | 0x8400e16c | .text | 3 | sdk/lib/rtl/debug.c |
| _IoMarkIrpMustComplete@4 | 0x84019e78 | .text | 3 | not established |
| _RawUnload@4 | 0x8403b728 | .text | 3 | ntoskrnl/io/iomgr/rawfs.c |
| _KiSuspendRundown@4 | 0x84024ba8 | .text | 3 | ntoskrnl/ke/thrdobj.c |
| _KiSuspendNop@20 | 0x84024ba4 | .text | 3 | ntoskrnl/ke/thrdobj.c |
| _KeSetImportanceDpc@8;_NxMmUnmapIoSpace@8 | 0x84020860 | .text | 3 | ntoskrnl/ke/dpc.c |
| _xHalHaltSystem@0 | 0x84051420 | .text | 2 | ntoskrnl/fstub/halstub.c |
| @HalpTrap0DHandler@4 | 0x84017ae0 | .text | 2 | hal/halx86/legacy/nxkrnl-x86bios-stub.c |
| _xHalEndOfBoot@0 | 0x84051414 | .text | 1 | ntoskrnl/fstub/halstub.c |
| @xHalReferenceHandler@4 | 0x84051454 | .text | 1 | ntoskrnl/fstub/halstub.c |

