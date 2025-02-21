# 測試ChatGPT辨識轉盤圖案的能力

<img src="https://github.com/user-attachments/assets/dbb93ae6-65ad-439e-9a7d-6c4008c762dc" width="50"/>

```mermaid
classDiagram
    class FRAMFileSystem
    style FRAMFileSystem fill:lime
    class FRAMFileSystem_Controller
    style FRAMFileSystem_Controller fill:lightgreen
    class LibStream
    style LibStream fill:lightcyan
    class IGSLIB_NativeAPI
    style IGSLIB_NativeAPI fill:cyan
    class Buram_NativeAPI
    style Buram_NativeAPI fill:lightcyan
    class Platform_NativeAPI
    style Platform_NativeAPI fill:lightcyan
    class VirtualFRAM
    style VirtualFRAM fill:lightpink

    class LibStream {
        -LibStream()
        +M23_Open()$ int
        +M23_Close()$ void
        +M23_Initialize(byte[], short)$ int
        +M23_Ask()$ int
        +M23_Shutdown()$ int
        +IGS_GetM23info(byte, byte[], short)$ int
        +IGS_M23Send(byte[], short, byte[], short)$ int
        +IGS_LoadFram()$ int
        +IGS_SyncFram()$ int
        +IGS_ReadRAM(int, int, byte[])$ int
        +IGS_WriteRAM(int, int, byte[])$ int
    }

    class FileSystemConfig {
        <<Enumeration>>
        +OPERATION_SUCCESS: int
        +FRAM_IS_NOT_LOAD: int
        +FRAM_NOT_ENOUGH_FREE_SPACE: int
        +FRAM_IS_WRITTING: int
        +FRAM_INTEGRITY_DAMAGED: int
        +FRAM_INVALID_ACCESS: int
        +FILE_ID_IS_EXISTED: int
        +FILE_ID_IS_NOT_EXISTED: int
        +ERROR_MSG_FRAM_IS_NOT_LOAD: string
        +ERROR_MSG_FRAM_NOT_ENOUGH_FREE_SPACE: string
        +ERROR_MSG_FRAM_IS_WRITTING: string
        +ERROR_MSG_FRAM_INTEGRITY_DAMAGED: string
        +ERROR_MSG_FILE_INVALID_ACCESS: string
        +ERROR_MSG_FILE_ID_IS_EXISTED: string
        +ERROR_MSG_FILE_ID_IS_NOT_EXISTED: string
        +GetErrorMessage(int): string
    }

    class M23FileSystemConfig {
        <<Enumeration>>
        +FRAM_DEVELOP_MODE: bool
        +virtualFRAMFile: string
        +SERIAL_NUMBER: byte[]
        +M23_TIME_OUT: short
        +CHECK_FRAM_LOAD_TIME: int
        +ERROR_MSG_M23_BACKUP_ERROR: string
        +ERROR_MSG_M23_LIBSTREAM_ERROR: string
        +ERROR_MSG_M23_FILE_SYSTEM_FORMAT: string
        +M23_BACKUP_FAILED: int
        +M23_LIBSTREAM_ERROR: int
        +M23_FILE_SYSTEM_FORMAT_ERROR: int
        +GetErrorMessage(int): string
    }
    class M01FileSystemConfig {
        <<Enumeration>>
        +DEVICE_FAIL: int
        +CRC_ERROR: int
        +INVALID_SIZE: int
        +GetErrorMessage(int): string
    }

    FileSystemConfig <|-- M23FileSystemConfig
    FileSystemConfig <|-- M01FileSystemConfig
    
    class VirtualFRAM {
        <<abstract>>
        #internal_buffer: byte[]
        #buffer_size: int
        +VirtualFRAM(int)
        #is_over_size(int, int): bool
        +GetSize(): int
        +ReadFRAM(int, int): byte[]
        +WriteFRAM(int, int, byte[]): bool
        +Clear(): void
        +IsDeviceFail(): bool
        +Load(): void
        +Save(): void
    }

    class IGSBaseFRAM {
        #content_ram_size: int
        #crc_length: int
        #vfram: VirtualFRAM
        #ContentRAM: byte[]
        +NoErrors: int
        +ErrorDeviceFail: int
        +ErrorSizeTooSmall: int
        +ErrorCRCFailed: int
        +ErrorInvalidSize: int
        #IntegrityCheckFailed: Action<byte[]>
        +CheckError(): int
        +Init(VirtualFRAM): void
        +SetIntegrityCheckFailedAction(Action<byte[]>): void
        +IGS_LoadFRAM(): int
        +IGS_SyncFRAM(): int
        +IGS_ReadRAM(int, int, byte[]): int
        +IGS_WriteRAM(int, int, byte[]): int
        +BreakIntegrity(): void
        #FRAM_CRC(byte[], int): void
        #FRAM_Check_CRC(byte[], int): bool
        #GetModbusCrc16(byte[], int): byte[]
    }

    class FRAMFileSystem_Module {
        <<interface>>
        +SetIntegrityCheckFailedAction(Action<byte[]>)
        +isFRAMLoaded(): bool
        +Open(): int
        +Close(): void
        +Load(): int
        +Sync(): int
        +Read(int, int, byte[]): int
        +Write(int, int, byte[]): int
        +GetFRAMRemainSize(): int
        +GetDeviceSize(): int
        +GetFileCount(): int
        +GetFileIDList(): List<byte>
        +GetFileSize(byte): ushort
        +GetFileIndex(byte): ushort
        +CheckFileIdIsExisted(ushort): bool
        +CreateFileTable(byte, ushort): void
        +DeleteFileTable(byte): void
        +ClearAllTable(): void
        +RelocateFiles(byte, byte[]): void
        +ReportError(int, string): void
        +BreakIntegrity(): void
        +GetWholeFRAMData(): byte[]
    }

    VirtualFRAM <|-- FileFRAM
    IGSBaseFRAM o-- VirtualFRAM
    
    class FRAMFileSystem {
        -_instance: FRAMFileSystem
        +Event_ErrorMessage: Action<string>
        +Event_ErrorCode: Action<int>
        +Instance: FRAMFileSystem$
        +GetWholeFRAMData(): byte[]
        +Init(): void
        +isFRAMLoaded(): bool
        +GetFileCount(): int
        +GetFileList(): List<int>
        +GetFRAMRemainSize(): int
        +GetFileSize(byte): int
        +FRAMReadFile(byte): byte[]
        +FRAMWriteFile(byte, byte[]): void
        +FRAMCreateFile(byte, ushort): void
        +FRAMDeleteFile(byte): void
        +FRAMAllFileClear(): void
        +SetIntegrityCheckFailedAction(Action<byte[]>): void
    }

    class M23_Module {
        -_FRAMIsLoad: bool
        -FileCount: ushort
        -FileID: List<byte>
        -FileSize: List<ushort>
        -config: M23FileSystemConfig
        -fram: LibStreamDevMode
        -ff: FileFRAM
        +GetWholeFRAMData(): byte[]
        +SetIntegrityCheckFailedAction(Action<byte[]>): void
        +isFRAMLoaded(): bool
        +GetDeviceSize(): int
        -remap_to_config_error(int): int
        +Open(): int
        +Close(): void
        +Load(): int
    }

    class LibStreamDevMode {
        +ErrorBackupFailed: int
        +CheckError(): int
        +Init(VirtualFRAM): void
        +IGS_LoadFRAM(): int
        +IGS_SyncFRAM(): int
    }

    class M01_Module {
        -fram_loaded: bool
        -FileCount: ushort
        -FileID: List<byte>
        -FileSize: List<ushort>
        -m01vf: M01_FRAM
        -fram: IGSBaseFRAM
        -config: M01FileSystemConfig
        +GetWholeFRAMData(): byte[]
        +SetIntegrityCheckFailedAction(Action<byte[]>): void
        -remap_config_error_code(int): int
        +isFRAMLoaded(): bool
        +Open(): int
        +Close(): void
        +Load(): int
    }

    FRAMFileSystem_Module <|.. M23_Module
    FRAMFileSystem_Module <|.. M01_Module
    IGSBaseFRAM <|-- LibStreamDevMode
    M23_Module o-- LibStreamDevMode
    M01_Module o-- M01_FRAM
    FRAMFileSystem o-- FRAMFileSystem_Module

    class M23FileSystemDefine {
        +FRAM_SIZE$ int
        +FRAM_CHECKSUM_SIZE$ int
        +FRAM_CHECKSUM_INDEX$ int
        +FRAM_FILE_SYSTEM_VOLUME$ int
        +SIZE_OF_FILE_COUNT$ int
        +FRAM_FILE_COUNT_INDEX$ int
        +SIZE_OF_FILE_ID$ int
        +SIZE_OF_FILE_SIZE$ int
        +SIZE_OF_EACH_FILE_TABLE$ int
    }

    class FileFRAM {
        -file_path: string
        +FileFRAM(int)
        +IsDeviceFail(): bool
        +SetFilePath(string): void
        +Load(): void
        +Save(): void
    }

    class FRAMFileSystem_Controller {
        -module: FRAMFileSystem_Module
        -config: FileSystemConfig
        -_Instance: FRAMFileSystem_Controller
        -QueueManager: WriteQueueManager
        -ViewInstance: FRAMFileSystem
        -ErrorCodeQueue: Queue<int>
        -ErrorMsgQueue: Queue<string>
        -LoadFRAMCount: int
        +Instance: FRAMFileSystem_Controller$
        +GetWholeFRAMData(): byte[]
        +GetConfig(): FileSystemConfig
        +BreakIntegrity(): void
        -FRAMFileSystem_Controller()
    }

    VirtualFRAM <|-- FileFRAM
    FRAMFileSystem_Controller o-- FRAMFileSystem_Module
    FRAMFileSystem_Controller o-- FileSystemConfig
    M23_Module ..> M23FileSystemDefine
    FRAMFileSystem_Controller --> FRAMFileSystem

    class M01_FRAM {
        -lastSaveTime: DateTime
        -device_number: int
        -platform_name: string
        -device_fail: bool
        +M01_FRAM(int)
        +Open(string): bool
        +Clear(): void
        +IsDeviceFail(): bool
        +Load(): void
        +Save(): void
    }

    VirtualFRAM <|-- M01_FRAM
    M01_Module o-- M01_FRAM
    
    class IGSLIB_NativeAPI {
        +Buram_NativeAPI Buram
        +Platform_NativeAPI Platform
        +M23_Open()$ int
        +M23_Close()$ void
        +M23_Initialize(byte[], short)$ int
        +M23_Ask()$ int
        +M23_Shutdown()$ int
        +IGS_GetM23info(byte, byte[], short)$ int
        +IGS_M23Send(byte[], short, byte[], short)$ int
        +IGS_LoadFram()$ int
        +IGS_SyncFram()$ int
        +IGS_ReadRAM(int, int, byte[])$ int
        +IGS_WriteRAM(int, int, byte[])$ int
    }

    class Platform_NativeAPI {
        -inited: bool
        +init(string)$ int
    }

    class Buram_NativeAPI {
        +get_size(int, out int)$ int
        +get_data(int, int, ref byte[])$ int
        +set_data(int, int, byte[])$ int
        +sync(int)$ int
        +clear(int)$ int
        +get_error(int, out int)$ int
    }

    IGSLIB_NativeAPI o-- Platform_NativeAPI
    IGSLIB_NativeAPI o-- Buram_NativeAPI 
    M01_FRAM ..> Buram_NativeAPI
    M01_FRAM ..> Platform_NativeAPI
    LibStream ..> IGSLIB_NativeAPI
```
