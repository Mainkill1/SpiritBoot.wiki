# Reference memory census and public function comparison

This page publishes original sizing and behavioral observations from an authorized investigator. It contains no reference instructions, pseudocode, reconstructed control-flow graph or private symbol names. Product implementations use owned source and independently authored public contracts.

The resident reference kernel spans 45 unique pages / 180 KiB. Executable-region content is 153,136 bytes; writable-region content is 28,772 bytes. Embedded readonly data prevents treating all executable bytes as instructions. Section ranges share pages; separately rounding them overcounts. Discardable content spans 112 pages, of which 111 are unmapped at the checkpoint and one shares live content.

## Known limits

There are 1,361 inferred entry walks, not 1,361 certified functions. Shared tails, interior entries and unresolved indirect branches affect lengths. 58,410 executable-region bytes remain unclassified. Ten retained-executable-region indirect-table candidates have no established extent; the full census has 22 records / 20 unique candidate addresses (10 retained executable, one writable, nine INIT). 199 public entry walks were not observed in bounded traces; none is proved globally unused. A function-size comparison covers the public entry/thunk only and omits helper work.

Two traces record 11,084,723 and 12,572,266 block entries. ROM execution occurs during startup; none after title entry in those traces. This does not qualify every reset, error or gameplay path or demonstrate universal absence of ROM calls. Mapped ROM aliases alone are not executed code.

## Deeper accounting update

[[Memory-Reference-Deep-Census]] refines the old 58,410 unknown bytes into 1,504 bytes of exact export metadata, 740 bytes of additional bounded trace-anchored coverage and 56,166 still-unknown bytes. It reconciles every byte of the 180 KiB physical image, including shared section pages. The original image total is unchanged. Walk-size summation double-counts 1,424 bytes; inferred address envelopes cannot be function sizes. Runtime ROM execution remains unobserved in both retained traces, including captured lower aliases, with dynamic-alias and workload limits stated.

The exhaustive metadata is published in [[Memory-Reference-Entry-Walk-Ledger]] and [[Memory-Reference-Unclassified-Ranges]]. Unknown table boundaries and unobserved calls remain explicit.

## All 330 public entry comparisons

Owned-side sizes refer to the original release64 audit tree, not a newly measured #129 table.

| Ordinal | Public API | Reference decoded reachable bytes | Reference inferred extent bytes | Owned compiler extent bytes |
| ---: | --- | ---: | ---: | ---: |
| 1 | AvGetSavedDataAddress | 6 | 6 | 6 |
| 2 | AvSendTVEncoderOption | 65 | 1074 | 374 |
| 3 | AvSetDisplayMode | 1308 | 1308 | 128 |
| 4 | AvSetSavedDataAddress | 12 | 12 | 12 |
| 5 | DbgBreakPoint | 1 | 1 | Unproved |
| 6 | DbgBreakPointWithStatus | 5 | 5 | Unproved |
| 8 | DbgPrint | 90 | 90 | 3 |
| 9 | HalReadSMCTrayState | 132 | 132 | 81 |
| 10 | DbgPrompt | 63 | 63 | 23 |
| 12 | ExAcquireReadWriteLockExclusive | 35 | 35 | 74 |
| 13 | ExAcquireReadWriteLockShared | 48 | 48 | 110 |
| 14 | ExAllocatePool | 17 | 17 | 38 |
| 15 | ExAllocatePoolWithTag | 439 | 439 | 37 |
| 17 | ExFreePool | 349 | 349 | 29 |
| 18 | ExInitializeReadWriteLock | 55 | 55 | 75 |
| 19 | ExInterlockedAddLargeInteger | 49 | 49 | 45 |
| 20 | ExInterlockedAddLargeStatistic | 7 | 7 | Unproved |
| 21 | ExInterlockedCompareExchange64 | 27 | 27 | 29 |
| 23 | ExQueryPoolBlockSize | 31 | 31 | 188 |
| 24 | ExQueryNonVolatileSetting | 397 | 397 | 384 |
| 25 | ExReadWriteRefurbInfo | 262 | 262 | 171 |
| 26 | ExRaiseException | 152 | 152 | Unproved |
| 27 | ExRaiseStatus | 178 | 178 | Unproved |
| 28 | ExReleaseReadWriteLock | 86 | 86 | 152 |
| 29 | ExSaveNonVolatileSetting | 471 | 471 | 277 |
| 32 | ExfInterlockedInsertHeadList | 22 | 22 | 51 |
| 33 | ExfInterlockedInsertTailList | 23 | 23 | 51 |
| 34 | ExfInterlockedRemoveHeadList | 21 | 21 | 51 |
| 35 | FscGetCacheSize | 6 | 6 | 9 |
| 36 | FscInvalidateIdleBlocks | 121 | 121 | 213 |
| 37 | FscSetCacheSize | 102 | 102 | 459 |
| 38 | HalClearSoftwareInterrupt | 16 | 16 | 14 |
| 39 | HalDisableSystemInterrupt | 43 | 43 | 37 |
| 43 | HalEnableSystemInterrupt | 96 | 96 | 45 |
| 44 | HalGetInterruptVector | 34 | 34 | 56 |
| 45 | HalReadSMBusValue | 154 | 154 | 111 |
| 46 | HalReadWritePCISpace | 117 | 117 | 156 |
| 47 | HalRegisterShutdownNotification | 135 | 135 | 161 |
| 48 | HalRequestSoftwareInterrupt | 50 | 50 | 57 |
| 49 | HalReturnToFirmware | 123 | 123 | 582 |
| 50 | HalWriteSMBusValue | 133 | 133 | 66 |
| 51 | InterlockedCompareExchange | 10 | 10 | 11 |
| 52 | InterlockedDecrement | 10 | 10 | 9 |
| 53 | InterlockedIncrement | 10 | 10 | 11 |
| 54 | InterlockedExchange | 8 | 8 | 10 |
| 55 | InterlockedExchangeAdd | 6 | 6 | 7 |
| 56 | InterlockedFlushSList | 33 | 33 | Unproved |
| 57 | InterlockedPopEntrySList | 33 | 33 | 88 |
| 58 | InterlockedPushEntrySList | 31 | 31 | 105 |
| 59 | IoAllocateIrp | 114 | 114 | 30 |
| 60 | IoBuildAsynchronousFsdRequest | 113 | 113 | 519 |
| 61 | IoBuildDeviceIoControlRequest | 168 | 168 | 567 |
| 62 | IoBuildSynchronousFsdRequest | 88 | 88 | 84 |
| 63 | IoCheckShareAccess | 301 | 301 | 383 |
| 65 | IoCreateDevice | 368 | 368 | 190 |
| 66 | IoCreateFile | 410 | 410 | 143 |
| 67 | IoCreateSymbolicLink | 61 | 61 | 126 |
| 68 | IoDeleteDevice | 60 | 60 | 176 |
| 69 | IoDeleteSymbolicLink | 72 | 72 | 158 |
| 72 | IoFreeIrp | 40 | 40 | 143 |
| 73 | IoInitializeIrp | 83 | 83 | 87 |
| 74 | IoInvalidDeviceRequest | 26 | 26 | 8 |
| 75 | IoQueryFileInformation | 29 | 29 | 89 |
| 76 | IoQueryVolumeInformation | 29 | 29 | 76 |
| 77 | IoQueueThreadIrp | 51 | 51 | 82 |
| 78 | IoRemoveShareAccess | 73 | 73 | 96 |
| 79 | IoSetIoCompletion | 72 | 72 | 58 |
| 80 | IoSetShareAccess | 206 | 206 | 257 |
| 81 | IoStartNextPacket | 43 | 43 | 29 |
| 82 | IoStartNextPacketByKey | 52 | 52 | 71 |
| 83 | IoStartPacket | 104 | 104 | 44 |
| 84 | IoSynchronousDeviceIoControlRequest | 126 | 126 | 180 |
| 85 | IoSynchronousFsdRequest | 108 | 108 | 150 |
| 86 | IofCallDriver | 51 | 51 | 93 |
| 87 | IofCompleteRequest | 489 | 489 | 924 |
| 90 | IoDismountVolume | 81 | 81 | 149 |
| 91 | IoDismountVolumeByName | 56 | 56 | 69 |
| 92 | KeAlertResumeThread | 103 | 103 | 142 |
| 93 | KeAlertThread | 81 | 81 | 113 |
| 94 | KeBoostPriorityThread | 73 | 73 | 93 |
| 95 | KeBugCheck | 16 | 16 | 39 |
| 96 | KeBugCheckEx | 110 | 110 | 51 |
| 97 | KeCancelTimer | 47 | 47 | 164 |
| 98 | KeConnectInterrupt | 128 | 128 | 108 |
| 99 | KeDelayExecutionThread | 465 | 465 | 919 |
| 100 | KeDisconnectInterrupt | 104 | 104 | 53 |
| 101 | KeEnterCriticalRegion | 9 | 9 | 10 |
| 103 | KeGetCurrentIrql | 8 | 8 | 6 |
| 104 | KeGetCurrentThread | 6 | 6 | 11 |
| 105 | KeInitializeApc | 68 | 68 | 70 |
| 106 | KeInitializeDeviceQueue | 28 | 28 | 22 |
| 107 | KeInitializeDpc | 30 | 30 | 30 |
| 108 | KeInitializeEvent | 33 | 33 | 34 |
| 109 | KeInitializeInterrupt | 109 | 109 | 156 |
| 110 | KeInitializeMutant | 93 | 93 | 137 |
| 111 | KeInitializeQueue | 66 | 66 | 71 |
| 112 | KeInitializeSemaphore | 36 | 36 | 37 |
| 113 | KeInitializeTimerEx | 45 | 45 | 47 |
| 114 | KeInsertByKeyDeviceQueue | 72 | 72 | 118 |
| 115 | KeInsertDeviceQueue | 46 | 46 | 83 |
| 116 | KeInsertHeadQueue | 40 | 40 | 70 |
| 117 | KeInsertQueue | 40 | 40 | 68 |
| 118 | KeInsertQueueApc | 63 | 63 | 339 |
| 119 | KeInsertQueueDpc | 120 | 120 | 174 |
| 121 | KeIsExecutingDpc | 6 | 6 | 13 |
| 122 | KeLeaveCriticalRegion | 35 | 35 | 47 |
| 123 | KePulseEvent | 86 | 86 | 111 |
| 124 | KeQueryBasePriorityThread | 49 | 49 | 69 |
| 125 | KeQueryInterruptTime | 24 | 24 | 10 |
| 126 | KeQueryPerformanceCounter | 59 | 59 | 122 |
| 127 | KeQueryPerformanceFrequency | 8 | 8 | 8 |
| 128 | KeQuerySystemTime | 35 | 35 | 38 |
| 129 | KeRaiseIrqlToDpcLevel | 15 | 15 | 13 |
| 130 | KeRaiseIrqlToSynchLevel | 15 | 15 | 13 |
| 131 | KeReleaseMutant | 165 | 165 | 263 |
| 132 | KeReleaseSemaphore | 117 | 117 | 128 |
| 133 | KeRemoveByKeyDeviceQueue | 79 | 79 | 117 |
| 134 | KeRemoveDeviceQueue | 37 | 37 | 82 |
| 135 | KeRemoveEntryDeviceQueue | 47 | 47 | 80 |
| 136 | KeRemoveQueue | 457 | 457 | 1592 |
| 137 | KeRemoveQueueDpc | 33 | 33 | 100 |
| 138 | KeResetEvent | 30 | 30 | 43 |
| 139 | KeRestoreFloatingPointState | 270 | 270 | 176 |
| 140 | KeResumeThread | 63 | 63 | 97 |
| 141 | KeRundownQueue | 73 | 73 | 137 |
| 142 | KeSaveFloatingPointState | 336 | 336 | 249 |
| 143 | KeSetBasePriorityThread | 206 | 206 | 309 |
| 144 | KeSetDisableBoostThread | 34 | 34 | 40 |
| 145 | KeSetEvent | 119 | 119 | 225 |
| 146 | KeSetEventBoostPriority | 72 | 72 | 226 |
| 147 | KeSetPriorityProcess | 250 | 250 | 80 |
| 148 | KeSetPriorityThread | 57 | 57 | 90 |
| 149 | KeSetTimer | 26 | 26 | 51 |
| 150 | KeSetTimerEx | 186 | 186 | 367 |
| 151 | KeStallExecutionProcessor | 42 | 56 | Unproved |
| 152 | KeSuspendThread | 91 | 91 | 141 |
| 153 | KeSynchronizeExecution | 45 | 45 | 154 |
| 155 | KeTestAlertThread | 66 | 66 | 89 |
| 158 | KeWaitForMultipleObjects | 769 | 769 | 1463 |
| 159 | KeWaitForSingleObject | 620 | 620 | 1203 |
| 160 | KfRaiseIrql | 14 | 14 | 12 |
| 161 | KfLowerIrql | 82 | 83 | 78 |
| 163 | KiUnlockDispatcherDatabase | 148 | 148 | 282 |
| 165 | MmAllocateContiguousMemory | 20 | 20 | 52 |
| 166 | MmAllocateContiguousMemoryEx | 450 | 450 | 404 |
| 167 | MmAllocateSystemMemory | 30 | 30 | 530 |
| 168 | MmClaimGpuInstanceMemory | 188 | 188 | 229 |
| 169 | MmCreateKernelStack | 42 | 42 | 87 |
| 170 | MmDeleteKernelStack | 32 | 32 | 85 |
| 171 | MmFreeContiguousMemory | 99 | 99 | 429 |
| 172 | MmFreeSystemMemory | 21 | 21 | 199 |
| 173 | MmGetPhysicalAddress | 78 | 78 | 36 |
| 174 | MmIsAddressValid | 80 | 80 | 80 |
| 175 | MmLockUnlockBufferPages | 143 | 143 | 632 |
| 176 | MmLockUnlockPhysicalPage | 62 | 62 | 55 |
| 177 | MmMapIoSpace | 201 | 201 | 67 |
| 178 | MmPersistContiguousMemory | 96 | 96 | 257 |
| 179 | MmQueryAddressProtect | 97 | 97 | 195 |
| 180 | MmQueryAllocationSize | 61 | 61 | 95 |
| 181 | MmQueryStatistics | 118 | 118 | 220 |
| 182 | MmSetAddressProtect | 131 | 131 | 276 |
| 183 | MmUnmapIoSpace | 83 | 83 | 3 |
| 184 | NtAllocateVirtualMemory | 1047 | 1076 | 52 |
| 185 | NtCancelTimer | 156 | 156 | 442 |
| 186 | NtClearEvent | 49 | 49 | 85 |
| 187 | NtClose | 136 | 136 | 29 |
| 188 | NtCreateDirectoryObject | 58 | 58 | 77 |
| 189 | NtCreateEvent | 107 | 107 | 238 |
| 190 | NtCreateFile | 41 | 41 | 140 |
| 191 | NtCreateIoCompletion | 72 | 72 | 83 |
| 192 | NtCreateMutant | 58 | 58 | 189 |
| 193 | NtCreateSemaphore | 85 | 85 | 240 |
| 194 | NtCreateTimer | 105 | 105 | 84 |
| 195 | NtDeleteFile | 110 | 110 | 233 |
| 196 | NtDeviceIoControlFile | 44 | 44 | 95 |
| 197 | NtDuplicateObject | 77 | 77 | 1283 |
| 198 | NtFlushBuffersFile | 224 | 224 | 501 |
| 199 | NtFreeVirtualMemory | 684 | 684 | 556 |
| 200 | NtFsControlFile | 44 | 44 | 93 |
| 201 | NtOpenDirectoryObject | 23 | 23 | 77 |
| 202 | NtOpenFile | 37 | 37 | 137 |
| 203 | NtOpenSymbolicLinkObject | 23 | 23 | 77 |
| 204 | NtProtectVirtualMemory | 387 | 387 | 387 |
| 205 | NtPulseEvent | 67 | 67 | 99 |
| 206 | NtQueueApcThread | 122 | 122 | 244 |
| 207 | NtQueryDirectoryFile | 281 | 281 | 305 |
| 208 | NtQueryDirectoryObject | 239 | 239 | 1013 |
| 209 | NtQueryEvent | 60 | 60 | 51 |
| 210 | NtQueryFullAttributesFile | 109 | 109 | 249 |
| 211 | NtQueryInformationFile | 574 | 574 | 1352 |
| 212 | NtQueryIoCompletion | 52 | 52 | 51 |
| 213 | NtQueryMutant | 80 | 80 | 51 |
| 214 | NtQuerySemaphore | 60 | 60 | 51 |
| 215 | NtQuerySymbolicLinkObject | 119 | 119 | 177 |
| 216 | NtQueryTimer | 100 | 100 | 51 |
| 217 | NtQueryVirtualMemory | 516 | 516 | 448 |
| 218 | NtQueryVolumeInformationFile | 335 | 335 | 867 |
| 219 | NtReadFile | 460 | 460 | 79 |
| 220 | NtReadFileScatter | 501 | 501 | 64 |
| 221 | NtReleaseMutant | 88 | 88 | 145 |
| 222 | NtReleaseSemaphore | 102 | 102 | 201 |
| 223 | NtRemoveIoCompletion | 167 | 167 | 302 |
| 224 | NtResumeThread | 59 | 59 | 101 |
| 225 | NtSetEvent | 67 | 67 | 185 |
| 226 | NtSetInformationFile | 951 | 951 | 524 |
| 227 | NtSetIoCompletion | 64 | 64 | 132 |
| 228 | NtSetSystemTime | 125 | 125 | 427 |
| 229 | NtSetTimerEx | 366 | 366 | 67 |
| 230 | NtSignalAndWaitForSingleObjectEx | 219 | 277 | 54 |
| 231 | NtSuspendThread | 119 | 165 | 122 |
| 232 | NtUserIoApcDispatcher | 46 | 46 | 71 |
| 233 | NtWaitForSingleObject | 22 | 22 | 200 |
| 234 | NtWaitForSingleObjectEx | 97 | 117 | 147 |
| 235 | NtWaitForMultipleObjectsEx | 345 | 371 | 92 |
| 236 | NtWriteFile | 482 | 482 | 79 |
| 237 | NtWriteFileGather | 523 | 523 | 67 |
| 238 | NtYieldExecution | 166 | 166 | 408 |
| 239 | ObCreateObject | 270 | 270 | 654 |
| 241 | ObInsertObject | 496 | 496 | 560 |
| 242 | ObMakeTemporaryObject | 56 | 56 | 52 |
| 243 | ObOpenObjectByName | 97 | 97 | 130 |
| 244 | ObOpenObjectByPointer | 80 | 80 | 278 |
| 246 | ObReferenceObjectByHandle | 119 | 119 | 186 |
| 247 | ObReferenceObjectByName | 29 | 29 | 283 |
| 248 | ObReferenceObjectByPointer | 45 | 45 | 110 |
| 250 | ObfDereferenceObject | 67 | 67 | 46 |
| 251 | ObfReferenceObject | 28 | 28 | 45 |
| 252 | PhyGetLinkState | 63 | 63 | 59 |
| 253 | PhyInitialize | 423 | 423 | 343 |
| 254 | PsCreateSystemThread | 42 | 42 | 83 |
| 255 | PsCreateSystemThreadEx | 416 | 416 | 302 |
| 256 | PsQueryStatistics | 45 | 45 | 81 |
| 257 | PsSetCreateThreadNotifyRoutine | 47 | 47 | 171 |
| 258 | PsTerminateSystemThread | 282 | 282 | 57 |
| 260 | RtlAnsiStringToUnicodeString | 158 | 158 | 218 |
| 261 | RtlAppendStringToString | 76 | 76 | 90 |
| 262 | RtlAppendUnicodeStringToString | 102 | 102 | 131 |
| 263 | RtlAppendUnicodeToString | 113 | 113 | 138 |
| 264 | RtlAssert | 158 | 158 | 12 |
| 265 | RtlCaptureContext | 96 | 163 | Unproved |
| 266 | RtlCaptureStackBackTrace | 112 | 112 | 147 |
| 267 | RtlCharToInteger | 266 | 290 | 235 |
| 268 | RtlCompareMemory | 71 | 71 | Unproved |
| 269 | RtlCompareMemoryUlong | 33 | 33 | Unproved |
| 270 | RtlCompareString | 140 | 140 | 161 |
| 271 | RtlCompareUnicodeString | 334 | 334 | 173 |
| 272 | RtlCopyString | 66 | 66 | 59 |
| 273 | RtlCopyUnicodeString | 94 | 94 | 126 |
| 274 | RtlCreateUnicodeString | 74 | 74 | 103 |
| 275 | RtlDowncaseUnicodeChar | 78 | 78 | 21 |
| 276 | RtlDowncaseUnicodeString | 200 | 200 | 163 |
| 277 | RtlEnterCriticalSection | 65 | 69 | 86 |
| 278 | RtlEnterCriticalSectionAndRegion | 81 | 101 | 27 |
| 279 | RtlEqualString | 115 | 115 | 64 |
| 280 | RtlEqualUnicodeString | 260 | 260 | 64 |
| 281 | RtlExtendedIntegerMultiply | 86 | 86 | 38 |
| 282 | RtlExtendedLargeIntegerDivide | 89 | 90 | 93 |
| 283 | RtlExtendedMagicDivide | 142 | 142 | 274 |
| 284 | RtlFillMemory | 49 | 49 | Unproved |
| 285 | RtlFillMemoryUlong | 22 | 22 | Unproved |
| 286 | RtlFreeAnsiString | 26 | 26 | 54 |
| 287 | RtlFreeUnicodeString | 26 | 26 | 54 |
| 288 | RtlGetCallersAddress | 133 | 133 | 106 |
| 289 | RtlInitAnsiString | 43 | 43 | 65 |
| 290 | RtlInitUnicodeString | 47 | 47 | 69 |
| 291 | RtlInitializeCriticalSection | 37 | 37 | 43 |
| 292 | RtlIntegerToChar | 216 | 240 | 150 |
| 293 | RtlIntegerToUnicodeString | 76 | 76 | 102 |
| 294 | RtlLeaveCriticalSection | 41 | 54 | 56 |
| 295 | RtlLeaveCriticalSectionAndRegion | 74 | 86 | 27 |
| 296 | RtlLowerChar | 95 | 95 | 22 |
| 297 | RtlMapGenericMask | 80 | 80 | 66 |
| 298 | RtlMoveMemory | 67 | 67 | Unproved |
| 299 | RtlMultiByteToUnicodeN | 61 | 61 | 67 |
| 300 | RtlMultiByteToUnicodeSize | 17 | 17 | 17 |
| 301 | RtlNtStatusToDosError | 208 | 208 | 130 |
| 302 | RtlRaiseException | 154 | 154 | Unproved |
| 303 | RtlRaiseStatus | 40 | 40 | Unproved |
| 304 | RtlTimeFieldsToTime | 399 | 399 | 411 |
| 305 | RtlTimeToTimeFields | 301 | 301 | 375 |
| 306 | RtlTryEnterCriticalSection | 72 | 72 | 63 |
| 307 | RtlUlongByteSwap | 5 | 5 | 5 |
| 308 | RtlUnicodeStringToAnsiString | 179 | 179 | 208 |
| 309 | RtlUnicodeStringToInteger | 360 | 384 | 329 |
| 310 | RtlUnicodeToMultiByteN | 68 | 68 | 75 |
| 311 | RtlUnicodeToMultiByteSize | 17 | 17 | 17 |
| 312 | RtlUnwind | 420 | 420 | 563 |
| 313 | RtlUpcaseUnicodeChar | 75 | 75 | 21 |
| 314 | RtlUpcaseUnicodeString | 197 | 197 | 148 |
| 315 | RtlUpcaseUnicodeToMultiByteN | 180 | 180 | 84 |
| 316 | RtlUpperChar | 92 | 92 | 22 |
| 317 | RtlUpperString | 64 | 64 | 79 |
| 318 | RtlUshortByteSwap | 5 | 5 | 5 |
| 319 | RtlWalkFrameChain | 161 | 168 | 383 |
| 320 | RtlZeroMemory | 36 | 36 | Unproved |
| 327 | XeLoadSection | 111 | 111 | 324 |
| 328 | XeUnloadSection | 60 | 60 | 201 |
| 329 | READ_PORT_BUFFER_UCHAR | 21 | 21 | 19 |
| 330 | READ_PORT_BUFFER_USHORT | 22 | 22 | 20 |
| 331 | READ_PORT_BUFFER_ULONG | 21 | 21 | 19 |
| 332 | WRITE_PORT_BUFFER_UCHAR | 21 | 21 | 19 |
| 333 | WRITE_PORT_BUFFER_USHORT | 22 | 22 | 20 |
| 334 | WRITE_PORT_BUFFER_ULONG | 21 | 21 | 19 |
| 335 | XcSHAInit | 6 | 6 | 23 |
| 336 | XcSHAUpdate | 6 | 6 | 39 |
| 337 | XcSHAFinal | 6 | 6 | 31 |
| 338 | XcRC4Key | 6 | 6 | 39 |
| 339 | XcRC4Crypt | 6 | 6 | 39 |
| 340 | XcHMAC | 34 | 34 | 67 |
| 341 | XcPKEncPublic | 6 | 6 | 39 |
| 342 | XcPKDecPrivate | 6 | 6 | 39 |
| 343 | XcPKGetKeyLen | 6 | 6 | 23 |
| 344 | XcVerifyPKCS1Signature | 6 | 6 | 39 |
| 345 | XcModExp | 28 | 28 | 53 |
| 346 | XcDESKeyParity | 6 | 6 | 31 |
| 347 | XcKeyTable | 6 | 6 | 39 |
| 348 | XcBlockCrypt | 28 | 28 | 53 |
| 349 | XcBlockCryptCBC | 34 | 34 | 67 |
| 350 | XcCryptService | 6 | 6 | 31 |
| 351 | XcUpdateCrypto | 235 | 235 | 55 |
| 352 | RtlRip | 151 | 151 | 12 |
| 358 | HalIsResetOrShutdownPending | 11 | 11 | 6 |
| 359 | IoMarkIrpMustComplete | 28 | 28 | 3 |
| 360 | HalInitiateShutdown | 113 | 26664 | 8 |
| 361 | RtlSnprintf | 87 | 87 | 43 |
| 362 | RtlSprintf | 88 | 88 | 44 |
| 363 | RtlVsnprintf | 86 | 86 | 40 |
| 364 | RtlVsprintf | 87 | 87 | 41 |
| 365 | HalEnableSecureTrayEject | 34 | 34 | 8 |
| 366 | HalWriteSMCScratchRegister | 24 | 24 | 26 |

