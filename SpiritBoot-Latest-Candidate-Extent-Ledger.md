# SpiritBoot: latest analyzed candidate emitted-extent ledger

This is **optional ROM+pool-refill integration**, source tree `ee941fca1df6216d3e4080623b067f90d7c1d409`, on main `f60f8de605cbbdce2f22e4bc3489e1c1487dcb59` with #118/#135 candidate changes. It is not the merged-main ledger. Flash SHA256: `93d445a3c1e7574627b149618f519a74816f5fbf5c906a57488d66f7f5efa71b`.

All **1,440 nonzero compiler input-section extents** are listed. Sizes derive from retained COFF auxiliary section-length records, **never from the distance to the next symbol**. Aliases are grouped; compiler padding/inlining can be part of an extent. Definition labels are candidates carried from the explicitly versioned older source audit, not a newly established latest retention graph. Unidentified definitions remain unknown. Code-size attribution does not prove deletion safety or recoverable pages.

The exact latest text content is 330,352 bytes: the disjoint compiler-extent union is 318,306 bytes and the remainder is 12,046 bytes. Other sections include data/assembly bodies that are not claimed as function extents. Exact partition assertions passed for every section.

| Section | Contents bytes | Compiler-extent union | Remainder |
| --- | --- | --- | --- |
| .text | 330352 | 318306 | 12046 |
| .data | 2056 | 0 | 2056 |
| .rdata | 25896 | 0 | 25896 |
| .bss | 43908 | 0 | 43908 |
| PAGE | 2500 | 0 | 2500 |
| INIT | 89760 | 14899 | 74861 |
| .rsrc | 2760 | 0 | 2760 |

With optional ROM placement, 88 readonly image pages are ROM-backed and 14 image pages are RAM-backed. These are placement savings, not elimination of their services. Conventional main retains 102 RAM image pages. Remaining stack/pool/metadata owners must be addressed separately; deleting already-ROM-backed text does not automatically recover RAM.

## Every emitted extent

