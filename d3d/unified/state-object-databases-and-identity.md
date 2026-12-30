<a id="state-object-databases-and-identity"></a>

# State object databases and application identity

A [state object database (SODB)](#database-format) is a [SQLite](https://sqlite.org/) database
that stores pipeline state and state object creation inputs, including their shader bytecode.

<a id="database-inputs"></a>

## Database inputs and reconstruction

Offline compilation uses these inputs to create a precompiled shader database (PSDB). The application can also use them to create objects missing from the cache.

| Pipeline object type | Notes |
|--------|-------|
|Raytracing and work graph|Serialize full state object desc including DXIL shaders|
|Graphics and compute programs|Serialize each program including DXIL shaders|
|Pipeline State Object|Serialize full pipeline state desc including DXIL shaders|

Storing a description does not validate the stored input against driver-reported capabilities.

| Input being restored | Creation contract |
| --- | --- |
| Graphics, compute and stream pipeline state objects (PSOs) | [`CreateGraphicsPipelineState`](pipeline-state.md#id3d12device-creategraphicspipelinestate), [`CreateComputePipelineState`](pipeline-state.md#id3d12device-createcomputepipelinestate), and [`CreatePipelineState`](pipeline-state.md#id3d12device2-createpipelinestate) for [pipeline state streams](pipeline-state.md#streams) |
| State objects, collections and associations | [`CreateStateObject`](state-objects.md#createstateobject), [generic programs](state-objects.md#generic-programs), [subobject associations](state-objects.md#subobject-association-behavior) and [existing collections](state-objects.md#d3d12_existing_collection_desc) |
| State object additions and growth parent | [`AddToStateObject`](state-objects.md#addtostateobject) |
| Serialized root signature contents, creation and association | [Root signatures](binding.md#root-signatures), [serialization](binding.md#d3d12serializeversionedrootsignature), [root signature creation](binding.md#id3d12device-createrootsignature), and [state object root signature associations](state-objects.md#root-binding) |

The database stores shader bytecode and serialized root signatures as opaque blobs.

<a id="keys-and-versions"></a>

### Keys, object versions and dependency graphs

A group key is an opaque sequence of bytes and its byte count. Within a database, each group key identifies one pipeline state or state object description and one 32-bit version. The database also identifies the stored description by a content key. Several group keys can name the same description with different versions.

For a state object addition, the database stores the new subobjects and a key identifying the previously stored parent. Reconstruction requires both. Existing collections are [other dependencies](#id3d12stateobjectdatabase1-getstateobjectdependencies) identified by key, together with the selected exports.

The application can choose a group key independently of the description. When the description for a given key changes across revised databases, update the version. For example, this allows a shader to change without modifying the calling code that references it by key. The version matches the inputs to [a group of precompiled binaries](offline-compilation.md#compiler-group-keys) in a PSDB, which also stores only one version per group key.

Storing the same group key, version and description again returns `S_OK`. The database compares canonical descriptions rather than pointer values or raw input buffers. If the version, description or object kind differs, the method returns `DXGI_ERROR_ALREADY_EXISTS` and leaves the existing entry unchanged.

[`StorePipelineStateDesc1`](#id3d12stateobjectdatabase1-storepipelinestatedesc1) and [`StoreStateObjectDesc1`](#id3d12stateobjectdatabase1-storestateobjectdesc1) store a description and its group mappings together. With no explicit groups, the database uses the content key as a group key with version zero. If any mapping conflicts, the database rolls back the changes made by this store, including any earlier mappings in the same call. An enclosing transaction remains active.

<a id="d3d12_database_group_key"></a>

### D3D12_DATABASE_GROUP_KEY

```cpp
typedef struct D3D12_DATABASE_GROUP_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_GROUP_KEY;
```

#### Members

`pKey`

The opaque bytes identifying a group and its versioned mapping.

`KeySize`

The size of `pKey` in bytes.

<a id="d3d12_database_pipeline_state_key"></a>

### D3D12_DATABASE_PIPELINE_STATE_KEY

```cpp
typedef struct D3D12_DATABASE_PIPELINE_STATE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_PIPELINE_STATE_KEY;
```

#### Members

`pKey`

The opaque bytes identifying a stored pipeline state description.

`KeySize`

The size of `pKey` in bytes.

<a id="d3d12_database_state_object_key"></a>

### D3D12_DATABASE_STATE_OBJECT_KEY

```cpp
typedef struct D3D12_DATABASE_STATE_OBJECT_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_STATE_OBJECT_KEY;
```

#### Members

`pKey`

The opaque bytes identifying a stored state object description.

`KeySize`

The size of `pKey` in bytes.

<a id="d3d12_database_root_signature_key"></a>

### D3D12_DATABASE_ROOT_SIGNATURE_KEY

```cpp
typedef struct D3D12_DATABASE_ROOT_SIGNATURE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_DATABASE_ROOT_SIGNATURE_KEY;
```

#### Members

`pKey`

The opaque bytes identifying a stored root signature.

`KeySize`

The size of `pKey` in bytes.

<a id="application-metadata"></a>

## Application metadata and identity

Metadata to identify an application.  Information may be used to select an application specific compiler profile when compiling.

<a id="d3d12_version_number"></a>

### D3D12_VERSION_NUMBER

```cpp
typedef union D3D12_VERSION_NUMBER
{
    UINT64 Version;
    struct D3D12_VERSION_NUMBER_COMPONENTS {
        UINT16 Revision;
        UINT16 Build;
        UINT16 Minor;
        UINT16 Major;
    } Components;
    UINT16 VersionParts[4];
} D3D12_VERSION_NUMBER;
```

Describes a version number.  Used to describe the version of the compiler, application profiles, application versions, and engine versions.

#### Members

`Version`

A 64-bit encoding of four 16-bit values to define a four-part version as X.X.X.X. The most significant 16 bits are the first number, the next most significant bits are the second, etc.

`Components`

`Major`, `Minor`, `Build` and `Revision` name the four parts of `Version`. For example, `D3D12_MAKE_VERSION_NUMBER(1, 93, 1, 0)` packs version 1.93.1.0 into a `UINT64`.

`VersionParts`

A 16-bit array representation of the version number.

Use `D3D12_VERSION_PART_MAJOR`, `D3D12_VERSION_PART_MINOR`, `D3D12_VERSION_PART_BUILD` and `D3D12_VERSION_PART_REVISION` to index the corresponding parts.

`VersionParts` overlays `Version`. On the Windows little-endian ABI, `VersionParts[0]` is the least significant 16 bits (revision), `[1]` is build, `[2]` is minor and `[3]` is major. Thus version 1.93.1.0 has `Version == 0x0001005D00010000` and array elements `{0, 1, 93, 1}`. Version 4.3.0.0 has `Version == 0x0004000300000000` and elements `{0, 0, 3, 4}`. Use a 64-bit unsigned value to shift and combine the four `UINT16` components.

The [shader cache ABI query](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
uses this same type for compiler and application profile versions.

<a id="d3d12_application_desc"></a>

### D3D12_APPLICATION_DESC

```cpp
typedef struct D3D12_APPLICATION_DESC
{
    LPCWSTR pExeFilename;
    LPCWSTR pName;
    D3D12_VERSION_NUMBER Version;
    LPCWSTR pEngineName;
    D3D12_VERSION_NUMBER EngineVersion;
} D3D12_APPLICATION_DESC;
```

#### Members

`pExeFilename`

Main application executable name including its extension, for example `Code.exe`. The filename must be null-terminated when supplied. [`SetApplicationDesc`](#id3d12stateobjectdatabase-setapplicationdesc) and [`SetApplicationDesc1`](#id3d12stateobjectdatabase1-setapplicationdesc1) require a nonnull, nonempty filename. If the filename is null, [`SetApplicationIdentity`](#id3d12applicationidentity-setapplicationidentity) uses the filename from the resolved path of the current executable.

`pName`

Application title, for example `Microsoft Visual Studio Code`. When supplying a description to `SetApplicationDesc`, `SetApplicationDesc1` or `SetApplicationIdentity`, the application must supply a nonnull, nonempty, null-terminated name.

[`Version`](#d3d12_version_number)

Required 64-bit application version.

`pEngineName`

The name of the game engine used.  Example "Godot", "Unity", "Unreal Engine", etc.  This parameter is optional, but should be provided whenever possible and must be null terminated.  Use `nullptr` to indicate not applicable.

[`EngineVersion`](#d3d12_version_number)

Engine version. `SetApplicationDesc` requires an engine version when `pEngineName` is nonnull. `SetApplicationIdentity` requires zero when `pEngineName` is null.

#### Remarks

Shader cache registration uses its own [D3D_SHADER_CACHE_APPLICATION_DESC and D3D_VERSION_NUMBER](shader-cache-registration.md#registration-abi) ABI declarations. [RegisterApplication](shader-cache-registration.md#id3dshadercacheinstaller-registerapplication) distinguishes its full executable lookup path from the stable identifying filename in its metadata. Those catalog inputs are separate from the version-4 `AppId` passed to `SetApplicationIdentity`.

Unlike `SetApplicationIdentity`, [`GetApplicationProfileVersion`](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion) does not substitute the current executable's filename for a null `pExeFilename`.

The member `pExeFilename` is used to help uniquely identify an application, but SODBs and PSDBs generated with this value may be used from other executables within the same application. For usermode drivers and the D3D12 runtime, this value is not guaranteed to match the host executable.

An application may have multiple SODBs, but the application information must be identical between them.

[`SetApplicationDesc`](#id3d12stateobjectdatabase-setapplicationdesc) stores only the description. [`SetApplicationDesc1`](#id3d12stateobjectdatabase1-setapplicationdesc1) also accepts an application identifier.

<a id="application-identity-configuration"></a>

## Application identity configuration

<a id="id3d12applicationidentity-setapplicationidentity"></a>

### ID3D12ApplicationIdentity::SetApplicationIdentity

#### Declaration

```cpp
HRESULT SetApplicationIdentity(const D3D12_APPLICATION_DESC* pDesc, REFGUID AppId);
```

#### Behavior

Sets or resets application identity in the global or factory configuration from
which this interface was retrieved. The configured identity applies to subsequent
device creation in that configuration's scope.

Use `CLSID_D3D12ApplicationIdentity` with
[`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface) for the
global default identity used in subsequent device creation. Use
[`ID3D12DeviceFactory::GetConfigurationInterface`](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface)
with the same class identifier for a factory's identity configuration.
Both expose `ID3D12ApplicationIdentity`, derived from `IUnknown`.

Set the application identity before creating the device. The configuration copies the input strings and values during the call. Later changes do not affect existing devices. A factory retains its snapshot when the global identity changes. See [factory snapshot rules](devices-and-capabilities.md#id3d12devicefactory-initializefromglobalstate) and [ApplyToGlobalState](devices-and-capabilities.md#id3d12devicefactory-applytoglobalstate).

#### Parameters

[`pDesc`](#d3d12_application_desc)

[in] The application description to set. For a non-reset call this pointer and its referenced strings must be valid and readable for the duration of the call.

`AppId`

[in] A version 4 universally unique identifier generated for the app that is
self-identifying. It must not be `GUID_NULL` when `pDesc` is nonnull.

To reset the [application identity](runtime-cache-discovery.md#effective-identity), pass `nullptr` for `pDesc` and `GUID_NULL` for `AppId`.

#### Return values

The method returns `S_OK` on success, including a reset. It returns `E_INVALIDARG` if `pDesc` is null and `AppId` differs from `GUID_NULL`, or if `pDesc` is non-null and `AppId` is `GUID_NULL`. If the runtime cannot resolve a missing filename from the executable path, it returns the resulting error. On `E_OUTOFMEMORY`, the configuration may have changed.

<a id="database-capture-configuration"></a>

## Database capture configuration

<a id="id3d12stateobjectdatabasecapture-enablecapture"></a>

### ID3D12StateObjectDatabaseCapture::EnableCapture

#### Declaration

```cpp
void EnableCapture(BOOL Enable, LPCWSTR pDatabaseFile);
```

#### Behavior

Configures capture of pipeline state and state object descriptions for subsequently created devices. Request `ID3D12StateObjectDatabaseCapture` with `CLSID_D3D12StateObjectDatabaseCapture` through [D3D12GetInterface](devices-and-capabilities.md#d3d12getinterface) for the global configuration or [GetConfigurationInterface](devices-and-capabilities.md#id3d12devicefactory-getconfigurationinterface) for a device factory.

If D3DConfig enables capture, its settings take precedence over the API request. GPU-based validation prevents database capture. If the device cannot initialize the database, it disables capture.

When capture starts, a device with a resolved application description supplies the description and application identifier to [SetApplicationDesc1](#id3d12stateobjectdatabase1-setapplicationdesc1).

During capture, the runtime calls [StorePipelineStateDesc1](#id3d12stateobjectdatabase1-storepipelinestatedesc1) after successful pipeline state creation or a successful [pipeline library](shader-delivery-and-caching.md#pipeline-libraries) load. It calls [StoreStateObjectDesc1](#id3d12stateobjectdatabase1-storestateobjectdesc1) for a state object returned by [CreateStateObject](state-objects.md#createstateobject) or [AddToStateObject](state-objects.md#addtostateobject). Both stores use zero explicit group keys. A failed store does not change the result of the creation, addition or load.

#### Parameters

`Enable`

[in] Set to `TRUE` to request capture or `FALSE` to disable this request. The initial value is `FALSE`.

`pDatabaseFile`

[in, optional] The configuration copies this path. A null pointer or an empty string selects a file alongside the executable with the executable’s extension replaced by `.sodb`.

<a id="database-factory"></a>

## Database factory and files

The runtime creates new databases using [schema version 3](#database-format). It opens version 2 databases read-only without upgrading them. Opening a version 2 database for writing upgrades it to version 3.

The upgrade converts parent and existing collection references from group keys to state object keys. If a reference has no matching state object group, the open fails with `DXGI_ERROR_CACHE_CORRUPT` and the database remains at version 2.

`ID3D12StateObjectDatabaseFactory` and `ID3D12StateObjectDatabase` derive from
`IUnknown`. Retrieve the factory with
[`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface), passing
`CLSID_D3D12StateObjectFactory` and the
`ID3D12StateObjectDatabaseFactory` interface identifier.

`ID3D12StateObjectDatabaseFactory1` derives from `ID3D12StateObjectDatabaseFactory`. The same `CLSID_D3D12StateObjectFactory` object supports both interfaces. [D3D12CompilerGetInterface](offline-compilation.md#d3d12compilergetinterface) also accepts this class identifier and either interface identifier.

`ID3D12StateObjectDatabase1` derives from `ID3D12StateObjectDatabase`. An application can obtain it by calling `QueryInterface` on the database returned by [CreateStateObjectDatabaseFromFile](#id3d12stateobjectdatabasefactory-createstateobjectdatabasefromfile).

The database stays open for the lifetime of the database object. After creation, the caller can release its factory reference and filename buffer.

Opening a database can fail if a required file is missing, access is denied, the database is corrupt or its format is unsupported. Invalid flags, unsupported interfaces and allocation failures also cause the method to return a failing `HRESULT`.

<a id="d3d12_state_object_database_flags"></a>

### D3D12_STATE_OBJECT_DATABASE_FLAGS

```cpp
typedef enum D3D12_STATE_OBJECT_DATABASE_FLAGS
{
    D3D12_STATE_OBJECT_DATABASE_FLAG_NONE = 0x0,
    D3D12_STATE_OBJECT_DATABASE_FLAG_READ_ONLY = 0x1,
} D3D12_STATE_OBJECT_DATABASE_FLAGS;
```

`D3D12_STATE_OBJECT_DATABASE_FLAG_NONE` requests a writable database: create a
new database file or open an existing valid database.
`D3D12_STATE_OBJECT_DATABASE_FLAG_READ_ONLY` opens an existing valid database
for reading. It must not create or update the database. Unsupported flag bits
are invalid.

<a id="d3d12_journal_mode"></a>

### D3D12_JOURNAL_MODE

```cpp
typedef enum D3D12_JOURNAL_MODE
{
    D3D12_JOURNAL_MODE_DEFAULT = 0,
    D3D12_JOURNAL_MODE_DELETE = 1,
    D3D12_JOURNAL_MODE_WAL = 2,
} D3D12_JOURNAL_MODE;
```

#### Constants

`D3D12_JOURNAL_MODE_DEFAULT`

Leave the journal mode unchanged.

`D3D12_JOURNAL_MODE_DELETE`

Use a rollback journal that the database deletes on commit.

`D3D12_JOURNAL_MODE_WAL`

Use write-ahead logging (WAL). Commits append changes to the log. A checkpoint transfers committed changes to the database file.

<a id="d3d12_state_object_database_desc"></a>

### D3D12_STATE_OBJECT_DATABASE_DESC

```cpp
typedef struct D3D12_STATE_OBJECT_DATABASE_DESC
{
    D3D12_STATE_OBJECT_DATABASE_FLAGS Flags;
    D3D12_JOURNAL_MODE JournalMode;
    UINT BusyTimeoutMs;
} D3D12_STATE_OBJECT_DATABASE_DESC;
```

#### Members

[`Flags`](#d3d12_state_object_database_flags)

Selects writable or read-only access.

[`JournalMode`](#d3d12_journal_mode)

Requested journal mode. For read-only access the application must specify `D3D12_JOURNAL_MODE_DEFAULT`.

`BusyTimeoutMs`

The timeout in milliseconds for waiting on database locks. Zero disables the busy handler.

<a id="id3d12stateobjectdatabasefactory-createstateobjectdatabasefromfile"></a>

### ID3D12StateObjectDatabaseFactory::CreateStateObjectDatabaseFromFile

#### Declaration

```cpp
HRESULT CreateStateObjectDatabaseFromFile( LPCWSTR pDatabaseFile, D3D12_STATE_OBJECT_DATABASE_FLAGS flags, REFIID riid, void** ppvStateObjectDatabase );
```

#### Behavior

Creates or opens a state object database file in the selected access mode.

#### Parameters

`pDatabaseFile`

[in] Required pointer to a valid null-terminated wide character database filename.
The filename buffer must remain readable for the duration of the call.

[`flags`](#d3d12_state_object_database_flags)

[in] Selects the file access mode.

`riid`

[in] Identifies the requested supported interface on the returned database.

`ppvStateObjectDatabase`

[out] Required writable pointer to receive the requested COM interface. On success,
the caller owns that interface reference and releases it under the usual COM
rules.

#### Return values

The method returns `S_OK` on success or `E_NOINTERFACE` for an unsupported interface. On failure, the output may be uninitialized. See [Database factory and files](#database-factory) for other opening failures.

<a id="id3d12stateobjectdatabasefactory1-createstateobjectdatabasefromfile1"></a>

### ID3D12StateObjectDatabaseFactory1::CreateStateObjectDatabaseFromFile1

#### Declaration

```cpp
HRESULT CreateStateObjectDatabaseFromFile1(
    LPCWSTR pDatabaseFile,
    const D3D12_STATE_OBJECT_DATABASE_DESC* pDesc,
    ID3D12InfoQueue* pInfoQueue,
    REFIID riid,
    void** ppvStateObjectDatabase);
```

#### Behavior

Creates or opens a state object database with explicit journal and timeout settings.

#### Parameters

`pDatabaseFile`

[in] The null-terminated path of the database file. A writable open can create the file. A read-only open requires an existing database.

[`pDesc`](#d3d12_state_object_database_desc)

[in] The required access, journal and timeout settings.

[`pInfoQueue`](diagnostics.md#debug-messages)

[in, optional] The database retains a reference to this queue and uses it for `D3D12_MESSAGE_CATEGORY_STATE_OBJECT_DATABASE` messages, including diagnostics during opening.

`riid`

[in] The interface identifier requested for the database, such as `IID_ID3D12StateObjectDatabase1`.

`ppvStateObjectDatabase`

[out] Receives the requested interface on success. The caller owns the returned reference.

#### Return values

The method returns `S_OK` on success. It returns `E_INVALIDARG` for a null description, invalid flags or a nondefault journal mode with read-only access. It returns `E_NOINTERFACE` for an unsupported database interface.

If a writable open obtains only read access, the method returns `DXGI_ERROR_ACCESS_DENIED`. The runtime sends `D3D12_MESSAGE_ID_SODB_DATABASE_OPENED_READ_ONLY` with error severity to the supplied queue.

The method returns `DXGI_ERROR_CACHE_CORRUPT` for an incorrect [`PRAGMA application_id`](#published-sql-schema) or an unsupported schema version. It returns `DXGI_ERROR_UNSUPPORTED` for an unrecognized feature with a [reject policy](#enumeration-and-dependencies). Other file and allocation failures produce a failing `HRESULT`.

<a id="reconstruction-callbacks"></a>

## Reconstruction callbacks

The database invokes callbacks synchronously. The caller must keep the callbacks, input key bytes and optional `pContext` valid until the method returns. The database may pass the caller’s original key to the callback.

The application must not free storage supplied by the database. To keep a description, the data it references, or a parent key after the callback returns, copy it before returning.

For `ID3D12StateObjectDatabase1`, the same lifetime applies to key bytes and group and version arrays supplied by the database.

<a id="database-metadata-methods"></a>

## Database metadata methods

<a id="id3d12stateobjectdatabase-setapplicationdesc"></a>

### ID3D12StateObjectDatabase::SetApplicationDesc

#### Declaration

```cpp
HRESULT SetApplicationDesc( const D3D12_APPLICATION_DESC* pApplicationDesc);
```

#### Behavior

Set or update the Application Desc stored in the database.  This should be updated whenever the application version or engine version changes.

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

[in] Required readable pointer to the application description to store in the
database. Its referenced strings must remain readable for the duration of the
call.

#### Return values

The method copies the description and its strings during the call and returns `S_OK` on success. It returns `E_INVALIDARG` if `pApplicationDesc` is null or if `pExeFilename` or `pName` is null or empty. It returns `DXGI_ERROR_ACCESS_DENIED` for a read-only database.

<a id="d3d12applicationdescfunc"></a>

### D3D12ApplicationDescFunc

#### Declaration

```cpp
typedef void(__stdcall* D3D12ApplicationDescFunc) (
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    void* pContext
    );
```

#### Behavior

[`GetApplicationDesc`](#id3d12stateobjectdatabase-getapplicationdesc) calls this function with the stored application description. The description and its strings are valid [only during the callback](#reconstruction-callbacks).

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

[in] Describes the target application and version.

`pContext`

[in, out, optional] A caller-owned context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

<a id="id3d12stateobjectdatabase-getapplicationdesc"></a>

### ID3D12StateObjectDatabase::GetApplicationDesc

#### Declaration

```cpp
HRESULT GetApplicationDesc( D3D12ApplicationDescFunc CallbackFunc, void* pContext);
```

#### Behavior

Retrieves the `D3D12_APPLICATION_DESC` from the database.

#### Parameters

[`CallbackFunc`](#d3d12applicationdescfunc)

[in] The application must supply a non-null callback that receives the stored application description.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` after invoking `CallbackFunc` with the stored metadata and caller-supplied `pContext`. If no metadata is stored, the method returns `DXGI_ERROR_NOT_FOUND`. It returns `E_INVALIDARG` for a null callback.

<a id="id3d12stateobjectdatabase1-setapplicationdesc1"></a>

### ID3D12StateObjectDatabase1::SetApplicationDesc1

#### Declaration

```cpp
HRESULT SetApplicationDesc1(
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    REFGUID AppId);
```

#### Behavior

Sets or updates the application description in a writable database. [Schema version 3](#database-format) also stores the application identifier.

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

[in] The description to store. `pExeFilename` and `pName` must point to nonempty strings.

`AppId`

[in] The application identifier. Use `GUID_NULL` for no identifier.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for a null description or a missing or empty required string, or `DXGI_ERROR_ACCESS_DENIED` for a read-only database.

<a id="d3d12applicationdescfunc1"></a>

### D3D12ApplicationDescFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12ApplicationDescFunc1) (
    const D3D12_APPLICATION_DESC* pApplicationDesc,
    REFGUID AppId,
    void* pContext
    );
```

#### Behavior

`GetApplicationDesc1` calls this function with the stored application metadata.

#### Parameters

[`pApplicationDesc`](#d3d12_application_desc)

[in] The stored application description.

`AppId`

[in] The stored application identifier, or `GUID_NULL` when no identifier is recorded.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

<a id="id3d12stateobjectdatabase1-getapplicationdesc1"></a>

### ID3D12StateObjectDatabase1::GetApplicationDesc1

#### Declaration

```cpp
HRESULT GetApplicationDesc1(
    D3D12ApplicationDescFunc1 CallbackFunc,
    void* pContext);
```

#### Behavior

Retrieves the application description and identifier together. If the stored description has no identifier, the method passes `GUID_NULL` to the callback. This includes descriptions written by [`SetApplicationDesc`](#id3d12stateobjectdatabase-setapplicationdesc) and those read from version 2 databases.

#### Parameters

[`CallbackFunc`](#d3d12applicationdescfunc1)

[in] The application must supply a non-null callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` for a null callback. If no description is stored, the method returns `DXGI_ERROR_NOT_FOUND` without calling the callback.

<a id="storage-only-forms"></a>

## Driver-independent description forms

To store a description without live object pointers, replace [root signature](binding.md#root-signatures) pointers with serialized root signatures and existing collection pointers with database keys. A lookup can return these forms without converting them to live objects. Unlike serialized root signatures, references to existing collections by key are specific to database storage.

The database setters also accept live root signatures. The database obtains the serialized container through [`ID3D12RootSignature1::GetSerializedData`](binding.md#api-id3d12rootsignature1-getserializeddata).

| Storage location | Tag | Payload |
| --- | --- | --- |
| Pipeline state stream | `D3D12_PIPELINE_STATE_SUBOBJECT_TYPE_SERIALIZED_ROOT_SIGNATURE = 29` | [`D3D12_SERIALIZED_ROOT_SIGNATURE_DESC`](#d3d12_serialized_root_signature_desc) |
| State object global root signature | `D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE = 31` | [`D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE`](#d3d12_global_serialized_root_signature) |
| State object local root signature | `D3D12_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE = 32` | [`D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE`](#d3d12_local_serialized_root_signature) |
| State object existing collection | `D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY = 36` | [`D3D12_EXISTING_COLLECTION_BY_KEY_DESC`](#d3d12_existing_collection_by_key_desc) |

For offline compilation, the application can serialize a root signature with [`D3D12CompilerSerializeVersionedRootSignature`](offline-compilation.md#d3d12compilerserializeversionedrootsignature).

The database omits the [PSDB session and its flags](shader-delivery-and-caching.md#psdb-subobject) from stored pipeline state and state object descriptions. It also omits the [cached PSO blob](shader-delivery-and-caching.md#cached-pso-blobs) from a stored pipeline state stream.

<a id="d3d12_serialized_root_signature_desc"></a>

### D3D12_SERIALIZED_ROOT_SIGNATURE_DESC

```cpp
typedef struct D3D12_SERIALIZED_ROOT_SIGNATURE_DESC
{
    const void* pSerializedBlob;
    SIZE_T SerializedBlobSizeInBytes;
} D3D12_SERIALIZED_ROOT_SIGNATURE_DESC;
```

<a id="d3d12_global_serialized_root_signature"></a>

### D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE

```cpp
typedef struct D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE
{
    D3D12_SERIALIZED_ROOT_SIGNATURE_DESC Desc;
} D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE;
```

<a id="d3d12_local_serialized_root_signature"></a>

### D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE

```cpp
typedef struct D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE
{
    D3D12_SERIALIZED_ROOT_SIGNATURE_DESC Desc;
} D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE;
```

<a id="d3d12_existing_collection_by_key_desc"></a>

### D3D12_EXISTING_COLLECTION_BY_KEY_DESC

```cpp
typedef struct D3D12_EXISTING_COLLECTION_BY_KEY_DESC
{
    const void* pKey;
    UINT KeySize;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    const D3D12_EXPORT_DESC* pExports;
} D3D12_EXISTING_COLLECTION_BY_KEY_DESC;
```

#### Members

`pKey`

[in] A non-null pointer to the group key of a collection already stored in the database. The caller must keep `KeySize` bytes readable for the duration of the store call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

`NumExports`

[in] Size of the `pExports` array. If 0, all of the collection's exports get exported.

[`pExports`](state-objects.md#d3d12_export_desc)

[in, optional] When `NumExports` is nonzero, `pExports` must identify that many readable export descriptions for the duration of the store call.

#### Remarks

`D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY` identifies an existing collection by key instead of by `ID3D12StateObject` pointer. The application must not use this form with state object creation or compilation APIs such as `ID3D12Device5::CreateStateObject` or `ID3D12Compiler::CompileStateObject`.

<a id="restoring-stored-input-graphs"></a>

## Restoring stored input graphs

For the single-key methods [FindPipelineStateDesc](#id3d12stateobjectdatabase-findpipelinestatedesc) and [FindStateObjectDesc](#id3d12stateobjectdatabase-findstateobjectdesc), restore the input graph as follows:

1. Find the requested description by its group key. Preserve the returned group version in the caller’s bookkeeping.
2. For a PSO stream, when the consuming creation API requires root signature
   API objects, construct them from serialized blobs and substitute ordinary
   root signature stream records.
3. For a state object, restore each referenced existing collection before
   replacing its `D3D12_EXISTING_COLLECTION_BY_KEY_DESC` with a `D3D12_EXISTING_COLLECTION_DESC`.
   Retain `NumExports` and `pExports` semantics. Convert serialized global and
   local root signatures to ordinary root signature subobjects when the
   consuming creation API requires that form.
4. Repair pointers in association records to the reconstructed subobjects.
   For an addition, restore its parent graph first and use the resulting parent
   API object with `AddToStateObject`. Otherwise use `CreateStateObject`.
5. Keep all caller-created buffers and referenced API objects alive for their
   creation calls under the owning creation contracts. Borrowed reconstruction buffers
   cannot be retained after the callback returns; deep-copy a description and
   its reachable data if creation is deferred.

[FindPipelineStateDesc1](#id3d12stateobjectdatabase1-findpipelinestatedesc1) and [FindStateObjectDesc1](#id3d12stateobjectdatabase1-findstateobjectdesc1) accept either a group key or a content key. The [callback](#reconstruction-callbacks) receives versions paired with group keys unless `NO_GROUPS` suppresses them. The application can supply callbacks to substitute live root signatures and, for state objects, live existing collections. With `NO_DESERIALIZE`, there is no description to restore. See [pipeline state flags](#d3d12_find_pipeline_state_desc_flags) and [state object flags](#d3d12_find_state_object_desc_flags).

When creating an object from a restored description, supply any desired
per-object [PSDB selection](runtime-cache-discovery.md#psdb-selection)
again. Otherwise the device's selection applies.

After making these substitutions, the application can create the object in the reconstruction callback. Creation performs its own validation and capability checks. A `void` callback cannot return the creation result to the lookup method. Save the creation `HRESULT` in the application context and check it separately.

For offline compilation, see the [compiler input and ownership contract](offline-compilation.md#input-ownership) for serialized root signatures, live compiler collections and live addition parents after restoring database key dependencies. See [Compiler output groups](offline-compilation.md#id3d12compilercachesession-storegroupvaluekeys). An SODB object mapping is not a PSDB group or compiled value.

<a id="d3d12lookuprootsignaturefunc"></a>

### D3D12LookupRootSignatureFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12LookupRootSignatureFunc) (
    const D3D12_DATABASE_ROOT_SIGNATURE_KEY* pRootSignatureKey,
    ID3D12RootSignature** ppRootSignature,
    void* pContext
    );
```

#### Behavior

The database calls this function before retrieving serialized root signature data.

#### Parameters

[`pRootSignatureKey`](#d3d12_database_root_signature_key)

[in] The database key of the root signature.

`ppRootSignature`

[out] On success, supply a referenced root signature interface.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

Return `S_OK` for a hit. For a miss, leave the output null and return `DXGI_ERROR_NOT_FOUND`. The database then calls the creation callback. Other failures stop reconstruction.

<a id="d3d12createrootsignaturefunc"></a>

### D3D12CreateRootSignatureFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12CreateRootSignatureFunc) (
    const D3D12_DATABASE_ROOT_SIGNATURE_KEY* pRootSignatureKey,
    const void* pSerializedRootSignature,
    SIZE_T SerializedRootSignatureSize,
    ID3D12RootSignature** ppRootSignature,
    void* pContext
    );
```

#### Behavior

The database calls this function when it needs a live root signature and lookup did not supply one.

#### Parameters

[`pRootSignatureKey`](#d3d12_database_root_signature_key)

[in] The database key of the root signature.

`pSerializedRootSignature`

[in] The serialized root signature bytes.

`SerializedRootSignatureSize`

[in] Size of the serialized root signature in bytes.

`ppRootSignature`

[out] On success, supply a referenced root signature interface.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

Return `S_OK` on success or a failing `HRESULT` to stop reconstruction.

<a id="pipeline-input-methods"></a>

## Pipeline state input methods

<a id="id3d12stateobjectdatabase-storepipelinestatedesc"></a>

### ID3D12StateObjectDatabase::StorePipelineStateDesc

#### Declaration

```cpp
HRESULT StorePipelineStateDesc( const void* pKey, UINT KeySize, UINT Version, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc);
```

#### Behavior

Stores a Pipeline State Desc in the database by key.

#### Parameters

`pKey`

[in] A non-null pointer to the group key bytes. The caller must keep `KeySize` bytes readable for the duration of the call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

`Version`

[in] The 32-bit [group version](#keys-and-versions) to store.

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

[in] Required readable pointer to the [pipeline state stream description](#storage-only-forms). The description and all referenced bytecode, strings, arrays, subobjects and serialized data must remain valid for the duration of the call.

#### Return values

The method returns `S_OK` for a new or identical entry, `DXGI_ERROR_ALREADY_EXISTS` for a [conflicting group key](#keys-and-versions) or `DXGI_ERROR_ACCESS_DENIED` for a read-only database. Parsing and storage errors propagate.

<a id="d3d12pipelinestatefunc"></a>

### D3D12PipelineStateFunc

#### Declaration

```cpp
typedef void(__stdcall* D3D12PipelineStateFunc) (
    const void* pKey,
    UINT KeySize,
    UINT Version,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc,
    void* pContext
    );
```

#### Behavior

[`FindPipelineStateDesc`](#id3d12stateobjectdatabase-findpipelinestatedesc) calls this function with the reconstructed pipeline state stream. The stream and the data it references are valid [only during the callback](#reconstruction-callbacks).

#### Parameters

`pKey`

[in] The requested group key.

`KeySize`

[in] The size in bytes of `pKey`.

`Version`

[in] The [version of the requested group](#keys-and-versions).

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

[in] The reconstructed pipeline state stream description.

`pContext`

[in, out, optional] A caller-owned context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

<a id="id3d12stateobjectdatabase-findpipelinestatedesc"></a>

### ID3D12StateObjectDatabase::FindPipelineStateDesc

#### Declaration

```cpp
HRESULT FindPipelineStateDesc( const void* pKey, UINT KeySize, D3D12PipelineStateFunc CallbackFunc, void* pContext);
```

#### Behavior

Calls `CallbackFunc` with the reconstructed PSO input for the specified key.

#### Parameters

`pKey`

[in] A non-null pointer to the group key bytes. The caller must keep `KeySize` bytes readable for the duration of the call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

[`CallbackFunc`](#d3d12pipelinestatefunc)

[in] The application must supply a non-null callback that receives the reconstructed description, group key and version.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Remarks

This method returns a compatible desc to what was stored, but may not be a bit exact match.  For example, most structs in a pipeline stream have defaults implied by their absence.  These structs may be present in the find with their default values.

#### Return values

The key must identify a pipeline state description. The method returns `S_OK` after invoking `CallbackFunc` or `DXGI_ERROR_NOT_FOUND` if the entry is missing or [skipped by feature filtering](#enumeration-and-dependencies).

<a id="id3d12stateobjectdatabase1-storepipelinestatedesc1"></a>

### ID3D12StateObjectDatabase1::StorePipelineStateDesc1

#### Declaration

```cpp
HRESULT StorePipelineStateDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc);
```

#### Behavior

Stores one pipeline state description and its [group mappings](#keys-and-versions) together.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in, optional] An array of [group keys](#keys-and-versions). An existing key can be reused only for the same description and version.

`pVersions`

[in, optional] One version for each group in the same order.

`NumGroupKeys`

[in] The number of elements in each array. Both arrays are required when this count is nonzero.

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

[in] The [pipeline state stream description](#storage-only-forms) to store.

#### Return values

The method returns `S_OK` for a successful store, including an identical mapping. It returns `DXGI_ERROR_ALREADY_EXISTS` for a conflicting mapping, `DXGI_ERROR_ACCESS_DENIED` for a read-only database or `E_INVALIDARG` for a missing required array.

<a id="d3d12_find_pipeline_state_desc_flags"></a>

### D3D12_FIND_PIPELINE_STATE_DESC_FLAGS

```cpp
typedef enum D3D12_FIND_PIPELINE_STATE_DESC_FLAGS
{
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NONE = 0x0,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_GROUPS = 0x1,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_DESERIALIZE = 0x2,
} D3D12_FIND_PIPELINE_STATE_DESC_FLAGS;
```

#### Constants

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NONE`

Return the group mappings and reconstruct the description.

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_GROUPS`

Omit the group and version arrays for the selected description.

`D3D12_FIND_PIPELINE_STATE_DESC_FLAG_NO_DESERIALIZE`

Check that the description exists and pass a null description to the result callback. The application must omit all other callbacks.

<a id="d3d12pipelinestatefunc1"></a>

### D3D12PipelineStateFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12PipelineStateFunc1) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc,
    void* pContext
    );
```

#### Behavior

`FindPipelineStateDesc1` calls this function with the selected key and lookup results. `NumGroupKeys` is zero when group retrieval is suppressed.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in] The group keys associated with this description.

`pVersions`

[in] The version of each group in `pGroupKeys`, in the same order.

`NumGroupKeys`

[in] The number of elements in each array.

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

[in] The content key of this pipeline state description.

[`pDesc`](pipeline-state.md#d3d12-pipeline-state-stream-desc)

[in, optional] The reconstructed pipeline state stream description, or null when deserialization is suppressed.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

<a id="id3d12stateobjectdatabase1-findpipelinestatedesc1"></a>

### ID3D12StateObjectDatabase1::FindPipelineStateDesc1

#### Declaration

```cpp
HRESULT FindPipelineStateDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    D3D12_FIND_PIPELINE_STATE_DESC_FLAGS Flags,
    D3D12PipelineStateFunc1 CallbackFunc,
    D3D12CreateRootSignatureFunc pfnCreateRootSignature,
    D3D12LookupRootSignatureFunc pfnLookupRootSignature,
    void* pContext);
```

#### Behavior

Looks up a pipeline state description by group or content key. By default the callback receives all groups, including when the application looked up just one group. A reconstructed stream can explicitly include default values that the original stream omitted.

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

[in, optional] The group naming the pipeline state description. Supply exactly one of `pGroupKey` and `pPipelineStateKey`.

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

[in, optional] The content key of the pipeline state description.

[`Flags`](#d3d12_find_pipeline_state_desc_flags)

[in] Selects which results to retrieve. The two flag bits can be combined.

[`CallbackFunc`](#d3d12pipelinestatefunc1)

[in] The application must supply a non-null callback.

[`pfnCreateRootSignature`](#d3d12createrootsignaturefunc)

[in, optional] Creates live root signatures from serialized data. Without it, the description uses serialized root signatures.

[`pfnLookupRootSignature`](#d3d12lookuprootsignaturefunc)

[in, optional] Looks up live root signatures before creation. The application must also supply `pfnCreateRootSignature` when it supplies this callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on success or `DXGI_ERROR_NOT_FOUND` for a missing entry or an entry [skipped by feature filtering](#enumeration-and-dependencies). It returns `E_INVALIDARG` for both keys or neither key, a null result callback, unknown flag bits or an invalid combination of flags and callbacks. Reconstruction can also fail with an error from a supplied callback.

<a id="state-object-input-methods"></a>

## State object input methods

<a id="id3d12stateobjectdatabase-storestateobjectdesc"></a>

### ID3D12StateObjectDatabase::StoreStateObjectDesc

#### Declaration

```cpp
HRESULT StoreStateObjectDesc( const void* pKey, UINT KeySize, UINT Version, const D3D12_STATE_OBJECT_DESC* pDesc, const void* pStateObjectToGrowFromKey, UINT StateObjectToGrowFromKeySize);
```

#### Behavior

Stores a State Object Desc in the database by key.

#### Parameters

`pKey`

[in] A non-null pointer to the group key bytes. The caller must keep `KeySize` bytes readable for the duration of the call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

`Version`

[in] The 32-bit [group version](#keys-and-versions) to store.

[`pDesc`](state-objects.md#d3d12_state_object_desc)

[in] Required readable pointer to the [state object description or state object additions](#storage-only-forms). The description and all referenced bytecode, strings, arrays, subobjects and serialized data must remain valid for the duration of the call. Keys for [existing collections](#restoring-stored-input-graphs) must identify collections already stored in the database.

`pStateObjectToGrowFromKey`

[in, optional] A key identifying the already stored base state object to which this description adds. Pass `nullptr` with size zero when there is no base object. Otherwise the key must be nonnull, nonempty and readable for the specified size during the call.

`StateObjectToGrowFromKeySize`

[in] The size in bytes of `pStateObjectToGrowFromKey`; zero for the no-parent case.

#### Return values

The method returns `S_OK` for a new or identical entry, `DXGI_ERROR_ALREADY_EXISTS` for a [conflicting group key](#keys-and-versions) or `DXGI_ERROR_ACCESS_DENIED` for a read-only database.

<a id="d3d12stateobjectfunc"></a>

### D3D12StateObjectFunc

#### Declaration

```cpp
typedef void(__stdcall* D3D12StateObjectFunc) (
    const void* pKey,
    UINT KeySize,
    UINT Version,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const void* pParentKey,
    UINT ParentKeySize,
    void* pContext
    );
```

#### Behavior

[`FindStateObjectDesc`](#id3d12stateobjectdatabase-findstateobjectdesc) calls this function with the reconstructed state object description and any parent key. The description, the data it references and any parent key are valid [only during the callback](#reconstruction-callbacks).

#### Parameters

`pKey`

[in] The requested group key.

`KeySize`

[in] The size in bytes of `pKey`.

`Version`

[in] The [version of the requested group](#keys-and-versions).

[`pDesc`](state-objects.md#d3d12_state_object_desc)

[in] The reconstructed state object description.

`pParentKey`

[in, optional] A unique sequence of bytes that uniquely identifies the parent object in the database. For an ordinary creation description with no parent, `pParentKey` is null and `ParentKeySize` is zero.

`ParentKeySize`

[in] The size in bytes of `pParentKey`.

`pContext`

[in, out, optional] A caller-owned context pointer that is passed to the callback.  Use this to pass parameters to the callback function.

<a id="id3d12stateobjectdatabase-findstateobjectdesc"></a>

### ID3D12StateObjectDatabase::FindStateObjectDesc

#### Declaration

```cpp
HRESULT FindStateObjectDesc( const void* pKey, UINT KeySize, D3D12StateObjectFunc CallbackFunc, void* pContext);
```

#### Behavior

Calls a supplied callback function with the state object description for a specified key.

#### Parameters

`pKey`

[in] A non-null pointer to the group key bytes. The caller must keep `KeySize` bytes readable for the duration of the call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

[`CallbackFunc`](#d3d12stateobjectfunc)

[in] The application must supply a non-null callback that receives the reconstructed description, group key and version.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Remarks

This method returns a compatible desc to what was stored, but may not be a bit exact match.  For example, most structs in a State Object Desc have defaults implied by their absence.  These structs may be present in the find results with their default values. Also, objects such as arrays or subobjects may not appear in the same order as they were stored where the order has no meaning.

#### Return values

The key must identify a state object description. The method returns `S_OK` after invoking `CallbackFunc` or `DXGI_ERROR_NOT_FOUND` if the entry is missing or [skipped by feature filtering](#enumeration-and-dependencies).

<a id="id3d12stateobjectdatabase1-storestateobjectdesc1"></a>

### ID3D12StateObjectDatabase1::StoreStateObjectDesc1

#### Declaration

```cpp
HRESULT StoreStateObjectDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const D3D12_DATABASE_GROUP_KEY* pStateObjectToGrowFromGroupKey,
    IUnknown* pCreatedObject,
    IUnknown* pStateObjectToGrowFrom);
```

#### Behavior

Stores one state object description and its [group mappings](#keys-and-versions) together.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in, optional] An array of [group keys](#keys-and-versions). An existing key can be reused only for the same description and version.

`pVersions`

[in, optional] One version for each group in the same order.

`NumGroupKeys`

[in] The number of elements in each array. Both arrays are required when this count is nonzero.

[`pDesc`](state-objects.md#d3d12_state_object_desc)

[in] The [state object description](#storage-only-forms) to store. For an addition, supply the additions to the parent. [`D3D12_EXISTING_COLLECTION_BY_KEY_DESC`](#d3d12_existing_collection_by_key_desc) identifies a collection by group key. The application can instead supply a live existing collection if a previous store associated its database key with the object. The store fails if that association is missing.

[`pStateObjectToGrowFromGroupKey`](#d3d12_database_group_key)

[in, optional] For an addition, the group of the stored parent. Supply either this key or `pStateObjectToGrowFrom`, not both.

`pCreatedObject`

[in, optional] The object created from this description. To cache its database key for later stores, the object must expose `ID3D12Object`. The method does not report a failure to save the key as private data on the object.

`pStateObjectToGrowFrom`

[in, optional] The parent object associated with a previous store. For a creation without a parent, omit both parent inputs.

#### Return values

The method returns `S_OK` for a successful store, including an identical mapping. It returns `DXGI_ERROR_ALREADY_EXISTS` for a conflicting mapping or `DXGI_ERROR_ACCESS_DENIED` for a read-only database. It returns `E_INVALIDARG` for a missing required array, both parent inputs, or a live parent or existing collection without an associated database key. If the supplied parent group key does not identify a stored state object, the method returns `DXGI_ERROR_NOT_FOUND`.

<a id="d3d12_find_state_object_desc_flags"></a>

### D3D12_FIND_STATE_OBJECT_DESC_FLAGS

```cpp
typedef enum D3D12_FIND_STATE_OBJECT_DESC_FLAGS
{
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NONE = 0x0,
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_GROUPS = 0x1,
    D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_DESERIALIZE = 0x2,
} D3D12_FIND_STATE_OBJECT_DESC_FLAGS;
```

#### Constants

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NONE`

Return the group mappings and reconstruct the description.

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_GROUPS`

Omit the group and version arrays for the selected description.

`D3D12_FIND_STATE_OBJECT_DESC_FLAG_NO_DESERIALIZE`

Check that the description exists and pass a null description to the result callback. The application must omit all other callbacks.

<a id="d3d12lookupstateobjectfunc"></a>

### D3D12LookupStateObjectFunc

#### Declaration

```cpp
typedef HRESULT(__stdcall* D3D12LookupStateObjectFunc) (
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    IUnknown** ppStateObject,
    void* pContext
    );
```

#### Behavior

Resolves an existing collection for `FindStateObjectDesc1`.

#### Parameters

[`pStateObjectKey`](#d3d12_database_state_object_key)

[in] The stored collection’s state object key.

[`pGroupKey`](#d3d12_database_group_key)

[in] A group naming the collection.

`ppStateObject`

[out] Supply a referenced interface for the matching live collection.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

Return `S_OK` with the collection or a failing `HRESULT`. The find method propagates a failure and returns `DXGI_ERROR_NOT_FOUND` if the callback succeeds with a null output.

<a id="d3d12stateobjectfunc1"></a>

### D3D12StateObjectFunc1

#### Declaration

```cpp
typedef void(__stdcall* D3D12StateObjectFunc1) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    const D3D12_STATE_OBJECT_DESC* pDesc,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pParentKey,
    const D3D12_DATABASE_GROUP_KEY* pParentGroupKey,
    void* pContext
    );
```

#### Behavior

`FindStateObjectDesc1` calls this function with the selected key and lookup results. `NumGroupKeys` is zero when group retrieval is suppressed.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in] The group keys associated with this description.

`pVersions`

[in] The version of each group in `pGroupKeys`, in the same order.

`NumGroupKeys`

[in] The number of elements in each array.

[`pStateObjectKey`](#d3d12_database_state_object_key)

[in] The content key of this state object description.

[`pDesc`](state-objects.md#d3d12_state_object_desc)

[in, optional] The reconstructed state object description, or null when deserialization is suppressed.

[`pParentKey`](#d3d12_database_state_object_key)

[in, optional] The parent state object key for an addition. Null without a parent or when deserialization is suppressed.

[`pParentGroupKey`](#d3d12_database_group_key)

[in, optional] A group key for the parent, if available. If several groups name the parent, the database can supply a different group key from the one used to store the addition. This pointer is null when there is no parent or when deserialization is suppressed.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

<a id="id3d12stateobjectdatabase1-findstateobjectdesc1"></a>

### ID3D12StateObjectDatabase1::FindStateObjectDesc1

#### Declaration

```cpp
HRESULT FindStateObjectDesc1(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    D3D12_FIND_STATE_OBJECT_DESC_FLAGS Flags,
    D3D12StateObjectFunc1 CallbackFunc,
    D3D12LookupStateObjectFunc pfnLookupStateObject,
    D3D12CreateRootSignatureFunc pfnCreateRootSignature,
    D3D12LookupRootSignatureFunc pfnLookupRootSignature,
    void* pContext);
```

#### Behavior

Looks up a state object description by group or content key. By default the callback receives all groups, including when the application looked up just one group. The reconstructed description can make implicit defaults explicit and reorder subobjects where their order has no effect.

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

[in, optional] The group naming the state object description. Supply exactly one of `pGroupKey` and `pStateObjectKey`.

[`pStateObjectKey`](#d3d12_database_state_object_key)

[in, optional] The content key of the state object description.

[`Flags`](#d3d12_find_state_object_desc_flags)

[in] Selects which results to retrieve. The two flag bits can be combined.

[`CallbackFunc`](#d3d12stateobjectfunc1)

[in] The application must supply a non-null callback.

[`pfnLookupStateObject`](#d3d12lookupstateobjectfunc)

[in, optional] Resolves existing collections to live objects. Without it, reconstruction uses references by key.

[`pfnCreateRootSignature`](#d3d12createrootsignaturefunc)

[in, optional] Creates live root signatures from serialized data. Without it, the description uses serialized root signatures.

[`pfnLookupRootSignature`](#d3d12lookuprootsignaturefunc)

[in, optional] Looks up live root signatures before creation. The application must also supply `pfnCreateRootSignature` when it supplies this callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on success or `DXGI_ERROR_NOT_FOUND` for a missing entry or an entry [skipped by feature filtering](#enumeration-and-dependencies). It returns `E_INVALIDARG` for both keys or neither key, a null result callback, unknown flag bits or an invalid combination of flags and callbacks. Reconstruction can also fail with an error from a supplied callback.

<a id="enumeration-and-dependencies"></a>

## Enumeration and dependencies

Enumeration visits each distinct description by content key without reconstructing it. The callback receives all the groups for that key.

To visit reconstructed descriptions instead, use [`CD3DX12_STATE_OBJECT_DATABASE_ENUMERATE_CONTEXT`](https://github.com/microsoft/DirectX-Headers/blob/4f308ef5a88aa602c512e5a1bf47801db851d79c/include/directx/d3dx12_state_object_database.h#L165). The helper caches root signatures and the state objects returned by the application's visitor so it can reuse them when resolving dependencies.

<a id="optional-features"></a>

### Optional features

A producer can store descriptions that depend on features an older reader does not understand. The reader checks each [feature identifier and version](#feature-storage) when it opens the database. If it recognizes the pair, it reads the entries normally. Otherwise, the recorded policy determines the result:

* `Ignore` (0): The reader ignores the feature and returns the entries normally.
* `Skip` (1): The reader omits the affected descriptions from enumeration. Other descriptions remain available.
* `Reject` (2): Opening the database fails with `DXGI_ERROR_UNSUPPORTED`.

Description counts include skipped entries, so enumeration can invoke the callback fewer times than the count suggests. The description find methods on both database interfaces return `DXGI_ERROR_NOT_FOUND` for a skipped entry, even when the caller suppresses deserialization. [`FindObjectVersion`](#id3d12stateobjectdatabase-findobjectversion) can still retrieve the group version. [`GetStateObjectDependencies`](#id3d12stateobjectdatabase1-getstateobjectdependencies) can report keys for skipped entries.

If the caller supplies an info queue to [`CreateStateObjectDatabaseFromFile1`](#id3d12stateobjectdatabasefactory1-createstateobjectdatabasefromfile1), the database reports `D3D12_MESSAGE_ID_SODB_UNKNOWN_FEATURE_REJECT` (error) before failing the open. During enumeration it reports `D3D12_MESSAGE_ID_SODB_UNKNOWN_FEATURE_SKIP_ENTRY` (warning) for skipped entries and `D3D12_MESSAGE_ID_SODB_UNKNOWN_FEATURE_IGNORED` (information) for entries returned with an unknown feature ignored.

<a id="partial-program-attribution"></a>

#### Partial graphics program attribution

The State Object Database records [partial graphics programs](state-objects.md#partial-graphics-programs) as an optional feature named [`PartialPrograms`](#partial-programs) at version 1 with `Skip` policy.

Attribution is collected on a state object when:

- The state object contains a subobject of one of the partial-program types: `D3D12_STATE_SUBOBJECT_TYPE_PARTIAL_GRAPHICS_PROGRAM`, `D3D12_STATE_SUBOBJECT_TYPE_OUTPUT_LINKAGE_SIGNATURE`, `D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE`, `D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS`, or `D3D12_STATE_SUBOBJECT_TYPE_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS`.
- The state object contains a `D3D12_STATE_OBJECT_CONFIG` subobject carrying any of `D3D12_STATE_OBJECT_FLAG_FULL_SPECIALIZATION`, `D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK`, or `D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK_BACKGROUND_SPECIALIZE`.
- The state object inherits the feature transitively from its `AddToStateObject` parent or from an `EXISTING_COLLECTION` / `EXISTING_COLLECTION_BY_KEY` reference whose target is itself attributed to the feature.

<a id="id3d12stateobjectdatabase1-getpipelinestatedesccount"></a>

### ID3D12StateObjectDatabase1::GetPipelineStateDescCount

#### Declaration

```cpp
HRESULT GetPipelineStateDescCount( UINT* pCount);
```

#### Behavior

Counts distinct pipeline state keys referenced by groups, before enumeration filters entries for unsupported features.

#### Parameters

`pCount`

[out] The number of distinct descriptions. Multiple groups that name one description contribute one to the count.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` if `pCount` is null.

<a id="d3d12enumeratepipelinestatefunc"></a>

### D3D12EnumeratePipelineStateFunc

#### Declaration

```cpp
typedef BOOL(__stdcall* D3D12EnumeratePipelineStateFunc) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_PIPELINE_STATE_KEY* pPipelineStateKey,
    void* pContext
    );
```

#### Behavior

`EnumeratePipelineStates` calls this function once per enumerated description.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in] The group keys associated with this description.

`pVersions`

[in] The version of each group in `pGroupKeys`, in the same order.

`NumGroupKeys`

[in] The number of elements in each array.

[`pPipelineStateKey`](#d3d12_database_pipeline_state_key)

[in] The content key of this pipeline state description.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

Return `TRUE` to continue or `FALSE` to stop enumeration.

<a id="id3d12stateobjectdatabase1-enumeratepipelinestates"></a>

### ID3D12StateObjectDatabase1::EnumeratePipelineStates

#### Declaration

```cpp
HRESULT EnumeratePipelineStates(
    D3D12EnumeratePipelineStateFunc CallbackFunc,
    void* pContext);
```

#### Behavior

[Enumerates](#enumeration-and-dependencies) the stored pipeline state descriptions.

#### Parameters

[`CallbackFunc`](#d3d12enumeratepipelinestatefunc)

[in] The application must supply a non-null callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on completion or when the callback stops enumeration. It returns `E_INVALIDARG` for a null callback.

<a id="id3d12stateobjectdatabase1-getstateobjectdesccount"></a>

### ID3D12StateObjectDatabase1::GetStateObjectDescCount

#### Declaration

```cpp
HRESULT GetStateObjectDescCount( UINT* pCount);
```

#### Behavior

Counts distinct state object keys referenced by groups, before enumeration filters entries for unsupported features.

#### Parameters

`pCount`

[out] The number of distinct descriptions. Multiple groups that name one description contribute one to the count.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` if `pCount` is null.

<a id="d3d12enumeratestateobjectfunc"></a>

### D3D12EnumerateStateObjectFunc

#### Declaration

```cpp
typedef BOOL(__stdcall* D3D12EnumerateStateObjectFunc) (
    const D3D12_DATABASE_GROUP_KEY* pGroupKeys,
    const UINT* pVersions,
    UINT NumGroupKeys,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    void* pContext
    );
```

#### Behavior

`EnumerateStateObjects` calls this function once per enumerated description.

#### Parameters

[`pGroupKeys`](#d3d12_database_group_key)

[in] The group keys associated with this description.

`pVersions`

[in] The version of each group in `pGroupKeys`, in the same order.

`NumGroupKeys`

[in] The number of elements in each array.

[`pStateObjectKey`](#d3d12_database_state_object_key)

[in] The content key of this state object description.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

Return `TRUE` to continue or `FALSE` to stop enumeration.

<a id="id3d12stateobjectdatabase1-enumeratestateobjects"></a>

### ID3D12StateObjectDatabase1::EnumerateStateObjects

#### Declaration

```cpp
HRESULT EnumerateStateObjects(
    D3D12EnumerateStateObjectFunc CallbackFunc,
    void* pContext);
```

#### Behavior

[Enumerates](#enumeration-and-dependencies) the stored state object descriptions.

#### Parameters

[`CallbackFunc`](#d3d12enumeratestateobjectfunc)

[in] The application must supply a non-null callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on completion or when the callback stops enumeration. It returns `E_INVALIDARG` for a null callback.

<a id="d3d12stateobjectdependenciesfunc"></a>

### D3D12StateObjectDependenciesFunc

#### Declaration

```cpp
typedef void(__stdcall* D3D12StateObjectDependenciesFunc) (
    const D3D12_DATABASE_STATE_OBJECT_KEY* pParentStateObjectKey,
    UINT NumExistingCollections,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pExistingCollections,
    void* pContext
    );
```

#### Behavior

Receives the direct dependencies of the selected state object.

#### Parameters

[`pParentStateObjectKey`](#d3d12_database_state_object_key)

[in, optional] The parent key for an addition, otherwise null.

`NumExistingCollections`

[in] Number of distinct existing collections referenced by the description.

[`pExistingCollections`](#d3d12_database_state_object_key)

[in] An array of `NumExistingCollections` state object keys.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

<a id="id3d12stateobjectdatabase1-getstateobjectdependencies"></a>

### ID3D12StateObjectDatabase1::GetStateObjectDependencies

#### Declaration

```cpp
HRESULT GetStateObjectDependencies(
    const D3D12_DATABASE_GROUP_KEY* pGroupKey,
    const D3D12_DATABASE_STATE_OBJECT_KEY* pStateObjectKey,
    D3D12StateObjectDependenciesFunc CallbackFunc,
    void* pContext);
```

#### Behavior

Retrieves the growth parent and existing collection keys without reconstructing the state object or applying feature filtering. Repeated references to one collection contribute one key.

#### Parameters

[`pGroupKey`](#d3d12_database_group_key)

[in, optional] The group naming the state object. Supply exactly one of `pGroupKey` and `pStateObjectKey`.

[`pStateObjectKey`](#d3d12_database_state_object_key)

[in, optional] The content key of the state object.

[`CallbackFunc`](#d3d12stateobjectdependenciesfunc)

[in] The application must supply a non-null callback.

`pContext`

[in, out, optional] The database passes this caller-owned pointer unchanged to each callback for the operation.

#### Return values

The method returns `S_OK` on success, `DXGI_ERROR_NOT_FOUND` for a missing state object or `E_INVALIDARG` for a null callback or an invalid key selection.

## Group version lookup

<a id="id3d12stateobjectdatabase-findobjectversion"></a>

### ID3D12StateObjectDatabase::FindObjectVersion

#### Declaration

```cpp
HRESULT FindObjectVersion( const void* pKey, UINT KeySize, UINT* pVersion);
```

#### Behavior

Retrieves the [group version](#keys-and-versions) for a pipeline state or state object description, even when [feature filtering](#enumeration-and-dependencies) skips the description.

#### Parameters

`pKey`

[in] A non-null pointer to the group key bytes. The caller must keep `KeySize` bytes readable for the duration of the call.

`KeySize`

[in] The nonzero size in bytes of `pKey`.

`pVersion`

[out] Required writable pointer to caller-owned storage, valid for the duration of the call. On success it receives the 32-bit group version. No value is specified on failure.

#### Return values

The method returns `S_OK` on success or `DXGI_ERROR_NOT_FOUND` if the group key is absent.

<a id="transactions-and-checkpoints"></a>

## Transactions and checkpoints

An application can group several store and metadata updates into one transaction on a database connection. The outermost commit makes the changes visible to other connections as a unit. Batching writes this way can reduce disk I/O. Closing the connection rolls back uncommitted changes. A read-only connection can use a deferred transaction to read a consistent snapshot. A busy database can cause a transaction or checkpoint operation to return `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.

The C++ helper [`CD3DX12_DATABASE_TRANSACTION`](https://github.com/microsoft/DirectX-Headers/blob/4f308ef5a88aa602c512e5a1bf47801db851d79c/include/directx/d3dx12_state_object_database.h#L651) rolls back a transaction left open when the helper goes out of scope. With `D3DX12_DATABASE_TRANSACTION_FLAGS::COMMIT_ON_CLOSE`, it attempts to commit instead. Call `Commit` explicitly to check the result.

<a id="d3d12_transaction_type"></a>

### D3D12_TRANSACTION_TYPE

```cpp
typedef enum D3D12_TRANSACTION_TYPE
{
    D3D12_TRANSACTION_TYPE_DEFERRED = 0,
    D3D12_TRANSACTION_TYPE_IMMEDIATE = 1,
    D3D12_TRANSACTION_TYPE_EXCLUSIVE = 2,
    D3D12_TRANSACTION_TYPE_SAVEPOINT = 3,
} D3D12_TRANSACTION_TYPE;
```

#### Constants

`D3D12_TRANSACTION_TYPE_DEFERRED`

Defer access until the first database operation. A first read establishes a snapshot. A later write requires upgrading to a write transaction.

`D3D12_TRANSACTION_TYPE_IMMEDIATE`

Start a write transaction immediately. Another writer can prevent the transaction from starting.

`D3D12_TRANSACTION_TYPE_EXCLUSIVE`

Start a write transaction and exclude other readers outside [write-ahead logging (WAL) mode](#d3d12_journal_mode). In WAL mode this behaves like `D3D12_TRANSACTION_TYPE_IMMEDIATE`.

`D3D12_TRANSACTION_TYPE_SAVEPOINT`

Start a nested level within an active transaction.

<a id="id3d12stateobjectdatabase1-begintransaction"></a>

### ID3D12StateObjectDatabase1::BeginTransaction

#### Declaration

```cpp
HRESULT BeginTransaction(D3D12_TRANSACTION_TYPE Type);
```

#### Behavior

Starts an outer transaction or establishes a savepoint in the current transaction.

#### Parameters

[`Type`](#d3d12_transaction_type)

[in] Selects the transaction mode. Use `D3D12_TRANSACTION_TYPE_SAVEPOINT` only when a transaction is active. No other mode can be nested.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for an unknown type or invalid nesting, or `E_ILLEGAL_STATE_CHANGE` if the nesting depth cannot increase.

<a id="id3d12stateobjectdatabase1-committransaction"></a>

### ID3D12StateObjectDatabase1::CommitTransaction

#### Declaration

```cpp
HRESULT CommitTransaction();
```

#### Behavior

Commits the outer transaction. At a savepoint, the method instead releases the innermost savepoint. Its changes remain subject to rollback by the enclosing transaction.

#### Return values

The method returns `S_OK` on success or `E_ILLEGAL_STATE_CHANGE` when no transaction is active.

<a id="id3d12stateobjectdatabase1-rollbacktransaction"></a>

### ID3D12StateObjectDatabase1::RollbackTransaction

#### Declaration

```cpp
HRESULT RollbackTransaction();
```

#### Behavior

Discards the changes in the current transaction. At a savepoint, the method discards changes since the innermost savepoint and releases it, leaving the enclosing transaction active.

#### Return values

The method returns `S_OK` on success or `E_ILLEGAL_STATE_CHANGE` when no transaction is active.

<a id="id3d12stateobjectdatabase1-istransactionactive"></a>

### ID3D12StateObjectDatabase1::IsTransactionActive

#### Declaration

```cpp
BOOL IsTransactionActive();
```

#### Behavior

Tests the transaction state of this connection.

#### Return values

The method returns `TRUE` while an outer transaction is active, including within a savepoint. Otherwise it returns `FALSE`.

<a id="d3d12_checkpoint_mode"></a>

### D3D12_CHECKPOINT_MODE

```cpp
typedef enum D3D12_CHECKPOINT_MODE
{
    D3D12_CHECKPOINT_MODE_PASSIVE = 0,
    D3D12_CHECKPOINT_MODE_FULL = 1,
    D3D12_CHECKPOINT_MODE_RESTART = 2,
    D3D12_CHECKPOINT_MODE_TRUNCATE = 3,
} D3D12_CHECKPOINT_MODE;
```

#### Constants

`D3D12_CHECKPOINT_MODE_PASSIVE`

Copy as many committed pages as possible without waiting for readers or writers. A successful passive checkpoint can leave work outstanding.

`D3D12_CHECKPOINT_MODE_FULL`

Wait for the writer and for readers to reach the latest snapshot, then checkpoint the log.

`D3D12_CHECKPOINT_MODE_RESTART`

Perform a full checkpoint and wait for readers to finish using the log so the next writer can restart it.

`D3D12_CHECKPOINT_MODE_TRUNCATE`

Perform a restart checkpoint and truncate the log to zero bytes on success.

<a id="id3d12stateobjectdatabase1-checkpoint"></a>

### ID3D12StateObjectDatabase1::Checkpoint

#### Declaration

```cpp
HRESULT Checkpoint(
    D3D12_CHECKPOINT_MODE CheckpointMode,
    D3D12_JOURNAL_MODE JournalMode,
    D3D12_JOURNAL_MODE* pPreviousJournalMode);
```

#### Behavior

Checkpoints the write-ahead log, if present, then requests the specified journal mode.

#### Parameters

[`CheckpointMode`](#d3d12_checkpoint_mode)

[in] Selects how the checkpoint handles concurrent access and the log file.

[`JournalMode`](#d3d12_journal_mode)

[in] The mode to request after checkpointing. Use `D3D12_JOURNAL_MODE_DEFAULT` to keep the current mode.

[`pPreviousJournalMode`](#d3d12_journal_mode)

[out, optional] Receives the mode in use before the checkpoint, or `D3D12_JOURNAL_MODE_DEFAULT` if it was neither DELETE nor WAL.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` for an unknown checkpoint mode. A failure to change the journal mode can occur after the checkpoint has completed.

<a id="database-examples"></a>

## Examples

The example uses D3DX12 and the application's `VERIFY_SUCCEEDED`, `GetSODBPath`, `DefaultIL` and `m_DXILHelper` helpers. The application supplies `RootSignatureVS`, `RootSignaturePS1`, `PositionColorVS`, `PositionColorPS`, `m_vsTargetProfile` and `m_psTargetProfile`. The first generic program uses existing `vs` and `ps` blobs.

```cpp
#include <initguid.h>
#include <d3d12.h>

int main()
{
    // Retrieve the factory.
    CComPtr<ID3D12StateObjectDatabaseFactory> spStateObjectDatabaseFactory;
    VERIFY_SUCCEEDED(D3D12GetInterface(CLSID_D3D12StateObjectFactory, IID_PPV_ARGS(&spStateObjectDatabaseFactory)));

    // Create a state object database.
    std::wstring tempFilePath = GetSODBPath();
    Microsoft::WRL::ComPtr<ID3D12StateObjectDatabase> spStateObjectDatabase;
    VERIFY_SUCCEEDED(spStateObjectDatabaseFactory->CreateStateObjectDatabaseFromFile(
        tempFilePath.c_str(),
        D3D12_STATE_OBJECT_DATABASE_FLAG_NONE,
        IID_PPV_ARGS(&spStateObjectDatabase)));

    // Store the Application Description
    {
        D3D12_APPLICATION_DESC appDesc = {};
        appDesc.pExeFilename = L"ExampleApp.exe";
        appDesc.pName = L"Example App";
        appDesc.Version.Version = 0x0001000000000000; // 1.0.0.0
        appDesc.pEngineName = L"Example Engine";
        appDesc.EngineVersion.Version = 0x0002004800090000; // 2.72.9.0
        VERIFY_SUCCEEDED(spStateObjectDatabase->SetApplicationDesc(&appDesc));
    }

    // Store an example Pipeline State Object (PSO)
    const char psoKey[] = "StateObjectDatabase_Dxil_VSPS";
    const UINT psoKeySize = sizeof(psoKey);
    UINT psoVersion = 1u;

    {
        Microsoft::WRL::ComPtr<IDxcBlob> spRootSignatureVS = m_DXILHelper.CompileHLSL(RootSignatureVS, L"VS", m_vsTargetProfile);
        Microsoft::WRL::ComPtr<IDxcBlob> spRootSignaturePS1 = m_DXILHelper.CompileHLSL(RootSignaturePS1, L"PS", m_psTargetProfile);

        struct PSO_STREAM
        {
            CD3DX12_PIPELINE_STATE_STREAM_PRIMITIVE_TOPOLOGY PrimitiveTopologyType;
            CD3DX12_PIPELINE_STATE_STREAM_INPUT_LAYOUT InputLayout;
            CD3DX12_PIPELINE_STATE_STREAM_VS VS;
            CD3DX12_PIPELINE_STATE_STREAM_PS PS;
        }
        PSOStream =
        {
            D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE,
            DefaultIL,
            AssignShaderBytecode(spRootSignatureVS.Get()),
            AssignShaderBytecode(spRootSignaturePS1.Get())
        };

        D3D12_PIPELINE_STATE_STREAM_DESC StreamDesc{ sizeof(PSOStream), &PSOStream };
        VERIFY_SUCCEEDED(spStateObjectDatabase->StorePipelineStateDesc(psoKey, psoKeySize, psoVersion, &StreamDesc));
    }

    // Store an example State Object (SO) Generic Programs
    const char soKey[] = "SODB_SimpleSO";
    UINT soKeySize = sizeof(soKey);
    UINT soVersion = 1u;

    {
        D3D12_INPUT_ELEMENT_DESC inputElementDescs[] =
        {
            { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
            { "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 }
        };

        CD3DX12_STATE_OBJECT_DESC executableStateObjectDesc(D3D12_STATE_OBJECT_TYPE_EXECUTABLE);

        auto pRTFormats = executableStateObjectDesc.CreateSubobject<CD3DX12_RENDER_TARGET_FORMATS_SUBOBJECT>();
        pRTFormats->SetNumRenderTargets(1);
        pRTFormats->SetRenderTargetFormat(0, DXGI_FORMAT_R8G8B8A8_UNORM);

        auto pBlendState = executableStateObjectDesc.CreateSubobject<CD3DX12_BLEND_SUBOBJECT>();
        pBlendState->SetAlphaToCoverageEnable(true);

        auto pPrimitiveTopology = executableStateObjectDesc.CreateSubobject<CD3DX12_PRIMITIVE_TOPOLOGY_SUBOBJECT>();
        pPrimitiveTopology->SetPrimitiveTopologyType(D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE);

        auto pIL = executableStateObjectDesc.CreateSubobject<CD3DX12_INPUT_LAYOUT_SUBOBJECT>();

        for (UINT i = 0; i < _countof(inputElementDescs); i++)
        {
            pIL->AddInputLayoutElementDesc(inputElementDescs[i]);
        }

        auto vsBytecode = AssignShaderBytecode(vs.Get());
        auto pVS = executableStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pVS->SetDXILLibrary(&vsBytecode);
        pVS->DefineExport(L"VSMain", L"*");

        auto psBytecode = AssignShaderBytecode(ps.Get());
        auto pPS = executableStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pPS->SetDXILLibrary(&psBytecode);
        pPS->DefineExport(L"PSMain", L"*");

        auto pGenericProgram = executableStateObjectDesc.CreateSubobject<CD3DX12_GENERIC_PROGRAM_SUBOBJECT>();
        pGenericProgram->SetProgramName(L"testProgram");
        pGenericProgram->AddExport(L"VSMain");
        pGenericProgram->AddExport(L"PSMain");
        pGenericProgram->AddSubobject(*pIL);
        pGenericProgram->AddSubobject(*pRTFormats);
        pGenericProgram->AddSubobject(*pBlendState);
        pGenericProgram->AddSubobject(*pPrimitiveTopology);

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            soKey,
            soKeySize,
            soVersion,
            executableStateObjectDesc,
            nullptr,  // No Parent
            0u));
    }

    // State object with generic program using a collection to keep all the shaders
    // Shaders use root signatures specified in the shader code.
    {
        // Compile shaders
        Microsoft::WRL::ComPtr < IDxcBlob > vs = m_DXILHelper.CompileHLSL(PositionColorVS, L"VSMain", L"vs_6_7");
        Microsoft::WRL::ComPtr < IDxcBlob > ps = m_DXILHelper.CompileHLSL(PositionColorPS, L"PSMain", L"ps_6_7");

        // Define vertex input layout
        D3D12_INPUT_ELEMENT_DESC inputElementDescs[] =
        {
            { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 },
            { "COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0 }
        };

        // Create collection
        CD3DX12_STATE_OBJECT_DESC collectionStateObjectDesc(D3D12_STATE_OBJECT_TYPE_COLLECTION);

        auto vsBytecode = AssignShaderBytecode(vs.Get());
        auto pVS = collectionStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pVS->SetDXILLibrary(&vsBytecode);
        pVS->DefineExport(L"VSMain", L"*");

        auto psBytecode = AssignShaderBytecode(ps.Get());
        auto pPS = collectionStateObjectDesc.CreateSubobject<CD3DX12_DXIL_LIBRARY_SUBOBJECT>();
        pPS->SetDXILLibrary(&psBytecode);
        pPS->DefineExport(L"PSMain", L"*");

        const char collectionKeyStr[] = "SODB_TestKeyVerifyCreateStateObjectCollection";
        UINT collectionKeyStrSize = sizeof(collectionKeyStr);
        UINT collectionGroupVersion = 1u;

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            collectionKeyStr,
            collectionKeyStrSize,
            collectionGroupVersion,
            collectionStateObjectDesc,
            nullptr,  // No Parent
            0u));

        CD3DX12_STATE_OBJECT_DESC executableStateObjectDesc(D3D12_STATE_OBJECT_TYPE_EXECUTABLE);

        auto pPrimitiveTopology = executableStateObjectDesc.CreateSubobject<CD3DX12_PRIMITIVE_TOPOLOGY_SUBOBJECT>();
        pPrimitiveTopology->SetPrimitiveTopologyType(D3D12_PRIMITIVE_TOPOLOGY_TYPE_TRIANGLE);

        auto pIL = executableStateObjectDesc.CreateSubobject<CD3DX12_INPUT_LAYOUT_SUBOBJECT>();

        for (UINT i = 0; i < _countof(inputElementDescs); i++)
        {
            pIL->AddInputLayoutElementDesc(inputElementDescs[i]);
        }

        auto pBlendState = executableStateObjectDesc.CreateSubobject<CD3DX12_BLEND_SUBOBJECT>();
        pBlendState->SetAlphaToCoverageEnable(true);

        auto pRTFormats = executableStateObjectDesc.CreateSubobject<CD3DX12_RENDER_TARGET_FORMATS_SUBOBJECT>();
        pRTFormats->SetNumRenderTargets(1);
        pRTFormats->SetRenderTargetFormat(0, DXGI_FORMAT_R8G8B8A8_UNORM);

        auto pCollection = executableStateObjectDesc.CreateSubobject<CD3DX12_EXISTING_COLLECTION_BY_KEY_SUBOBJECT>();
        pCollection->SetExistingCollection(collectionKeyStr, collectionKeyStrSize);

        auto pGenericProgram = executableStateObjectDesc.CreateSubobject<CD3DX12_GENERIC_PROGRAM_SUBOBJECT>();
        pGenericProgram->SetProgramName(L"testProgram1");
        pGenericProgram->AddExport(L"VSMain");
        pGenericProgram->AddExport(L"PSMain");
        pGenericProgram->AddSubobject(*pPrimitiveTopology);
        pGenericProgram->AddSubobject(*pBlendState);
        pGenericProgram->AddSubobject(*pIL);
        pGenericProgram->AddSubobject(*pRTFormats);

        const char objectName[] = "SODB_TestKeyVerifyCreateStateObjectGP";
        UINT keySize = sizeof(objectName);
        UINT Version = 2u;

        VERIFY_SUCCEEDED(spStateObjectDatabase->StoreStateObjectDesc(
            objectName,
            keySize,
            Version,
            executableStateObjectDesc,
            nullptr,  // No Parent
            0u));
    }

    struct Context
    {
        uint32_t psoCount = 0;
        uint32_t soCount = 0;
        bool hasAppDesc = false;
    } context;

    // Retrieve the application desc.
    {
        auto pfnApplicationDesc = [](const D3D12_APPLICATION_DESC* pDesc, void* pContext)
            {
                auto& context = *static_cast<Context*>(pContext);
                context.hasAppDesc = true;

                // Use pDesc
            };

        VERIFY_SUCCEEDED(spStateObjectDatabase->GetApplicationDesc(pfnApplicationDesc, &context));
    }

    // Find a Pipeline State Object
    {
        auto pfnPipelineState = [](const void* pKey, UINT KeySize, UINT Version, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc, void* pContext)
            {
                auto& context = *static_cast<Context*>(pContext);
                context.psoCount++;

                // Use pDesc
                // The stream may contain a serialized root signature record.
                // Convert it if the consuming creation API requires a root signature API object.
            };

        VERIFY_SUCCEEDED(spStateObjectDatabase->FindPipelineStateDesc(psoKey, psoKeySize, pfnPipelineState, &context));
    }

    // Find a State Object
    {
        auto pfnStateObject = [](const void* pKey, UINT KeySize, UINT Version, const D3D12_STATE_OBJECT_DESC* pDesc, const void* pParentKey, UINT ParentKeySize, void* pContext)
        {
            auto& context = *static_cast<Context*>(pContext);
            context.soCount++;

            // Use pDesc
            // Restore parent/collection dependencies and, where required, root signature
            // API objects before CreateStateObject or AddToStateObject.
        };

        VERIFY_SUCCEEDED(spStateObjectDatabase->FindStateObjectDesc(soKey, soKeySize, pfnStateObject, &context));
    }
}

```

<a id="state-object-database-format"></a>

<a id="published-database-format"></a>
<a id="database-format"></a>

## Database format

The schema is versioned to facilitate future additions and bug fixes.

`PRAGMA application_id` identifies the database format and `PRAGMA user_version` identifies the schema version. Version 3 adds an application identifier and [optional feature tables](#feature-storage) and changes how the database stores state object dependencies. The [access mode](#database-factory) determines whether opening an older database can upgrade it.

<a id="tables-and-relationships"></a>

### Tables and relationships

The tables associate each object with its creation data and the other objects it depends on.

The [application metadata methods](#database-metadata-methods) use the `app_id` row with `id = 0`. Both `exe` and `app_name` must satisfy the [nonempty string requirements](#d3d12_application_desc). In version 3, `app_guid` holds the 16-byte application identifier supplied to [`SetApplicationDesc1`](#id3d12stateobjectdatabase1-setapplicationdesc1), or SQL `NULL` if no identifier was supplied. Version 2 has no `app_guid` column.

Pipeline states and state objects use the same [group key](#d3d12_database_group_key) namespace. In `groups`, `Key` is the primary key and `Version` is the group version. `PSOKey` references a pipeline state description and `SOKey` references a state object description. Different groups can assign different versions to the same description.

`state_objects.AddToStateObjectParent` identifies the parent of a state object addition. `so_to_existing_so_associations.ExistingStateObjectKey` identifies a referenced collection and `ExportKey` selects its exports. In version 3, both [dependency keys](#keys-and-versions) refer directly to `state_objects.Key`. In version 2, they refer to `groups.Key`. To resolve a version 2 reference, look up the group's `SOKey`.

`shader_bytecode.Bytecode` and `root_signatures.value` are
[opaque input blobs](#database-inputs).

The runtime enables SQLite [foreign key enforcement](https://sqlite.org/pragma.html#pragma_foreign_keys) on writable version 3 connections.

<a id="partial-programs"></a>

#### Generic and partial graphics programs

The `generic_programs` table stores the program name and common pipeline state for both [generic programs](state-objects.md#generic-programs) and [partial graphics programs](state-objects.md#partial-graphics-programs). In both cases, `string_associations.OwningTableKey` identifies the program whose exports are listed in `string_associations.Value`.

For a generic program, `so_to_generic_program_associations` links the state object to `generic_programs`. For a partial graphics program, follow `so_to_partial_graphics_program_associations.PartialGraphicsProgramKey` and join `generic_programs` and `partial_graphics_programs` on `Key`.

The partial program key incorporates the name, exports, common subobjects, `ProgramType` and the keys of the partial program's other subobjects. `ProgramType` always contributes to the key, even when the common state matches a generic program.

`partial_graphics_programs.ProgramType` stores the `D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE`. The four foreign keys identify the prerasterization fields, pixel shader fields and two output linkage signatures. Each is `NULL` if the corresponding subobject is absent from [`D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC::ppSubobjects`](state-objects.md#d3d12_partial_graphics_program_desc).

<a id="feature-storage"></a>

### Optional feature storage

Version 3 includes the following three tables even when no description uses an optional feature:

* `features` assigns a key to each `(feature_id, version)` pair and records its [policy](#optional-features).
* `state_object_features` links state object keys to feature keys.
* `pipeline_state_features` links pipeline state keys to feature keys.

Each group inherits the features of the description it references. For example, if two groups name the same state object, a single association in `state_object_features` applies to both groups.

A reader matches the UTF-8 feature name and positive integer version exactly. A name identifies the same feature across versions. Changing a feature's storage layout or policy requires a new version.

An `Ignore` feature can add tables or nullable columns but must preserve the meaning of existing data. It cannot extend the set of values of an existing enum or flags column. A `Skip` feature can change how a reader interprets existing fields only for attributed entries. A `Reject` feature can change the interpretation of the database as a whole.

<a id="lazy-materialization"></a>

Unlike the three tables above, [tables specific to `PartialPrograms`](#partial-program-tables) need not be present in every version 3 database. The first time a producer records a partial graphics program in a session, it creates any missing tables and registers `feature_id = 'PartialPrograms'`, `version = 1` and `policy = 1` (`Skip`) in `features`. Each [attributed state object](#partial-program-attribution) has a corresponding row in `state_object_features`. A reader treats absent partial program tables as empty.

<a id="published-sql-schema"></a>
<a id="sql-schema"></a>

### SQL schema (version 3)

```sql
PRAGMA user_version = 3;
PRAGMA application_id = 0xD3D50DB;

CREATE TABLE features (Key INTEGER NOT NULL PRIMARY KEY, feature_id TEXT NOT NULL, version INTEGER NOT NULL, policy INTEGER NOT NULL, UNIQUE(feature_id, version));
CREATE TABLE root_signatures (Key BLOB NOT NULL PRIMARY KEY , value BLOB NOT NULL );
CREATE TABLE input_element_descs (Key BLOB NOT NULL PRIMARY KEY , SemanticName TEXT NOT NULL ,SemanticIndex INTEGER NOT NULL ,Format INTEGER NOT NULL ,InputSlot INTEGER NOT NULL ,AlignedByteOffset INTEGER NOT NULL ,InputSlotClass INTEGER NOT NULL ,InstanceDataStepRate INTEGER NOT NULL );
CREATE TABLE state_objects (Key BLOB NOT NULL PRIMARY KEY , Type INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,AddToStateObjectParent BLOB  ,FOREIGN KEY(AddToStateObjectParent) REFERENCES state_objects(Key));
CREATE TABLE shader_bytecode (Key BLOB NOT NULL PRIMARY KEY , Type TEXT  ,Bytecode BLOB  );
CREATE TABLE exports (Key BLOB NOT NULL PRIMARY KEY , Name TEXT NOT NULL ,ExportToRename TEXT  ,Flags INTEGER NOT NULL );
CREATE TABLE depth_stencil_op_descs (Key BLOB NOT NULL PRIMARY KEY , StencilFailOp INTEGER NOT NULL ,StencilDepthFailOp INTEGER NOT NULL ,StencilPassOp INTEGER NOT NULL ,StencilFunc INTEGER NOT NULL ,StencilReadMask INTEGER NOT NULL ,StencilWriteMask INTEGER NOT NULL );
CREATE TABLE depth_stencil_descs (Key BLOB NOT NULL PRIMARY KEY , DepthEnable INTEGER NOT NULL ,DepthWriteMask INTEGER NOT NULL ,DepthFunc INTEGER NOT NULL ,StencilEnable INTEGER NOT NULL ,FrontFace BLOB NOT NULL ,BackFace BLOB NOT NULL ,DepthBoundsTestEnable INTEGER NOT NULL ,FOREIGN KEY(FrontFace) REFERENCES depth_stencil_op_descs(Key),FOREIGN KEY(BackFace) REFERENCES depth_stencil_op_descs(Key));
CREATE TABLE render_target_formats (Key BLOB NOT NULL PRIMARY KEY , RTFormat0 INTEGER NOT NULL ,RTFormat1 INTEGER NOT NULL ,RTFormat2 INTEGER NOT NULL ,RTFormat3 INTEGER NOT NULL ,RTFormat4 INTEGER NOT NULL ,RTFormat5 INTEGER NOT NULL ,RTFormat6 INTEGER NOT NULL ,RTFormat7 INTEGER NOT NULL ,NumRenderTargets INTEGER NOT NULL );
CREATE TABLE render_target_blend_descs (Key BLOB NOT NULL PRIMARY KEY , BlendEnable INTEGER NOT NULL ,LogicOpEnable INTEGER NOT NULL ,SrcBlend INTEGER NOT NULL ,DestBlend INTEGER NOT NULL ,BlendOp INTEGER NOT NULL ,SrcBlendAlpha INTEGER NOT NULL ,DestBlendAlpha INTEGER NOT NULL ,BlendOpAlpha INTEGER NOT NULL ,LogicOp INTEGER NOT NULL ,RenderTargetWriteMask INTEGER NOT NULL );
CREATE TABLE blend_descs (Key BLOB NOT NULL PRIMARY KEY , AlphaToCoverageEnable INTEGER NOT NULL ,IndependentBlendEnable INTEGER NOT NULL ,RenderTarget0 BLOB  ,RenderTarget1 BLOB  ,RenderTarget2 BLOB  ,RenderTarget3 BLOB  ,RenderTarget4 BLOB  ,RenderTarget5 BLOB  ,RenderTarget6 BLOB  ,RenderTarget7 BLOB  ,FOREIGN KEY(RenderTarget0) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget1) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget2) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget3) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget4) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget5) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget6) REFERENCES render_target_blend_descs(Key),FOREIGN KEY(RenderTarget7) REFERENCES render_target_blend_descs(Key));
CREATE TABLE rasterizer_descs (Key BLOB NOT NULL PRIMARY KEY , FillMode INTEGER NOT NULL ,CullMode INTEGER NOT NULL ,FrontCounterClockwise INTEGER NOT NULL ,DepthBias REAL NOT NULL ,DepthBiasClamp REAL NOT NULL ,SlopeScaledDepthBias REAL NOT NULL ,DepthClipEnable INTEGER NOT NULL ,LineRasterizationMode INTEGER NOT NULL ,ForcedSampleCount INTEGER NOT NULL ,ConservativeRaster INTEGER NOT NULL );
CREATE TABLE view_instancing_descs (Key BLOB NOT NULL PRIMARY KEY , ViewInstanceCount INTEGER NOT NULL ,RenderFlags INTEGER NOT NULL ,ViewportArrayIndex0 INTEGER  ,RenderTargetArrayIndex0 INTEGER  ,ViewportArrayIndex1 INTEGER  ,RenderTargetArrayIndex1 INTEGER  ,ViewportArrayIndex2 INTEGER  ,RenderTargetArrayIndex2 INTEGER  ,ViewportArrayIndex3 INTEGER  ,RenderTargetArrayIndex3 INTEGER  );
CREATE TABLE so_declarations (Key BLOB NOT NULL PRIMARY KEY , Stream INTEGER NOT NULL ,SemanticName TEXT NOT NULL ,SemanticIndex INTEGER NOT NULL ,StartComponent INTEGER NOT NULL ,ComponentCount INTEGER NOT NULL ,OutputSlot INTEGER NOT NULL );
CREATE TABLE stream_out_descs (Key BLOB NOT NULL PRIMARY KEY , BufferStride0 INTEGER NOT NULL ,BufferStride1 INTEGER NOT NULL ,BufferStride2 INTEGER NOT NULL ,BufferStride3 INTEGER NOT NULL ,NumStrides INTEGER NOT NULL ,RasterizedStream INTEGER NOT NULL );
CREATE TABLE rt_hit_groups (Key BLOB NOT NULL PRIMARY KEY , HitGroupExport TEXT NOT NULL ,Type INTEGER NOT NULL ,AnyHitShaderImport TEXT  ,ClosestHitShaderImport TEXT  ,IntersectionShaderImport TEXT  );
CREATE TABLE rt_shader_config (Key BLOB NOT NULL PRIMARY KEY , MaxPayloadSizeInBytes INTEGER NOT NULL ,MaxAttributeSizeInBytes INTEGER NOT NULL );
CREATE TABLE rt_pipeline_config (Key BLOB NOT NULL PRIMARY KEY , MaxTraceRecursionDepth INTEGER NOT NULL ,Flags INTEGER NOT NULL );
CREATE TABLE dxil_subobject_to_exports_associations (Key BLOB NOT NULL PRIMARY KEY , SubobjectToAssociate TEXT NOT NULL );
CREATE TABLE subobject_to_exports_associations (Key BLOB NOT NULL PRIMARY KEY , SubobjectType INTEGER NOT NULL ,SubobjectKey BLOB NOT NULL );
CREATE TABLE generic_programs (Key BLOB NOT NULL PRIMARY KEY , ProgramName TEXT  ,InputLayout BLOB  ,DepthStencilDesc BLOB  ,RenderTargetFormats BLOB  ,BlendDesc BLOB  ,RasterizerDesc BLOB  ,ViewInstancingDesc BLOB  ,StreamOutDesc BLOB  ,SampleDesc_Count INTEGER  ,SampleDesc_Quality INTEGER  ,SampleMask INTEGER  ,IBStripCutValue INTEGER  ,PrimitiveTopology INTEGER  ,DSVFormat INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,FOREIGN KEY(DepthStencilDesc) REFERENCES depth_stencil_descs(Key),FOREIGN KEY(RenderTargetFormats) REFERENCES render_target_formats(Key),FOREIGN KEY(BlendDesc) REFERENCES blend_descs(Key),FOREIGN KEY(RasterizerDesc) REFERENCES rasterizer_descs(Key),FOREIGN KEY(ViewInstancingDesc) REFERENCES view_instancing_descs(Key),FOREIGN KEY(StreamOutDesc) REFERENCES stream_out_descs(Key));
CREATE TABLE pipeline_states (Key BLOB NOT NULL PRIMARY KEY , RootSignature BLOB  ,InputLayout BLOB  ,ByteCode_VS BLOB  ,ByteCode_PS BLOB  ,ByteCode_HS BLOB  ,ByteCode_DS BLOB  ,ByteCode_GS BLOB  ,ByteCode_AS BLOB  ,ByteCode_MS BLOB  ,ByteCode_CS BLOB  ,DepthStencilDesc BLOB  ,RenderTargetFormats BLOB  ,BlendDesc BLOB  ,RasterizerDesc BLOB  ,ViewInstancingDesc BLOB  ,StreamOutDesc BLOB  ,SampleDesc_Count INTEGER  ,SampleDesc_Quality INTEGER  ,SampleMask INTEGER  ,IBStripCutValue INTEGER  ,PrimitiveTopology INTEGER  ,DSVFormat INTEGER  ,NodeMask INTEGER  ,Flags INTEGER  ,FOREIGN KEY(RootSignature) REFERENCES root_signatures(Key),FOREIGN KEY(ByteCode_VS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_PS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_HS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_DS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_GS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_AS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_MS) REFERENCES shader_bytecode(Key),FOREIGN KEY(ByteCode_CS) REFERENCES shader_bytecode(Key),FOREIGN KEY(DepthStencilDesc) REFERENCES depth_stencil_descs(Key),FOREIGN KEY(RenderTargetFormats) REFERENCES render_target_formats(Key),FOREIGN KEY(BlendDesc) REFERENCES blend_descs(Key),FOREIGN KEY(RasterizerDesc) REFERENCES rasterizer_descs(Key),FOREIGN KEY(ViewInstancingDesc) REFERENCES view_instancing_descs(Key),FOREIGN KEY(StreamOutDesc) REFERENCES stream_out_descs(Key));
CREATE TABLE work_graphs (Key BLOB NOT NULL PRIMARY KEY , ProgramName TEXT NOT NULL ,Flags INTEGER NOT NULL );
CREATE TABLE node_ids (Key BLOB NOT NULL PRIMARY KEY , Name TEXT NOT NULL ,ArrayIndex INTEGER NOT NULL );
CREATE TABLE node_output_overrides (Key BLOB NOT NULL PRIMARY KEY , OutputIndex INTEGER NOT NULL ,NewName BLOB  ,AllowSparseNodes INTEGER  ,MaxRecords INTEGER  ,MaxRecordsSharedWithOutputIndex INTEGER  ,FOREIGN KEY(NewName) REFERENCES node_ids(Key));
CREATE TABLE shader_nodes (Key BLOB NOT NULL PRIMARY KEY , ShaderOrProgram TEXT NOT NULL ,NodeType INTEGER NOT NULL ,OverridesType INTEGER NOT NULL ,LocalRootArgumentsTableIndex INTEGER  ,ProgramEntry INTEGER  ,NewName BLOB  ,ShareInputOf BLOB  ,DispatchGridX INTEGER  ,DispatchGridY INTEGER  ,DispatchGridZ INTEGER  ,MaxDispatchGridX INTEGER  ,MaxDispatchGridY INTEGER  ,MaxDispatchGridZ INTEGER  ,MaxInputRecordsPerGraphEntryRecord_RecordCount INTEGER  ,MaxInputRecordsPerGraphEntryRecord_bCountSharedAcrossNodeArray INTEGER  ,FOREIGN KEY(NewName) REFERENCES node_ids(Key),FOREIGN KEY(ShareInputOf) REFERENCES node_ids(Key));
CREATE TABLE input_layout_to_input_element_associations (InputLayoutKey BLOB NOT NULL ,InputElementKey BLOB NOT NULL ,FOREIGN KEY(InputElementKey) REFERENCES input_element_descs(Key),UNIQUE(InputLayoutKey, InputElementKey));
CREATE TABLE stream_output_desc_to_stream_output_decl_associations (StreamOutDescKey BLOB NOT NULL ,StreamOutDeclKey BLOB NOT NULL ,FOREIGN KEY(StreamOutDescKey) REFERENCES stream_out_descs(Key),FOREIGN KEY(StreamOutDeclKey) REFERENCES so_declarations(Key),UNIQUE(StreamOutDescKey, StreamOutDeclKey));
CREATE TABLE so_to_global_rs_associations (StateObjectKey BLOB NOT NULL ,RootSignatureKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(RootSignatureKey) REFERENCES root_signatures(Key),UNIQUE(StateObjectKey, RootSignatureKey));
CREATE TABLE so_to_local_rs_associations (StateObjectKey BLOB NOT NULL ,RootSignatureKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(RootSignatureKey) REFERENCES root_signatures(Key),UNIQUE(StateObjectKey, RootSignatureKey));
CREATE TABLE so_to_dxil_lib_associations (StateObjectKey BLOB NOT NULL ,DxilLibKey BLOB NOT NULL ,ExportKey BLOB  ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(DxilLibKey) REFERENCES shader_bytecode(Key),FOREIGN KEY(ExportKey) REFERENCES exports(Key),UNIQUE(StateObjectKey, DxilLibKey, ExportKey));
CREATE UNIQUE INDEX so_to_dxil_lib_associations_partial_index ON so_to_dxil_lib_associations(StateObjectKey,DxilLibKey) WHERE ExportKey IS NULL;
CREATE TABLE so_to_existing_so_associations (StateObjectKey BLOB NOT NULL ,ExistingStateObjectKey BLOB NOT NULL ,ExportKey BLOB  ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ExistingStateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ExportKey) REFERENCES exports(Key),UNIQUE(StateObjectKey, ExistingStateObjectKey, ExportKey));
CREATE UNIQUE INDEX so_to_existing_so_associations_partial_index ON so_to_existing_so_associations(StateObjectKey,ExistingStateObjectKey) WHERE ExportKey IS NULL;
CREATE TABLE so_to_hit_group_associations (StateObjectKey BLOB NOT NULL ,HitGroupKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(HitGroupKey) REFERENCES rt_hit_groups(Key),UNIQUE(StateObjectKey, HitGroupKey));
CREATE TABLE so_to_rt_shader_config_associations (StateObjectKey BLOB NOT NULL ,ShaderConfigKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(ShaderConfigKey) REFERENCES rt_shader_config(Key),UNIQUE(StateObjectKey, ShaderConfigKey));
CREATE TABLE so_to_rt_pipeline_config_associations (StateObjectKey BLOB NOT NULL ,PipelineConfigKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(PipelineConfigKey) REFERENCES rt_pipeline_config(Key),UNIQUE(StateObjectKey, PipelineConfigKey));
CREATE TABLE so_to_dxil_subobject_to_exports_associations (StateObjectKey BLOB NOT NULL ,DxilSubobjectToExportsAssociationKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(DxilSubobjectToExportsAssociationKey) REFERENCES dxil_subobject_to_exports_associations(Key),UNIQUE(StateObjectKey, DxilSubobjectToExportsAssociationKey));
CREATE TABLE so_to_subobject_to_exports_associations (StateObjectKey BLOB NOT NULL ,SubobjectToExportsAssociationKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(SubobjectToExportsAssociationKey) REFERENCES subobject_to_exports_associations(Key),UNIQUE(StateObjectKey, SubobjectToExportsAssociationKey));
CREATE TABLE so_to_generic_program_associations (StateObjectKey BLOB NOT NULL ,GenericProgramKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(GenericProgramKey) REFERENCES generic_programs(Key),UNIQUE(StateObjectKey, GenericProgramKey));
CREATE TABLE so_to_work_graph_associations (StateObjectKey BLOB NOT NULL ,WorkGraphKey BLOB NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key),FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),UNIQUE(StateObjectKey, WorkGraphKey));
CREATE TABLE work_graph_to_entrypoint_node_id_associations (WorkGraphKey BLOB NOT NULL ,NodeIDKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),FOREIGN KEY(NodeIDKey) REFERENCES node_ids(Key),UNIQUE(WorkGraphKey, NodeIDKey));
CREATE TABLE workgraph_node_to_node_output_overrides_associations (WorkGraphNodeKey BLOB NOT NULL ,NodeOutputOverridesKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphNodeKey) REFERENCES shader_nodes(Key),FOREIGN KEY(NodeOutputOverridesKey) REFERENCES node_output_overrides(Key),UNIQUE(WorkGraphNodeKey, NodeOutputOverridesKey));
CREATE TABLE work_graph_to_work_graph_node_associations (WorkGraphKey BLOB NOT NULL ,WorkGraphNodeKey BLOB NOT NULL ,FOREIGN KEY(WorkGraphKey) REFERENCES work_graphs(Key),FOREIGN KEY(WorkGraphNodeKey) REFERENCES shader_nodes(Key),UNIQUE(WorkGraphKey, WorkGraphNodeKey));
CREATE TABLE string_associations (OwningTableKey BLOB  ,Value TEXT NOT NULL ,UNIQUE(OwningTableKey, Value));
CREATE UNIQUE INDEX string_associations_partial_index ON string_associations(Value) WHERE OwningTableKey IS NULL;
CREATE TABLE groups (Key BLOB NOT NULL PRIMARY KEY , Version INTEGER NOT NULL ,PSOKey BLOB  ,SOKey BLOB  ,FOREIGN KEY(PSOKey) REFERENCES pipeline_states(Key),FOREIGN KEY(SOKey) REFERENCES state_objects(Key));
CREATE TABLE app_id (id INTEGER NOT NULL PRIMARY KEY , exe TEXT NOT NULL ,app_name TEXT NOT NULL ,engine_name TEXT  ,app_version INTEGER NOT NULL ,engine_version INTEGER NOT NULL ,app_guid BLOB  );
CREATE TABLE state_object_features (StateObjectKey BLOB NOT NULL ,FeatureKey INTEGER NOT NULL ,FOREIGN KEY(StateObjectKey) REFERENCES state_objects(Key) ,FOREIGN KEY(FeatureKey) REFERENCES features(Key) ,UNIQUE(StateObjectKey, FeatureKey));
CREATE TABLE pipeline_state_features (PipelineStateKey BLOB NOT NULL ,FeatureKey INTEGER NOT NULL ,FOREIGN KEY(PipelineStateKey) REFERENCES pipeline_states(Key) ,FOREIGN KEY(FeatureKey) REFERENCES features(Key) ,UNIQUE(PipelineStateKey, FeatureKey));
```

<a id="partial-program-tables"></a>

#### Optional `PartialPrograms` tables

```sql
CREATE TABLE partial_graphics_programs (
    Key                              BLOB    NOT NULL PRIMARY KEY,
    ProgramType                      INTEGER NOT NULL,
    PrerasterizationFields           BLOB,
    PixelShaderFields                BLOB,
    OutputLinkageSignature           BLOB,
    PrerasterizationOutputLinkageSig BLOB,
    FOREIGN KEY(PrerasterizationFields)           REFERENCES partial_program_prerasterization_fields(Key),
    FOREIGN KEY(PixelShaderFields)                REFERENCES partial_program_pixel_shader_fields(Key),
    FOREIGN KEY(OutputLinkageSignature)           REFERENCES output_linkage_signatures(Key),
    FOREIGN KEY(PrerasterizationOutputLinkageSig) REFERENCES prerasterization_output_linkage_signatures(Key));

CREATE TABLE partial_program_prerasterization_fields (
    Key                          BLOB    NOT NULL PRIMARY KEY,
    ExcludePS                    INTEGER NOT NULL,
    LateLinkInputLayoutSubobject INTEGER NOT NULL);

CREATE TABLE partial_program_pixel_shader_fields (
    Key                                 BLOB    NOT NULL PRIMARY KEY,
    LineRasterizationMode               INTEGER NOT NULL,
    ForcedSampleCount                   INTEGER NOT NULL,
    AlphaToCoverageEnable               INTEGER NOT NULL,
    DualSourceBlendEnable               INTEGER NOT NULL,
    LateLinkRasterizerSubobject         INTEGER NOT NULL,
    LateLinkBlendSubobject              INTEGER NOT NULL,
    LateLinkSampleMaskSubobject         INTEGER NOT NULL,
    LateLinkSampleDescSubobject         INTEGER NOT NULL,
    LateLinkDepthStencilFormatSubobject INTEGER NOT NULL,
    LateLinkRenderTargetFormatSubobject INTEGER NOT NULL,
    LateLinkDepthStencilSubobject       INTEGER NOT NULL);

CREATE TABLE output_linkage_signatures (Key BLOB NOT NULL PRIMARY KEY);
CREATE TABLE prerasterization_output_linkage_signatures (Key BLOB NOT NULL PRIMARY KEY);

CREATE TABLE output_linkage_elements (
    Key            BLOB    NOT NULL PRIMARY KEY,
    SemanticName   TEXT    NOT NULL,
    SemanticIndex  INTEGER NOT NULL,
    StartComponent INTEGER NOT NULL,
    ComponentCount INTEGER NOT NULL);

CREATE TABLE prerasterization_output_linkage_elements (
    Key            BLOB    NOT NULL PRIMARY KEY,
    SemanticName   TEXT    NOT NULL,
    SemanticIndex  INTEGER NOT NULL,
    StartComponent INTEGER NOT NULL,
    ComponentCount INTEGER NOT NULL);

CREATE TABLE so_to_partial_graphics_program_associations (
    StateObjectKey            BLOB NOT NULL,
    PartialGraphicsProgramKey BLOB NOT NULL,
    FOREIGN KEY(StateObjectKey)            REFERENCES state_objects(Key),
    FOREIGN KEY(PartialGraphicsProgramKey) REFERENCES partial_graphics_programs(Key),
    UNIQUE(StateObjectKey, PartialGraphicsProgramKey));

CREATE TABLE output_linkage_signature_to_element_associations (
    OutputLinkageSignatureKey BLOB NOT NULL,
    ElementKey                BLOB NOT NULL,
    FOREIGN KEY(OutputLinkageSignatureKey) REFERENCES output_linkage_signatures(Key),
    FOREIGN KEY(ElementKey)                REFERENCES output_linkage_elements(Key),
    UNIQUE(OutputLinkageSignatureKey, ElementKey));

CREATE TABLE prerasterization_output_linkage_signature_to_element_associations (
    PrerasterizationOutputLinkageSignatureKey BLOB NOT NULL,
    ElementKey                                BLOB NOT NULL,
    FOREIGN KEY(PrerasterizationOutputLinkageSignatureKey) REFERENCES prerasterization_output_linkage_signatures(Key),
    FOREIGN KEY(ElementKey)                                REFERENCES prerasterization_output_linkage_elements(Key),
    UNIQUE(PrerasterizationOutputLinkageSignatureKey, ElementKey));
```