## Complete inferred-entry measurement ledger

Internal entries use anonymous research IDs. No private source identifiers or code are included. Counts below come from the first public-entry trace only and measure observed block entries, not duration, invocation count or exclusive cost. That trace leaves 203 public entries unobserved; the combined two-workload summary leaves 199. Overlapping walks must not be summed.

| Public name or anonymous ID | Inferred extent bytes | Decoded reachable bytes | Pages touched | Discardable entry | Startup block entries | Runtime block entries |
| --- | ---: | ---: | ---: | --- | ---: | ---: |
| ExInterlockedAddLargeStatistic | 7 | 7 | 1 | False | 0 | 0 |
| ExfInterlockedInsertHeadList | 22 | 22 | 1 | False | 0 | 0 |
| ExfInterlockedInsertTailList | 23 | 23 | 1 | False | 0 | 0 |
| ExfInterlockedRemoveHeadList | 21 | 21 | 1 | False | 0 | 0 |
| InterlockedPopEntrySList | 33 | 33 | 1 | False | 523 | 18 |
| InterlockedPushEntrySList | 31 | 31 | 1 | False | 136 | 0 |
| InterlockedFlushSList | 33 | 33 | 1 | False | 0 | 0 |
| InterlockedExchange | 8 | 8 | 1 | False | 0 | 12 |
| InterlockedIncrement | 10 | 10 | 1 | False | 0 | 0 |
| InterlockedDecrement | 10 | 10 | 1 | False | 0 | 0 |
| InterlockedCompareExchange | 10 | 10 | 1 | False | 0 | 0 |
| ExInterlockedCompareExchange64 | 27 | 27 | 1 | False | 0 | 0 |
| InterlockedExchangeAdd | 6 | 6 | 1 | False | 0 | 0 |
| ExAcquireReadWriteLockExclusive | 35 | 35 | 1 | False | 0 | 0 |
| ExAcquireReadWriteLockShared | 48 | 48 | 1 | False | 0 | 0 |
| ExReleaseReadWriteLock | 86 | 86 | 1 | False | 0 | 0 |
| anonymous_0016 | 79 | 79 | 1 | False | 137 | 0 |
| ExAllocatePoolWithTag | 439 | 439 | 1 | False | 23296 | 91 |
| ExFreePool | 349 | 349 | 2 | False | 3339 | 14 |
| ExQueryPoolBlockSize | 31 | 31 | 1 | False | 48 | 0 |
| ExAllocatePool | 17 | 17 | 1 | False | 0 | 0 |
| NtClearEvent | 49 | 49 | 1 | False | 0 | 0 |
| NtCreateEvent | 107 | 107 | 1 | False | 0 | 0 |
| NtPulseEvent | 67 | 67 | 1 | False | 0 | 0 |
| NtQueryEvent | 60 | 60 | 1 | False | 0 | 0 |
| NtSetEvent | 67 | 67 | 1 | False | 0 | 0 |
| ExInitializeReadWriteLock | 55 | 55 | 1 | False | 0 | 0 |
| ExInterlockedAddLargeInteger | 49 | 49 | 1 | False | 0 | 0 |
| NtCreateMutant | 58 | 58 | 1 | False | 0 | 25 |
| NtReleaseMutant | 88 | 88 | 1 | False | 0 | 8 |
| NtQueryMutant | 80 | 80 | 1 | False | 0 | 0 |
| anonymous_0031 | 42 | 42 | 1 | False | 146 | 0 |
| anonymous_0032 | 83 | 83 | 1 | False | 387 | 0 |
| anonymous_0033 | 97 | 97 | 1 | False | 56 | 5 |
| anonymous_0034 | 105 | 105 | 1 | False | 0 | 0 |
| anonymous_0035 | 35 | 35 | 1 | False | 132 | 0 |
| ExQueryNonVolatileSetting | 397 | 397 | 1 | False | 149 | 8 |
| ExSaveNonVolatileSetting | 471 | 471 | 1 | False | 0 | 0 |
| ExReadWriteRefurbInfo | 262 | 262 | 1 | False | 0 | 0 |
| ExRaiseException | 152 | 152 | 1 | False | 0 | 0 |
| ExRaiseStatus | 178 | 178 | 1 | False | 0 | 0 |
| NtCreateSemaphore | 85 | 85 | 1 | False | 0 | 0 |
| NtQuerySemaphore | 60 | 60 | 1 | False | 0 | 0 |
| NtReleaseSemaphore | 102 | 102 | 1 | False | 0 | 0 |
| NtCreateTimer | 105 | 105 | 1 | False | 0 | 0 |
| NtCancelTimer | 156 | 156 | 1 | False | 0 | 0 |
| NtQueryTimer | 100 | 100 | 1 | False | 0 | 0 |
| anonymous_0047 | 171 | 171 | 1 | False | 4 | 4 |
| NtSetTimerEx | 366 | 366 | 2 | False | 0 | 0 |
| NtSetSystemTime | 125 | 125 | 1 | False | 0 | 0 |
| HalRequestSoftwareInterrupt | 50 | 50 | 1 | False | 2664 | 21 |
| HalClearSoftwareInterrupt | 16 | 16 | 1 | False | 5 | 0 |
| anonymous_0052 | 650 | 186 | 1 | False | 5405 | 140 |
| KfRaiseIrql | 14 | 14 | 1 | False | 608 | 1 |
| KeRaiseIrqlToDpcLevel | 15 | 15 | 1 | False | 2195 | 41 |
| KeRaiseIrqlToSynchLevel | 15 | 15 | 1 | False | 12 | 0 |
| KfLowerIrql | 83 | 82 | 1 | False | 8604 | 131 |
| anonymous_0057 | 129 | 126 | 1 | False | 1329 | 12 |
| anonymous_0058 | 99 | 99 | 1 | False | 228 | 5 |
| KeGetCurrentIrql | 8 | 8 | 1 | False | 0 | 1 |
| anonymous_0060 | 3 | 3 | 1 | False | 8 | 0 |
| anonymous_0061 | 3 | 3 | 1 | False | 2 | 0 |
| anonymous_0062 | 3 | 3 | 1 | False | 24 | 0 |
| anonymous_0063 | 48 | 48 | 1 | False | 22 | 0 |
| anonymous_0064 | 57 | 57 | 1 | False | 798 | 0 |
| HalReadSMBusValue | 154 | 154 | 1 | False | 932 | 0 |
| anonymous_0066 | 68 | 68 | 1 | False | 693 | 0 |
| HalWriteSMBusValue | 133 | 133 | 1 | False | 594 | 0 |
| anonymous_0068 | 107 | 107 | 1 | False | 0 | 0 |
| anonymous_0069 | 26664 | 157 | 2 | False | 933 | 0 |
| anonymous_0070 | 162 | 162 | 1 | False | 2088 | 0 |
| anonymous_0071 | 189 | 189 | 1 | False | 9 | 0 |
| HalReadSMCTrayState | 132 | 132 | 1 | False | 13 | 0 |
| anonymous_0073 | 31 | 31 | 1 | False | 0 | 0 |
| HalIsResetOrShutdownPending | 11 | 11 | 1 | False | 16 | 0 |
| HalInitiateShutdown | 26664 | 113 | 2 | False | 0 | 0 |
| HalWriteSMCScratchRegister | 24 | 24 | 1 | False | 2 | 0 |
| HalEnableSecureTrayEject | 34 | 34 | 1 | False | 0 | 0 |
| anonymous_0078 | 2952 | 191 | 1 | False | 26423 | 810 |
| anonymous_0079 | 3025 | 179 | 1 | False | 7660 | 140 |
| HalDisableSystemInterrupt | 43 | 43 | 1 | False | 21 | 0 |
| HalEnableSystemInterrupt | 96 | 96 | 2 | False | 74 | 0 |
| HalGetInterruptVector | 34 | 34 | 1 | False | 16 | 0 |
| anonymous_0083 | 47 | 47 | 1 | False | 6 | 0 |
| anonymous_0084 | 39 | 39 | 1 | False | 1542 | 3 |
| anonymous_0085 | 49 | 49 | 1 | False | 9 | 0 |
| anonymous_0086 | 39 | 39 | 1 | False | 1560 | 0 |
| HalReadWritePCISpace | 117 | 117 | 1 | False | 2233 | 7 |
| anonymous_0088 | 2 | 2 | 1 | False | 0 | 0 |
| HalRegisterShutdownNotification | 135 | 135 | 1 | False | 46 | 0 |
| anonymous_0090 | 31 | 31 | 1 | False | 0 | 0 |
| HalReturnToFirmware | 123 | 123 | 1 | False | 0 | 0 |
| KeQueryPerformanceCounter | 59 | 59 | 1 | False | 0 | 0 |
| KeQueryPerformanceFrequency | 8 | 8 | 1 | False | 0 | 0 |
| KeStallExecutionProcessor | 56 | 42 | 1 | False | 358315 | 0 |
| READ_PORT_BUFFER_UCHAR | 21 | 21 | 1 | False | 0 | 0 |
| READ_PORT_BUFFER_USHORT | 22 | 22 | 1 | False | 0 | 0 |
| READ_PORT_BUFFER_ULONG | 21 | 21 | 1 | False | 6 | 0 |
| WRITE_PORT_BUFFER_UCHAR | 21 | 21 | 1 | False | 0 | 0 |
| WRITE_PORT_BUFFER_USHORT | 22 | 22 | 1 | False | 2 | 0 |
| WRITE_PORT_BUFFER_ULONG | 21 | 21 | 1 | False | 32 | 0 |
| anonymous_0101 | 278 | 277 | 1 | False | 42 | 0 |
| anonymous_0102 | 276 | 275 | 1 | False | 0 | 0 |
| anonymous_0103 | 20 | 20 | 1 | False | 1122 | 0 |
| anonymous_0104 | 43 | 43 | 1 | False | 6 | 0 |
| anonymous_0105 | 20 | 20 | 1 | False | 0 | 0 |
| anonymous_0106 | 38 | 38 | 1 | False | 0 | 0 |
| anonymous_0107 | 9 | 9 | 1 | False | 4 | 0 |
| anonymous_0108 | 8 | 8 | 1 | False | 8 | 0 |
| anonymous_0109 | 75 | 75 | 1 | False | 11 | 0 |
| anonymous_0110 | 376 | 376 | 1 | False | 38 | 1 |
| IoAllocateIrp | 114 | 114 | 1 | False | 80 | 0 |
| IofCallDriver | 51 | 51 | 1 | False | 78 | 0 |
| anonymous_0113 | 107 | 107 | 1 | False | 7 | 7 |
| IoCheckShareAccess | 301 | 301 | 1 | False | 0 | 0 |
| IoCreateDevice | 368 | 368 | 1 | False | 59 | 0 |
| IoCreateFile | 410 | 410 | 1 | False | 10 | 0 |
| IoCreateSymbolicLink | 61 | 61 | 1 | False | 4 | 4 |
| IoDeleteDevice | 60 | 60 | 1 | False | 0 | 0 |
| IoDeleteSymbolicLink | 72 | 72 | 1 | False | 0 | 0 |
| IoDismountVolume | 81 | 81 | 1 | False | 0 | 0 |
| IoDismountVolumeByName | 56 | 56 | 1 | False | 0 | 0 |
| IoFreeIrp | 40 | 40 | 1 | False | 48 | 0 |
| IoInitializeIrp | 83 | 83 | 1 | False | 0 | 0 |
| anonymous_0124 | 39 | 39 | 2 | False | 15 | 0 |
| IoMarkIrpMustComplete | 28 | 28 | 1 | False | 2 | 0 |
| IoQueryFileInformation | 29 | 29 | 1 | False | 0 | 0 |
| IoQueryVolumeInformation | 29 | 29 | 1 | False | 0 | 0 |
| IoQueueThreadIrp | 51 | 51 | 1 | False | 0 | 0 |
| IoRemoveShareAccess | 73 | 73 | 1 | False | 0 | 0 |
| IoSetShareAccess | 206 | 206 | 1 | False | 2 | 0 |
| anonymous_0131 | 47 | 47 | 1 | False | 0 | 0 |
| anonymous_0132 | 51 | 51 | 1 | False | 0 | 0 |
| anonymous_0133 | 42 | 42 | 1 | False | 0 | 0 |
| IoStartNextPacket | 43 | 43 | 1 | False | 0 | 0 |
| IoStartNextPacketByKey | 52 | 52 | 1 | False | 0 | 0 |
| IoStartPacket | 104 | 104 | 1 | False | 0 | 0 |
| IoBuildAsynchronousFsdRequest | 113 | 113 | 1 | False | 0 | 0 |
| IoBuildDeviceIoControlRequest | 168 | 168 | 1 | False | 34 | 0 |
| IoBuildSynchronousFsdRequest | 88 | 88 | 1 | False | 0 | 0 |
| IofCompleteRequest | 489 | 489 | 1 | False | 337 | 0 |
| IoInvalidDeviceRequest | 26 | 26 | 1 | False | 2 | 0 |
| IoSynchronousDeviceIoControlRequest | 126 | 126 | 1 | False | 38 | 0 |
| IoSynchronousFsdRequest | 108 | 108 | 1 | False | 0 | 0 |
| NtCreateIoCompletion | 72 | 72 | 1 | False | 0 | 0 |
| NtQueryIoCompletion | 52 | 52 | 1 | False | 0 | 0 |
| NtRemoveIoCompletion | 167 | 167 | 1 | False | 0 | 0 |
| IoSetIoCompletion | 72 | 72 | 1 | False | 0 | 0 |
| NtSetIoCompletion | 64 | 64 | 1 | False | 0 | 0 |
| NtCreateFile | 41 | 41 | 1 | False | 0 | 0 |
| NtOpenFile | 37 | 37 | 1 | False | 2 | 0 |
| NtDeleteFile | 110 | 110 | 1 | False | 0 | 0 |
| NtQueryFullAttributesFile | 109 | 109 | 1 | False | 0 | 0 |
| NtUserIoApcDispatcher | 46 | 46 | 1 | False | 0 | 0 |
| NtFlushBuffersFile | 224 | 224 | 1 | False | 0 | 0 |
| NtDeviceIoControlFile | 44 | 44 | 1 | False | 2 | 0 |
| NtFsControlFile | 44 | 44 | 1 | False | 0 | 0 |
| NtQueryDirectoryFile | 281 | 281 | 1 | False | 0 | 0 |
| anonymous_0158 | 46 | 46 | 1 | False | 0 | 0 |
| NtQueryInformationFile | 574 | 574 | 1 | False | 0 | 0 |
| NtSetInformationFile | 951 | 951 | 2 | False | 0 | 0 |
| NtQueryVolumeInformationFile | 335 | 335 | 1 | False | 17 | 0 |
| NtReadFile | 460 | 460 | 1 | False | 90 | 0 |
| NtReadFileScatter | 501 | 501 | 1 | False | 0 | 0 |
| NtWriteFile | 482 | 482 | 1 | False | 0 | 0 |
| NtWriteFileGather | 523 | 523 | 1 | False | 0 | 0 |
| anonymous_0166 | 47 | 47 | 1 | False | 0 | 0 |
| anonymous_0167 | 47 | 47 | 1 | False | 8 | 0 |
| anonymous_0168 | 46 | 46 | 1 | False | 0 | 0 |
| anonymous_0169 | 62 | 62 | 1 | False | 0 | 0 |
| anonymous_0170 | 51 | 51 | 1 | False | 0 | 0 |
| anonymous_0171 | 48 | 48 | 1 | False | 5 | 0 |
| anonymous_0172 | 171 | 171 | 1 | False | 0 | 0 |
| anonymous_0173 | 51 | 51 | 1 | False | 0 | 0 |
| anonymous_0174 | 469 | 469 | 2 | False | 161 | 0 |
| anonymous_0175 | 104 | 104 | 1 | False | 0 | 0 |
| anonymous_0176 | 318 | 318 | 1 | False | 0 | 0 |
| anonymous_0177 | 164 | 164 | 1 | False | 81 | 0 |
| anonymous_0178 | 324 | 324 | 1 | False | 15 | 0 |
| anonymous_0179 | 122 | 122 | 1 | False | 9 | 0 |
| anonymous_0180 | 1054 | 1054 | 1 | False | 44 | 0 |
| anonymous_0181 | 257 | 257 | 1 | False | 14 | 0 |
| anonymous_0182 | 278 | 278 | 1 | False | 15 | 0 |
| anonymous_0183 | 22 | 22 | 1 | False | 18 | 0 |
| anonymous_0184 | 20 | 20 | 1 | False | 16 | 0 |
| anonymous_0185 | 53 | 53 | 1 | False | 7 | 0 |
| KiUnlockDispatcherDatabase | 148 | 148 | 1 | False | 2518 | 22 |
| anonymous_0187 | 238 | 237 | 1 | False | 230 | 13 |
| anonymous_0188 | 131 | 131 | 1 | False | 4909 | 49 |
| anonymous_0189 | 119 | 119 | 1 | False | 406 | 7 |
| anonymous_0190 | 7 | 7 | 1 | False | 4 | 0 |
| anonymous_0191 | 11 | 11 | 1 | False | 158 | 0 |
| anonymous_0192 | 249 | 249 | 1 | False | 21 | 7 |
| KeAlertThread | 81 | 81 | 1 | False | 0 | 0 |
| KeAlertResumeThread | 103 | 103 | 1 | False | 0 | 0 |
| KeBoostPriorityThread | 73 | 73 | 2 | False | 0 | 0 |
| anonymous_0196 | 30 | 30 | 1 | False | 3 | 3 |
| anonymous_0197 | 30 | 30 | 1 | False | 6 | 3 |
| anonymous_0198 | 58 | 58 | 1 | False | 4 | 4 |
| KeQueryBasePriorityThread | 49 | 49 | 1 | False | 0 | 0 |
| anonymous_0200 | 28 | 28 | 1 | False | 8 | 4 |
| KeResumeThread | 63 | 63 | 1 | False | 0 | 0 |
| KeSetBasePriorityThread | 206 | 206 | 1 | False | 0 | 0 |
| KeSetDisableBoostThread | 34 | 34 | 1 | False | 0 | 0 |
| KeSetPriorityThread | 57 | 57 | 1 | False | 8 | 4 |
| KeSuspendThread | 91 | 91 | 1 | False | 0 | 0 |
| anonymous_0206 | 154 | 154 | 1 | False | 7 | 6 |
| KeTestAlertThread | 66 | 66 | 1 | False | 0 | 0 |
| anonymous_0208 | 85 | 85 | 1 | False | 5 | 5 |
| anonymous_0209 | 42 | 42 | 1 | False | 0 | 0 |
| KeBugCheckEx | 110 | 110 | 1 | False | 0 | 0 |
| KeBugCheck | 16 | 16 | 1 | False | 0 | 0 |
| KeInitializeTimerEx | 45 | 45 | 1 | False | 5 | 1 |
| KeCancelTimer | 47 | 47 | 1 | False | 4 | 0 |
| KeSetTimerEx | 186 | 186 | 1 | False | 6 | 0 |
| KeSetTimer | 26 | 26 | 1 | False | 0 | 0 |
| KeInitializeInterrupt | 109 | 109 | 1 | False | 12 | 0 |
| KeConnectInterrupt | 128 | 128 | 1 | False | 24 | 0 |
| KeDisconnectInterrupt | 104 | 104 | 1 | False | 15 | 0 |
| anonymous_0219 | 91 | 91 | 1 | False | 0 | 0 |
| anonymous_0220 | 106 | 106 | 1 | False | 2283 | 4 |
| KeDelayExecutionThread | 465 | 465 | 1 | False | 0 | 0 |
| KeWaitForMultipleObjects | 769 | 769 | 1 | False | 0 | 0 |
| KeWaitForSingleObject | 620 | 620 | 1 | False | 6364 | 14 |
| KeQueryInterruptTime | 24 | 24 | 1 | False | 0 | 0 |
| KeQuerySystemTime | 35 | 35 | 1 | False | 15 | 9 |
| anonymous_0226 | 352 | 352 | 2 | False | 74 | 0 |
| KeEnterCriticalRegion | 9 | 9 | 1 | False | 0 | 0 |
| KeLeaveCriticalRegion | 35 | 35 | 1 | False | 0 | 0 |
| KeGetCurrentThread | 6 | 6 | 1 | False | 0 | 2 |
| KeIsExecutingDpc | 6 | 6 | 1 | False | 0 | 0 |
| KeInitializeApc | 68 | 68 | 1 | False | 21 | 3 |
| anonymous_0232 | 67 | 67 | 1 | False | 11 | 10 |
| KeInsertQueueApc | 63 | 63 | 1 | False | 30 | 0 |
| anonymous_0234 | 91 | 91 | 1 | False | 0 | 0 |
| KeInitializeDeviceQueue | 28 | 28 | 1 | False | 4 | 0 |
| KeInsertDeviceQueue | 46 | 46 | 1 | False | 30 | 0 |
| KeInsertByKeyDeviceQueue | 72 | 72 | 1 | False | 0 | 0 |
| KeRemoveDeviceQueue | 37 | 37 | 1 | False | 45 | 0 |
| KeRemoveByKeyDeviceQueue | 79 | 79 | 1 | False | 0 | 0 |
| KeRemoveEntryDeviceQueue | 47 | 47 | 1 | False | 0 | 0 |
| KeInitializeDpc | 30 | 30 | 1 | False | 7 | 0 |
| KeRemoveQueueDpc | 33 | 33 | 1 | False | 6 | 0 |
| KeInsertQueueDpc | 120 | 120 | 1 | False | 3579 | 7 |
| KeInitializeEvent | 33 | 33 | 1 | False | 0 | 0 |
| KeResetEvent | 30 | 30 | 1 | False | 0 | 0 |
| KeSetEventBoostPriority | 72 | 72 | 1 | False | 0 | 0 |
| KePulseEvent | 86 | 86 | 1 | False | 0 | 0 |
| KeSetEvent | 119 | 119 | 1 | False | 4395 | 0 |
| KeInitializeMutant | 93 | 93 | 1 | False | 0 | 10 |
| KeReleaseMutant | 165 | 165 | 1 | False | 0 | 9 |
| KeInitializeQueue | 66 | 66 | 1 | False | 0 | 0 |
| KeRundownQueue | 73 | 73 | 1 | False | 0 | 0 |
| anonymous_0253 | 61 | 61 | 1 | False | 0 | 0 |
| KeRemoveQueue | 457 | 457 | 1 | False | 0 | 0 |
| anonymous_0255 | 162 | 162 | 1 | False | 0 | 0 |
| KeInsertQueue | 40 | 40 | 1 | False | 0 | 0 |
| KeInsertHeadQueue | 40 | 40 | 1 | False | 0 | 0 |
| KeInitializeSemaphore | 36 | 36 | 1 | False | 3 | 1 |
| KeReleaseSemaphore | 117 | 117 | 1 | False | 0 | 0 |
| KeSaveFloatingPointState | 336 | 336 | 1 | False | 0 | 0 |
| KeRestoreFloatingPointState | 270 | 270 | 1 | False | 0 | 0 |
| anonymous_0262 | 34 | 34 | 1 | False | 2 | 0 |
| KeSetPriorityProcess | 250 | 250 | 1 | False | 0 | 0 |
| KeSynchronizeExecution | 45 | 45 | 1 | False | 8 | 0 |
| NtYieldExecution | 166 | 166 | 1 | False | 0 | 0 |
| anonymous_0266 | 202 | 202 | 2 | False | 114121 | 0 |
| anonymous_0267 | 38 | 38 | 1 | False | 517 | 1 |
| anonymous_0268 | 60 | 60 | 1 | False | 2063 | 4 |
| anonymous_0269 | 8 | 8 | 1 | False | 0 | 0 |
| anonymous_0270 | 13 | 13 | 1 | False | 0 | 0 |
| anonymous_0271 | 17 | 17 | 1 | False | 0 | 0 |
| anonymous_0272 | 204 | 204 | 1 | False | 54 | 0 |
| anonymous_0273 | 238 | 238 | 1 | False | 66 | 0 |
| anonymous_0274 | 146 | 146 | 1 | False | 0 | 0 |
| anonymous_0275 | 136 | 136 | 1 | False | 1400 | 30 |
| anonymous_0276 | 187 | 187 | 1 | False | 244 | 6 |
| anonymous_0277 | 190 | 190 | 1 | False | 62 | 6 |
| anonymous_0278 | 187 | 187 | 1 | False | 176 | 0 |
| anonymous_0279 | 125 | 125 | 2 | False | 0 | 0 |
| anonymous_0280 | 218 | 218 | 1 | False | 151 | 0 |
| anonymous_0281 | 272 | 272 | 1 | False | 81 | 0 |
| anonymous_0282 | 126 | 126 | 1 | False | 1757 | 54 |
| anonymous_0283 | 175 | 175 | 1 | False | 63 | 0 |
| anonymous_0284 | 133 | 133 | 1 | False | 9 | 6 |
| anonymous_0285 | 256 | 256 | 1 | False | 35 | 0 |
| anonymous_0286 | 142 | 142 | 1 | False | 25 | 0 |
| anonymous_0287 | 125 | 125 | 1 | False | 0 | 0 |
| anonymous_0288 | 80 | 80 | 1 | False | 1 | 0 |
| anonymous_0289 | 51 | 51 | 1 | False | 66 | 0 |
| anonymous_0290 | 292 | 292 | 1 | False | 16 | 0 |
| anonymous_0291 | 136 | 136 | 1 | False | 5 | 0 |
| anonymous_0292 | 71 | 71 | 1 | False | 66 | 0 |
| anonymous_0293 | 91 | 91 | 1 | False | 50 | 0 |
| anonymous_0294 | 244 | 244 | 1 | False | 26 | 0 |
| FscGetCacheSize | 6 | 6 | 1 | False | 0 | 0 |
| anonymous_0296 | 88 | 88 | 1 | False | 142 | 0 |
| anonymous_0297 | 51 | 51 | 1 | False | 20 | 0 |
| anonymous_0298 | 110 | 110 | 1 | False | 35 | 0 |
| anonymous_0299 | 141 | 141 | 2 | False | 0 | 0 |
| anonymous_0300 | 16 | 16 | 1 | False | 0 | 0 |
| FscInvalidateIdleBlocks | 121 | 121 | 1 | False | 0 | 0 |
| anonymous_0302 | 411 | 411 | 1 | False | 0 | 0 |
| FscSetCacheSize | 102 | 102 | 1 | False | 9 | 0 |
| anonymous_0304 | 97 | 97 | 1 | False | 40 | 0 |
| anonymous_0305 | 57 | 57 | 1 | False | 0 | 0 |
| anonymous_0306 | 104 | 104 | 1 | False | 77 | 0 |
| anonymous_0307 | 114 | 114 | 1 | False | 0 | 0 |
| anonymous_0308 | 538 | 538 | 1 | False | 203 | 0 |
| anonymous_0309 | 257 | 257 | 1 | False | 24 | 0 |
| anonymous_0310 | 356 | 356 | 1 | False | 75 | 0 |
| MmGetPhysicalAddress | 78 | 78 | 1 | False | 7960 | 80 |
| MmAllocateContiguousMemoryEx | 450 | 450 | 1 | False | 600429 | 0 |
| MmQueryAllocationSize | 61 | 61 | 1 | False | 3365 | 0 |
| MmPersistContiguousMemory | 96 | 96 | 1 | False | 0 | 0 |
| MmMapIoSpace | 201 | 201 | 1 | False | 12 | 0 |
| MmUnmapIoSpace | 83 | 83 | 1 | False | 4 | 0 |
| MmLockUnlockBufferPages | 143 | 143 | 2 | False | 288 | 0 |
| MmLockUnlockPhysicalPage | 62 | 62 | 1 | False | 0 | 0 |
| anonymous_0319 | 258 | 258 | 1 | False | 0 | 0 |
| anonymous_0320 | 171 | 171 | 1 | False | 0 | 0 |
| MmClaimGpuInstanceMemory | 188 | 188 | 1 | False | 3 | 0 |
| MmAllocateContiguousMemory | 20 | 20 | 1 | False | 0 | 0 |
| MmFreeContiguousMemory | 99 | 99 | 1 | False | 28518 | 0 |
| MmIsAddressValid | 80 | 80 | 1 | False | 0 | 80 |
| anonymous_0325 | 134 | 134 | 1 | False | 94 | 11 |
| anonymous_0326 | 68 | 68 | 1 | False | 1031 | 6 |
| anonymous_0327 | 56 | 56 | 1 | False | 8 | 0 |
| MmQueryAddressProtect | 97 | 97 | 1 | False | 0 | 0 |
| MmQueryStatistics | 118 | 118 | 1 | False | 0 | 10 |
| anonymous_0330 | 228 | 228 | 1 | False | 673 | 45 |
| anonymous_0331 | 186 | 186 | 1 | False | 374 | 21 |
| MmSetAddressProtect | 131 | 131 | 1 | False | 0 | 0 |
| MmAllocateSystemMemory | 30 | 30 | 1 | False | 0 | 0 |
| MmFreeSystemMemory | 21 | 21 | 1 | False | 0 | 0 |
| anonymous_0335 | 28 | 28 | 1 | False | 64 | 0 |
| anonymous_0336 | 19 | 19 | 1 | False | 54 | 0 |
| MmCreateKernelStack | 42 | 42 | 1 | False | 9 | 3 |
| MmDeleteKernelStack | 32 | 32 | 1 | False | 2 | 2 |
| anonymous_0339 | 232 | 232 | 1 | False | 91 | 0 |
| anonymous_0340 | 131 | 131 | 1 | False | 229 | 0 |
| anonymous_0341 | 199 | 199 | 1 | False | 4 | 0 |
| anonymous_0342 | 105 | 105 | 1 | False | 0 | 0 |
| NtQueryVirtualMemory | 516 | 516 | 1 | False | 0 | 0 |
| NtProtectVirtualMemory | 387 | 387 | 1 | False | 176 | 0 |
| NtAllocateVirtualMemory | 1076 | 1047 | 2 | False | 390 | 197 |
| NtFreeVirtualMemory | 684 | 684 | 1 | False | 0 | 0 |
| anonymous_0347 | 225 | 225 | 1 | False | 505 | 11 |
| anonymous_0348 | 340 | 340 | 1 | False | 429 | 19 |
| anonymous_0349 | 129 | 129 | 1 | False | 103107 | 12 |
| anonymous_0350 | 33 | 33 | 1 | False | 32398 | 0 |
| anonymous_0351 | 116 | 116 | 1 | False | 46233 | 0 |
| anonymous_0352 | 114 | 114 | 1 | False | 625 | 160 |
| anonymous_0353 | 49 | 49 | 1 | False | 205 | 32 |
| anonymous_0354 | 26 | 26 | 1 | False | 75 | 3 |
| anonymous_0355 | 81 | 81 | 1 | False | 0 | 0 |
| anonymous_0356 | 127 | 127 | 1 | False | 115 | 80 |
| anonymous_0357 | 355 | 355 | 1 | False | 0 | 0 |
| anonymous_0358 | 26 | 26 | 1 | False | 3 | 0 |
| anonymous_0359 | 56 | 56 | 1 | False | 0 | 0 |
| anonymous_0360 | 415 | 415 | 1 | False | 0 | 0 |
| anonymous_0361 | 42 | 42 | 1 | False | 0 | 4 |
| anonymous_0362 | 38 | 38 | 1 | False | 0 | 0 |
| anonymous_0363 | 92 | 92 | 1 | False | 3 | 5 |
| anonymous_0364 | 384 | 384 | 2 | False | 0 | 0 |
| anonymous_0365 | 59 | 59 | 1 | False | 0 | 0 |
| anonymous_0366 | 38 | 38 | 1 | False | 38 | 8 |
| anonymous_0367 | 234 | 234 | 1 | False | 0 | 8 |
| anonymous_0368 | 271 | 271 | 1 | False | 0 | 0 |
| anonymous_0369 | 48 | 48 | 1 | False | 4 | 4 |
| anonymous_0370 | 59 | 59 | 1 | False | 0 | 0 |
| anonymous_0371 | 42 | 42 | 1 | False | 0 | 0 |
| anonymous_0372 | 125 | 125 | 1 | False | 0 | 4 |
| ObReferenceObjectByName | 29 | 29 | 1 | False | 0 | 0 |
| ObfReferenceObject | 28 | 28 | 1 | False | 6 | 2 |
| ObReferenceObjectByPointer | 45 | 45 | 1 | False | 7 | 3 |
| ObfDereferenceObject | 67 | 67 | 1 | False | 81 | 31 |
| ObOpenObjectByPointer | 80 | 80 | 1 | False | 16 | 8 |
| ObReferenceObjectByHandle | 119 | 119 | 1 | False | 73 | 13 |
| ObOpenObjectByName | 97 | 97 | 1 | False | 7 | 3 |
| anonymous_0380 | 154 | 154 | 1 | False | 0 | 0 |
| NtClose | 136 | 136 | 1 | False | 137 | 30 |
| NtDuplicateObject | 77 | 77 | 1 | False | 0 | 0 |
| ObMakeTemporaryObject | 56 | 56 | 1 | False | 0 | 0 |
| anonymous_0384 | 47 | 47 | 1 | False | 0 | 0 |
| NtCreateDirectoryObject | 58 | 58 | 1 | False | 20 | 0 |
| NtOpenDirectoryObject | 23 | 23 | 1 | False | 0 | 0 |
| NtQueryDirectoryObject | 239 | 239 | 1 | False | 0 | 0 |
| anonymous_0388 | 58 | 58 | 1 | False | 302 | 58 |
| anonymous_0389 | 164 | 164 | 1 | False | 102 | 59 |
| anonymous_0390 | 502 | 502 | 1 | False | 33 | 23 |
| anonymous_0391 | 305 | 305 | 1 | False | 20 | 20 |
| anonymous_0392 | 146 | 146 | 1 | False | 9 | 9 |
| NtOpenSymbolicLinkObject | 23 | 23 | 1 | False | 0 | 2 |
| NtQuerySymbolicLinkObject | 119 | 119 | 1 | False | 0 | 0 |
| NtSignalAndWaitForSingleObjectEx | 277 | 219 | 1 | False | 0 | 0 |
| NtWaitForSingleObjectEx | 117 | 97 | 1 | False | 9 | 9 |
| NtWaitForMultipleObjectsEx | 371 | 345 | 2 | False | 0 | 0 |
| NtWaitForSingleObject | 22 | 22 | 1 | False | 0 | 2 |
| ObCreateObject | 270 | 270 | 1 | False | 109 | 39 |
| ObInsertObject | 496 | 496 | 1 | False | 193 | 86 |
| anonymous_0401 | 210 | 210 | 1 | False | 70 | 0 |
| anonymous_0402 | 81 | 81 | 1 | False | 30 | 16 |
| anonymous_0403 | 75 | 75 | 1 | False | 84 | 14 |
| anonymous_0404 | 50 | 50 | 1 | False | 0 | 0 |
| anonymous_0405 | 79 | 79 | 1 | False | 65 | 15 |
| anonymous_0406 | 78 | 78 | 1 | False | 24 | 0 |
| anonymous_0407 | 118 | 118 | 1 | False | 9 | 0 |
| anonymous_0408 | 117 | 117 | 1 | False | 461 | 101 |
| NtQueueApcThread | 122 | 122 | 1 | False | 0 | 0 |
| NtResumeThread | 59 | 59 | 1 | False | 0 | 0 |
| NtSuspendThread | 165 | 119 | 1 | False | 0 | 0 |
| anonymous_0412 | 42 | 36 | 1 | False | 2 | 0 |
| PsCreateSystemThreadEx | 416 | 416 | 1 | False | 44 | 22 |
| PsSetCreateThreadNotifyRoutine | 47 | 47 | 1 | False | 0 | 0 |
| PsCreateSystemThread | 42 | 42 | 1 | False | 2 | 0 |
| PsQueryStatistics | 45 | 45 | 1 | False | 0 | 0 |
| anonymous_0417 | 68 | 68 | 1 | False | 5 | 5 |
| PsTerminateSystemThread | 282 | 282 | 1 | False | 20 | 20 |
| anonymous_0419 | 61 | 61 | 1 | False | 5 | 0 |
| RtlUshortByteSwap | 5 | 5 | 1 | False | 41 | 0 |
| RtlUlongByteSwap | 5 | 5 | 1 | False | 12 | 0 |
| DbgBreakPoint | 1 | 1 | 1 | False | 0 | 0 |
| DbgBreakPointWithStatus | 5 | 5 | 1 | False | 0 | 0 |
| DbgPrint | 90 | 90 | 1 | False | 0 | 0 |
| DbgPrompt | 63 | 63 | 1 | False | 0 | 0 |
| RtlAnsiStringToUnicodeString | 158 | 158 | 1 | False | 0 | 0 |
| RtlUnicodeStringToAnsiString | 179 | 179 | 1 | False | 0 | 0 |
| RtlUpcaseUnicodeString | 197 | 197 | 1 | False | 0 | 0 |
| RtlDowncaseUnicodeString | 200 | 200 | 2 | False | 0 | 0 |
| RtlUpcaseUnicodeChar | 75 | 75 | 1 | False | 0 | 0 |
| RtlDowncaseUnicodeChar | 78 | 78 | 1 | False | 0 | 0 |
| RtlFreeAnsiString,RtlFreeUnicodeString | 26 | 26 | 1 | False | 0 | 0 |
| RtlCompareUnicodeString | 334 | 334 | 1 | False | 0 | 0 |
| RtlEqualUnicodeString | 260 | 260 | 1 | False | 0 | 0 |
| RtlCopyUnicodeString | 94 | 94 | 1 | False | 0 | 0 |
| RtlAppendUnicodeToString | 113 | 113 | 1 | False | 0 | 0 |
| RtlAppendUnicodeStringToString | 102 | 102 | 1 | False | 0 | 0 |
| RtlCreateUnicodeString | 74 | 74 | 1 | False | 0 | 0 |
| RtlCopyString | 66 | 66 | 1 | False | 0 | 0 |
| RtlUpperChar | 92 | 92 | 1 | False | 0 | 0 |
| RtlLowerChar | 95 | 95 | 1 | False | 0 | 0 |
| RtlCompareString | 140 | 140 | 1 | False | 27 | 0 |
| RtlEqualString | 115 | 115 | 1 | False | 118 | 56 |
| RtlUpperString | 64 | 64 | 1 | False | 0 | 0 |
| RtlAppendStringToString | 76 | 76 | 1 | False | 0 | 0 |
| RtlAssert | 158 | 158 | 1 | False | 0 | 0 |
| RtlRip | 151 | 151 | 1 | False | 0 | 0 |
| anonymous_0448 | 74 | 65 | 1 | False | 0 | 0 |
| anonymous_0449 | 66 | 66 | 1 | False | 0 | 0 |
| anonymous_0450 | 16 | 16 | 1 | False | 0 | 0 |
| RtlCaptureContext | 163 | 96 | 1 | False | 0 | 0 |
| anonymous_0452 | 115 | 115 | 1 | False | 0 | 0 |
| anonymous_0453 | 27 | 27 | 1 | False | 0 | 0 |
| anonymous_0454 | 7 | 7 | 1 | False | 0 | 0 |
| anonymous_0455 | 4 | 4 | 1 | False | 0 | 0 |
| RtlWalkFrameChain | 168 | 161 | 1 | False | 0 | 0 |
| RtlCaptureStackBackTrace | 112 | 112 | 1 | False | 0 | 0 |
| RtlIntegerToChar | 240 | 216 | 1 | False | 0 | 0 |
| RtlCharToInteger | 290 | 266 | 1 | False | 0 | 0 |
| RtlUnicodeStringToInteger | 384 | 360 | 1 | False | 0 | 0 |
| RtlIntegerToUnicodeString | 76 | 76 | 1 | False | 0 | 0 |
| RtlCompareMemory | 71 | 71 | 1 | False | 0 | 0 |
| RtlCompareMemoryUlong | 33 | 33 | 2 | False | 0 | 0 |
| RtlFillMemory | 49 | 49 | 1 | False | 0 | 0 |
| RtlFillMemoryUlong | 22 | 22 | 1 | False | 62 | 2 |
| RtlZeroMemory | 36 | 36 | 1 | False | 0 | 0 |
| RtlMoveMemory | 67 | 67 | 1 | False | 0 | 0 |
| RtlEnterCriticalSectionAndRegion | 101 | 81 | 1 | False | 101 | 5 |
| RtlEnterCriticalSection | 69 | 65 | 1 | False | 95 | 2 |
| RtlLeaveCriticalSectionAndRegion | 86 | 74 | 1 | False | 95 | 10 |
| RtlLeaveCriticalSection | 54 | 41 | 1 | False | 66 | 3 |
| RtlTryEnterCriticalSection | 72 | 72 | 1 | False | 0 | 0 |
| RtlExtendedLargeIntegerDivide | 90 | 89 | 1 | False | 0 | 0 |
| RtlExtendedMagicDivide | 142 | 142 | 1 | False | 9 | 0 |
| RtlExtendedIntegerMultiply | 86 | 86 | 1 | False | 4 | 0 |
| RtlGetCallersAddress | 133 | 133 | 1 | False | 0 | 0 |
| RtlInitAnsiString | 43 | 43 | 1 | False | 0 | 9 |
| RtlInitUnicodeString | 47 | 47 | 1 | False | 0 | 0 |
| RtlInitializeCriticalSection | 37 | 37 | 1 | False | 0 | 1 |
| RtlMapGenericMask | 80 | 80 | 1 | False | 5 | 0 |
| RtlMultiByteToUnicodeN | 61 | 61 | 1 | False | 0 | 0 |
| RtlMultiByteToUnicodeSize | 17 | 17 | 1 | False | 0 | 0 |
| RtlUnicodeToMultiByteSize | 17 | 17 | 1 | False | 0 | 0 |
| RtlUnicodeToMultiByteN | 68 | 68 | 1 | False | 0 | 0 |
| RtlUpcaseUnicodeToMultiByteN | 180 | 180 | 1 | False | 0 | 0 |
| RtlNtStatusToDosError | 208 | 208 | 1 | False | 0 | 0 |
| RtlRaiseException | 154 | 154 | 1 | False | 0 | 0 |
| RtlRaiseStatus | 40 | 40 | 1 | False | 0 | 0 |
| anonymous_0489 | 112 | 112 | 1 | False | 1 | 0 |
| anonymous_0490 | 56 | 56 | 1 | False | 3 | 0 |
| RtlTimeToTimeFields | 301 | 301 | 1 | False | 26 | 0 |
| RtlTimeFieldsToTime | 399 | 399 | 1 | False | 18 | 0 |
| anonymous_0493 | 247 | 247 | 1 | False | 0 | 0 |
| RtlUnwind | 420 | 420 | 1 | False | 0 | 0 |
| anonymous_0495 | 63 | 63 | 1 | False | 18 | 0 |
| anonymous_0496 | 59 | 59 | 1 | False | 0 | 0 |
| anonymous_0497 | 43 | 43 | 1 | False | 0 | 0 |
| anonymous_0498 | 92 | 92 | 1 | False | 5 | 0 |
| anonymous_0499 | 62 | 62 | 1 | False | 7 | 0 |
| anonymous_0500 | 16 | 16 | 1 | False | 0 | 0 |
| anonymous_0501 | 26 | 26 | 1 | False | 0 | 0 |
| anonymous_0502 | 24 | 24 | 1 | False | 0 | 0 |
| anonymous_0503 | 33 | 33 | 1 | False | 7 | 0 |
| anonymous_0504 | 63 | 63 | 1 | False | 0 | 0 |
| anonymous_0505 | 491 | 256 | 2 | False | 0 | 0 |
| anonymous_0506 | 108 | 108 | 1 | False | 0 | 0 |
| anonymous_0507 | 911 | 451 | 2 | False | 0 | 0 |
| anonymous_0508 | 1195 | 212 | 2 | False | 0 | 0 |
| anonymous_0509 | 70 | 70 | 1 | False | 0 | 0 |
| anonymous_0510 | 52 | 52 | 1 | False | 0 | 0 |
| anonymous_0511 | 132 | 132 | 1 | False | 4 | 0 |
| anonymous_0512 | 136 | 136 | 1 | False | 11 | 0 |
| anonymous_0513 | 62 | 62 | 1 | False | 0 | 0 |
| anonymous_0514 | 204 | 204 | 1 | False | 9 | 0 |
| anonymous_0515 | 39 | 39 | 1 | False | 56 | 0 |
| anonymous_0516 | 43 | 43 | 1 | False | 20 | 0 |
| anonymous_0517 | 35 | 35 | 1 | False | 2 | 0 |
| anonymous_0518 | 175 | 175 | 1 | False | 155 | 0 |
| anonymous_0519 | 155 | 155 | 1 | False | 0 | 0 |
| anonymous_0520 | 23 | 23 | 1 | False | 77 | 0 |
| anonymous_0521 | 9 | 9 | 1 | False | 34 | 0 |
| anonymous_0522 | 103 | 103 | 1 | False | 60 | 0 |
| anonymous_0523 | 105 | 105 | 1 | False | 105 | 0 |
| anonymous_0524 | 25 | 25 | 1 | False | 0 | 0 |
| anonymous_0525 | 26 | 26 | 1 | False | 0 | 0 |
| anonymous_0526 | 20 | 20 | 1 | False | 0 | 0 |
| anonymous_0527 | 132 | 132 | 1 | False | 10 | 0 |
| anonymous_0528 | 19 | 19 | 1 | False | 2 | 0 |
| anonymous_0529 | 239 | 239 | 1 | False | 23 | 0 |
| anonymous_0530 | 73 | 73 | 1 | False | 0 | 0 |
| anonymous_0531 | 97 | 97 | 1 | False | 0 | 0 |
| anonymous_0532 | 150 | 150 | 1 | False | 16 | 0 |
| anonymous_0533 | 200617 | 677 | 3 | False | 46 | 0 |
| anonymous_0534 | 18 | 18 | 1 | False | 3 | 0 |
| anonymous_0535 | 63 | 63 | 1 | False | 0 | 0 |
| anonymous_0536 | 59 | 59 | 2 | False | 65 | 0 |
| anonymous_0537 | 81 | 81 | 1 | False | 112 | 0 |
| anonymous_0538 | 60 | 60 | 1 | False | 5 | 0 |
| anonymous_0539 | 134 | 134 | 1 | False | 192 | 0 |
| anonymous_0540 | 144 | 144 | 1 | False | 85 | 0 |
| anonymous_0541 | 129 | 129 | 1 | False | 0 | 0 |
| anonymous_0542 | 49 | 49 | 1 | False | 0 | 0 |
| anonymous_0543 | 97 | 97 | 1 | False | 0 | 0 |
| anonymous_0544 | 438 | 438 | 1 | False | 33 | 0 |
| anonymous_0545 | 106 | 106 | 1 | False | 11 | 0 |
| anonymous_0546 | 45 | 45 | 1 | False | 3 | 0 |
| anonymous_0547 | 142 | 142 | 1 | False | 0 | 0 |
| anonymous_0548 | 50 | 50 | 1 | False | 2 | 0 |
| anonymous_0549 | 112 | 112 | 1 | False | 5 | 0 |
| anonymous_0550 | 53 | 53 | 1 | False | 2 | 0 |
| anonymous_0551 | 289 | 289 | 1 | False | 0 | 0 |
| anonymous_0552 | 47 | 47 | 1 | False | 0 | 0 |
| anonymous_0553 | 73 | 73 | 1 | False | 0 | 0 |
| anonymous_0554 | 160 | 160 | 1 | False | 0 | 0 |
| anonymous_0555 | 186 | 186 | 1 | False | 0 | 0 |
| anonymous_0556 | 82 | 82 | 1 | False | 0 | 0 |
| anonymous_0557 | 205 | 205 | 1 | False | 13 | 0 |
| anonymous_0558 | 34 | 34 | 1 | False | 3 | 0 |
| anonymous_0559 | 113 | 113 | 1 | False | 10 | 0 |
| anonymous_0560 | 84 | 84 | 1 | False | 40 | 0 |
| anonymous_0561 | 250 | 250 | 1 | False | 150 | 0 |
| anonymous_0562 | 189 | 189 | 1 | False | 82 | 0 |
| anonymous_0563 | 143 | 143 | 1 | False | 6 | 0 |
| anonymous_0564 | 110 | 110 | 1 | False | 0 | 0 |
| anonymous_0565 | 143 | 143 | 1 | False | 0 | 0 |
| anonymous_0566 | 105 | 105 | 2 | False | 0 | 0 |
| anonymous_0567 | 250 | 250 | 1 | False | 0 | 0 |
| anonymous_0568 | 323 | 323 | 1 | False | 4 | 0 |
| anonymous_0569 | 174 | 174 | 1 | False | 49 | 0 |
| anonymous_0570 | 263 | 263 | 1 | False | 107 | 0 |
| anonymous_0571 | 180 | 180 | 1 | False | 6 | 0 |
| anonymous_0572 | 20 | 20 | 1 | False | 0 | 0 |
| anonymous_0573 | 196 | 196 | 1 | False | 0 | 0 |
| anonymous_0574 | 19 | 19 | 1 | False | 0 | 0 |
| anonymous_0575 | 45 | 45 | 1 | False | 0 | 0 |
| anonymous_0576 | 198 | 198 | 1 | False | 0 | 0 |
| anonymous_0577 | 50 | 50 | 1 | False | 0 | 0 |
| anonymous_0578 | 405 | 405 | 1 | False | 0 | 0 |
| anonymous_0579 | 221 | 221 | 1 | False | 0 | 0 |
| anonymous_0580 | 367 | 367 | 1 | False | 0 | 0 |
| anonymous_0581 | 59 | 59 | 1 | False | 0 | 0 |
| anonymous_0582 | 19 | 19 | 1 | False | 0 | 0 |
| anonymous_0583 | 45 | 45 | 1 | False | 0 | 0 |
| anonymous_0584 | 316 | 316 | 1 | False | 0 | 0 |
| anonymous_0585 | 21 | 21 | 1 | False | 20 | 0 |
| anonymous_0586 | 130 | 130 | 1 | False | 0 | 0 |
| anonymous_0587 | 63 | 63 | 1 | False | 0 | 0 |
| anonymous_0588 | 191 | 191 | 1 | False | 12 | 0 |
| anonymous_0589 | 269 | 269 | 1 | False | 12 | 0 |
| anonymous_0590 | 190 | 190 | 1 | False | 16 | 0 |
| anonymous_0591 | 186 | 186 | 1 | False | 9 | 0 |
| anonymous_0592 | 93 | 93 | 1 | False | 2 | 0 |
| anonymous_0593 | 44 | 44 | 1 | False | 7 | 0 |
| anonymous_0594 | 197 | 197 | 1 | False | 8 | 0 |
| anonymous_0595 | 406 | 406 | 1 | False | 66 | 0 |
| anonymous_0596 | 110 | 110 | 1 | False | 8 | 0 |
| anonymous_0597 | 306 | 306 | 1 | False | 14 | 0 |
| anonymous_0598 | 640 | 640 | 1 | False | 32 | 0 |
| anonymous_0599 | 63 | 63 | 1 | False | 0 | 0 |
| anonymous_0600 | 63 | 63 | 1 | False | 0 | 0 |
| anonymous_0601 | 285 | 285 | 1 | False | 0 | 0 |
| anonymous_0602 | 109 | 109 | 1 | False | 0 | 0 |
| anonymous_0603 | 77 | 77 | 1 | False | 0 | 0 |
| anonymous_0604 | 117 | 117 | 1 | False | 0 | 0 |
| anonymous_0605 | 187 | 187 | 1 | False | 0 | 0 |
| anonymous_0606 | 350 | 350 | 1 | False | 0 | 0 |
| anonymous_0607 | 326 | 326 | 2 | False | 0 | 0 |
| anonymous_0608 | 205 | 205 | 1 | False | 0 | 0 |
| anonymous_0609 | 273 | 273 | 1 | False | 0 | 0 |
| anonymous_0610 | 549 | 549 | 1 | False | 0 | 0 |
| anonymous_0611 | 44 | 44 | 1 | False | 0 | 0 |
| anonymous_0612 | 39 | 39 | 1 | False | 0 | 0 |
| anonymous_0613 | 68 | 68 | 1 | False | 0 | 0 |
| anonymous_0614 | 59 | 59 | 1 | False | 3 | 0 |
| anonymous_0615 | 52 | 52 | 1 | False | 0 | 0 |
| anonymous_0616 | 96 | 96 | 1 | False | 0 | 0 |
| anonymous_0617 | 96 | 96 | 1 | False | 0 | 0 |
| anonymous_0618 | 130 | 130 | 1 | False | 0 | 0 |
| anonymous_0619 | 61 | 61 | 1 | False | 0 | 0 |
| PhyInitialize | 423 | 423 | 1 | False | 0 | 0 |
| PhyGetLinkState | 63 | 63 | 1 | False | 0 | 0 |
| RtlSnprintf | 87 | 87 | 1 | False | 0 | 0 |
| RtlSprintf | 88 | 88 | 1 | False | 0 | 0 |
| RtlVsnprintf | 86 | 86 | 1 | False | 0 | 0 |
| RtlVsprintf | 87 | 87 | 1 | False | 0 | 0 |
| anonymous_0626 | 57 | 57 | 1 | False | 9 | 3 |
| anonymous_0627 | 17 | 17 | 1 | False | 8 | 3 |
| anonymous_0628 | 52 | 52 | 1 | False | 12 | 0 |
| anonymous_0629 | 491 | 176 | 1 | False | 0 | 0 |
| anonymous_0630 | 22 | 22 | 1 | False | 0 | 0 |
| anonymous_0631 | 33 | 33 | 1 | False | 33 | 0 |
| anonymous_0632 | 31 | 31 | 1 | False | 0 | 0 |
| anonymous_0633 | 12 | 12 | 1 | False | 0 | 0 |
| anonymous_0634 | 1607 | 126 | 2 | False | 0 | 0 |
| anonymous_0635 | 53 | 53 | 1 | False | 2 | 0 |
| anonymous_0636 | 65 | 65 | 1 | False | 16 | 0 |
| anonymous_0637 | 65 | 65 | 1 | False | 12 | 0 |
| anonymous_0638 | 83 | 83 | 1 | False | 10 | 0 |
| anonymous_0639 | 101 | 101 | 1 | False | 0 | 0 |
| anonymous_0640 | 170 | 165 | 1 | False | 40 | 0 |
| XeLoadSection | 111 | 111 | 1 | False | 0 | 0 |
| XeUnloadSection | 60 | 60 | 1 | False | 0 | 0 |
| anonymous_0643 | 190 | 190 | 1 | False | 10 | 0 |
| anonymous_0644 | 93 | 93 | 1 | False | 248 | 0 |
| anonymous_0645 | 49 | 49 | 1 | False | 36 | 0 |
| anonymous_0646 | 77 | 77 | 1 | False | 35 | 0 |
| anonymous_0647 | 1133 | 1032 | 2 | False | 116 | 0 |
| anonymous_0648 | 91 | 91 | 1 | False | 0 | 0 |
| anonymous_0649 | 99 | 99 | 1 | False | 0 | 0 |
| anonymous_0650 | 432 | 432 | 1 | False | 6 | 0 |
| anonymous_0651 | 92 | 92 | 1 | False | 24 | 0 |
| anonymous_0652 | 174 | 174 | 1 | False | 0 | 0 |
| anonymous_0653 | 10 | 10 | 1 | False | 0 | 0 |
| anonymous_0654 | 112 | 112 | 1 | False | 0 | 0 |
| anonymous_0655 | 277 | 277 | 1 | False | 716 | 0 |
| XcUpdateCrypto | 235 | 235 | 1 | False | 0 | 0 |
| XcSHAInit | 6 | 6 | 1 | False | 0 | 1 |
| XcSHAUpdate | 6 | 6 | 1 | False | 0 | 5 |
| XcSHAFinal | 6 | 6 | 1 | False | 0 | 1 |
| XcRC4Key | 6 | 6 | 1 | False | 1 | 0 |
| XcRC4Crypt | 6 | 6 | 1 | False | 2 | 0 |
| XcHMAC | 34 | 34 | 1 | False | 42 | 0 |
| XcPKEncPublic | 6 | 6 | 1 | False | 0 | 0 |
| XcPKDecPrivate | 6 | 6 | 1 | False | 0 | 0 |
| XcPKGetKeyLen | 6 | 6 | 1 | False | 0 | 0 |
| XcVerifyPKCS1Signature | 6 | 6 | 1 | False | 0 | 0 |
| XcModExp | 28 | 28 | 1 | False | 0 | 0 |
| XcDESKeyParity | 6 | 6 | 1 | False | 0 | 0 |
| XcKeyTable | 6 | 6 | 1 | False | 0 | 0 |
| XcBlockCrypt | 28 | 28 | 1 | False | 0 | 0 |
| XcBlockCryptCBC | 34 | 34 | 1 | False | 0 | 0 |
| XcCryptService | 6 | 6 | 1 | False | 0 | 0 |
| anonymous_0673 | 17 | 17 | 1 | False | 0 | 0 |
| anonymous_0674 | 5 | 5 | 1 | False | 0 | 0 |
| anonymous_0675 | 56 | 56 | 1 | False | 16 | 0 |
| AvGetSavedDataAddress | 6 | 6 | 1 | False | 4 | 0 |
| AvSetSavedDataAddress | 12 | 12 | 1 | False | 0 | 0 |
| anonymous_0678 | 121 | 121 | 1 | False | 0 | 0 |
| anonymous_0679 | 62 | 62 | 1 | False | 15 | 0 |
| anonymous_0680 | 337 | 337 | 1 | False | 9 | 0 |
| anonymous_0681 | 187 | 187 | 1 | False | 0 | 0 |
| AvSendTVEncoderOption | 1074 | 65 | 2 | False | 27 | 0 |
| AvSetDisplayMode | 1308 | 1308 | 1 | False | 796 | 0 |
| anonymous_0684 | 47 | 47 | 1 | False | 210 | 0 |
| anonymous_0685 | 115677 | 58 | 2 | False | 22 | 0 |
| anonymous_0686 | 168 | 168 | 1 | False | 12 | 0 |
| anonymous_0687 | 64 | 64 | 1 | False | 15 | 0 |
| anonymous_0688 | 3 | 3 | 1 | False | 1 | 0 |
| anonymous_0689 | 17 | 17 | 1 | False | 2 | 0 |
| anonymous_0690 | 117693 | 553 | 2 | False | 39593 | 1114 |
| anonymous_0691 | 4 | 4 | 1 | False | 0 | 0 |
| anonymous_0692 | 204 | 193 | 2 | False | 0 | 0 |
| anonymous_0693 | 16 | 16 | 1 | False | 80 | 0 |
| anonymous_0694 | 104 | 104 | 1 | False | 0 | 0 |
| anonymous_0695 | 333 | 333 | 1 | False | 18 | 0 |
| anonymous_0696 | 239 | 234 | 1 | False | 146 | 0 |
| anonymous_0697 | 50 | 50 | 1 | False | 46 | 1 |
| anonymous_0698 | 282 | 282 | 1 | False | 3205 | 50 |
| anonymous_0699 | 187 | 187 | 1 | False | 322 | 7 |
| anonymous_0700 | 2903 | 2903 | 2 | False | 61516 | 275 |
| anonymous_0701 | 56 | 56 | 1 | False | 506 | 11 |
| anonymous_0702 | 247 | 247 | 1 | False | 0 | 0 |
| anonymous_0703 | 267 | 264 | 1 | False | 0 | 0 |
| anonymous_0704 | 246 | 243 | 1 | False | 0 | 0 |
| anonymous_0705 | 41 | 41 | 1 | False | 0 | 0 |
| anonymous_0706 | 861 | 861 | 1 | False | 0 | 0 |
| anonymous_0707 | 74 | 74 | 1 | False | 0 | 0 |
| anonymous_0708 | 37 | 37 | 1 | False | 0 | 0 |
| anonymous_0709 | 61 | 61 | 1 | False | 0 | 0 |
| anonymous_0710 | 68 | 68 | 1 | False | 0 | 0 |
| anonymous_0711 | 112 | 112 | 1 | False | 0 | 0 |
| anonymous_0712 | 134 | 134 | 1 | False | 0 | 0 |
| anonymous_0713 | 109 | 109 | 1 | False | 0 | 0 |
| anonymous_0714 | 636 | 636 | 1 | False | 0 | 0 |
| anonymous_0715 | 68 | 68 | 1 | False | 0 | 0 |
| anonymous_0716 | 68 | 68 | 1 | False | 0 | 0 |
| anonymous_0717 | 29 | 29 | 1 | False | 0 | 0 |
| anonymous_0718 | 95 | 95 | 1 | False | 0 | 0 |
| anonymous_0719 | 205 | 205 | 1 | False | 0 | 0 |
| anonymous_0720 | 205 | 205 | 1 | False | 0 | 0 |
| anonymous_0721 | 67 | 67 | 1 | False | 0 | 0 |
| anonymous_0722 | 22 | 22 | 1 | True | 1 | 0 |
| anonymous_0723 | 147 | 147 | 1 | True | 6 | 0 |
| anonymous_0724 | 37 | 37 | 1 | True | 0 | 0 |
| anonymous_0725 | 36 | 36 | 1 | True | 1 | 0 |
| anonymous_0726 | 45 | 45 | 1 | True | 1440 | 0 |
| anonymous_0727 | 21 | 21 | 1 | True | 0 | 0 |
| anonymous_0728 | 90 | 90 | 1 | True | 4020 | 0 |
| anonymous_0729 | 42 | 42 | 1 | True | 426 | 0 |
| anonymous_0730 | 44 | 44 | 1 | True | 90 | 0 |
| anonymous_0731 | 47 | 47 | 1 | True | 2 | 0 |
| anonymous_0732 | 71 | 71 | 1 | True | 2 | 0 |
| anonymous_0733 | 98 | 98 | 1 | True | 270 | 0 |
| anonymous_0734 | 52 | 52 | 1 | True | 2 | 0 |
| anonymous_0735 | 45 | 45 | 1 | True | 2 | 0 |
| anonymous_0736 | 76 | 76 | 1 | True | 388 | 0 |
| anonymous_0737 | 95 | 95 | 1 | True | 8 | 0 |
| anonymous_0738 | 119 | 119 | 1 | True | 166 | 0 |
| anonymous_0739 | 116 | 116 | 1 | True | 315 | 0 |
| anonymous_0740 | 76 | 76 | 1 | True | 135 | 0 |
| anonymous_0741 | 62 | 62 | 1 | True | 135 | 0 |
| anonymous_0742 | 75 | 75 | 1 | True | 135 | 0 |
| anonymous_0743 | 84 | 84 | 1 | True | 3 | 0 |
| anonymous_0744 | 50 | 50 | 1 | True | 2 | 0 |
| anonymous_0745 | 214 | 214 | 1 | True | 417 | 0 |
| anonymous_0746 | 93 | 93 | 1 | True | 91 | 0 |
| anonymous_0747 | 55 | 55 | 1 | True | 64 | 0 |
| anonymous_0748 | 51 | 51 | 1 | True | 8 | 0 |
| anonymous_0749 | 133 | 133 | 1 | True | 1658 | 0 |
| anonymous_0750 | 98 | 98 | 1 | True | 320 | 0 |
| anonymous_0751 | 455 | 455 | 1 | True | 1685 | 0 |
| anonymous_0752 | 89 | 89 | 1 | True | 720 | 0 |
| anonymous_0753 | 329 | 329 | 1 | True | 397 | 0 |
| anonymous_0754 | 200 | 200 | 1 | True | 15 | 0 |
| anonymous_0755 | 108 | 108 | 1 | True | 33 | 0 |
| anonymous_0756 | 128 | 128 | 1 | True | 269 | 0 |
| anonymous_0757 | 105 | 105 | 1 | True | 4 | 0 |
| anonymous_0758 | 37 | 37 | 1 | True | 135 | 0 |
| anonymous_0759 | 92 | 92 | 1 | True | 5 | 0 |
| anonymous_0760 | 92 | 92 | 1 | True | 5 | 0 |
| anonymous_0761 | 17 | 17 | 1 | True | 2 | 0 |
| anonymous_0762 | 17 | 17 | 1 | True | 2 | 0 |
| anonymous_0763 | 17 | 17 | 1 | True | 2 | 0 |
| anonymous_0764 | 76 | 76 | 1 | True | 4 | 0 |
| anonymous_0765 | 76 | 76 | 1 | True | 180 | 0 |
| anonymous_0766 | 197 | 187 | 1 | True | 1430 | 0 |
| anonymous_0767 | 391 | 370 | 1 | True | 528 | 0 |
| anonymous_0768 | 274 | 274 | 1 | True | 1870 | 0 |
| anonymous_0769 | 667 | 667 | 2 | True | 396 | 0 |
| anonymous_0770 | 476 | 476 | 1 | True | 264 | 0 |
| anonymous_0771 | 228 | 228 | 1 | True | 0 | 0 |
| anonymous_0772 | 222 | 222 | 1 | True | 2859 | 0 |
| anonymous_0773 | 44 | 44 | 1 | True | 28 | 0 |
| anonymous_0774 | 40 | 40 | 1 | True | 6 | 0 |
| anonymous_0775 | 30 | 30 | 1 | True | 2 | 0 |
| anonymous_0776 | 11741 | 170 | 2 | True | 27 | 0 |
| anonymous_0777 | 260 | 260 | 1 | True | 795 | 0 |
| anonymous_0778 | 55 | 55 | 1 | True | 4 | 0 |
| anonymous_0779 | 35 | 35 | 1 | True | 8 | 0 |
| anonymous_0780 | 96 | 96 | 1 | True | 3498 | 0 |
| anonymous_0781 | 121 | 121 | 1 | True | 5 | 0 |
| anonymous_0782 | 605 | 605 | 1 | True | 1580 | 0 |
| anonymous_0783 | 52 | 52 | 1 | True | 0 | 0 |
| anonymous_0784 | 605 | 602 | 1 | True | 28 | 0 |
| anonymous_0785 | 32 | 32 | 1 | True | 9 | 0 |
| anonymous_0786 | 40 | 40 | 1 | True | 9 | 0 |
| anonymous_0787 | 347 | 347 | 1 | True | 988 | 0 |
| anonymous_0788 | 344 | 344 | 2 | True | 19466 | 0 |
| anonymous_0789 | 141 | 141 | 1 | True | 215 | 0 |
| anonymous_0790 | 184 | 184 | 1 | True | 22 | 0 |
| anonymous_0791 | 392 | 392 | 1 | True | 837 | 0 |
| anonymous_0792 | 285 | 285 | 1 | True | 0 | 0 |
| anonymous_0793 | 60 | 60 | 1 | True | 42 | 0 |
| anonymous_0794 | 83 | 83 | 1 | True | 190 | 0 |
| anonymous_0795 | 77 | 77 | 1 | True | 222 | 0 |
| anonymous_0796 | 159 | 151 | 1 | True | 84 | 0 |
| anonymous_0797 | 616 | 610 | 1 | True | 22407 | 0 |
| anonymous_0798 | 83 | 83 | 1 | True | 0 | 0 |
| anonymous_0799 | 59 | 59 | 1 | True | 0 | 0 |
| anonymous_0800 | 65 | 65 | 1 | True | 0 | 0 |
| anonymous_0801 | 289 | 281 | 1 | True | 2445 | 0 |
| anonymous_0802 | 184 | 184 | 1 | True | 951 | 0 |
| anonymous_0803 | 104 | 104 | 1 | True | 1079 | 0 |
| anonymous_0804 | 444 | 444 | 1 | True | 240 | 0 |
| anonymous_0805 | 247 | 247 | 1 | True | 140 | 0 |
| anonymous_0806 | 318 | 312 | 2 | True | 266 | 0 |
| anonymous_0807 | 133 | 133 | 1 | True | 681 | 0 |
| anonymous_0808 | 84 | 84 | 1 | True | 185 | 0 |
| anonymous_0809 | 112 | 112 | 1 | True | 185 | 0 |
| anonymous_0810 | 243 | 243 | 1 | True | 9 | 0 |
| anonymous_0811 | 51 | 51 | 1 | True | 66 | 0 |
| anonymous_0812 | 25 | 25 | 1 | True | 14 | 0 |
| anonymous_0813 | 256 | 256 | 1 | True | 963 | 0 |
| anonymous_0814 | 219 | 219 | 1 | True | 1002 | 0 |
| anonymous_0815 | 158 | 158 | 1 | True | 49040 | 0 |
| anonymous_0816 | 10705 | 182 | 2 | True | 58 | 0 |
| anonymous_0817 | 79 | 79 | 1 | True | 3 | 0 |
| anonymous_0818 | 35 | 35 | 1 | True | 32 | 0 |
| anonymous_0819 | 82 | 82 | 1 | True | 54 | 0 |
| anonymous_0820 | 186 | 186 | 1 | True | 119 | 0 |
| anonymous_0821 | 8 | 8 | 1 | True | 1 | 0 |
| anonymous_0822 | 70 | 70 | 1 | True | 184 | 0 |
| anonymous_0823 | 163 | 163 | 1 | True | 38 | 0 |
| anonymous_0824 | 15 | 15 | 1 | True | 84 | 0 |
| anonymous_0825 | 153 | 153 | 1 | True | 831 | 0 |
| anonymous_0826 | 53 | 53 | 1 | True | 474 | 0 |
| anonymous_0827 | 53 | 53 | 1 | True | 4192 | 0 |
| anonymous_0828 | 55 | 55 | 1 | True | 180 | 0 |
| anonymous_0829 | 78 | 78 | 1 | True | 667 | 0 |
| anonymous_0830 | 98 | 98 | 1 | True | 446 | 0 |
| anonymous_0831 | 894 | 611 | 1 | True | 741 | 0 |
| anonymous_0832 | 67 | 67 | 1 | True | 28 | 0 |
| anonymous_0833 | 27 | 27 | 1 | True | 21 | 0 |
| anonymous_0834 | 438 | 438 | 2 | True | 927 | 0 |
| anonymous_0835 | 641 | 634 | 1 | True | 5764 | 0 |
| anonymous_0836 | 32 | 32 | 1 | True | 25 | 0 |
| anonymous_0837 | 87 | 87 | 1 | True | 76 | 0 |
| anonymous_0838 | 48 | 48 | 1 | True | 3 | 0 |
| anonymous_0839 | 157 | 157 | 1 | True | 24 | 0 |
| anonymous_0840 | 134 | 134 | 1 | True | 0 | 0 |
| anonymous_0841 | 378 | 363 | 1 | True | 6 | 0 |
| anonymous_0842 | 177 | 170 | 1 | True | 550 | 0 |
| anonymous_0843 | 242 | 242 | 1 | True | 20 | 0 |
| anonymous_0844 | 947 | 947 | 1 | True | 41 | 0 |
| anonymous_0845 | 1236 | 1236 | 2 | True | 51 | 0 |
| anonymous_0846 | 410 | 410 | 1 | True | 108 | 0 |
| anonymous_0847 | 29 | 29 | 1 | True | 532006 | 0 |
| anonymous_0848 | 67 | 67 | 1 | True | 1 | 0 |
| anonymous_0849 | 112 | 112 | 1 | True | 52 | 0 |
| anonymous_0850 | 47 | 47 | 1 | True | 0 | 0 |
| anonymous_0851 | 106 | 106 | 1 | True | 48 | 0 |
| anonymous_0852 | 119 | 119 | 1 | True | 10 | 0 |
| anonymous_0853 | 45 | 45 | 1 | True | 8 | 0 |
| anonymous_0854 | 167 | 167 | 1 | True | 661 | 0 |
| anonymous_0855 | 153 | 153 | 1 | True | 178 | 0 |
| anonymous_0856 | 233 | 230 | 1 | True | 115604 | 0 |
| anonymous_0857 | 494 | 485 | 1 | True | 131 | 0 |
| anonymous_0858 | 17 | 17 | 1 | True | 4 | 0 |
| anonymous_0859 | 129 | 129 | 1 | True | 868 | 0 |
| anonymous_0860 | 19 | 19 | 1 | True | 7931 | 0 |
| anonymous_0861 | 36 | 36 | 1 | True | 22624 | 0 |
| anonymous_0862 | 9 | 9 | 1 | True | 1167 | 0 |
| anonymous_0863 | 82 | 82 | 1 | True | 0 | 0 |
| anonymous_0864 | 11 | 11 | 1 | True | 0 | 0 |
| anonymous_0865 | 14 | 14 | 1 | True | 48 | 0 |
| anonymous_0866 | 98 | 29 | 1 | True | 6 | 0 |
| anonymous_0867 | 26 | 26 | 1 | True | 3 | 0 |
| anonymous_0868 | 35 | 35 | 1 | True | 3 | 0 |
| anonymous_0869 | 60 | 60 | 1 | True | 36 | 0 |
| anonymous_0870 | 224 | 156 | 1 | True | 311 | 0 |
| anonymous_0871 | 75 | 26 | 1 | True | 64 | 0 |
| anonymous_0872 | 336 | 336 | 1 | True | 81 | 0 |
| anonymous_0873 | 554 | 554 | 2 | True | 937 | 0 |
| anonymous_0874 | 155 | 155 | 1 | True | 169 | 0 |
| anonymous_0875 | 515 | 515 | 1 | True | 405 | 0 |
| anonymous_0876 | 152 | 152 | 1 | True | 144 | 0 |
| anonymous_0877 | 321 | 321 | 1 | True | 733 | 0 |
| anonymous_0878 | 359 | 359 | 1 | True | 401 | 0 |
| anonymous_0879 | 369 | 366 | 1 | True | 2354 | 0 |
| anonymous_0880 | 501 | 501 | 1 | True | 1024 | 0 |
| anonymous_0881 | 504 | 504 | 1 | True | 2274 | 0 |
| anonymous_0882 | 466 | 466 | 1 | True | 251 | 0 |
| anonymous_0883 | 932 | 932 | 2 | True | 550 | 0 |
| anonymous_0884 | 250 | 250 | 1 | True | 0 | 0 |
| anonymous_0885 | 413 | 410 | 1 | True | 192 | 0 |
| anonymous_0886 | 316 | 316 | 1 | True | 0 | 0 |
| anonymous_0887 | 799 | 799 | 1 | True | 621 | 0 |
| anonymous_0888 | 483 | 483 | 1 | True | 400 | 0 |
| anonymous_0889 | 106 | 106 | 1 | True | 26998 | 0 |
| anonymous_0890 | 749 | 749 | 1 | True | 18742 | 0 |
| anonymous_0891 | 132 | 132 | 1 | True | 344 | 0 |
| anonymous_0892 | 65 | 65 | 2 | True | 1539 | 0 |
| anonymous_0893 | 39 | 39 | 1 | True | 0 | 0 |
| anonymous_0894 | 39 | 39 | 1 | True | 0 | 0 |
| anonymous_0895 | 87 | 87 | 1 | True | 0 | 0 |
| anonymous_0896 | 250 | 250 | 1 | True | 170 | 0 |
| anonymous_0897 | 214 | 214 | 1 | True | 0 | 0 |
| anonymous_0898 | 97 | 97 | 1 | True | 24 | 0 |
| anonymous_0899 | 66 | 66 | 1 | True | 0 | 0 |
| anonymous_0900 | 1361 | 1361 | 1 | True | 193 | 0 |
| anonymous_0901 | 30 | 30 | 1 | True | 5 | 0 |
| anonymous_0902 | 121 | 121 | 1 | True | 18 | 0 |
| anonymous_0903 | 391 | 391 | 1 | True | 49 | 0 |
| anonymous_0904 | 14 | 14 | 1 | True | 1 | 0 |
| anonymous_0905 | 188 | 188 | 1 | True | 3659 | 0 |
| anonymous_0906 | 313 | 313 | 1 | True | 3223 | 0 |
| anonymous_0907 | 385 | 50 | 1 | True | 84 | 0 |
| anonymous_0908 | 354 | 354 | 2 | True | 1264 | 0 |
| anonymous_0909 | 387 | 387 | 1 | True | 0 | 0 |
| anonymous_0910 | 162 | 162 | 1 | True | 3970 | 0 |
| anonymous_0911 | 252 | 249 | 1 | True | 7 | 0 |
| anonymous_0912 | 19 | 19 | 1 | True | 1 | 0 |
| anonymous_0913 | 64 | 64 | 1 | True | 257 | 0 |
| anonymous_0914 | 99 | 99 | 1 | True | 2 | 0 |
| anonymous_0915 | 52 | 52 | 1 | True | 30 | 0 |
| anonymous_0916 | 43 | 43 | 1 | True | 9 | 0 |
| anonymous_0917 | 65 | 65 | 1 | True | 7 | 0 |
| anonymous_0918 | 266 | 266 | 1 | True | 42 | 0 |
| anonymous_0919 | 313 | 313 | 1 | True | 42 | 0 |
| anonymous_0920 | 90 | 90 | 1 | True | 40 | 0 |
| anonymous_0921 | 213 | 213 | 1 | True | 77 | 0 |
| anonymous_0922 | 155 | 155 | 1 | True | 32 | 0 |
| anonymous_0923 | 107 | 107 | 1 | True | 204 | 0 |
| anonymous_0924 | 307 | 307 | 1 | True | 529 | 0 |
| anonymous_0925 | 494 | 494 | 1 | True | 109 | 0 |
| anonymous_0926 | 194 | 194 | 1 | True | 303 | 0 |
| anonymous_0927 | 418 | 418 | 1 | True | 88 | 0 |
| anonymous_0928 | 167 | 167 | 1 | True | 276 | 0 |
| anonymous_0929 | 558 | 241 | 1 | True | 482 | 0 |
| anonymous_0930 | 228 | 228 | 1 | True | 277 | 0 |
| anonymous_0931 | 640 | 205 | 2 | True | 368 | 0 |
| anonymous_0932 | 359 | 359 | 1 | True | 33 | 0 |
| anonymous_0933 | 250 | 250 | 1 | True | 5138 | 0 |
| anonymous_0934 | 207 | 207 | 1 | True | 52 | 0 |
| anonymous_0935 | 54 | 54 | 1 | True | 28 | 0 |
| anonymous_0936 | 48 | 48 | 1 | True | 5 | 0 |
| anonymous_0937 | 113 | 113 | 1 | True | 25 | 0 |
| anonymous_0938 | 63 | 63 | 1 | True | 76 | 0 |
| anonymous_0939 | 57 | 57 | 1 | True | 11 | 0 |
| anonymous_0940 | 509 | 509 | 1 | True | 174 | 0 |
| anonymous_0941 | 18 | 18 | 1 | True | 5 | 0 |
| anonymous_0942 | 397 | 397 | 1 | True | 3645 | 0 |
| anonymous_0943 | 57 | 57 | 1 | True | 15 | 0 |
| anonymous_0944 | 98 | 98 | 1 | True | 14 | 0 |
| anonymous_0945 | 2527 | 2527 | 2 | True | 2712 | 0 |
| anonymous_0946 | 291 | 291 | 1 | True | 127 | 0 |
| anonymous_0947 | 129 | 129 | 1 | True | 32 | 0 |
| anonymous_0948 | 659 | 659 | 1 | True | 347 | 0 |
| anonymous_0949 | 3957 | 3957 | 2 | True | 354 | 0 |
| anonymous_0950 | 89 | 89 | 1 | True | 84 | 0 |
| anonymous_0951 | 37 | 37 | 1 | True | 52 | 0 |
| anonymous_0952 | 95 | 95 | 1 | True | 143 | 0 |
| anonymous_0953 | 37 | 37 | 1 | True | 76 | 0 |
| anonymous_0954 | 26 | 26 | 1 | True | 96 | 0 |
| anonymous_0955 | 26 | 26 | 1 | True | 4 | 0 |
| anonymous_0956 | 29 | 29 | 1 | True | 223 | 0 |
| anonymous_0957 | 35 | 35 | 1 | True | 0 | 0 |
| anonymous_0958 | 28 | 28 | 1 | True | 0 | 0 |
| anonymous_0959 | 33 | 33 | 1 | True | 4 | 0 |
| anonymous_0960 | 30 | 30 | 1 | True | 8 | 0 |
| anonymous_0961 | 37 | 37 | 1 | True | 6 | 0 |
| anonymous_0962 | 39 | 39 | 1 | True | 0 | 0 |
| anonymous_0963 | 21 | 21 | 1 | True | 8 | 0 |
| anonymous_0964 | 44 | 44 | 1 | True | 19 | 0 |
| anonymous_0965 | 79 | 79 | 1 | True | 12 | 0 |
| anonymous_0966 | 29 | 29 | 1 | True | 15 | 0 |
| anonymous_0967 | 24 | 24 | 2 | True | 4 | 0 |
| anonymous_0968 | 49 | 49 | 1 | True | 10 | 0 |
| anonymous_0969 | 145 | 145 | 1 | True | 116 | 0 |
| anonymous_0970 | 51 | 51 | 1 | True | 7 | 0 |
| anonymous_0971 | 46 | 46 | 1 | True | 0 | 0 |
| anonymous_0972 | 22 | 22 | 1 | True | 2 | 0 |
| anonymous_0973 | 22 | 22 | 1 | True | 3 | 0 |
| anonymous_0974 | 36 | 36 | 1 | True | 32 | 0 |
| anonymous_0975 | 50 | 50 | 1 | True | 76 | 0 |
| anonymous_0976 | 34 | 34 | 1 | True | 2 | 0 |
| anonymous_0977 | 43 | 43 | 1 | True | 3 | 0 |
| anonymous_0978 | 105 | 105 | 1 | True | 0 | 0 |
| anonymous_0979 | 162 | 162 | 1 | True | 16 | 0 |
| anonymous_0980 | 81 | 81 | 1 | True | 10 | 0 |
| anonymous_0981 | 257 | 257 | 1 | True | 10 | 0 |
| anonymous_0982 | 145 | 145 | 1 | True | 7 | 0 |
| anonymous_0983 | 78 | 78 | 1 | True | 2 | 0 |
| anonymous_0984 | 115 | 115 | 1 | True | 4 | 0 |
| anonymous_0985 | 44 | 44 | 1 | True | 4 | 0 |
| anonymous_0986 | 494 | 494 | 1 | True | 23 | 0 |
| anonymous_0987 | 37 | 37 | 1 | True | 0 | 0 |
| anonymous_0988 | 95 | 95 | 1 | True | 0 | 0 |
| anonymous_0989 | 27 | 27 | 1 | True | 0 | 0 |
| anonymous_0990 | 26 | 26 | 1 | True | 6 | 0 |
| anonymous_0991 | 52 | 52 | 1 | True | 291 | 0 |
| anonymous_0992 | 203 | 203 | 1 | True | 133 | 0 |
| anonymous_0993 | 502 | 502 | 1 | True | 130 | 0 |
| anonymous_0994 | 77 | 77 | 1 | True | 5 | 0 |
| anonymous_0995 | 16 | 16 | 1 | True | 4873 | 0 |
| anonymous_0996 | 349 | 349 | 1 | True | 5 | 0 |
| anonymous_0997 | 129 | 129 | 1 | True | 0 | 0 |
| anonymous_0998 | 213 | 213 | 1 | True | 310 | 0 |
| anonymous_0999 | 57 | 57 | 1 | True | 31 | 0 |
| anonymous_1000 | 57 | 57 | 1 | True | 45 | 0 |
| anonymous_1001 | 93 | 93 | 1 | True | 85 | 0 |
| anonymous_1002 | 100 | 100 | 1 | True | 51 | 0 |
| anonymous_1003 | 117 | 117 | 1 | True | 6183 | 0 |
| anonymous_1004 | 61 | 61 | 1 | True | 6183 | 0 |
| anonymous_1005 | 69 | 69 | 1 | True | 56 | 0 |
| anonymous_1006 | 116 | 116 | 1 | True | 25 | 0 |
| anonymous_1007 | 157 | 157 | 1 | True | 2039 | 0 |
| anonymous_1008 | 32 | 32 | 1 | True | 1 | 0 |
| anonymous_1009 | 34 | 34 | 1 | True | 2 | 0 |
| anonymous_1010 | 173 | 173 | 1 | True | 3098 | 0 |
| anonymous_1011 | 40 | 40 | 1 | True | 3 | 0 |
| anonymous_1012 | 39 | 39 | 1 | True | 1 | 0 |
| anonymous_1013 | 109 | 109 | 1 | True | 11 | 0 |
| anonymous_1014 | 38 | 38 | 1 | True | 7 | 0 |
| anonymous_1015 | 98 | 98 | 1 | True | 9 | 0 |
| anonymous_1016 | 63 | 63 | 1 | True | 5 | 0 |
| anonymous_1017 | 16 | 16 | 1 | True | 2 | 0 |
| anonymous_1018 | 22 | 22 | 1 | True | 36 | 0 |
| anonymous_1019 | 21 | 21 | 1 | True | 24 | 0 |
| anonymous_1020 | 31 | 31 | 1 | True | 3 | 0 |
| anonymous_1021 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1022 | 78 | 78 | 1 | True | 5 | 0 |
| anonymous_1023 | 58 | 58 | 1 | True | 16 | 0 |
| anonymous_1024 | 76 | 76 | 1 | True | 20501 | 0 |
| anonymous_1025 | 101 | 101 | 1 | True | 18 | 0 |
| anonymous_1026 | 147 | 147 | 1 | True | 12 | 0 |
| anonymous_1027 | 116 | 116 | 1 | True | 78 | 0 |
| anonymous_1028 | 80 | 80 | 1 | True | 14 | 0 |
| anonymous_1029 | 92 | 92 | 1 | True | 22 | 0 |
| anonymous_1030 | 27 | 27 | 1 | True | 2 | 0 |
| anonymous_1031 | 37 | 37 | 1 | True | 3 | 0 |
| anonymous_1032 | 29 | 29 | 1 | True | 1 | 0 |
| anonymous_1033 | 5 | 5 | 1 | True | 1 | 0 |
| anonymous_1034 | 42 | 42 | 1 | True | 3 | 0 |
| anonymous_1035 | 25 | 25 | 1 | True | 0 | 0 |
| anonymous_1036 | 33 | 33 | 1 | True | 3 | 0 |
| anonymous_1037 | 114 | 114 | 1 | True | 10 | 0 |
| anonymous_1038 | 319 | 124 | 1 | True | 12 | 0 |
| anonymous_1039 | 5 | 5 | 1 | True | 1 | 0 |
| anonymous_1040 | 80 | 80 | 1 | True | 3 | 0 |
| anonymous_1041 | 237 | 237 | 1 | True | 22 | 0 |
| anonymous_1042 | 99 | 99 | 1 | True | 0 | 0 |
| anonymous_1043 | 202 | 202 | 1 | True | 0 | 0 |
| anonymous_1044 | 97 | 97 | 1 | True | 9 | 0 |
| anonymous_1045 | 140 | 140 | 1 | True | 14 | 0 |
| anonymous_1046 | 70 | 70 | 1 | True | 40 | 0 |
| anonymous_1047 | 250 | 250 | 1 | True | 2 | 0 |
| anonymous_1048 | 240 | 240 | 1 | True | 11 | 0 |
| anonymous_1049 | 511 | 511 | 1 | True | 109 | 0 |
| anonymous_1050 | 224 | 224 | 1 | True | 0 | 0 |
| anonymous_1051 | 203 | 203 | 1 | True | 44 | 0 |
| anonymous_1052 | 200 | 200 | 1 | True | 45 | 0 |
| anonymous_1053 | 298 | 298 | 1 | True | 77 | 0 |
| anonymous_1054 | 15 | 15 | 1 | True | 2 | 0 |
| anonymous_1055 | 29 | 29 | 1 | True | 1 | 0 |
| anonymous_1056 | 22 | 22 | 1 | True | 0 | 0 |
| anonymous_1057 | 22 | 22 | 1 | True | 3 | 0 |
| anonymous_1058 | 23 | 23 | 1 | True | 3 | 0 |
| anonymous_1059 | 15 | 15 | 1 | True | 4104 | 0 |
| anonymous_1060 | 26 | 26 | 1 | True | 16 | 0 |
| anonymous_1061 | 163 | 163 | 1 | True | 21 | 0 |
| anonymous_1062 | 64 | 64 | 1 | True | 12 | 0 |
| anonymous_1063 | 87 | 87 | 1 | True | 5 | 0 |
| anonymous_1064 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1065 | 60 | 60 | 2 | True | 14 | 0 |
| anonymous_1066 | 134 | 134 | 1 | True | 9 | 0 |
| anonymous_1067 | 43 | 43 | 1 | True | 3 | 0 |
| anonymous_1068 | 115 | 115 | 1 | True | 0 | 0 |
| anonymous_1069 | 570 | 83 | 1 | True | 7 | 0 |
| anonymous_1070 | 83 | 83 | 1 | True | 7 | 0 |
| anonymous_1071 | 24 | 24 | 1 | True | 2 | 0 |
| anonymous_1072 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1073 | 70 | 70 | 1 | True | 7 | 0 |
| anonymous_1074 | 57 | 57 | 1 | True | 12 | 0 |
| anonymous_1075 | 10617 | 99 | 2 | True | 13 | 0 |
| anonymous_1076 | 85 | 85 | 1 | True | 0 | 0 |
| anonymous_1077 | 61 | 61 | 1 | True | 8 | 0 |
| anonymous_1078 | 4302 | 91 | 2 | True | 13 | 0 |
| anonymous_1079 | 210 | 210 | 1 | True | 0 | 0 |
| anonymous_1080 | 23 | 23 | 1 | True | 3 | 0 |
| anonymous_1081 | 18 | 18 | 1 | True | 2 | 0 |
| anonymous_1082 | 160 | 160 | 1 | True | 11 | 0 |
| anonymous_1083 | 103 | 103 | 1 | True | 14 | 0 |
| anonymous_1084 | 47 | 47 | 1 | True | 3 | 0 |
| anonymous_1085 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1086 | 491 | 145 | 1 | True | 4109 | 0 |
| anonymous_1087 | 12 | 12 | 1 | True | 2 | 0 |
| anonymous_1088 | 211 | 211 | 1 | True | 21 | 0 |
| anonymous_1089 | 32 | 32 | 1 | True | 0 | 0 |
| anonymous_1090 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1091 | 5299 | 107 | 2 | True | 18 | 0 |
| anonymous_1092 | 111 | 111 | 1 | True | 7 | 0 |
| anonymous_1093 | 20 | 20 | 1 | True | 2 | 0 |
| anonymous_1094 | 38 | 38 | 1 | True | 3 | 0 |
| anonymous_1095 | 83 | 83 | 1 | True | 0 | 0 |
| anonymous_1096 | 107 | 107 | 1 | True | 9 | 0 |
| anonymous_1097 | 22 | 22 | 1 | True | 6 | 0 |
| anonymous_1098 | 73 | 73 | 1 | True | 0 | 0 |
| anonymous_1099 | 305 | 305 | 1 | True | 38 | 0 |
| anonymous_1100 | 119 | 119 | 1 | True | 7 | 0 |
| anonymous_1101 | 60 | 60 | 1 | True | 7 | 0 |
| anonymous_1102 | 23 | 23 | 1 | True | 3 | 0 |
| anonymous_1103 | 36 | 36 | 1 | True | 8 | 0 |
| anonymous_1104 | 17 | 17 | 1 | True | 2 | 0 |
| anonymous_1105 | 47 | 47 | 1 | True | 0 | 0 |
| anonymous_1106 | 191 | 191 | 1 | True | 14 | 0 |
| anonymous_1107 | 116 | 116 | 1 | True | 12 | 0 |
| anonymous_1108 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1109 | 904 | 904 | 2 | True | 51 | 0 |
| anonymous_1110 | 71 | 71 | 1 | True | 22 | 0 |
| anonymous_1111 | 474 | 474 | 1 | True | 66 | 0 |
| anonymous_1112 | 23 | 23 | 1 | True | 18 | 0 |
| anonymous_1113 | 47 | 47 | 1 | True | 32 | 0 |
| anonymous_1114 | 32 | 32 | 1 | True | 2 | 0 |
| anonymous_1115 | 127 | 127 | 1 | True | 11 | 0 |
| anonymous_1116 | 57 | 57 | 1 | True | 3 | 0 |
| anonymous_1117 | 72 | 72 | 1 | True | 24 | 0 |
| anonymous_1118 | 12 | 12 | 1 | True | 4 | 0 |
| anonymous_1119 | 112 | 112 | 1 | True | 45 | 0 |
| anonymous_1120 | 36 | 36 | 1 | True | 0 | 0 |
| anonymous_1121 | 60 | 60 | 1 | True | 5 | 0 |
| anonymous_1122 | 204 | 204 | 1 | True | 99 | 0 |
| anonymous_1123 | 218 | 218 | 1 | True | 24 | 0 |
| anonymous_1124 | 49 | 49 | 1 | True | 5 | 0 |
| anonymous_1125 | 94 | 94 | 1 | True | 14 | 0 |
| anonymous_1126 | 484 | 87 | 1 | True | 38 | 0 |
| anonymous_1127 | 157 | 157 | 1 | True | 14 | 0 |
| anonymous_1128 | 36 | 36 | 1 | True | 2 | 0 |
| anonymous_1129 | 391 | 391 | 1 | True | 6 | 0 |
| anonymous_1130 | 169 | 169 | 2 | True | 14 | 0 |
| anonymous_1131 | 170 | 170 | 1 | True | 17 | 0 |
| anonymous_1132 | 36 | 36 | 1 | True | 4 | 0 |
| anonymous_1133 | 257 | 257 | 1 | True | 22 | 0 |
| anonymous_1134 | 267 | 267 | 1 | True | 25 | 0 |
| anonymous_1135 | 157 | 157 | 1 | True | 12 | 0 |
| anonymous_1136 | 62 | 62 | 1 | True | 0 | 0 |
| anonymous_1137 | 76 | 76 | 1 | True | 3 | 0 |
| anonymous_1138 | 207 | 207 | 1 | True | 16 | 0 |
| anonymous_1139 | 76 | 76 | 1 | True | 23 | 0 |
| anonymous_1140 | 53 | 53 | 1 | True | 2 | 0 |
| anonymous_1141 | 139 | 139 | 1 | True | 13 | 0 |
| anonymous_1142 | 227 | 227 | 1 | True | 11 | 0 |
| anonymous_1143 | 126 | 126 | 1 | True | 11 | 0 |
| anonymous_1144 | 93 | 93 | 1 | True | 0 | 0 |
| anonymous_1145 | 116 | 116 | 1 | True | 0 | 0 |
| anonymous_1146 | 99 | 99 | 1 | True | 0 | 0 |
| anonymous_1147 | 61 | 61 | 1 | True | 0 | 0 |
| anonymous_1148 | 325 | 325 | 1 | True | 0 | 0 |
| anonymous_1149 | 457 | 457 | 1 | True | 0 | 0 |
| anonymous_1150 | 41 | 41 | 1 | True | 7 | 0 |
| anonymous_1151 | 239514 | 232 | 2 | True | 114137 | 0 |
| anonymous_1152 | 53 | 53 | 1 | True | 9 | 0 |
| anonymous_1153 | 319 | 319 | 1 | True | 235 | 0 |
| anonymous_1154 | 20 | 20 | 1 | True | 0 | 0 |
| anonymous_1155 | 98 | 98 | 1 | True | 152 | 0 |
| anonymous_1156 | 79 | 79 | 1 | True | 9 | 0 |
| anonymous_1157 | 206 | 206 | 1 | True | 11 | 0 |
| anonymous_1158 | 59 | 59 | 1 | True | 2 | 0 |
| anonymous_1159 | 365 | 365 | 1 | True | 30 | 0 |
| anonymous_1160 | 129 | 129 | 1 | True | 49 | 0 |
| anonymous_1161 | 85 | 85 | 1 | True | 36 | 0 |
| anonymous_1162 | 17 | 17 | 1 | True | 0 | 0 |
| anonymous_1163 | 111 | 111 | 1 | True | 0 | 0 |
| anonymous_1164 | 40 | 40 | 1 | True | 4 | 0 |
| anonymous_1165 | 82 | 82 | 1 | True | 0 | 0 |
| anonymous_1166 | 28 | 28 | 1 | True | 30 | 0 |
| anonymous_1167 | 5 | 5 | 1 | True | 15 | 0 |
| anonymous_1168 | 13 | 13 | 1 | True | 2 | 0 |
| anonymous_1169 | 46 | 46 | 1 | True | 0 | 0 |
| anonymous_1170 | 62 | 62 | 1 | True | 4 | 0 |
| anonymous_1171 | 51 | 51 | 2 | True | 1723 | 0 |
| anonymous_1172 | 84 | 84 | 1 | True | 0 | 0 |
| anonymous_1173 | 71 | 71 | 1 | True | 0 | 0 |
| anonymous_1174 | 221 | 221 | 1 | True | 0 | 0 |
| anonymous_1175 | 46 | 46 | 1 | True | 0 | 0 |
| anonymous_1176 | 100 | 100 | 1 | True | 4 | 0 |
| anonymous_1177 | 1193 | 1093 | 1 | True | 5 | 0 |
| anonymous_1178 | 85 | 85 | 1 | True | 11499 | 0 |
| anonymous_1179 | 534 | 534 | 1 | True | 24276 | 0 |
| anonymous_1180 | 37 | 37 | 1 | True | 144841 | 0 |
| anonymous_1181 | 21 | 21 | 1 | True | 434391 | 0 |
| anonymous_1182 | 49 | 49 | 1 | True | 20 | 0 |
| anonymous_1183 | 25 | 25 | 1 | True | 60 | 0 |
| anonymous_1184 | 247 | 247 | 1 | True | 200 | 0 |
| anonymous_1185 | 34 | 34 | 1 | True | 49 | 0 |
| anonymous_1186 | 40 | 40 | 1 | True | 24 | 0 |
| anonymous_1187 | 22 | 22 | 1 | True | 4 | 0 |
| anonymous_1188 | 5 | 5 | 1 | True | 106 | 0 |
| anonymous_1189 | 5 | 5 | 1 | True | 107 | 0 |
| anonymous_1190 | 577 | 577 | 1 | True | 11 | 0 |
| anonymous_1191 | 248 | 248 | 1 | True | 210 | 0 |
| anonymous_1192 | 190 | 190 | 1 | True | 18 | 0 |
| anonymous_1193 | 27 | 27 | 1 | True | 14 | 0 |
| anonymous_1194 | 26 | 26 | 1 | True | 14 | 0 |
| anonymous_1195 | 283 | 283 | 2 | True | 76 | 0 |
| anonymous_1196 | 146 | 146 | 1 | True | 779 | 0 |
| anonymous_1197 | 132 | 132 | 1 | True | 22 | 0 |
| anonymous_1198 | 134 | 134 | 1 | True | 21 | 0 |
| anonymous_1199 | 1247 | 1247 | 1 | True | 569 | 0 |
| anonymous_1200 | 701 | 701 | 1 | True | 25 | 0 |
| anonymous_1201 | 111 | 111 | 1 | True | 63 | 0 |
| anonymous_1202 | 60 | 60 | 1 | True | 46 | 0 |
| anonymous_1203 | 94 | 94 | 1 | True | 10 | 0 |
| anonymous_1204 | 8 | 8 | 1 | True | 1 | 0 |
| anonymous_1205 | 316 | 316 | 1 | True | 52 | 0 |
| anonymous_1206 | 19 | 19 | 1 | True | 3 | 0 |
| anonymous_1207 | 644 | 627 | 1 | True | 0 | 0 |
| anonymous_1208 | 277 | 277 | 1 | True | 581 | 0 |
| anonymous_1209 | 71 | 71 | 1 | True | 355852 | 0 |
| anonymous_1210 | 20 | 20 | 1 | True | 350 | 0 |
| anonymous_1211 | 156 | 156 | 2 | True | 112 | 0 |
| anonymous_1212 | 86 | 86 | 1 | True | 140 | 0 |
| anonymous_1213 | 105 | 105 | 1 | True | 3255 | 0 |
| anonymous_1214 | 86 | 86 | 1 | True | 135 | 0 |
| anonymous_1215 | 31 | 31 | 1 | True | 8 | 0 |
| anonymous_1216 | 41 | 41 | 1 | True | 289628 | 0 |
| anonymous_1217 | 35 | 35 | 1 | True | 37 | 0 |
| anonymous_1218 | 39 | 39 | 1 | True | 3166 | 0 |
| anonymous_1219 | 46 | 46 | 1 | True | 57 | 0 |
| anonymous_1220 | 130 | 130 | 1 | True | 130 | 0 |
| anonymous_1221 | 48 | 48 | 1 | True | 160 | 0 |
| anonymous_1222 | 39 | 39 | 1 | True | 54 | 0 |
| anonymous_1223 | 33 | 33 | 1 | True | 208 | 0 |
| anonymous_1224 | 39 | 39 | 1 | True | 208 | 0 |
| anonymous_1225 | 144 | 144 | 1 | True | 17 | 0 |
| anonymous_1226 | 1901 | 1901 | 1 | True | 0 | 0 |
| anonymous_1227 | 103 | 103 | 1 | True | 3498 | 0 |
| anonymous_1228 | 396 | 396 | 1 | True | 0 | 0 |
| anonymous_1229 | 211 | 211 | 1 | True | 0 | 0 |
| anonymous_1230 | 522 | 522 | 1 | True | 19312 | 0 |
| anonymous_1231 | 170 | 170 | 2 | True | 352 | 0 |
| anonymous_1232 | 458 | 458 | 1 | True | 144 | 0 |
| anonymous_1233 | 176 | 176 | 1 | True | 41 | 0 |
| anonymous_1234 | 662 | 662 | 1 | True | 569 | 0 |
| anonymous_1235 | 467 | 467 | 1 | True | 80 | 0 |
| anonymous_1236 | 223 | 223 | 1 | True | 0 | 0 |
| anonymous_1237 | 126 | 126 | 1 | True | 138 | 0 |
| anonymous_1238 | 328 | 328 | 1 | True | 15 | 0 |
| anonymous_1239 | 141 | 141 | 1 | True | 0 | 0 |
| anonymous_1240 | 92 | 92 | 1 | True | 542 | 0 |
| anonymous_1241 | 33 | 33 | 1 | True | 1 | 0 |
| anonymous_1242 | 149 | 149 | 1 | True | 38 | 0 |
| anonymous_1243 | 1410 | 1410 | 2 | True | 0 | 0 |
| anonymous_1244 | 69 | 69 | 1 | True | 9 | 0 |
| anonymous_1245 | 649 | 649 | 1 | True | 0 | 0 |
| anonymous_1246 | 507 | 507 | 1 | True | 17 | 0 |
| anonymous_1247 | 8 | 8 | 1 | True | 0 | 0 |
| anonymous_1248 | 37 | 37 | 1 | True | 229473 | 0 |
| anonymous_1249 | 29 | 29 | 1 | True | 246 | 0 |
| anonymous_1250 | 61 | 61 | 1 | True | 25924 | 0 |
| anonymous_1251 | 44 | 44 | 1 | True | 157 | 0 |
| anonymous_1252 | 1383 | 1383 | 1 | True | 265 | 0 |
| anonymous_1253 | 900 | 900 | 1 | True | 80 | 0 |
| anonymous_1254 | 171 | 171 | 2 | True | 48 | 0 |
| anonymous_1255 | 9 | 9 | 1 | True | 1 | 0 |
| anonymous_1256 | 41 | 41 | 1 | True | 81 | 0 |
| anonymous_1257 | 249 | 249 | 1 | True | 162 | 0 |
| anonymous_1258 | 162 | 162 | 1 | True | 3 | 0 |
| anonymous_1259 | 146 | 146 | 1 | True | 3479 | 0 |
| anonymous_1260 | 88 | 88 | 1 | True | 63 | 0 |
| anonymous_1261 | 79 | 79 | 1 | True | 4 | 0 |
| anonymous_1262 | 49 | 49 | 1 | True | 18 | 0 |
| anonymous_1263 | 60 | 60 | 1 | True | 472 | 0 |
| anonymous_1264 | 159 | 159 | 1 | True | 849 | 0 |
| anonymous_1265 | 94 | 94 | 1 | True | 4695 | 0 |
| anonymous_1266 | 577 | 577 | 1 | True | 15 | 0 |
| anonymous_1267 | 546 | 546 | 1 | True | 124 | 0 |
| anonymous_1268 | 116 | 116 | 1 | True | 6 | 0 |
| anonymous_1269 | 294 | 294 | 1 | True | 12 | 0 |
| anonymous_1270 | 288 | 288 | 1 | True | 29 | 0 |
| anonymous_1271 | 117 | 117 | 1 | True | 7 | 0 |
| anonymous_1272 | 1795 | 1795 | 2 | True | 939 | 0 |
| anonymous_1273 | 319 | 319 | 1 | True | 116 | 0 |
| anonymous_1274 | 448 | 448 | 1 | True | 240 | 0 |
| anonymous_1275 | 299 | 299 | 1 | True | 380 | 0 |
| anonymous_1276 | 299 | 299 | 1 | True | 2064 | 0 |
| anonymous_1277 | 94 | 94 | 1 | True | 3255 | 0 |
| anonymous_1278 | 39 | 39 | 1 | True | 0 | 0 |
| anonymous_1279 | 40 | 40 | 1 | True | 0 | 0 |
| anonymous_1280 | 23 | 23 | 1 | True | 12 | 0 |
| anonymous_1281 | 93 | 93 | 1 | True | 133 | 0 |
| anonymous_1282 | 492 | 492 | 1 | True | 4659 | 0 |
| anonymous_1283 | 905 | 905 | 1 | True | 1925 | 0 |
| anonymous_1284 | 1095 | 1095 | 2 | True | 1233 | 0 |
| anonymous_1285 | 951 | 951 | 1 | True | 172 | 0 |
| anonymous_1286 | 590 | 590 | 1 | True | 15068 | 0 |
| anonymous_1287 | 534 | 534 | 1 | True | 548 | 0 |
| anonymous_1288 | 81 | 81 | 1 | True | 4 | 0 |
| anonymous_1289 | 104 | 104 | 1 | True | 24 | 0 |
| anonymous_1290 | 106 | 106 | 1 | True | 12 | 0 |
| anonymous_1291 | 46 | 46 | 1 | True | 2 | 0 |
| anonymous_1292 | 84 | 84 | 1 | True | 14 | 0 |
| anonymous_1293 | 138 | 138 | 1 | True | 224 | 0 |
| anonymous_1294 | 207 | 207 | 1 | True | 1268 | 0 |
| anonymous_1295 | 118 | 118 | 1 | True | 324 | 0 |
| anonymous_1296 | 116 | 116 | 1 | True | 3832 | 0 |
| anonymous_1297 | 182 | 182 | 2 | True | 190 | 0 |
| anonymous_1298 | 96 | 96 | 1 | True | 190 | 0 |
| anonymous_1299 | 351 | 351 | 1 | True | 0 | 0 |
| anonymous_1300 | 1238 | 1238 | 1 | True | 52532 | 0 |
| anonymous_1301 | 462 | 462 | 1 | True | 827 | 0 |
| anonymous_1302 | 452 | 452 | 1 | True | 753 | 0 |
| anonymous_1303 | 454 | 454 | 1 | True | 1502 | 0 |
| anonymous_1304 | 458 | 458 | 1 | True | 1695 | 0 |
| anonymous_1305 | 1491 | 1491 | 2 | True | 54155 | 0 |
| anonymous_1306 | 989 | 989 | 1 | True | 4222 | 0 |
| anonymous_1307 | 223 | 223 | 1 | True | 15 | 0 |
| anonymous_1308 | 346 | 346 | 1 | True | 296 | 0 |
| anonymous_1309 | 555 | 555 | 1 | True | 1861 | 0 |
| anonymous_1310 | 32 | 32 | 1 | True | 0 | 0 |
| anonymous_1311 | 41 | 41 | 1 | True | 0 | 0 |
| anonymous_1312 | 369 | 369 | 1 | True | 165 | 0 |
| anonymous_1313 | 35 | 35 | 1 | True | 0 | 0 |
| anonymous_1314 | 764 | 764 | 2 | True | 0 | 0 |
| anonymous_1315 | 71 | 71 | 1 | True | 0 | 0 |
| anonymous_1316 | 42 | 42 | 1 | True | 0 | 0 |
| anonymous_1317 | 168 | 168 | 1 | True | 0 | 0 |
| anonymous_1318 | 48 | 48 | 1 | True | 0 | 0 |
| anonymous_1319 | 108 | 108 | 1 | True | 139347 | 0 |
| anonymous_1320 | 506 | 506 | 1 | True | 152071 | 0 |
| anonymous_1321 | 463 | 463 | 1 | True | 263450 | 0 |
| anonymous_1322 | 560 | 560 | 1 | True | 1059 | 0 |
| anonymous_1323 | 1035 | 1035 | 1 | True | 279371 | 0 |
| anonymous_1324 | 769 | 769 | 2 | True | 1836697 | 0 |
| anonymous_1325 | 417 | 417 | 1 | True | 1108880 | 0 |
| anonymous_1326 | 85 | 85 | 1 | True | 95 | 0 |
| anonymous_1327 | 325 | 325 | 1 | True | 3737 | 0 |
| anonymous_1328 | 209 | 209 | 1 | True | 44 | 0 |
| anonymous_1329 | 373 | 373 | 1 | True | 66 | 0 |
| anonymous_1330 | 58 | 58 | 1 | True | 0 | 0 |
| anonymous_1331 | 1697 | 52 | 1 | True | 0 | 0 |
| anonymous_1332 | 35 | 35 | 1 | True | 0 | 0 |
| anonymous_1333 | 610 | 610 | 1 | True | 0 | 0 |
| anonymous_1334 | 27 | 27 | 1 | True | 0 | 0 |
| anonymous_1335 | 319 | 319 | 1 | True | 9 | 0 |
| anonymous_1336 | 55756 | 142 | 2 | True | 25 | 0 |
| anonymous_1337 | 91 | 91 | 1 | True | 28 | 0 |
| anonymous_1338 | 48 | 48 | 1 | True | 4 | 0 |
| anonymous_1339 | 943 | 943 | 1 | True | 31 | 0 |
| anonymous_1340 | 25 | 25 | 1 | True | 7 | 0 |
| anonymous_1341 | 31 | 31 | 1 | True | 1 | 0 |
| anonymous_1342 | 97 | 97 | 1 | True | 13 | 0 |
| anonymous_1343 | 41 | 41 | 1 | True | 10 | 0 |
| anonymous_1344 | 41 | 41 | 1 | True | 12 | 0 |
| anonymous_1345 | 12 | 12 | 1 | True | 52 | 0 |
| anonymous_1346 | 116 | 116 | 1 | True | 158 | 0 |
| anonymous_1347 | 256 | 253 | 1 | True | 3180 | 0 |
| anonymous_1348 | 254 | 254 | 1 | True | 0 | 0 |
| anonymous_1349 | 249 | 249 | 1 | True | 9898 | 0 |
| anonymous_1350 | 129 | 129 | 1 | True | 0 | 0 |
| anonymous_1351 | 212 | 212 | 1 | True | 0 | 0 |
| anonymous_1352 | 131 | 131 | 1 | True | 0 | 0 |
| anonymous_1353 | 204 | 204 | 1 | True | 0 | 0 |
| anonymous_1354 | 123 | 123 | 1 | True | 0 | 0 |
| anonymous_1355 | 220 | 220 | 1 | True | 20 | 0 |
| anonymous_1356 | 1873 | 1864 | 2 | True | 317 | 0 |
| anonymous_1357 | 28 | 28 | 1 | True | 5 | 0 |
| anonymous_1358 | 19 | 19 | 1 | True | 0 | 0 |
| anonymous_1359 | 426 | 426 | 1 | True | 9 | 0 |
| anonymous_1360 | 67 | 67 | 1 | True | 2 | 0 |

## What this does and does not explain

The public capacity ladder and lifecycle tests show tighter small allocation capacities and recovery of freed backing. They do not recover a private allocator implementation. The 12 KiB minimum default stack is the same on both tested BIOSes. Kernel-image size, available-page counts and overlapping pool/cache counters are separate quantities. See [[Resident-Memory-Comparison]] for the retained reference checkpoint and new combined-tree results.
