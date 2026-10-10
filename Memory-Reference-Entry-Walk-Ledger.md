# Reference entry-walk ledger

This publishes all 1,361 original metadata rows. They are inferred entry walks, **not certified compiler functions**. Each row excludes called helpers; exclusive/shared means overlap within this decoder coverage. Summed decoded bytes are 221,954, while their disjoint union is 220,530; summing envelopes yields 1,060,582 and is not a memory charge. Startup/any-phase coverage does not imply runtime use. Missing entry coverage does not prove never used; shared tails can have body coverage through another entry. The retained reference image remains 45 physical pages / 180 KiB.

See [[Memory-Reference-Deep-Census]] for identities, physical layout, ROM evidence and method limits. Public identifiers are compatibility names; other entries use anonymous investigator labels. No code, pointers stored in tables, reconstructed control-flow edges or private internal names are published.

| Walk ID / public API | Origin | Entry region | Envelope bytes (not size) | Decoded bytes | Exclusive bytes | Shared bytes | Unresolved indirect sites | Entry seen, any phase | Entry seen, runtime | Body seen, any phase |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| ExInterlockedAddLargeStatistic | public export | retained | 7 | 7 | 7 | 0 | 0 | False | False | False |
| ExfInterlockedInsertHeadList | public export | retained | 22 | 22 | 22 | 0 | 0 | False | False | False |
| ExfInterlockedInsertTailList | public export | retained | 23 | 23 | 23 | 0 | 0 | False | False | False |
| ExfInterlockedRemoveHeadList | public export | retained | 21 | 21 | 21 | 0 | 0 | False | False | False |
| InterlockedPopEntrySList | public export | retained | 33 | 33 | 33 | 0 | 0 | True | True | True |
| InterlockedPushEntrySList | public export | retained | 31 | 31 | 31 | 0 | 0 | True | True | True |
| InterlockedFlushSList | public export | retained | 33 | 33 | 33 | 0 | 0 | False | False | False |
| InterlockedExchange | public export | retained | 8 | 8 | 8 | 0 | 0 | True | True | True |
| InterlockedIncrement | public export | retained | 10 | 10 | 10 | 0 | 0 | False | False | False |
| InterlockedDecrement | public export | retained | 10 | 10 | 10 | 0 | 0 | False | False | False |
| InterlockedCompareExchange | public export | retained | 10 | 10 | 10 | 0 | 0 | False | False | False |
| ExInterlockedCompareExchange64 | public export | retained | 27 | 27 | 27 | 0 | 0 | False | False | False |
| InterlockedExchangeAdd | public export | retained | 6 | 6 | 6 | 0 | 0 | False | False | False |
| ExAcquireReadWriteLockExclusive | public export | retained | 35 | 35 | 35 | 0 | 0 | False | False | False |
| ExAcquireReadWriteLockShared | public export | retained | 48 | 48 | 48 | 0 | 0 | False | False | False |
| ExReleaseReadWriteLock | public export | retained | 86 | 86 | 86 | 0 | 0 | False | False | False |
| anonymous_0016 | direct-call target or image entry | retained | 79 | 79 | 79 | 0 | 0 | True | False | True |
| ExAllocatePoolWithTag | public export | retained | 439 | 439 | 439 | 0 | 0 | True | True | True |
| ExFreePool | public export | retained | 349 | 349 | 349 | 0 | 0 | True | True | True |
| ExQueryPoolBlockSize | public export | retained | 31 | 31 | 31 | 0 | 0 | True | True | True |
| ExAllocatePool | public export | retained | 17 | 17 | 17 | 0 | 0 | True | True | True |
| NtClearEvent | public export | retained | 49 | 49 | 49 | 0 | 0 | False | False | False |
| NtCreateEvent | public export | retained | 107 | 107 | 107 | 0 | 0 | False | False | False |
| NtPulseEvent | public export | retained | 67 | 67 | 67 | 0 | 0 | False | False | False |
| NtQueryEvent | public export | retained | 60 | 60 | 60 | 0 | 0 | False | False | False |
| NtSetEvent | public export | retained | 67 | 67 | 67 | 0 | 0 | False | False | False |
| ExInitializeReadWriteLock | public export | retained | 55 | 55 | 55 | 0 | 0 | False | False | False |
| ExInterlockedAddLargeInteger | public export | retained | 49 | 49 | 49 | 0 | 0 | False | False | False |
| NtCreateMutant | public export | retained | 58 | 58 | 58 | 0 | 0 | True | True | True |
| NtReleaseMutant | public export | retained | 88 | 88 | 88 | 0 | 0 | True | True | True |
| NtQueryMutant | public export | retained | 80 | 80 | 80 | 0 | 0 | False | False | False |
| anonymous_0031 | direct-call target or image entry | retained | 42 | 42 | 42 | 0 | 0 | True | False | True |
| anonymous_0032 | direct-call target or image entry | retained | 83 | 83 | 83 | 0 | 0 | True | False | True |
| anonymous_0033 | direct-call target or image entry | retained | 97 | 97 | 97 | 0 | 0 | True | True | True |
| anonymous_0034 | direct-call target or image entry | retained | 105 | 105 | 105 | 0 | 0 | False | False | False |
| anonymous_0035 | direct-call target or image entry | retained | 35 | 35 | 35 | 0 | 0 | True | False | True |
| ExQueryNonVolatileSetting | public export | retained | 397 | 397 | 397 | 0 | 0 | True | True | True |
| ExSaveNonVolatileSetting | public export | retained | 471 | 471 | 471 | 0 | 0 | False | False | False |
| ExReadWriteRefurbInfo | public export | retained | 262 | 262 | 262 | 0 | 0 | False | False | False |
| ExRaiseException | public export | retained | 152 | 152 | 152 | 0 | 0 | False | False | False |
| ExRaiseStatus | public export | retained | 178 | 178 | 178 | 0 | 0 | False | False | False |
| NtCreateSemaphore | public export | retained | 85 | 85 | 85 | 0 | 0 | False | False | False |
| NtQuerySemaphore | public export | retained | 60 | 60 | 60 | 0 | 0 | False | False | False |
| NtReleaseSemaphore | public export | retained | 102 | 102 | 102 | 0 | 0 | False | False | False |
| NtCreateTimer | public export | retained | 105 | 105 | 105 | 0 | 0 | False | False | False |
| NtCancelTimer | public export | retained | 156 | 156 | 156 | 0 | 0 | False | False | False |
| NtQueryTimer | public export | retained | 100 | 100 | 100 | 0 | 0 | False | False | False |
| anonymous_0047 | direct-call target or image entry | retained | 171 | 171 | 171 | 0 | 0 | True | True | True |
| NtSetTimerEx | public export | retained | 366 | 366 | 366 | 0 | 0 | False | False | False |
| NtSetSystemTime | public export | retained | 125 | 125 | 125 | 0 | 0 | False | False | False |
| HalRequestSoftwareInterrupt | public export | retained | 50 | 50 | 50 | 0 | 1 | True | True | True |
| HalClearSoftwareInterrupt | public export | retained | 16 | 16 | 16 | 0 | 0 | True | True | True |
| anonymous_0052 | observed indirect-entry candidate | retained | 650 | 186 | 84 | 102 | 0 | True | False | True |
| KfRaiseIrql | public export | retained | 14 | 14 | 14 | 0 | 0 | True | True | True |
| KeRaiseIrqlToDpcLevel | public export | retained | 15 | 15 | 15 | 0 | 0 | True | True | True |
| KeRaiseIrqlToSynchLevel | public export | retained | 15 | 15 | 15 | 0 | 0 | True | False | True |
| KfLowerIrql | public export | retained | 83 | 82 | 82 | 0 | 2 | True | True | True |
| anonymous_0057 | direct-call target or image entry | retained | 129 | 126 | 126 | 0 | 2 | True | True | True |
| anonymous_0058 | observed indirect-entry candidate | retained | 99 | 99 | 99 | 0 | 1 | True | True | True |
| KeGetCurrentIrql | public export | retained | 8 | 8 | 8 | 0 | 0 | True | True | True |
| anonymous_0060 | observed indirect-entry candidate | retained | 3 | 3 | 3 | 0 | 0 | True | True | True |
| anonymous_0061 | observed indirect-entry candidate | retained | 3 | 3 | 3 | 0 | 0 | True | False | True |
| anonymous_0062 | observed indirect-entry candidate | retained | 3 | 3 | 3 | 0 | 0 | True | False | True |
| anonymous_0063 | direct-call target or image entry | retained | 48 | 48 | 0 | 48 | 0 | True | False | True |
| anonymous_0064 | direct-call target or image entry | retained | 57 | 57 | 57 | 0 | 0 | True | False | True |
| HalReadSMBusValue | public export | retained | 154 | 154 | 154 | 0 | 0 | True | False | True |
| anonymous_0066 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | True | False | True |
| HalWriteSMBusValue | public export | retained | 133 | 133 | 133 | 0 | 0 | True | False | True |
| anonymous_0068 | direct-call target or image entry | retained | 107 | 107 | 107 | 0 | 0 | False | False | False |
| anonymous_0069 | direct-call target or image entry | retained | 26664 | 157 | 90 | 67 | 0 | True | False | True |
| anonymous_0070 | observed indirect-entry candidate | retained | 162 | 162 | 162 | 0 | 1 | True | False | True |
| anonymous_0071 | direct-call target or image entry | retained | 189 | 189 | 189 | 0 | 0 | True | False | True |
| HalReadSMCTrayState | public export | retained | 132 | 132 | 132 | 0 | 0 | True | False | True |
| anonymous_0073 | direct-call target or image entry | retained | 31 | 31 | 31 | 0 | 0 | False | False | False |
| HalIsResetOrShutdownPending | public export | retained | 11 | 11 | 11 | 0 | 0 | True | False | True |
| HalInitiateShutdown | public export | retained | 26664 | 113 | 46 | 67 | 0 | False | False | False |
| HalWriteSMCScratchRegister | public export | retained | 24 | 24 | 24 | 0 | 0 | True | False | True |
| HalEnableSecureTrayEject | public export | retained | 34 | 34 | 34 | 0 | 0 | False | False | False |
| anonymous_0078 | observed indirect-entry candidate | retained | 2952 | 191 | 45 | 146 | 0 | True | True | True |
| anonymous_0079 | observed indirect-entry candidate | retained | 3025 | 179 | 33 | 146 | 0 | True | False | True |
| HalDisableSystemInterrupt | public export | retained | 43 | 43 | 43 | 0 | 0 | True | False | True |
| HalEnableSystemInterrupt | public export | retained | 96 | 96 | 96 | 0 | 0 | True | False | True |
| HalGetInterruptVector | public export | retained | 34 | 34 | 34 | 0 | 0 | True | False | True |
| anonymous_0083 | observed indirect-entry candidate | retained | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_0084 | observed indirect-entry candidate | retained | 39 | 39 | 39 | 0 | 0 | True | True | True |
| anonymous_0085 | observed indirect-entry candidate | retained | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_0086 | observed indirect-entry candidate | retained | 39 | 39 | 39 | 0 | 0 | True | False | True |
| HalReadWritePCISpace | public export | retained | 117 | 117 | 117 | 0 | 1 | True | True | True |
| anonymous_0088 | direct-call target or image entry | retained | 2 | 2 | 2 | 0 | 0 | False | False | False |
| HalRegisterShutdownNotification | public export | retained | 135 | 135 | 135 | 0 | 0 | True | False | True |
| anonymous_0090 | direct-call target or image entry | retained | 31 | 31 | 31 | 0 | 0 | False | False | False |
| HalReturnToFirmware | public export | retained | 123 | 123 | 123 | 0 | 1 | False | False | False |
| KeQueryPerformanceCounter | public export | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| KeQueryPerformanceFrequency | public export | retained | 8 | 8 | 8 | 0 | 0 | False | False | False |
| KeStallExecutionProcessor | public export | retained | 56 | 42 | 42 | 0 | 0 | True | False | True |
| READ_PORT_BUFFER_UCHAR | public export | retained | 21 | 21 | 21 | 0 | 0 | False | False | False |
| READ_PORT_BUFFER_USHORT | public export | retained | 22 | 22 | 22 | 0 | 0 | False | False | False |
| READ_PORT_BUFFER_ULONG | public export | retained | 21 | 21 | 21 | 0 | 0 | True | False | True |
| WRITE_PORT_BUFFER_UCHAR | public export | retained | 21 | 21 | 21 | 0 | 0 | False | False | False |
| WRITE_PORT_BUFFER_USHORT | public export | retained | 22 | 22 | 22 | 0 | 0 | True | False | True |
| WRITE_PORT_BUFFER_ULONG | public export | retained | 21 | 21 | 21 | 0 | 0 | True | False | True |
| anonymous_0101 | direct-call target or image entry | retained | 278 | 277 | 277 | 0 | 0 | True | False | True |
| anonymous_0102 | direct-call target or image entry | retained | 276 | 275 | 275 | 0 | 0 | False | False | False |
| anonymous_0103 | direct-call target or image entry | retained | 20 | 20 | 20 | 0 | 0 | True | False | True |
| anonymous_0104 | direct-call target or image entry | retained | 43 | 43 | 43 | 0 | 0 | True | False | True |
| anonymous_0105 | direct-call target or image entry | retained | 20 | 20 | 20 | 0 | 0 | False | False | False |
| anonymous_0106 | direct-call target or image entry | retained | 38 | 38 | 38 | 0 | 0 | False | False | False |
| anonymous_0107 | direct-call target or image entry | retained | 9 | 9 | 9 | 0 | 0 | True | False | True |
| anonymous_0108 | direct-call target or image entry | retained | 8 | 8 | 8 | 0 | 0 | True | False | True |
| anonymous_0109 | direct-call target or image entry | retained | 75 | 75 | 75 | 0 | 0 | True | False | True |
| anonymous_0110 | observed indirect-entry candidate | retained | 376 | 376 | 376 | 0 | 1 | True | False | True |
| IoAllocateIrp | public export | retained | 114 | 114 | 114 | 0 | 0 | True | False | True |
| IofCallDriver | public export | retained | 51 | 51 | 51 | 0 | 1 | True | False | True |
| anonymous_0113 | direct-call target or image entry | retained | 107 | 107 | 107 | 0 | 0 | True | True | True |
| IoCheckShareAccess | public export | retained | 301 | 301 | 301 | 0 | 0 | False | False | False |
| IoCreateDevice | public export | retained | 368 | 368 | 368 | 0 | 0 | True | False | True |
| IoCreateFile | public export | retained | 410 | 410 | 410 | 0 | 0 | True | False | True |
| IoCreateSymbolicLink | public export | retained | 61 | 61 | 61 | 0 | 0 | True | True | True |
| IoDeleteDevice | public export | retained | 60 | 60 | 60 | 0 | 0 | False | False | False |
| IoDeleteSymbolicLink | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| IoDismountVolume | public export | retained | 81 | 81 | 81 | 0 | 1 | False | False | False |
| IoDismountVolumeByName | public export | retained | 56 | 56 | 56 | 0 | 0 | False | False | False |
| IoFreeIrp | public export | retained | 40 | 40 | 40 | 0 | 0 | True | False | True |
| IoInitializeIrp | public export | retained | 83 | 83 | 83 | 0 | 0 | False | False | False |
| anonymous_0124 | direct-call target or image entry | retained | 39 | 39 | 39 | 0 | 0 | True | False | True |
| IoMarkIrpMustComplete | public export | retained | 28 | 28 | 28 | 0 | 0 | True | False | True |
| IoQueryFileInformation | public export | retained | 29 | 29 | 29 | 0 | 0 | False | False | False |
| IoQueryVolumeInformation | public export | retained | 29 | 29 | 29 | 0 | 0 | False | False | False |
| IoQueueThreadIrp | public export | retained | 51 | 51 | 51 | 0 | 0 | False | False | False |
| IoRemoveShareAccess | public export | retained | 73 | 73 | 73 | 0 | 0 | False | False | False |
| IoSetShareAccess | public export | retained | 206 | 206 | 206 | 0 | 0 | True | False | True |
| anonymous_0131 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 1 | False | False | False |
| anonymous_0132 | direct-call target or image entry | retained | 51 | 51 | 51 | 0 | 1 | False | False | False |
| anonymous_0133 | direct-call target or image entry | retained | 42 | 42 | 42 | 0 | 0 | False | False | False |
| IoStartNextPacket | public export | retained | 43 | 43 | 43 | 0 | 0 | False | False | False |
| IoStartNextPacketByKey | public export | retained | 52 | 52 | 52 | 0 | 0 | False | False | False |
| IoStartPacket | public export | retained | 104 | 104 | 104 | 0 | 1 | False | False | False |
| IoBuildAsynchronousFsdRequest | public export | retained | 113 | 113 | 113 | 0 | 0 | False | False | False |
| IoBuildDeviceIoControlRequest | public export | retained | 168 | 168 | 168 | 0 | 0 | True | False | True |
| IoBuildSynchronousFsdRequest | public export | retained | 88 | 88 | 88 | 0 | 0 | False | False | False |
| IofCompleteRequest | public export | retained | 489 | 489 | 489 | 0 | 1 | True | False | True |
| IoInvalidDeviceRequest | public export | retained | 26 | 26 | 26 | 0 | 0 | True | False | True |
| IoSynchronousDeviceIoControlRequest | public export | retained | 126 | 126 | 126 | 0 | 0 | True | False | True |
| IoSynchronousFsdRequest | public export | retained | 108 | 108 | 108 | 0 | 0 | False | False | False |
| NtCreateIoCompletion | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| NtQueryIoCompletion | public export | retained | 52 | 52 | 52 | 0 | 0 | False | False | False |
| NtRemoveIoCompletion | public export | retained | 167 | 167 | 167 | 0 | 0 | False | False | False |
| IoSetIoCompletion | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| NtSetIoCompletion | public export | retained | 64 | 64 | 64 | 0 | 0 | False | False | False |
| NtCreateFile | public export | retained | 41 | 41 | 41 | 0 | 0 | False | False | False |
| NtOpenFile | public export | retained | 37 | 37 | 37 | 0 | 0 | True | False | True |
| NtDeleteFile | public export | retained | 110 | 110 | 110 | 0 | 0 | False | False | False |
| NtQueryFullAttributesFile | public export | retained | 109 | 109 | 109 | 0 | 0 | False | False | False |
| NtUserIoApcDispatcher | public export | retained | 46 | 46 | 46 | 0 | 1 | False | False | False |
| NtFlushBuffersFile | public export | retained | 224 | 224 | 224 | 0 | 0 | False | False | False |
| NtDeviceIoControlFile | public export | retained | 44 | 44 | 44 | 0 | 0 | True | False | True |
| NtFsControlFile | public export | retained | 44 | 44 | 44 | 0 | 0 | False | False | False |
| NtQueryDirectoryFile | public export | retained | 281 | 281 | 281 | 0 | 0 | False | False | False |
| anonymous_0158 | direct-call target or image entry | retained | 46 | 46 | 46 | 0 | 0 | False | False | False |
| NtQueryInformationFile | public export | retained | 574 | 574 | 574 | 0 | 0 | False | False | False |
| NtSetInformationFile | public export | retained | 951 | 951 | 951 | 0 | 0 | False | False | False |
| NtQueryVolumeInformationFile | public export | retained | 335 | 335 | 335 | 0 | 0 | True | False | True |
| NtReadFile | public export | retained | 460 | 460 | 460 | 0 | 0 | True | False | True |
| NtReadFileScatter | public export | retained | 501 | 501 | 501 | 0 | 0 | False | False | False |
| NtWriteFile | public export | retained | 482 | 482 | 482 | 0 | 0 | False | False | False |
| NtWriteFileGather | public export | retained | 523 | 523 | 523 | 0 | 0 | False | False | False |
| anonymous_0166 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| anonymous_0167 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_0168 | direct-call target or image entry | retained | 46 | 46 | 46 | 0 | 1 | False | False | False |
| anonymous_0169 | direct-call target or image entry | retained | 62 | 62 | 62 | 0 | 0 | False | False | False |
| anonymous_0170 | direct-call target or image entry | retained | 51 | 51 | 51 | 0 | 0 | False | False | False |
| anonymous_0171 | direct-call target or image entry | retained | 48 | 48 | 48 | 0 | 0 | True | False | True |
| anonymous_0172 | direct-call target or image entry | retained | 171 | 171 | 171 | 0 | 0 | False | False | False |
| anonymous_0173 | direct-call target or image entry | retained | 51 | 51 | 51 | 0 | 0 | False | False | False |
| anonymous_0174 | observed indirect-entry candidate | retained | 469 | 469 | 469 | 0 | 0 | True | False | True |
| anonymous_0175 | direct-call target or image entry | retained | 104 | 104 | 104 | 0 | 0 | False | False | False |
| anonymous_0176 | direct-call target or image entry | retained | 318 | 318 | 318 | 0 | 0 | False | False | False |
| anonymous_0177 | direct-call target or image entry | retained | 164 | 164 | 164 | 0 | 0 | True | False | True |
| anonymous_0178 | direct-call target or image entry | retained | 324 | 324 | 324 | 0 | 0 | True | False | True |
| anonymous_0179 | direct-call target or image entry | retained | 122 | 122 | 122 | 0 | 0 | True | False | True |
| anonymous_0180 | observed indirect-entry candidate | retained | 1054 | 1054 | 1054 | 0 | 0 | True | False | True |
| anonymous_0181 | observed indirect-entry candidate | retained | 257 | 257 | 257 | 0 | 0 | True | False | True |
| anonymous_0182 | observed indirect-entry candidate | retained | 278 | 278 | 278 | 0 | 0 | True | False | True |
| anonymous_0183 | direct-call target or image entry | retained | 22 | 22 | 22 | 0 | 0 | True | False | True |
| anonymous_0184 | direct-call target or image entry | retained | 20 | 20 | 20 | 0 | 0 | True | False | True |
| anonymous_0185 | direct-call target or image entry | retained | 53 | 53 | 53 | 0 | 0 | True | False | True |
| KiUnlockDispatcherDatabase | public export | retained | 148 | 148 | 148 | 0 | 0 | True | True | True |
| anonymous_0187 | direct-call target or image entry | retained | 238 | 237 | 237 | 0 | 0 | True | True | True |
| anonymous_0188 | direct-call target or image entry | retained | 131 | 131 | 131 | 0 | 0 | True | True | True |
| anonymous_0189 | direct-call target or image entry | retained | 119 | 119 | 119 | 0 | 0 | True | True | True |
| anonymous_0190 | direct-call target or image entry | retained | 7 | 7 | 7 | 0 | 0 | True | False | True |
| anonymous_0191 | direct-call target or image entry | retained | 11 | 11 | 11 | 0 | 0 | True | False | True |
| anonymous_0192 | direct-call target or image entry | retained | 249 | 249 | 249 | 0 | 0 | True | True | True |
| KeAlertThread | public export | retained | 81 | 81 | 81 | 0 | 0 | False | False | False |
| KeAlertResumeThread | public export | retained | 103 | 103 | 103 | 0 | 0 | False | False | False |
| KeBoostPriorityThread | public export | retained | 73 | 73 | 73 | 0 | 0 | False | False | False |
| anonymous_0196 | direct-call target or image entry | retained | 30 | 30 | 30 | 0 | 0 | True | True | True |
| anonymous_0197 | direct-call target or image entry | retained | 30 | 30 | 30 | 0 | 0 | True | True | True |
| anonymous_0198 | direct-call target or image entry | retained | 58 | 58 | 58 | 0 | 0 | True | True | True |
| KeQueryBasePriorityThread | public export | retained | 49 | 49 | 49 | 0 | 0 | False | False | False |
| anonymous_0200 | direct-call target or image entry | retained | 28 | 28 | 28 | 0 | 0 | True | True | True |
| KeResumeThread | public export | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| KeSetBasePriorityThread | public export | retained | 206 | 206 | 206 | 0 | 0 | False | False | False |
| KeSetDisableBoostThread | public export | retained | 34 | 34 | 34 | 0 | 0 | False | False | False |
| KeSetPriorityThread | public export | retained | 57 | 57 | 57 | 0 | 0 | True | True | True |
| KeSuspendThread | public export | retained | 91 | 91 | 91 | 0 | 0 | False | False | False |
| anonymous_0206 | direct-call target or image entry | retained | 154 | 154 | 154 | 0 | 0 | True | True | True |
| KeTestAlertThread | public export | retained | 66 | 66 | 66 | 0 | 0 | False | False | False |
| anonymous_0208 | direct-call target or image entry | retained | 85 | 85 | 85 | 0 | 0 | True | True | True |
| anonymous_0209 | direct-call target or image entry | retained | 42 | 42 | 42 | 0 | 0 | False | False | False |
| KeBugCheckEx | public export | retained | 110 | 110 | 110 | 0 | 0 | False | False | False |
| KeBugCheck | public export | retained | 16 | 16 | 16 | 0 | 0 | False | False | False |
| KeInitializeTimerEx | public export | retained | 45 | 45 | 45 | 0 | 0 | True | True | True |
| KeCancelTimer | public export | retained | 47 | 47 | 47 | 0 | 0 | True | False | True |
| KeSetTimerEx | public export | retained | 186 | 186 | 186 | 0 | 0 | True | False | True |
| KeSetTimer | public export | retained | 26 | 26 | 26 | 0 | 0 | False | False | False |
| KeInitializeInterrupt | public export | retained | 109 | 109 | 109 | 0 | 0 | True | False | True |
| KeConnectInterrupt | public export | retained | 128 | 128 | 128 | 0 | 0 | True | False | True |
| KeDisconnectInterrupt | public export | retained | 104 | 104 | 104 | 0 | 0 | True | False | True |
| anonymous_0219 | direct-call target or image entry | retained | 91 | 91 | 91 | 0 | 0 | False | False | False |
| anonymous_0220 | direct-call target or image entry | retained | 106 | 106 | 106 | 0 | 0 | True | True | True |
| KeDelayExecutionThread | public export | retained | 465 | 465 | 465 | 0 | 0 | True | True | True |
| KeWaitForMultipleObjects | public export | retained | 769 | 769 | 769 | 0 | 0 | False | False | False |
| KeWaitForSingleObject | public export | retained | 620 | 620 | 620 | 0 | 0 | True | True | True |
| KeQueryInterruptTime | public export | retained | 24 | 24 | 24 | 0 | 0 | False | False | False |
| KeQuerySystemTime | public export | retained | 35 | 35 | 35 | 0 | 0 | True | True | True |
| anonymous_0226 | direct-call target or image entry | retained | 352 | 352 | 352 | 0 | 0 | True | False | True |
| KeEnterCriticalRegion | public export | retained | 9 | 9 | 9 | 0 | 0 | False | False | False |
| KeLeaveCriticalRegion | public export | retained | 35 | 35 | 35 | 0 | 0 | False | False | False |
| KeGetCurrentThread | public export | retained | 6 | 6 | 6 | 0 | 0 | True | True | True |
| KeIsExecutingDpc | public export | retained | 6 | 6 | 6 | 0 | 0 | False | False | False |
| KeInitializeApc | public export | retained | 68 | 68 | 68 | 0 | 0 | True | True | True |
| anonymous_0232 | direct-call target or image entry | retained | 67 | 67 | 67 | 0 | 0 | True | True | True |
| KeInsertQueueApc | public export | retained | 63 | 63 | 63 | 0 | 0 | True | False | True |
| anonymous_0234 | direct-call target or image entry | retained | 91 | 91 | 91 | 0 | 0 | False | False | False |
| KeInitializeDeviceQueue | public export | retained | 28 | 28 | 28 | 0 | 0 | True | False | True |
| KeInsertDeviceQueue | public export | retained | 46 | 46 | 46 | 0 | 0 | True | False | True |
| KeInsertByKeyDeviceQueue | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| KeRemoveDeviceQueue | public export | retained | 37 | 37 | 37 | 0 | 0 | True | False | True |
| KeRemoveByKeyDeviceQueue | public export | retained | 79 | 79 | 79 | 0 | 0 | False | False | False |
| KeRemoveEntryDeviceQueue | public export | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| KeInitializeDpc | public export | retained | 30 | 30 | 30 | 0 | 0 | True | False | True |
| KeRemoveQueueDpc | public export | retained | 33 | 33 | 33 | 0 | 0 | True | False | True |
| KeInsertQueueDpc | public export | retained | 120 | 120 | 120 | 0 | 0 | True | True | True |
| KeInitializeEvent | public export | retained | 33 | 33 | 33 | 0 | 0 | True | True | True |
| KeResetEvent | public export | retained | 30 | 30 | 30 | 0 | 0 | False | False | False |
| KeSetEventBoostPriority | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| KePulseEvent | public export | retained | 86 | 86 | 86 | 0 | 0 | False | False | False |
| KeSetEvent | public export | retained | 119 | 119 | 119 | 0 | 0 | True | True | True |
| KeInitializeMutant | public export | retained | 93 | 93 | 93 | 0 | 0 | True | True | True |
| KeReleaseMutant | public export | retained | 165 | 165 | 165 | 0 | 0 | True | True | True |
| KeInitializeQueue | public export | retained | 66 | 66 | 66 | 0 | 0 | False | False | False |
| KeRundownQueue | public export | retained | 73 | 73 | 73 | 0 | 0 | False | False | False |
| anonymous_0253 | direct-call target or image entry | retained | 61 | 61 | 61 | 0 | 0 | False | False | False |
| KeRemoveQueue | public export | retained | 457 | 457 | 457 | 0 | 0 | False | False | False |
| anonymous_0255 | direct-call target or image entry | retained | 162 | 162 | 162 | 0 | 0 | False | False | False |
| KeInsertQueue | public export | retained | 40 | 40 | 40 | 0 | 0 | False | False | False |
| KeInsertHeadQueue | public export | retained | 40 | 40 | 40 | 0 | 0 | False | False | False |
| KeInitializeSemaphore | public export | retained | 36 | 36 | 36 | 0 | 0 | True | True | True |
| KeReleaseSemaphore | public export | retained | 117 | 117 | 117 | 0 | 0 | False | False | False |
| KeSaveFloatingPointState | public export | retained | 336 | 336 | 336 | 0 | 0 | False | False | False |
| KeRestoreFloatingPointState | public export | retained | 270 | 270 | 270 | 0 | 0 | False | False | False |
| anonymous_0262 | direct-call target or image entry | retained | 34 | 34 | 34 | 0 | 0 | True | False | True |
| KeSetPriorityProcess | public export | retained | 250 | 250 | 250 | 0 | 0 | False | False | False |
| KeSynchronizeExecution | public export | retained | 45 | 45 | 45 | 0 | 1 | True | False | True |
| NtYieldExecution | public export | retained | 166 | 166 | 166 | 0 | 0 | False | False | False |
| anonymous_0266 | direct-call target or image entry | retained | 202 | 202 | 137 | 65 | 0 | False | False | True |
| anonymous_0267 | direct-call target or image entry | retained | 38 | 38 | 6 | 32 | 0 | True | True | True |
| anonymous_0268 | observed indirect-entry candidate | retained | 60 | 60 | 28 | 32 | 1 | True | True | True |
| anonymous_0269 | direct-call target or image entry | retained | 8 | 8 | 8 | 0 | 0 | False | False | False |
| anonymous_0270 | direct-call target or image entry | retained | 13 | 13 | 13 | 0 | 0 | False | False | False |
| anonymous_0271 | direct-call target or image entry | retained | 17 | 17 | 17 | 0 | 0 | False | False | False |
| anonymous_0272 | direct-call target or image entry | retained | 204 | 204 | 204 | 0 | 0 | True | False | True |
| anonymous_0273 | direct-call target or image entry | retained | 238 | 238 | 238 | 0 | 3 | True | False | True |
| anonymous_0274 | direct-call target or image entry | retained | 146 | 146 | 146 | 0 | 2 | False | False | False |
| anonymous_0275 | direct-call target or image entry | retained | 136 | 136 | 136 | 0 | 0 | True | True | True |
| anonymous_0276 | direct-call target or image entry | retained | 187 | 187 | 187 | 0 | 0 | True | True | True |
| anonymous_0277 | direct-call target or image entry | retained | 190 | 190 | 190 | 0 | 0 | True | True | True |
| anonymous_0278 | direct-call target or image entry | retained | 187 | 187 | 187 | 0 | 0 | True | True | True |
| anonymous_0279 | direct-call target or image entry | retained | 125 | 125 | 125 | 0 | 0 | False | False | False |
| anonymous_0280 | direct-call target or image entry | retained | 218 | 218 | 218 | 0 | 0 | True | True | True |
| anonymous_0281 | direct-call target or image entry | retained | 272 | 272 | 272 | 0 | 1 | True | True | True |
| anonymous_0282 | direct-call target or image entry | retained | 126 | 126 | 126 | 0 | 0 | True | True | True |
| anonymous_0283 | observed indirect-entry candidate | retained | 175 | 175 | 175 | 0 | 0 | True | True | True |
| anonymous_0284 | direct-call target or image entry | retained | 133 | 133 | 133 | 0 | 0 | True | True | True |
| anonymous_0285 | direct-call target or image entry | retained | 256 | 256 | 256 | 0 | 0 | True | True | True |
| anonymous_0286 | direct-call target or image entry | retained | 142 | 142 | 142 | 0 | 0 | True | True | True |
| anonymous_0287 | direct-call target or image entry | retained | 125 | 125 | 125 | 0 | 0 | False | False | False |
| anonymous_0288 | direct-call target or image entry | retained | 80 | 80 | 80 | 0 | 0 | True | False | True |
| anonymous_0289 | direct-call target or image entry | retained | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_0290 | direct-call target or image entry | retained | 292 | 292 | 292 | 0 | 0 | True | False | True |
| anonymous_0291 | direct-call target or image entry | retained | 136 | 136 | 136 | 0 | 0 | True | True | True |
| anonymous_0292 | direct-call target or image entry | retained | 71 | 71 | 71 | 0 | 0 | True | False | True |
| anonymous_0293 | direct-call target or image entry | retained | 91 | 91 | 91 | 0 | 0 | True | False | True |
| anonymous_0294 | direct-call target or image entry | retained | 244 | 244 | 244 | 0 | 0 | True | False | True |
| FscGetCacheSize | public export | retained | 6 | 6 | 6 | 0 | 0 | False | False | False |
| anonymous_0296 | direct-call target or image entry | retained | 88 | 88 | 88 | 0 | 0 | True | False | True |
| anonymous_0297 | direct-call target or image entry | retained | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_0298 | direct-call target or image entry | retained | 110 | 110 | 110 | 0 | 0 | True | False | True |
| anonymous_0299 | direct-call target or image entry | retained | 141 | 141 | 141 | 0 | 0 | False | False | False |
| anonymous_0300 | direct-call target or image entry | retained | 16 | 16 | 16 | 0 | 0 | False | False | False |
| FscInvalidateIdleBlocks | public export | retained | 121 | 121 | 121 | 0 | 0 | False | False | False |
| anonymous_0302 | direct-call target or image entry | retained | 411 | 411 | 411 | 0 | 0 | False | False | False |
| FscSetCacheSize | public export | retained | 102 | 102 | 102 | 0 | 0 | True | False | True |
| anonymous_0304 | direct-call target or image entry | retained | 97 | 97 | 97 | 0 | 0 | True | False | True |
| anonymous_0305 | direct-call target or image entry | retained | 57 | 57 | 57 | 0 | 0 | False | False | False |
| anonymous_0306 | direct-call target or image entry | retained | 104 | 104 | 104 | 0 | 0 | True | False | True |
| anonymous_0307 | direct-call target or image entry | retained | 114 | 114 | 114 | 0 | 0 | False | False | False |
| anonymous_0308 | direct-call target or image entry | retained | 538 | 538 | 538 | 0 | 0 | True | False | True |
| anonymous_0309 | direct-call target or image entry | retained | 257 | 257 | 257 | 0 | 0 | True | False | True |
| anonymous_0310 | direct-call target or image entry | retained | 356 | 356 | 356 | 0 | 0 | True | False | True |
| MmGetPhysicalAddress | public export | retained | 78 | 78 | 78 | 0 | 0 | True | True | True |
| MmAllocateContiguousMemoryEx | public export | retained | 450 | 450 | 450 | 0 | 0 | True | False | True |
| MmQueryAllocationSize | public export | retained | 61 | 61 | 61 | 0 | 0 | True | True | True |
| MmPersistContiguousMemory | public export | retained | 96 | 96 | 96 | 0 | 0 | False | False | False |
| MmMapIoSpace | public export | retained | 201 | 201 | 201 | 0 | 0 | True | False | True |
| MmUnmapIoSpace | public export | retained | 83 | 83 | 83 | 0 | 0 | True | False | True |
| MmLockUnlockBufferPages | public export | retained | 143 | 143 | 143 | 0 | 0 | True | False | True |
| MmLockUnlockPhysicalPage | public export | retained | 62 | 62 | 62 | 0 | 0 | False | False | False |
| anonymous_0319 | direct-call target or image entry | retained | 258 | 258 | 258 | 0 | 0 | False | False | False |
| anonymous_0320 | direct-call target or image entry | retained | 171 | 171 | 171 | 0 | 0 | False | False | False |
| MmClaimGpuInstanceMemory | public export | retained | 188 | 188 | 188 | 0 | 0 | True | False | True |
| MmAllocateContiguousMemory | public export | retained | 20 | 20 | 20 | 0 | 0 | False | False | False |
| MmFreeContiguousMemory | public export | retained | 99 | 99 | 99 | 0 | 0 | True | False | True |
| MmIsAddressValid | public export | retained | 80 | 80 | 80 | 0 | 0 | True | True | True |
| anonymous_0325 | direct-call target or image entry | retained | 134 | 134 | 134 | 0 | 0 | True | True | True |
| anonymous_0326 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | True | True | True |
| anonymous_0327 | direct-call target or image entry | retained | 56 | 56 | 56 | 0 | 0 | True | False | True |
| MmQueryAddressProtect | public export | retained | 97 | 97 | 97 | 0 | 0 | False | False | False |
| MmQueryStatistics | public export | retained | 118 | 118 | 118 | 0 | 0 | True | True | True |
| anonymous_0330 | direct-call target or image entry | retained | 228 | 228 | 228 | 0 | 1 | True | True | True |
| anonymous_0331 | direct-call target or image entry | retained | 186 | 186 | 186 | 0 | 0 | True | True | True |
| MmSetAddressProtect | public export | retained | 131 | 131 | 131 | 0 | 0 | False | False | False |
| MmAllocateSystemMemory | public export | retained | 30 | 30 | 30 | 0 | 0 | False | False | False |
| MmFreeSystemMemory | public export | retained | 21 | 21 | 21 | 0 | 0 | False | False | False |
| anonymous_0335 | direct-call target or image entry | retained | 28 | 28 | 28 | 0 | 0 | True | True | True |
| anonymous_0336 | direct-call target or image entry | retained | 19 | 19 | 19 | 0 | 0 | True | True | True |
| MmCreateKernelStack | public export | retained | 42 | 42 | 42 | 0 | 0 | True | True | True |
| MmDeleteKernelStack | public export | retained | 32 | 32 | 32 | 0 | 0 | True | True | True |
| anonymous_0339 | direct-call target or image entry | retained | 232 | 232 | 232 | 0 | 0 | True | False | True |
| anonymous_0340 | direct-call target or image entry | retained | 131 | 131 | 131 | 0 | 0 | True | False | True |
| anonymous_0341 | direct-call target or image entry | retained | 199 | 199 | 199 | 0 | 0 | True | False | True |
| anonymous_0342 | direct-call target or image entry | retained | 105 | 105 | 105 | 0 | 0 | False | False | False |
| NtQueryVirtualMemory | public export | retained | 516 | 516 | 516 | 0 | 0 | False | False | False |
| NtProtectVirtualMemory | public export | retained | 387 | 387 | 387 | 0 | 0 | True | False | True |
| NtAllocateVirtualMemory | public export | retained | 1076 | 1047 | 1047 | 0 | 1 | True | True | True |
| NtFreeVirtualMemory | public export | retained | 684 | 684 | 684 | 0 | 0 | False | False | False |
| anonymous_0347 | direct-call target or image entry | retained | 225 | 225 | 225 | 0 | 0 | True | True | True |
| anonymous_0348 | direct-call target or image entry | retained | 340 | 340 | 340 | 0 | 1 | True | True | True |
| anonymous_0349 | direct-call target or image entry | retained | 129 | 129 | 129 | 0 | 0 | True | True | True |
| anonymous_0350 | direct-call target or image entry | retained | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_0351 | direct-call target or image entry | retained | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_0352 | direct-call target or image entry | retained | 114 | 114 | 114 | 0 | 0 | True | True | True |
| anonymous_0353 | observed indirect-entry candidate | retained | 49 | 49 | 49 | 0 | 0 | True | True | True |
| anonymous_0354 | direct-call target or image entry | retained | 26 | 26 | 26 | 0 | 0 | True | True | True |
| anonymous_0355 | direct-call target or image entry | retained | 81 | 81 | 81 | 0 | 0 | False | False | False |
| anonymous_0356 | observed indirect-entry candidate | retained | 127 | 127 | 127 | 0 | 0 | True | True | True |
| anonymous_0357 | direct-call target or image entry | retained | 355 | 355 | 355 | 0 | 0 | False | False | False |
| anonymous_0358 | direct-call target or image entry | retained | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_0359 | direct-call target or image entry | retained | 56 | 56 | 56 | 0 | 0 | False | False | False |
| anonymous_0360 | direct-call target or image entry | retained | 415 | 415 | 415 | 0 | 0 | False | False | False |
| anonymous_0361 | direct-call target or image entry | retained | 42 | 42 | 42 | 0 | 0 | True | True | True |
| anonymous_0362 | direct-call target or image entry | retained | 38 | 38 | 38 | 0 | 0 | False | False | False |
| anonymous_0363 | direct-call target or image entry | retained | 92 | 92 | 92 | 0 | 0 | True | True | True |
| anonymous_0364 | direct-call target or image entry | retained | 384 | 384 | 384 | 0 | 0 | False | False | False |
| anonymous_0365 | direct-call target or image entry | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| anonymous_0366 | direct-call target or image entry | retained | 38 | 38 | 38 | 0 | 0 | True | True | True |
| anonymous_0367 | direct-call target or image entry | retained | 234 | 234 | 234 | 0 | 0 | True | True | True |
| anonymous_0368 | direct-call target or image entry | retained | 271 | 271 | 271 | 0 | 0 | False | False | False |
| anonymous_0369 | direct-call target or image entry | retained | 48 | 48 | 48 | 0 | 0 | True | True | True |
| anonymous_0370 | direct-call target or image entry | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| anonymous_0371 | direct-call target or image entry | retained | 42 | 42 | 42 | 0 | 0 | False | False | False |
| anonymous_0372 | direct-call target or image entry | retained | 125 | 125 | 125 | 0 | 0 | True | True | True |
| ObReferenceObjectByName | public export | retained | 29 | 29 | 29 | 0 | 0 | False | False | False |
| ObfReferenceObject | public export | retained | 28 | 28 | 28 | 0 | 0 | True | True | True |
| ObReferenceObjectByPointer | public export | retained | 45 | 45 | 45 | 0 | 0 | True | True | True |
| ObfDereferenceObject | public export | retained | 67 | 67 | 67 | 0 | 2 | True | True | True |
| ObOpenObjectByPointer | public export | retained | 80 | 80 | 80 | 0 | 0 | True | True | True |
| ObReferenceObjectByHandle | public export | retained | 119 | 119 | 119 | 0 | 0 | True | True | True |
| ObOpenObjectByName | public export | retained | 97 | 97 | 97 | 0 | 0 | True | True | True |
| anonymous_0380 | direct-call target or image entry | retained | 154 | 154 | 154 | 0 | 0 | False | False | False |
| NtClose | public export | retained | 136 | 136 | 136 | 0 | 1 | True | True | True |
| NtDuplicateObject | public export | retained | 77 | 77 | 77 | 0 | 0 | False | False | False |
| ObMakeTemporaryObject | public export | retained | 56 | 56 | 56 | 0 | 0 | False | False | False |
| anonymous_0384 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| NtCreateDirectoryObject | public export | retained | 58 | 58 | 58 | 0 | 0 | True | False | True |
| NtOpenDirectoryObject | public export | retained | 23 | 23 | 23 | 0 | 0 | False | False | False |
| NtQueryDirectoryObject | public export | retained | 239 | 239 | 239 | 0 | 0 | False | False | False |
| anonymous_0388 | direct-call target or image entry | retained | 58 | 58 | 58 | 0 | 0 | True | True | True |
| anonymous_0389 | direct-call target or image entry | retained | 164 | 164 | 164 | 0 | 0 | True | True | True |
| anonymous_0390 | direct-call target or image entry | retained | 502 | 502 | 502 | 0 | 1 | True | True | True |
| anonymous_0391 | direct-call target or image entry | retained | 305 | 305 | 305 | 0 | 1 | True | True | True |
| anonymous_0392 | direct-call target or image entry | retained | 146 | 146 | 146 | 0 | 0 | True | True | True |
| NtOpenSymbolicLinkObject | public export | retained | 23 | 23 | 23 | 0 | 0 | True | True | True |
| NtQuerySymbolicLinkObject | public export | retained | 119 | 119 | 119 | 0 | 0 | False | False | False |
| NtSignalAndWaitForSingleObjectEx | public export | retained | 277 | 219 | 219 | 0 | 0 | False | False | False |
| NtWaitForSingleObjectEx | public export | retained | 117 | 97 | 97 | 0 | 0 | True | True | True |
| NtWaitForMultipleObjectsEx | public export | retained | 371 | 345 | 345 | 0 | 0 | False | False | False |
| NtWaitForSingleObject | public export | retained | 22 | 22 | 22 | 0 | 0 | True | True | True |
| ObCreateObject | public export | retained | 270 | 270 | 270 | 0 | 2 | True | True | True |
| ObInsertObject | public export | retained | 496 | 496 | 496 | 0 | 0 | True | True | True |
| anonymous_0401 | direct-call target or image entry | retained | 210 | 210 | 210 | 0 | 0 | True | False | True |
| anonymous_0402 | direct-call target or image entry | retained | 81 | 81 | 81 | 0 | 0 | True | True | True |
| anonymous_0403 | direct-call target or image entry | retained | 75 | 75 | 75 | 0 | 0 | True | True | True |
| anonymous_0404 | direct-call target or image entry | retained | 50 | 50 | 50 | 0 | 0 | False | False | False |
| anonymous_0405 | direct-call target or image entry | retained | 79 | 79 | 79 | 0 | 0 | True | True | True |
| anonymous_0406 | direct-call target or image entry | retained | 78 | 78 | 78 | 0 | 0 | True | False | True |
| anonymous_0407 | direct-call target or image entry | retained | 118 | 118 | 118 | 0 | 0 | True | False | True |
| anonymous_0408 | direct-call target or image entry | retained | 117 | 117 | 117 | 0 | 0 | True | True | True |
| NtQueueApcThread | public export | retained | 122 | 122 | 122 | 0 | 0 | False | False | False |
| NtResumeThread | public export | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| NtSuspendThread | public export | retained | 165 | 119 | 119 | 0 | 0 | False | False | False |
| anonymous_0412 | observed indirect-entry candidate | retained | 42 | 36 | 36 | 0 | 1 | True | False | True |
| PsCreateSystemThreadEx | public export | retained | 416 | 416 | 416 | 0 | 1 | True | True | True |
| PsSetCreateThreadNotifyRoutine | public export | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| PsCreateSystemThread | public export | retained | 42 | 42 | 42 | 0 | 0 | True | False | True |
| PsQueryStatistics | public export | retained | 45 | 45 | 45 | 0 | 0 | True | True | True |
| anonymous_0417 | observed indirect-entry candidate | retained | 68 | 68 | 68 | 0 | 0 | True | True | True |
| PsTerminateSystemThread | public export | retained | 282 | 282 | 282 | 0 | 2 | True | True | True |
| anonymous_0419 | direct-call target or image entry | retained | 61 | 61 | 61 | 0 | 0 | True | False | True |
| RtlUshortByteSwap | public export | retained | 5 | 5 | 5 | 0 | 0 | True | False | True |
| RtlUlongByteSwap | public export | retained | 5 | 5 | 5 | 0 | 0 | True | False | True |
| DbgBreakPoint | public export | retained | 1 | 1 | 1 | 0 | 0 | False | False | False |
| DbgBreakPointWithStatus | public export | retained | 5 | 5 | 5 | 0 | 0 | False | False | False |
| DbgPrint | public export | retained | 90 | 90 | 90 | 0 | 0 | False | False | False |
| DbgPrompt | public export | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| RtlAnsiStringToUnicodeString | public export | retained | 158 | 158 | 158 | 0 | 0 | False | False | False |
| RtlUnicodeStringToAnsiString | public export | retained | 179 | 179 | 179 | 0 | 0 | False | False | False |
| RtlUpcaseUnicodeString | public export | retained | 197 | 197 | 197 | 0 | 0 | False | False | False |
| RtlDowncaseUnicodeString | public export | retained | 200 | 200 | 200 | 0 | 0 | False | False | False |
| RtlUpcaseUnicodeChar | public export | retained | 75 | 75 | 75 | 0 | 0 | False | False | False |
| RtlDowncaseUnicodeChar | public export | retained | 78 | 78 | 78 | 0 | 0 | False | False | False |
| RtlFreeAnsiString,RtlFreeUnicodeString | public export | retained | 26 | 26 | 26 | 0 | 0 | False | False | False |
| RtlCompareUnicodeString | public export | retained | 334 | 334 | 334 | 0 | 0 | False | False | False |
| RtlEqualUnicodeString | public export | retained | 260 | 260 | 260 | 0 | 0 | False | False | False |
| RtlCopyUnicodeString | public export | retained | 94 | 94 | 94 | 0 | 0 | False | False | False |
| RtlAppendUnicodeToString | public export | retained | 113 | 113 | 113 | 0 | 0 | False | False | False |
| RtlAppendUnicodeStringToString | public export | retained | 102 | 102 | 102 | 0 | 0 | False | False | False |
| RtlCreateUnicodeString | public export | retained | 74 | 74 | 74 | 0 | 0 | False | False | False |
| RtlCopyString | public export | retained | 66 | 66 | 66 | 0 | 0 | False | False | False |
| RtlUpperChar | public export | retained | 92 | 92 | 92 | 0 | 0 | False | False | False |
| RtlLowerChar | public export | retained | 95 | 95 | 95 | 0 | 0 | False | False | False |
| RtlCompareString | public export | retained | 140 | 140 | 140 | 0 | 0 | True | False | True |
| RtlEqualString | public export | retained | 115 | 115 | 115 | 0 | 0 | True | True | True |
| RtlUpperString | public export | retained | 64 | 64 | 64 | 0 | 0 | False | False | False |
| RtlAppendStringToString | public export | retained | 76 | 76 | 76 | 0 | 0 | False | False | False |
| RtlAssert | public export | retained | 158 | 158 | 158 | 0 | 0 | False | False | False |
| RtlRip | public export | retained | 151 | 151 | 151 | 0 | 0 | False | False | False |
| anonymous_0448 | direct-call target or image entry | retained | 74 | 65 | 7 | 58 | 1 | False | False | False |
| anonymous_0449 | direct-call target or image entry | retained | 66 | 66 | 8 | 58 | 1 | False | False | False |
| anonymous_0450 | direct-call target or image entry | retained | 16 | 16 | 16 | 0 | 0 | False | False | False |
| RtlCaptureContext | public export | retained | 163 | 96 | 46 | 50 | 0 | False | False | False |
| anonymous_0452 | direct-call target or image entry | retained | 115 | 115 | 65 | 50 | 0 | False | False | False |
| anonymous_0453 | direct-call target or image entry | retained | 27 | 27 | 27 | 0 | 0 | False | False | False |
| anonymous_0454 | direct-call target or image entry | retained | 7 | 7 | 7 | 0 | 0 | False | False | False |
| anonymous_0455 | direct-call target or image entry | retained | 4 | 4 | 4 | 0 | 0 | False | False | False |
| RtlWalkFrameChain | public export | retained | 168 | 161 | 161 | 0 | 0 | False | False | False |
| RtlCaptureStackBackTrace | public export | retained | 112 | 112 | 112 | 0 | 0 | False | False | False |
| RtlIntegerToChar | public export | retained | 240 | 216 | 216 | 0 | 0 | False | False | False |
| RtlCharToInteger | public export | retained | 290 | 266 | 266 | 0 | 0 | False | False | False |
| RtlUnicodeStringToInteger | public export | retained | 384 | 360 | 360 | 0 | 0 | False | False | False |
| RtlIntegerToUnicodeString | public export | retained | 76 | 76 | 76 | 0 | 0 | False | False | False |
| RtlCompareMemory | public export | retained | 71 | 71 | 71 | 0 | 0 | False | False | False |
| RtlCompareMemoryUlong | public export | retained | 33 | 33 | 33 | 0 | 0 | False | False | False |
| RtlFillMemory | public export | retained | 49 | 49 | 49 | 0 | 0 | False | False | False |
| RtlFillMemoryUlong | public export | retained | 22 | 22 | 22 | 0 | 0 | True | True | True |
| RtlZeroMemory | public export | retained | 36 | 36 | 36 | 0 | 0 | False | False | False |
| RtlMoveMemory | public export | retained | 67 | 67 | 67 | 0 | 0 | False | False | False |
| RtlEnterCriticalSectionAndRegion | public export | retained | 101 | 81 | 31 | 50 | 0 | True | True | True |
| RtlEnterCriticalSection | public export | retained | 69 | 65 | 15 | 50 | 0 | True | True | True |
| RtlLeaveCriticalSectionAndRegion | public export | retained | 86 | 74 | 74 | 0 | 0 | True | True | True |
| RtlLeaveCriticalSection | public export | retained | 54 | 41 | 41 | 0 | 0 | True | True | True |
| RtlTryEnterCriticalSection | public export | retained | 72 | 72 | 72 | 0 | 0 | False | False | False |
| RtlExtendedLargeIntegerDivide | public export | retained | 90 | 89 | 89 | 0 | 0 | False | False | False |
| RtlExtendedMagicDivide | public export | retained | 142 | 142 | 142 | 0 | 0 | True | False | True |
| RtlExtendedIntegerMultiply | public export | retained | 86 | 86 | 86 | 0 | 0 | True | False | True |
| RtlGetCallersAddress | public export | retained | 133 | 133 | 133 | 0 | 0 | False | False | False |
| RtlInitAnsiString | public export | retained | 43 | 43 | 43 | 0 | 0 | True | True | True |
| RtlInitUnicodeString | public export | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| RtlInitializeCriticalSection | public export | retained | 37 | 37 | 37 | 0 | 0 | True | True | True |
| RtlMapGenericMask | public export | retained | 80 | 80 | 80 | 0 | 0 | True | False | True |
| RtlMultiByteToUnicodeN | public export | retained | 61 | 61 | 61 | 0 | 0 | False | False | False |
| RtlMultiByteToUnicodeSize | public export | retained | 17 | 17 | 17 | 0 | 0 | False | False | False |
| RtlUnicodeToMultiByteSize | public export | retained | 17 | 17 | 17 | 0 | 0 | False | False | False |
| RtlUnicodeToMultiByteN | public export | retained | 68 | 68 | 68 | 0 | 0 | False | False | False |
| RtlUpcaseUnicodeToMultiByteN | public export | retained | 180 | 180 | 180 | 0 | 0 | False | False | False |
| RtlNtStatusToDosError | public export | retained | 208 | 208 | 208 | 0 | 0 | False | False | False |
| RtlRaiseException | public export | retained | 154 | 154 | 154 | 0 | 0 | False | False | False |
| RtlRaiseStatus | public export | retained | 40 | 40 | 40 | 0 | 0 | False | False | False |
| anonymous_0489 | direct-call target or image entry | retained | 112 | 112 | 112 | 0 | 0 | True | False | True |
| anonymous_0490 | direct-call target or image entry | retained | 56 | 56 | 56 | 0 | 0 | True | False | True |
| RtlTimeToTimeFields | public export | retained | 301 | 301 | 301 | 0 | 0 | True | False | True |
| RtlTimeFieldsToTime | public export | retained | 399 | 399 | 399 | 0 | 0 | True | False | True |
| anonymous_0493 | direct-call target or image entry | retained | 247 | 247 | 247 | 0 | 0 | False | False | False |
| RtlUnwind | public export | retained | 420 | 420 | 420 | 0 | 0 | False | False | False |
| anonymous_0495 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | True | False | True |
| anonymous_0496 | direct-call target or image entry | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| anonymous_0497 | direct-call target or image entry | retained | 43 | 43 | 43 | 0 | 0 | False | False | False |
| anonymous_0498 | direct-call target or image entry | retained | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_0499 | direct-call target or image entry | retained | 62 | 62 | 62 | 0 | 0 | True | False | True |
| anonymous_0500 | direct-call target or image entry | retained | 16 | 16 | 16 | 0 | 0 | False | False | False |
| anonymous_0501 | direct-call target or image entry | retained | 26 | 26 | 26 | 0 | 0 | False | False | False |
| anonymous_0502 | direct-call target or image entry | retained | 24 | 24 | 24 | 0 | 0 | False | False | False |
| anonymous_0503 | direct-call target or image entry | retained | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_0504 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| anonymous_0505 | direct-call target or image entry | retained | 491 | 256 | 117 | 139 | 1 | False | False | False |
| anonymous_0506 | direct-call target or image entry | retained | 108 | 108 | 108 | 0 | 1 | False | False | False |
| anonymous_0507 | direct-call target or image entry | retained | 911 | 451 | 312 | 139 | 4 | False | False | False |
| anonymous_0508 | direct-call target or image entry | retained | 1195 | 212 | 73 | 139 | 1 | False | False | False |
| anonymous_0509 | direct-call target or image entry | retained | 70 | 70 | 70 | 0 | 0 | False | False | False |
| anonymous_0510 | direct-call target or image entry | retained | 52 | 52 | 52 | 0 | 0 | False | False | False |
| anonymous_0511 | observed indirect-entry candidate | retained | 132 | 132 | 132 | 0 | 1 | True | False | True |
| anonymous_0512 | observed indirect-entry candidate | retained | 136 | 136 | 136 | 0 | 0 | True | False | True |
| anonymous_0513 | direct-call target or image entry | retained | 62 | 62 | 62 | 0 | 0 | False | False | False |
| anonymous_0514 | direct-call target or image entry | retained | 204 | 204 | 204 | 0 | 0 | True | False | True |
| anonymous_0515 | direct-call target or image entry | retained | 39 | 39 | 39 | 0 | 0 | True | False | True |
| anonymous_0516 | direct-call target or image entry | retained | 43 | 43 | 43 | 0 | 0 | True | False | True |
| anonymous_0517 | direct-call target or image entry | retained | 35 | 35 | 35 | 0 | 0 | True | False | True |
| anonymous_0518 | direct-call target or image entry | retained | 175 | 175 | 175 | 0 | 0 | True | False | True |
| anonymous_0519 | direct-call target or image entry | retained | 155 | 155 | 155 | 0 | 0 | False | False | False |
| anonymous_0520 | observed indirect-entry candidate | retained | 23 | 23 | 23 | 0 | 1 | True | False | True |
| anonymous_0521 | observed indirect-entry candidate | retained | 9 | 9 | 9 | 0 | 1 | True | False | True |
| anonymous_0522 | observed indirect-entry candidate | retained | 103 | 103 | 103 | 0 | 1 | True | False | True |
| anonymous_0523 | observed indirect-entry candidate | retained | 105 | 105 | 105 | 0 | 2 | True | False | True |
| anonymous_0524 | direct-call target or image entry | retained | 25 | 25 | 25 | 0 | 1 | False | False | False |
| anonymous_0525 | direct-call target or image entry | retained | 26 | 26 | 26 | 0 | 1 | False | False | False |
| anonymous_0526 | direct-call target or image entry | retained | 20 | 20 | 20 | 0 | 1 | False | False | False |
| anonymous_0527 | observed indirect-entry candidate | retained | 132 | 132 | 132 | 0 | 0 | True | False | True |
| anonymous_0528 | observed indirect-entry candidate | retained | 19 | 19 | 19 | 0 | 1 | True | False | True |
| anonymous_0529 | direct-call target or image entry | retained | 239 | 239 | 239 | 0 | 1 | True | False | True |
| anonymous_0530 | direct-call target or image entry | retained | 73 | 73 | 73 | 0 | 0 | False | False | False |
| anonymous_0531 | direct-call target or image entry | retained | 97 | 97 | 97 | 0 | 2 | False | False | False |
| anonymous_0532 | observed indirect-entry candidate | retained | 150 | 150 | 150 | 0 | 2 | True | True | True |
| anonymous_0533 | direct-call target or image entry | retained | 200617 | 677 | 497 | 180 | 0 | True | False | True |
| anonymous_0534 | direct-call target or image entry | retained | 18 | 18 | 18 | 0 | 0 | True | False | True |
| anonymous_0535 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| anonymous_0536 | direct-call target or image entry | retained | 59 | 59 | 59 | 0 | 0 | True | False | True |
| anonymous_0537 | direct-call target or image entry | retained | 81 | 81 | 81 | 0 | 0 | True | False | True |
| anonymous_0538 | observed indirect-entry candidate | retained | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_0539 | observed indirect-entry candidate | retained | 134 | 134 | 134 | 0 | 0 | True | False | True |
| anonymous_0540 | direct-call target or image entry | retained | 144 | 144 | 144 | 0 | 1 | True | False | True |
| anonymous_0541 | direct-call target or image entry | retained | 129 | 129 | 129 | 0 | 0 | False | False | False |
| anonymous_0542 | direct-call target or image entry | retained | 49 | 49 | 49 | 0 | 0 | False | False | False |
| anonymous_0543 | direct-call target or image entry | retained | 97 | 97 | 97 | 0 | 0 | False | False | False |
| anonymous_0544 | observed indirect-entry candidate | retained | 438 | 438 | 438 | 0 | 1 | True | False | True |
| anonymous_0545 | observed indirect-entry candidate | retained | 106 | 106 | 106 | 0 | 1 | True | False | True |
| anonymous_0546 | observed indirect-entry candidate | retained | 45 | 45 | 45 | 0 | 1 | True | False | True |
| anonymous_0547 | direct-call target or image entry | retained | 142 | 142 | 142 | 0 | 0 | False | False | False |
| anonymous_0548 | direct-call target or image entry | retained | 50 | 50 | 50 | 0 | 0 | True | False | True |
| anonymous_0549 | observed indirect-entry candidate | retained | 112 | 112 | 112 | 0 | 1 | True | False | True |
| anonymous_0550 | direct-call target or image entry | retained | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_0551 | direct-call target or image entry | retained | 289 | 289 | 289 | 0 | 0 | False | False | False |
| anonymous_0552 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 0 | False | False | False |
| anonymous_0553 | direct-call target or image entry | retained | 73 | 73 | 73 | 0 | 0 | False | False | False |
| anonymous_0554 | direct-call target or image entry | retained | 160 | 160 | 160 | 0 | 0 | False | False | False |
| anonymous_0555 | direct-call target or image entry | retained | 186 | 186 | 186 | 0 | 0 | False | False | False |
| anonymous_0556 | direct-call target or image entry | retained | 82 | 82 | 82 | 0 | 0 | False | False | False |
| anonymous_0557 | direct-call target or image entry | retained | 205 | 205 | 205 | 0 | 0 | True | False | True |
| anonymous_0558 | observed indirect-entry candidate | retained | 34 | 34 | 34 | 0 | 0 | True | False | True |
| anonymous_0559 | direct-call target or image entry | retained | 113 | 113 | 113 | 0 | 0 | True | False | True |
| anonymous_0560 | observed indirect-entry candidate | retained | 84 | 84 | 84 | 0 | 3 | True | False | True |
| anonymous_0561 | direct-call target or image entry | retained | 250 | 250 | 250 | 0 | 0 | True | False | True |
| anonymous_0562 | observed indirect-entry candidate | retained | 189 | 189 | 189 | 0 | 1 | True | False | True |
| anonymous_0563 | direct-call target or image entry | retained | 143 | 143 | 143 | 0 | 0 | True | False | True |
| anonymous_0564 | direct-call target or image entry | retained | 110 | 110 | 110 | 0 | 0 | False | False | False |
| anonymous_0565 | direct-call target or image entry | retained | 143 | 143 | 143 | 0 | 0 | False | False | False |
| anonymous_0566 | direct-call target or image entry | retained | 105 | 105 | 105 | 0 | 0 | False | False | False |
| anonymous_0567 | direct-call target or image entry | retained | 250 | 250 | 250 | 0 | 0 | False | False | False |
| anonymous_0568 | direct-call target or image entry | retained | 323 | 323 | 323 | 0 | 0 | True | False | True |
| anonymous_0569 | observed indirect-entry candidate | retained | 174 | 174 | 174 | 0 | 1 | True | False | True |
| anonymous_0570 | observed indirect-entry candidate | retained | 263 | 263 | 263 | 0 | 0 | True | False | True |
| anonymous_0571 | direct-call target or image entry | retained | 180 | 180 | 0 | 180 | 0 | True | False | True |
| anonymous_0572 | direct-call target or image entry | retained | 20 | 20 | 20 | 0 | 0 | False | False | False |
| anonymous_0573 | direct-call target or image entry | retained | 196 | 196 | 196 | 0 | 0 | False | False | False |
| anonymous_0574 | direct-call target or image entry | retained | 19 | 19 | 19 | 0 | 0 | False | False | False |
| anonymous_0575 | direct-call target or image entry | retained | 45 | 45 | 45 | 0 | 0 | False | False | False |
| anonymous_0576 | direct-call target or image entry | retained | 198 | 198 | 198 | 0 | 0 | False | False | False |
| anonymous_0577 | direct-call target or image entry | retained | 50 | 50 | 50 | 0 | 0 | False | False | False |
| anonymous_0578 | direct-call target or image entry | retained | 405 | 405 | 405 | 0 | 0 | False | False | False |
| anonymous_0579 | direct-call target or image entry | retained | 221 | 221 | 221 | 0 | 0 | False | False | False |
| anonymous_0580 | direct-call target or image entry | retained | 367 | 367 | 367 | 0 | 0 | False | False | False |
| anonymous_0581 | direct-call target or image entry | retained | 59 | 59 | 59 | 0 | 0 | False | False | False |
| anonymous_0582 | direct-call target or image entry | retained | 19 | 19 | 19 | 0 | 0 | False | False | False |
| anonymous_0583 | direct-call target or image entry | retained | 45 | 45 | 45 | 0 | 0 | False | False | False |
| anonymous_0584 | direct-call target or image entry | retained | 316 | 316 | 316 | 0 | 0 | False | False | False |
| anonymous_0585 | observed indirect-entry candidate | retained | 21 | 21 | 21 | 0 | 0 | True | False | True |
| anonymous_0586 | direct-call target or image entry | retained | 130 | 130 | 130 | 0 | 0 | False | False | False |
| anonymous_0587 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| anonymous_0588 | direct-call target or image entry | retained | 191 | 191 | 191 | 0 | 0 | True | False | True |
| anonymous_0589 | direct-call target or image entry | retained | 269 | 269 | 269 | 0 | 0 | True | False | True |
| anonymous_0590 | direct-call target or image entry | retained | 190 | 190 | 190 | 0 | 0 | True | False | True |
| anonymous_0591 | direct-call target or image entry | retained | 186 | 186 | 186 | 0 | 0 | True | False | True |
| anonymous_0592 | direct-call target or image entry | retained | 93 | 93 | 93 | 0 | 0 | True | False | True |
| anonymous_0593 | direct-call target or image entry | retained | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_0594 | observed indirect-entry candidate | retained | 197 | 197 | 197 | 0 | 0 | True | False | True |
| anonymous_0595 | observed indirect-entry candidate | retained | 406 | 406 | 406 | 0 | 0 | True | False | True |
| anonymous_0596 | observed indirect-entry candidate | retained | 110 | 110 | 110 | 0 | 0 | True | False | True |
| anonymous_0597 | direct-call target or image entry | retained | 306 | 306 | 306 | 0 | 0 | True | False | True |
| anonymous_0598 | observed indirect-entry candidate | retained | 640 | 640 | 640 | 0 | 0 | True | False | True |
| anonymous_0599 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| anonymous_0600 | direct-call target or image entry | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| anonymous_0601 | direct-call target or image entry | retained | 285 | 285 | 285 | 0 | 0 | False | False | False |
| anonymous_0602 | direct-call target or image entry | retained | 109 | 109 | 109 | 0 | 0 | False | False | False |
| anonymous_0603 | direct-call target or image entry | retained | 77 | 77 | 77 | 0 | 0 | False | False | False |
| anonymous_0604 | direct-call target or image entry | retained | 117 | 117 | 117 | 0 | 0 | False | False | False |
| anonymous_0605 | direct-call target or image entry | retained | 187 | 187 | 187 | 0 | 0 | False | False | False |
| anonymous_0606 | direct-call target or image entry | retained | 350 | 350 | 350 | 0 | 0 | False | False | False |
| anonymous_0607 | direct-call target or image entry | retained | 326 | 326 | 326 | 0 | 0 | False | False | False |
| anonymous_0608 | direct-call target or image entry | retained | 205 | 205 | 205 | 0 | 0 | False | False | False |
| anonymous_0609 | direct-call target or image entry | retained | 273 | 273 | 273 | 0 | 0 | False | False | False |
| anonymous_0610 | direct-call target or image entry | retained | 549 | 549 | 549 | 0 | 0 | False | False | False |
| anonymous_0611 | direct-call target or image entry | retained | 44 | 44 | 44 | 0 | 0 | False | False | False |
| anonymous_0612 | direct-call target or image entry | retained | 39 | 39 | 39 | 0 | 0 | False | False | False |
| anonymous_0613 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | False | False | False |
| anonymous_0614 | observed indirect-entry candidate | retained | 59 | 59 | 59 | 0 | 0 | True | False | True |
| anonymous_0615 | direct-call target or image entry | retained | 52 | 52 | 52 | 0 | 0 | False | False | False |
| anonymous_0616 | direct-call target or image entry | retained | 96 | 96 | 96 | 0 | 0 | False | False | False |
| anonymous_0617 | direct-call target or image entry | retained | 96 | 96 | 96 | 0 | 0 | False | False | False |
| anonymous_0618 | direct-call target or image entry | retained | 130 | 130 | 130 | 0 | 0 | False | False | False |
| anonymous_0619 | direct-call target or image entry | retained | 61 | 61 | 61 | 0 | 0 | False | False | False |
| PhyInitialize | public export | retained | 423 | 423 | 423 | 0 | 0 | False | False | False |
| PhyGetLinkState | public export | retained | 63 | 63 | 63 | 0 | 0 | False | False | False |
| RtlSnprintf | public export | retained | 87 | 87 | 87 | 0 | 0 | False | False | False |
| RtlSprintf | public export | retained | 88 | 88 | 88 | 0 | 0 | False | False | False |
| RtlVsnprintf | public export | retained | 86 | 86 | 86 | 0 | 0 | False | False | False |
| RtlVsprintf | public export | retained | 87 | 87 | 87 | 0 | 0 | False | False | False |
| anonymous_0626 | direct-call target or image entry | retained | 57 | 57 | 57 | 0 | 0 | True | True | True |
| anonymous_0627 | direct-call target or image entry | retained | 17 | 17 | 17 | 0 | 0 | True | True | True |
| anonymous_0628 | direct-call target or image entry | retained | 52 | 52 | 52 | 0 | 0 | True | True | True |
| anonymous_0629 | direct-call target or image entry | retained | 491 | 176 | 176 | 0 | 8 | False | False | False |
| anonymous_0630 | direct-call target or image entry | retained | 22 | 22 | 22 | 0 | 0 | False | False | False |
| anonymous_0631 | direct-call target or image entry | retained | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_0632 | direct-call target or image entry | retained | 31 | 31 | 31 | 0 | 0 | False | False | False |
| anonymous_0633 | direct-call target or image entry | retained | 12 | 12 | 12 | 0 | 0 | False | False | False |
| anonymous_0634 | direct-call target or image entry | retained | 1607 | 126 | 126 | 0 | 1 | False | False | False |
| anonymous_0635 | direct-call target or image entry | retained | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_0636 | direct-call target or image entry | retained | 65 | 65 | 65 | 0 | 0 | True | False | True |
| anonymous_0637 | direct-call target or image entry | retained | 65 | 65 | 65 | 0 | 0 | True | False | True |
| anonymous_0638 | direct-call target or image entry | retained | 83 | 83 | 83 | 0 | 0 | True | False | True |
| anonymous_0639 | direct-call target or image entry | retained | 101 | 101 | 101 | 0 | 0 | False | False | False |
| anonymous_0640 | direct-call target or image entry | retained | 170 | 165 | 165 | 0 | 0 | True | False | True |
| XeLoadSection | public export | retained | 111 | 111 | 111 | 0 | 0 | False | False | False |
| XeUnloadSection | public export | retained | 60 | 60 | 60 | 0 | 0 | False | False | False |
| anonymous_0643 | direct-call target or image entry | retained | 190 | 190 | 190 | 0 | 0 | True | False | True |
| anonymous_0644 | direct-call target or image entry | retained | 93 | 93 | 93 | 0 | 0 | True | False | True |
| anonymous_0645 | direct-call target or image entry | retained | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_0646 | direct-call target or image entry | retained | 77 | 77 | 77 | 0 | 0 | True | False | True |
| anonymous_0647 | direct-call target or image entry | retained | 1133 | 1032 | 1032 | 0 | 0 | True | False | True |
| anonymous_0648 | direct-call target or image entry | retained | 91 | 91 | 91 | 0 | 0 | False | False | False |
| anonymous_0649 | direct-call target or image entry | retained | 99 | 99 | 99 | 0 | 0 | False | False | False |
| anonymous_0650 | direct-call target or image entry | retained | 432 | 432 | 432 | 0 | 0 | True | False | True |
| anonymous_0651 | direct-call target or image entry | retained | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_0652 | direct-call target or image entry | retained | 174 | 174 | 174 | 0 | 0 | False | False | False |
| anonymous_0653 | direct-call target or image entry | retained | 10 | 10 | 10 | 0 | 0 | False | False | False |
| anonymous_0654 | direct-call target or image entry | retained | 112 | 112 | 112 | 0 | 0 | False | False | False |
| anonymous_0655 | observed indirect-entry candidate | retained | 277 | 277 | 277 | 0 | 0 | True | False | True |
| XcUpdateCrypto | public export | retained | 235 | 235 | 235 | 0 | 0 | False | False | False |
| XcSHAInit | public export | retained | 6 | 6 | 6 | 0 | 1 | True | True | True |
| XcSHAUpdate | public export | retained | 6 | 6 | 6 | 0 | 1 | True | True | True |
| XcSHAFinal | public export | retained | 6 | 6 | 6 | 0 | 1 | True | True | True |
| XcRC4Key | public export | retained | 6 | 6 | 6 | 0 | 1 | True | False | True |
| XcRC4Crypt | public export | retained | 6 | 6 | 6 | 0 | 1 | True | False | True |
| XcHMAC | public export | retained | 34 | 34 | 34 | 0 | 1 | True | False | True |
| XcPKEncPublic | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcPKDecPrivate | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcPKGetKeyLen | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcVerifyPKCS1Signature | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcModExp | public export | retained | 28 | 28 | 28 | 0 | 1 | False | False | False |
| XcDESKeyParity | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcKeyTable | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| XcBlockCrypt | public export | retained | 28 | 28 | 28 | 0 | 1 | False | False | False |
| XcBlockCryptCBC | public export | retained | 34 | 34 | 34 | 0 | 1 | False | False | False |
| XcCryptService | public export | retained | 6 | 6 | 6 | 0 | 1 | False | False | False |
| anonymous_0673 | direct-call target or image entry | retained | 17 | 17 | 17 | 0 | 0 | False | False | False |
| anonymous_0674 | direct-call target or image entry | retained | 5 | 5 | 5 | 0 | 0 | False | False | False |
| anonymous_0675 | direct-call target or image entry | retained | 56 | 56 | 56 | 0 | 0 | True | False | True |
| AvGetSavedDataAddress | public export | retained | 6 | 6 | 6 | 0 | 0 | True | False | True |
| AvSetSavedDataAddress | public export | retained | 12 | 12 | 12 | 0 | 0 | False | False | False |
| anonymous_0678 | direct-call target or image entry | retained | 121 | 121 | 121 | 0 | 0 | False | False | False |
| anonymous_0679 | direct-call target or image entry | retained | 62 | 62 | 62 | 0 | 0 | True | False | True |
| anonymous_0680 | direct-call target or image entry | retained | 337 | 337 | 337 | 0 | 0 | True | False | True |
| anonymous_0681 | direct-call target or image entry | retained | 187 | 187 | 187 | 0 | 0 | False | False | False |
| AvSendTVEncoderOption | public export | retained | 1074 | 65 | 65 | 0 | 1 | True | False | True |
| AvSetDisplayMode | public export | retained | 1308 | 1308 | 1308 | 0 | 0 | True | False | True |
| anonymous_0684 | direct-call target or image entry | retained | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_0685 | direct-call target or image entry | retained | 115677 | 58 | 10 | 48 | 0 | False | False | True |
| anonymous_0686 | direct-call target or image entry | retained | 168 | 168 | 168 | 0 | 0 | True | False | True |
| anonymous_0687 | direct-call target or image entry | retained | 64 | 64 | 64 | 0 | 0 | True | False | True |
| anonymous_0688 | direct-call target or image entry | retained | 3 | 3 | 3 | 0 | 0 | True | False | True |
| anonymous_0689 | direct-call target or image entry | retained | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_0690 | observed indirect-entry candidate | retained | 117693 | 553 | 451 | 102 | 2 | True | True | True |
| anonymous_0691 | direct-call target or image entry | retained | 4 | 4 | 4 | 0 | 0 | False | False | False |
| anonymous_0692 | direct-call target or image entry | retained | 204 | 193 | 193 | 0 | 0 | False | False | False |
| anonymous_0693 | direct-call target or image entry | retained | 16 | 16 | 16 | 0 | 0 | True | False | True |
| anonymous_0694 | direct-call target or image entry | retained | 104 | 104 | 104 | 0 | 0 | False | False | False |
| anonymous_0695 | direct-call target or image entry | retained | 333 | 333 | 333 | 0 | 0 | True | False | True |
| anonymous_0696 | direct-call target or image entry | retained | 239 | 234 | 234 | 0 | 0 | True | False | True |
| anonymous_0697 | direct-call target or image entry | retained | 50 | 50 | 50 | 0 | 0 | True | True | True |
| anonymous_0698 | direct-call target or image entry | retained | 282 | 282 | 282 | 0 | 0 | True | True | True |
| anonymous_0699 | direct-call target or image entry | retained | 187 | 187 | 187 | 0 | 0 | True | True | True |
| anonymous_0700 | direct-call target or image entry | retained | 2903 | 2903 | 2903 | 0 | 0 | True | True | True |
| anonymous_0701 | direct-call target or image entry | retained | 56 | 56 | 56 | 0 | 0 | True | True | True |
| anonymous_0702 | direct-call target or image entry | retained | 247 | 247 | 247 | 0 | 0 | False | False | False |
| anonymous_0703 | direct-call target or image entry | retained | 267 | 264 | 264 | 0 | 0 | False | False | False |
| anonymous_0704 | direct-call target or image entry | retained | 246 | 243 | 243 | 0 | 0 | False | False | False |
| anonymous_0705 | direct-call target or image entry | retained | 41 | 41 | 41 | 0 | 0 | False | False | False |
| anonymous_0706 | direct-call target or image entry | retained | 861 | 861 | 861 | 0 | 0 | False | False | False |
| anonymous_0707 | direct-call target or image entry | retained | 74 | 74 | 74 | 0 | 0 | False | False | False |
| anonymous_0708 | direct-call target or image entry | retained | 37 | 37 | 37 | 0 | 0 | False | False | False |
| anonymous_0709 | direct-call target or image entry | retained | 61 | 61 | 61 | 0 | 0 | False | False | False |
| anonymous_0710 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | False | False | False |
| anonymous_0711 | direct-call target or image entry | retained | 112 | 112 | 112 | 0 | 0 | False | False | False |
| anonymous_0712 | direct-call target or image entry | retained | 134 | 134 | 134 | 0 | 0 | False | False | False |
| anonymous_0713 | direct-call target or image entry | retained | 109 | 109 | 109 | 0 | 0 | False | False | False |
| anonymous_0714 | direct-call target or image entry | retained | 636 | 636 | 636 | 0 | 0 | False | False | False |
| anonymous_0715 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | False | False | False |
| anonymous_0716 | direct-call target or image entry | retained | 68 | 68 | 68 | 0 | 0 | False | False | False |
| anonymous_0717 | direct-call target or image entry | retained | 29 | 29 | 29 | 0 | 0 | False | False | False |
| anonymous_0718 | direct-call target or image entry | retained | 95 | 95 | 95 | 0 | 0 | False | False | False |
| anonymous_0719 | direct-call target or image entry | retained | 205 | 205 | 205 | 0 | 0 | False | False | False |
| anonymous_0720 | direct-call target or image entry | retained | 205 | 205 | 205 | 0 | 0 | False | False | False |
| anonymous_0721 | direct-call target or image entry | retained | 67 | 67 | 67 | 0 | 0 | False | False | False |
| anonymous_0722 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 0 | True | False | True |
| anonymous_0723 | direct-call target or image entry | discardable | 147 | 147 | 147 | 0 | 0 | True | False | True |
| anonymous_0724 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | False | False | False |
| anonymous_0725 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_0726 | direct-call target or image entry | discardable | 45 | 45 | 45 | 0 | 0 | True | False | True |
| anonymous_0727 | direct-call target or image entry | discardable | 21 | 21 | 21 | 0 | 0 | False | False | False |
| anonymous_0728 | direct-call target or image entry | discardable | 90 | 90 | 90 | 0 | 1 | True | False | True |
| anonymous_0729 | direct-call target or image entry | discardable | 42 | 42 | 42 | 0 | 0 | True | False | True |
| anonymous_0730 | observed indirect-entry candidate | discardable | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_0731 | observed indirect-entry candidate | discardable | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_0732 | observed indirect-entry candidate | discardable | 71 | 71 | 71 | 0 | 0 | True | False | True |
| anonymous_0733 | observed indirect-entry candidate | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_0734 | observed indirect-entry candidate | discardable | 52 | 52 | 52 | 0 | 0 | True | False | True |
| anonymous_0735 | observed indirect-entry candidate | discardable | 45 | 45 | 45 | 0 | 0 | True | False | True |
| anonymous_0736 | observed indirect-entry candidate | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_0737 | observed indirect-entry candidate | discardable | 95 | 95 | 95 | 0 | 0 | True | False | True |
| anonymous_0738 | observed indirect-entry candidate | discardable | 119 | 119 | 119 | 0 | 0 | True | False | True |
| anonymous_0739 | observed indirect-entry candidate | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_0740 | observed indirect-entry candidate | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_0741 | observed indirect-entry candidate | discardable | 62 | 62 | 62 | 0 | 0 | True | False | True |
| anonymous_0742 | observed indirect-entry candidate | discardable | 75 | 75 | 75 | 0 | 0 | True | False | True |
| anonymous_0743 | observed indirect-entry candidate | discardable | 84 | 84 | 84 | 0 | 0 | True | False | True |
| anonymous_0744 | observed indirect-entry candidate | discardable | 50 | 50 | 50 | 0 | 0 | True | False | True |
| anonymous_0745 | direct-call target or image entry | discardable | 214 | 214 | 214 | 0 | 0 | True | False | True |
| anonymous_0746 | direct-call target or image entry | discardable | 93 | 93 | 93 | 0 | 0 | True | False | True |
| anonymous_0747 | direct-call target or image entry | discardable | 55 | 55 | 55 | 0 | 0 | True | False | True |
| anonymous_0748 | direct-call target or image entry | discardable | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_0749 | direct-call target or image entry | discardable | 133 | 133 | 133 | 0 | 0 | True | False | True |
| anonymous_0750 | direct-call target or image entry | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_0751 | direct-call target or image entry | discardable | 455 | 455 | 455 | 0 | 0 | True | False | True |
| anonymous_0752 | direct-call target or image entry | discardable | 89 | 89 | 89 | 0 | 0 | True | False | True |
| anonymous_0753 | direct-call target or image entry | discardable | 329 | 329 | 329 | 0 | 0 | True | False | True |
| anonymous_0754 | direct-call target or image entry | discardable | 200 | 200 | 200 | 0 | 0 | True | False | True |
| anonymous_0755 | observed indirect-entry candidate | discardable | 108 | 108 | 108 | 0 | 0 | True | False | True |
| anonymous_0756 | observed indirect-entry candidate | discardable | 128 | 128 | 128 | 0 | 0 | True | False | True |
| anonymous_0757 | observed indirect-entry candidate | discardable | 105 | 105 | 105 | 0 | 0 | True | False | True |
| anonymous_0758 | observed indirect-entry candidate | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_0759 | observed indirect-entry candidate | discardable | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_0760 | observed indirect-entry candidate | discardable | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_0761 | observed indirect-entry candidate | discardable | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_0762 | observed indirect-entry candidate | discardable | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_0763 | observed indirect-entry candidate | discardable | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_0764 | observed indirect-entry candidate | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_0765 | observed indirect-entry candidate | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_0766 | direct-call target or image entry | discardable | 197 | 187 | 187 | 0 | 0 | True | False | True |
| anonymous_0767 | direct-call target or image entry | discardable | 391 | 370 | 370 | 0 | 0 | True | False | True |
| anonymous_0768 | direct-call target or image entry | discardable | 274 | 274 | 274 | 0 | 0 | True | False | True |
| anonymous_0769 | direct-call target or image entry | discardable | 667 | 667 | 667 | 0 | 0 | True | False | True |
| anonymous_0770 | direct-call target or image entry | discardable | 476 | 476 | 476 | 0 | 0 | True | False | True |
| anonymous_0771 | direct-call target or image entry | discardable | 228 | 228 | 228 | 0 | 0 | False | False | False |
| anonymous_0772 | direct-call target or image entry | discardable | 222 | 222 | 222 | 0 | 0 | True | False | True |
| anonymous_0773 | direct-call target or image entry | discardable | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_0774 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | True | False | True |
| anonymous_0775 | direct-call target or image entry | discardable | 30 | 30 | 30 | 0 | 0 | True | False | True |
| anonymous_0776 | direct-call target or image entry | discardable | 11741 | 170 | 13 | 157 | 0 | True | False | True |
| anonymous_0777 | direct-call target or image entry | discardable | 260 | 260 | 260 | 0 | 0 | True | False | True |
| anonymous_0778 | direct-call target or image entry | discardable | 55 | 55 | 55 | 0 | 0 | True | False | True |
| anonymous_0779 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | True | False | True |
| anonymous_0780 | direct-call target or image entry | discardable | 96 | 96 | 96 | 0 | 0 | True | False | True |
| anonymous_0781 | direct-call target or image entry | discardable | 121 | 121 | 121 | 0 | 0 | True | False | True |
| anonymous_0782 | direct-call target or image entry | discardable | 605 | 605 | 605 | 0 | 0 | True | False | True |
| anonymous_0783 | direct-call target or image entry | discardable | 52 | 52 | 52 | 0 | 0 | False | False | False |
| anonymous_0784 | direct-call target or image entry | discardable | 605 | 602 | 602 | 0 | 0 | True | False | True |
| anonymous_0785 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | True | False | True |
| anonymous_0786 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | True | False | True |
| anonymous_0787 | direct-call target or image entry | discardable | 347 | 347 | 347 | 0 | 0 | True | False | True |
| anonymous_0788 | direct-call target or image entry | discardable | 344 | 344 | 344 | 0 | 0 | True | False | True |
| anonymous_0789 | direct-call target or image entry | discardable | 141 | 141 | 141 | 0 | 0 | True | False | True |
| anonymous_0790 | direct-call target or image entry | discardable | 184 | 184 | 184 | 0 | 0 | True | False | True |
| anonymous_0791 | direct-call target or image entry | discardable | 392 | 392 | 392 | 0 | 0 | True | False | True |
| anonymous_0792 | direct-call target or image entry | discardable | 285 | 285 | 285 | 0 | 0 | False | False | False |
| anonymous_0793 | direct-call target or image entry | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_0794 | direct-call target or image entry | discardable | 83 | 83 | 83 | 0 | 0 | True | False | True |
| anonymous_0795 | direct-call target or image entry | discardable | 77 | 77 | 77 | 0 | 0 | True | False | True |
| anonymous_0796 | direct-call target or image entry | discardable | 159 | 151 | 151 | 0 | 0 | True | False | True |
| anonymous_0797 | direct-call target or image entry | discardable | 616 | 610 | 610 | 0 | 0 | True | False | True |
| anonymous_0798 | direct-call target or image entry | discardable | 83 | 83 | 83 | 0 | 0 | False | False | False |
| anonymous_0799 | direct-call target or image entry | discardable | 59 | 59 | 59 | 0 | 0 | False | False | False |
| anonymous_0800 | direct-call target or image entry | discardable | 65 | 65 | 65 | 0 | 0 | False | False | False |
| anonymous_0801 | direct-call target or image entry | discardable | 289 | 281 | 281 | 0 | 0 | True | False | True |
| anonymous_0802 | direct-call target or image entry | discardable | 184 | 184 | 184 | 0 | 0 | True | False | True |
| anonymous_0803 | direct-call target or image entry | discardable | 104 | 104 | 104 | 0 | 0 | True | False | True |
| anonymous_0804 | direct-call target or image entry | discardable | 444 | 444 | 444 | 0 | 0 | True | False | True |
| anonymous_0805 | direct-call target or image entry | discardable | 247 | 247 | 247 | 0 | 0 | True | False | True |
| anonymous_0806 | direct-call target or image entry | discardable | 318 | 312 | 312 | 0 | 0 | True | False | True |
| anonymous_0807 | direct-call target or image entry | discardable | 133 | 133 | 133 | 0 | 0 | True | False | True |
| anonymous_0808 | direct-call target or image entry | discardable | 84 | 84 | 84 | 0 | 0 | True | False | True |
| anonymous_0809 | direct-call target or image entry | discardable | 112 | 112 | 112 | 0 | 0 | True | False | True |
| anonymous_0810 | direct-call target or image entry | discardable | 243 | 243 | 243 | 0 | 0 | True | False | True |
| anonymous_0811 | direct-call target or image entry | discardable | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_0812 | direct-call target or image entry | discardable | 25 | 25 | 25 | 0 | 0 | True | False | True |
| anonymous_0813 | direct-call target or image entry | discardable | 256 | 256 | 256 | 0 | 0 | True | False | True |
| anonymous_0814 | direct-call target or image entry | discardable | 219 | 219 | 219 | 0 | 0 | True | False | True |
| anonymous_0815 | direct-call target or image entry | discardable | 158 | 158 | 158 | 0 | 0 | True | False | True |
| anonymous_0816 | direct-call target or image entry | discardable | 10705 | 182 | 182 | 0 | 0 | True | False | True |
| anonymous_0817 | direct-call target or image entry | discardable | 79 | 79 | 79 | 0 | 0 | True | False | True |
| anonymous_0818 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | True | False | True |
| anonymous_0819 | direct-call target or image entry | discardable | 82 | 82 | 82 | 0 | 0 | True | False | True |
| anonymous_0820 | direct-call target or image entry | discardable | 186 | 186 | 186 | 0 | 0 | True | False | True |
| anonymous_0821 | direct-call target or image entry | discardable | 8 | 8 | 8 | 0 | 0 | True | False | True |
| anonymous_0822 | direct-call target or image entry | discardable | 70 | 70 | 70 | 0 | 1 | True | False | True |
| anonymous_0823 | direct-call target or image entry | discardable | 163 | 163 | 163 | 0 | 0 | True | False | True |
| anonymous_0824 | direct-call target or image entry | discardable | 15 | 15 | 15 | 0 | 0 | True | False | True |
| anonymous_0825 | direct-call target or image entry | discardable | 153 | 153 | 153 | 0 | 0 | True | False | True |
| anonymous_0826 | direct-call target or image entry | discardable | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_0827 | direct-call target or image entry | discardable | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_0828 | direct-call target or image entry | discardable | 55 | 55 | 55 | 0 | 0 | True | False | True |
| anonymous_0829 | direct-call target or image entry | discardable | 78 | 78 | 78 | 0 | 0 | True | False | True |
| anonymous_0830 | direct-call target or image entry | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_0831 | direct-call target or image entry | discardable | 894 | 611 | 611 | 0 | 2 | True | False | True |
| anonymous_0832 | direct-call target or image entry | discardable | 67 | 67 | 67 | 0 | 0 | True | False | True |
| anonymous_0833 | direct-call target or image entry | discardable | 27 | 27 | 27 | 0 | 0 | True | False | True |
| anonymous_0834 | direct-call target or image entry | discardable | 438 | 438 | 438 | 0 | 0 | True | False | True |
| anonymous_0835 | direct-call target or image entry | discardable | 641 | 634 | 634 | 0 | 0 | True | False | True |
| anonymous_0836 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | True | False | True |
| anonymous_0837 | direct-call target or image entry | discardable | 87 | 87 | 87 | 0 | 0 | True | False | True |
| anonymous_0838 | direct-call target or image entry | discardable | 48 | 48 | 48 | 0 | 0 | True | False | True |
| anonymous_0839 | direct-call target or image entry | discardable | 157 | 157 | 0 | 157 | 0 | True | False | True |
| anonymous_0840 | direct-call target or image entry | discardable | 134 | 134 | 134 | 0 | 0 | False | False | False |
| anonymous_0841 | direct-call target or image entry | discardable | 378 | 363 | 363 | 0 | 0 | True | False | True |
| anonymous_0842 | direct-call target or image entry | discardable | 177 | 170 | 170 | 0 | 0 | True | False | True |
| anonymous_0843 | direct-call target or image entry | discardable | 242 | 242 | 242 | 0 | 0 | True | False | True |
| anonymous_0844 | direct-call target or image entry | discardable | 947 | 947 | 947 | 0 | 0 | True | False | True |
| anonymous_0845 | direct-call target or image entry | discardable | 1236 | 1236 | 1236 | 0 | 0 | True | False | True |
| anonymous_0846 | direct-call target or image entry | discardable | 410 | 410 | 410 | 0 | 0 | True | False | True |
| anonymous_0847 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_0848 | direct-call target or image entry | discardable | 67 | 67 | 67 | 0 | 0 | True | False | True |
| anonymous_0849 | direct-call target or image entry | discardable | 112 | 112 | 112 | 0 | 0 | True | False | True |
| anonymous_0850 | direct-call target or image entry | discardable | 47 | 47 | 47 | 0 | 0 | False | False | False |
| anonymous_0851 | direct-call target or image entry | discardable | 106 | 106 | 106 | 0 | 0 | True | False | True |
| anonymous_0852 | direct-call target or image entry | discardable | 119 | 119 | 119 | 0 | 0 | True | False | True |
| anonymous_0853 | direct-call target or image entry | discardable | 45 | 45 | 45 | 0 | 0 | True | False | True |
| anonymous_0854 | direct-call target or image entry | discardable | 167 | 167 | 167 | 0 | 0 | True | False | True |
| anonymous_0855 | direct-call target or image entry | discardable | 153 | 153 | 153 | 0 | 0 | True | False | True |
| anonymous_0856 | direct-call target or image entry | discardable | 233 | 230 | 230 | 0 | 0 | True | False | True |
| anonymous_0857 | direct-call target or image entry | discardable | 494 | 485 | 485 | 0 | 0 | True | False | True |
| anonymous_0858 | direct-call target or image entry | discardable | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_0859 | direct-call target or image entry | discardable | 129 | 129 | 129 | 0 | 0 | True | False | True |
| anonymous_0860 | direct-call target or image entry | discardable | 19 | 19 | 19 | 0 | 0 | True | False | True |
| anonymous_0861 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_0862 | direct-call target or image entry | discardable | 9 | 9 | 9 | 0 | 0 | True | False | True |
| anonymous_0863 | direct-call target or image entry | discardable | 82 | 82 | 82 | 0 | 0 | False | False | False |
| anonymous_0864 | direct-call target or image entry | discardable | 11 | 11 | 11 | 0 | 0 | False | False | False |
| anonymous_0865 | direct-call target or image entry | discardable | 14 | 14 | 14 | 0 | 0 | True | False | True |
| anonymous_0866 | direct-call target or image entry | discardable | 98 | 29 | 29 | 0 | 1 | True | False | True |
| anonymous_0867 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_0868 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | True | False | True |
| anonymous_0869 | direct-call target or image entry | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_0870 | direct-call target or image entry | discardable | 224 | 156 | 156 | 0 | 2 | True | False | True |
| anonymous_0871 | direct-call target or image entry | discardable | 75 | 26 | 26 | 0 | 1 | True | False | True |
| anonymous_0872 | direct-call target or image entry | discardable | 336 | 336 | 336 | 0 | 0 | True | False | True |
| anonymous_0873 | direct-call target or image entry | discardable | 554 | 554 | 554 | 0 | 0 | True | False | True |
| anonymous_0874 | direct-call target or image entry | discardable | 155 | 155 | 155 | 0 | 0 | True | False | True |
| anonymous_0875 | direct-call target or image entry | discardable | 515 | 515 | 515 | 0 | 0 | True | False | True |
| anonymous_0876 | direct-call target or image entry | discardable | 152 | 152 | 152 | 0 | 0 | True | False | True |
| anonymous_0877 | direct-call target or image entry | discardable | 321 | 321 | 321 | 0 | 0 | True | False | True |
| anonymous_0878 | direct-call target or image entry | discardable | 359 | 359 | 359 | 0 | 0 | True | False | True |
| anonymous_0879 | direct-call target or image entry | discardable | 369 | 366 | 366 | 0 | 0 | True | False | True |
| anonymous_0880 | direct-call target or image entry | discardable | 501 | 501 | 501 | 0 | 0 | True | False | True |
| anonymous_0881 | direct-call target or image entry | discardable | 504 | 504 | 504 | 0 | 0 | True | False | True |
| anonymous_0882 | direct-call target or image entry | discardable | 466 | 466 | 466 | 0 | 0 | True | False | True |
| anonymous_0883 | direct-call target or image entry | discardable | 932 | 932 | 932 | 0 | 0 | True | False | True |
| anonymous_0884 | direct-call target or image entry | discardable | 250 | 250 | 250 | 0 | 0 | False | False | False |
| anonymous_0885 | direct-call target or image entry | discardable | 413 | 410 | 410 | 0 | 0 | True | False | True |
| anonymous_0886 | direct-call target or image entry | discardable | 316 | 316 | 316 | 0 | 0 | False | False | False |
| anonymous_0887 | direct-call target or image entry | discardable | 799 | 799 | 799 | 0 | 0 | True | False | True |
| anonymous_0888 | direct-call target or image entry | discardable | 483 | 483 | 483 | 0 | 0 | True | False | True |
| anonymous_0889 | direct-call target or image entry | discardable | 106 | 106 | 106 | 0 | 0 | True | False | True |
| anonymous_0890 | direct-call target or image entry | discardable | 749 | 749 | 749 | 0 | 0 | True | False | True |
| anonymous_0891 | direct-call target or image entry | discardable | 132 | 132 | 132 | 0 | 0 | True | False | True |
| anonymous_0892 | direct-call target or image entry | discardable | 65 | 65 | 65 | 0 | 0 | True | False | True |
| anonymous_0893 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | False | False | False |
| anonymous_0894 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | False | False | False |
| anonymous_0895 | direct-call target or image entry | discardable | 87 | 87 | 87 | 0 | 0 | False | False | False |
| anonymous_0896 | direct-call target or image entry | discardable | 250 | 250 | 250 | 0 | 0 | True | False | True |
| anonymous_0897 | direct-call target or image entry | discardable | 214 | 214 | 214 | 0 | 0 | False | False | False |
| anonymous_0898 | direct-call target or image entry | discardable | 97 | 97 | 97 | 0 | 0 | True | False | True |
| anonymous_0899 | direct-call target or image entry | discardable | 66 | 66 | 66 | 0 | 0 | False | False | False |
| anonymous_0900 | direct-call target or image entry | discardable | 1361 | 1361 | 1361 | 0 | 0 | True | False | True |
| anonymous_0901 | direct-call target or image entry | discardable | 30 | 30 | 30 | 0 | 0 | True | False | True |
| anonymous_0902 | direct-call target or image entry | discardable | 121 | 121 | 121 | 0 | 0 | True | False | True |
| anonymous_0903 | direct-call target or image entry | discardable | 391 | 391 | 391 | 0 | 0 | True | False | True |
| anonymous_0904 | direct-call target or image entry | discardable | 14 | 14 | 14 | 0 | 0 | True | False | True |
| anonymous_0905 | observed indirect-entry candidate | discardable | 188 | 188 | 188 | 0 | 0 | True | False | True |
| anonymous_0906 | direct-call target or image entry | discardable | 313 | 313 | 313 | 0 | 1 | True | False | True |
| anonymous_0907 | direct-call target or image entry | discardable | 385 | 50 | 50 | 0 | 1 | True | False | True |
| anonymous_0908 | direct-call target or image entry | discardable | 354 | 354 | 354 | 0 | 0 | True | False | True |
| anonymous_0909 | direct-call target or image entry | discardable | 387 | 387 | 387 | 0 | 0 | False | False | False |
| anonymous_0910 | observed indirect-entry candidate | discardable | 162 | 162 | 162 | 0 | 0 | True | False | True |
| anonymous_0911 | direct-call target or image entry | discardable | 252 | 249 | 249 | 0 | 0 | True | False | True |
| anonymous_0912 | direct-call target or image entry | discardable | 19 | 19 | 19 | 0 | 0 | True | False | True |
| anonymous_0913 | direct-call target or image entry | discardable | 64 | 64 | 64 | 0 | 0 | True | False | True |
| anonymous_0914 | direct-call target or image entry | discardable | 99 | 99 | 99 | 0 | 0 | True | False | True |
| anonymous_0915 | direct-call target or image entry | discardable | 52 | 52 | 52 | 0 | 0 | True | False | True |
| anonymous_0916 | direct-call target or image entry | discardable | 43 | 43 | 43 | 0 | 0 | True | False | True |
| anonymous_0917 | direct-call target or image entry | discardable | 65 | 65 | 65 | 0 | 0 | True | False | True |
| anonymous_0918 | direct-call target or image entry | discardable | 266 | 266 | 266 | 0 | 0 | True | False | True |
| anonymous_0919 | direct-call target or image entry | discardable | 313 | 313 | 313 | 0 | 0 | True | False | True |
| anonymous_0920 | direct-call target or image entry | discardable | 90 | 90 | 90 | 0 | 0 | True | False | True |
| anonymous_0921 | direct-call target or image entry | discardable | 213 | 213 | 213 | 0 | 0 | True | False | True |
| anonymous_0922 | direct-call target or image entry | discardable | 155 | 155 | 155 | 0 | 0 | True | False | True |
| anonymous_0923 | direct-call target or image entry | discardable | 107 | 107 | 107 | 0 | 0 | True | False | True |
| anonymous_0924 | direct-call target or image entry | discardable | 307 | 307 | 307 | 0 | 0 | True | False | True |
| anonymous_0925 | direct-call target or image entry | discardable | 494 | 494 | 494 | 0 | 0 | True | False | True |
| anonymous_0926 | direct-call target or image entry | discardable | 194 | 194 | 194 | 0 | 0 | True | False | True |
| anonymous_0927 | direct-call target or image entry | discardable | 418 | 418 | 418 | 0 | 0 | True | False | True |
| anonymous_0928 | direct-call target or image entry | discardable | 167 | 167 | 167 | 0 | 0 | True | False | True |
| anonymous_0929 | direct-call target or image entry | discardable | 558 | 241 | 241 | 0 | 1 | True | False | True |
| anonymous_0930 | direct-call target or image entry | discardable | 228 | 228 | 228 | 0 | 0 | True | False | True |
| anonymous_0931 | direct-call target or image entry | discardable | 640 | 205 | 205 | 0 | 1 | True | False | True |
| anonymous_0932 | direct-call target or image entry | discardable | 359 | 359 | 359 | 0 | 0 | True | False | True |
| anonymous_0933 | direct-call target or image entry | discardable | 250 | 250 | 250 | 0 | 0 | True | False | True |
| anonymous_0934 | direct-call target or image entry | discardable | 207 | 207 | 207 | 0 | 0 | True | False | True |
| anonymous_0935 | direct-call target or image entry | discardable | 54 | 54 | 54 | 0 | 0 | True | False | True |
| anonymous_0936 | direct-call target or image entry | discardable | 48 | 48 | 48 | 0 | 0 | True | False | True |
| anonymous_0937 | direct-call target or image entry | discardable | 113 | 113 | 113 | 0 | 0 | True | False | True |
| anonymous_0938 | direct-call target or image entry | discardable | 63 | 63 | 63 | 0 | 0 | True | False | True |
| anonymous_0939 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_0940 | direct-call target or image entry | discardable | 509 | 509 | 509 | 0 | 0 | True | False | True |
| anonymous_0941 | direct-call target or image entry | discardable | 18 | 18 | 18 | 0 | 0 | True | False | True |
| anonymous_0942 | direct-call target or image entry | discardable | 397 | 397 | 397 | 0 | 0 | True | False | True |
| anonymous_0943 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_0944 | direct-call target or image entry | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_0945 | direct-call target or image entry | discardable | 2527 | 2527 | 2527 | 0 | 0 | True | False | True |
| anonymous_0946 | direct-call target or image entry | discardable | 291 | 291 | 291 | 0 | 0 | True | False | True |
| anonymous_0947 | direct-call target or image entry | discardable | 129 | 129 | 129 | 0 | 0 | True | False | True |
| anonymous_0948 | direct-call target or image entry | discardable | 659 | 659 | 659 | 0 | 0 | True | False | True |
| anonymous_0949 | observed indirect-entry candidate | discardable | 3957 | 3957 | 3868 | 89 | 0 | True | False | True |
| anonymous_0950 | direct-call target or image entry | discardable | 89 | 89 | 0 | 89 | 0 | True | False | True |
| anonymous_0951 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_0952 | direct-call target or image entry | discardable | 95 | 95 | 95 | 0 | 0 | True | False | True |
| anonymous_0953 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_0954 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_0955 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_0956 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_0957 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | False | False | False |
| anonymous_0958 | direct-call target or image entry | discardable | 28 | 28 | 28 | 0 | 0 | False | False | False |
| anonymous_0959 | direct-call target or image entry | discardable | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_0960 | direct-call target or image entry | discardable | 30 | 30 | 30 | 0 | 0 | True | False | True |
| anonymous_0961 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_0962 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | False | False | False |
| anonymous_0963 | direct-call target or image entry | discardable | 21 | 21 | 21 | 0 | 0 | True | False | True |
| anonymous_0964 | direct-call target or image entry | discardable | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_0965 | direct-call target or image entry | discardable | 79 | 79 | 79 | 0 | 0 | True | False | True |
| anonymous_0966 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_0967 | direct-call target or image entry | discardable | 24 | 24 | 24 | 0 | 0 | True | False | True |
| anonymous_0968 | direct-call target or image entry | discardable | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_0969 | direct-call target or image entry | discardable | 145 | 145 | 145 | 0 | 0 | True | False | True |
| anonymous_0970 | direct-call target or image entry | discardable | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_0971 | direct-call target or image entry | discardable | 46 | 46 | 46 | 0 | 0 | False | False | False |
| anonymous_0972 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 1 | True | False | True |
| anonymous_0973 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 1 | True | False | True |
| anonymous_0974 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_0975 | observed indirect-entry candidate | discardable | 50 | 50 | 50 | 0 | 1 | True | False | True |
| anonymous_0976 | direct-call target or image entry | discardable | 34 | 34 | 34 | 0 | 0 | True | False | True |
| anonymous_0977 | direct-call target or image entry | discardable | 43 | 43 | 43 | 0 | 0 | True | False | True |
| anonymous_0978 | direct-call target or image entry | discardable | 105 | 105 | 105 | 0 | 0 | False | False | False |
| anonymous_0979 | direct-call target or image entry | discardable | 162 | 162 | 162 | 0 | 0 | True | False | True |
| anonymous_0980 | direct-call target or image entry | discardable | 81 | 81 | 81 | 0 | 2 | True | False | True |
| anonymous_0981 | direct-call target or image entry | discardable | 257 | 257 | 257 | 0 | 0 | True | False | True |
| anonymous_0982 | direct-call target or image entry | discardable | 145 | 145 | 145 | 0 | 0 | True | False | True |
| anonymous_0983 | direct-call target or image entry | discardable | 78 | 78 | 78 | 0 | 0 | True | False | True |
| anonymous_0984 | direct-call target or image entry | discardable | 115 | 115 | 115 | 0 | 0 | True | False | True |
| anonymous_0985 | observed indirect-entry candidate | discardable | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_0986 | direct-call target or image entry | discardable | 494 | 494 | 494 | 0 | 0 | True | False | True |
| anonymous_0987 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | False | False | False |
| anonymous_0988 | direct-call target or image entry | discardable | 95 | 95 | 95 | 0 | 0 | False | False | False |
| anonymous_0989 | direct-call target or image entry | discardable | 27 | 27 | 27 | 0 | 0 | False | False | False |
| anonymous_0990 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_0991 | direct-call target or image entry | discardable | 52 | 52 | 52 | 0 | 0 | True | False | True |
| anonymous_0992 | direct-call target or image entry | discardable | 203 | 203 | 203 | 0 | 0 | True | False | True |
| anonymous_0993 | direct-call target or image entry | discardable | 502 | 502 | 502 | 0 | 0 | True | False | True |
| anonymous_0994 | direct-call target or image entry | discardable | 77 | 77 | 77 | 0 | 0 | True | False | True |
| anonymous_0995 | direct-call target or image entry | discardable | 16 | 16 | 16 | 0 | 0 | True | False | True |
| anonymous_0996 | direct-call target or image entry | discardable | 349 | 349 | 349 | 0 | 0 | True | False | True |
| anonymous_0997 | direct-call target or image entry | discardable | 129 | 129 | 129 | 0 | 0 | False | False | False |
| anonymous_0998 | direct-call target or image entry | discardable | 213 | 213 | 213 | 0 | 0 | True | False | True |
| anonymous_0999 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_1000 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_1001 | direct-call target or image entry | discardable | 93 | 93 | 93 | 0 | 0 | True | False | True |
| anonymous_1002 | direct-call target or image entry | discardable | 100 | 100 | 100 | 0 | 0 | True | False | True |
| anonymous_1003 | direct-call target or image entry | discardable | 117 | 117 | 117 | 0 | 0 | True | False | True |
| anonymous_1004 | direct-call target or image entry | discardable | 61 | 61 | 61 | 0 | 0 | True | False | True |
| anonymous_1005 | direct-call target or image entry | discardable | 69 | 69 | 69 | 0 | 0 | True | False | True |
| anonymous_1006 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1007 | direct-call target or image entry | discardable | 157 | 157 | 157 | 0 | 0 | True | False | True |
| anonymous_1008 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | True | False | True |
| anonymous_1009 | direct-call target or image entry | discardable | 34 | 34 | 34 | 0 | 0 | True | False | True |
| anonymous_1010 | direct-call target or image entry | discardable | 173 | 173 | 173 | 0 | 0 | True | False | True |
| anonymous_1011 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | True | False | True |
| anonymous_1012 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | True | False | True |
| anonymous_1013 | direct-call target or image entry | discardable | 109 | 109 | 109 | 0 | 0 | True | False | True |
| anonymous_1014 | direct-call target or image entry | discardable | 38 | 38 | 38 | 0 | 0 | True | False | True |
| anonymous_1015 | direct-call target or image entry | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_1016 | direct-call target or image entry | discardable | 63 | 63 | 63 | 0 | 0 | True | False | True |
| anonymous_1017 | direct-call target or image entry | discardable | 16 | 16 | 16 | 0 | 0 | True | False | True |
| anonymous_1018 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 1 | True | False | True |
| anonymous_1019 | direct-call target or image entry | discardable | 21 | 21 | 21 | 0 | 1 | True | False | True |
| anonymous_1020 | direct-call target or image entry | discardable | 31 | 31 | 31 | 0 | 0 | True | False | True |
| anonymous_1021 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1022 | direct-call target or image entry | discardable | 78 | 78 | 78 | 0 | 0 | True | False | True |
| anonymous_1023 | direct-call target or image entry | discardable | 58 | 58 | 58 | 0 | 0 | True | False | True |
| anonymous_1024 | direct-call target or image entry | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_1025 | direct-call target or image entry | discardable | 101 | 101 | 101 | 0 | 0 | True | False | True |
| anonymous_1026 | direct-call target or image entry | discardable | 147 | 147 | 147 | 0 | 0 | True | False | True |
| anonymous_1027 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1028 | direct-call target or image entry | discardable | 80 | 80 | 80 | 0 | 0 | True | False | True |
| anonymous_1029 | direct-call target or image entry | discardable | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_1030 | direct-call target or image entry | discardable | 27 | 27 | 27 | 0 | 0 | True | False | True |
| anonymous_1031 | observed indirect-entry candidate | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_1032 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_1033 | observed indirect-entry candidate | discardable | 5 | 5 | 5 | 0 | 0 | True | False | True |
| anonymous_1034 | direct-call target or image entry | discardable | 42 | 42 | 42 | 0 | 0 | True | False | True |
| anonymous_1035 | direct-call target or image entry | discardable | 25 | 25 | 25 | 0 | 0 | False | False | False |
| anonymous_1036 | direct-call target or image entry | discardable | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_1037 | direct-call target or image entry | discardable | 114 | 114 | 114 | 0 | 0 | True | False | True |
| anonymous_1038 | direct-call target or image entry | discardable | 319 | 124 | 124 | 0 | 0 | True | False | True |
| anonymous_1039 | observed indirect-entry candidate | discardable | 5 | 5 | 5 | 0 | 0 | True | False | True |
| anonymous_1040 | direct-call target or image entry | discardable | 80 | 80 | 80 | 0 | 0 | True | False | True |
| anonymous_1041 | direct-call target or image entry | discardable | 237 | 237 | 237 | 0 | 1 | True | False | True |
| anonymous_1042 | direct-call target or image entry | discardable | 99 | 99 | 99 | 0 | 0 | False | False | False |
| anonymous_1043 | direct-call target or image entry | discardable | 202 | 202 | 202 | 0 | 0 | False | False | False |
| anonymous_1044 | direct-call target or image entry | discardable | 97 | 97 | 97 | 0 | 0 | True | False | True |
| anonymous_1045 | direct-call target or image entry | discardable | 140 | 140 | 140 | 0 | 2 | True | False | True |
| anonymous_1046 | direct-call target or image entry | discardable | 70 | 70 | 70 | 0 | 0 | True | False | True |
| anonymous_1047 | direct-call target or image entry | discardable | 250 | 250 | 250 | 0 | 0 | True | False | True |
| anonymous_1048 | direct-call target or image entry | discardable | 240 | 240 | 240 | 0 | 0 | True | False | True |
| anonymous_1049 | direct-call target or image entry | discardable | 511 | 511 | 511 | 0 | 0 | True | False | True |
| anonymous_1050 | direct-call target or image entry | discardable | 224 | 224 | 224 | 0 | 0 | False | False | False |
| anonymous_1051 | direct-call target or image entry | discardable | 203 | 203 | 203 | 0 | 0 | True | False | True |
| anonymous_1052 | direct-call target or image entry | discardable | 200 | 200 | 200 | 0 | 0 | True | False | True |
| anonymous_1053 | direct-call target or image entry | discardable | 298 | 298 | 298 | 0 | 0 | True | False | True |
| anonymous_1054 | direct-call target or image entry | discardable | 15 | 15 | 15 | 0 | 0 | True | False | True |
| anonymous_1055 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_1056 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 0 | False | False | False |
| anonymous_1057 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 0 | True | False | True |
| anonymous_1058 | direct-call target or image entry | discardable | 23 | 23 | 23 | 0 | 0 | True | False | True |
| anonymous_1059 | direct-call target or image entry | discardable | 15 | 15 | 15 | 0 | 0 | True | False | True |
| anonymous_1060 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_1061 | direct-call target or image entry | discardable | 163 | 163 | 163 | 0 | 0 | True | False | True |
| anonymous_1062 | direct-call target or image entry | discardable | 64 | 64 | 64 | 0 | 0 | True | False | True |
| anonymous_1063 | direct-call target or image entry | discardable | 87 | 87 | 87 | 0 | 1 | True | False | True |
| anonymous_1064 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1065 | observed indirect-entry candidate | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_1066 | direct-call target or image entry | discardable | 134 | 134 | 134 | 0 | 0 | True | False | True |
| anonymous_1067 | direct-call target or image entry | discardable | 43 | 43 | 43 | 0 | 0 | True | False | True |
| anonymous_1068 | direct-call target or image entry | discardable | 115 | 115 | 115 | 0 | 0 | False | False | False |
| anonymous_1069 | direct-call target or image entry | discardable | 570 | 83 | 83 | 0 | 0 | True | False | True |
| anonymous_1070 | direct-call target or image entry | discardable | 83 | 83 | 83 | 0 | 0 | True | False | True |
| anonymous_1071 | direct-call target or image entry | discardable | 24 | 24 | 24 | 0 | 0 | True | False | True |
| anonymous_1072 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1073 | direct-call target or image entry | discardable | 70 | 70 | 70 | 0 | 0 | True | False | True |
| anonymous_1074 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_1075 | direct-call target or image entry | discardable | 10617 | 99 | 99 | 0 | 1 | True | False | True |
| anonymous_1076 | direct-call target or image entry | discardable | 85 | 85 | 85 | 0 | 2 | False | False | False |
| anonymous_1077 | direct-call target or image entry | discardable | 61 | 61 | 61 | 0 | 0 | True | False | True |
| anonymous_1078 | direct-call target or image entry | discardable | 4302 | 91 | 91 | 0 | 0 | True | False | True |
| anonymous_1079 | direct-call target or image entry | discardable | 210 | 210 | 210 | 0 | 0 | False | False | False |
| anonymous_1080 | direct-call target or image entry | discardable | 23 | 23 | 23 | 0 | 0 | True | False | True |
| anonymous_1081 | direct-call target or image entry | discardable | 18 | 18 | 18 | 0 | 0 | True | False | True |
| anonymous_1082 | direct-call target or image entry | discardable | 160 | 160 | 160 | 0 | 0 | True | False | True |
| anonymous_1083 | direct-call target or image entry | discardable | 103 | 103 | 103 | 0 | 1 | True | False | True |
| anonymous_1084 | observed indirect-entry candidate | discardable | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_1085 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1086 | observed indirect-entry candidate | discardable | 491 | 145 | 145 | 0 | 0 | True | False | True |
| anonymous_1087 | observed indirect-entry candidate | discardable | 12 | 12 | 12 | 0 | 0 | True | False | True |
| anonymous_1088 | direct-call target or image entry | discardable | 211 | 211 | 211 | 0 | 0 | True | False | True |
| anonymous_1089 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | False | False | False |
| anonymous_1090 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1091 | direct-call target or image entry | discardable | 5299 | 107 | 107 | 0 | 0 | True | False | True |
| anonymous_1092 | direct-call target or image entry | discardable | 111 | 111 | 111 | 0 | 0 | True | False | True |
| anonymous_1093 | direct-call target or image entry | discardable | 20 | 20 | 20 | 0 | 0 | True | False | True |
| anonymous_1094 | direct-call target or image entry | discardable | 38 | 38 | 38 | 0 | 0 | True | False | True |
| anonymous_1095 | direct-call target or image entry | discardable | 83 | 83 | 83 | 0 | 1 | False | False | False |
| anonymous_1096 | direct-call target or image entry | discardable | 107 | 107 | 107 | 0 | 0 | True | False | True |
| anonymous_1097 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 0 | True | False | True |
| anonymous_1098 | direct-call target or image entry | discardable | 73 | 73 | 73 | 0 | 0 | False | False | False |
| anonymous_1099 | observed indirect-entry candidate | discardable | 305 | 305 | 305 | 0 | 0 | True | False | True |
| anonymous_1100 | observed indirect-entry candidate | discardable | 119 | 119 | 119 | 0 | 0 | True | False | True |
| anonymous_1101 | observed indirect-entry candidate | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_1102 | direct-call target or image entry | discardable | 23 | 23 | 23 | 0 | 0 | True | False | True |
| anonymous_1103 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1104 | observed indirect-entry candidate | discardable | 17 | 17 | 17 | 0 | 0 | True | False | True |
| anonymous_1105 | direct-call target or image entry | discardable | 47 | 47 | 47 | 0 | 0 | False | False | False |
| anonymous_1106 | direct-call target or image entry | discardable | 191 | 191 | 191 | 0 | 0 | True | False | True |
| anonymous_1107 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1108 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1109 | direct-call target or image entry | discardable | 904 | 904 | 904 | 0 | 1 | True | False | True |
| anonymous_1110 | direct-call target or image entry | discardable | 71 | 71 | 71 | 0 | 0 | True | False | True |
| anonymous_1111 | observed indirect-entry candidate | discardable | 474 | 474 | 474 | 0 | 0 | True | False | True |
| anonymous_1112 | direct-call target or image entry | discardable | 23 | 23 | 23 | 0 | 0 | True | False | True |
| anonymous_1113 | direct-call target or image entry | discardable | 47 | 47 | 47 | 0 | 0 | True | False | True |
| anonymous_1114 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | True | False | True |
| anonymous_1115 | direct-call target or image entry | discardable | 127 | 127 | 127 | 0 | 0 | True | False | True |
| anonymous_1116 | direct-call target or image entry | discardable | 57 | 57 | 57 | 0 | 0 | True | False | True |
| anonymous_1117 | direct-call target or image entry | discardable | 72 | 72 | 72 | 0 | 0 | True | False | True |
| anonymous_1118 | observed indirect-entry candidate | discardable | 12 | 12 | 12 | 0 | 0 | True | False | True |
| anonymous_1119 | direct-call target or image entry | discardable | 112 | 112 | 112 | 0 | 0 | True | False | True |
| anonymous_1120 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | False | False | False |
| anonymous_1121 | direct-call target or image entry | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_1122 | direct-call target or image entry | discardable | 204 | 204 | 204 | 0 | 0 | True | False | True |
| anonymous_1123 | direct-call target or image entry | discardable | 218 | 218 | 218 | 0 | 0 | True | False | True |
| anonymous_1124 | direct-call target or image entry | discardable | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_1125 | direct-call target or image entry | discardable | 94 | 94 | 94 | 0 | 1 | True | False | True |
| anonymous_1126 | direct-call target or image entry | discardable | 484 | 87 | 87 | 0 | 0 | True | False | True |
| anonymous_1127 | direct-call target or image entry | discardable | 157 | 157 | 157 | 0 | 0 | True | False | True |
| anonymous_1128 | direct-call target or image entry | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1129 | direct-call target or image entry | discardable | 391 | 391 | 391 | 0 | 0 | True | False | True |
| anonymous_1130 | direct-call target or image entry | discardable | 169 | 169 | 169 | 0 | 0 | True | False | True |
| anonymous_1131 | direct-call target or image entry | discardable | 170 | 170 | 170 | 0 | 0 | True | False | True |
| anonymous_1132 | observed indirect-entry candidate | discardable | 36 | 36 | 36 | 0 | 0 | True | False | True |
| anonymous_1133 | direct-call target or image entry | discardable | 257 | 257 | 257 | 0 | 1 | True | False | True |
| anonymous_1134 | direct-call target or image entry | discardable | 267 | 267 | 267 | 0 | 0 | True | False | True |
| anonymous_1135 | direct-call target or image entry | discardable | 157 | 157 | 157 | 0 | 0 | True | False | True |
| anonymous_1136 | direct-call target or image entry | discardable | 62 | 62 | 62 | 0 | 0 | False | False | False |
| anonymous_1137 | direct-call target or image entry | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_1138 | direct-call target or image entry | discardable | 207 | 207 | 207 | 0 | 0 | True | False | True |
| anonymous_1139 | direct-call target or image entry | discardable | 76 | 76 | 76 | 0 | 0 | True | False | True |
| anonymous_1140 | direct-call target or image entry | discardable | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_1141 | direct-call target or image entry | discardable | 139 | 139 | 139 | 0 | 0 | True | False | True |
| anonymous_1142 | direct-call target or image entry | discardable | 227 | 227 | 227 | 0 | 0 | True | False | True |
| anonymous_1143 | direct-call target or image entry | discardable | 126 | 126 | 126 | 0 | 0 | True | False | True |
| anonymous_1144 | direct-call target or image entry | discardable | 93 | 93 | 93 | 0 | 0 | False | False | False |
| anonymous_1145 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | False | False | False |
| anonymous_1146 | direct-call target or image entry | discardable | 99 | 99 | 99 | 0 | 0 | False | False | False |
| anonymous_1147 | direct-call target or image entry | discardable | 61 | 61 | 61 | 0 | 0 | False | False | False |
| anonymous_1148 | direct-call target or image entry | discardable | 325 | 325 | 325 | 0 | 0 | False | False | False |
| anonymous_1149 | direct-call target or image entry | discardable | 457 | 457 | 457 | 0 | 0 | False | False | False |
| anonymous_1150 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | True | False | True |
| anonymous_1151 | direct-call target or image entry | discardable | 239514 | 232 | 167 | 65 | 0 | True | False | True |
| anonymous_1152 | direct-call target or image entry | discardable | 53 | 53 | 53 | 0 | 0 | True | False | True |
| anonymous_1153 | direct-call target or image entry | discardable | 319 | 319 | 319 | 0 | 0 | True | False | True |
| anonymous_1154 | direct-call target or image entry | discardable | 20 | 20 | 20 | 0 | 0 | False | False | False |
| anonymous_1155 | direct-call target or image entry | discardable | 98 | 98 | 98 | 0 | 0 | True | False | True |
| anonymous_1156 | direct-call target or image entry | discardable | 79 | 79 | 79 | 0 | 0 | True | False | True |
| anonymous_1157 | direct-call target or image entry | discardable | 206 | 206 | 206 | 0 | 0 | True | False | True |
| anonymous_1158 | direct-call target or image entry | discardable | 59 | 59 | 59 | 0 | 0 | True | False | True |
| anonymous_1159 | direct-call target or image entry | discardable | 365 | 365 | 365 | 0 | 0 | True | False | True |
| anonymous_1160 | direct-call target or image entry | discardable | 129 | 129 | 129 | 0 | 0 | True | False | True |
| anonymous_1161 | direct-call target or image entry | discardable | 85 | 85 | 85 | 0 | 0 | True | False | True |
| anonymous_1162 | direct-call target or image entry | discardable | 17 | 17 | 17 | 0 | 0 | False | False | False |
| anonymous_1163 | direct-call target or image entry | discardable | 111 | 111 | 111 | 0 | 0 | False | False | False |
| anonymous_1164 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | True | False | True |
| anonymous_1165 | direct-call target or image entry | discardable | 82 | 82 | 82 | 0 | 0 | False | False | False |
| anonymous_1166 | direct-call target or image entry | discardable | 28 | 28 | 28 | 0 | 0 | True | False | True |
| anonymous_1167 | direct-call target or image entry | discardable | 5 | 5 | 5 | 0 | 0 | True | False | True |
| anonymous_1168 | observed indirect-entry candidate | discardable | 13 | 13 | 13 | 0 | 0 | True | False | True |
| anonymous_1169 | direct-call target or image entry | discardable | 46 | 46 | 46 | 0 | 0 | False | False | False |
| anonymous_1170 | direct-call target or image entry | discardable | 62 | 62 | 62 | 0 | 0 | True | False | True |
| anonymous_1171 | direct-call target or image entry | discardable | 51 | 51 | 51 | 0 | 0 | True | False | True |
| anonymous_1172 | direct-call target or image entry | discardable | 84 | 84 | 84 | 0 | 0 | False | False | False |
| anonymous_1173 | direct-call target or image entry | discardable | 71 | 71 | 71 | 0 | 0 | False | False | False |
| anonymous_1174 | direct-call target or image entry | discardable | 221 | 221 | 221 | 0 | 0 | False | False | False |
| anonymous_1175 | direct-call target or image entry | discardable | 46 | 46 | 46 | 0 | 0 | False | False | False |
| anonymous_1176 | direct-call target or image entry | discardable | 100 | 100 | 100 | 0 | 0 | True | False | True |
| anonymous_1177 | direct-call target or image entry | discardable | 1193 | 1093 | 1093 | 0 | 0 | True | False | True |
| anonymous_1178 | direct-call target or image entry | discardable | 85 | 85 | 85 | 0 | 0 | True | False | True |
| anonymous_1179 | direct-call target or image entry | discardable | 534 | 534 | 534 | 0 | 0 | True | False | True |
| anonymous_1180 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_1181 | direct-call target or image entry | discardable | 21 | 21 | 21 | 0 | 0 | True | False | True |
| anonymous_1182 | direct-call target or image entry | discardable | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_1183 | direct-call target or image entry | discardable | 25 | 25 | 25 | 0 | 0 | True | False | True |
| anonymous_1184 | direct-call target or image entry | discardable | 247 | 247 | 247 | 0 | 0 | True | False | True |
| anonymous_1185 | direct-call target or image entry | discardable | 34 | 34 | 34 | 0 | 0 | True | False | True |
| anonymous_1186 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | True | False | True |
| anonymous_1187 | direct-call target or image entry | discardable | 22 | 22 | 22 | 0 | 0 | True | False | True |
| anonymous_1188 | direct-call target or image entry | discardable | 5 | 5 | 5 | 0 | 0 | True | False | True |
| anonymous_1189 | direct-call target or image entry | discardable | 5 | 5 | 5 | 0 | 0 | True | False | True |
| anonymous_1190 | direct-call target or image entry | discardable | 577 | 577 | 577 | 0 | 0 | True | False | True |
| anonymous_1191 | direct-call target or image entry | discardable | 248 | 248 | 248 | 0 | 0 | True | False | True |
| anonymous_1192 | direct-call target or image entry | discardable | 190 | 190 | 190 | 0 | 0 | True | False | True |
| anonymous_1193 | direct-call target or image entry | discardable | 27 | 27 | 27 | 0 | 0 | True | False | True |
| anonymous_1194 | direct-call target or image entry | discardable | 26 | 26 | 26 | 0 | 0 | True | False | True |
| anonymous_1195 | direct-call target or image entry | discardable | 283 | 283 | 283 | 0 | 0 | True | False | True |
| anonymous_1196 | direct-call target or image entry | discardable | 146 | 146 | 146 | 0 | 0 | True | False | True |
| anonymous_1197 | direct-call target or image entry | discardable | 132 | 132 | 132 | 0 | 0 | True | False | True |
| anonymous_1198 | direct-call target or image entry | discardable | 134 | 134 | 134 | 0 | 0 | True | False | True |
| anonymous_1199 | direct-call target or image entry | discardable | 1247 | 1247 | 1247 | 0 | 0 | True | False | True |
| anonymous_1200 | direct-call target or image entry | discardable | 701 | 701 | 701 | 0 | 0 | True | False | True |
| anonymous_1201 | direct-call target or image entry | discardable | 111 | 111 | 111 | 0 | 0 | True | False | True |
| anonymous_1202 | direct-call target or image entry | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_1203 | direct-call target or image entry | discardable | 94 | 94 | 94 | 0 | 0 | True | False | True |
| anonymous_1204 | direct-call target or image entry | discardable | 8 | 8 | 8 | 0 | 0 | True | False | True |
| anonymous_1205 | direct-call target or image entry | discardable | 316 | 316 | 316 | 0 | 0 | True | False | True |
| anonymous_1206 | direct-call target or image entry | discardable | 19 | 19 | 19 | 0 | 0 | True | False | True |
| anonymous_1207 | direct-call target or image entry | discardable | 644 | 627 | 627 | 0 | 0 | False | False | False |
| anonymous_1208 | direct-call target or image entry | discardable | 277 | 277 | 277 | 0 | 0 | True | False | True |
| anonymous_1209 | direct-call target or image entry | discardable | 71 | 71 | 71 | 0 | 0 | True | False | True |
| anonymous_1210 | direct-call target or image entry | discardable | 20 | 20 | 20 | 0 | 0 | True | False | True |
| anonymous_1211 | direct-call target or image entry | discardable | 156 | 156 | 156 | 0 | 0 | True | False | True |
| anonymous_1212 | direct-call target or image entry | discardable | 86 | 86 | 86 | 0 | 0 | True | False | True |
| anonymous_1213 | direct-call target or image entry | discardable | 105 | 105 | 105 | 0 | 0 | True | False | True |
| anonymous_1214 | direct-call target or image entry | discardable | 86 | 86 | 86 | 0 | 0 | True | False | True |
| anonymous_1215 | direct-call target or image entry | discardable | 31 | 31 | 31 | 0 | 0 | True | False | True |
| anonymous_1216 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | True | False | True |
| anonymous_1217 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | True | False | True |
| anonymous_1218 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | True | False | True |
| anonymous_1219 | direct-call target or image entry | discardable | 46 | 46 | 46 | 0 | 0 | True | False | True |
| anonymous_1220 | direct-call target or image entry | discardable | 130 | 130 | 130 | 0 | 0 | True | False | True |
| anonymous_1221 | direct-call target or image entry | discardable | 48 | 48 | 48 | 0 | 0 | True | False | True |
| anonymous_1222 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | True | False | True |
| anonymous_1223 | direct-call target or image entry | discardable | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_1224 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | True | False | True |
| anonymous_1225 | direct-call target or image entry | discardable | 144 | 144 | 144 | 0 | 0 | True | False | True |
| anonymous_1226 | direct-call target or image entry | discardable | 1901 | 1901 | 1901 | 0 | 0 | False | False | False |
| anonymous_1227 | direct-call target or image entry | discardable | 103 | 103 | 103 | 0 | 0 | True | False | True |
| anonymous_1228 | direct-call target or image entry | discardable | 396 | 396 | 396 | 0 | 0 | False | False | False |
| anonymous_1229 | direct-call target or image entry | discardable | 211 | 211 | 211 | 0 | 0 | False | False | False |
| anonymous_1230 | direct-call target or image entry | discardable | 522 | 522 | 522 | 0 | 0 | True | False | True |
| anonymous_1231 | direct-call target or image entry | discardable | 170 | 170 | 170 | 0 | 0 | True | False | True |
| anonymous_1232 | direct-call target or image entry | discardable | 458 | 458 | 458 | 0 | 0 | True | False | True |
| anonymous_1233 | direct-call target or image entry | discardable | 176 | 176 | 176 | 0 | 0 | True | False | True |
| anonymous_1234 | direct-call target or image entry | discardable | 662 | 662 | 662 | 0 | 0 | True | False | True |
| anonymous_1235 | direct-call target or image entry | discardable | 467 | 467 | 467 | 0 | 0 | True | False | True |
| anonymous_1236 | direct-call target or image entry | discardable | 223 | 223 | 223 | 0 | 0 | False | False | False |
| anonymous_1237 | direct-call target or image entry | discardable | 126 | 126 | 126 | 0 | 0 | True | False | True |
| anonymous_1238 | direct-call target or image entry | discardable | 328 | 328 | 328 | 0 | 0 | True | False | True |
| anonymous_1239 | direct-call target or image entry | discardable | 141 | 141 | 141 | 0 | 0 | False | False | False |
| anonymous_1240 | direct-call target or image entry | discardable | 92 | 92 | 92 | 0 | 0 | True | False | True |
| anonymous_1241 | direct-call target or image entry | discardable | 33 | 33 | 33 | 0 | 0 | True | False | True |
| anonymous_1242 | direct-call target or image entry | discardable | 149 | 149 | 149 | 0 | 0 | True | False | True |
| anonymous_1243 | direct-call target or image entry | discardable | 1410 | 1410 | 1410 | 0 | 0 | False | False | False |
| anonymous_1244 | direct-call target or image entry | discardable | 69 | 69 | 69 | 0 | 0 | True | False | True |
| anonymous_1245 | direct-call target or image entry | discardable | 649 | 649 | 649 | 0 | 0 | False | False | False |
| anonymous_1246 | direct-call target or image entry | discardable | 507 | 507 | 507 | 0 | 0 | True | False | True |
| anonymous_1247 | direct-call target or image entry | discardable | 8 | 8 | 8 | 0 | 0 | False | False | False |
| anonymous_1248 | direct-call target or image entry | discardable | 37 | 37 | 37 | 0 | 0 | True | False | True |
| anonymous_1249 | direct-call target or image entry | discardable | 29 | 29 | 29 | 0 | 0 | True | False | True |
| anonymous_1250 | direct-call target or image entry | discardable | 61 | 61 | 61 | 0 | 0 | True | False | True |
| anonymous_1251 | direct-call target or image entry | discardable | 44 | 44 | 44 | 0 | 0 | True | False | True |
| anonymous_1252 | direct-call target or image entry | discardable | 1383 | 1383 | 1383 | 0 | 0 | True | False | True |
| anonymous_1253 | direct-call target or image entry | discardable | 900 | 900 | 900 | 0 | 0 | True | False | True |
| anonymous_1254 | direct-call target or image entry | discardable | 171 | 171 | 171 | 0 | 0 | True | False | True |
| anonymous_1255 | direct-call target or image entry | discardable | 9 | 9 | 9 | 0 | 0 | True | False | True |
| anonymous_1256 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | True | False | True |
| anonymous_1257 | direct-call target or image entry | discardable | 249 | 249 | 249 | 0 | 0 | True | False | True |
| anonymous_1258 | direct-call target or image entry | discardable | 162 | 162 | 162 | 0 | 0 | True | False | True |
| anonymous_1259 | direct-call target or image entry | discardable | 146 | 146 | 146 | 0 | 0 | True | False | True |
| anonymous_1260 | direct-call target or image entry | discardable | 88 | 88 | 88 | 0 | 0 | True | False | True |
| anonymous_1261 | direct-call target or image entry | discardable | 79 | 79 | 79 | 0 | 0 | True | False | True |
| anonymous_1262 | direct-call target or image entry | discardable | 49 | 49 | 49 | 0 | 0 | True | False | True |
| anonymous_1263 | direct-call target or image entry | discardable | 60 | 60 | 60 | 0 | 0 | True | False | True |
| anonymous_1264 | direct-call target or image entry | discardable | 159 | 159 | 159 | 0 | 0 | True | False | True |
| anonymous_1265 | direct-call target or image entry | discardable | 94 | 94 | 94 | 0 | 0 | True | False | True |
| anonymous_1266 | direct-call target or image entry | discardable | 577 | 577 | 577 | 0 | 0 | True | False | True |
| anonymous_1267 | direct-call target or image entry | discardable | 546 | 546 | 546 | 0 | 0 | True | False | True |
| anonymous_1268 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1269 | direct-call target or image entry | discardable | 294 | 294 | 294 | 0 | 0 | True | False | True |
| anonymous_1270 | direct-call target or image entry | discardable | 288 | 288 | 288 | 0 | 0 | True | False | True |
| anonymous_1271 | direct-call target or image entry | discardable | 117 | 117 | 117 | 0 | 0 | True | False | True |
| anonymous_1272 | direct-call target or image entry | discardable | 1795 | 1795 | 1795 | 0 | 0 | True | False | True |
| anonymous_1273 | direct-call target or image entry | discardable | 319 | 319 | 319 | 0 | 0 | True | False | True |
| anonymous_1274 | direct-call target or image entry | discardable | 448 | 448 | 448 | 0 | 0 | True | False | True |
| anonymous_1275 | direct-call target or image entry | discardable | 299 | 299 | 299 | 0 | 0 | True | False | True |
| anonymous_1276 | direct-call target or image entry | discardable | 299 | 299 | 299 | 0 | 0 | True | False | True |
| anonymous_1277 | direct-call target or image entry | discardable | 94 | 94 | 94 | 0 | 0 | True | False | True |
| anonymous_1278 | direct-call target or image entry | discardable | 39 | 39 | 39 | 0 | 0 | False | False | False |
| anonymous_1279 | direct-call target or image entry | discardable | 40 | 40 | 40 | 0 | 0 | False | False | False |
| anonymous_1280 | direct-call target or image entry | discardable | 23 | 23 | 23 | 0 | 0 | True | False | True |
| anonymous_1281 | direct-call target or image entry | discardable | 93 | 93 | 93 | 0 | 0 | True | False | True |
| anonymous_1282 | direct-call target or image entry | discardable | 492 | 492 | 492 | 0 | 0 | True | False | True |
| anonymous_1283 | direct-call target or image entry | discardable | 905 | 905 | 905 | 0 | 0 | True | False | True |
| anonymous_1284 | direct-call target or image entry | discardable | 1095 | 1095 | 1095 | 0 | 0 | True | False | True |
| anonymous_1285 | direct-call target or image entry | discardable | 951 | 951 | 951 | 0 | 0 | True | False | True |
| anonymous_1286 | direct-call target or image entry | discardable | 590 | 590 | 590 | 0 | 0 | True | False | True |
| anonymous_1287 | direct-call target or image entry | discardable | 534 | 534 | 534 | 0 | 0 | True | False | True |
| anonymous_1288 | direct-call target or image entry | discardable | 81 | 81 | 81 | 0 | 0 | True | False | True |
| anonymous_1289 | direct-call target or image entry | discardable | 104 | 104 | 104 | 0 | 0 | True | False | True |
| anonymous_1290 | direct-call target or image entry | discardable | 106 | 106 | 106 | 0 | 0 | True | False | True |
| anonymous_1291 | direct-call target or image entry | discardable | 46 | 46 | 46 | 0 | 0 | True | False | True |
| anonymous_1292 | direct-call target or image entry | discardable | 84 | 84 | 84 | 0 | 0 | True | False | True |
| anonymous_1293 | direct-call target or image entry | discardable | 138 | 138 | 138 | 0 | 0 | True | False | True |
| anonymous_1294 | direct-call target or image entry | discardable | 207 | 207 | 207 | 0 | 0 | True | False | True |
| anonymous_1295 | direct-call target or image entry | discardable | 118 | 118 | 118 | 0 | 0 | True | False | True |
| anonymous_1296 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1297 | direct-call target or image entry | discardable | 182 | 182 | 182 | 0 | 0 | True | False | True |
| anonymous_1298 | direct-call target or image entry | discardable | 96 | 96 | 96 | 0 | 0 | True | False | True |
| anonymous_1299 | direct-call target or image entry | discardable | 351 | 351 | 351 | 0 | 0 | False | False | False |
| anonymous_1300 | direct-call target or image entry | discardable | 1238 | 1238 | 1238 | 0 | 0 | True | False | True |
| anonymous_1301 | direct-call target or image entry | discardable | 462 | 462 | 462 | 0 | 0 | True | False | True |
| anonymous_1302 | direct-call target or image entry | discardable | 452 | 452 | 452 | 0 | 0 | True | False | True |
| anonymous_1303 | direct-call target or image entry | discardable | 454 | 454 | 454 | 0 | 0 | True | False | True |
| anonymous_1304 | direct-call target or image entry | discardable | 458 | 458 | 458 | 0 | 0 | True | False | True |
| anonymous_1305 | direct-call target or image entry | discardable | 1491 | 1491 | 1491 | 0 | 0 | True | False | True |
| anonymous_1306 | direct-call target or image entry | discardable | 989 | 989 | 989 | 0 | 0 | True | False | True |
| anonymous_1307 | direct-call target or image entry | discardable | 223 | 223 | 223 | 0 | 0 | True | False | True |
| anonymous_1308 | direct-call target or image entry | discardable | 346 | 346 | 346 | 0 | 0 | True | False | True |
| anonymous_1309 | direct-call target or image entry | discardable | 555 | 555 | 555 | 0 | 0 | True | False | True |
| anonymous_1310 | direct-call target or image entry | discardable | 32 | 32 | 32 | 0 | 0 | False | False | False |
| anonymous_1311 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | False | False | False |
| anonymous_1312 | direct-call target or image entry | discardable | 369 | 369 | 369 | 0 | 0 | True | False | True |
| anonymous_1313 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | False | False | False |
| anonymous_1314 | direct-call target or image entry | discardable | 764 | 764 | 764 | 0 | 0 | False | False | False |
| anonymous_1315 | direct-call target or image entry | discardable | 71 | 71 | 71 | 0 | 0 | False | False | False |
| anonymous_1316 | direct-call target or image entry | discardable | 42 | 42 | 42 | 0 | 0 | False | False | False |
| anonymous_1317 | direct-call target or image entry | discardable | 168 | 168 | 168 | 0 | 0 | False | False | False |
| anonymous_1318 | direct-call target or image entry | discardable | 48 | 48 | 48 | 0 | 0 | False | False | False |
| anonymous_1319 | direct-call target or image entry | discardable | 108 | 108 | 108 | 0 | 0 | True | False | True |
| anonymous_1320 | direct-call target or image entry | discardable | 506 | 506 | 506 | 0 | 0 | True | False | True |
| anonymous_1321 | direct-call target or image entry | discardable | 463 | 463 | 463 | 0 | 0 | True | False | True |
| anonymous_1322 | direct-call target or image entry | discardable | 560 | 560 | 560 | 0 | 0 | True | False | True |
| anonymous_1323 | direct-call target or image entry | discardable | 1035 | 1035 | 1035 | 0 | 0 | True | False | True |
| anonymous_1324 | direct-call target or image entry | discardable | 769 | 769 | 769 | 0 | 0 | True | False | True |
| anonymous_1325 | direct-call target or image entry | discardable | 417 | 417 | 417 | 0 | 0 | True | False | True |
| anonymous_1326 | direct-call target or image entry | discardable | 85 | 85 | 85 | 0 | 0 | True | False | True |
| anonymous_1327 | direct-call target or image entry | discardable | 325 | 325 | 325 | 0 | 0 | True | False | True |
| anonymous_1328 | direct-call target or image entry | discardable | 209 | 209 | 209 | 0 | 0 | True | False | True |
| anonymous_1329 | direct-call target or image entry | discardable | 373 | 373 | 373 | 0 | 0 | True | False | True |
| anonymous_1330 | direct-call target or image entry | discardable | 58 | 58 | 58 | 0 | 0 | False | False | False |
| anonymous_1331 | direct-call target or image entry | discardable | 1697 | 52 | 52 | 0 | 0 | False | False | False |
| anonymous_1332 | direct-call target or image entry | discardable | 35 | 35 | 35 | 0 | 0 | False | False | False |
| anonymous_1333 | direct-call target or image entry | discardable | 610 | 610 | 610 | 0 | 0 | False | False | False |
| anonymous_1334 | direct-call target or image entry | discardable | 27 | 27 | 27 | 0 | 0 | False | False | False |
| anonymous_1335 | direct-call target or image entry | discardable | 319 | 319 | 319 | 0 | 0 | True | False | True |
| anonymous_1336 | direct-call target or image entry | discardable | 55756 | 142 | 142 | 0 | 0 | True | False | True |
| anonymous_1337 | direct-call target or image entry | discardable | 91 | 91 | 91 | 0 | 0 | True | False | True |
| anonymous_1338 | direct-call target or image entry | discardable | 48 | 48 | 48 | 0 | 0 | True | False | True |
| anonymous_1339 | direct-call target or image entry | discardable | 943 | 943 | 943 | 0 | 0 | True | False | True |
| anonymous_1340 | direct-call target or image entry | discardable | 25 | 25 | 25 | 0 | 0 | True | False | True |
| anonymous_1341 | direct-call target or image entry | discardable | 31 | 31 | 31 | 0 | 0 | True | False | True |
| anonymous_1342 | direct-call target or image entry | discardable | 97 | 97 | 97 | 0 | 0 | True | False | True |
| anonymous_1343 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | True | False | True |
| anonymous_1344 | direct-call target or image entry | discardable | 41 | 41 | 41 | 0 | 0 | True | False | True |
| anonymous_1345 | direct-call target or image entry | discardable | 12 | 12 | 12 | 0 | 0 | True | False | True |
| anonymous_1346 | direct-call target or image entry | discardable | 116 | 116 | 116 | 0 | 0 | True | False | True |
| anonymous_1347 | direct-call target or image entry | discardable | 256 | 253 | 253 | 0 | 0 | True | False | True |
| anonymous_1348 | direct-call target or image entry | discardable | 254 | 254 | 254 | 0 | 0 | False | False | False |
| anonymous_1349 | direct-call target or image entry | discardable | 249 | 249 | 249 | 0 | 0 | True | False | True |
| anonymous_1350 | direct-call target or image entry | discardable | 129 | 129 | 129 | 0 | 0 | False | False | False |
| anonymous_1351 | direct-call target or image entry | discardable | 212 | 212 | 212 | 0 | 0 | False | False | False |
| anonymous_1352 | direct-call target or image entry | discardable | 131 | 131 | 131 | 0 | 0 | False | False | False |
| anonymous_1353 | direct-call target or image entry | discardable | 204 | 204 | 204 | 0 | 0 | False | False | False |
| anonymous_1354 | direct-call target or image entry | discardable | 123 | 123 | 123 | 0 | 0 | False | False | False |
| anonymous_1355 | direct-call target or image entry | discardable | 220 | 220 | 220 | 0 | 0 | True | False | True |
| anonymous_1356 | direct-call target or image entry | discardable | 1873 | 1864 | 1864 | 0 | 0 | True | False | True |
| anonymous_1357 | direct-call target or image entry | discardable | 28 | 28 | 28 | 0 | 0 | True | False | True |
| anonymous_1358 | direct-call target or image entry | discardable | 19 | 19 | 19 | 0 | 0 | False | False | False |
| anonymous_1359 | direct-call target or image entry | discardable | 426 | 426 | 426 | 0 | 0 | True | False | True |
| anonymous_1360 | direct-call target or image entry | discardable | 67 | 67 | 67 | 0 | 0 | True | False | True |