| Symbol / aliases | Virtual start | Section | Exact emitted bytes | Owned definition candidate (historical mapping) |
| --- | --- | --- | --- | --- |
| _VfatDispatchRequest.lto_priv.0 | 0x84040890 | .text | 10483 | drivers/filesystems/vfatfs/misc.c |
| _BootVgaInitializationKernelNG | 0x8407237c | INIT | 7177 | not established |
| _AtaDispatchPnp@8 | 0x840048d0 | .text | 5518 | drivers/storage/ide/atapi/pdo.c |
| _PciIdeXDispatchPnp@8 | 0x84037928 | .text | 5081 | drivers/storage/ide/pciidex/pdo.c |
| _AtaPortWorkerThread@4 | 0x84006bd8 | .text | 3764 | drivers/storage/ide/atapi/portstate.c |
| _IopParseDevice@40 | 0x8401c520 | .text | 3281 | ntoskrnl/io/iomgr/file.c |
| _DoQuery | 0x84010144 | .text | 3271 | not established |
| _NtSetInformationFile@20 | 0x8402a9d8 | .text | 2824 | ntoskrnl/io/iomgr/iofunc.c |
| _PspExitThread@4 | 0x8403a448 | .text | 2818 | ntoskrnl/ps/kill.c |
| _VfatWrite | 0x840455e8 | .text | 2816 | drivers/filesystems/vfatfs/rw.c |
| _ObpLookupObjectName@44 | 0x84034644 | .text | 2671 | ntoskrnl/ob/obname.c |
| _ObInsertObject@24 | 0x8403154c | .text | 2538 | ntoskrnl/ob/obhandle.c |
| _TransferPktComplete@12 | 0x8403f0d4 | .text | 2285 | drivers/storage/class/classpnp/xferpkt.c |
| _PartMgrPnp@8 | 0x84035e2c | .text | 2171 | drivers/storage/partmgr/partmgr.c |
| _RawDispatch@8 | 0x8403b1e8 | .text | 2048 | ntoskrnl/io/iomgr/rawfs.c |
| _wstreamout | 0x84051198 | .text | 2040 | not established |
| _ClassDispatchPnp@8 | 0x8400b780 | .text | 2006 | drivers/storage/class/classpnp/class.c |
| _ObCreateObjectType@16.constprop.0 | 0x84030d04 | .text | 2000 | ntoskrnl/ob/oblife.c |
| _PartMgrDeviceControl@8 | 0x840356f4 | .text | 1848 | drivers/storage/partmgr/partmgr.c |
| _VfatMount.lto_priv.0 | 0x84043ca0 | .text | 1761 | drivers/filesystems/vfatfs/fsctl.c |
| _vfatGetFCBForFile | 0x8404fdd0 | .text | 1752 | drivers/filesystems/vfatfs/fcb.c |
| _NtWriteFile@36 | 0x8402bce4 | .text | 1664 | ntoskrnl/io/iomgr/iofunc.c |
| _streamout | 0x8404ecd8 | .text | 1606 | sdk/lib/crt/printf/streamout.c |
| _KeRemoveQueue@12 | 0x8401fb3c | .text | 1592 | ntoskrnl/ke/queue.c |
| _VfatCommonRead | 0x84040270 | .text | 1565 | drivers/filesystems/vfatfs/rw.c |
| _DiskDeviceControl@8 | 0x8400ea88 | .text | 1482 | not established |
| _KeWaitForMultipleObjects@32 | 0x840219ac | .text | 1463 | ntoskrnl/ke/wait.c |
| _ClassInterpretSenseInfo@28.constprop.0 | 0x8400c3b4 | .text | 1452 | drivers/storage/class/classpnp/class.c |
| _Phase1Initialization@4 | 0x84039354 | .text | 1446 | ntoskrnl/ex/init.c |
| _XdvdDispatchDirectoryControl@8 | 0x84048550 | .text | 1431 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _IopDeviceFsIoControl@44 | 0x8401bd5c | .text | 1398 | ntoskrnl/io/iomgr/iofunc.c |
| _PspCreateThread@48.constprop.0 | 0x84039da0 | .text | 1381 | ntoskrnl/ps/thread.c |
| _AtaReqStartRequest | 0x840089b4 | .text | 1356 | not established |
| _XeLoadXbe.isra.0 | 0x8404af5c | .text | 1354 | ntoskrnl/xb/xbe.c |
| _NtQueryInformationFile@20 | 0x8402922c | .text | 1352 | ntoskrnl/io/iomgr/iofunc.c |
| _NtReadFile@36 | 0x8402a1ac | .text | 1290 | ntoskrnl/io/iomgr/iofunc.c |
| _XeNtDuplicateObject@12 | 0x8404ba5c | .text | 1283 | ntoskrnl/xb/xbe.c |
| _XbScatterGather | 0x84046828 | .text | 1281 | not established |
| _KeSetSystemTime@16.constprop.0 | 0x840209b4 | .text | 1247 | ntoskrnl/ke/clock.c |
| _vfatFindDirSpace | 0x8404f8fc | .text | 1235 | drivers/filesystems/vfatfs/dirwr.c |
| _KeWaitForSingleObject@20 | 0x84021f64 | .text | 1203 | ntoskrnl/ke/wait.c |
| _NtQueryDirectoryFile@44 | 0x84028c90 | .text | 1195 | ntoskrnl/io/iomgr/iofunc.c |
| _NxcGetBlock.lto_priv.0 | 0x8402df2c | .text | 1193 | ntoskrnl/xb/mm/cache.c |
| _DiskInitFdo@4 | 0x8400f668 | .text | 1135 | not established |
| _ClassReadDriveCapacity@4 | 0x8400cb24 | .text | 1126 | drivers/storage/class/classpnp/class.c |
| _VfatSetAllocationSizeInformation | 0x84044e94 | .text | 1118 | drivers/filesystems/vfatfs/finfo.c |
| _ClassSendSrbSynchronous@20 | 0x8400d488 | .text | 1114 | drivers/storage/class/classpnp/class.c |
| _XdvdResolvePath | 0x840497b0 | .text | 1101 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KeBugCheckWithTf@24 | 0x8401dec4 | .text | 1100 | ntoskrnl/ke/bug.c |
| _AtaPortSelectTimings | 0x8400666c | .text | 1030 | drivers/storage/ide/atapi/dev_timings.c |
| _ObpLookupEntryDirectory@20 | 0x84034240 | .text | 1028 | ntoskrnl/ob/obdir.c |
| _NxVmAllocateVirtualMemory@20 | 0x8402d850 | .text | 1015 | ntoskrnl/xb/mm/vm.c |
| _AmdSetTransferMode | 0x8400399c | .text | 1013 | drivers/storage/ide/pciidex/chipset/amd.c |
| _XeNtQueryDirectoryObject@24 | 0x8404c634 | .text | 1013 | ntoskrnl/xb/xbe.c |
| _IoCreateDriver@8 | 0x84074674 | INIT | 992 | ntoskrnl/io/iomgr/driver.c |
| _ExCreateHandle@8 | 0x84011768 | .text | 988 | ntoskrnl/ex/handle.c |
| _KiTimerExpiration@16 | 0x84024f40 | .text | 984 | ntoskrnl/ke/dpc.c |
| _ObpCreateHandle@40 | 0x840332f4 | .text | 980 | ntoskrnl/ob/obhandle.c |
| _NxRomCount.constprop.0 | 0x8402d478 | .text | 978 | not established |
| _ObOpenObjectByName@28.constprop.0 | 0x84031f4c | .text | 975 | ntoskrnl/ob/obhandle.c |
| _DiskSetCacheInformation@8 | 0x8400fc8c | .text | 955 | not established |
| _DiskFdoProcessError@16 | 0x8400f058 | .text | 934 | not established |
| _XcpPKDecPrivate@12 | 0x84047904 | .text | 930 | ntoskrnl/xb/crypto.c |
| @IofCompleteRequest@8 | 0x8401a7fc | .text | 924 | ntoskrnl/io/iomgr/irp.c |
| _KeDelayExecutionThread@12 | 0x8401e784 | .text | 919 | ntoskrnl/ke/wait.c |
| _FsRtlIsNameInExpression@16.constprop.0 | 0x84014d64 | .text | 881 | ntoskrnl/fsrtl/name.c |
| _ObpDeleteNameCheck@4 | 0x84033850 | .text | 870 | ntoskrnl/ob/obname.c |
| _NtQueryVolumeInformationFile@20 | 0x84029cc0 | .text | 867 | ntoskrnl/io/iomgr/iofunc.c |
| _DiskAddDevice@8 | 0x8400e70c | .text | 850 | not established |
| _ObpParseSymbolicLink@40 | 0x840350b4 | .text | 836 | ntoskrnl/ob/oblink.c |
| _NxkPageSupplyTakeRunRelocate | 0x8402f710 | .text | 835 | ntoskrnl/xb/mm/pagesupply.c |
| _XdvdDispatchRead@8 | 0x84049080 | .text | 835 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _VfatCheckForDismount | 0x8403fc84 | .text | 835 | drivers/filesystems/vfatfs/misc.c |
| _CcZeroData@16.constprop.0 | 0x8400a678 | .text | 832 | ntoskrnl/xb/mm/cache.c |
| _PciPnpControl@8 | 0x84038d0c | .text | 819 | not established |
| _ReadVolumeLabel.lto_priv.0 | 0x8403bccc | .text | 818 | drivers/filesystems/vfatfs/fsctl.c |
| _ObQueryNameString@16 | 0x8403231c | .text | 800 | ntoskrnl/ob/obname.c |
| _NtSetTimer@28 | 0x8402b710 | .text | 799 | ntoskrnl/ex/timer.c |
| _HaliRegisterBusHandler@32 | 0x840161c4 | .text | 798 | hal/halx86/legacy/bus/bushndlr.c |
| _ObpIncrementHandleCount@24 | 0x84033e20 | .text | 769 | ntoskrnl/ob/obhandle.c |
| _IopCreateFile@64 | 0x8401b644 | .text | 763 | ntoskrnl/io/iomgr/file.c |
| _VidBitBlt@12 | 0x840754c0 | INIT | 752 | drivers/base/bootvid/common.c |
| _PataStartIo | 0x8403718c | .text | 749 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _KiDispatchInterrupt@0 | 0x84023224 | .text | 747 | ntoskrnl/ke/i386/thrdini.c |
| _XcpModExp@20 | 0x84047618 | .text | 745 | ntoskrnl/xb/crypto.c |
| _IopCreateDevice@32 | 0x8401b360 | .text | 740 | not established |
| _ClassCreateDeviceObject@20.constprop.0 | 0x8400b264 | .text | 737 | drivers/storage/class/classpnp/class.c |
| _HalpGetDmaAdapter@12 | 0x84016d2c | .text | 736 | hal/halx86/generic/dma.c |
| _ClassReadWrite@8 | 0x8400cf8c | .text | 732 | drivers/storage/class/classpnp/class.c |
| _IopCompleteRequest@20 | 0x8401b084 | .text | 732 | ntoskrnl/io/iomgr/irp.c |
| @KeUpdateSystemTime@12 | 0x84021604 | .text | 732 | ntoskrnl/ke/time.c |
| _IoReadPartitionTableEx@8.constprop.0 | 0x84019f68 | .text | 721 | ntoskrnl/fstub/fstubex.c |
| _ServiceTransferRequest | 0x8403e77c | .text | 709 | not established |
| _RawMountVolume@4 | 0x8403b9e8 | .text | 706 | ntoskrnl/io/iomgr/rawfs.c |
| _ClassCreateClose@8 | 0x8400afa8 | .text | 697 | not established |
| _KeTrapFrameToContext@12.constprop.0 | 0x84021330 | .text | 691 | ntoskrnl/ke/i386/exp.c |
| _VfatRead | 0x840447cc | .text | 687 | drivers/filesystems/vfatfs/rw.c |
| _AtaReqCompleteRequest.lto_priv.0 | 0x84007b48 | .text | 683 | drivers/storage/ide/atapi/scsi.c |
| _PataProcessRequest | 0x84036c50 | .text | 680 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _VfatHasFileSystem.lto_priv.0 | 0x840437f0 | .text | 672 | drivers/filesystems/vfatfs/fsctl.c |
| _XdvdDispatchFileSystemControl@8 | 0x84048ae8 | .text | 658 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KeInitThread@36 | 0x8401eeb8 | .text | 655 | ntoskrnl/ke/thrdobj.c |
| _XeObCreateObject@16 | 0x8404d2b0 | .text | 654 | ntoskrnl/xb/obcreate.c |
| _PciIdeXAddDevice@8 | 0x8403769c | .text | 652 | drivers/storage/ide/pciidex/pciidex.c |
| _NxcPinCommon.lto_priv.0 | 0x8402e5e0 | .text | 643 | ntoskrnl/xb/mm/cache.c |
| _InitializeTransferPackets | 0x84018280 | .text | 634 | not established |
| _PdoDispatchPnp@8 | 0x840390c0 | .text | 634 | ntoskrnl/xb/devtree.c |
| _MmLockUnlockBufferPages@12 | 0x840271b8 | .text | 632 | ntoskrnl/xb/mm/api.c |
| _XdvdDispatchCreate@8.lto_priv.0 | 0x8404828c | .text | 625 | not established |
| @KiDeferredReadyThread@4 | 0x84022ae8 | .text | 624 | ntoskrnl/ke/thrdschd.c |
| _KeContextToTrapFrame@20.constprop.0 | 0x8401e51c | .text | 616 | ntoskrnl/ke/i386/exp.c |
| _CcUninitializeCacheMap@12.constprop.0 | 0x8400a33c | .text | 614 | ntoskrnl/xb/mm/cache.c |
| _WalkFatChain | 0x840463a4 | .text | 610 | drivers/filesystems/vfatfs/fat.c |
| _FATXAddEntry.lto_priv.0 | 0x84014340 | .text | 602 | not established |
| _vfatRenameEntry | 0x84050d78 | .text | 585 | drivers/filesystems/vfatfs/dirwr.c |
| _XeHalReturnToFirmware@4 | 0x84049fd4 | .text | 582 | ntoskrnl/xb/xbe.c |
| _FATXGetNextDirEntry | 0x840146fc | .text | 578 | drivers/filesystems/vfatfs/direntry.c |
| _ClassInitialize@12.part.0 | 0x8400c11c | .text | 570 | drivers/storage/class/classpnp/class.c |
| _HalGetScatterGatherList@32 | 0x84015b70 | .text | 570 | hal/halx86/generic/dma.c |
| _ExAcquireResourceSharedLite@8 | 0x84011278 | .text | 569 | ntoskrnl/ex/resource.c |
| _IoBuildDeviceIoControlRequest@36 | 0x84018c64 | .text | 567 | ntoskrnl/io/iomgr/irp.c |
| _NewTransferPacket | 0x84027c90 | .text | 565 | not established |
| _RtlUnwind@16 | 0x8403de9c | .text | 563 | sdk/lib/rtl/i386/except.c |
| _CcInitializeCacheMap@20 | 0x84009f24 | .text | 561 | ntoskrnl/xb/mm/cache.c |
| _XeObInsertObject@16 | 0x8404d540 | .text | 560 | ntoskrnl/xb/obcreate.c |
| @KiInsertQueueApc@8 | 0x84023cc8 | .text | 558 | ntoskrnl/ke/apc.c |
| _XeNtFreeVirtualMemory@12 | 0x8404bf60 | .text | 556 | ntoskrnl/xb/xbe.c |
| _CcCopyWrite@20 | 0x84009bf4 | .text | 553 | ntoskrnl/xb/mm/cache.c |
| _XeTranslateOa | 0x8404e234 | .text | 552 | ntoskrnl/xb/xbe.c |
| _KiDeliverApc@12.constprop.0 | 0x84022d58 | .text | 548 | ntoskrnl/ke/apc.c |
| _AtaReqSendRequest | 0x84008490 | .text | 544 | drivers/storage/ide/atapi/scsi.c |
| _VfatQueryVolumeInformation.part.0 | 0x840445ac | .text | 541 | drivers/filesystems/vfatfs/volume.c |
| _NxPoolPagesAlloc | 0x8402d0c4 | .text | 540 | ntoskrnl/xb/mm/poolpages.c |
| _HalpGrowMapBufferWorker@4 | 0x840171b8 | .text | 538 | hal/halx86/generic/dma.c |
| _ObpAllocateObject@24 | 0x84032c48 | .text | 538 | ntoskrnl/ob/oblife.c |
| _AttachAndStart.lto_priv.0 | 0x8407203c | INIT | 538 | ntoskrnl/xb/devtree.c |
| _MmProbeAndLockPages@12 | 0x840276f4 | .text | 538 | ntoskrnl/mm/ARM3/mdlsup.c |
| _NtCreateSymbolicLinkObject@16 | 0x840284c4 | .text | 535 | ntoskrnl/ob/oblink.c |
| _IopDeleteFile@4 | 0x8401ba6c | .text | 533 | ntoskrnl/io/iomgr/file.c |
| _XeNtSetInformationFile@20 | 0x8404cfc4 | .text | 532 | ntoskrnl/xb/xbe.c |
| _MmAllocateSystemMemory@8 | 0x84026ac0 | .text | 530 | ntoskrnl/xb/mm/api.c |
| _CcCopyRead@24 | 0x840099e0 | .text | 529 | ntoskrnl/xb/mm/cache.c |
| _IoBuildAsynchronousFsdRequest@24 | 0x84018a5c | .text | 519 | ntoskrnl/io/iomgr/irp.c |
| _ObReferenceObjectByHandle@24 | 0x8403263c | .text | 508 | ntoskrnl/ob/obref.c |
| @KiNpxHandler@12 | 0x84024194 | .text | 507 | ntoskrnl/ke/i386/traphdlr.c |
| _NtFlushBuffersFile@8 | 0x8402885c | .text | 501 | ntoskrnl/io/iomgr/iofunc.c |
| _VfatCleanupFile | 0x8403ffc8 | .text | 499 | not established |
| _SetupReadWriteTransferPacket | 0x8403eb7c | .text | 495 | not established |
| _IoConnectInterrupt@44.constprop.0 | 0x840191a8 | .text | 489 | ntoskrnl/io/iomgr/irq.c |
| @KiSetPriorityThread@8 | 0x84024920 | .text | 487 | ntoskrnl/ke/thrdschd.c |
| _AtaDispatchScsi@8 | 0x84005e60 | .text | 479 | drivers/storage/ide/atapi/scsi.c |
| _NxkSignalAndWaitForSingleObjectMode@20 | 0x8402fdd4 | .text | 478 | ntoskrnl/ob/obwait.c |
| _PataResetChannel | 0x84036f04 | .text | 477 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _FAT32FindAndMarkAvailableCluster | 0x84013efc | .text | 474 | drivers/filesystems/vfatfs/fat.c |
| _ObpDeleteObject@8 | 0x84033bb8 | .text | 474 | ntoskrnl/ob/oblife.c |
| _IopQueryDeviceInformation@24 | 0x8401d3bc | .text | 464 | ntoskrnl/io/iomgr/iofunc.c |
| _ObReferenceObjectByName@32.constprop.0 | 0x84032838 | .text | 462 | ntoskrnl/ob/obref.c |
| _RetryTransferPacket | 0x8403c038 | .text | 461 | not established |
| _InbvDisplayString@4 | 0x84018044 | .text | 460 | ntoskrnl/inbv/inbv.c |
| _FscSetCacheSize@4 | 0x84015438 | .text | 459 | ntoskrnl/xb/mm/cache.c |
| _NxcPagingIo | 0x8402e414 | .text | 458 | ntoskrnl/xb/mm/cache.c |
| _IopCloseFile@20.part.0 | 0x8401aeb8 | .text | 458 | ntoskrnl/io/iomgr/file.c |
| _XdvdDispatchQueryInformation@8 | 0x84048d7c | .text | 457 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _vfatNewFCB | 0x840508c0 | .text | 452 | drivers/filesystems/vfatfs/fcb.c |
| _NxvCommitRange | 0x8403073c | .text | 452 | ntoskrnl/xb/mm/vm.c |
| _ClassDeviceControl@8 | 0x8400b548 | .text | 451 | drivers/storage/class/classpnp/class.c |
| _FdoEnumerateDevices.isra.0 | 0x84014a74 | .text | 450 | drivers/bus/pci/fdo.c |
| _ExAllocatePoolWithTag@12 | 0x840115a4 | .text | 450 | ntoskrnl/xb/mm/pool.c |
| _ClassModeSense@16.constprop.0 | 0x8400c960 | .text | 449 | drivers/storage/class/classpnp/class.c |
| _XeNtQueryVirtualMemory@8 | 0x8404cce0 | .text | 448 | ntoskrnl/xb/xbe.c |
| _FAT16FindAndMarkAvailableCluster | 0x840139b4 | .text | 448 | drivers/filesystems/vfatfs/fat.c |
| _ObCreateObject@36.constprop.0 | 0x84030b44 | .text | 447 | ntoskrnl/ob/oblife.c |
| _XcpKeyTable@12 | 0x8404745c | .text | 444 | ntoskrnl/xb/crypto.c |
| _ExpWorkerThreadEntryPoint@4 | 0x840136a8 | .text | 443 | ntoskrnl/ex/work.c |
| _NtCancelTimer@8 | 0x84027ef8 | .text | 442 | ntoskrnl/ex/timer.c |
| _TranslateResourceList.lto_priv.0 | 0x84075308 | INIT | 440 | ntoskrnl/xb/devtree.c |
| _XcpVerifyPKCS1Signature@12 | 0x84047fec | .text | 432 | ntoskrnl/xb/crypto.c |
| _NxMmFreeContiguousMemory@4 | 0x8402ca50 | .text | 429 | ntoskrnl/xb/mm/contig.c |
| _NtSetSystemTime@8 | 0x8402b564 | .text | 427 | ntoskrnl/ex/time.c |
| _IoFreeMapRegisters@12 | 0x84019950 | .text | 426 | hal/halx86/generic/dma.c |
| _A_SHAUpdate@12 | 0x840037f8 | .text | 417 | sdk/lib/cryptlib/sha1.c |
| _DiskGetCacheInformation@8 | 0x8400f400 | .text | 417 | not established |
| _AtaReqSetFixedAtaSenseData | 0x840086b0 | .text | 416 | drivers/storage/ide/atapi/satl.c |
| _CdromAddDevice@8 | 0x8400a9b8 | .text | 415 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _EnsureChildDevNode.lto_priv.0 | 0x84073fe8 | INIT | 413 | ntoskrnl/xb/devtree.c |
| _NxcFlushBlock | 0x8402dc48 | .text | 413 | ntoskrnl/xb/mm/cache.c |
| _vfatFCBInitializeCacheFromVolume | 0x8404f73c | .text | 413 | drivers/filesystems/vfatfs/dirwr.c |
| _RtlTimeFieldsToTime@8 | 0x8403d870 | .text | 411 | sdk/lib/rtl/time.c |
| _XeThreadTrampoline@4.lto_priv.0 | 0x8404e098 | .text | 410 | ntoskrnl/xb/xbe.c |
| _NxDrainShutdownNotifications | 0x8402c4fc | .text | 409 | not established |
| @ExReleaseResourceLite@4 | 0x840124ec | .text | 408 | ntoskrnl/ex/resource.c |
| _NtYieldExecution@0 | 0x8402c364 | .text | 408 | ntoskrnl/ke/thrdschd.c |
| _MmCreateKernelStackEx@12 | 0x84026de8 | .text | 407 | ntoskrnl/mm/ARM3/procsup.c |
| _VfatFlushVolume | 0x84043444 | .text | 406 | drivers/filesystems/vfatfs/flush.c |
| _EnqueueFreeTransferPacket | 0x84010edc | .text | 406 | not established |
| _NxMmAllocateContiguousMemoryEx@20 | 0x8402c724 | .text | 404 | ntoskrnl/xb/mm/contig.c |
| @KiTrap07Handler@4 | 0x8402591c | .text | 400 | ntoskrnl/ke/i386/traphdlr.c |
| _KiInsertQueue@12 | 0x84023b3c | .text | 394 | ntoskrnl/ke/queue.c |
| @KiTrap13Handler@4 | 0x840261dc | .text | 392 | ntoskrnl/ke/i386/traphdlr.c |
| _ObpCloseHandle@8 | 0x8403307c | .text | 388 | ntoskrnl/ob/obhandle.c |
| _XeNtProtectVirtualMemory@16 | 0x8404c318 | .text | 387 | ntoskrnl/xb/xbe.c |
| _ExQueryNonVolatileSetting@20 | 0x840120c0 | .text | 384 | ntoskrnl/xb/eeprom.c |
| _AtaCalculateTimings.constprop.0 | 0x84004028 | .text | 384 | drivers/storage/ide/pciidex/chipset/pata_generic.c |
| _VfatShutdown@8 | 0x840452f4 | .text | 384 | drivers/filesystems/vfatfs/shutdown.c |
| _RtlWalkFrameChain@12 | 0x8403e294 | .text | 383 | ntoskrnl/rtl/libsupp.c |
| _IoCheckShareAccess@20 | 0x84019028 | .text | 383 | ntoskrnl/io/iomgr/file.c |
| _SubmitTransferPacket | 0x8403ee34 | .text | 382 | not established |
| _RtlpCallHandler | 0x8403e43c | .text | 382 | sdk/lib/rtl/i386/except.c |
| _vfatOpenRootFCB | 0x84050a84 | .text | 377 | drivers/filesystems/vfatfs/fcb.c |
| _RtlFindClearBitsAndSet@12.constprop.0 | 0x8403cd6c | .text | 375 | sdk/lib/rtl/bitmap.c |
| _RtlTimeToTimeFields@8 | 0x8403da0c | .text | 375 | sdk/lib/rtl/time.c |
| _AvSendTVEncoderOption@16 | 0x840091b8 | .text | 374 | hal/halx86/xbox/av.c |
| _XcpHMAC@28 | 0x840472e4 | .text | 373 | ntoskrnl/xb/crypto.c |
| _ExCreateHandleTable@4.constprop.0 | 0x84074188 | INIT | 373 | ntoskrnl/ex/handle.c |
| _NtQuerySymbolicLinkObject@12 | 0x84029a48 | .text | 372 | ntoskrnl/ob/oblink.c |
| @KiSwapContextExit@8 | 0x84024c88 | .text | 371 | ntoskrnl/ke/i386/thrdini.c |
| _NxkEepromOpen.lto_priv.0 | 0x8402e9c0 | .text | 369 | ntoskrnl/xb/eeprom.c |
| _FAT32CountAvailableClusters | 0x84013d88 | .text | 369 | drivers/filesystems/vfatfs/fat.c |
| _VfatReadDiskPartial | 0x84044b38 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c |
| _VfatWriteDiskPartial | 0x840460e8 | .text | 368 | drivers/filesystems/vfatfs/blockdev.c |
| _MmMapIoSpace@16.constprop.0 | 0x84027468 | .text | 367 | ntoskrnl/mm/ARM3/iosup.c |
| _KeSetTimerEx@20 | 0x84020ec8 | .text | 367 | ntoskrnl/ke/timerobj.c |
| _ClasspRetryRequestDpc@16 | 0x8400dcdc | .text | 366 | drivers/storage/class/classpnp/class.c |
| _vfatInitFCBFromDirEntry | 0x84050570 | .text | 365 | drivers/filesystems/vfatfs/fcb.c |
| _AtaReqDispatchRequest | 0x840080e8 | .text | 361 | drivers/storage/ide/atapi/scsi.c |
| _MiReserveAlignedSystemPtes@12.constprop.0 | 0x84026910 | .text | 358 | ntoskrnl/mm/ARM3/syspte.c |
| _XdvdMatchName | 0x8404957c | .text | 355 | drivers/filesystems/xdvdfs/xdvdfs.c |
| @KiTrap0DHandler@4 | 0x84025d78 | .text | 353 | ntoskrnl/ke/i386/traphdlr.c |
| _XcpPKEncPublic@12 | 0x84047ca8 | .text | 352 | ntoskrnl/xb/crypto.c |
| _InterpretCapacityData | 0x840184fc | .text | 352 | not established |
| _FATXDelEntry.lto_priv.0 | 0x8401459c | .text | 352 | not established |
| _NxkWaitForMultipleObjectsMode@24.part.0 | 0x8402ffb4 | .text | 350 | ntoskrnl/ob/obwait.c |
| _HalpInitPhase1 | 0x8407449c | INIT | 348 | hal/halx86/xbox/halinit.c |
| _AtaDispatchDeviceControl@8 | 0x84004774 | .text | 347 | drivers/storage/ide/atapi/ioctl.c |
| _KeConnectInterrupt@4 | 0x8401e3c0 | .text | 346 | ntoskrnl/ke/i386/irqobj.c |
| _NxkMmEnsureXboxWindows | 0x8402f064 | .text | 345 | ntoskrnl/xb/mm/init.c |
| _NxPhyInitialize@8 | 0x8402cf6c | .text | 343 | hal/halx86/xbox/phy.c |
| _PsSuspendThread@8 | 0x84039c0c | .text | 343 | ntoskrnl/ps/state.c |
| _ApplyPalette.lto_priv.0 | 0x84003d94 | .text | 340 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _VfatOpenFile | 0x84044450 | .text | 340 | not established |
| _XeKeInsertQueueApc@16 | 0x8404aba0 | .text | 339 | ntoskrnl/xb/xbe.c |
| _CdromDeviceControl@8 | 0x8400ab58 | .text | 336 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _FAT16CountAvailableClusters | 0x84013864 | .text | 335 | drivers/filesystems/vfatfs/fat.c |
| _ObpDecrementHandleCount@16 | 0x840336c8 | .text | 331 | ntoskrnl/ob/obhandle.c |
| _RtlUnicodeStringToInteger@12 | 0x8403dc5c | .text | 329 | not established |
| _IoFreeAdapterChannel@4 | 0x84019774 | .text | 329 | hal/halx86/generic/dma.c |
| _KiDispatchException@20.constprop.0 | 0x84023060 | .text | 329 | ntoskrnl/ke/i386/exp.c |
| _NxpContigTakeSlot.lto_priv.0 | 0x84030150 | .text | 328 | ntoskrnl/xb/mm/contig.c |
| _DesBlock | 0x8400e2ec | .text | 326 | ntoskrnl/xb/crypto.c |
| _CcSetFileSizes@8 | 0x8400a1f4 | .text | 326 | ntoskrnl/xb/mm/cache.c |
| _IopPerformSynchronousRequest@28.constprop.0 | 0x8401d274 | .text | 325 | ntoskrnl/io/iomgr/iofunc.c |
| _KeGetBugMessageText@8 | 0x8401ed60 | .text | 325 | ntoskrnl/ke/bug.c |
| _AtaDeviceAnalyzeDmaError.isra.0 | 0x8400434c | .text | 324 | drivers/storage/ide/atapi/dev_error.c |
| _XeLoadSection@4 | 0x8404ae18 | .text | 324 | not established |
| _NxcFlushMap.lto_priv.0 | 0x8402dde8 | .text | 323 | ntoskrnl/xb/mm/cache.c |
| _VfatUpdateEntry | 0x840454a4 | .text | 321 | drivers/filesystems/vfatfs/dirwr.c |
| @ExpWaitForResource@8 | 0x84013568 | .text | 319 | ntoskrnl/ex/resource.c |
| _PspDeleteThread@4 | 0x8403a308 | .text | 319 | ntoskrnl/ps/kill.c |
| _AtaAddChannel@8 | 0x84003ee8 | .text | 318 | drivers/storage/ide/atapi/atapi.c |
| _HalpScatterGatherAdapterControl@16 | 0x84017780 | .text | 316 | hal/halx86/generic/dma.c |
| _ClasspReleaseQueue | 0x8400dba0 | .text | 315 | drivers/storage/class/classpnp/class.c |
| _RtlDispatchException@8 | 0x8403c958 | .text | 315 | sdk/lib/rtl/i386/except.c |
| _FAT32GetNextCluster | 0x840140d8 | .text | 312 | drivers/filesystems/vfatfs/fat.c |
| _XdvdDispatchQueryVolumeInformation@8 | 0x84048f48 | .text | 312 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _KiTrap02Handler | 0x8402549c | .text | 309 | ntoskrnl/ke/i386/traphdlr.c |
| _KeSetBasePriorityThread@8 | 0x84020584 | .text | 309 | ntoskrnl/ke/thrdobj.c |
| _BusSetData@20 | 0x84009868 | .text | 308 | ntoskrnl/xb/devtree.c |
| _FATXIsDirectoryEmpty | 0x84014940 | .text | 308 | drivers/filesystems/vfatfs/direntry.c |
| _IoCreateStreamFileObject@8.constprop.0 | 0x84019454 | .text | 307 | ntoskrnl/io/iomgr/file.c |
| _vfatUpdateFCB | 0x84051014 | .text | 306 | drivers/filesystems/vfatfs/fcb.c |
| _HalpSetPCIData@24 | 0x840178bc | .text | 305 | hal/halx86/legacy/bus/pcibus.c |
| _XeNtQueryDirectoryFile@40 | 0x8404c500 | .text | 305 | ntoskrnl/xb/xbe.c |
| _BnMontMul | 0x84009434 | .text | 303 | ntoskrnl/xb/crypto.c |
| _FAT32WriteCluster | 0x84014210 | .text | 303 | drivers/filesystems/vfatfs/fat.c |
| _VfatRenameChildFCB.lto_priv.0 | 0x84044d64 | .text | 303 | drivers/filesystems/vfatfs/finfo.c |
| _ClassGetDescriptor@12 | 0x8400bfbc | .text | 302 | drivers/storage/class/classpnp/class.c |
| _XePsCreateSystemThreadEx@40 | 0x8404dd60 | .text | 302 | ntoskrnl/xb/xbe.c |
| _NtRemoveIoCompletion@20 | 0x8402a784 | .text | 302 | ntoskrnl/io/iomgr/iocomp.c |
| _ObpCaptureObjectName@16 | 0x84032efc | .text | 301 | ntoskrnl/ob/oblife.c |
| _MiReleaseSystemPtes@12.constprop.0 | 0x840267e4 | .text | 299 | ntoskrnl/mm/ARM3/syspte.c |
| _NxkMmRestoreInitPages | 0x8402f2e4 | .text | 295 | not established |
| _NxkRefurbSector | 0x8402fb54 | .text | 295 | ntoskrnl/xb/refurb.c |
| _HalpGetPCIData@24 | 0x8401700c | .text | 294 | hal/halx86/legacy/bus/pcibus.c |
| _IoAllocateMdl@20.constprop.0 | 0x8401889c | .text | 293 | ntoskrnl/io/iomgr/iomdl.c |
| @ObfDereferenceDeviceMap@4 | 0x84032ac4 | .text | 292 | ntoskrnl/ob/devicemap.c |
| _KeDisconnectInterrupt@4 | 0x8401eb1c | .text | 288 | ntoskrnl/ke/i386/irqobj.c |
| @KiTrap0EHandler@4 | 0x84025edc | .text | 287 | ntoskrnl/ke/i386/traphdlr.c |
| _XdvdEnumerateTable | 0x8404945c | .text | 287 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _NtCreateTimer@16 | 0x840286dc | .text | 285 | ntoskrnl/ex/timer.c |
| _MmUnlockPages@4 | 0x84027ab0 | .text | 284 | ntoskrnl/mm/ARM3/mdlsup.c |
| _XeObReferenceObjectByName@20 | 0x8404d9fc | .text | 283 | ntoskrnl/xb/xbe.c |
| _IoAllocateIrp@8 | 0x84018780 | .text | 282 | ntoskrnl/io/iomgr/irp.c |
| @KiExitDispatcher@4 | 0x840237d0 | .text | 282 | ntoskrnl/ke/wait.c |
| _ExAcquireResourceExclusiveLite@8 | 0x84011160 | .text | 280 | ntoskrnl/ex/resource.c |
| _VfatLockOrUnlockVolume.lto_priv.0 | 0x84043a90 | .text | 280 | drivers/filesystems/vfatfs/fsctl.c |
| @HalpClockInterruptHandler@4 | 0x84016748 | .text | 280 | hal/halx86/generic/timer.c |
| @KiRaiseSecurityCheckFailureHandler@4 | 0x840244bc | .text | 278 | ntoskrnl/ke/i386/traphdlr.c |
| _XeObOpenObjectByPointer@12 | 0x8404d828 | .text | 278 | ntoskrnl/xb/xbe.c |
| _ExSaveNonVolatileSetting@16 | 0x840126b8 | .text | 277 | ntoskrnl/xb/eeprom.c |
| _NxMmSetAddressProtect@12 | 0x8402ce1c | .text | 276 | ntoskrnl/xb/mm/iospace.c |
| _MmMapLockedPagesSpecifyCache@24.constprop.0 | 0x840275d8 | .text | 276 | not established |
| @KiRetireDpcList@4 | 0x84024608 | .text | 275 | ntoskrnl/ke/dpc.c |
| _RtlExtendedMagicDivide@20 | 0x8403cc58 | .text | 274 | sdk/lib/rtl/largeint.c |
| @KiInsertTreeTimer@12 | 0x84023f88 | .text | 272 | ntoskrnl/ke/timerobj.c |
| _AtaDeviceSetAddressingMode | 0x84004668 | .text | 267 | drivers/storage/ide/atapi/enum.c |
| _FAT16GetNextCluster | 0x84013b74 | .text | 266 | drivers/filesystems/vfatfs/fat.c |
| _IopShutdownBaseFileSystems@4 | 0x8401d58c | .text | 266 | ntoskrnl/io/iomgr/volume.c |
| _RawCheckForDismount@8 | 0x8403b09c | .text | 263 | ntoskrnl/io/iomgr/rawfs.c |
| _KeReleaseMutant@16 | 0x8401f84c | .text | 263 | ntoskrnl/ke/mutex.c |
| _FAT16WriteCluster | 0x84013c80 | .text | 262 | drivers/filesystems/vfatfs/fat.c |
| @KiEoiHelper@4 | 0x840236c8 | .text | 261 | ntoskrnl/ke/i386/traphdlr.c |
| _AtaReqDeviceQueueDispatchNextRequest | 0x84007fbc | .text | 261 | drivers/storage/ide/atapi/scsi.c |
| _NtCreateEvent@20 | 0x840282dc | .text | 260 | ntoskrnl/ex/event.c |
| _ClassSendDeviceIoControlSynchronous@28 | 0x8400d310 | .text | 260 | drivers/storage/class/classpnp/class.c |
| _NtQueryTimer@20 | 0x84029bbc | .text | 258 | ntoskrnl/ex/timer.c |
| @HalpApcInterruptHandler@4 | 0x84016640 | .text | 258 | hal/halx86/pic/pic.c |
| _NxMmPersistContiguousMemory@12 | 0x8402ccb8 | .text | 257 | ntoskrnl/xb/mm/contig.c |
| _SendQueryBusRelations.lto_priv.0 | 0x8407510c | INIT | 257 | ntoskrnl/xb/devtree.c |
| _IoSetShareAccess@16 | 0x8401a44c | .text | 257 | ntoskrnl/io/iomgr/file.c |
| _IoRegisterFileSystem@4 | 0x84074ab0 | INIT | 257 | ntoskrnl/io/iomgr/volume.c |
| @KiTrap06Handler@4 | 0x8402581c | .text | 254 | ntoskrnl/ke/i386/traphdlr.c |
| _NxkPageSupplyTakeZero@4.constprop.0 | 0x8402fa54 | .text | 253 | ntoskrnl/xb/mm/pagesupply.c |
| _NxkIdeUnbindChannel | 0x8402ee50 | .text | 252 | not established |
| _XcpBlockCryptCBC@28 | 0x840471a0 | .text | 251 | ntoskrnl/xb/crypto.c |
| _DiskStartFdo@4 | 0x84010048 | .text | 251 | not established |
| _NtQueryMutant@20 | 0x8402985c | .text | 250 | ntoskrnl/ex/mutant.c |
| _KeSaveFloatingPointState@4 | 0x84020488 | .text | 249 | not established |
| _XeNtQueryFullAttributesFile@8 | 0x8404ca60 | .text | 249 | ntoskrnl/xb/xbe.c |
| _ExpExpandResourceOwnerTable@8 | 0x840131d4 | .text | 248 | ntoskrnl/ex/resource.c |
| _DesLoadTable | 0x8400e4cc | .text | 248 | ntoskrnl/xb/crypto.c |
| _A_SHAFinal@8 | 0x84003700 | .text | 248 | sdk/lib/cryptlib/sha1.c |
| _HalpXboxSmBusTransfer.lto_priv.0 | 0x84017cd4 | .text | 247 | hal/halx86/xbox/smbus.c |
| _ClassSetMediaChangeState@12.constprop.0 | 0x8400d8e4 | .text | 247 | drivers/storage/class/classpnp/autorun.c |
| _SendStart.lto_priv.0 | 0x84075210 | INIT | 247 | ntoskrnl/xb/devtree.c |
| _DiskReadWriteVerification@8 | 0x8400fb94 | .text | 246 | not established |
| _KiDumpParameterImages@16.constprop.0 | 0x840235d0 | .text | 245 | ntoskrnl/ke/bug.c |
| _NtQueueApcThread@20 | 0x8402a024 | .text | 244 | ntoskrnl/ps/state.c |
| _ObpCloseHandleTableEntry@20 | 0x84033200 | .text | 244 | ntoskrnl/ob/obhandle.c |
| _vfatPrepareTargetForRename.isra.0 | 0x84050c00 | .text | 243 | drivers/filesystems/vfatfs/finfo.c |
| _VfatBuildRequest@8 | 0x8403fb90 | .text | 242 | drivers/filesystems/vfatfs/misc.c |
| _CcFlushCache@16 | 0x84009e30 | .text | 241 | ntoskrnl/xb/mm/cache.c |
| _KiAdjustQuantumThread@4 | 0x840225ac | .text | 241 | ntoskrnl/ke/thrdschd.c |
| @ExfAcquirePushLockShared@4 | 0x8401297c | .text | 240 | ntoskrnl/ex/pushlock.c |
| _AtaPortQueueEvent | 0x8400657c | .text | 240 | drivers/storage/ide/atapi/portstate.c |
| _XeNtCreateSemaphore@16 | 0x8404b82c | .text | 240 | ntoskrnl/xb/xbe.c |
| _IssueSyncIoControlRequest.constprop.0 | 0x8401db70 | .text | 238 | drivers/storage/partmgr/utils.c |
| _ExFreePoolWithTag@8 | 0x84011d38 | .text | 238 | ntoskrnl/xb/mm/pool.c |
| _XeNtCreateEvent@16 | 0x8404b59c | .text | 238 | ntoskrnl/xb/xbe.c |
| _NtQueryEvent@20 | 0x8402913c | .text | 237 | ntoskrnl/ex/event.c |
| _NtQuerySemaphore@20 | 0x84029958 | .text | 237 | ntoskrnl/ex/sem.c |
| @KiUnlinkThread@8 | 0x84026454 | .text | 237 | ntoskrnl/ke/wait.c |
| _AtaPortSendRequest | 0x84006a74 | .text | 236 | drivers/storage/ide/atapi/portstate.c |
| _RtlCharToInteger@12 | 0x8403c54c | .text | 235 | not established |
| _BuildResourceList.lto_priv.0 | 0x840096a0 | .text | 234 | ntoskrnl/xb/devtree.c |
| @KiServiceExit2@4 | 0x84024834 | .text | 233 | ntoskrnl/ke/i386/traphdlr.c |
| _XeNtDeleteFile@4 | 0x8404b970 | .text | 233 | ntoskrnl/xb/xbe.c |
| _vfatMakeFullName | 0x8405078c | .text | 231 | drivers/filesystems/vfatfs/fcb.c |
| _NtQueryIoCompletion@20 | 0x84029774 | .text | 231 | ntoskrnl/io/iomgr/iocomp.c |
| @KiSignalTimer@4 | 0x84024b08 | .text | 231 | ntoskrnl/ke/timerobj.c |
| _ExDestroyHandle@12 | 0x84011c30 | .text | 229 | ntoskrnl/ex/handle.c |
| _NxMmClaimGpuInstanceMemory@8 | 0x8402c8b8 | .text | 229 | ntoskrnl/xb/mm/contig.c |
| _HalpAllocateBusHandler@24.constprop.0 | 0x840743b8 | INIT | 228 | hal/halx86/legacy/bussupp.c |
| _NtCreateIoCompletion@16 | 0x840283e0 | .text | 228 | ntoskrnl/io/iomgr/iocomp.c |
| _SetupDriveCapacityTransferPacket | 0x8403ea98 | .text | 227 | not established |
| _KiDeliverUserApcs@0 | 0x84022f7c | .text | 227 | ntoskrnl/ke/apc.c |
| _KeSetEventBoostPriority@8 | 0x840207c8 | .text | 226 | ntoskrnl/ke/eventobj.c |
| _NtCreateDirectoryObject@12 | 0x840281f8 | .text | 226 | ntoskrnl/ob/obdir.c |
| _AtaReqWaitForOutstandingIoToComplete | 0x84008f90 | .text | 225 | drivers/storage/ide/atapi/scsi.c |
| _KeSetEvent@12 | 0x840206e4 | .text | 225 | ntoskrnl/ke/eventobj.c |
| @ExfAcquirePushLockExclusive@4 | 0x8401289c | .text | 224 | ntoskrnl/ex/pushlock.c |
| _KeQueryPerformanceCounter@4 | 0x8401f6dc | .text | 224 | hal/halx86/generic/timer.c |
| _MmDeleteKernelStackEx@12 | 0x84026f80 | .text | 223 | ntoskrnl/mm/ARM3/procsup.c |
| _MmQueryStatistics@4 | 0x840279d4 | .text | 220 | ntoskrnl/xb/mm/api.c |
| @KiUnexpectedInterruptTailHandler@4 | 0x84026378 | .text | 219 | ntoskrnl/ke/i386/irqobj.c |
| _LdrpAccessResource@16 | 0x8402663c | .text | 219 | not established |
| _RtlAnsiStringToUnicodeString@12 | 0x8403c268 | .text | 218 | sdk/lib/rtl/unicode.c |
| _PartMgrAddDevice@8 | 0x8403561c | .text | 216 | drivers/storage/partmgr/partmgr.c |
| _ClassClaimDevice@8 | 0x8400aed0 | .text | 215 | drivers/storage/class/classpnp/class.c |
| _ExpDeleteTimer@4 | 0x840130fc | .text | 213 | ntoskrnl/ex/timer.c |
| _CleanupTransferPacketToWorkingSetSize | 0x8400dfe8 | .text | 213 | not established |
| _FscInvalidateIdleBlocks@0 | 0x84015360 | .text | 213 | ntoskrnl/xb/mm/cache.c |
| _XeDismountNamedVolume | 0x84049db0 | .text | 212 | ntoskrnl/xb/xbe.c |
| _CcUnpinData@4 | 0x8400a5a4 | .text | 211 | ntoskrnl/xb/mm/cache.c |
| _ClasspUpdateDiskProperties@8 | 0x8400df14 | .text | 209 | drivers/storage/class/classpnp/class.c |
| _XdvdDispatchClose@8.lto_priv.0 | 0x840481b8 | .text | 209 | not established |
| _AtaReqFlushDeviceQueue | 0x84008254 | .text | 209 | drivers/storage/ide/atapi/scsi.c |
| @KiSwapThread@8 | 0x84024dfc | .text | 209 | ntoskrnl/ke/thrdschd.c |
| _RtlUnicodeStringToAnsiString@12 | 0x8403db8c | .text | 208 | sdk/lib/rtl/unicode.c |
| _DoScroll.constprop.0 | 0x84010e0c | .text | 208 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _VfatBlockDeviceIoControl.constprop.0 | 0x8403fac0 | .text | 208 | drivers/filesystems/vfatfs/blockdev.c |
| _IoSynchronousPageWrite@20 | 0x8401a66c | .text | 208 | ntoskrnl/io/iomgr/iofunc.c |
| @KiWaitTest@8 | 0x8402656c | .text | 208 | ntoskrnl/ke/wait.c |
| _ClassAsynchronousCompletion@12 | 0x8400ae00 | .text | 206 | drivers/storage/class/classpnp/class.c |
| @KiTrap03Handler@4 | 0x840255d4 | .text | 205 | ntoskrnl/ke/i386/traphdlr.c |
| _XdvdReadDirentTable.lto_priv.0 | 0x840496e0 | .text | 205 | not established |
| _VfatLockUserBuffer | 0x84043ba8 | .text | 205 | drivers/filesystems/vfatfs/misc.c |
| _AtaReqStartIo | 0x840088e8 | .text | 204 | drivers/storage/ide/atapi/scsi.c |
| _VfatMoveEntry | 0x84044384 | .text | 204 | drivers/filesystems/vfatfs/dirwr.c |
| _NtContinue@8 | 0x8402812c | .text | 204 | ntoskrnl/ke/except.c |
| @KeWaitForGate@12.constprop.0 | 0x840218e0 | .text | 203 | ntoskrnl/ke/gate.c |
| _NtReleaseSemaphore@12 | 0x8402a6b8 | .text | 201 | ntoskrnl/ex/sem.c |
| _XeUnloadSection@4 | 0x8404e45c | .text | 201 | not established |
| _IopDeleteDevice@4 | 0x8401b940 | .text | 200 | ntoskrnl/io/iomgr/device.c |
| @KiTrap01Handler@4 | 0x840253d4 | .text | 200 | ntoskrnl/ke/i386/traphdlr.c |
| _AtaPortNotification | 0x84006458 | .text | 200 | drivers/storage/ide/atapi/portstate.c |
| _NtWaitForSingleObject@12 | 0x8402bb88 | .text | 200 | ntoskrnl/ob/obwait.c |
| _MmFreeSystemMemory@8 | 0x84027080 | .text | 199 | ntoskrnl/xb/mm/api.c |
| _AtaPortIoTimer@8 | 0x84006364 | .text | 199 | drivers/storage/ide/atapi/scsi.c |
| _IopUnloadDevice@4 | 0x8401d8e8 | .text | 198 | ntoskrnl/io/iomgr/device.c |
| _StepLowMemRetry | 0x8403ed6c | .text | 198 | not established |
| _vfatGrabFCBFromTable | 0x840504a8 | .text | 197 | drivers/filesystems/vfatfs/fcb.c |
| _Ki386MapAddress@16 | 0x84074c84 | INIT | 196 | ntoskrnl/ke/i386/patpge.c |
| _FsRtlAreNamesEqual@16.constprop.0 | 0x84014c58 | .text | 196 | ntoskrnl/fsrtl/name.c |
| _IoAllocateDriverObjectExtension@16 | 0x840186b4 | .text | 196 | ntoskrnl/io/iomgr/driver.c |
| _MmQueryAddressProtect@4 | 0x84027910 | .text | 195 | ntoskrnl/xb/mm/api.c |
| @ExfReleasePushLock@4 | 0x84012b1c | .text | 194 | ntoskrnl/ex/pushlock.c |
| _DiskGetPortGeometry | 0x8400f5a4 | .text | 194 | not established |
| _NxPoolPagesFree | 0x8402d2e0 | .text | 194 | ntoskrnl/xb/mm/poolpages.c |
| _MiFreeInitializationCode@8 | 0x84026720 | .text | 194 | ntoskrnl/mm/ARM3/sysldr.c |
| @KiRaiseAssertionHandler@4 | 0x84024390 | .text | 192 | ntoskrnl/ke/i386/traphdlr.c |
| _XbSgCompletion@12 | 0x84046d2c | .text | 192 | not established |
| _KiDoBugCheckCallbacks@0 | 0x84023510 | .text | 192 | ntoskrnl/ke/bug.c |
| _VfatGetBasicInformation | 0x84043664 | .text | 190 | drivers/filesystems/vfatfs/finfo.c |
| _XeIoCreateDevice@24 | 0x8404a3f8 | .text | 190 | ntoskrnl/xb/xbe.c |
| @KiChainedDispatch@8 | 0x840226a0 | .text | 189 | ntoskrnl/ke/i386/irqobj.c |
| _XeNtCreateMutant@12 | 0x8404b76c | .text | 189 | ntoskrnl/xb/xbe.c |
| @KiTrap04Handler@4 | 0x840256a4 | .text | 188 | ntoskrnl/ke/i386/traphdlr.c |
| _DiskReadDriveCapacity | 0x8400fad8 | .text | 188 | not established |
| _PreserveRow.constprop.0 | 0x84039a18 | .text | 188 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _XeExQueryPoolBlockSize@4 | 0x84049ee0 | .text | 188 | not established |
| @KiTrap00Handler@4 | 0x84025318 | .text | 187 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap05Handler@4 | 0x84025760 | .text | 187 | ntoskrnl/ke/i386/traphdlr.c |
| @ExfReleasePushLockShared@4 | 0x84012c24 | .text | 186 | ntoskrnl/ex/pushlock.c |
| @KiTrap10Handler@4 | 0x8402608c | .text | 186 | ntoskrnl/ke/i386/traphdlr.c |
| _XeObReferenceObjectByHandle@12 | 0x8404d940 | .text | 186 | ntoskrnl/xb/xbe.c |
| _NtPulseEvent@8 | 0x84028bd4 | .text | 185 | ntoskrnl/ex/event.c |
| _NtSetEvent@8 | 0x8402a91c | .text | 185 | ntoskrnl/ex/event.c |
| _VfatReadDisk.constprop.0 | 0x84044a7c | .text | 185 | drivers/filesystems/vfatfs/blockdev.c |
| _PataPollingTimerDpc@16 | 0x84036b6c | .text | 184 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _NxkMmPublishPersistence@4 | 0x8402f1c0 | .text | 183 | not established |
| _ExpCreateWorkerThread@8.constprop.0 | 0x84074300 | INIT | 181 | ntoskrnl/ex/work.c |
| _KiFlushNPXState@4 | 0x840238ec | .text | 180 | ntoskrnl/ke/i386/cpu.c |
| _XeIoSynchronousDeviceIoControlRequest@32 | 0x8404a8c0 | .text | 180 | ntoskrnl/xb/xbe.c |
| _VfatCloseFile | 0x840401bc | .text | 180 | drivers/filesystems/vfatfs/close.c |
| _IopFinalizeAsynchronousIo@24 | 0x8401c2d4 | .text | 180 | ntoskrnl/io/iomgr/iofunc.c |
| _KeStartThread@4 | 0x84021144 | .text | 180 | ntoskrnl/ke/thrdobj.c |
| @HalEndSystemInterrupt2@8 | 0x84015998 | .text | 179 | hal/halx86/pic/pic.c |
| _IoBuildPartialMdl@16 | 0x84018e9c | .text | 178 | ntoskrnl/io/iomgr/iomdl.c |
| _AtaStorageNotificationlDpc@16 | 0x840090e4 | .text | 177 | drivers/storage/ide/atapi/atapi.c |
| _XeNtQuerySymbolicLinkObject@12 | 0x8404cbf8 | .text | 177 | ntoskrnl/xb/xbe.c |
| _KeRestoreFloatingPointState@4 | 0x84020284 | .text | 176 | not established |
| _IoDeleteDevice@4 | 0x840195f0 | .text | 176 | ntoskrnl/io/iomgr/device.c |
| _vfatDelFCBFromTable | 0x8404f5a0 | .text | 175 | drivers/filesystems/vfatfs/fcb.c |
| @ExfWakePushLock@8 | 0x84012ed4 | .text | 174 | ntoskrnl/ex/pushlock.c |
| _MmUnmapIoSpace@8 | 0x84074d90 | INIT | 174 | ntoskrnl/mm/ARM3/iosup.c |
| _KeInsertQueueDpc@12 | 0x8401f518 | .text | 174 | ntoskrnl/ke/dpc.c |
| _ExpTimerApcKernelRoutine@20 | 0x8401344c | .text | 173 | ntoskrnl/ex/timer.c |
| _vfatAddFCBToTable | 0x8404f494 | .text | 173 | drivers/filesystems/vfatfs/fcb.c |
| _RtlCompareUnicodeString@12 | 0x8403c784 | .text | 173 | sdk/lib/rtl/unicode.c |
| _RtlImageNtHeaderEx@20 | 0x8403d0f0 | .text | 173 | ntoskrnl/rtl/libsupp.c |
| _ExDeleteResourceLite@4 | 0x84011b44 | .text | 172 | ntoskrnl/ex/resource.c |
| _PataIsDevicePresent | 0x840368f4 | .text | 172 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ExReadWriteRefurbInfo@12 | 0x840122e8 | .text | 171 | ntoskrnl/xb/refurb.c |
| _PataLoadTaskFile | 0x840369dc | .text | 171 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _vfatMakeFCBFromDirEntry | 0x840506e0 | .text | 171 | drivers/filesystems/vfatfs/fcb.c |
| _PsSetCreateThreadNotifyRoutine@4 | 0x84039b60 | .text | 171 | ntoskrnl/ps/psnotify.c |
| _GetNextClusterExtend | 0x8401578c | .text | 170 | drivers/filesystems/vfatfs/fat.c |
| _VfatFastIoQueryBasicInfo@20.lto_priv.0 | 0x8404323c | .text | 169 | drivers/filesystems/vfatfs/fastio.c |
| _KiSaveProcessorControlState@4 | 0x8402471c | .text | 169 | ntoskrnl/ke/i386/cpu.c |
| __SEH3$_common_except_handler.constprop.0 | 0x8404e928 | .text | 168 | not established |
| _IoGetRelatedDeviceObject@4 | 0x84019c6c | .text | 167 | ntoskrnl/io/iomgr/device.c |
| _IopAcquireFileObjectLock@16 | 0x8401ac50 | .text | 167 | ntoskrnl/io/iomgr/file.c |
| _PataSaveTaskFile | 0x840370e4 | .text | 166 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _ExQueueWorkItem@8 | 0x84012240 | .text | 165 | ntoskrnl/ex/work.c |
| _XdvdTargetRead.constprop.0 | 0x84049c00 | .text | 165 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _MmBuildMdlForNonPagedPool@4 | 0x84026cd4 | .text | 165 | ntoskrnl/mm/ARM3/mdlsup.c |
| _KeCancelTimer@4 | 0x8401e310 | .text | 164 | ntoskrnl/ke/timerobj.c |
| _RtlDowncaseUnicodeString@12 | 0x8403caac | .text | 163 | sdk/lib/rtl/unicode.c |
| _RtlStringCchPrintfExA.constprop.0 | 0x8403d728 | .text | 163 | not established |
| _DestroyTransferPacket | 0x8400e60c | .text | 162 | not established |
| _AtaFdoFindNextDeviceByPath | 0x84006130 | .text | 162 | drivers/storage/ide/atapi/fdo.c |
| _KiGetVectorDispatch@8 | 0x840239a0 | .text | 162 | ntoskrnl/ke/i386/irqobj.c |
| _RtlCompareString@12 | 0x8403c6e0 | .text | 161 | sdk/lib/rtl/unicode.c |
| _AtaPortFindDeviceForAction | 0x840062c0 | .text | 161 | drivers/storage/ide/atapi/portstate.c |
| _HalRegisterShutdownNotification@8 | 0x84015fcc | .text | 161 | not established |
| _FsdSystemTimeToDosDateTime | 0x8401568c | .text | 161 | drivers/filesystems/vfatfs/dir.c |
| _KiContinue@12 | 0x84022958 | .text | 161 | ntoskrnl/ke/except.c |
| _IoSetIoCompletion@24 | 0x8401a3ac | .text | 160 | ntoskrnl/io/iomgr/iocomp.c |
| @KiDebugServiceHandler@4 | 0x84022a48 | .text | 159 | ntoskrnl/ke/i386/traphdlr.c |
| _PciIdeChannelIsr@8 | 0x84037568 | .text | 159 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| @KiCompleteTimer@8.constprop.0 | 0x84022848 | .text | 159 | ntoskrnl/ke/timerobj.c |
| _XeOpenFile.lto_priv.0 | 0x8404dc6c | .text | 159 | ntoskrnl/xb/xbe.c |
| _NxcShortWait | 0x8402e864 | .text | 159 | ntoskrnl/xb/mm/cache.c |
| _ObpReferenceDeviceMap@0 | 0x8403544c | .text | 159 | ntoskrnl/ob/devicemap.c |
| _AtaDeviceHandleRequestSense | 0x84004490 | .text | 158 | not established |
| _XeIoDeleteSymbolicLink@4 | 0x8404a5c8 | .text | 158 | ntoskrnl/xb/xbe.c |
| _UpdateFileSize | 0x8403f9c4 | .text | 157 | drivers/filesystems/vfatfs/finfo.c |
| _HalpTranslateSystemBusAddress@24 | 0x84017a8c | .text | 157 | hal/halx86/legacy/bus/sysbus.c |
| _AtaReqDeviceQueueAddSrb | 0x84007eb8 | .text | 157 | not established |
| _NxkIdeStartRequest | 0x8402ed20 | .text | 156 | not established |
| _IdeInitialize.lto_priv.0 | 0x84017e68 | .text | 156 | not established |
| _HalReadWritePCISpace@24 | 0x84015f30 | .text | 156 | ntoskrnl/xb/xbe.c |
| _XeKeInitializeInterrupt@28 | 0x8404ab04 | .text | 156 | ntoskrnl/xb/interrupt.c |
| _VfatDoRequest@4 | 0x84043184 | .text | 156 | drivers/filesystems/vfatfs/misc.c |
| _DequeueFreeTransferPacketEx | 0x8400e234 | .text | 155 | not established |
| _FsRtlpPostStackOverflow@16.constprop.0 | 0x840152b8 | .text | 155 | ntoskrnl/fsrtl/stackovf.c |
| _ExpAllocateLowLevelTable@8 | 0x84012f84 | .text | 154 | ntoskrnl/ex/handle.c |
| _BnMulMod | 0x84009564 | .text | 154 | ntoskrnl/xb/crypto.c |
| @KiCheckForSListFault@4 | 0x840227ac | .text | 154 | ntoskrnl/ke/i386/traphdlr.c |
| _AtaReqCopySatlBuffer | 0x84007e1c | .text | 154 | not established |
| _XeKeSynchronizeExecution@12 | 0x8404ad7c | .text | 154 | ntoskrnl/xb/interrupt.c |
| _IopStartNextPacketByKeyEx@12 | 0x8401d7b0 | .text | 153 | ntoskrnl/io/iomgr/device.c |
| _VfatFastIoQueryStandardInfo@20.lto_priv.0 | 0x840432f8 | .text | 153 | drivers/filesystems/vfatfs/fastio.c |
| _IopAbortInterruptedIrp@8 | 0x8401ab98 | .text | 153 | ntoskrnl/io/iomgr/irp.c |
| @ExfUnblockPushLock@8 | 0x84012dac | .text | 152 | ntoskrnl/ex/pushlock.c |
| _ExReleaseReadWriteLock@4 | 0x84012454 | .text | 152 | ntoskrnl/xb/rwlock.c |
| _PataCompleteCommand | 0x84036758 | .text | 152 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _TransferPacketRetryTimerDpc@16 | 0x8403f03c | .text | 152 | drivers/storage/class/classpnp/retry.c |
| _DesCryptBlock | 0x8400e434 | .text | 151 | ntoskrnl/xb/crypto.c |
| _ClasspBuildDeviceMdl | 0x8400daa0 | .text | 151 | not established |
| @KiInterruptTemplateHandler@8 | 0x840240fc | .text | 151 | ntoskrnl/ke/i386/irqobj.c |
| _IoForwardIrpSynchronously@8 | 0x840196dc | .text | 151 | ntoskrnl/io/iomgr/irp.c |
| _RtlIntegerToChar@16 | 0x8403d26c | .text | 150 | not established |
| _RtlImageDirectoryEntryToData@16.constprop.0 | 0x8403d024 | .text | 150 | sdk/lib/rtl/image.c |
| _XeIoSynchronousFsdRequest@20 | 0x8404a974 | .text | 150 | ntoskrnl/xb/xbe.c |
| _ObpCaptureObjectCreateInformation@24 | 0x84032e64 | .text | 149 | ntoskrnl/ob/oblife.c |
| _XeIoDismountVolume@4.part.0 | 0x8404a668 | .text | 149 | ntoskrnl/xb/xbe.c |
| @KeSignalGateBoostPriority@4 | 0x84021038 | .text | 149 | ntoskrnl/ke/gate.c |
| _RtlUpcaseUnicodeString@12 | 0x8403e0e8 | .text | 148 | sdk/lib/rtl/unicode.c |
| _NxkShutdownAbortPowerRequest@0 | 0x8402fcd8 | .text | 148 | not established |
| _NtRaiseException@12 | 0x8402a118 | .text | 148 | ntoskrnl/ke/except.c |
| _NtWaitForSingleObjectEx@16 | 0x8402bc50 | .text | 147 | ntoskrnl/xb/xbe.c |
| _RtlCaptureStackBackTrace@16 | 0x8403c4b8 | .text | 147 | sdk/lib/rtl/exception.c |
| _KeFlushQueueApc@8 | 0x8401ec6c | .text | 147 | ntoskrnl/ke/apc.c |
| _NtOpenDirectoryObject@12 | 0x84028ab0 | .text | 147 | ntoskrnl/ob/obdir.c |
| _IopAttachDeviceToDeviceStackSafe@12 | 0x8401ad64 | .text | 146 | ntoskrnl/io/iomgr/device.c |
| _ClasspAllocateReleaseQueueIrp | 0x8400da0c | .text | 146 | drivers/storage/class/classpnp/class.c |
| _NxpUnlink | 0x840305f8 | .text | 145 | ntoskrnl/xb/mm/pagesupply.c |
| @KiTrap09Handler@4 | 0x84025b34 | .text | 145 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap11Handler@4 | 0x84026148 | .text | 145 | ntoskrnl/ke/i386/traphdlr.c |
| _XeNtReleaseMutant@8 | 0x8404cf30 | .text | 145 | ntoskrnl/xb/xbe.c |
| _IopStartNextPacketByKey@12 | 0x8401d720 | .text | 144 | ntoskrnl/io/iomgr/device.c |
| _NxkPageSupplyTakeRun | 0x8402f680 | .text | 144 | ntoskrnl/xb/mm/pagesupply.c |
| @KiTrap0AHandler@4 | 0x84025bc8 | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0BHandler@4 | 0x84025c58 | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0CHandler@4 | 0x84025ce8 | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| @KiTrap0FHandler@4 | 0x84025ffc | .text | 144 | ntoskrnl/ke/i386/traphdlr.c |
| _NxkMmSetPersistentPages | 0x8402f40c | .text | 144 | not established |
| _HalpPCIConfig@24 | 0x840174a4 | .text | 144 | not established |
| _NxkAllocateDevNode | 0x84074e40 | INIT | 144 | ntoskrnl/xb/devnode.c |
| @ExfWaitForRundownProtectionRelease@4 | 0x84012e44 | .text | 143 | ntoskrnl/ex/rundown.c |
| _AtaCtrlSetTransferMode | 0x840042bc | .text | 143 | drivers/storage/ide/pciidex/fdo.c |
| _XeIoCreateFile@40 | 0x8404a4b8 | .text | 143 | ntoskrnl/xb/xbe.c |
| _IoFreeIrp@4 | 0x840198c0 | .text | 143 | ntoskrnl/io/iomgr/irp.c |
| @KiInsertTimerTable@8 | 0x84023ef8 | .text | 143 | ntoskrnl/ke/timerobj.c |
| _ObpIncrementHandleDataBase@12.constprop.0 | 0x84034124 | .text | 142 | ntoskrnl/ob/obhandle.c |
| _NtOpenSymbolicLinkObject@12 | 0x84028b44 | .text | 142 | ntoskrnl/ob/oblink.c |
| _KeAlertResumeThread@4 | 0x8401dcc4 | .text | 142 | ntoskrnl/ke/thrdobj.c |
| _PciAddDevice@8 | 0x8403747c | .text | 141 | drivers/bus/pci/pci.c |
| _KeSuspendThread@4 | 0x840211f8 | .text | 141 | ntoskrnl/ke/thrdobj.c |
| _ExpLockHandleTableEntry@8 | 0x84013308 | .text | 140 | ntoskrnl/ex/handle.c |
| _VidResetDisplay@4.constprop.0 | 0x84046258 | .text | 140 | drivers/base/bootvid/console.c |
| _XeNtCreateFile@36 | 0x8404b68c | .text | 140 | ntoskrnl/xb/xbe.c |
| _AtaPortEnumeratePort | 0x84006234 | .text | 139 | drivers/storage/ide/atapi/portstate.c |
| _KiInitializeContextThread@20.constprop.0 | 0x84023ab0 | .text | 139 | ntoskrnl/ke/i386/thrdini.c |
| _RtlAppendUnicodeToString@8 | 0x8403c424 | .text | 138 | sdk/lib/rtl/unicode.c |
| _XeNtOpenFile@24 | 0x8404c23c | .text | 137 | ntoskrnl/xb/xbe.c |
| _OffsetToCluster | 0x84035590 | .text | 137 | drivers/filesystems/vfatfs/rw.c |
| _ObpInsertEntryDirectory@12 | 0x840341b4 | .text | 137 | ntoskrnl/ob/obdir.c |
| _KeInitializeMutant@8 | 0x8401f1e4 | .text | 137 | ntoskrnl/ke/mutex.c |
| _KeRundownQueue@4 | 0x840203fc | .text | 137 | ntoskrnl/ke/queue.c |
| __atoi64 | 0x840757e0 | INIT | 137 | not established |
| _BitBltPalette | 0x84072280 | INIT | 136 | ntoskrnl/inbv/bootanim.c |
| _IopStartNextPacket@8 | 0x8401d698 | .text | 136 | ntoskrnl/io/iomgr/device.c |
| _TransferPacketQueueRetryDpc | 0x8403efb4 | .text | 136 | not established |
| _RtlClearBits@12 | 0x8403c658 | .text | 136 | sdk/lib/rtl/bitmap.c |
| _RtlSetBits@12 | 0x8403d54c | .text | 136 | sdk/lib/rtl/bitmap.c |
| _HalAllocateCommonBuffer@16 | 0x84015838 | .text | 135 | hal/halx86/generic/dma.c |
| _CdromInitDevice@4 | 0x8400aca8 | .text | 135 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _KiTrap08Handler | 0x84025aac | .text | 134 | ntoskrnl/ke/i386/traphdlr.c |
| _VfatFlushWriteThrough | 0x840435dc | .text | 134 | drivers/filesystems/vfatfs/flush.c |
| _NxpPhyReadReg | 0x84030358 | .text | 134 | hal/halx86/xbox/phy.c |
| _FsdDosDateTimeToSystemTime.isra.0 | 0x84015604 | .text | 134 | drivers/filesystems/vfatfs/dir.c |
| _XbSgRelease | 0x84046dec | .text | 134 | not established |
| _PataEnableInterrupts | 0x840367f0 | .text | 133 | drivers/storage/ide/pciidex/chipset/pata_generic.c |
| _vfatDestroyFCB | 0x8404f688 | .text | 133 | drivers/filesystems/vfatfs/fcb.c |
| _PspSystemThreadStartup@8 | 0x8403afd8 | .text | 133 | ntoskrnl/ps/thread.c |
| _XeInterruptGetShadow.lto_priv.0 | 0x8404a350 | .text | 133 | ntoskrnl/xb/interrupt.c |
| _NtSetIoCompletion@20 | 0x8402b4e0 | .text | 132 | ntoskrnl/io/iomgr/iocomp.c |
| _vfatReleaseFCB | 0x84050cf4 | .text | 131 | drivers/filesystems/vfatfs/fcb.c |
| _RtlAppendUnicodeStringToString@8 | 0x8403c3a0 | .text | 131 | sdk/lib/rtl/unicode.c |
| _BusGetData@20 | 0x840097b4 | .text | 131 | ntoskrnl/xb/devtree.c |
| _NxPoolPagesSetMovable | 0x8402d3a4 | .text | 131 | ntoskrnl/xb/mm/poolpages.c |
| _IoFreeMdl@4 | 0x84019afc | .text | 131 | ntoskrnl/io/iomgr/iomdl.c |
| _NxpPhyUpdateLinkState | 0x840303e0 | .text | 130 | hal/halx86/xbox/phy.c |
| _AtaDeviceLogEvent.lto_priv.0 | 0x84004530 | .text | 130 | drivers/storage/ide/atapi/dev_error.c |
| _IoInitializeTimer@12.constprop.0 | 0x84019e0c | .text | 130 | ntoskrnl/io/iomgr/iotimer.c |
| _XeObjectTypeToInternal | 0x8404dbe8 | .text | 130 | ntoskrnl/xb/xbe.c |
| _RtlNtStatusToDosError@4 | 0x8403d420 | .text | 130 | sdk/lib/rtl/error.c |
| _XeObOpenObjectByName@16 | 0x8404d7a4 | .text | 130 | ntoskrnl/xb/xbe.c |
| _VfatReadWritePartialCompletion@12 | 0x84044ca8 | .text | 130 | drivers/filesystems/vfatfs/blockdev.c |
| _VidSolidColorFill@20 | 0x840462e4 | .text | 129 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _NxpPhyWriteReg.constprop.0 | 0x840304a0 | .text | 129 | hal/halx86/xbox/phy.c |
| _AtaFdoFindDeviceByPath.constprop.0 | 0x840060ac | .text | 129 | drivers/storage/ide/atapi/fdo.c |
| _IoCancelIrp@4 | 0x84018fa4 | .text | 129 | ntoskrnl/io/iomgr/irp.c |
| _AvSetDisplayMode@24 | 0x84009330 | .text | 128 | hal/halx86/xbox/av.c |
| _KeRemoveQueueApc@4 | 0x84020174 | .text | 128 | ntoskrnl/ke/apc.c |
| _IopParseFile@40 | 0x8401d1f4 | .text | 128 | ntoskrnl/io/iomgr/file.c |
| _KeReleaseSemaphore@16 | 0x8401f9a0 | .text | 128 | ntoskrnl/ke/semphobj.c |
| _AtaReqThawQueue | 0x84008f10 | .text | 127 | drivers/storage/ide/atapi/scsi.c |
| _RtlCopyUnicodeString@8.part.0 | 0x8403c870 | .text | 126 | sdk/lib/rtl/unicode.c |
| @HalpEndSoftwareInterrupt2@8 | 0x84016c8c | .text | 126 | hal/halx86/pic/pic.c |
| _RtlStringCbPrintfExA.constprop.0 | 0x8407508c | INIT | 126 | not established |
| @ObpSetPermanentObject@8.constprop.0 | 0x840354ec | .text | 126 | ntoskrnl/ob/oblife.c |
| _XeIoCreateSymbolicLink@8 | 0x8404a548 | .text | 126 | ntoskrnl/xb/xbe.c |
| _ExReferenceCallBackBlock@4 | 0x84012394 | .text | 125 | ntoskrnl/ex/callback.c |
| _PciIdePreparePrdTable | 0x84037620 | .text | 124 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _WriteCluster | 0x84046608 | .text | 124 | drivers/filesystems/vfatfs/fat.c |
| _HalpValidPCISlot@8 | 0x84017b30 | .text | 123 | hal/halx86/legacy/bus/pcibus.c |
| _AtaReqRemovePortRequest | 0x84008414 | .text | 122 | drivers/storage/ide/atapi/scsi.c |
| _NtSuspendThread@8 | 0x8402ba68 | .text | 122 | ntoskrnl/ps/state.c |
| _XeKeQueryPerformanceCounter@0 | 0x8404ad00 | .text | 122 | not established |
| _InbvUpdateProgressBar@4 | 0x840745f8 | INIT | 121 | ntoskrnl/inbv/inbv.c |
| _HalpTranslateIsaBusAddress@24 | 0x84017a10 | .text | 121 | hal/halx86/legacy/bus/isabus.c |
| _HalpAllocateArray@4 | 0x8401655c | .text | 121 | hal/halx86/legacy/bus/bushndlr.c |
| _HalpDismissIrq15Level@12 | 0x84016a98 | .text | 120 | hal/halx86/pic/pic.c |
| _IoGetStackLimits@8 | 0x84019d14 | .text | 120 | ntoskrnl/io/iomgr/util.c |
| _HalpDismissIrq15@12 | 0x84016a20 | .text | 119 | hal/halx86/pic/pic.c |
| _KiDispatchExceptionFromTrapFrame@32 | 0x840231ac | .text | 119 | ntoskrnl/ke/i386/exp.c |
| _KeInsertByKeyDeviceQueue@12 | 0x8401f35c | .text | 118 | ntoskrnl/ke/devqueue.c |
| _FsRtlWorkerThread@4 | 0x84015240 | .text | 117 | ntoskrnl/fsrtl/stackovf.c |
| _rc4_crypt | 0x8404eb9c | .text | 117 | not established |
| _VfatFlushFile.lto_priv.0 | 0x840433cc | .text | 117 | drivers/filesystems/vfatfs/flush.c |
| _IoStartPacket@16.constprop.0 | 0x8401a5b4 | .text | 117 | ntoskrnl/io/iomgr/device.c |
| _IopCleanupAfterException@16 | 0x8401adf8 | .text | 117 | ntoskrnl/io/iomgr/iofunc.c |
| _KeRemoveByKeyDeviceQueue@8 | 0x8401fa20 | .text | 117 | ntoskrnl/ke/devqueue.c |
| _FsRtlStackOverflowRead@4 | 0x840151cc | .text | 116 | ntoskrnl/fsrtl/stackovf.c |
| _RtlOemStringToUnicodeString@12.constprop.0 | 0x8403d4a4 | .text | 116 | sdk/lib/rtl/unicode.c |
| _NxpDetachEmptyBucketPage | 0x84030298 | .text | 116 | not established |
| _NxvProtectToPte.lto_priv.0 | 0x84030a7c | .text | 116 | ntoskrnl/xb/mm/vm.c |
| _ClassDeviceControlDispatch@8 | 0x8400b70c | .text | 115 | drivers/storage/class/classpnp/class.c |
| _IoCreateFile@56.constprop.0 | 0x840193e0 | .text | 115 | ntoskrnl/io/iomgr/file.c |
| _PspReapRoutine@4 | 0x8403af64 | .text | 115 | ntoskrnl/ps/kill.c |
| _XdvdDispatchSetInformation@8 | 0x840493c4 | .text | 115 | drivers/filesystems/xdvdfs/xdvdfs.c |
| @KiActivateWaiterQueue@4 | 0x84022538 | .text | 115 | ntoskrnl/ke/queue.c |
| _MmUnmapLockedPages@8 | 0x84027bcc | .text | 115 | ntoskrnl/mm/ARM3/mdlsup.c |
| _NxkPageSupplyPin | 0x8402f530 | .text | 114 | not established |
| _PataPioDataOut | 0x84036af8 | .text | 114 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _ClassSendIrpSynchronous@8 | 0x8400d414 | .text | 114 | drivers/storage/class/classpnp/class.c |
| _HalpDismissIrq07Level@12 | 0x840168d4 | .text | 114 | hal/halx86/pic/pic.c |
| _XeApcKernelTrampoline@20 | 0x84049cdc | .text | 114 | ntoskrnl/xb/xbe.c |
| _KeStackAttachProcess@8 | 0x840210d0 | .text | 114 | ntoskrnl/ke/procobj.c |
| _BootAGPBUSInitialization | 0x84072308 | INIT | 113 | not established |
| _HalpDismissIrq07@12 | 0x84016860 | .text | 113 | hal/halx86/pic/pic.c |
| _RtlPrefixUnicodeString@12.constprop.0 | 0x84075018 | INIT | 113 | sdk/lib/rtl/unicode.c |
| _KeAlertThread@8 | 0x8401dd54 | .text | 113 | ntoskrnl/ke/thrdobj.c |
| _NxpPushHead | 0x84030524 | .text | 111 | ntoskrnl/xb/mm/pagesupply.c |
| _XcpShaStore | 0x84047f7c | .text | 111 | ntoskrnl/xb/crypto.c |
| _KiConnectVectorToInterrupt@8 | 0x840228e8 | .text | 111 | ntoskrnl/ke/i386/irqobj.c |
| _HalReadSMBusValue@16 | 0x84015e6c | .text | 111 | ntoskrnl/xb/xbe.c |
| _MmGetPhysicalAddress@4 | 0x84027148 | .text | 111 | ntoskrnl/xb/mm/fault.c |
| _KePulseEvent@12 | 0x8401f608 | .text | 111 | ntoskrnl/ke/eventobj.c |
| _ExAcquireReadWriteLockShared@4 | 0x840110f0 | .text | 110 | ntoskrnl/xb/rwlock.c |
| _AtaReqCompleteReadCapacity | 0x84007ad8 | .text | 110 | not established |
| _XeNamedObjectRoot | 0x8404b4a8 | .text | 110 | ntoskrnl/xb/xbe.c |
| _NxvEnsureInit.lto_priv.0 | 0x84030968 | .text | 110 | ntoskrnl/xb/mm/vm.c |
| _XeObReferenceObjectByPointer@8 | 0x8404db18 | .text | 110 | ntoskrnl/xb/xbe.c |
| _PataPioDataIn | 0x84036a88 | .text | 109 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _HalpXboxPowerAction.lto_priv.0 | 0x84017c2c | .text | 109 | hal/halx86/xbox/reboot.c |
| _HalGetBusDataByOffset@24.constprop.0 | 0x84015a98 | .text | 109 | hal/halx86/legacy/bussupp.c |
| _HalpDismissIrq13Level@12 | 0x840169b4 | .text | 108 | hal/halx86/pic/pic.c |
| _HalpDispatchInterrupt2 | 0x84016bdc | .text | 108 | hal/halx86/pic/pic.c |
| @ExTimedWaitForUnblockPushLock@12.constprop.0 | 0x84012814 | .text | 108 | ntoskrnl/ex/pushlock.c |
| _AtaFdoDeviceListInsert.constprop.0 | 0x84006040 | .text | 108 | drivers/storage/ide/atapi/fdo.c |
| _XeKeConnectInterrupt@4 | 0x8404aa0c | .text | 108 | ntoskrnl/xb/interrupt.c |
| _KiRaiseException@20 | 0x84024450 | .text | 108 | ntoskrnl/ke/except.c |
| _ExpTimerDpcRoutine@16 | 0x840134fc | .text | 107 | not established |
| _HalpDismissIrq13@12 | 0x84016948 | .text | 107 | hal/halx86/pic/pic.c |
| _IopAllocateIrpMustSucceed@4 | 0x8401acf8 | .text | 107 | ntoskrnl/io/iomgr/irp.c |
| @KiSelectNextThread@4 | 0x840247c8 | .text | 107 | ntoskrnl/ke/thrdschd.c |
| _RtlStringCbPrintfA.lto_priv.0.lto_priv.0;_RtlStringCbPrintfA.lto_priv.1.lto_priv.0 | 0x8403d62c | .text | 106 | not established |
| _ExInitializeResourceLite@4 | 0x84011f30 | .text | 106 | ntoskrnl/ex/resource.c |
| _ExInitializeRundownProtectionCacheAware@8 | 0x84011f9c | .text | 106 | ntoskrnl/ex/rundown.c |
| _NxkMmQueryRestored | 0x8402f278 | .text | 106 | not established |
| _VfatGetStandardInformation | 0x84043724 | .text | 106 | drivers/filesystems/vfatfs/finfo.c |
| _ClassReleaseQueueCompletion@12 | 0x8400d268 | .text | 106 | drivers/storage/class/classpnp/class.c |
| _RtlGetCallersAddress@8 | 0x8403cf54 | .text | 106 | sdk/lib/rtl/i386/except.c |
| _ExpAllocateMidLevelTable@12.constprop.0 | 0x84013020 | .text | 106 | ntoskrnl/ex/handle.c |
| _CountAvailableClusters | 0x8400e0fc | .text | 106 | drivers/filesystems/vfatfs/fat.c |
| _IopTimerDispatch@16 | 0x8401d87c | .text | 106 | ntoskrnl/io/iomgr/iotimer.c |
| _rc4_init | 0x8404ec14 | .text | 105 | not established |
| _KiIdleLoop | 0x84023a44 | .text | 105 | ntoskrnl/ke/i386/thrdini.c |
| @XeInterlockedPushEntrySList@8 | 0x8404a2ac | .text | 105 | ntoskrnl/xb/xbe.c |
| _HalpDismissIrqLevel@12 | 0x84016b74 | .text | 104 | hal/halx86/pic/pic.c |
| _XeResolveOrdinal.lto_priv.0 | 0x8404dee4 | .text | 104 | ntoskrnl/xb/xbe.c |
| _RtlCreateUnicodeString@8 | 0x8403c8f0 | .text | 103 | sdk/lib/rtl/unicode.c |
| _AtaReqSetFixedSenseData | 0x84008850 | .text | 103 | drivers/storage/ide/atapi/scsi.c |
| _NxkShutdownNotifications@0 | 0x8402fd6c | .text | 103 | not established |
| _IoCreateSymbolicLink@8 | 0x84019588 | .text | 103 | ntoskrnl/io/iomgr/symlink.c |
| _mbtowc | 0x8404eb04 | .text | 103 | not established |
| _RtlIntegerToUnicodeString@12 | 0x8403d304 | .text | 102 | sdk/lib/rtl/unicode.c |
| _NxvDecommitRange | 0x84030900 | .text | 102 | ntoskrnl/xb/mm/vm.c |
| _ClasspInitializeTimer | 0x8400db38 | .text | 101 | not established |
| @HalpApcInterrupt2ndEntry@4 | 0x840165d8 | .text | 101 | hal/halx86/pic/pic.c |
| _HalGetInterruptVector@24 | 0x84015b08 | .text | 101 | hal/halx86/legacy/bussupp.c |
| _ExInitializeNPagedLookasideList@28.constprop.0 | 0x84011e7c | .text | 101 | ntoskrnl/ex/lookas.c |
| _NtResumeThread@8 | 0x8402a8b4 | .text | 101 | ntoskrnl/ps/state.c |
| _HaliTranslateBusAddress@24 | 0x840164ec | .text | 100 | hal/halx86/legacy/bussupp.c |
| _HalpDismissIrqGeneric@12 | 0x84016b10 | .text | 100 | hal/halx86/pic/pic.c |
| _ObpFreeObjectNameBuffer@4 | 0x84033dbc | .text | 100 | ntoskrnl/ob/oblife.c |
| _ResolveDriver.lto_priv.0 | 0x84074f84 | INIT | 100 | ntoskrnl/xb/devtree.c |
| _KeRemoveQueueDpc@4 | 0x840201f4 | .text | 100 | ntoskrnl/ke/dpc.c |
| _PmWritableAlias | 0x840399b4 | .text | 99 | not established |
| _ClasspTimerTick@16 | 0x8400deb0 | .text | 99 | drivers/storage/class/classpnp/autorun.c |
| _HalpReadPCIConfig@20 | 0x84017714 | .text | 99 | hal/halx86/legacy/bus/pcibus.c |
| _XeNtPulseEvent@8 | 0x8404c49c | .text | 99 | ntoskrnl/xb/xbe.c |
| _MmChangeKernelResourceSectionProtection@4 | 0x84026d84 | .text | 99 | ntoskrnl/mm/ARM3/sysldr.c |
| _FsRtlNotifyInitializeSync@4 | 0x840150d8 | .text | 98 | ntoskrnl/fsrtl/notify.c |
| _AtaReqDeviceQueueCancelIo@8 | 0x84007f58 | .text | 98 | drivers/storage/ide/atapi/scsi.c |
| @KiInterruptDispatch@8 | 0x84024098 | .text | 98 | ntoskrnl/ke/i386/irqobj.c |
| _NxpReclaimEmptyBucketPages | 0x84030594 | .text | 98 | ntoskrnl/xb/mm/pool.c |
| _IopDeleteDriver@4 | 0x8401ba08 | .text | 98 | ntoskrnl/io/iomgr/driver.c |
| _KeRevertToUserAffinityThread@0 | 0x84020398 | .text | 98 | ntoskrnl/ke/thrdobj.c |
| _ClasspSendSynchronousCompletion@12 | 0x8400de4c | .text | 97 | drivers/storage/class/classpnp/class.c |
| _NxkIdeFinishRequest.constprop.0 | 0x8402ebd0 | .text | 97 | not established |
| _RtlGetVersion@4.constprop.0 | 0x8403cfc0 | .text | 97 | ntoskrnl/rtl/misc.c |
| _KeInsertQueueApc@16 | 0x8401f4b4 | .text | 97 | ntoskrnl/ke/apc.c |
| @KiAcquireGuardedMutex@4 | 0x840224d4 | .text | 97 | ntoskrnl/ke/wait.c |
| _KeResumeThread@4 | 0x84020334 | .text | 97 | ntoskrnl/ke/thrdobj.c |
| @ExpOptimizePushLockList@8 | 0x840133ec | .text | 96 | ntoskrnl/ex/pushlock.c |
| _XcpShaLoad | 0x84047f1c | .text | 96 | ntoskrnl/xb/crypto.c |
| _AtaDeviceQueueEmptyEvent | 0x840045b4 | .text | 96 | drivers/storage/ide/atapi/scsi.c |
| _RtlpDowncaseUnicodeChar@4 | 0x8403e5c0 | .text | 96 | ntoskrnl/xb/nls-stubs.c |
| _IoUpdateShareAccess@8 | 0x8401a73c | .text | 96 | ntoskrnl/io/iomgr/file.c |
| _IoRemoveShareAccess@8 | 0x8401a2f4 | .text | 96 | ntoskrnl/io/iomgr/file.c |
| _NxkMmEnsureMmioWindow | 0x8402f004 | .text | 95 | ntoskrnl/xb/mm/init.c |
| _NxMmQueryAllocationSize@4 | 0x8402cdbc | .text | 95 | ntoskrnl/xb/mm/contig.c |
| _BuildEmptyResourceList.constprop.0 | 0x84073f88 | INIT | 95 | ntoskrnl/xb/devtree.c |
| _RtlUnicodeStringToOemString@12.constprop.0 | 0x8403dda8 | .text | 95 | sdk/lib/rtl/unicode.c |
| _PsCreateSystemThread@28.constprop.0 | 0x84039ad4 | .text | 95 | ntoskrnl/ps/thread.c |
| _IopDereferenceVpbAndFree@4 | 0x8401bcfc | .text | 95 | ntoskrnl/io/iomgr/volume.c |
| _NtDeviceIoControlFile@40 | 0x840287fc | .text | 95 | ntoskrnl/io/iomgr/iofunc.c |
| _strstr | 0x8404f404 | .text | 95 | sdk/lib/crt/string/strstr.c |
| _ObReferenceProcessHandleTable@4 | 0x84032a64 | .text | 94 | ntoskrnl/ob/obhandle.c |
| _Ki386AllocateContiguousMemory@12.constprop.0 | 0x84074c24 | INIT | 93 | ntoskrnl/ke/i386/patpge.c |
| _XeNtFsControlFile@40 | 0x8404c18c | .text | 93 | ntoskrnl/xb/xbe.c |
| _RtlExtendedLargeIntegerDivide@16 | 0x8403cbf8 | .text | 93 | sdk/lib/rtl/largeint.c |
| @IofCallDriver@8 | 0x8401a79c | .text | 93 | ntoskrnl/io/iomgr/irp.c |
| _KeBoostPriorityThread@8 | 0x8401ddc8 | .text | 93 | ntoskrnl/ke/thrdobj.c |
| _KeForceResumeThread@4 | 0x8401ed00 | .text | 93 | ntoskrnl/ke/thrdobj.c |
| _NxkShaResumedPass | 0x8402fc7c | .text | 92 | ntoskrnl/xb/crypto.c |
| _NxkIdeBindInterrupt | 0x8402eb6c | .text | 92 | not established |
| _AtaChanEnableInterruptsSync | 0x840041a8 | .text | 92 | drivers/storage/ide/pciidex/fdo.c |
| _HalPutScatterGatherList@12 | 0x84015e10 | .text | 92 | hal/halx86/generic/dma.c |
| _AtaPortOnResetNotification | 0x84006520 | .text | 92 | drivers/storage/ide/atapi/portstate.c |
| _DisableWriteCache@8 | 0x8400e6b0 | .text | 92 | drivers/storage/class/disk/disk.c |
| _IoRegisterDriverReinitialization@12.constprop.0 | 0x8401a23c | .text | 92 | ntoskrnl/io/iomgr/driver.c |
| _IoRegisterBootDriverReinitialization@12.constprop.0 | 0x84074a54 | INIT | 92 | ntoskrnl/io/iomgr/driver.c |
| _NtWaitForMultipleObjectsEx@24 | 0x8402bb2c | .text | 92 | ntoskrnl/xb/xbe.c |
| _XcpSHAInit@4 | 0x84047e80 | .text | 91 | not established |
| _PataIdentifyDevice | 0x84036898 | .text | 91 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ClassInitializeSrbLookasideList@8 | 0x8400c358 | .text | 91 | drivers/storage/class/classpnp/obsolete.c |
| _RtlAppendStringToString@8 | 0x8403c344 | .text | 90 | sdk/lib/rtl/unicode.c |
| _KeSetPriorityThread@8 | 0x84020900 | .text | 90 | ntoskrnl/ke/thrdobj.c |
| __vsnwprintf | 0x8404ea84 | .text | 90 | not established |
| _GetNextCluster | 0x84015730 | .text | 89 | drivers/filesystems/vfatfs/fat.c |
| _vfatAttachFCBToFileObject | 0x8404f544 | .text | 89 | drivers/filesystems/vfatfs/fcb.c |
| _NtMakeTemporaryObject@4 | 0x84028a54 | .text | 89 | ntoskrnl/ob/oblife.c |
| _XeIoQueryFileInformation@20 | 0x8404a748 | .text | 89 | ntoskrnl/xb/xbe.c |
| _KeTestAlertThread@4 | 0x840212d4 | .text | 89 | ntoskrnl/ke/thrdobj.c |
| __swprintf | 0x8404e9d0 | .text | 89 | not established |
| _HalTranslateBusAddress@24 | 0x840160d4 | .text | 88 | hal/halx86/legacy/bussupp.c |
| _RtlpUpcaseUnicodeChar@4 | 0x8403e724 | .text | 88 | ntoskrnl/xb/nls-stubs.c |
| @XeInterlockedPopEntrySList@4 | 0x8404a254 | .text | 88 | ntoskrnl/xb/xbe.c |
| _ExpLookupHandleTableEntry@8 | 0x84013394 | .text | 87 | ntoskrnl/ex/handle.c |
| _NxMmCreateKernelStack@8 | 0x8402c9a0 | .text | 87 | ntoskrnl/xb/mm/api.c |
| _NxkPageSupplyTakeAny@4 | 0x8402f628 | .text | 87 | ntoskrnl/xb/mm/pagesupply.c |
| _IoInitializeIrp@12 | 0x84019d8c | .text | 87 | ntoskrnl/io/iomgr/irp.c |
| _sprintf | 0x8404ec80 | .text | 87 | not established |
| @ExfReleaseRundownProtectionEx@8 | 0x84012d24 | .text | 86 | ntoskrnl/ex/rundown.c |
| _BnReduce | 0x84009600 | .text | 86 | ntoskrnl/xb/crypto.c |
| @KiSwapContextEntry@8 | 0x84024c30 | .text | 86 | ntoskrnl/ke/i386/thrdini.c |
| _AtaSleep | 0x84009074 | .text | 86 | drivers/storage/ide/pciidex/pciidex.c |
| _PartMgrReadWrite@8 | 0x840366a8 | .text | 86 | drivers/storage/partmgr/partmgr.c |
| _XeRtlEnterCriticalSection@4 | 0x8404df58 | .text | 86 | not established |
| _KeSetSystemAffinityThread@4 | 0x8402095c | .text | 86 | ntoskrnl/ke/thrdobj.c |
| __vsnprintf | 0x8404ea2c | .text | 86 | not established |
| __strupr | 0x84075908 | INIT | 86 | not established |
| __snprintf | 0x840758b0 | INIT | 86 | not established |
| _NtClearEvent@4 | 0x840280b4 | .text | 85 | ntoskrnl/ex/event.c |
| _NxMmDeleteKernelStack@8 | 0x8402c9f8 | .text | 85 | ntoskrnl/xb/mm/api.c |
| _HalpWritePCIConfig@20 | 0x84017bac | .text | 85 | hal/halx86/legacy/bus/pcibus.c |
| _RtlStringCchPrintfA.lto_priv.0;_RtlStringCchPrintfA.lto_priv.1 | 0x8403d6d0 | .text | 85 | not established |
| _RtlpStringVPrintfWorkerW@20.constprop.0 | 0x8403e6cc | .text | 85 | not established |
| _RtlAnsiCharToUnicodeChar@4 | 0x8403c210 | .text | 85 | sdk/lib/rtl/unicode.c |
| _NxkEepromLoad | 0x8402e96c | .text | 84 | ntoskrnl/xb/eeprom.c |
| _SetPixel | 0x8403ea44 | .text | 84 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _HalPutDmaAdapter@4 | 0x84015dbc | .text | 84 | hal/halx86/generic/dma.c |
| __SEH3$_GetFilterResult.constprop.0 | 0x8404e870 | .text | 84 | not established |
| _InbvSolidColorFill@20.constprop.0 | 0x8401822c | .text | 84 | ntoskrnl/inbv/inbv.c |
| @ObfDereferenceObject@4 | 0x84032be8 | .text | 84 | ntoskrnl/ob/obref.c |
| _RtlUpcaseUnicodeToMultiByteN@20 | 0x8403e17c | .text | 84 | ntoskrnl/xb/nls-stubs.c |
| _XeNtCreateTimer@12 | 0x8404b91c | .text | 84 | ntoskrnl/xb/xbe.c |
| _IoBuildSynchronousFsdRequest@28 | 0x84018f50 | .text | 84 | ntoskrnl/io/iomgr/irp.c |
| _ObpReapObject@4 | 0x840353f8 | .text | 84 | ntoskrnl/ob/oblife.c |
| _NxkPageSupplyReturn@4 | 0x8402f5a4 | .text | 83 | ntoskrnl/xb/mm/pagesupply.c |
| _AddArcChild.constprop.0 | 0x84071f60 | INIT | 83 | ntoskrnl/xb/nxldr-entry.c |
| _XePsCreateSystemThread@20 | 0x8404dd0c | .text | 83 | ntoskrnl/xb/xbe.c |
| _XeNtCreateIoCompletion@16 | 0x8404b718 | .text | 83 | ntoskrnl/xb/xbe.c |
| _KeInsertDeviceQueue@8 | 0x8401f3d4 | .text | 83 | ntoskrnl/ke/devqueue.c |
| _KeIpiGenericCall@8 | 0x84074bb4 | INIT | 83 | ntoskrnl/ke/ipi.c |
| _XcpBlockCrypt@20 | 0x8404714c | .text | 82 | ntoskrnl/xb/crypto.c |
| _PataChannelIsr@8 | 0x84036704 | .text | 82 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _RtlStringCchPrintfExW.constprop.0 | 0x8403d7cc | .text | 82 | not established |
| _IoQueueThreadIrp@4 | 0x84019ec8 | .text | 82 | ntoskrnl/io/iomgr/irp.c |
| _KeRemoveDeviceQueue@4 | 0x8401fa98 | .text | 82 | ntoskrnl/ke/devqueue.c |
| _HalReadSMCTrayState@8 | 0x84015edc | .text | 81 | hal/halx86/xbox/hal.c |
| _HalEnableSystemInterrupt@12 | 0x84015944 | .text | 81 | hal/halx86/pic/pic.c |
| _AtaDeviceQueueEvent | 0x84004614 | .text | 81 | drivers/storage/ide/atapi/portstate.c |
| _XePsQueryStatistics@4 | 0x8404de90 | .text | 81 | ntoskrnl/xb/psstats.c |
| _IopFreeMiniPacket@4 | 0x8401c3a4 | .text | 81 | ntoskrnl/io/iomgr/iocomp.c |
| _NxMmIsAddressValid@4 | 0x8402cc24 | .text | 80 | ntoskrnl/xb/mm/iospace.c |
| _NxkDeriveKey.lto_priv.0 | 0x8402e91c | .text | 80 | ntoskrnl/xb/titlekeys.c |
| _KeSetPriorityProcess@8 | 0x840208b0 | .text | 80 | ntoskrnl/xb/procobj.c |
| _IsThereAChildOpened.lto_priv.0 | 0x8401db20 | .text | 80 | drivers/filesystems/vfatfs/finfo.c |
| _IoStartNextPacket@8 | 0x8401a564 | .text | 80 | ntoskrnl/io/iomgr/device.c |
| _IopUpdateOperationCount.lto_priv.0.lto_priv.0;_IopUpdateOperationCount.lto_priv.1.lto_priv.0 | 0x8401d9f0 | .text | 80 | not established |
| _KeRemoveEntryDeviceQueue@8 | 0x8401faec | .text | 80 | ntoskrnl/ke/devqueue.c |
| _RtlUpperString@8 | 0x8403e1e8 | .text | 79 | sdk/lib/rtl/unicode.c |
| _CdromReadWriteVerification@8 | 0x8400ad30 | .text | 79 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _CcPinRead@24.constprop.0 | 0x8400a194 | .text | 79 | ntoskrnl/xb/mm/cache.c |
| _XeNtReadFile@32 | 0x8404cea0 | .text | 79 | ntoskrnl/xb/xbe.c |
| _XeNtWriteFile@32 | 0x8404d21c | .text | 79 | ntoskrnl/xb/xbe.c |
| __SEH3$_Unregister | 0x8404e8d8 | .text | 79 | not established |
| _VfatGetUserBuffer | 0x84043790 | .text | 79 | drivers/filesystems/vfatfs/misc.c |
| _XdvdDispatchDeviceControl@8 | 0x84048500 | .text | 79 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _vfatSplitPathName | 0x84050fc4 | .text | 78 | drivers/filesystems/vfatfs/fcb.c |
| @KfLowerIrql@4 | 0x84022448 | .text | 78 | hal/halx86/pic/pic.c |
| _Mmi386MakeKernelPageTableGlobal | 0x84027c40 | .text | 77 | ntoskrnl/mm/i386/page.c |
| _NxRemoveRegistration | 0x8402d428 | .text | 77 | not established |
| _XeNtCreateDirectoryObject@8 | 0x8404b54c | .text | 77 | ntoskrnl/xb/xbe.c |
| _XeNtOpenDirectoryObject@8 | 0x8404c1ec | .text | 77 | ntoskrnl/xb/xbe.c |
| _XeNtOpenSymbolicLinkObject@8 | 0x8404c2c8 | .text | 77 | ntoskrnl/xb/xbe.c |
| _ObpChargeQuotaForObject@12 | 0x8403302c | .text | 77 | ntoskrnl/ob/obhandle.c |
| _wctomb | 0x84051148 | .text | 77 | not established |
| _BnDoubleMod | 0x840093e8 | .text | 76 | ntoskrnl/xb/crypto.c |
| _NxkIdeIsr@8 | 0x8402ec34 | .text | 76 | not established |
| _vfatNameHash | 0x84050874 | .text | 76 | drivers/filesystems/vfatfs/fcb.c |
| _AtaReqPortQueueListDispatchNextRequest.lto_priv.0 | 0x84008388 | .text | 76 | not established |
| _NxkIdeStartTimer.constprop.0 | 0x8402edbc | .text | 76 | not established |
| _XeIoQueryVolumeInformation@20 | 0x8404a7a4 | .text | 76 | ntoskrnl/xb/xbe.c |
| _ExInitializeReadWriteLock@4 | 0x84011ee4 | .text | 75 | ntoskrnl/xb/rwlock.c |
| _AtaReadWriteCommand | 0x84007a8c | .text | 75 | not established |
| _RtlUnicodeToMultiByteN@20 | 0x8403de08 | .text | 75 | ntoskrnl/xb/nls-stubs.c |
| _streamout_astring | 0x8404f320 | .text | 75 | sdk/lib/crt/printf/streamout.c |
| _streamout_wstring | 0x8404f3b8 | .text | 75 | sdk/lib/crt/printf/streamout.c |
| _ExMapHandleToPointer@8 | 0x84012074 | .text | 74 | ntoskrnl/ex/handle.c |
| @KiDebugHandler@16 | 0x840229fc | .text | 74 | ntoskrnl/ke/i386/traphdlr.c |
| _ExAcquireReadWriteLockExclusive@4 | 0x840110a4 | .text | 74 | ntoskrnl/xb/rwlock.c |
| _HalpGrowArray@8 | 0x8401716c | .text | 74 | hal/halx86/legacy/bus/bushndlr.c |
| _NxpPhyClearLock.lto_priv.0 | 0x8403030c | .text | 74 | hal/halx86/xbox/phy.c |
| _KeSynchronizeExecution@12 | 0x84021288 | .text | 74 | ntoskrnl/ke/i386/irqobj.c |
| _XobIsTitleType | 0x8404e5bc | .text | 74 | ntoskrnl/xb/obcreate.c |
| _IopLockFileObject.constprop.0 | 0x8401c488 | .text | 73 | not established |
| _IopLockFileObject.constprop.1 | 0x8401c4d4 | .text | 73 | not established |
| _RtlpHandleDpcStackException@16 | 0x8403e680 | .text | 73 | ntoskrnl/rtl/libsupp.c |
| _IoCreateDevice@28 | 0x84019394 | .text | 73 | ntoskrnl/io/iomgr/device.c |
| _IopDeleteIoCompletion@4 | 0x8401bc84 | .text | 73 | ntoskrnl/io/iomgr/iocomp.c |
| _KiCheckForKernelApcDelivery@0 | 0x84022760 | .text | 73 | ntoskrnl/ke/apc.c |
| _DesPermute | 0x8400e5c4 | .text | 72 | ntoskrnl/xb/crypto.c |
| _IopUpdateTransferCount.lto_priv.0;_IopUpdateTransferCount.lto_priv.1 | 0x8401da40 | .text | 72 | not established |
| _MiSetSystemCodeProtection@12 | 0x84074d48 | INIT | 72 | ntoskrnl/mm/ARM3/sysldr.c |
| _BnSubtract | 0x84009658 | .text | 71 | ntoskrnl/xb/crypto.c |
| _NxkIdeTimeout.constprop.0 | 0x8402ee08 | .text | 71 | not established |
| _XeIoStartNextPacketByKey@8 | 0x8404a84c | .text | 71 | ntoskrnl/xb/xbe.c |
| _NtUserIoApcDispatcher@12 | 0x8402bae4 | .text | 71 | not established |
| _KeInitializeQueue@8 | 0x8401f29c | .text | 71 | ntoskrnl/ke/queue.c |
| _FsRtlDoesNameContainWildCards@4 | 0x84014d1c | .text | 70 | ntoskrnl/fsrtl/name.c |
| _AllocateDevNode.isra.0 | 0x84071ff4 | INIT | 70 | ntoskrnl/xb/devtree.c |
| _XeKeInitializeApc@28 | 0x8404aabc | .text | 70 | ntoskrnl/xb/xbe.c |
| _KeInsertHeadQueue@8 | 0x8401f428 | .text | 70 | ntoskrnl/ke/queue.c |
| _NxkMmDonateHeapPages | 0x8402efbc | .text | 69 | ntoskrnl/xb/mm/contig.c |
| _KiThreadStartup@0 | 0x84024ef8 | .text | 69 | ntoskrnl/ke/i386/thrdini.c |
| _RtlInitUnicodeString@8 | 0x8403d224 | .text | 69 | sdk/lib/rtl/unicode.c |
| _XeApcRundownTrampoline@4 | 0x84049d50 | .text | 69 | ntoskrnl/xb/xbe.c |
| _XeIoDismountVolumeByName@4 | 0x8404a700 | .text | 69 | ntoskrnl/xb/xbe.c |
| _IopCleanupFailedIrp@12 | 0x8401ae70 | .text | 69 | ntoskrnl/io/iomgr/irp.c |
| _KeQueryBasePriorityThread@4 | 0x8401f678 | .text | 69 | ntoskrnl/ke/thrdobj.c |
| _KeInsertQueue@8 | 0x8401f470 | .text | 68 | ntoskrnl/ke/queue.c |
| _NxMmMapIoSpace@12 | 0x8402cc74 | .text | 67 | ntoskrnl/xb/mm/iospace.c |
| _NxkPageSupplyCanPin | 0x8402f49c | .text | 67 | not established |
| _XcHMAC@28 | 0x84046f30 | .text | 67 | not established |
| _XcBlockCryptCBC@28 | 0x84046eac | .text | 67 | not established |
| _ClassFindModePage@16.constprop.0 | 0x8400bf78 | .text | 67 | drivers/storage/class/classpnp/class.c |
| _PmChecksum.constprop.0 | 0x8403991c | .text | 67 | not established |
| _RtlMultiByteToUnicodeN@20 | 0x8403d3c8 | .text | 67 | ntoskrnl/xb/nls-stubs.c |
| _NxvFreePageAtPte | 0x840309fc | .text | 67 | ntoskrnl/xb/mm/vm.c |
| _XeNtSetTimerEx@32 | 0x8404d1d8 | .text | 67 | ntoskrnl/xb/xbe.c |
| _XeNtWriteFileGather@32 | 0x8404d26c | .text | 67 | not established |
| _RawCompletionRoutine@12 | 0x8403b1a4 | .text | 67 | ntoskrnl/io/iomgr/rawfs.c |
| _IoGetDriverObjectExtension@8 | 0x84019c10 | .text | 67 | ntoskrnl/io/iomgr/driver.c |
| @ExfReleaseRundownProtection@4 | 0x84012ce0 | .text | 66 | ntoskrnl/ex/rundown.c |
| _IdeInterrupt@0 | 0x84017f04 | .text | 66 | not established |
| _NxkIdeStartNext.constprop.0 | 0x8402ecdc | .text | 66 | not established |
| _HalWriteSMBusValue@16 | 0x8401612c | .text | 66 | ntoskrnl/xb/xbe.c |
| _RtlMapGenericMask@8 | 0x8403d384 | .text | 66 | sdk/lib/rtl/access.c |
| _wcsstr | 0x84075990 | INIT | 66 | not established |
| @ExfReleasePushLockExclusive@4 | 0x84012be0 | .text | 65 | ntoskrnl/ex/pushlock.c |
| @HalpDispatchInterrupt2ndEntry@4 | 0x84016c48 | .text | 65 | hal/halx86/pic/pic.c |
| _RtlInitAnsiString@8 | 0x8403d1e0 | .text | 65 | sdk/lib/rtl/unicode.c |
| _AtaReqGetTagForRequest | 0x84008344 | .text | 65 | not established |
| _NxvAllocRegion | 0x840306f8 | .text | 65 | ntoskrnl/xb/mm/vm.c |
| _XcpSHAUpdate@12 | 0x84047edc | .text | 64 | not established |
| _HalpPCIReadUshortType1@16 | 0x840175b4 | .text | 64 | not established |
| _HalpPCIWriteUshortType1@16 | 0x840176d4 | .text | 64 | not established |
| _HalpPCISynchronizeType1@16 | 0x84017614 | .text | 64 | hal/halx86/legacy/bus/pcibus.c |
| _RtlEqualUnicodeString@12 | 0x8403cb90 | .text | 64 | sdk/lib/rtl/unicode.c |
| _RtlEqualString@12 | 0x8403cb50 | .text | 64 | sdk/lib/rtl/unicode.c |
| _AddMd.constprop.0 | 0x84071fb4 | INIT | 64 | ntoskrnl/xb/nxldr-entry.c |
| _XeNtReadFileScatter@32 | 0x8404cef0 | .text | 64 | not established |
| _RtlImageRvaToVa@16.constprop.0 | 0x8403d1a0 | .text | 63 | sdk/lib/rtl/image.c |
| _IoAcquireRemoveLockEx@20.constprop.0 | 0x8401865c | .text | 63 | ntoskrnl/io/iomgr/remlock.c |
| _MmAllocateContiguousMemorySpecifyCache@32.constprop.0 | 0x84026a78 | .text | 63 | ntoskrnl/mm/ARM3/contmem.c |
| _IoReuseIrp@8.constprop.0 | 0x8401a354 | .text | 63 | ntoskrnl/io/iomgr/irp.c |
| _XeRtlTryEnterCriticalSection@4 | 0x8404e058 | .text | 63 | not established |
| _ExAllocatePoolWithQuotaTag@12 | 0x84011564 | .text | 63 | ntoskrnl/xb/mm/pool.c |
| _IoAllocateWorkItem@4 | 0x840189c4 | .text | 63 | ntoskrnl/io/iomgr/iowork.c |
| _IoStartTimer@4 | 0x8401a62c | .text | 63 | ntoskrnl/io/iomgr/iotimer.c |
| _ExDereferenceCallBackBlock@8 | 0x84011bf0 | .text | 62 | ntoskrnl/ex/callback.c |
| _XcpDESKeyParity@8 | 0x840472a4 | .text | 62 | ntoskrnl/xb/crypto.c |
| _HalpPCIReadUcharType1@16 | 0x84017534 | .text | 62 | not established |
| _HalpPCIReadUlongType1@16 | 0x84017574 | .text | 62 | not established |
| _HalpPCIWriteUcharType1@16 | 0x84017654 | .text | 62 | not established |
| _HalpPCIWriteUlongType1@16 | 0x84017694 | .text | 62 | not established |
| _HalpHardwareInterruptLevel2 | 0x84017414 | .text | 62 | hal/halx86/pic/pic.c |
| _IopUnlockFileObject.lto_priv.0.lto_priv.0;_IopUnlockFileObject.lto_priv.1.lto_priv.0;_IopUnlockFileObject.lto_priv.2;_IopUnlockFileObject.lto_priv.3.lto_priv.0 | 0x8401d9b0 | .text | 62 | not established |
| _KeBugCheckUnicodeToAnsi@12 | 0x8401de84 | .text | 62 | ntoskrnl/ke/bug.c |
| _ExpAllocateTablePagedPool@8 | 0x8401308c | .text | 61 | ntoskrnl/ex/handle.c |
| @ExReleaseFastMutex@4 | 0x84012414 | .text | 61 | ntoskrnl/ex/fmutex.c |
| _AtaReqPreparePrdTable@16 | 0x840083d4 | .text | 61 | drivers/storage/ide/atapi/scsi.c |
| _RtlpFreeMemory@8 | 0x8403e620 | .text | 61 | ntoskrnl/rtl/libsupp.c |
| _IoGetAttachedDeviceReference@4 | 0x84019ba0 | .text | 61 | ntoskrnl/io/iomgr/device.c |
| _IopWorkItemExCallback@8 | 0x8401dab4 | .text | 60 | not established |
| _CleanupTransferPacketToWorkingSetSizeWorker@12 | 0x8400e0c0 | .text | 60 | drivers/storage/class/classpnp/xferpkt.c |
| _NxppSetRange | 0x8403068c | .text | 60 | ntoskrnl/xb/mm/poolpages.c |
| _NxcLookupBlock | 0x8402e3d8 | .text | 60 | ntoskrnl/xb/mm/cache.c |
| _NxvInsertRegion | 0x84030a40 | .text | 60 | ntoskrnl/xb/mm/vm.c |
| _ExpFreeLowLevelTable@8 | 0x840132cc | .text | 59 | ntoskrnl/ex/handle.c |
| _XcpSHAFinal@8 | 0x84047e44 | .text | 59 | not established |
| _RtlCopyString@8 | 0x8403c834 | .text | 59 | sdk/lib/rtl/unicode.c |
| _NxpPhyWaitForLinkUp | 0x84030464 | .text | 59 | hal/halx86/xbox/phy.c |
| _NxPhyGetLinkState@4 | 0x8402cf30 | .text | 59 | hal/halx86/xbox/phy.c |
| _AtaPortSignalWorkerThread | 0x84006b60 | .text | 59 | drivers/storage/ide/atapi/portstate.c |
| _WriteToSMBus.constprop.0.isra.0 | 0x84046684 | .text | 59 | not established |
| _BusTranslate@24 | 0x8400999c | .text | 59 | ntoskrnl/xb/devtree.c |
| @XobDereferenceObject@4 | 0x8404e55c | .text | 59 | ntoskrnl/xb/obcreate.c |
| _PataIssueSoftwareReset | 0x840369a0 | .text | 58 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ClassReleaseRemoveLock@8 | 0x8400d2d4 | .text | 58 | not established |
| _ObpDeferObjectDeletion@4 | 0x84033814 | .text | 58 | ntoskrnl/ob/obref.c |
| _XeIoSetIoCompletion@20 | 0x8404a7f0 | .text | 58 | ntoskrnl/xb/xbe.c |
| _NxpAllocFailed | 0x84030114 | .text | 58 | ntoskrnl/xb/mm/pool.c |
| _ExAllocateFromNPagedLookasideList | 0x840114ec | .text | 57 | not established |
| @HalRequestSoftwareInterrupt@4 | 0x84016070 | .text | 57 | hal/halx86/pic/pic.c |
| _CcMapData@24.constprop.0 | 0x8400a158 | .text | 57 | ntoskrnl/xb/mm/cache.c |
| _NxkSetDevNodeState.constprop.0 | 0x84074efc | INIT | 57 | ntoskrnl/xb/devnode.c |
| _PsTerminateSystemThread@4 | 0x84039d64 | .text | 57 | ntoskrnl/ps/kill.c |
| _ExAllocateFromNPagedLookasideList.lto_priv.0;_ExAllocateFromNPagedLookasideList.lto_priv.1 | 0x84011528 | .text | 57 | not established |
| _IoDetachDevice@4 | 0x840196a0 | .text | 57 | ntoskrnl/io/iomgr/device.c |
| @ExAcquireRundownProtectionCacheAware@4 | 0x840114b4 | .text | 56 | ntoskrnl/ex/rundown.c |
| _IdeStart@8 | 0x84017f80 | .text | 56 | not established |
| _NxkEepromStore | 0x8402eb34 | .text | 56 | ntoskrnl/xb/eeprom.c |
| _vfatDestroyCCB | 0x8404f650 | .text | 56 | drivers/filesystems/vfatfs/fcb.c |
| _AtaCopyIdStringSafe | 0x84004204 | .text | 56 | drivers/storage/ide/atapi/enum.c |
| _ReadfromSMBus.constprop.0.isra.0 | 0x8403c000 | .text | 56 | not established |
| _XeInterruptBindNative.constprop.0 | 0x8404a318 | .text | 56 | not established |
| _XeHalGetInterruptVector@8 | 0x84049f9c | .text | 56 | ntoskrnl/xb/xbe.c |
| _XeRtlLeaveCriticalSection@4 | 0x8404dff8 | .text | 56 | not established |
| _MmLockUnlockPhysicalPage@8 | 0x84027430 | .text | 55 | ntoskrnl/xb/mm/api.c |
| _XcUpdateCrypto@8 | 0x840470ec | .text | 55 | ntoskrnl/xb/crypto.c |
| _HalpXboxSmBusReadByte | 0x84017c9c | .text | 55 | hal/halx86/xbox/smbus.c |
| _IopGetFileMode | 0x8401c3f8 | .text | 55 | ntoskrnl/io/iomgr/iofunc.c |
| _NxkMmClearPersistence | 0x8402ef84 | .text | 54 | not established |
| _RtlFreeAnsiString@4 | 0x8403cee4 | .text | 54 | sdk/lib/rtl/unicode.c |
| _RtlFreeUnicodeString@4 | 0x8403cf1c | .text | 54 | sdk/lib/rtl/unicode.c |
| _RtlStringCbPrintfW.lto_priv.0.lto_priv.0;_RtlStringCbPrintfW.lto_priv.1.lto_priv.0;_RtlStringCbPrintfW.lto_priv.2.lto_priv.0;_RtlStringCbPrintfW.lto_priv.3.lto_priv.0;_RtlStringCbPrintfW.lto_priv.4.lto_priv.0 | 0x8403d698 | .text | 54 | not established |
| _NtSignalAndWaitForSingleObjectEx@20 | 0x8402ba30 | .text | 54 | ntoskrnl/xb/xbe.c |
| _IoQueueWorkItem@16 | 0x84019f1c | .text | 54 | ntoskrnl/io/iomgr/iowork.c |
| @ExfInterlockedInsertTailList@12 | 0x84012ab0 | .text | 53 | ntoskrnl/ex/interlocked.c |
| _NxkKdpStub@24.lto_priv.0 | 0x8402ef4c | .text | 53 | ntoskrnl/xb/kd-release-stubs.c |
| _XcModExp@20 | 0x84046f9c | .text | 53 | not established |
| _XcBlockCrypt@20 | 0x84046e74 | .text | 53 | not established |
| _ClassAddDevice@8 | 0x8400adc8 | .text | 53 | drivers/storage/class/classpnp/class.c |
| _HalpGetSystemInterruptVector@24 | 0x84017134 | .text | 53 | hal/halx86/legacy/bus/sysbus.c |
| _HalBeginSystemInterrupt@12 | 0x840158c0 | .text | 53 | hal/halx86/pic/pic.c |
| @HalpLookupHandler@16 | 0x84017454 | .text | 53 | hal/halx86/legacy/bus/bushndlr.c |
| _XeKeDisconnectInterrupt@4 | 0x8404aa78 | .text | 53 | ntoskrnl/xb/interrupt.c |
| _KiSuspendThread@12 | 0x84024bf8 | .text | 53 | ntoskrnl/ke/thrdobj.c |
| @ExReleaseRundownProtectionCacheAware@4 | 0x84012684 | .text | 52 | ntoskrnl/ex/rundown.c |
| _NxMmAllocateContiguousMemory@4 | 0x8402c6f0 | .text | 52 | ntoskrnl/xb/mm/contig.c |
| _HalDisableSystemInterrupt@8 | 0x84015908 | .text | 52 | hal/halx86/pic/pic.c |
| _RtlStringCchPrintfW.lto_priv.0;_RtlStringCchPrintfW.lto_priv.1;_RtlStringCchPrintfW.lto_priv.2 | 0x8403d820 | .text | 52 | not established |
| _RtlOemToUnicodeN@20 | 0x8403d518 | .text | 52 | ntoskrnl/xb/nls-stubs.c |
| _RtlUnicodeToOemN@20 | 0x8403de68 | .text | 52 | ntoskrnl/xb/nls-stubs.c |
| __SEH3$_FilterFunction.2 | 0x8404e6e4 | .text | 52 | not established |
| _NxvPteToProtect.lto_priv.0 | 0x84030af0 | .text | 52 | ntoskrnl/xb/mm/vm.c |
| _RtlImageNtHeader@4 | 0x8403d0bc | .text | 52 | sdk/lib/rtl/image.c |
| _XeObMakeTemporaryObject@4 | 0x8404d770 | .text | 52 | ntoskrnl/xb/xbe.c |
| _XeNtAllocateVirtualMemory@20 | 0x8404b518 | .text | 52 | ntoskrnl/xb/xbe.c |
| @ExfInterlockedRemoveHeadList@8 | 0x84012ae8 | .text | 51 | ntoskrnl/ex/interlocked.c |
| @XbExfInterlockedInsertHeadList@8 | 0x840466c0 | .text | 51 | ntoskrnl/xb/exflist.c |
| @XbExfInterlockedInsertTailList@8 | 0x840466f4 | .text | 51 | ntoskrnl/xb/exflist.c |
| @XbExfInterlockedRemoveHeadList@4 | 0x84046728 | .text | 51 | ntoskrnl/xb/exflist.c |
| _XeNtQueryEvent@8 | 0x8404ca2c | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryMutant@8 | 0x8404cb90 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQuerySemaphore@8 | 0x8404cbc4 | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryTimer@8 | 0x8404ccac | .text | 51 | ntoskrnl/xb/xbe.c |
| _XeNtQueryIoCompletion@8 | 0x8404cb5c | .text | 51 | ntoskrnl/xb/xbe.c |
| _XepDecommitRange | 0x8404e528 | .text | 51 | ntoskrnl/xb/xbe.c |
| _KeBugCheckEx@20 | 0x8401de50 | .text | 51 | ntoskrnl/ke/bug.c |
| _KeSetTimer@16 | 0x84020e94 | .text | 51 | ntoskrnl/ke/timerobj.c |
| _KiReadyThread@4 | 0x840245d4 | .text | 50 | ntoskrnl/ke/thrdschd.c |
| _XeAllocTls.lto_priv.0 | 0x84049ca8 | .text | 49 | ntoskrnl/xb/xbe.c |
| _IoAttachDeviceToDeviceStackSafe@12 | 0x84018a2c | .text | 48 | ntoskrnl/io/iomgr/device.c |
| _IsDotOrDotDot | 0x8401daf0 | .text | 48 | drivers/filesystems/vfatfs/string.c |
| _ClassSignalCompletion@12 | 0x8400d9dc | .text | 48 | drivers/storage/class/classpnp/class.c |
| _AtaPdoCompletionRoutine@12 | 0x840061d4 | .text | 48 | drivers/storage/ide/atapi/pdo.c |
| _RtlClearAllBits@4 | 0x84074fe8 | INIT | 48 | sdk/lib/rtl/bitmap.c |
| _IopSynchronousCompletion@12 | 0x8401d84c | .text | 48 | ntoskrnl/io/iomgr/irp.c |
| @KefAcquireSpinLockAtDpcLevel@4;@KefReleaseSpinLockFromDpcLevel@4 | 0x84022418 | .text | 48 | hal/halx86/generic/spinlock.c;ntoskrnl/ke/spinlock.c |
| __invalid_parameter | 0x8407586c | INIT | 48 | not established |
| _IdeTimeout@0 | 0x84017fb8 | .text | 47 | not established |
| _PmSet.lto_priv.0 | 0x84039984 | .text | 47 | not established |
| _ClassGlobalDispatch@8 | 0x8400c0ec | .text | 47 | drivers/storage/class/classpnp/dispatch.c |
| _ClassAcquireRemoveLockEx@16 | 0x8400ad98 | .text | 47 | not established |
| _VidCleanUp@0 | 0x840757b0 | INIT | 47 | drivers/base/bootvid/i386/xbox/bootvid.c |
| _FsRtlPostPagingFileStackOverflow@12.constprop.0 | 0x8401516c | .text | 47 | ntoskrnl/fsrtl/stackovf.c |
| _NxppTestRange | 0x840306c8 | .text | 47 | ntoskrnl/xb/mm/poolpages.c |
| _NextCluster | 0x84027ec8 | .text | 47 | drivers/filesystems/vfatfs/rw.c |
| _KeLeaveCriticalRegion@0 | 0x8401f5d8 | .text | 47 | ntoskrnl/ke/apc.c |
| _KeInitializeTimerEx@8 | 0x8401f32c | .text | 47 | ntoskrnl/ke/timerobj.c |
| @KiAcquireFastMutex@4 | 0x840224a4 | .text | 47 | ntoskrnl/ke/wait.c |
| _memcmp | 0x8404eb6c | .text | 47 | not established |
| _towlower | 0x8404f464 | .text | 47 | not established |
| @ExAcquireFastMutex@4 | 0x84011074 | .text | 46 | ntoskrnl/ex/fmutex.c |
| @ExfTryToWakePushLock@4 | 0x84012d7c | .text | 46 | ntoskrnl/ex/pushlock.c |
| _ExpDeleteMutant@4 | 0x840130cc | .text | 46 | ntoskrnl/ex/mutant.c |
| _NxkPageSupplySetOwner | 0x8402f5f8 | .text | 46 | ntoskrnl/xb/mm/pagesupply.c |
| _AtaReqStartCompletionDpc | 0x840088b8 | .text | 46 | drivers/storage/ide/atapi/scsi.c |
| _PciCfgWrite16 | 0x84074f38 | INIT | 46 | ntoskrnl/xb/pci.c |
| __SEH3$_C_except_handler | 0x8404e62c | .text | 46 | not established |
| __SEH3$_FinallyFunction.7 | 0x8404e840 | .text | 46 | not established |
| @XeObfDereferenceObject@4 | 0x8404db88 | .text | 46 | ntoskrnl/xb/xbe.c |
| _VfatStackOverflowRead@8 | 0x84045474 | .text | 46 | drivers/filesystems/vfatfs/rw.c |
| _ExInterlockedAddLargeInteger@16 | 0x84012008 | .text | 45 | ntoskrnl/ex/interlocked.c |
| _FsRtlNotifyUninitializeSync@4 | 0x8401513c | .text | 45 | ntoskrnl/fsrtl/notify.c |
| _IdeTimerDpc@16 | 0x84017fe8 | .text | 45 | not established |
| _PciRead | 0x84039040 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c |
| _PciWrite | 0x84039070 | .text | 45 | drivers/storage/ide/pciidex/pciidex.c |
| _AtaPortCompleteInternalRequest | 0x84006204 | .text | 45 | drivers/storage/ide/atapi/portstate.c |
| _FsRtlPostStackOverflow@12.constprop.0 | 0x8401519c | .text | 45 | ntoskrnl/fsrtl/stackovf.c |
| _ObReferenceObjectByPointer@16 | 0x84032a08 | .text | 45 | ntoskrnl/ob/obref.c |
| _PciCfgWrite32 | 0x84037538 | .text | 45 | ntoskrnl/xb/pci.c |
| _NxHalEnableSystemInterrupt@8 | 0x8402c6c0 | .text | 45 | ntoskrnl/xb/xbe.c |
| @XeObfReferenceObject@4 | 0x8404dbb8 | .text | 45 | ntoskrnl/xb/xbe.c |
| _ObDereferenceProcessHandleTable@4 | 0x8403151c | .text | 45 | ntoskrnl/ob/obhandle.c |
| _NxkPageSupplyIsPinned | 0x8402f504 | .text | 44 | not established |
| _HalFreeCommonBuffer@24 | 0x84015a6c | .text | 44 | hal/halx86/generic/dma.c |
| _IopDereferenceDeviceObject@8.constprop.0 | 0x8401bcd0 | .text | 44 | ntoskrnl/io/iomgr/device.c |
| _PsExitSpecialApc@20 | 0x84039b34 | .text | 44 | ntoskrnl/ps/kill.c |
| _RtlSprintf | 0x8403d600 | .text | 44 | ntoskrnl/xb/rtlprintf.c |
| _XeIoStartPacket@12 | 0x8404a894 | .text | 44 | ntoskrnl/xb/xbe.c |
| _BnCompare | 0x840093bc | .text | 43 | ntoskrnl/xb/crypto.c |
| _PataPrepareIo | 0x84036c24 | .text | 43 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _AtaCtrlCallStartController | 0x8400428c | .text | 43 | drivers/storage/ide/pciidex/fdo.c |
| _AtaPortMarkDeviceFailed | 0x8400642c | .text | 43 | drivers/storage/ide/atapi/portstate.c |
| _NxkIdeInitializeCompletion.constprop.0 | 0x84074ed0 | INIT | 43 | not established |
| @IopInterlockedIncrementUlong@8.constprop.0 | 0x8401c438 | .text | 43 | ntoskrnl/io/iomgr/volume.c |
| _IoReleaseRemoveLockEx@12.constprop.0 | 0x8401a2b0 | .text | 43 | ntoskrnl/io/iomgr/remlock.c |
| @ObReferenceObjectSafe@4 | 0x84032a38 | .text | 43 | ntoskrnl/ob/obref.c |
| _RtlSnprintf | 0x8403d5d4 | .text | 43 | ntoskrnl/xb/rtlprintf.c |
| _XeRtlInitializeCriticalSection@4 | 0x8404dfcc | .text | 43 | not established |
| _IoIsOperationSynchronous@4 | 0x84019e98 | .text | 43 | drivers/filesystems/vfatfs/misc.c;ntoskrnl/io/iomgr/irp.c |
| _KeResetEvent@4 | 0x84020258 | .text | 43 | ntoskrnl/ke/eventobj.c |
| _InbvAcquireLock@0 | 0x84018018 | .text | 42 | ntoskrnl/inbv/inbv.c |
| _IdeNext@0 | 0x84017f48 | .text | 42 | not established |
| _AtaPortTimeout | 0x84006b9c | .text | 42 | drivers/storage/ide/atapi/portstate.c |
| __SEH3$_CallFinally.constprop.0 | 0x8404e65c | .text | 42 | not established |
| _KeReleaseMutex@8.constprop.0 | 0x8401f954 | .text | 42 | ntoskrnl/ke/mutex.c |
| _PciCfgAddress.lto_priv.0 | 0x8403750c | .text | 42 | ntoskrnl/xb/pci.c |
| _IopWorkItemCallback@4 | 0x8401da88 | .text | 42 | ntoskrnl/io/iomgr/iowork.c |
| _RtlVsprintf | 0x8403e268 | .text | 41 | ntoskrnl/xb/rtlprintf.c |
| _vfatDirEntryGetFirstCluster | 0x8404f710 | .text | 41 | drivers/filesystems/vfatfs/direntry.c |
| _KeInitializeMutex@8 | 0x8401f270 | .text | 41 | ntoskrnl/ke/mutex.c |
| _HalpXboxSmBusWriteByte | 0x84017dcc | .text | 40 | hal/halx86/xbox/smbus.c |
| _HalReturnToFirmware@4 | 0x840160ac | .text | 40 | hal/halx86/xbox/reboot.c |
| @KiSystemFatalException@8 | 0x84024ed0 | .text | 40 | ntoskrnl/ke/i386/exp.c |
| _RtlVsnprintf | 0x8403e240 | .text | 40 | ntoskrnl/xb/rtlprintf.c |
| _AuxDup.lto_priv.0 | 0x84072258 | INIT | 40 | ntoskrnl/xb/nxldr-entry.c |
| _KeSetDisableBoostThread@8 | 0x840206bc | .text | 40 | ntoskrnl/ke/thrdobj.c |
| @KiUnwaitThread@12 | 0x84026544 | .text | 40 | ntoskrnl/ke/wait.c |
| _streamout_char | 0x8404f390 | .text | 40 | sdk/lib/crt/printf/streamout.c |
| _XcSHAUpdate@12 | 0x840470c4 | .text | 39 | not established |
| _XcRC4Key@12 | 0x84047064 | .text | 39 | not established |
| _XcRC4Crypt@12 | 0x8404703c | .text | 39 | not established |
| _XcPKEncPublic@12 | 0x84046ffc | .text | 39 | not established |
| _XcPKDecPrivate@12 | 0x84046fd4 | .text | 39 | not established |
| _XcVerifyPKCS1Signature@12 | 0x84047124 | .text | 39 | not established |
| _XcKeyTable@12 | 0x84046f74 | .text | 39 | not established |
| _VfatAcquireForCcFlush@8.lto_priv.0 | 0x8403fa68 | .text | 39 | drivers/filesystems/vfatfs/fastio.c |
| _VfatAcquireForLazyWrite@8 | 0x8403fa90 | .text | 39 | drivers/filesystems/vfatfs/fastio.c |
| _ExFreeToNPagedLookasideList | 0x84011e28 | .text | 39 | not established |
| _HalpXboxBlacklistedPCISlot | 0x84017c04 | .text | 39 | hal/halx86/legacy/bus/pcibus.c |
| _AtaReqCompletionDpc@16 | 0x84007df4 | .text | 39 | drivers/storage/ide/atapi/scsi.c |
| _IoGetDmaAdapter@12.constprop.0 | 0x84019be8 | .text | 39 | ntoskrnl/xb/pnpstubs.c |
| _IoInitializeRemoveLockEx@20.constprop.0 | 0x84019de4 | .text | 39 | ntoskrnl/io/iomgr/remlock.c |
| _BusDriverEntryStub@8.lto_priv.0 | 0x8400978c | .text | 39 | ntoskrnl/xb/devtree.c |
| __SEH3$_FilterFunction.19 | 0x8404e6bc | .text | 39 | not established |
| @ObDereferenceObjectEx@8 | 0x840314f4 | .text | 39 | ntoskrnl/ob/obref.c |
| _RtlpAllocateMemory@8 | 0x8403e414 | .text | 39 | ntoskrnl/rtl/libsupp.c |
| _ExFreeToNPagedLookasideList.lto_priv.0;_ExFreeToNPagedLookasideList.lto_priv.1 | 0x84011e50 | .text | 39 | not established |
| _KeAcquireInterruptSpinLock@4 | 0x8401dc7c | .text | 39 | ntoskrnl/ke/spinlock.c |
| _KeBugCheck@4 | 0x8401de28 | .text | 39 | ntoskrnl/ke/bug.c |
| _AtaCopyIdStringUnsafe | 0x8400423c | .text | 38 | drivers/storage/ide/atapi/enum.c |
| _DiskBootDriverReinit@12 | 0x8400ea60 | .text | 38 | drivers/storage/class/disk/disk.c |
| _BusGetDmaAdapter@12 | 0x84009838 | .text | 38 | ntoskrnl/xb/devtree.c |
| _ObpDeleteSymbolicLink@4 | 0x84033d94 | .text | 38 | ntoskrnl/ob/oblink.c |
| _RtlExtendedIntegerMultiply@12 | 0x8403cbd0 | .text | 38 | sdk/lib/rtl/largeint.c |
| _XeExAllocatePool@4 | 0x84049e90 | .text | 38 | ntoskrnl/xb/xbe.c |
| _KeQuerySystemTime@4 | 0x8401f7c4 | .text | 38 | ntoskrnl/ke/clock.c |
| _DefaultQueryInfoBufferCheck.lto_priv.0 | 0x8400e194 | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.1 | 0x8400e1bc | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.2 | 0x8400e1e4 | .text | 37 | not established |
| _DefaultQueryInfoBufferCheck.lto_priv.3 | 0x8400e20c | .text | 37 | not established |
| _IoAttachDeviceToDeviceStack@8 | 0x84018a04 | .text | 37 | ntoskrnl/io/iomgr/device.c |
| _IdeFinish@0 | 0x84017e40 | .text | 37 | not established |
| _AtaCtrlAbortChannel | 0x84004264 | .text | 37 | drivers/storage/ide/pciidex/fdo.c |
| @KeInitializeGuardedMutex@4.constprop.0 | 0x8401f1bc | .text | 37 | ntoskrnl/ke/gmutex.c |
| _NxHalDisableSystemInterrupt@4 | 0x8402c698 | .text | 37 | ntoskrnl/xb/xbe.c |
| _XeExAllocatePoolWithTag@8 | 0x84049eb8 | .text | 37 | ntoskrnl/xb/xbe.c |
| _DefaultQueryInfoBufferCheck | 0x8400e16c | .text | 37 | not established |
| _KeInitializeSemaphore@12 | 0x8401f2e4 | .text | 37 | ntoskrnl/ke/semphobj.c |
| @ExfAcquireRundownProtection@4 | 0x84012a6c | .text | 36 | ntoskrnl/ex/rundown.c |
| _xHalTranslateBusAddress@24 | 0x84051a04 | .text | 36 | ntoskrnl/fstub/halstub.c |
| _NxMmGetPhysicalAddress@4 | 0x8402cc00 | .text | 36 | ntoskrnl/xb/mm/iospace.c |
| _XbExpBugCheck | 0x8404675c | .text | 36 | not established |
| _streamout_char | 0x8404f36c | .text | 36 | sdk/lib/crt/printf/streamout.c |
| _I2CTransmitByteGetReturn.lto_priv.0;_I2CTransmitByteGetReturn.lto_priv.1 | 0x84017df4 | .text | 35 | not established |
| _AtaReqDeviceQueueRemoveEntry | 0x840080c4 | .text | 35 | not established |
| _NxvFindRegion | 0x840309d8 | .text | 35 | ntoskrnl/xb/mm/vm.c |
| _XobIsTitleObject | 0x8404e598 | .text | 35 | ntoskrnl/xb/obcreate.c |
| _ObpValidateAccessMask@4 | 0x8403556c | .text | 35 | ntoskrnl/ob/obhandle.c |
| _NxkPageSupplyIsFree | 0x8402f4e0 | .text | 34 | ntoskrnl/xb/mm/pagesupply.c |
| @HaliReferenceHandlerForBus@8 | 0x840161a0 | .text | 34 | hal/halx86/legacy/bus/bushndlr.c |
| _XdvdDispatchWrite@8 | 0x84049438 | .text | 34 | drivers/filesystems/xdvdfs/xdvdfs.c |
| _IopInvalidDeviceRequest@8 | 0x8401c464 | .text | 34 | ntoskrnl/io/iomgr/driver.c |
| _KeInitializeEvent@12 | 0x8401f180 | .text | 34 | ntoskrnl/ke/eventobj.c |
| _ExSystemTimeToLocalTime@8 | 0x840127f0 | .text | 33 | ntoskrnl/ex/time.c |
| _PmHash.lto_priv.0 | 0x84039960 | .text | 33 | not established |
| _xbv_malloc.lto_priv.0;_xbv_malloc.lto_priv.1;_xbv_malloc.lto_priv.2;_xbv_malloc.lto_priv.3 | 0x84051a4c | .text | 33 | not established |
| _KeFlushEntireTb@8 | 0x8401ec48 | .text | 33 | ntoskrnl/ke/i386/cpu.c |
| _KeReleaseInterruptSpinLock@8 | 0x8401f828 | .text | 33 | ntoskrnl/ke/spinlock.c |
| _iswctype | 0x8404eae0 | .text | 33 | sdk/lib/crt/string/iswctype_nt.c |
| _ExLocalTimeToSystemTime@8 | 0x84012054 | .text | 32 | ntoskrnl/ex/time.c |
| @HalExamineMBR@16.constprop.0 | 0x84015a4c | .text | 32 | ntoskrnl/fstub/disksup.c |
| _ExSizeOfRundownProtectionCacheAware@0 | 0x840127d0 | .text | 31 | ntoskrnl/ex/rundown.c |
| _XcSHAFinal@8 | 0x8404708c | .text | 31 | not established |
| _XcDESKeyParity@8 | 0x84046f10 | .text | 31 | not established |
| _XcCryptService@8 | 0x84046ef0 | .text | 31 | not established |
| _NxkIdeResetComplete | 0x8402ec80 | .text | 31 | not established |
| _PataEnumerateChannel | 0x84036878 | .text | 31 | drivers/storage/ide/pciidex/chipset/pata_hw.c |
| _ForwardIrpAndForget@8 | 0x84014c38 | .text | 31 | drivers/storage/partmgr/utils.c |
| _RtlpGetStackLimits@8 | 0x8403e660 | .text | 31 | ntoskrnl/rtl/libsupp.c |
| __SEH3$_FilterFunction.3 | 0x8404e76c | .text | 31 | not established |
| __SEH3$_FilterFunction.8 | 0x8404e808 | .text | 31 | not established |
| _RtlClearBit@8 | 0x8403c638 | .text | 31 | sdk/lib/rtl/bitmap.c |
| _IoFreeWorkItem@4 | 0x84019b80 | .text | 31 | ntoskrnl/io/iomgr/iowork.c |
| _KeUnstackDetachProcess@4 | 0x840215e4 | .text | 31 | ntoskrnl/ke/procobj.c |
| _NxkIdeSetHardwareIsr | 0x8402eca0 | .text | 30 | not established |
| _vfatFCBIsRoot | 0x8404f8dc | .text | 30 | drivers/filesystems/vfatfs/fcb.c |
| _HalpSetTimerRollOver@4 | 0x840179f0 | .text | 30 | hal/halx86/generic/timer.c |
| _HalpPCIReleaseSynchronzationType1@8 | 0x840175f4 | .text | 30 | hal/halx86/legacy/bus/pcibus.c |
| @KeAcquireQueuedSpinLock@4 | 0x8401dca4 | .text | 30 | hal/halx86/generic/spinlock.c |
| _ObDereferenceObjectDeferDelete@4 | 0x840314d4 | .text | 30 | ntoskrnl/ob/obref.c |
| _XeIoAllocateIrp@4 | 0x8404a3d8 | .text | 30 | ntoskrnl/xb/xbe.c |
| _KeInitializeDpc@12 | 0x8401f160 | .text | 30 | ntoskrnl/ke/dpc.c |
| @ExfInterlockedCompareExchange64@12 | 0x84012a90 | .text | 29 | ntoskrnl/ex/interlocked.c |
| _PmBit.lto_priv.0 | 0x840398fc | .text | 29 | not established |
| _ClassDispatchUnimplemented@8 | 0x8400bf58 | .text | 29 | not established |
| _HalpGetAdapterMaximumPhysicalAddress@4 | 0x84016d0c | .text | 29 | hal/halx86/generic/dma.c |
| @KeReleaseQueuedSpinLock@8 | 0x8401f980 | .text | 29 | hal/halx86/generic/spinlock.c |
| _ObCloseHandle@8.constprop.0 | 0x84030b24 | .text | 29 | ntoskrnl/ob/obhandle.c |
| _PdoDispatchDefault@8 | 0x840390a0 | .text | 29 | ntoskrnl/xb/devtree.c |
| _XeIoStartNextPacket@4 | 0x8404a82c | .text | 29 | ntoskrnl/xb/xbe.c |
| _ExFreePool@4 | 0x84011d18 | .text | 29 | ntoskrnl/xb/mm/pool.c |
| _KeInitializeTimer@4 | 0x8401f30c | .text | 29 | ntoskrnl/ke/timerobj.c |
| _NtClose@4 | 0x8402810c | .text | 29 | ntoskrnl/ob/obhandle.c |
| _NxkIdeSetTimeout | 0x8402ecc0 | .text | 28 | not established |
| _AtaReqFreezeQueue | 0x84008328 | .text | 28 | drivers/storage/ide/atapi/scsi.c |
| _ExIsResourceAcquiredExclusiveLite@4 | 0x84012038 | .text | 27 | ntoskrnl/ex/resource.c |
| _InbvReleaseLock@0 | 0x84018210 | .text | 27 | ntoskrnl/inbv/inbv.c |
| _ExUnlockHandleTableEntry@8 | 0x84012880 | .text | 27 | ntoskrnl/ex/handle.c |
| _XdvdDispatchCleanup@8.lto_priv.0 | 0x8404819c | .text | 27 | not established |
| _XeRtlEnterCriticalSectionAndRegion@4 | 0x8404dfb0 | .text | 27 | not established |
| _XeRtlLeaveCriticalSectionAndRegion@4 | 0x8404e030 | .text | 27 | not established |
| _RawShutdown@8 | 0x8403bcac | .text | 27 | ntoskrnl/io/iomgr/rawfs.c |
| _KeSetTimeIncrement@8 | 0x84074c08 | INIT | 27 | ntoskrnl/ke/clock.c |
| _isspace | 0x84075974 | INIT | 27 | not established |
| @KeAcquireInStackQueuedSpinLockRaiseToSynch@8 | 0x8401dc60 | .text | 26 | hal/halx86/generic/spinlock.c |
| _HalWriteSMCScratchRegister@4 | 0x84016170 | .text | 26 | ntoskrnl/xb/xbe.c |
| _KeQueryInterruptTime@0 | 0x8401f6c0 | .text | 26 | ntoskrnl/ke/clock.c |
| _DesBit | 0x8400e2d0 | .text | 25 | ntoskrnl/xb/crypto.c |
| _PmImageBytes | 0x84074f68 | INIT | 25 | not established |
| _RtlTestBit@8.constprop.0 | 0x8403d854 | .text | 25 | sdk/lib/rtl/bitmap.c |
| _IopFreeIrpKernelApc@20 | 0x8401c388 | .text | 25 | ntoskrnl/io/iomgr/irp.c |
| _IopAbortIrpKernelApc@4 | 0x8401ac34 | .text | 25 | ntoskrnl/io/iomgr/irp.c |
| _CdromStartDevice@4 | 0x8400ad80 | .text | 24 | drivers/storage/class/nxcdrom/nxcdrom.c |
| _PdoDispatchPower@8 | 0x8403933c | .text | 24 | ntoskrnl/xb/devtree.c |
| @IoGetPagingIoPriority@4 | 0x84019c54 | .text | 24 | ntoskrnl/io/iomgr/irp.c |
| _IoSetHardErrorOrVerifyDevice@8 | 0x8401a394 | .text | 24 | ntoskrnl/io/iomgr/util.c |
| @KeInitializeGate@4 | 0x8401f1a4 | .text | 24 | ntoskrnl/ke/gate.c |
| _XcSHAInit@4 | 0x840470ac | .text | 23 | not established |
| _XcPKGetKeyLen@4 | 0x84047024 | .text | 23 | not established |
| _VfatReleaseForCcFlush@8.lto_priv.0 | 0x84044d30 | .text | 23 | drivers/filesystems/vfatfs/fastio.c |
| __SEH3$_FilterFunction.6 | 0x8404e7cc | .text | 23 | not established |
| __SEH3$_FilterFunction.4 | 0x8404e79c | .text | 23 | not established |
| _XeDbgPrompt@12 | 0x84049d98 | .text | 23 | not established |
| _AtaStorageNotificationWorker@8 | 0x840090cc | .text | 22 | drivers/storage/ide/atapi/atapi.c |
| _AtaSwapIdString | 0x84009198 | .text | 22 | drivers/storage/ide/atapi/enum.c |
| _PspQueueApcSpecialApc@20 | 0x8403af4c | .text | 22 | ntoskrnl/ps/state.c |
| _RtlUpperChar@4 | 0x8403e1d0 | .text | 22 | ntoskrnl/xb/nls-stubs.c |
| _RtlLowerChar@4 | 0x8403d36c | .text | 22 | ntoskrnl/xb/nls-stubs.c |
| _IoAcquireVpbSpinLock@4 | 0x8401869c | .text | 22 | ntoskrnl/io/iomgr/volume.c |
| _KeInitializeDeviceQueue@4 | 0x8401f148 | .text | 22 | ntoskrnl/ke/devqueue.c |
| _MmFreeContiguousMemorySpecifyCache@12 | 0x84027068 | .text | 22 | ntoskrnl/mm/ARM3/contmem.c |
| _XcpRC4Key@12 | 0x84047e2c | .text | 21 | ntoskrnl/xb/crypto.c |
| _XcpRC4Crypt@12 | 0x84047e14 | .text | 21 | ntoskrnl/xb/crypto.c |
| _PciIdeCheckInterrupt | 0x84037608 | .text | 21 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _NxkCaseInit.lto_priv.0 | 0x8402e904 | .text | 21 | not established |
| _RtlUpcaseUnicodeChar@4 | 0x8403e0d0 | .text | 21 | ntoskrnl/xb/nls-stubs.c |
| _RtlDowncaseUnicodeChar@4 | 0x8403ca94 | .text | 21 | ntoskrnl/xb/nls-stubs.c |
| _IoReleaseCancelSpinLock@4 | 0x8401a298 | .text | 21 | ntoskrnl/io/iomgr/util.c |
| _IoReleaseVpbSpinLock@4 | 0x8401a2dc | .text | 21 | ntoskrnl/io/iomgr/volume.c |
| @XbHalpIoReadPartitionTableStub@16 | 0x84046804 | .text | 20 | not established |
| _READ_PORT_BUFFER_USHORT@12 | 0x8403b088 | .text | 20 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_USHORT@12 | 0x84046390 | .text | 20 | hal/halx86/generic/portio.c |
| _IoSetStartIoAttributes@12.constprop.0 | 0x8401a550 | .text | 20 | ntoskrnl/io/iomgr/device.c |
| _READ_PORT_BUFFER_UCHAR@12 | 0x8403b060 | .text | 19 | hal/halx86/generic/portio.c |
| _READ_PORT_BUFFER_ULONG@12 | 0x8403b074 | .text | 19 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_UCHAR@12 | 0x84046368 | .text | 19 | hal/halx86/generic/portio.c |
| _WRITE_PORT_BUFFER_ULONG@12 | 0x8404637c | .text | 19 | hal/halx86/generic/portio.c |
| _I2CWriteBytetoRegister.isra.0 | 0x84017e2c | .text | 19 | not established |
| __SEH3$_FilterFunction.11 | 0x8404e690 | .text | 19 | not established |
| __SEH3$_FilterFunction.21 | 0x8404e738 | .text | 19 | not established |
| __SEH3$_FilterFunction.8 | 0x8404e7f4 | .text | 19 | not established |
| __isctype | 0x8407589c | INIT | 19 | not established |
| _atol | 0x84075960 | INIT | 19 | not established |
| _IoReadDiskSignature@12 | 0x84019f54 | .text | 18 | ntoskrnl/fstub/fstubex.c |
| _VfatReleaseFromLazyWrite@4 | 0x84044d50 | .text | 18 | drivers/filesystems/vfatfs/fastio.c |
| _I2CTransmitWord.isra.0 | 0x84017e18 | .text | 18 | not established |
| _KiUnexpectedInterrupt | 0x84026364 | .text | 18 | ntoskrnl/ke/i386/irqobj.c |
| @KeReleaseInStackQueuedSpinLock@4 | 0x8401f814 | .text | 17 | hal/halx86/generic/spinlock.c |
| _ObMakeTemporaryObject@4 | 0x84031f38 | .text | 17 | ntoskrnl/ob/oblife.c |
| _RtlMultiByteToUnicodeSize@12 | 0x8403d40c | .text | 17 | ntoskrnl/xb/nls-stubs.c |
| _RtlUnicodeToMultiByteSize@12 | 0x8403de54 | .text | 17 | ntoskrnl/xb/nls-stubs.c |
| _XobShimDelete@4 | 0x8404e618 | .text | 17 | ntoskrnl/xb/obcreate.c |
| __SEH3$_JumpToTarget.lto_priv.0 | 0x8404e8c4 | .text | 17 | not established |
| @XbHalpExamineMBRStub@16 | 0x840467f4 | .text | 15 | not established |
| _AtaReqTerminateInvalidField | 0x84008f00 | .text | 15 | not established |
| _AtaPortWorkerSignalDpc@16 | 0x84006bc8 | .text | 15 | drivers/storage/ide/atapi/portstate.c |
| _CcDeferWrite@24.constprop.0 | 0x84009e20 | .text | 15 | ntoskrnl/xb/mm/cache.c |
| _VfatHandleDeferredWrite@8 | 0x840437e0 | .text | 15 | drivers/filesystems/vfatfs/misc.c |
| @HalClearSoftwareInterrupt@4 | 0x840158f8 | .text | 14 | hal/halx86/pic/pic.c |
| _CcSetDirtyPinnedData@8.constprop.0 | 0x8400a1e4 | .text | 14 | ntoskrnl/xb/mm/cache.c |
| __SEH3$_FinallyFunction.3 | 0x8404e830 | .text | 14 | not established |
| _XbExpStub_7@12 | 0x840467e0 | .text | 13 | not established |
| _XbExpStub_11@12 | 0x84046780 | .text | 13 | not established |
| _XbExpStub_374@8 | 0x84046790 | .text | 13 | not established |
| _XbExpStub_375@8 | 0x840467a0 | .text | 13 | not established |
| _XbExpStub_376@0 | 0x840467b0 | .text | 13 | not established |
| _XbExpStub_377@8 | 0x840467c0 | .text | 13 | not established |
| _XbExpStub_378@8 | 0x840467d0 | .text | 13 | not established |
| _KeRaiseIrqlToDpcLevel@0 | 0x8401f7f4 | .text | 13 | hal/halx86/pic/pic.c |
| _KeRaiseIrqlToSynchLevel@0 | 0x8401f804 | .text | 13 | hal/halx86/pic/pic.c |
| _XobShimClose@20 | 0x8404e608 | .text | 13 | ntoskrnl/xb/obcreate.c |
| _KeIsExecutingDpc@0 | 0x8401f5c8 | .text | 13 | ntoskrnl/ke/dpc.c |
| _PataReadStatus | 0x84036ef8 | .text | 12 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| @KfRaiseIrql@4 | 0x84022498 | .text | 12 | hal/halx86/pic/pic.c |
| _AvSetSavedDataAddress@4 | 0x840093b0 | .text | 12 | hal/halx86/xbox/av.c |
| @ObfReferenceObject@4 | 0x84032c3c | .text | 12 | ntoskrnl/ob/obref.c |
| _XeRtlAssert@16 | 0x8404df4c | .text | 12 | ntoskrnl/xb/rtlassert.c |
| _XeRtlRip@12 | 0x8404e04c | .text | 12 | ntoskrnl/xb/rtlassert.c |
| _KeClearEvent@4 | 0x8401e3b4 | .text | 12 | ntoskrnl/ke/eventobj.c |
| _IdePoll@0 | 0x84017f74 | .text | 11 | not established |
| _XeKeGetCurrentThread@0 | 0x8404aab0 | .text | 11 | ntoskrnl/xb/xbe.c |
| @XeInterlockedCompareExchange@12 | 0x8404a21c | .text | 11 | not established |
| @XeInterlockedIncrement@4 | 0x8404a248 | .text | 11 | not established |
| _XcpPKGetKeyLen@4 | 0x84047e08 | .text | 10 | ntoskrnl/xb/crypto.c |
| _XeEntryThunk@4.lto_priv.0 | 0x84049e84 | .text | 10 | ntoskrnl/xb/xbe.c |
| _XeKeQueryInterruptTime@0 | 0x8404acf4 | .text | 10 | not established |
| @XeInterlockedExchange@8 | 0x8404a234 | .text | 10 | not established |
| _KeEnterCriticalRegion@0 | 0x8401ec3c | .text | 10 | ntoskrnl/ke/apc.c |
| _HalpAcquireCmosSpinLock@0 | 0x84016550 | .text | 9 | hal/halx86/generic/spinlock.c |
| @XeInterlockedDecrement@4 | 0x8404a228 | .text | 9 | not established |
| _FscGetCacheSize@0 | 0x84015354 | .text | 9 | ntoskrnl/xb/mm/cache.c |
| @XbHalpIoSetPartitionInformationStub@16 | 0x84046818 | .text | 8 | not established |
| @XbHalpIoWritePartitionTableStub@20 | 0x84046820 | .text | 8 | not established |
| _xHalInitPowerManagement@8 | 0x840519bc | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalEndMirroring@4 | 0x84051998 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalMirrorPhysicalMemory@16 | 0x840519c8 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalQueryBusSlots@16 | 0x840519d0 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalSetSystemInformation@12 | 0x840519ec | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalQuerySystemInformation@16 | 0x840519d8 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalRegisterBusHandler@32 | 0x840519e4 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalAllocateMapRegisters@16 | 0x84051990 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xKdSetupPciDeviceForDebugging@8 | 0x84051a40 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xKdReleasePciDeviceForDebugging@4 | 0x84051a38 | .text | 8 | ntoskrnl/fstub/halstub.c |
| _xHalGetInterruptTranslator@28 | 0x840519a4 | .text | 8 | ntoskrnl/fstub/translate.c |
| _VfatAcquireForModWrite@16.lto_priv.0 | 0x8403fab8 | .text | 8 | drivers/filesystems/vfatfs/fastio.c |
| _VfatReleaseForModWrite@12.lto_priv.0 | 0x84044d48 | .text | 8 | drivers/filesystems/vfatfs/fastio.c |
| _HaliQuerySystemInformation@16 | 0x84016194 | .text | 8 | hal/halx86/generic/sysinfo.c |
| _HaliSetSystemInformation@12 | 0x840164e4 | .text | 8 | hal/halx86/generic/sysinfo.c |
| _HalpNoAdjustResourceList@12 | 0x8401748c | .text | 8 | hal/halx86/legacy/bus/bushndlr.c |
| _HalpNoAssignSlotResources@32 | 0x84017494 | .text | 8 | hal/halx86/legacy/bus/bushndlr.c |
| _HalEnableSecureTrayEject@0 | 0x8401593c | .text | 8 | not established |
| _HalInitiateShutdown@0 | 0x84015dac | .text | 8 | not established |
| _HalpReleaseCmosSpinLock@0 | 0x84017778 | .text | 8 | hal/halx86/generic/spinlock.c |
| _IoInvalidDeviceRequest@8 | 0x84019e90 | .text | 8 | ntoskrnl/xb/xbe.c |
| _KeQueryPerformanceFrequency@0 | 0x8401f7bc | .text | 8 | not established |
| _xHalVectorToIDTEntry@4 | 0x84051a28 | .text | 7 | ntoskrnl/fstub/halstub.c |
| __SEH3$_FilterFunction.6.lto_priv.0 | 0x8404e7e4 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.0 | 0x8404e720 | .text | 7 | not established |
| __SEH3$_FilterFunction.27 | 0x8404e75c | .text | 7 | not established |
| __SEH3$_FilterFunction.34 | 0x8404e794 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.1 | 0x8404e728 | .text | 7 | not established |
| __SEH3$_FilterFunction.13 | 0x8404e6a4 | .text | 7 | not established |
| __SEH3$_FilterFunction.20.lto_priv.2 | 0x8404e730 | .text | 7 | not established |
| __SEH3$_FilterFunction.6.lto_priv.1 | 0x8404e7ec | .text | 7 | not established |
| __SEH3$_FilterFunction.5 | 0x8404e7b4 | .text | 7 | not established |
| __SEH3$_FilterFunction.11 | 0x8404e688 | .text | 7 | not established |
| __SEH3$_FilterFunction.25 | 0x8404e754 | .text | 7 | not established |
| __SEH3$_FilterFunction.31 | 0x8404e78c | .text | 7 | not established |
| __SEH3$_FilterFunction.9 | 0x8404e828 | .text | 7 | not established |
| __SEH3$_FilterFunction.16 | 0x8404e6b4 | .text | 7 | not established |
| __SEH3$_FilterFunction.23 | 0x8404e74c | .text | 7 | not established |
| @XeInterlockedExchangeAdd@8 | 0x8404a240 | .text | 7 | not established |
| __SEH3$_FilterFunction.6 | 0x8404e7bc | .text | 7 | not established |
| __SEH3$_FilterFunction.20 | 0x8404e718 | .text | 7 | not established |
| __SEH3$_FilterFunction.27 | 0x8404e764 | .text | 7 | not established |
| __SEH3$_FilterFunction.6 | 0x8404e7c4 | .text | 7 | not established |
| __SEH3$_FilterFunction.13 | 0x8404e6ac | .text | 7 | not established |
| _xHalInitPnpDriver@0 | 0x840519b4 | .text | 6 | ntoskrnl/fstub/halstub.c |
| _xHalStartMirroring@0 | 0x840519fc | .text | 6 | ntoskrnl/fstub/halstub.c |
| _NxkIdeCompletionDpc | 0x8402ebc8 | .text | 6 | not established |
| _KeGetCurrentIrql@0 | 0x8401eea8 | .text | 6 | hal/halx86/pic/pic.c |
| _AvGetSavedDataAddress@0 | 0x840091b0 | .text | 6 | hal/halx86/xbox/av.c |
| _HalIsResetOrShutdownPending@0 | 0x84015db4 | .text | 6 | not established |
| _IoGetConfigurationInformation@0 | 0x84019be0 | .text | 6 | ntoskrnl/io/iomgr/iorsrce.c |
| _KeQueryTimeIncrement@0 | 0x8401f7ec | .text | 6 | ntoskrnl/ke/clock.c |
| _KeGetCurrentThread@0 | 0x8401eeb0 | .text | 6 | ntoskrnl/ke/thrdobj.c |
| _xKdGetAcpiTablePhase@8 | 0x84051a30 | .text | 5 | ntoskrnl/fstub/halstub.c |
| _MatchAll@16 | 0x84026718 | .text | 5 | ntoskrnl/fstub/halstub.c |
| _XcpCryptService@8 | 0x8404729c | .text | 5 | ntoskrnl/xb/crypto.c |
| _VfatFastIoCheckIfPossible@32.lto_priv.0 | 0x84043220 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoRead@32.lto_priv.0 | 0x84043394 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoWrite@32.lto_priv.0 | 0x840433bc | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoLock@36.lto_priv.0 | 0x84043234 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockSingle@28.lto_priv.0 | 0x840433b4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockAll@16.lto_priv.0 | 0x840433a4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoUnlockAllByKey@20.lto_priv.0 | 0x840433ac | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoDeviceControl@36.lto_priv.0 | 0x8404322c | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoQueryNetworkOpenInfo@20.lto_priv.0 | 0x840432e8 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlRead@28.lto_priv.0 | 0x84043c78 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlReadComplete@12.lto_priv.0 | 0x84043c80 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatPrepareMdlWrite@28.lto_priv.0 | 0x840445a4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlWriteComplete@16.lto_priv.0 | 0x84043c90 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoReadCompressed@40.lto_priv.0 | 0x8404339c | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoWriteCompressed@40.lto_priv.0 | 0x840433c4 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlReadCompleteCompressed@12.lto_priv.0 | 0x84043c88 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatMdlWriteCompleteCompressed@16.lto_priv.0 | 0x84043c98 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoQueryOpen@12.lto_priv.0 | 0x840432f0 | .text | 5 | drivers/filesystems/vfatfs/fastio.c |
| _PciIdeXPdoCompletionRoutine@12 | 0x84038d04 | .text | 5 | drivers/storage/ide/pciidex/pciidex.c |
| _HalpNoBusData@24 | 0x8401749c | .text | 5 | hal/halx86/legacy/bus/bushndlr.c |
| _MmFlushImageSection@8.constprop.0 | 0x84027060 | .text | 5 | ntoskrnl/xb/mm/fault.c |
| _MmAllocateMappingAddress@8.constprop.0 | 0x84026ab8 | .text | 5 | ntoskrnl/xb/mm/pool.c |
| _MmMapLockedPagesWithReservedMapping@16.constprop.0 | 0x840276ec | .text | 5 | ntoskrnl/mm/ARM3/mdlsup.c |
| _RtlCallVectoredExceptionHandlers@8 | 0x8403c4b0 | .text | 5 | ntoskrnl/rtl/libsupp.c |
| _RootPnpDriverEntry@8.lto_priv.0 | 0x8403c208 | .text | 5 | ntoskrnl/xb/devnode.c |
| @RtlUshortByteSwap@4 | 0x8403e238 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c |
| @RtlUlongByteSwap@4 | 0x8403db84 | .text | 5 | ntoskrnl/xb/rtlbyteswap.c |
| _MmCanFileBeTruncated@8 | 0x84026d7c | .text | 5 | ntoskrnl/xb/mm/fault.c |
| _CcCanIWrite@16 | 0x840099d8 | .text | 5 | ntoskrnl/xb/mm/cache.c |
| _IopGetSetSecurityObject@32 | 0x8401c430 | .text | 5 | ntoskrnl/io/iomgr/file.c |
| _IoAllocateErrorLogEntry@8 | 0x84018778 | .text | 5 | ntoskrnl/io/iomgr/error.c |
| @HaliReferenceBusHandler@4 | 0x8401619c | .text | 4 | hal/halx86/legacy/bus/bushndlr.c |
| @HaliDereferenceBusHandler@4 | 0x8401618c | .text | 4 | hal/halx86/legacy/bus/bushndlr.c |
| _xHalLocateHiberRanges@4;_IoWriteErrorLogEntry@4 | 0x840519c4 | .text | 3 | ntoskrnl/fstub/halstub.c |
| @XbHalpAssignDriveLettersStub@16 | 0x840467f0 | .text | 3 | not established |
| _xHalSetWakeEnable@4 | 0x840519f8 | .text | 3 | ntoskrnl/fstub/halstub.c |
| @xHalHandlerForBus@8 | 0x840519b0 | .text | 3 | ntoskrnl/fstub/halstub.c |
| _xHalSetWakeAlarm@12 | 0x840519f4 | .text | 3 | ntoskrnl/fstub/halstub.c |
| _xKdUnmapVirtualAddress@12 | 0x84051a48 | .text | 3 | ntoskrnl/fstub/halstub.c |
| _ExGetPreviousMode@0 | 0x84011e78 | .text | 3 | ntoskrnl/ex/sysinfo.c |
| _NxRomRead32.lto_priv.0;_NxRomRead32;_NxWarmU32 | 0x8402d84c | .text | 3 | not established |
| _VfatAcquireFileForNtCreateSection@4.lto_priv.0 | 0x8403fa64 | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _VfatReleaseFileForNtCreateSection@4.lto_priv.0 | 0x84044d2c | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _VfatFastIoDetachDevice@8.lto_priv.0 | 0x84043228 | .text | 3 | drivers/filesystems/vfatfs/fastio.c |
| _AtaCtrlDowngradeInterfaceSpeed | 0x840042b8 | .text | 3 | drivers/storage/ide/pciidex/fdo.c |
| _PataAllocateSlot | 0x84036700 | .text | 3 | drivers/storage/ide/pciidex/chipset/pata_io.c |
| _HalpBiosDisplayReset@0 | 0x84016744 | .text | 3 | hal/halx86/legacy/nxkrnl-x86bios-stub.c |
| _HaliHaltSystem@0 | 0x84016190 | .text | 3 | hal/halx86/pic/processor.c |
| _HalpHardwareInterrupt0 | 0x840173d4 | .text | 3 | not established |
| _HalpHardwareInterrupt1 | 0x840173d8 | .text | 3 | not established |
| _HalpHardwareInterrupt2 | 0x840173f4 | .text | 3 | not established |
| _HalpHardwareInterrupt3 | 0x840173f8 | .text | 3 | not established |
| _HalpHardwareInterrupt4 | 0x840173fc | .text | 3 | not established |
| _HalpHardwareInterrupt5 | 0x84017400 | .text | 3 | not established |
| _HalpHardwareInterrupt6 | 0x84017404 | .text | 3 | not established |
| _HalpHardwareInterrupt7 | 0x84017408 | .text | 3 | not established |
| _HalpHardwareInterrupt8 | 0x8401740c | .text | 3 | not established |
| _HalpHardwareInterrupt9 | 0x84017410 | .text | 3 | not established |
| _HalpHardwareInterrupt10 | 0x840173dc | .text | 3 | not established |
| _HalpHardwareInterrupt11 | 0x840173e0 | .text | 3 | not established |
| _HalpHardwareInterrupt12 | 0x840173e4 | .text | 3 | not established |
| _HalpHardwareInterrupt13 | 0x840173e8 | .text | 3 | not established |
| _HalpHardwareInterrupt14 | 0x840173ec | .text | 3 | not established |
| _HalpHardwareInterrupt15 | 0x840173f0 | .text | 3 | not established |
| _DiskDriverReinit@12 | 0x8400f054 | .text | 3 | drivers/storage/class/disk/disk.c |
| _BusIfRef@4 | 0x84009864 | .text | 3 | ntoskrnl/xb/devtree.c |
| _BusIfDeref@4 | 0x84009860 | .text | 3 | ntoskrnl/xb/devtree.c |
| _RtlpCheckForActiveDebugger@0 | 0x8403e5bc | .text | 3 | ntoskrnl/rtl/libsupp.c |
| _DbgPrint | 0x8400e168 | .text | 3 | sdk/lib/rtl/debug.c |
| _IoMarkIrpMustComplete@4 | 0x84019ec4 | .text | 3 | not established |
| _RawUnload@4 | 0x8403bcc8 | .text | 3 | ntoskrnl/io/iomgr/rawfs.c |
| _KiSuspendRundown@4 | 0x84024bf4 | .text | 3 | ntoskrnl/ke/thrdobj.c |
| _KiSuspendNop@20 | 0x84024bf0 | .text | 3 | ntoskrnl/ke/thrdobj.c |
| _KeSetImportanceDpc@8;_NxMmUnmapIoSpace@8 | 0x840208ac | .text | 3 | ntoskrnl/ke/dpc.c |
| _xHalHaltSystem@0 | 0x840519ac | .text | 2 | ntoskrnl/fstub/halstub.c |
| @HalpTrap0DHandler@4 | 0x84017b2c | .text | 2 | hal/halx86/legacy/nxkrnl-x86bios-stub.c |
| _xHalEndOfBoot@0 | 0x840519a0 | .text | 1 | ntoskrnl/fstub/halstub.c |
| @xHalReferenceHandler@4 | 0x840519e0 | .text | 1 | ntoskrnl/fstub/halstub.c |

