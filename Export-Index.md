# Complete export index

Source: SpiritBoot main `271495969fecc933ef3c3ff4ad0892f5e99bca2d`; pinned Roswell `1569e2e89fb47cc72b9c704a8884f98200432bd4` plus ordered patches. See [[Clean-Room-and-Validation]] for ABI interpretation and evidence limits.

**371 entries: 337 functions, 34 data exports.** Every public ordinal appears below. Mapped does not mean fully implemented; read the individual entry. Argument bytes include fastcall register arguments and are not a complete typed prototype.

| Ordinal | Public name | Kind / ABI | Implementation mapping | Detailed reference |
|---:|---|---|---|---|
| 1 | `AvGetSavedDataAddress` | stdcall, 0 ABI bytes | `AvGetSavedDataAddress` | [AvGetSavedDataAddress](Kernel-Calls#avgetsaveddataaddress) |
| 2 | `AvSendTVEncoderOption` | stdcall, 16 ABI bytes | `AvSendTVEncoderOption` | [AvSendTVEncoderOption](Kernel-Calls#avsendtvencoderoption) |
| 3 | `AvSetDisplayMode` | stdcall, 24 ABI bytes | `AvSetDisplayMode` | [AvSetDisplayMode](Kernel-Calls#avsetdisplaymode) |
| 4 | `AvSetSavedDataAddress` | stdcall, 4 ABI bytes | `AvSetSavedDataAddress` | [AvSetSavedDataAddress](Kernel-Calls#avsetsaveddataaddress) |
| 5 | `DbgBreakPoint` | stdcall, 0 ABI bytes | `DbgBreakPoint` | [DbgBreakPoint](Kernel-Calls#dbgbreakpoint) |
| 6 | `DbgBreakPointWithStatus` | stdcall, 4 ABI bytes | `DbgBreakPointWithStatus` | [DbgBreakPointWithStatus](Kernel-Calls#dbgbreakpointwithstatus) |
| 7 | `DbgLoadImageSymbols` | stdcall, 12 ABI bytes | `bugcheck stub E0000002` | [DbgLoadImageSymbols](Kernel-Calls#dbgloadimagesymbols) |
| 8 | `DbgPrint` | cdecl, 0 ABI bytes | `DbgPrint` | [DbgPrint](Kernel-Calls#dbgprint) |
| 9 | `HalReadSMCTrayState` | stdcall, 8 ABI bytes | `HalReadSMCTrayState` | [HalReadSMCTrayState](Kernel-Calls#halreadsmctraystate) |
| 10 | `DbgPrompt` | stdcall, 12 ABI bytes | `XeDbgPrompt` | [DbgPrompt](Kernel-Calls#dbgprompt) |
| 11 | `DbgUnLoadImageSymbols` | stdcall, 12 ABI bytes | `bugcheck stub E0000002` | [DbgUnLoadImageSymbols](Kernel-Calls#dbgunloadimagesymbols) |
| 12 | `ExAcquireReadWriteLockExclusive` | stdcall, 4 ABI bytes | `ExAcquireReadWriteLockExclusive` | [ExAcquireReadWriteLockExclusive](Kernel-Calls#exacquirereadwritelockexclusive) |
| 13 | `ExAcquireReadWriteLockShared` | stdcall, 4 ABI bytes | `ExAcquireReadWriteLockShared` | [ExAcquireReadWriteLockShared](Kernel-Calls#exacquirereadwritelockshared) |
| 14 | `ExAllocatePool` | stdcall, 4 ABI bytes | `XeExAllocatePool` | [ExAllocatePool](Kernel-Calls#exallocatepool) |
| 15 | `ExAllocatePoolWithTag` | stdcall, 8 ABI bytes | `XeExAllocatePoolWithTag` | [ExAllocatePoolWithTag](Kernel-Calls#exallocatepoolwithtag) |
| 16 | `ExEventObjectType` | data | `XeExEventObjectType` | [ExEventObjectType](Kernel-Calls#exeventobjecttype) |
| 17 | `ExFreePool` | stdcall, 4 ABI bytes | `ExFreePool` | [ExFreePool](Kernel-Calls#exfreepool) |
| 18 | `ExInitializeReadWriteLock` | stdcall, 4 ABI bytes | `ExInitializeReadWriteLock` | [ExInitializeReadWriteLock](Kernel-Calls#exinitializereadwritelock) |
| 19 | `ExInterlockedAddLargeInteger` | stdcall, 16 ABI bytes | `ExInterlockedAddLargeInteger` | [ExInterlockedAddLargeInteger](Kernel-Calls#exinterlockedaddlargeinteger) |
| 20 | `ExInterlockedAddLargeStatistic` | fastcall, 8 ABI bytes | `ExInterlockedAddLargeStatistic` | [ExInterlockedAddLargeStatistic](Kernel-Calls#exinterlockedaddlargestatistic) |
| 21 | `ExInterlockedCompareExchange64` | fastcall, 12 ABI bytes | `ExfInterlockedCompareExchange64` | [ExInterlockedCompareExchange64](Kernel-Calls#exinterlockedcompareexchange64) |
| 22 | `ExMutantObjectType` | data | `XeExMutantObjectType` | [ExMutantObjectType](Kernel-Calls#exmutantobjecttype) |
| 23 | `ExQueryPoolBlockSize` | stdcall, 4 ABI bytes | `XeExQueryPoolBlockSize` | [ExQueryPoolBlockSize](Kernel-Calls#exquerypoolblocksize) |
| 24 | `ExQueryNonVolatileSetting` | stdcall, 20 ABI bytes | `ExQueryNonVolatileSetting` | [ExQueryNonVolatileSetting](Kernel-Calls#exquerynonvolatilesetting) |
| 25 | `ExReadWriteRefurbInfo` | stdcall, 12 ABI bytes | `ExReadWriteRefurbInfo` | [ExReadWriteRefurbInfo](Kernel-Calls#exreadwriterefurbinfo) |
| 26 | `ExRaiseException` | stdcall, 4 ABI bytes | `RtlRaiseException` | [ExRaiseException](Kernel-Calls#exraiseexception) |
| 27 | `ExRaiseStatus` | stdcall, 4 ABI bytes | `RtlRaiseStatus` | [ExRaiseStatus](Kernel-Calls#exraisestatus) |
| 28 | `ExReleaseReadWriteLock` | stdcall, 4 ABI bytes | `ExReleaseReadWriteLock` | [ExReleaseReadWriteLock](Kernel-Calls#exreleasereadwritelock) |
| 29 | `ExSaveNonVolatileSetting` | stdcall, 16 ABI bytes | `ExSaveNonVolatileSetting` | [ExSaveNonVolatileSetting](Kernel-Calls#exsavenonvolatilesetting) |
| 30 | `ExSemaphoreObjectType` | data | `XeExSemaphoreObjectType` | [ExSemaphoreObjectType](Kernel-Calls#exsemaphoreobjecttype) |
| 31 | `ExTimerObjectType` | data | `XeExTimerObjectType` | [ExTimerObjectType](Kernel-Calls#extimerobjecttype) |
| 32 | `ExfInterlockedInsertHeadList` | fastcall, 8 ABI bytes | `XbExfInterlockedInsertHeadList` | [ExfInterlockedInsertHeadList](Kernel-Calls#exfinterlockedinsertheadlist) |
| 33 | `ExfInterlockedInsertTailList` | fastcall, 8 ABI bytes | `XbExfInterlockedInsertTailList` | [ExfInterlockedInsertTailList](Kernel-Calls#exfinterlockedinserttaillist) |
| 34 | `ExfInterlockedRemoveHeadList` | fastcall, 4 ABI bytes | `XbExfInterlockedRemoveHeadList` | [ExfInterlockedRemoveHeadList](Kernel-Calls#exfinterlockedremoveheadlist) |
| 35 | `FscGetCacheSize` | stdcall, 0 ABI bytes | `FscGetCacheSize` | [FscGetCacheSize](Runtime-Calls#fscgetcachesize) |
| 36 | `FscInvalidateIdleBlocks` | stdcall, 0 ABI bytes | `FscInvalidateIdleBlocks` | [FscInvalidateIdleBlocks](Runtime-Calls#fscinvalidateidleblocks) |
| 37 | `FscSetCacheSize` | stdcall, 4 ABI bytes | `FscSetCacheSize` | [FscSetCacheSize](Runtime-Calls#fscsetcachesize) |
| 38 | `HalClearSoftwareInterrupt` | fastcall, 4 ABI bytes | `HalClearSoftwareInterrupt` | [HalClearSoftwareInterrupt](Kernel-Calls#halclearsoftwareinterrupt) |
| 39 | `HalDisableSystemInterrupt` | stdcall, 4 ABI bytes | `NxHalDisableSystemInterrupt` | [HalDisableSystemInterrupt](Kernel-Calls#haldisablesysteminterrupt) |
| 40 | `HalDiskCachePartitionCount` | data | `scaffold data 3` | [HalDiskCachePartitionCount](Kernel-Calls#haldiskcachepartitioncount) |
| 41 | `HalDiskModelNumber` | data | `HalDiskModelNumber` | [HalDiskModelNumber](Kernel-Calls#haldiskmodelnumber) |
| 42 | `HalDiskSerialNumber` | data | `HalDiskSerialNumber` | [HalDiskSerialNumber](Kernel-Calls#haldiskserialnumber) |
| 43 | `HalEnableSystemInterrupt` | stdcall, 8 ABI bytes | `NxHalEnableSystemInterrupt` | [HalEnableSystemInterrupt](Kernel-Calls#halenablesysteminterrupt) |
| 44 | `HalGetInterruptVector` | stdcall, 8 ABI bytes | `XeHalGetInterruptVector` | [HalGetInterruptVector](Kernel-Calls#halgetinterruptvector) |
| 45 | `HalReadSMBusValue` | stdcall, 16 ABI bytes | `HalReadSMBusValue` | [HalReadSMBusValue](Kernel-Calls#halreadsmbusvalue) |
| 46 | `HalReadWritePCISpace` | stdcall, 24 ABI bytes | `HalReadWritePCISpace` | [HalReadWritePCISpace](Kernel-Calls#halreadwritepcispace) |
| 47 | `HalRegisterShutdownNotification` | stdcall, 8 ABI bytes | `HalRegisterShutdownNotification` | [HalRegisterShutdownNotification](Kernel-Calls#halregistershutdownnotification) |
| 48 | `HalRequestSoftwareInterrupt` | fastcall, 4 ABI bytes | `HalRequestSoftwareInterrupt` | [HalRequestSoftwareInterrupt](Kernel-Calls#halrequestsoftwareinterrupt) |
| 49 | `HalReturnToFirmware` | stdcall, 4 ABI bytes | `XeHalReturnToFirmware` | [HalReturnToFirmware](Kernel-Calls#halreturntofirmware) |
| 50 | `HalWriteSMBusValue` | stdcall, 16 ABI bytes | `HalWriteSMBusValue` | [HalWriteSMBusValue](Kernel-Calls#halwritesmbusvalue) |
| 51 | `InterlockedCompareExchange` | fastcall, 12 ABI bytes | `XeInterlockedCompareExchange` | [InterlockedCompareExchange](Kernel-Calls#interlockedcompareexchange) |
| 52 | `InterlockedDecrement` | fastcall, 4 ABI bytes | `XeInterlockedDecrement` | [InterlockedDecrement](Kernel-Calls#interlockeddecrement) |
| 53 | `InterlockedIncrement` | fastcall, 4 ABI bytes | `XeInterlockedIncrement` | [InterlockedIncrement](Kernel-Calls#interlockedincrement) |
| 54 | `InterlockedExchange` | fastcall, 8 ABI bytes | `XeInterlockedExchange` | [InterlockedExchange](Kernel-Calls#interlockedexchange) |
| 55 | `InterlockedExchangeAdd` | fastcall, 8 ABI bytes | `XeInterlockedExchangeAdd` | [InterlockedExchangeAdd](Kernel-Calls#interlockedexchangeadd) |
| 56 | `InterlockedFlushSList` | fastcall, 4 ABI bytes | `ExInterlockedFlushSList` | [InterlockedFlushSList](Kernel-Calls#interlockedflushslist) |
| 57 | `InterlockedPopEntrySList` | fastcall, 4 ABI bytes | `XeInterlockedPopEntrySList` | [InterlockedPopEntrySList](Kernel-Calls#interlockedpopentryslist) |
| 58 | `InterlockedPushEntrySList` | fastcall, 8 ABI bytes | `XeInterlockedPushEntrySList` | [InterlockedPushEntrySList](Kernel-Calls#interlockedpushentryslist) |
| 59 | `IoAllocateIrp` | stdcall, 4 ABI bytes | `XeIoAllocateIrp` | [IoAllocateIrp](Kernel-Calls#ioallocateirp) |
| 60 | `IoBuildAsynchronousFsdRequest` | stdcall, 24 ABI bytes | `IoBuildAsynchronousFsdRequest` | [IoBuildAsynchronousFsdRequest](Kernel-Calls#iobuildasynchronousfsdrequest) |
| 61 | `IoBuildDeviceIoControlRequest` | stdcall, 36 ABI bytes | `IoBuildDeviceIoControlRequest` | [IoBuildDeviceIoControlRequest](Kernel-Calls#iobuilddeviceiocontrolrequest) |
| 62 | `IoBuildSynchronousFsdRequest` | stdcall, 28 ABI bytes | `IoBuildSynchronousFsdRequest` | [IoBuildSynchronousFsdRequest](Kernel-Calls#iobuildsynchronousfsdrequest) |
| 63 | `IoCheckShareAccess` | stdcall, 20 ABI bytes | `IoCheckShareAccess` | [IoCheckShareAccess](Kernel-Calls#iocheckshareaccess) |
| 64 | `IoCompletionObjectType` | data | `XeIoCompletionObjectType` | [IoCompletionObjectType](Kernel-Calls#iocompletionobjecttype) |
| 65 | `IoCreateDevice` | stdcall, 24 ABI bytes | `XeIoCreateDevice` | [IoCreateDevice](Kernel-Calls#iocreatedevice) |
| 66 | `IoCreateFile` | stdcall, 40 ABI bytes | `XeIoCreateFile` | [IoCreateFile](Kernel-Calls#iocreatefile) |
| 67 | `IoCreateSymbolicLink` | stdcall, 8 ABI bytes | `XeIoCreateSymbolicLink` | [IoCreateSymbolicLink](Kernel-Calls#iocreatesymboliclink) |
| 68 | `IoDeleteDevice` | stdcall, 4 ABI bytes | `IoDeleteDevice` | [IoDeleteDevice](Kernel-Calls#iodeletedevice) |
| 69 | `IoDeleteSymbolicLink` | stdcall, 4 ABI bytes | `XeIoDeleteSymbolicLink` | [IoDeleteSymbolicLink](Kernel-Calls#iodeletesymboliclink) |
| 70 | `IoDeviceObjectType` | data | `XeIoDeviceObjectType` | [IoDeviceObjectType](Kernel-Calls#iodeviceobjecttype) |
| 71 | `IoFileObjectType` | data | `XeIoFileObjectType` | [IoFileObjectType](Kernel-Calls#iofileobjecttype) |
| 72 | `IoFreeIrp` | stdcall, 4 ABI bytes | `IoFreeIrp` | [IoFreeIrp](Kernel-Calls#iofreeirp) |
| 73 | `IoInitializeIrp` | stdcall, 12 ABI bytes | `IoInitializeIrp` | [IoInitializeIrp](Kernel-Calls#ioinitializeirp) |
| 74 | `IoInvalidDeviceRequest` | stdcall, 8 ABI bytes | `IoInvalidDeviceRequest` | [IoInvalidDeviceRequest](Kernel-Calls#ioinvaliddevicerequest) |
| 75 | `IoQueryFileInformation` | stdcall, 20 ABI bytes | `XeIoQueryFileInformation` | [IoQueryFileInformation](Kernel-Calls#ioqueryfileinformation) |
| 76 | `IoQueryVolumeInformation` | stdcall, 20 ABI bytes | `XeIoQueryVolumeInformation` | [IoQueryVolumeInformation](Kernel-Calls#ioqueryvolumeinformation) |
| 77 | `IoQueueThreadIrp` | stdcall, 4 ABI bytes | `IoQueueThreadIrp` | [IoQueueThreadIrp](Kernel-Calls#ioqueuethreadirp) |
| 78 | `IoRemoveShareAccess` | stdcall, 8 ABI bytes | `IoRemoveShareAccess` | [IoRemoveShareAccess](Kernel-Calls#ioremoveshareaccess) |
| 79 | `IoSetIoCompletion` | stdcall, 20 ABI bytes | `XeIoSetIoCompletion` | [IoSetIoCompletion](Kernel-Calls#iosetiocompletion) |
| 80 | `IoSetShareAccess` | stdcall, 16 ABI bytes | `IoSetShareAccess` | [IoSetShareAccess](Kernel-Calls#iosetshareaccess) |
| 81 | `IoStartNextPacket` | stdcall, 4 ABI bytes | `XeIoStartNextPacket` | [IoStartNextPacket](Kernel-Calls#iostartnextpacket) |
| 82 | `IoStartNextPacketByKey` | stdcall, 8 ABI bytes | `XeIoStartNextPacketByKey` | [IoStartNextPacketByKey](Kernel-Calls#iostartnextpacketbykey) |
| 83 | `IoStartPacket` | stdcall, 12 ABI bytes | `XeIoStartPacket` | [IoStartPacket](Kernel-Calls#iostartpacket) |
| 84 | `IoSynchronousDeviceIoControlRequest` | stdcall, 32 ABI bytes | `XeIoSynchronousDeviceIoControlRequest` | [IoSynchronousDeviceIoControlRequest](Kernel-Calls#iosynchronousdeviceiocontrolrequest) |
| 85 | `IoSynchronousFsdRequest` | stdcall, 20 ABI bytes | `XeIoSynchronousFsdRequest` | [IoSynchronousFsdRequest](Kernel-Calls#iosynchronousfsdrequest) |
| 86 | `IofCallDriver` | fastcall, 8 ABI bytes | `IofCallDriver` | [IofCallDriver](Kernel-Calls#iofcalldriver) |
| 87 | `IofCompleteRequest` | fastcall, 8 ABI bytes | `IofCompleteRequest` | [IofCompleteRequest](Kernel-Calls#iofcompleterequest) |
| 88 | `KdDebuggerEnabled` | data | `scaffold data 1` | [KdDebuggerEnabled](Runtime-Calls#kddebuggerenabled) |
| 89 | `KdDebuggerNotPresent` | data | `scaffold data 1` | [KdDebuggerNotPresent](Runtime-Calls#kddebuggernotpresent) |
| 90 | `IoDismountVolume` | stdcall, 4 ABI bytes | `XeIoDismountVolume` | [IoDismountVolume](Kernel-Calls#iodismountvolume) |
| 91 | `IoDismountVolumeByName` | stdcall, 4 ABI bytes | `XeIoDismountVolumeByName` | [IoDismountVolumeByName](Kernel-Calls#iodismountvolumebyname) |
| 92 | `KeAlertResumeThread` | stdcall, 4 ABI bytes | `KeAlertResumeThread` | [KeAlertResumeThread](Kernel-Calls#kealertresumethread) |
| 93 | `KeAlertThread` | stdcall, 8 ABI bytes | `KeAlertThread` | [KeAlertThread](Kernel-Calls#kealertthread) |
| 94 | `KeBoostPriorityThread` | stdcall, 8 ABI bytes | `KeBoostPriorityThread` | [KeBoostPriorityThread](Kernel-Calls#keboostprioritythread) |
| 95 | `KeBugCheck` | stdcall, 4 ABI bytes | `KeBugCheck` | [KeBugCheck](Kernel-Calls#kebugcheck) |
| 96 | `KeBugCheckEx` | stdcall, 20 ABI bytes | `KeBugCheckEx` | [KeBugCheckEx](Kernel-Calls#kebugcheckex) |
| 97 | `KeCancelTimer` | stdcall, 4 ABI bytes | `KeCancelTimer` | [KeCancelTimer](Kernel-Calls#kecanceltimer) |
| 98 | `KeConnectInterrupt` | stdcall, 4 ABI bytes | `XeKeConnectInterrupt` | [KeConnectInterrupt](Kernel-Calls#keconnectinterrupt) |
| 99 | `KeDelayExecutionThread` | stdcall, 12 ABI bytes | `KeDelayExecutionThread` | [KeDelayExecutionThread](Kernel-Calls#kedelayexecutionthread) |
| 100 | `KeDisconnectInterrupt` | stdcall, 4 ABI bytes | `XeKeDisconnectInterrupt` | [KeDisconnectInterrupt](Kernel-Calls#kedisconnectinterrupt) |
| 101 | `KeEnterCriticalRegion` | stdcall, 0 ABI bytes | `KeEnterCriticalRegion` | [KeEnterCriticalRegion](Kernel-Calls#keentercriticalregion) |
| 102 | `MmGlobalData` | data | `MmGlobalData` | [MmGlobalData](Runtime-Calls#mmglobaldata) |
| 103 | `KeGetCurrentIrql` | stdcall, 0 ABI bytes | `KeGetCurrentIrql` | [KeGetCurrentIrql](Kernel-Calls#kegetcurrentirql) |
| 104 | `KeGetCurrentThread` | stdcall, 0 ABI bytes | `XeKeGetCurrentThread` | [KeGetCurrentThread](Kernel-Calls#kegetcurrentthread) |
| 105 | `KeInitializeApc` | stdcall, 28 ABI bytes | `XeKeInitializeApc` | [KeInitializeApc](Kernel-Calls#keinitializeapc) |
| 106 | `KeInitializeDeviceQueue` | stdcall, 4 ABI bytes | `KeInitializeDeviceQueue` | [KeInitializeDeviceQueue](Kernel-Calls#keinitializedevicequeue) |
| 107 | `KeInitializeDpc` | stdcall, 12 ABI bytes | `KeInitializeDpc` | [KeInitializeDpc](Kernel-Calls#keinitializedpc) |
| 108 | `KeInitializeEvent` | stdcall, 12 ABI bytes | `KeInitializeEvent` | [KeInitializeEvent](Kernel-Calls#keinitializeevent) |
| 109 | `KeInitializeInterrupt` | stdcall, 28 ABI bytes | `XeKeInitializeInterrupt` | [KeInitializeInterrupt](Kernel-Calls#keinitializeinterrupt) |
| 110 | `KeInitializeMutant` | stdcall, 8 ABI bytes | `KeInitializeMutant` | [KeInitializeMutant](Kernel-Calls#keinitializemutant) |
| 111 | `KeInitializeQueue` | stdcall, 8 ABI bytes | `KeInitializeQueue` | [KeInitializeQueue](Kernel-Calls#keinitializequeue) |
| 112 | `KeInitializeSemaphore` | stdcall, 12 ABI bytes | `KeInitializeSemaphore` | [KeInitializeSemaphore](Kernel-Calls#keinitializesemaphore) |
| 113 | `KeInitializeTimerEx` | stdcall, 8 ABI bytes | `KeInitializeTimerEx` | [KeInitializeTimerEx](Kernel-Calls#keinitializetimerex) |
| 114 | `KeInsertByKeyDeviceQueue` | stdcall, 12 ABI bytes | `KeInsertByKeyDeviceQueue` | [KeInsertByKeyDeviceQueue](Kernel-Calls#keinsertbykeydevicequeue) |
| 115 | `KeInsertDeviceQueue` | stdcall, 8 ABI bytes | `KeInsertDeviceQueue` | [KeInsertDeviceQueue](Kernel-Calls#keinsertdevicequeue) |
| 116 | `KeInsertHeadQueue` | stdcall, 8 ABI bytes | `KeInsertHeadQueue` | [KeInsertHeadQueue](Kernel-Calls#keinsertheadqueue) |
| 117 | `KeInsertQueue` | stdcall, 8 ABI bytes | `KeInsertQueue` | [KeInsertQueue](Kernel-Calls#keinsertqueue) |
| 118 | `KeInsertQueueApc` | stdcall, 16 ABI bytes | `XeKeInsertQueueApc` | [KeInsertQueueApc](Kernel-Calls#keinsertqueueapc) |
| 119 | `KeInsertQueueDpc` | stdcall, 12 ABI bytes | `KeInsertQueueDpc` | [KeInsertQueueDpc](Kernel-Calls#keinsertqueuedpc) |
| 120 | `KeInterruptTime` | data | `KeInterruptTime` | [KeInterruptTime](Kernel-Calls#keinterrupttime) |
| 121 | `KeIsExecutingDpc` | stdcall, 0 ABI bytes | `KeIsExecutingDpc` | [KeIsExecutingDpc](Kernel-Calls#keisexecutingdpc) |
| 122 | `KeLeaveCriticalRegion` | stdcall, 0 ABI bytes | `KeLeaveCriticalRegion` | [KeLeaveCriticalRegion](Kernel-Calls#keleavecriticalregion) |
| 123 | `KePulseEvent` | stdcall, 12 ABI bytes | `KePulseEvent` | [KePulseEvent](Kernel-Calls#kepulseevent) |
| 124 | `KeQueryBasePriorityThread` | stdcall, 4 ABI bytes | `KeQueryBasePriorityThread` | [KeQueryBasePriorityThread](Kernel-Calls#kequerybaseprioritythread) |
| 125 | `KeQueryInterruptTime` | stdcall, 0 ABI bytes | `XeKeQueryInterruptTime` | [KeQueryInterruptTime](Kernel-Calls#kequeryinterrupttime) |
| 126 | `KeQueryPerformanceCounter` | stdcall, 0 ABI bytes | `XeKeQueryPerformanceCounter` | [KeQueryPerformanceCounter](Kernel-Calls#kequeryperformancecounter) |
| 127 | `KeQueryPerformanceFrequency` | stdcall, 0 ABI bytes | `KeQueryPerformanceFrequency` | [KeQueryPerformanceFrequency](Kernel-Calls#kequeryperformancefrequency) |
| 128 | `KeQuerySystemTime` | stdcall, 4 ABI bytes | `KeQuerySystemTime` | [KeQuerySystemTime](Kernel-Calls#kequerysystemtime) |
| 129 | `KeRaiseIrqlToDpcLevel` | stdcall, 0 ABI bytes | `KeRaiseIrqlToDpcLevel` | [KeRaiseIrqlToDpcLevel](Kernel-Calls#keraiseirqltodpclevel) |
| 130 | `KeRaiseIrqlToSynchLevel` | stdcall, 0 ABI bytes | `KeRaiseIrqlToSynchLevel` | [KeRaiseIrqlToSynchLevel](Kernel-Calls#keraiseirqltosynchlevel) |
| 131 | `KeReleaseMutant` | stdcall, 16 ABI bytes | `KeReleaseMutant` | [KeReleaseMutant](Kernel-Calls#kereleasemutant) |
| 132 | `KeReleaseSemaphore` | stdcall, 16 ABI bytes | `KeReleaseSemaphore` | [KeReleaseSemaphore](Kernel-Calls#kereleasesemaphore) |
| 133 | `KeRemoveByKeyDeviceQueue` | stdcall, 8 ABI bytes | `KeRemoveByKeyDeviceQueue` | [KeRemoveByKeyDeviceQueue](Kernel-Calls#keremovebykeydevicequeue) |
| 134 | `KeRemoveDeviceQueue` | stdcall, 4 ABI bytes | `KeRemoveDeviceQueue` | [KeRemoveDeviceQueue](Kernel-Calls#keremovedevicequeue) |
| 135 | `KeRemoveEntryDeviceQueue` | stdcall, 8 ABI bytes | `KeRemoveEntryDeviceQueue` | [KeRemoveEntryDeviceQueue](Kernel-Calls#keremoveentrydevicequeue) |
| 136 | `KeRemoveQueue` | stdcall, 12 ABI bytes | `KeRemoveQueue` | [KeRemoveQueue](Kernel-Calls#keremovequeue) |
| 137 | `KeRemoveQueueDpc` | stdcall, 4 ABI bytes | `KeRemoveQueueDpc` | [KeRemoveQueueDpc](Kernel-Calls#keremovequeuedpc) |
| 138 | `KeResetEvent` | stdcall, 4 ABI bytes | `KeResetEvent` | [KeResetEvent](Kernel-Calls#keresetevent) |
| 139 | `KeRestoreFloatingPointState` | stdcall, 4 ABI bytes | `KeRestoreFloatingPointState` | [KeRestoreFloatingPointState](Kernel-Calls#kerestorefloatingpointstate) |
| 140 | `KeResumeThread` | stdcall, 4 ABI bytes | `KeResumeThread` | [KeResumeThread](Kernel-Calls#keresumethread) |
| 141 | `KeRundownQueue` | stdcall, 4 ABI bytes | `KeRundownQueue` | [KeRundownQueue](Kernel-Calls#kerundownqueue) |
| 142 | `KeSaveFloatingPointState` | stdcall, 4 ABI bytes | `KeSaveFloatingPointState` | [KeSaveFloatingPointState](Kernel-Calls#kesavefloatingpointstate) |
| 143 | `KeSetBasePriorityThread` | stdcall, 8 ABI bytes | `KeSetBasePriorityThread` | [KeSetBasePriorityThread](Kernel-Calls#kesetbaseprioritythread) |
| 144 | `KeSetDisableBoostThread` | stdcall, 8 ABI bytes | `KeSetDisableBoostThread` | [KeSetDisableBoostThread](Kernel-Calls#kesetdisableboostthread) |
| 145 | `KeSetEvent` | stdcall, 12 ABI bytes | `KeSetEvent` | [KeSetEvent](Kernel-Calls#kesetevent) |
| 146 | `KeSetEventBoostPriority` | stdcall, 8 ABI bytes | `KeSetEventBoostPriority` | [KeSetEventBoostPriority](Kernel-Calls#keseteventboostpriority) |
| 147 | `KeSetPriorityProcess` | stdcall, 8 ABI bytes | `KeSetPriorityProcess` | [KeSetPriorityProcess](Kernel-Calls#kesetpriorityprocess) |
| 148 | `KeSetPriorityThread` | stdcall, 8 ABI bytes | `KeSetPriorityThread` | [KeSetPriorityThread](Kernel-Calls#kesetprioritythread) |
| 149 | `KeSetTimer` | stdcall, 16 ABI bytes | `KeSetTimer` | [KeSetTimer](Kernel-Calls#kesettimer) |
| 150 | `KeSetTimerEx` | stdcall, 20 ABI bytes | `KeSetTimerEx` | [KeSetTimerEx](Kernel-Calls#kesettimerex) |
| 151 | `KeStallExecutionProcessor` | stdcall, 4 ABI bytes | `KeStallExecutionProcessor` | [KeStallExecutionProcessor](Kernel-Calls#kestallexecutionprocessor) |
| 152 | `KeSuspendThread` | stdcall, 4 ABI bytes | `KeSuspendThread` | [KeSuspendThread](Kernel-Calls#kesuspendthread) |
| 153 | `KeSynchronizeExecution` | stdcall, 12 ABI bytes | `XeKeSynchronizeExecution` | [KeSynchronizeExecution](Kernel-Calls#kesynchronizeexecution) |
| 154 | `KeSystemTime` | data | `KeSystemTime` | [KeSystemTime](Kernel-Calls#kesystemtime) |
| 155 | `KeTestAlertThread` | stdcall, 4 ABI bytes | `KeTestAlertThread` | [KeTestAlertThread](Kernel-Calls#ketestalertthread) |
| 156 | `KeTickCount` | data | `KeTickCount` | [KeTickCount](Kernel-Calls#ketickcount) |
| 157 | `KeTimeIncrement` | data | `KeTimeIncrement` | [KeTimeIncrement](Kernel-Calls#ketimeincrement) |
| 158 | `KeWaitForMultipleObjects` | stdcall, 32 ABI bytes | `KeWaitForMultipleObjects` | [KeWaitForMultipleObjects](Kernel-Calls#kewaitformultipleobjects) |
| 159 | `KeWaitForSingleObject` | stdcall, 20 ABI bytes | `KeWaitForSingleObject` | [KeWaitForSingleObject](Kernel-Calls#kewaitforsingleobject) |
| 160 | `KfRaiseIrql` | fastcall, 4 ABI bytes | `KfRaiseIrql` | [KfRaiseIrql](Kernel-Calls#kfraiseirql) |
| 161 | `KfLowerIrql` | fastcall, 4 ABI bytes | `KfLowerIrql` | [KfLowerIrql](Kernel-Calls#kflowerirql) |
| 162 | `KiBugCheckData` | data | `KiBugCheckData` | [KiBugCheckData](Kernel-Calls#kibugcheckdata) |
| 163 | `KiUnlockDispatcherDatabase` | fastcall, 4 ABI bytes | `KiExitDispatcher` | [KiUnlockDispatcherDatabase](Kernel-Calls#kiunlockdispatcherdatabase) |
| 164 | `LaunchDataPage` | data | `LaunchDataPage` | [LaunchDataPage](Runtime-Calls#launchdatapage) |
| 165 | `MmAllocateContiguousMemory` | stdcall, 4 ABI bytes | `NxMmAllocateContiguousMemory` | [MmAllocateContiguousMemory](Runtime-Calls#mmallocatecontiguousmemory) |
| 166 | `MmAllocateContiguousMemoryEx` | stdcall, 20 ABI bytes | `NxMmAllocateContiguousMemoryEx` | [MmAllocateContiguousMemoryEx](Runtime-Calls#mmallocatecontiguousmemoryex) |
| 167 | `MmAllocateSystemMemory` | stdcall, 8 ABI bytes | `MmAllocateSystemMemory` | [MmAllocateSystemMemory](Runtime-Calls#mmallocatesystemmemory) |
| 168 | `MmClaimGpuInstanceMemory` | stdcall, 8 ABI bytes | `NxMmClaimGpuInstanceMemory` | [MmClaimGpuInstanceMemory](Runtime-Calls#mmclaimgpuinstancememory) |
| 169 | `MmCreateKernelStack` | stdcall, 8 ABI bytes | `NxMmCreateKernelStack` | [MmCreateKernelStack](Runtime-Calls#mmcreatekernelstack) |
| 170 | `MmDeleteKernelStack` | stdcall, 8 ABI bytes | `NxMmDeleteKernelStack` | [MmDeleteKernelStack](Runtime-Calls#mmdeletekernelstack) |
| 171 | `MmFreeContiguousMemory` | stdcall, 4 ABI bytes | `NxMmFreeContiguousMemory` | [MmFreeContiguousMemory](Runtime-Calls#mmfreecontiguousmemory) |
| 172 | `MmFreeSystemMemory` | stdcall, 8 ABI bytes | `MmFreeSystemMemory` | [MmFreeSystemMemory](Runtime-Calls#mmfreesystemmemory) |
| 173 | `MmGetPhysicalAddress` | stdcall, 4 ABI bytes | `NxMmGetPhysicalAddress` | [MmGetPhysicalAddress](Runtime-Calls#mmgetphysicaladdress) |
| 174 | `MmIsAddressValid` | stdcall, 4 ABI bytes | `NxMmIsAddressValid` | [MmIsAddressValid](Runtime-Calls#mmisaddressvalid) |
| 175 | `MmLockUnlockBufferPages` | stdcall, 12 ABI bytes | `MmLockUnlockBufferPages` | [MmLockUnlockBufferPages](Runtime-Calls#mmlockunlockbufferpages) |
| 176 | `MmLockUnlockPhysicalPage` | stdcall, 8 ABI bytes | `MmLockUnlockPhysicalPage` | [MmLockUnlockPhysicalPage](Runtime-Calls#mmlockunlockphysicalpage) |
| 177 | `MmMapIoSpace` | stdcall, 12 ABI bytes | `NxMmMapIoSpace` | [MmMapIoSpace](Runtime-Calls#mmmapiospace) |
| 178 | `MmPersistContiguousMemory` | stdcall, 12 ABI bytes | `NxMmPersistContiguousMemory` | [MmPersistContiguousMemory](Runtime-Calls#mmpersistcontiguousmemory) |
| 179 | `MmQueryAddressProtect` | stdcall, 4 ABI bytes | `MmQueryAddressProtect` | [MmQueryAddressProtect](Runtime-Calls#mmqueryaddressprotect) |
| 180 | `MmQueryAllocationSize` | stdcall, 4 ABI bytes | `NxMmQueryAllocationSize` | [MmQueryAllocationSize](Runtime-Calls#mmqueryallocationsize) |
| 181 | `MmQueryStatistics` | stdcall, 4 ABI bytes | `MmQueryStatistics` | [MmQueryStatistics](Runtime-Calls#mmquerystatistics) |
| 182 | `MmSetAddressProtect` | stdcall, 12 ABI bytes | `NxMmSetAddressProtect` | [MmSetAddressProtect](Runtime-Calls#mmsetaddressprotect) |
| 183 | `MmUnmapIoSpace` | stdcall, 8 ABI bytes | `NxMmUnmapIoSpace` | [MmUnmapIoSpace](Runtime-Calls#mmunmapiospace) |
| 184 | `NtAllocateVirtualMemory` | stdcall, 20 ABI bytes | `XeNtAllocateVirtualMemory` | [NtAllocateVirtualMemory](Runtime-Calls#ntallocatevirtualmemory) |
| 185 | `NtCancelTimer` | stdcall, 8 ABI bytes | `NtCancelTimer` | [NtCancelTimer](Runtime-Calls#ntcanceltimer) |
| 186 | `NtClearEvent` | stdcall, 4 ABI bytes | `NtClearEvent` | [NtClearEvent](Runtime-Calls#ntclearevent) |
| 187 | `NtClose` | stdcall, 4 ABI bytes | `NtClose` | [NtClose](Runtime-Calls#ntclose) |
| 188 | `NtCreateDirectoryObject` | stdcall, 8 ABI bytes | `XeNtCreateDirectoryObject` | [NtCreateDirectoryObject](Runtime-Calls#ntcreatedirectoryobject) |
| 189 | `NtCreateEvent` | stdcall, 16 ABI bytes | `XeNtCreateEvent` | [NtCreateEvent](Runtime-Calls#ntcreateevent) |
| 190 | `NtCreateFile` | stdcall, 36 ABI bytes | `XeNtCreateFile` | [NtCreateFile](Runtime-Calls#ntcreatefile) |
| 191 | `NtCreateIoCompletion` | stdcall, 16 ABI bytes | `XeNtCreateIoCompletion` | [NtCreateIoCompletion](Runtime-Calls#ntcreateiocompletion) |
| 192 | `NtCreateMutant` | stdcall, 12 ABI bytes | `XeNtCreateMutant` | [NtCreateMutant](Runtime-Calls#ntcreatemutant) |
| 193 | `NtCreateSemaphore` | stdcall, 16 ABI bytes | `XeNtCreateSemaphore` | [NtCreateSemaphore](Runtime-Calls#ntcreatesemaphore) |
| 194 | `NtCreateTimer` | stdcall, 12 ABI bytes | `XeNtCreateTimer` | [NtCreateTimer](Runtime-Calls#ntcreatetimer) |
| 195 | `NtDeleteFile` | stdcall, 4 ABI bytes | `XeNtDeleteFile` | [NtDeleteFile](Runtime-Calls#ntdeletefile) |
| 196 | `NtDeviceIoControlFile` | stdcall, 40 ABI bytes | `NtDeviceIoControlFile` | [NtDeviceIoControlFile](Runtime-Calls#ntdeviceiocontrolfile) |
| 197 | `NtDuplicateObject` | stdcall, 12 ABI bytes | `XeNtDuplicateObject` | [NtDuplicateObject](Runtime-Calls#ntduplicateobject) |
| 198 | `NtFlushBuffersFile` | stdcall, 8 ABI bytes | `NtFlushBuffersFile` | [NtFlushBuffersFile](Runtime-Calls#ntflushbuffersfile) |
| 199 | `NtFreeVirtualMemory` | stdcall, 12 ABI bytes | `XeNtFreeVirtualMemory` | [NtFreeVirtualMemory](Runtime-Calls#ntfreevirtualmemory) |
| 200 | `NtFsControlFile` | stdcall, 40 ABI bytes | `XeNtFsControlFile` | [NtFsControlFile](Runtime-Calls#ntfscontrolfile) |
| 201 | `NtOpenDirectoryObject` | stdcall, 8 ABI bytes | `XeNtOpenDirectoryObject` | [NtOpenDirectoryObject](Runtime-Calls#ntopendirectoryobject) |
| 202 | `NtOpenFile` | stdcall, 24 ABI bytes | `XeNtOpenFile` | [NtOpenFile](Runtime-Calls#ntopenfile) |
| 203 | `NtOpenSymbolicLinkObject` | stdcall, 8 ABI bytes | `XeNtOpenSymbolicLinkObject` | [NtOpenSymbolicLinkObject](Runtime-Calls#ntopensymboliclinkobject) |
| 204 | `NtProtectVirtualMemory` | stdcall, 16 ABI bytes | `XeNtProtectVirtualMemory` | [NtProtectVirtualMemory](Runtime-Calls#ntprotectvirtualmemory) |
| 205 | `NtPulseEvent` | stdcall, 8 ABI bytes | `XeNtPulseEvent` | [NtPulseEvent](Runtime-Calls#ntpulseevent) |
| 206 | `NtQueueApcThread` | stdcall, 20 ABI bytes | `NtQueueApcThread` | [NtQueueApcThread](Runtime-Calls#ntqueueapcthread) |
| 207 | `NtQueryDirectoryFile` | stdcall, 40 ABI bytes | `XeNtQueryDirectoryFile` | [NtQueryDirectoryFile](Runtime-Calls#ntquerydirectoryfile) |
| 208 | `NtQueryDirectoryObject` | stdcall, 24 ABI bytes | `XeNtQueryDirectoryObject` | [NtQueryDirectoryObject](Runtime-Calls#ntquerydirectoryobject) |
| 209 | `NtQueryEvent` | stdcall, 8 ABI bytes | `XeNtQueryEvent` | [NtQueryEvent](Runtime-Calls#ntqueryevent) |
| 210 | `NtQueryFullAttributesFile` | stdcall, 8 ABI bytes | `XeNtQueryFullAttributesFile` | [NtQueryFullAttributesFile](Runtime-Calls#ntqueryfullattributesfile) |
| 211 | `NtQueryInformationFile` | stdcall, 20 ABI bytes | `NtQueryInformationFile` | [NtQueryInformationFile](Runtime-Calls#ntqueryinformationfile) |
| 212 | `NtQueryIoCompletion` | stdcall, 8 ABI bytes | `XeNtQueryIoCompletion` | [NtQueryIoCompletion](Runtime-Calls#ntqueryiocompletion) |
| 213 | `NtQueryMutant` | stdcall, 8 ABI bytes | `XeNtQueryMutant` | [NtQueryMutant](Runtime-Calls#ntquerymutant) |
| 214 | `NtQuerySemaphore` | stdcall, 8 ABI bytes | `XeNtQuerySemaphore` | [NtQuerySemaphore](Runtime-Calls#ntquerysemaphore) |
| 215 | `NtQuerySymbolicLinkObject` | stdcall, 12 ABI bytes | `XeNtQuerySymbolicLinkObject` | [NtQuerySymbolicLinkObject](Runtime-Calls#ntquerysymboliclinkobject) |
| 216 | `NtQueryTimer` | stdcall, 8 ABI bytes | `XeNtQueryTimer` | [NtQueryTimer](Runtime-Calls#ntquerytimer) |
| 217 | `NtQueryVirtualMemory` | stdcall, 8 ABI bytes | `XeNtQueryVirtualMemory` | [NtQueryVirtualMemory](Runtime-Calls#ntqueryvirtualmemory) |
| 218 | `NtQueryVolumeInformationFile` | stdcall, 20 ABI bytes | `NtQueryVolumeInformationFile` | [NtQueryVolumeInformationFile](Runtime-Calls#ntqueryvolumeinformationfile) |
| 219 | `NtReadFile` | stdcall, 32 ABI bytes | `XeNtReadFile` | [NtReadFile](Runtime-Calls#ntreadfile) |
| 220 | `NtReadFileScatter` | stdcall, 32 ABI bytes | `XeNtReadFileScatter` | [NtReadFileScatter](Runtime-Calls#ntreadfilescatter) |
| 221 | `NtReleaseMutant` | stdcall, 8 ABI bytes | `XeNtReleaseMutant` | [NtReleaseMutant](Runtime-Calls#ntreleasemutant) |
| 222 | `NtReleaseSemaphore` | stdcall, 12 ABI bytes | `NtReleaseSemaphore` | [NtReleaseSemaphore](Runtime-Calls#ntreleasesemaphore) |
| 223 | `NtRemoveIoCompletion` | stdcall, 20 ABI bytes | `NtRemoveIoCompletion` | [NtRemoveIoCompletion](Runtime-Calls#ntremoveiocompletion) |
| 224 | `NtResumeThread` | stdcall, 8 ABI bytes | `NtResumeThread` | [NtResumeThread](Runtime-Calls#ntresumethread) |
| 225 | `NtSetEvent` | stdcall, 8 ABI bytes | `NtSetEvent` | [NtSetEvent](Runtime-Calls#ntsetevent) |
| 226 | `NtSetInformationFile` | stdcall, 20 ABI bytes | `XeNtSetInformationFile` | [NtSetInformationFile](Runtime-Calls#ntsetinformationfile) |
| 227 | `NtSetIoCompletion` | stdcall, 20 ABI bytes | `NtSetIoCompletion` | [NtSetIoCompletion](Runtime-Calls#ntsetiocompletion) |
| 228 | `NtSetSystemTime` | stdcall, 8 ABI bytes | `NtSetSystemTime` | [NtSetSystemTime](Runtime-Calls#ntsetsystemtime) |
| 229 | `NtSetTimerEx` | stdcall, 32 ABI bytes | `XeNtSetTimerEx` | [NtSetTimerEx](Runtime-Calls#ntsettimerex) |
| 230 | `NtSignalAndWaitForSingleObjectEx` | stdcall, 20 ABI bytes | `NtSignalAndWaitForSingleObjectEx` | [NtSignalAndWaitForSingleObjectEx](Runtime-Calls#ntsignalandwaitforsingleobjectex) |
| 231 | `NtSuspendThread` | stdcall, 8 ABI bytes | `NtSuspendThread` | [NtSuspendThread](Runtime-Calls#ntsuspendthread) |
| 232 | `NtUserIoApcDispatcher` | stdcall, 12 ABI bytes | `NtUserIoApcDispatcher` | [NtUserIoApcDispatcher](Runtime-Calls#ntuserioapcdispatcher) |
| 233 | `NtWaitForSingleObject` | stdcall, 12 ABI bytes | `NtWaitForSingleObject` | [NtWaitForSingleObject](Runtime-Calls#ntwaitforsingleobject) |
| 234 | `NtWaitForSingleObjectEx` | stdcall, 16 ABI bytes | `NtWaitForSingleObjectEx` | [NtWaitForSingleObjectEx](Runtime-Calls#ntwaitforsingleobjectex) |
| 235 | `NtWaitForMultipleObjectsEx` | stdcall, 24 ABI bytes | `NtWaitForMultipleObjectsEx` | [NtWaitForMultipleObjectsEx](Runtime-Calls#ntwaitformultipleobjectsex) |
| 236 | `NtWriteFile` | stdcall, 32 ABI bytes | `XeNtWriteFile` | [NtWriteFile](Runtime-Calls#ntwritefile) |
| 237 | `NtWriteFileGather` | stdcall, 32 ABI bytes | `XeNtWriteFileGather` | [NtWriteFileGather](Runtime-Calls#ntwritefilegather) |
| 238 | `NtYieldExecution` | stdcall, 0 ABI bytes | `NtYieldExecution` | [NtYieldExecution](Runtime-Calls#ntyieldexecution) |
| 239 | `ObCreateObject` | stdcall, 16 ABI bytes | `XeObCreateObject` | [ObCreateObject](Runtime-Calls#obcreateobject) |
| 240 | `ObDirectoryObjectType` | data | `XeObDirectoryObjectType` | [ObDirectoryObjectType](Runtime-Calls#obdirectoryobjecttype) |
| 241 | `ObInsertObject` | stdcall, 16 ABI bytes | `XeObInsertObject` | [ObInsertObject](Runtime-Calls#obinsertobject) |
| 242 | `ObMakeTemporaryObject` | stdcall, 4 ABI bytes | `XeObMakeTemporaryObject` | [ObMakeTemporaryObject](Runtime-Calls#obmaketemporaryobject) |
| 243 | `ObOpenObjectByName` | stdcall, 16 ABI bytes | `XeObOpenObjectByName` | [ObOpenObjectByName](Runtime-Calls#obopenobjectbyname) |
| 244 | `ObOpenObjectByPointer` | stdcall, 12 ABI bytes | `XeObOpenObjectByPointer` | [ObOpenObjectByPointer](Runtime-Calls#obopenobjectbypointer) |
| 245 | `ObpObjectHandleTable` | data | `ObpObjectHandleTable` | [ObpObjectHandleTable](Runtime-Calls#obpobjecthandletable) |
| 246 | `ObReferenceObjectByHandle` | stdcall, 12 ABI bytes | `XeObReferenceObjectByHandle` | [ObReferenceObjectByHandle](Runtime-Calls#obreferenceobjectbyhandle) |
| 247 | `ObReferenceObjectByName` | stdcall, 20 ABI bytes | `XeObReferenceObjectByName` | [ObReferenceObjectByName](Runtime-Calls#obreferenceobjectbyname) |
| 248 | `ObReferenceObjectByPointer` | stdcall, 8 ABI bytes | `XeObReferenceObjectByPointer` | [ObReferenceObjectByPointer](Runtime-Calls#obreferenceobjectbypointer) |
| 249 | `ObSymbolicLinkObjectType` | data | `XeObSymbolicLinkObjectType` | [ObSymbolicLinkObjectType](Runtime-Calls#obsymboliclinkobjecttype) |
| 250 | `ObfDereferenceObject` | fastcall, 4 ABI bytes | `XeObfDereferenceObject` | [ObfDereferenceObject](Runtime-Calls#obfdereferenceobject) |
| 251 | `ObfReferenceObject` | fastcall, 4 ABI bytes | `XeObfReferenceObject` | [ObfReferenceObject](Runtime-Calls#obfreferenceobject) |
| 252 | `PhyGetLinkState` | stdcall, 4 ABI bytes | `NxPhyGetLinkState` | [PhyGetLinkState](Runtime-Calls#phygetlinkstate) |
| 253 | `PhyInitialize` | stdcall, 8 ABI bytes | `NxPhyInitialize` | [PhyInitialize](Runtime-Calls#phyinitialize) |
| 254 | `PsCreateSystemThread` | stdcall, 20 ABI bytes | `XePsCreateSystemThread` | [PsCreateSystemThread](Runtime-Calls#pscreatesystemthread) |
| 255 | `PsCreateSystemThreadEx` | stdcall, 40 ABI bytes | `XePsCreateSystemThreadEx` | [PsCreateSystemThreadEx](Runtime-Calls#pscreatesystemthreadex) |
| 256 | `PsQueryStatistics` | stdcall, 4 ABI bytes | `XePsQueryStatistics` | [PsQueryStatistics](Runtime-Calls#psquerystatistics) |
| 257 | `PsSetCreateThreadNotifyRoutine` | stdcall, 4 ABI bytes | `PsSetCreateThreadNotifyRoutine` | [PsSetCreateThreadNotifyRoutine](Runtime-Calls#pssetcreatethreadnotifyroutine) |
| 258 | `PsTerminateSystemThread` | stdcall, 4 ABI bytes | `PsTerminateSystemThread` | [PsTerminateSystemThread](Runtime-Calls#psterminatesystemthread) |
| 259 | `PsThreadObjectType` | data | `XePsThreadObjectType` | [PsThreadObjectType](Runtime-Calls#psthreadobjecttype) |
| 260 | `RtlAnsiStringToUnicodeString` | stdcall, 12 ABI bytes | `RtlAnsiStringToUnicodeString` | [RtlAnsiStringToUnicodeString](Runtime-Calls#rtlansistringtounicodestring) |
| 261 | `RtlAppendStringToString` | stdcall, 8 ABI bytes | `RtlAppendStringToString` | [RtlAppendStringToString](Runtime-Calls#rtlappendstringtostring) |
| 262 | `RtlAppendUnicodeStringToString` | stdcall, 8 ABI bytes | `RtlAppendUnicodeStringToString` | [RtlAppendUnicodeStringToString](Runtime-Calls#rtlappendunicodestringtostring) |
| 263 | `RtlAppendUnicodeToString` | stdcall, 8 ABI bytes | `RtlAppendUnicodeToString` | [RtlAppendUnicodeToString](Runtime-Calls#rtlappendunicodetostring) |
| 264 | `RtlAssert` | stdcall, 16 ABI bytes | `XeRtlAssert` | [RtlAssert](Runtime-Calls#rtlassert) |
| 265 | `RtlCaptureContext` | stdcall, 4 ABI bytes | `XeRtlCaptureContext` | [RtlCaptureContext](Runtime-Calls#rtlcapturecontext) |
| 266 | `RtlCaptureStackBackTrace` | stdcall, 16 ABI bytes | `RtlCaptureStackBackTrace` | [RtlCaptureStackBackTrace](Runtime-Calls#rtlcapturestackbacktrace) |
| 267 | `RtlCharToInteger` | stdcall, 12 ABI bytes | `RtlCharToInteger` | [RtlCharToInteger](Runtime-Calls#rtlchartointeger) |
| 268 | `RtlCompareMemory` | stdcall, 12 ABI bytes | `RtlCompareMemory` | [RtlCompareMemory](Runtime-Calls#rtlcomparememory) |
| 269 | `RtlCompareMemoryUlong` | stdcall, 12 ABI bytes | `RtlCompareMemoryUlong` | [RtlCompareMemoryUlong](Runtime-Calls#rtlcomparememoryulong) |
| 270 | `RtlCompareString` | stdcall, 12 ABI bytes | `RtlCompareString` | [RtlCompareString](Runtime-Calls#rtlcomparestring) |
| 271 | `RtlCompareUnicodeString` | stdcall, 12 ABI bytes | `RtlCompareUnicodeString` | [RtlCompareUnicodeString](Runtime-Calls#rtlcompareunicodestring) |
| 272 | `RtlCopyString` | stdcall, 8 ABI bytes | `RtlCopyString` | [RtlCopyString](Runtime-Calls#rtlcopystring) |
| 273 | `RtlCopyUnicodeString` | stdcall, 8 ABI bytes | `RtlCopyUnicodeString` | [RtlCopyUnicodeString](Runtime-Calls#rtlcopyunicodestring) |
| 274 | `RtlCreateUnicodeString` | stdcall, 8 ABI bytes | `RtlCreateUnicodeString` | [RtlCreateUnicodeString](Runtime-Calls#rtlcreateunicodestring) |
| 275 | `RtlDowncaseUnicodeChar` | stdcall, 4 ABI bytes | `RtlDowncaseUnicodeChar` | [RtlDowncaseUnicodeChar](Runtime-Calls#rtldowncaseunicodechar) |
| 276 | `RtlDowncaseUnicodeString` | stdcall, 12 ABI bytes | `RtlDowncaseUnicodeString` | [RtlDowncaseUnicodeString](Runtime-Calls#rtldowncaseunicodestring) |
| 277 | `RtlEnterCriticalSection` | stdcall, 4 ABI bytes | `XeRtlEnterCriticalSection` | [RtlEnterCriticalSection](Runtime-Calls#rtlentercriticalsection) |
| 278 | `RtlEnterCriticalSectionAndRegion` | stdcall, 4 ABI bytes | `XeRtlEnterCriticalSectionAndRegion` | [RtlEnterCriticalSectionAndRegion](Runtime-Calls#rtlentercriticalsectionandregion) |
| 279 | `RtlEqualString` | stdcall, 12 ABI bytes | `RtlEqualString` | [RtlEqualString](Runtime-Calls#rtlequalstring) |
| 280 | `RtlEqualUnicodeString` | stdcall, 12 ABI bytes | `RtlEqualUnicodeString` | [RtlEqualUnicodeString](Runtime-Calls#rtlequalunicodestring) |
| 281 | `RtlExtendedIntegerMultiply` | stdcall, 12 ABI bytes | `RtlExtendedIntegerMultiply` | [RtlExtendedIntegerMultiply](Runtime-Calls#rtlextendedintegermultiply) |
| 282 | `RtlExtendedLargeIntegerDivide` | stdcall, 16 ABI bytes | `RtlExtendedLargeIntegerDivide` | [RtlExtendedLargeIntegerDivide](Runtime-Calls#rtlextendedlargeintegerdivide) |
| 283 | `RtlExtendedMagicDivide` | stdcall, 20 ABI bytes | `RtlExtendedMagicDivide` | [RtlExtendedMagicDivide](Runtime-Calls#rtlextendedmagicdivide) |
| 284 | `RtlFillMemory` | stdcall, 12 ABI bytes | `RtlFillMemory` | [RtlFillMemory](Runtime-Calls#rtlfillmemory) |
| 285 | `RtlFillMemoryUlong` | stdcall, 12 ABI bytes | `RtlFillMemoryUlong` | [RtlFillMemoryUlong](Runtime-Calls#rtlfillmemoryulong) |
| 286 | `RtlFreeAnsiString` | stdcall, 4 ABI bytes | `RtlFreeAnsiString` | [RtlFreeAnsiString](Runtime-Calls#rtlfreeansistring) |
| 287 | `RtlFreeUnicodeString` | stdcall, 4 ABI bytes | `RtlFreeUnicodeString` | [RtlFreeUnicodeString](Runtime-Calls#rtlfreeunicodestring) |
| 288 | `RtlGetCallersAddress` | stdcall, 8 ABI bytes | `RtlGetCallersAddress` | [RtlGetCallersAddress](Runtime-Calls#rtlgetcallersaddress) |
| 289 | `RtlInitAnsiString` | stdcall, 8 ABI bytes | `RtlInitAnsiString` | [RtlInitAnsiString](Runtime-Calls#rtlinitansistring) |
| 290 | `RtlInitUnicodeString` | stdcall, 8 ABI bytes | `RtlInitUnicodeString` | [RtlInitUnicodeString](Runtime-Calls#rtlinitunicodestring) |
| 291 | `RtlInitializeCriticalSection` | stdcall, 4 ABI bytes | `XeRtlInitializeCriticalSection` | [RtlInitializeCriticalSection](Runtime-Calls#rtlinitializecriticalsection) |
| 292 | `RtlIntegerToChar` | stdcall, 16 ABI bytes | `RtlIntegerToChar` | [RtlIntegerToChar](Runtime-Calls#rtlintegertochar) |
| 293 | `RtlIntegerToUnicodeString` | stdcall, 12 ABI bytes | `RtlIntegerToUnicodeString` | [RtlIntegerToUnicodeString](Runtime-Calls#rtlintegertounicodestring) |
| 294 | `RtlLeaveCriticalSection` | stdcall, 4 ABI bytes | `XeRtlLeaveCriticalSection` | [RtlLeaveCriticalSection](Runtime-Calls#rtlleavecriticalsection) |
| 295 | `RtlLeaveCriticalSectionAndRegion` | stdcall, 4 ABI bytes | `XeRtlLeaveCriticalSectionAndRegion` | [RtlLeaveCriticalSectionAndRegion](Runtime-Calls#rtlleavecriticalsectionandregion) |
| 296 | `RtlLowerChar` | stdcall, 4 ABI bytes | `RtlLowerChar` | [RtlLowerChar](Runtime-Calls#rtllowerchar) |
| 297 | `RtlMapGenericMask` | stdcall, 8 ABI bytes | `RtlMapGenericMask` | [RtlMapGenericMask](Runtime-Calls#rtlmapgenericmask) |
| 298 | `RtlMoveMemory` | stdcall, 12 ABI bytes | `RtlMoveMemory` | [RtlMoveMemory](Runtime-Calls#rtlmovememory) |
| 299 | `RtlMultiByteToUnicodeN` | stdcall, 20 ABI bytes | `RtlMultiByteToUnicodeN` | [RtlMultiByteToUnicodeN](Runtime-Calls#rtlmultibytetounicoden) |
| 300 | `RtlMultiByteToUnicodeSize` | stdcall, 12 ABI bytes | `RtlMultiByteToUnicodeSize` | [RtlMultiByteToUnicodeSize](Runtime-Calls#rtlmultibytetounicodesize) |
| 301 | `RtlNtStatusToDosError` | stdcall, 4 ABI bytes | `RtlNtStatusToDosError` | [RtlNtStatusToDosError](Runtime-Calls#rtlntstatustodoserror) |
| 302 | `RtlRaiseException` | stdcall, 4 ABI bytes | `RtlRaiseException` | [RtlRaiseException](Runtime-Calls#rtlraiseexception) |
| 303 | `RtlRaiseStatus` | stdcall, 4 ABI bytes | `RtlRaiseStatus` | [RtlRaiseStatus](Runtime-Calls#rtlraisestatus) |
| 304 | `RtlTimeFieldsToTime` | stdcall, 8 ABI bytes | `RtlTimeFieldsToTime` | [RtlTimeFieldsToTime](Runtime-Calls#rtltimefieldstotime) |
| 305 | `RtlTimeToTimeFields` | stdcall, 8 ABI bytes | `RtlTimeToTimeFields` | [RtlTimeToTimeFields](Runtime-Calls#rtltimetotimefields) |
| 306 | `RtlTryEnterCriticalSection` | stdcall, 4 ABI bytes | `XeRtlTryEnterCriticalSection` | [RtlTryEnterCriticalSection](Runtime-Calls#rtltryentercriticalsection) |
| 307 | `RtlUlongByteSwap` | fastcall, 4 ABI bytes | `RtlUlongByteSwap` | [RtlUlongByteSwap](Runtime-Calls#rtlulongbyteswap) |
| 308 | `RtlUnicodeStringToAnsiString` | stdcall, 12 ABI bytes | `RtlUnicodeStringToAnsiString` | [RtlUnicodeStringToAnsiString](Runtime-Calls#rtlunicodestringtoansistring) |
| 309 | `RtlUnicodeStringToInteger` | stdcall, 12 ABI bytes | `RtlUnicodeStringToInteger` | [RtlUnicodeStringToInteger](Runtime-Calls#rtlunicodestringtointeger) |
| 310 | `RtlUnicodeToMultiByteN` | stdcall, 20 ABI bytes | `RtlUnicodeToMultiByteN` | [RtlUnicodeToMultiByteN](Runtime-Calls#rtlunicodetomultibyten) |
| 311 | `RtlUnicodeToMultiByteSize` | stdcall, 12 ABI bytes | `RtlUnicodeToMultiByteSize` | [RtlUnicodeToMultiByteSize](Runtime-Calls#rtlunicodetomultibytesize) |
| 312 | `RtlUnwind` | stdcall, 16 ABI bytes | `RtlUnwind` | [RtlUnwind](Runtime-Calls#rtlunwind) |
| 313 | `RtlUpcaseUnicodeChar` | stdcall, 4 ABI bytes | `RtlUpcaseUnicodeChar` | [RtlUpcaseUnicodeChar](Runtime-Calls#rtlupcaseunicodechar) |
| 314 | `RtlUpcaseUnicodeString` | stdcall, 12 ABI bytes | `RtlUpcaseUnicodeString` | [RtlUpcaseUnicodeString](Runtime-Calls#rtlupcaseunicodestring) |
| 315 | `RtlUpcaseUnicodeToMultiByteN` | stdcall, 20 ABI bytes | `RtlUpcaseUnicodeToMultiByteN` | [RtlUpcaseUnicodeToMultiByteN](Runtime-Calls#rtlupcaseunicodetomultibyten) |
| 316 | `RtlUpperChar` | stdcall, 4 ABI bytes | `RtlUpperChar` | [RtlUpperChar](Runtime-Calls#rtlupperchar) |
| 317 | `RtlUpperString` | stdcall, 8 ABI bytes | `RtlUpperString` | [RtlUpperString](Runtime-Calls#rtlupperstring) |
| 318 | `RtlUshortByteSwap` | fastcall, 4 ABI bytes | `RtlUshortByteSwap` | [RtlUshortByteSwap](Runtime-Calls#rtlushortbyteswap) |
| 319 | `RtlWalkFrameChain` | stdcall, 12 ABI bytes | `RtlWalkFrameChain` | [RtlWalkFrameChain](Runtime-Calls#rtlwalkframechain) |
| 320 | `RtlZeroMemory` | stdcall, 8 ABI bytes | `RtlZeroMemory` | [RtlZeroMemory](Runtime-Calls#rtlzeromemory) |
| 321 | `XboxEEPROMKey` | data | `XboxEEPROMKey` | [XboxEEPROMKey](Runtime-Calls#xboxeepromkey) |
| 322 | `XboxHardwareInfo` | data | `XboxHardwareInfo` | [XboxHardwareInfo](Runtime-Calls#xboxhardwareinfo) |
| 323 | `XboxHDKey` | data | `XboxHDKey` | [XboxHDKey](Runtime-Calls#xboxhdkey) |
| 324 | `XboxKrnlVersion` | data | `XboxKrnlVersion` | [XboxKrnlVersion](Runtime-Calls#xboxkrnlversion) |
| 325 | `XboxSignatureKey` | data | `XboxSignatureKey` | [XboxSignatureKey](Runtime-Calls#xboxsignaturekey) |
| 326 | `XeImageFileName` | data | `XeImageFileName` | [XeImageFileName](Runtime-Calls#xeimagefilename) |
| 327 | `XeLoadSection` | stdcall, 4 ABI bytes | `XeLoadSection` | [XeLoadSection](Runtime-Calls#xeloadsection) |
| 328 | `XeUnloadSection` | stdcall, 4 ABI bytes | `XeUnloadSection` | [XeUnloadSection](Runtime-Calls#xeunloadsection) |
| 329 | `READ_PORT_BUFFER_UCHAR` | stdcall, 12 ABI bytes | `READ_PORT_BUFFER_UCHAR` | [READ_PORT_BUFFER_UCHAR](Runtime-Calls#read_port_buffer_uchar) |
| 330 | `READ_PORT_BUFFER_USHORT` | stdcall, 12 ABI bytes | `READ_PORT_BUFFER_USHORT` | [READ_PORT_BUFFER_USHORT](Runtime-Calls#read_port_buffer_ushort) |
| 331 | `READ_PORT_BUFFER_ULONG` | stdcall, 12 ABI bytes | `READ_PORT_BUFFER_ULONG` | [READ_PORT_BUFFER_ULONG](Runtime-Calls#read_port_buffer_ulong) |
| 332 | `WRITE_PORT_BUFFER_UCHAR` | stdcall, 12 ABI bytes | `WRITE_PORT_BUFFER_UCHAR` | [WRITE_PORT_BUFFER_UCHAR](Runtime-Calls#write_port_buffer_uchar) |
| 333 | `WRITE_PORT_BUFFER_USHORT` | stdcall, 12 ABI bytes | `WRITE_PORT_BUFFER_USHORT` | [WRITE_PORT_BUFFER_USHORT](Runtime-Calls#write_port_buffer_ushort) |
| 334 | `WRITE_PORT_BUFFER_ULONG` | stdcall, 12 ABI bytes | `WRITE_PORT_BUFFER_ULONG` | [WRITE_PORT_BUFFER_ULONG](Runtime-Calls#write_port_buffer_ulong) |
| 335 | `XcSHAInit` | stdcall, 4 ABI bytes | `XcSHAInit` | [XcSHAInit](Runtime-Calls#xcshainit) |
| 336 | `XcSHAUpdate` | stdcall, 12 ABI bytes | `XcSHAUpdate` | [XcSHAUpdate](Runtime-Calls#xcshaupdate) |
| 337 | `XcSHAFinal` | stdcall, 8 ABI bytes | `XcSHAFinal` | [XcSHAFinal](Runtime-Calls#xcshafinal) |
| 338 | `XcRC4Key` | stdcall, 12 ABI bytes | `XcRC4Key` | [XcRC4Key](Runtime-Calls#xcrc4key) |
| 339 | `XcRC4Crypt` | stdcall, 12 ABI bytes | `XcRC4Crypt` | [XcRC4Crypt](Runtime-Calls#xcrc4crypt) |
| 340 | `XcHMAC` | stdcall, 28 ABI bytes | `XcHMAC` | [XcHMAC](Runtime-Calls#xchmac) |
| 341 | `XcPKEncPublic` | stdcall, 12 ABI bytes | `XcPKEncPublic` | [XcPKEncPublic](Runtime-Calls#xcpkencpublic) |
| 342 | `XcPKDecPrivate` | stdcall, 12 ABI bytes | `XcPKDecPrivate` | [XcPKDecPrivate](Runtime-Calls#xcpkdecprivate) |
| 343 | `XcPKGetKeyLen` | stdcall, 4 ABI bytes | `XcPKGetKeyLen` | [XcPKGetKeyLen](Runtime-Calls#xcpkgetkeylen) |
| 344 | `XcVerifyPKCS1Signature` | stdcall, 12 ABI bytes | `XcVerifyPKCS1Signature` | [XcVerifyPKCS1Signature](Runtime-Calls#xcverifypkcs1signature) |
| 345 | `XcModExp` | stdcall, 20 ABI bytes | `XcModExp` | [XcModExp](Runtime-Calls#xcmodexp) |
| 346 | `XcDESKeyParity` | stdcall, 8 ABI bytes | `XcDESKeyParity` | [XcDESKeyParity](Runtime-Calls#xcdeskeyparity) |
| 347 | `XcKeyTable` | stdcall, 12 ABI bytes | `XcKeyTable` | [XcKeyTable](Runtime-Calls#xckeytable) |
| 348 | `XcBlockCrypt` | stdcall, 20 ABI bytes | `XcBlockCrypt` | [XcBlockCrypt](Runtime-Calls#xcblockcrypt) |
| 349 | `XcBlockCryptCBC` | stdcall, 28 ABI bytes | `XcBlockCryptCBC` | [XcBlockCryptCBC](Runtime-Calls#xcblockcryptcbc) |
| 350 | `XcCryptService` | stdcall, 8 ABI bytes | `XcCryptService` | [XcCryptService](Runtime-Calls#xccryptservice) |
| 351 | `XcUpdateCrypto` | stdcall, 8 ABI bytes | `XcUpdateCrypto` | [XcUpdateCrypto](Runtime-Calls#xcupdatecrypto) |
| 352 | `RtlRip` | stdcall, 12 ABI bytes | `XeRtlRip` | [RtlRip](Runtime-Calls#rtlrip) |
| 353 | `XboxLANKey` | data | `XboxLANKey` | [XboxLANKey](Runtime-Calls#xboxlankey) |
| 354 | `XboxAlternateSignatureKeys` | data | `XboxAlternateSignatureKeys` | [XboxAlternateSignatureKeys](Runtime-Calls#xboxalternatesignaturekeys) |
| 355 | `XePublicKeyData` | data | `XePublicKeyData` | [XePublicKeyData](Runtime-Calls#xepublickeydata) |
| 356 | `HalBootSMCVideoMode` | data | `HalBootSMCVideoMode` | [HalBootSMCVideoMode](Kernel-Calls#halbootsmcvideomode) |
| 357 | `IdexChannelObject` | data | `IdexChannelObject` | [IdexChannelObject](Runtime-Calls#idexchannelobject) |
| 358 | `HalIsResetOrShutdownPending` | stdcall, 0 ABI bytes | `HalIsResetOrShutdownPending` | [HalIsResetOrShutdownPending](Kernel-Calls#halisresetorshutdownpending) |
| 359 | `IoMarkIrpMustComplete` | stdcall, 4 ABI bytes | `IoMarkIrpMustComplete` | [IoMarkIrpMustComplete](Kernel-Calls#iomarkirpmustcomplete) |
| 360 | `HalInitiateShutdown` | stdcall, 0 ABI bytes | `HalInitiateShutdown` | [HalInitiateShutdown](Kernel-Calls#halinitiateshutdown) |
| 361 | `RtlSnprintf` | cdecl, 0 ABI bytes | `RtlSnprintf` | [RtlSnprintf](Runtime-Calls#rtlsnprintf) |
| 362 | `RtlSprintf` | cdecl, 0 ABI bytes | `RtlSprintf` | [RtlSprintf](Runtime-Calls#rtlsprintf) |
| 363 | `RtlVsnprintf` | cdecl, 0 ABI bytes | `RtlVsnprintf` | [RtlVsnprintf](Runtime-Calls#rtlvsnprintf) |
| 364 | `RtlVsprintf` | cdecl, 0 ABI bytes | `RtlVsprintf` | [RtlVsprintf](Runtime-Calls#rtlvsprintf) |
| 365 | `HalEnableSecureTrayEject` | stdcall, 0 ABI bytes | `HalEnableSecureTrayEject` | [HalEnableSecureTrayEject](Kernel-Calls#halenablesecuretrayeject) |
| 366 | `HalWriteSMCScratchRegister` | stdcall, 4 ABI bytes | `HalWriteSMCScratchRegister` | [HalWriteSMCScratchRegister](Kernel-Calls#halwritesmcscratchregister) |
| 374 | `MmDbgAllocateMemory` | stdcall, 8 ABI bytes | `bugcheck stub E0000002` | [MmDbgAllocateMemory](Runtime-Calls#mmdbgallocatememory) |
| 375 | `MmDbgFreeMemory` | stdcall, 8 ABI bytes | `bugcheck stub E0000002` | [MmDbgFreeMemory](Runtime-Calls#mmdbgfreememory) |
| 376 | `MmDbgQueryAvailablePages` | stdcall, 0 ABI bytes | `bugcheck stub E0000002` | [MmDbgQueryAvailablePages](Runtime-Calls#mmdbgqueryavailablepages) |
| 377 | `MmDbgReleaseAddress` | stdcall, 8 ABI bytes | `bugcheck stub E0000002` | [MmDbgReleaseAddress](Runtime-Calls#mmdbgreleaseaddress) |
| 378 | `MmDbgWriteCheck` | stdcall, 8 ABI bytes | `bugcheck stub E0000002` | [MmDbgWriteCheck](Runtime-Calls#mmdbgwritecheck) |
