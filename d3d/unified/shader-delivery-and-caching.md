<a id="shader-delivery-and-caching"></a>

# Shader delivery and caching

The D3D12 runtime and driver can implicitly cache the results of converting and compiling shader bytecode. An application that generates or specializes shaders at run time can avoid repeating that work by storing the resulting bytecode in a [cache session](#cache-sessions) under a key it chooses.

[Offline driver/pipeline compilation](offline-compilation.md#compiler-runtime-design)
produces vendor-dependent pipeline state and state object output from DXBC or
DXIL bytecode. Its [compiler cache sessions](offline-compilation.md#output-storage)
store typed compilation results and group mappings rather than
application-selected opaque values.

For [Advanced Shader Delivery](advanced-shader-delivery.md#advanced-shader-delivery),
an application can [select a cache session](#psdb-subobject) for precompiled
shader lookup during pipeline state or state object creation.

<a id="cache-support"></a>

## Cache support and availability

`D3D12_SHADER_CACHE_SUPPORT_FLAGS` describes the `SupportFlags` output of
[`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache).
[`D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT`](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
reports the ABI range used for [database compatibility](runtime-cache-discovery.md#compatibility).

On Windows, both the shader cache ABI query and [explicit PSDB support](#explicit-psdbs) require the runtime and driver to negotiate shader caching version `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0114_0` or later.

<a id="d3d12-shader-cache-support-flags"></a>

### D3D12_SHADER_CACHE_SUPPORT_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_SUPPORT_FLAGS
{
    D3D12_SHADER_CACHE_SUPPORT_NONE                     = 0x0,
    D3D12_SHADER_CACHE_SUPPORT_SINGLE_PSO               = 0x1, // Always supported
    D3D12_SHADER_CACHE_SUPPORT_LIBRARY                  = 0x2,
    D3D12_SHADER_CACHE_SUPPORT_AUTOMATIC_INPROC_CACHE   = 0x4,
    D3D12_SHADER_CACHE_SUPPORT_AUTOMATIC_DISK_CACHE     = 0x8,
    D3D12_SHADER_CACHE_SUPPORT_DRIVER_MANAGED_CACHE     = 0x10,
    D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR     = 0x20,
    D3D12_SHADER_CACHE_SUPPORT_SHADER_SESSION_DELETE    = 0x40,
    D3D12_SHADER_CACHE_SUPPORT_TRIM_WHEN_FULL           = 0x100,
    D3D12_SHADER_CACHE_SUPPORT_RESERVE_MAXIMUM_SIZE     = 0x200,
    D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE          = 0x400,
    D3D12_SHADER_CACHE_SUPPORT_DELETE_BY_DESC           = 0x800,
    D3D12_SHADER_CACHE_SUPPORT_STORE_DO_NOT_EVICT       = 0x1000,
    D3D12_SHADER_CACHE_SUPPORT_SESSION_INFO             = 0x2000,
    D3D12_SHADER_CACHE_SUPPORT_TRIM_TO                  = 0x4000,
    D3D12_SHADER_CACHE_SUPPORT_SESSION_DESC1            = 0x8000,
} D3D12_SHADER_CACHE_SUPPORT_FLAGS;
```

Flag names in the following table omit the `D3D12_SHADER_CACHE_SUPPORT_` prefix.

| Flag | Meaning |
| --- | --- |
| `NONE` | No shader cache support bits. |
| `SINGLE_PSO` | Supports the `CachedPSO` member of graphics and compute PSO descriptions. This is always supported. |
| `LIBRARY` | Supports application-controlled PSO grouping/caching through `ID3D12PipelineLibrary`. |
| `AUTOMATIC_INPROC_CACHE` | OS-managed compiled-shader cache in memory during the application's current run. |
| `AUTOMATIC_DISK_CACHE` | OS-managed compiled-shader cache on disk for future application runs. |
| `DRIVER_MANAGED_CACHE` | Reports the presence of a cache managed by the driver. |
| `SHADER_CONTROL_CLEAR` | Reports support for [`CLEAR`](#id3d12device9-shadercachecontrol) alone without developer mode. |
| `SHADER_SESSION_DELETE` | Reports support for deleting shader cache sessions. |
| `TRIM_WHEN_FULL` | Supports eviction when a disk-backed cache fills. |
| `RESERVE_MAXIMUM_SIZE` | Supports reserving the maximum file size. |
| `STORE_OVERWRITE` | Supports `OVERWRITE` in [`StoreValue1`](#id3d12shadercachesession1storevalue1). |
| `DELETE_BY_DESC` | Supports [`DeleteShaderCache`](#id3d12device16-deleteshadercache) by description. |
| `STORE_DO_NOT_EVICT` | Supports `DO_NOT_EVICT` in [`StoreValue1`](#id3d12shadercachesession1storevalue1). |
| `SESSION_INFO` | Supports [`GetSessionInfo`](#id3d12shadercachesession1getsessioninfo). |
| `TRIM_TO` | Supports [`TrimTo`](#id3d12shadercachesession1trimto). |
| `SESSION_DESC1` | Supports an application-specified disk cache directory. |

<a id="explicit-psdbs"></a>

### D3D12_FEATURE_DATA_EXPLICIT_PSDBS

Query: `D3D12_FEATURE_EXPLICIT_PSDBS` with
[`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).
Pass `sizeof(D3D12_FEATURE_DATA_EXPLICIT_PSDBS)` as `FeatureSupportDataSize`.

```cpp
typedef struct D3D12_FEATURE_DATA_EXPLICIT_PSDBS {
    BOOL ExplicitPsdbsSupported;
} D3D12_FEATURE_DATA_EXPLICIT_PSDBS;
```

#### Members

`ExplicitPsdbsSupported`

[out] On Windows, the runtime writes `TRUE` if the [negotiated shader caching version](#cache-support) supports explicit PSDBs. Otherwise, including on non-Win32 platforms, it writes `FALSE`. An otherwise valid query returns `S_OK` in either case.

To open a `FILE` or `REGISTERED` session or select any
non-null session for precompiled lookup, the application must also configure an
[application identity](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity)
before creating the device. Automatic registration discovery and executable
name fallback do not supply this input.

<a id="cache-sessions"></a>

## Application-owned cache sessions

Windows includes a component called D3DSCache, which is a DirectX Shader Cache. This component manages caches of key/value pairs which are:
* UWP friendly
* Integrated with disk cleanup and other OS policy
* Versioned
* Accessible to applications through cache sessions

D3DSCache also serves these runtime and driver purposes:
1. As an alternative to IHV-provided custom-built shader caches for driver shader compilations or other transient data
2. For D3D12 applications which provide DXBC shaders, but drivers want DXIL, D3D12 will perform this conversion and cache the result

Application cache sessions enable applications to cache DXBC, DXIL, or other intermediate shader code representations, tied to some opaque key. For example, an app might have an input pre-compiled shader, combined with some set of constants, which map to a specialized variation of that shader. The first time the app sees a specific combination of (shader + constants), i.e. the key, they would perform the specialization and cache the result. The next time they see it, they can look it up from the cache.

<a id="d3d12-shader-cache-mode"></a>

### D3D12_SHADER_CACHE_MODE

```cpp
typedef enum D3D12_SHADER_CACHE_MODE
{
    D3D12_SHADER_CACHE_MODE_MEMORY,
    D3D12_SHADER_CACHE_MODE_DISK,
    D3D12_SHADER_CACHE_MODE_FILE,
    D3D12_SHADER_CACHE_MODE_REGISTERED,
} D3D12_SHADER_CACHE_MODE;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_MODE_MEMORY` | There is no backing file for this cache. All stores are discarded when the last session for that underlying cache is destroyed. |
| `D3D12_SHADER_CACHE_MODE_DISK` | The session is backed by files on disk, that will persist from run to run, unless cleared. |
| `D3D12_SHADER_CACHE_MODE_FILE` | The application names a database file. |
| `D3D12_SHADER_CACHE_MODE_REGISTERED` | The runtime opens a registered component's database read-only for the current adapter family. |

`DISK` caches can be cleared in one of these ways:
1. Explicitly, by calling [`SetDeleteOnDestroy`](#id3d12shadercachesession-setdeleteondestroy) on a writable session, and then releasing all corresponding sessions.
2. Explicitly, by calling [`ShaderCacheControl`](#id3d12device9-shadercachecontrol) with `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` and `CLEAR`.
3. Implicitly, on a [version mismatch](#session-identity) when reopening a writable cache.
4. Externally, by the disk cleanup utility enumerating it and clearing it. This will not happen for caches created with the `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` flag.
5. Manually, by deleting the backing files for `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` caches. The application must first release all corresponding sessions that can access those files. The application should not attempt to do this for caches stored outside of the working directory.
6. Explicitly, by calling [`DeleteShaderCache`](#id3d12device16-deleteshadercache) with the cache description.

<a id="d3d12-shader-cache-flags"></a>

### D3D12_SHADER_CACHE_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_FLAGS
{
    D3D12_SHADER_CACHE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_FLAG_DRIVER_VERSIONED = 0x1,
    D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR = 0x2,
    D3D12_SHADER_CACHE_FLAG_RESERVE_MAXIMUM_SIZE = 0x4,
    D3D12_SHADER_CACHE_FLAG_TRIM_WHEN_FULL = 0x8,
    D3D12_SHADER_CACHE_FLAG_READ_ONLY = 0x10,
    D3D12_SHADER_CACHE_FLAG_OPEN_EXISTING_ONLY = 0x20,
} D3D12_SHADER_CACHE_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_FLAG_NONE` | No flags. |
| `D3D12_SHADER_CACHE_FLAG_DRIVER_VERSIONED` | The cache is implicitly versioned by the driver being used. Caches created this way are stored side-by-side for each adapter on which the application runs for multi-GPU systems. The `Version` field in the cache description is used as an additional constraint. |
| `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR` | By default, caches are stored in temporary storage, and can be cleared by disk cleanup. When this flag is used (not valid for UWP apps), the cache is instead stored in the current working directory. |
| `D3D12_SHADER_CACHE_FLAG_RESERVE_MAXIMUM_SIZE` | Reserve space for the specified maximum file size. |
| `D3D12_SHADER_CACHE_FLAG_TRIM_WHEN_FULL` | Evict entries to make room when the cache fills. |
| `D3D12_SHADER_CACHE_FLAG_READ_ONLY` | Open an existing cache for reading only. |
| `D3D12_SHADER_CACHE_FLAG_OPEN_EXISTING_ONLY` | Do not create a missing cache. |

<a id="d3d12-shader-cache-session-desc"></a>

### D3D12_SHADER_CACHE_SESSION_DESC

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_MODE Mode;
    D3D12_SHADER_CACHE_FLAGS Flags;

    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;

    UINT MaximumValueFileSizeBytes;

    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_DESC;
```

| Field | Description |
| --- | --- |
| `Identifier` | A unique identifier for this specific cache. Sessions in the same process with the same [effective cache identity](#session-identity) share storage. |
| `Mode` | Determines what kind of cache to create/open. |
| `Flags` | Modifies behavior of the cache. |
| `MaximumInMemoryCacheSizeBytes` | In `MEMORY` mode, controls the byte size policy for the in-memory cache. It does not impose a separate temporary entry cache limit in `DISK` mode. |
| `MaximumInMemoryCacheEntries` | Legacy ABI field. The cache ignores it for capacity and eviction. `GetDesc` echoes this input field. |
| `MaximumValueFileSizeBytes` | In `DISK` mode, controls the byte size policy for the backing cache. It is not the `MEMORY` mode byte quota. |
| `Version` | Additional application [version constraint](#session-identity). |

`Identifier` must be a non-null, non-reserved GUID. `Mode` must be [memory or disk](#d3d12-shader-cache-mode). `Flags` must be `NONE` or a combination of the [shader cache flags](#d3d12-shader-cache-flags) `DRIVER_VERSIONED` and `USE_WORKING_DIR`.

To test a non-null `Identifier` for reservation, call [`CreateShaderCacheSession`](#id3d12device9-createshadercachesession) with `Mode` set to `MEMORY`, `Flags` set to `NONE` and `ppvSession` set to null. With application-managed caching enabled, the method returns `E_INVALIDARG` for a reserved identifier and `S_FALSE` for a valid identifier. This test does not open the cache or check its version.

No fixed default limits are specified. The applicable cache policy can
reinterpret fields in the session description, including zero-valued size fields, when it
resolves the session's configuration. A zero field does not promise a particular
fixed byte quota or unlimited storage. [GetDesc](#id3d12shadercachesession-getdesc)
reports the resolved session description.

<a id="session-identity"></a>

### Session identity, limits and concurrency

The identifier and version rules below apply to `MEMORY` and `DISK`. For
`FILE` and `REGISTERED`, see [Database files and registered components](#psdb-files).

The executable that created the cache owns its namespace. Caches with
different identifiers are stored side-by-side. `DRIVER_VERSIONED` adds
adapter and driver identity. Sessions in one process with the same effective
cache identity share storage.

An additional session for a live cache does not change the cache description.
Reopening the cache neither resizes it nor turns an existing memory cache into
a disk cache.

For both `MEMORY` and `DISK`, a `Version` mismatch while a corresponding
session is open causes creation to return `DXGI_ERROR_ALREADY_EXISTS`.
A disk session reopens an existing cache with the same effective identity
and `Version`. If no corresponding session is open and neither `READ_ONLY`
nor `OPEN_EXISTING_ONLY` is set, the runtime clears and re-creates the disk
cache on a version mismatch. Read-only opens cannot reset it.

In `MEMORY` mode, eviction follows the in-memory cache's byte size policy.
A store that cannot fit within the applicable byte size policy can return
`DXGI_ERROR_CACHE_FULL`.

<a id="session-desc1"></a>

### D3D12_SHADER_CACHE_SESSION_DESC1

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_MEMORY_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_FLAGS Flags;
    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;
    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_MEMORY_DESC;

typedef struct D3D12_SHADER_CACHE_SESSION_DISK_DESC
{
    GUID Identifier;
    D3D12_SHADER_CACHE_FLAGS Flags;
    LPCWSTR pDirectory;
    UINT MaximumInMemoryCacheSizeBytes;
    UINT MaximumInMemoryCacheEntries;
    UINT64 MaximumValueFileSizeBytes;
    UINT64 Version;
} D3D12_SHADER_CACHE_SESSION_DISK_DESC;
```

```cpp
typedef struct D3D12_SHADER_CACHE_SESSION_DESC1
{
    D3D12_SHADER_CACHE_MODE Mode;

    union
    {
        D3D12_SHADER_CACHE_SESSION_MEMORY_DESC Memory;
        D3D12_SHADER_CACHE_SESSION_DISK_DESC Disk;
        D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC Registered;
        D3D12_SHADER_CACHE_SESSION_FILE_DESC File;
    };
} D3D12_SHADER_CACHE_SESSION_DESC1;
```

#### Members

`Mode`

Selects the active [cache mode](#d3d12-shader-cache-mode) and union member.

`Memory`

For `MEMORY`, use the identifier, in-memory limits, version and flags of
[D3D12_SHADER_CACHE_SESSION_DESC](#d3d12-shader-cache-session-desc).

`Disk`

For `DISK`, the same common fields apply. `MaximumValueFileSizeBytes` is
a 64-bit limit of at most [`1073741823 * 4096` bytes](#cache-file-limits). A non-null `pDirectory` specifies the cache directory,
requires `SESSION_DESC1` support and excludes `USE_WORKING_DIR`.
The [disk flags](#d3d12-shader-cache-flags) also allow read-only access,
opening existing caches only, [trimming and reservation](#cache-file-options).

`Registered`

For `REGISTERED`, supply a [component name](#psdb-files).

`File`

For `FILE`, supply a [file description](#psdb-files).

<a id="psdb-files"></a>

### Database files and registered components

A `FILE` session opens an application-specified path. For `REGISTERED`, the runtime resolves the path from a registered component name.

```cpp
typedef enum D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAG_NONE = 0x0,
} D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC
{
    LPCWSTR pComponentName;
    D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC;

typedef struct D3D12_CACHE_FILE_DESC
{
    D3D12_CACHE_VALUE_TYPE_FLAGS Types;
    UINT64 MaximumSizeBytes;
    LPCWSTR pPath;
} D3D12_CACHE_FILE_DESC;

typedef enum D3D12_SHADER_CACHE_SESSION_FILE_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_READ_ONLY = 0x1,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_TRIM_WHEN_FULL = 0x2,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_RESERVE_MAXIMUM_SIZE = 0x4,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_OPEN_EXISTING_ONLY = 0x8,
    D3D12_SHADER_CACHE_SESSION_FILE_FLAG_ALLOW_CACHE_RESET = 0x10,
} D3D12_SHADER_CACHE_SESSION_FILE_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_FILE_DESC
{
    const D3D12_CACHE_FILE_DESC * pDescs;
    UINT NumDescs;
    D3D12_SHADER_CACHE_SESSION_FILE_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_FILE_DESC;
```

#### Members

##### D3D12_SHADER_CACHE_SESSION_REGISTERED_DESC

`pComponentName`

Supply a non-null name for a component registered for this application.
The runtime resolves the component's [precompiled cache path](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath)
for the current adapter family. The name `default` is reserved for
[automatic discovery](runtime-cache-discovery.md#default-discovery).

<a id="registered-component-flags"></a>

`Flags`

Must be `D3D12_SHADER_CACHE_SESSION_REGISTERED_FLAG_NONE`.

<a id="file-description-array"></a>

##### D3D12_SHADER_CACHE_SESSION_FILE_DESC

`pDescs`

The application must supply a non-null pointer to `NumDescs` [file descriptions](#d3d12_cache_file_desc).

`NumDescs`

Must be 1.

<a id="cache-file-options"></a>
<a id="file-flags"></a>

`Flags`

Controls database access, creation, and storage behavior.

Flag names in the following table omit the `D3D12_SHADER_CACHE_SESSION_FILE_FLAG_` prefix.

| Flag | Meaning |
| --- | --- |
| `NONE` | Open or create the database for read-write access. |
| `READ_ONLY` | Open an existing database for read-only access. Store operations do not modify the database. If the database is missing, `CreateShaderCacheSession1` returns `DXGI_ERROR_NOT_FOUND`. |
| `TRIM_WHEN_FULL` | Automatically evict entries to make room when the database reaches its effective maximum size. This flag does not require a non-zero `D3D12_CACHE_FILE_DESC::MaximumSizeBytes`. |
| `RESERVE_MAXIMUM_SIZE` | Reserve storage for the maximum size specified by `D3D12_CACHE_FILE_DESC::MaximumSizeBytes`. Requires a non-zero maximum size and `D3D12_SHADER_CACHE_SUPPORT_RESERVE_MAXIMUM_SIZE` in `D3D12_FEATURE_DATA_SHADER_CACHE::SupportFlags`. |
| `OPEN_EXISTING_ONLY` | Open an existing database without creating a missing file. If the database is missing, `CreateShaderCacheSession1` returns `DXGI_ERROR_NOT_FOUND`. This flag does not make the session read-only. |
| `ALLOW_CACHE_RESET` | Allow an incompatible existing database to be cleared and recreated. Without this flag, an incompatible database causes session creation to fail with `DXGI_ERROR_CACHE_CORRUPT`. See [Compatibility](#compatibility). |

Unknown flag values are invalid. `READ_ONLY` cannot be combined with `TRIM_WHEN_FULL`, `RESERVE_MAXIMUM_SIZE`, or `ALLOW_CACHE_RESET`.

For both `DISK` and `FILE`, trimming and reservation require their corresponding [support bits](#cache-support) and writable access. Reservation also requires a nonzero size limit.

##### D3D12_CACHE_FILE_DESC

[`Types`](#typed-cache-entries)

Must be `D3D12_CACHE_VALUE_TYPE_FLAGS_OBJECT_CODE | D3D12_CACHE_VALUE_TYPE_FLAGS_METADATA`.
Both kinds reside in the same file.

<a id="cache-file-limits"></a>

`MaximumSizeBytes`

The maximum database size requested, in bytes. Zero does not impose a new size limit. If the database has a persisted size limit, opening it preserves that limit unless a larger value is requested. Zero or a smaller value does not reduce it.

Both this field and `Disk.MaximumValueFileSizeBytes` have an upper bound of `1073741823 * 4096` bytes. To lower the maximum on a writable cache, use [`TrimTo`](#id3d12shadercachesession1trimto) with a nonzero size and `D3D12_SHADER_CACHE_TRIM_FLAG_NONE`.

`pPath`

The application must supply a non-null path. It must not name the file registered for `default` for this adapter family.

<a id="compatibility"></a>

#### Compatibility

Read-only opens use the [read-only compatibility checks](runtime-cache-discovery.md#compatibility).
For a read-only `FILE` or `REGISTERED` session, missing or incompatible
identity metadata causes the open to fail with `DXGI_ERROR_CACHE_CORRUPT`.

A writable `FILE` session requires an exact adapter family match and the
driver's maximum ABI version. The application name (compared without regard
to case) and full application profile version must both match the same
resolved or registered identity.
For existing incompatible identity metadata, the open fails with
`DXGI_ERROR_CACHE_CORRUPT` unless `ALLOW_CACHE_RESET` permits the runtime to
clear and initialize the file. Missing identity metadata can cause a writable
file to be cleared and initialized even without that flag.

<a id="id3d12device9-createshadercachesession"></a>

### ID3D12Device9::CreateShaderCacheSession

#### Declaration

```cpp
HRESULT CreateShaderCacheSession(const D3D12_SHADER_CACHE_SESSION_DESC* pDesc, REFIID riid, void** ppvSession);
```

#### Behavior

Creates an object that grants access to a shader cache, potentially opening an existing cache or creating a new one.

For modes and flags outside the [legacy description](#d3d12-shader-cache-session-desc),
use [CreateShaderCacheSession1](#create-session1).

#### Parameters

`pDesc`

[in] A required pointer to the [shader cache session description](#d3d12-shader-cache-session-desc). The application need not retain the description after the call.

`riid`

[in] The globally unique identifier (`GUID`) for the shader cache session interface.

`ppvSession`

[out, optional] On successful creation, receives a pointer to the [`ID3D12ShaderCacheSession`](#cache-sessions) interface that owns the session. If validation of the session description fails, the method may leave the output unchanged.

#### Return values

The method returns `S_OK` when it opens a session. If `ppvSession` is null, the method validates the description and returns `S_FALSE` on success without opening a session. This check stops before querying `riid` and does not test disk access, version compatibility or allocation.


- `E_INVALIDARG`: The identifier is null or reserved, the mode is invalid or the flags contain undefined bits.
- `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`: Application-managed caching is disabled.
- `DXGI_ERROR_ALREADY_EXISTS`: An existing cache with this [identifier](#d3d12-shader-cache-session-desc) has an incompatible version while sessions remain open.

Other failures follow the [D3D12 return code contract](devices-and-capabilities.md#api-result-codes).


<a id="create-session1"></a>

### ID3D12Device16::CreateShaderCacheSession1

#### Declaration

```cpp
HRESULT CreateShaderCacheSession1(
    const D3D12_SHADER_CACHE_SESSION_DESC1* pDesc,
    REFIID riid,
    void** ppvSession
);
```

#### Behavior

Opens or creates a cache session. `FILE` and `REGISTERED` require
[explicit PSDB support and application identity](#explicit-psdbs).
Opening a session does not [select it for object creation](runtime-cache-discovery.md#psdb-selection).

#### Parameters

`pDesc`

[in] The required [session description](#session-desc1).

`riid`

[in] The requested interface identifier, such as `IID_ID3D12ShaderCacheSession1`.

`ppvSession`

[out, optional] Receives the requested interface reference on success. Pass null to validate without opening a session.

#### Return values

The method returns `S_OK` on creation or `S_FALSE` after successful
validation with a null output pointer. Validation includes resolving a
registered path and checking for a file when `FILE` requires an existing
file. Only an actual open checks the database contents.

The method returns `E_INVALIDARG` for an invalid description, missing required identity or unsupported explicit PSDB use. It returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` if the cache kind is disabled. A missing registration or required file can cause `DXGI_ERROR_NOT_FOUND`. Errors opening the cache or querying the interface propagate.

<a id="id3d12shadercachesession-getdesc"></a>

### ID3D12ShaderCacheSession::GetDesc

#### Declaration

```cpp
D3D12_SHADER_CACHE_SESSION_DESC GetDesc();
```

#### Behavior

Retrieves the resolved [session description](#d3d12-shader-cache-session-desc).

#### Return values

<a id="descriptor-reflection"></a>

The byte size fields report the limits resolved at creation, which can differ
from the requested values. When a resolved byte size exceeds the range of the
legacy `UINT` field, `GetDesc` returns `UINT_MAX` for that field. This
saturation does not limit the effective policy to that value.
`MaximumInMemoryCacheEntries` echoes the supplied value for ABI compatibility.

For `FILE` and `REGISTERED`, `GetDesc` reports the original mode, `GUID_NULL`
as the identifier, `DRIVER_VERSIONED` as the flags and zero for the version
and entry count limit. The legacy description contains neither the file path
nor the component name.

<a id="id3d12shadercachesession-findvalue"></a>

### ID3D12ShaderCacheSession::FindValue

#### Declaration

```cpp
HRESULT FindValue(const void* pKey, UINT KeySize, void* pValue, UINT* pValueSize);
```

#### Behavior

Looks up an entry in the cache whose key exactly matches the provided key.

<a id="buffer-and-lookup-contract"></a>

#### Parameters

`pKey`

[in] A non-null pointer to the caller-owned key.

`KeySize`

[in] The size of the key in bytes. It must be nonzero.

`pValue`

[out, optional] A caller-owned buffer that receives the complete value. Pass null to query the required size. A successful size query returns `S_OK`.

`pValueSize`

[in, out] A non-null pointer to the value size in bytes. The application must initialize
`*pValueSize` before the call. With non-null `pValue`, the input size is the
writable capacity. On a hit, the method writes the required size to `*pValueSize`.

A successful size query does not pin the entry. Deletion or clearing can invalidate it before the subsequent lookup.

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't exactly match. |
| `DXGI_ERROR_NOT_FOUND` | The entry isn't present. |
| `E_INVALIDARG` | `pKey` or `pValueSize` is null, or `KeySize` is zero. |
| `DXGI_ERROR_MORE_DATA` | The buffer is too small. The method reports the required size without copying the value. |
| `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | Caching is disabled. |

If the lookup fails before a value is obtained, the application must not
interpret `*pValueSize` or the output buffer contents as returned cache data.
The method does not necessarily zero them. Allocation or corrupt-cache failures can also occur.

<a id="id3d12shadercachesession-storevalue"></a>

### ID3D12ShaderCacheSession::StoreValue

#### Declaration

```cpp
HRESULT StoreValue(const void* pKey, UINT KeySize, const void* pValue, UINT ValueSize);
```

#### Behavior

Adds an entry to a writable cache session.

<a id="buffer-ownership-and-bounds"></a>

#### Parameters

`pKey`

[in] A non-null pointer to the key of the entry to add.

`KeySize`

[in] The size of the key in bytes. It must be nonzero.

`pValue`

[in] A non-null pointer to the entry to add.

`ValueSize`

[in] The size of the entry in bytes. It must be nonzero.

Cache storage and metadata limits may reject an entry before either size reaches
`UINT_MAX`.
The cache consumes the key and value bytes during the call. The application may
reuse its input buffers after the call returns. Stores do not replace an existing key's value.

#### Return values

If the function succeeds, it returns `S_OK`. Otherwise, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes).

|Return value|Description|
| --- | --- |
| `DXGI_ERROR_ALREADY_EXISTS` | There's an entry with the same key. |
| `DXGI_ERROR_CACHE_HASH_COLLISION` | There's an entry with the same hash as the provided key, but the key doesn't match. |
| `DXGI_ERROR_CACHE_FULL` | Adding this entry would cause the cache to become larger than its maximum size. |
| `E_INVALIDARG` | `pKey` or `pValue` is null, or `KeySize` or `ValueSize` is zero. |
| `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` | Caching is disabled. |
| `E_OUTOFMEMORY` | Allocation can fail with this code. |

### ID3D12ShaderCacheSession1

`ID3D12ShaderCacheSession1` extends `ID3D12ShaderCacheSession` with typed
access, statistics and trimming. The application can use the interface
returned by [CreateShaderCacheSession1](#create-session1) as a
[PSDB subobject](#psdb-subobject) or the
[device default](runtime-cache-discovery.md#set-default-psdb).

<a id="typed-cache-entries"></a>

#### Typed cache entries, trimming and session statistics

```cpp
typedef enum D3D12_CACHE_VALUE_TYPE
{
    D3D12_CACHE_VALUE_TYPE_OBJECT_CODE       = 0,
    D3D12_CACHE_VALUE_TYPE_METADATA          = 1,
    D3D12_CACHE_VALUE_TYPE_DEBUG_PDB         = 2,
    D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA  = 3,

} D3D12_CACHE_VALUE_TYPE;

typedef enum D3D12_CACHE_VALUE_TYPE_FLAGS
{
    D3D12_CACHE_VALUE_TYPE_FLAGS_NONE                = 0x00000000,
    D3D12_CACHE_VALUE_TYPE_FLAGS_OBJECT_CODE         = (1 << D3D12_CACHE_VALUE_TYPE_OBJECT_CODE),
    D3D12_CACHE_VALUE_TYPE_FLAGS_METADATA            = (1 << D3D12_CACHE_VALUE_TYPE_METADATA),
    D3D12_CACHE_VALUE_TYPE_FLAGS_DEBUG_PDB           = (1 << D3D12_CACHE_VALUE_TYPE_DEBUG_PDB),
    D3D12_CACHE_VALUE_TYPE_FLAGS_PERFORMANCE_DATA    = (1 << D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA),
} D3D12_CACHE_VALUE_TYPE_FLAGS;

typedef struct D3D12_CACHE_VALUE_KEY
{
    const void* pKey;
    UINT KeySize;
} D3D12_CACHE_VALUE_KEY;

typedef struct D3D12_CACHE_VALUE
{
    void* pValue;
    UINT ValueSize;
} D3D12_CACHE_VALUE;

typedef struct D3D12_CACHE_TYPED_VALUE
{
    D3D12_CACHE_VALUE_TYPE  Type;
    D3D12_CACHE_VALUE       Value;
} D3D12_CACHE_TYPED_VALUE;

typedef struct D3D12_CACHE_CONST_VALUE
{
    const void* pValue;
    SIZE_T ValueSize;
} D3D12_CACHE_CONST_VALUE;

typedef struct D3D12_CACHE_TYPED_CONST_VALUE
{
    D3D12_CACHE_VALUE_TYPE  Type;
    D3D12_CACHE_CONST_VALUE Value;
} D3D12_CACHE_TYPED_CONST_VALUE;
```

```cpp
typedef void* (__stdcall* D3D12CacheSessionAllocationFunc) (
    SIZE_T SizeInBytes,
    void* pContext
    );
```

```cpp
typedef enum D3D12_SHADER_CACHE_STORE_FLAGS
{
    D3D12_SHADER_CACHE_STORE_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE = 0x1,
    D3D12_SHADER_CACHE_STORE_FLAG_DO_NOT_EVICT = 0x2,
} D3D12_SHADER_CACHE_STORE_FLAGS;

typedef enum D3D12_SHADER_CACHE_TRIM_FLAGS
{
    D3D12_SHADER_CACHE_TRIM_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_TRIM_FLAG_KEEP_MAXIMUM_SIZE = 0x1,
} D3D12_SHADER_CACHE_TRIM_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_INFO
{
    UINT64 CurrentSizeBytes;
    UINT64 MaximumSizeBytes;
    UINT64 ReservedSizeBytes;
    UINT EntryCount;
    UINT64 LifetimeEvictedEntryCount;
} D3D12_SHADER_CACHE_SESSION_INFO;
```

`pKey` must point to `KeySize` readable bytes, and `KeySize` must be nonzero. Each `Value` contains `ValueSize` bytes at `pValue`. Application sessions accept `OBJECT_CODE` and `METADATA` as `Type`. Specify each type at most once per call.

<a id="typed-cache-lookup"></a>

### ID3D12ShaderCacheSession1::FindValue1

#### Declaration

```cpp
HRESULT FindValue1(
    const D3D12_CACHE_VALUE_KEY* pValueKey,
    D3D12_CACHE_TYPED_VALUE* pTypedValues,
    UINT NumTypedValues,
    D3D12CacheSessionAllocationFunc pCallbackFunc,
    void* pContext
);
```

#### Behavior

`FindValue1` looks up the requested types for a key. Requesting `D3D12_CACHE_VALUE_TYPE_OBJECT_CODE` retrieves the same value as [`ID3D12ShaderCacheSession::FindValue`](#id3d12shadercachesession-findvalue).

Unlike `ID3D12ShaderCacheSession::FindValue`, `FindValue1` does not produce a debug layer message when the key is not found.

#### Parameters

`pValueKey`

[in] The key to look up.

`pTypedValues`

[in, out] An array of `NumTypedValues` [D3D12_CACHE_TYPED_VALUE](#typed-cache-entries) entries. Each entry specifies a type to look up and receives the size or contents of the corresponding value.

On input, `ValueSize` specifies the size in bytes of the buffer pointed to by `pValue`. Use zero when querying size or using the allocation callback. For each value found:

- If `ValueSize` is nonzero, `pValue` must point to a buffer of that size. The method writes the required size to `ValueSize`. If the buffer is large enough, the method copies the value into it. Otherwise, the method returns `DXGI_ERROR_MORE_DATA` without copying that value.
- To perform a size check, use a null `pValue` with a zero `ValueSize` for the types to query and a null `pCallbackFunc`. `ValueSize` is nonzero for a cached value type.
- If `ValueSize` is zero, `pCallbackFunc` is non-null and `pValue` is null, the method calls `pCallbackFunc` to allocate a buffer and copies the value into it. The method writes the allocated buffer pointer to `pValue` and the actual size to `ValueSize`.

`NumTypedValues`

[in] To check if a key exists without retrieving any values, pass `NumTypedValues` as 0 with `pTypedValues` set to null.

`pCallbackFunc`

[in, optional] Allocation callback for retrieved values. The method passes the size in bytes of each value requiring allocation and `pContext` to the callback. If the callback returns null, the method returns `E_OUTOFMEMORY`. The application must release any buffers returned by its allocator, even when the call fails. For example, the first allocation may succeed and a subsequent allocation may fail.

`pContext`

[in, out, optional] Context passed to the allocator.

#### Return values

For a key-only probe, the method returns `S_OK` for a hit or `DXGI_ERROR_NOT_FOUND` for a miss. For a nonempty request, the method looks up only the requested types. It returns `DXGI_ERROR_NOT_FOUND` if none are found. If at least one is found and retrieval succeeds, the method returns `S_OK` and sets `ValueSize` to zero for each missing type. A failure to retrieve one value can leave other values in the array populated.

`MEMORY`, `DISK`, `FILE`, and `REGISTERED` sessions accept `D3D12_CACHE_VALUE_TYPE_OBJECT_CODE` and `D3D12_CACHE_VALUE_TYPE_METADATA`. Requesting `D3D12_CACHE_VALUE_TYPE_DEBUG_PDB`, `D3D12_CACHE_VALUE_TYPE_PERFORMANCE_DATA`, an unknown type, or a duplicate type in the same call returns `E_INVALIDARG`.

The method returns `E_INVALIDARG` for invalid keys or arrays and `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` for an unavailable session. Other cache errors propagate.

### ID3D12ShaderCacheSession1::StoreValue1

#### Declaration

```cpp
HRESULT StoreValue1(
    const D3D12_CACHE_VALUE_KEY* pValueKey,
    const D3D12_CACHE_TYPED_CONST_VALUE* pTypedValues,
    UINT NumTypedValues,
    D3D12_SHADER_CACHE_STORE_FLAGS Flags
);
```

#### Behavior

Stores typed values under a key in a writable session.

#### Parameters

`pValueKey`

[in] The key to store.

`pTypedValues`

[in] A required array of typed input values. Each value must have a non-zero size. Only one value per type may be stored at a time. The supported value types are the same as for [FindValue1](#id3d12shadercachesession1findvalue1).

`NumTypedValues`

[in] The nonzero number of values.

`Flags`

[in] Flags that control how the values are stored:

| Flag | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_STORE_FLAG_NONE` | Store new values without replacing existing values for the same key and type. |
| `D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE` | Replace existing values for the supplied key and value types. Values of types not supplied by the call are unchanged. |
| `D3D12_SHADER_CACHE_STORE_FLAG_DO_NOT_EVICT` | Exclude the entry from automatic eviction. |

Check [`D3D12_FEATURE_DATA_SHADER_CACHE::SupportFlags`](#cache-support) for `D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE` and `D3D12_SHADER_CACHE_SUPPORT_STORE_DO_NOT_EVICT` before relying on the corresponding flag's behavior. If `D3D12_SHADER_CACHE_SUPPORT_STORE_OVERWRITE` is not reported, `OVERWRITE` is ignored and the call performs an ordinary store. `DO_NOT_EVICT` is ignored when the shader cache implementation does not support it.

#### Return values

Unless `D3D12_SHADER_CACHE_STORE_FLAG_OVERWRITE` is specified and supported, this API returns `DXGI_ERROR_ALREADY_EXISTS` if a value with the supplied key and one of the supplied types already exists.

The method returns `S_OK` on success. It returns `E_INVALIDARG` for an invalid key, a null array, a zero count, invalid or duplicate types or unknown flags. It can return `DXGI_ERROR_CACHE_FULL` if the cache lacks space or `E_OUTOFMEMORY` if allocation fails. If the session is unavailable, it returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`.

### ID3D12ShaderCacheSession1::GetSessionInfo

#### Declaration

```cpp
HRESULT GetSessionInfo(D3D12_SHADER_CACHE_SESSION_INFO* pInfo);
```

#### Behavior

Reports cache storage usage and eviction statistics.

For cache hits, see
[pipeline state and state object creation statistics](runtime-cache-discovery.md#device-state-object-statistics).

#### Parameters

`pInfo`

[out] Receives the session statistics. `MaximumSizeBytes` is the in-memory limit for `MEMORY` and the file size limit for a disk-backed cache.

#### Return values

The method returns `S_OK` on success or `DXGI_ERROR_UNSUPPORTED` without `SESSION_INFO` support. Cache errors can propagate.

### ID3D12ShaderCacheSession1::TrimTo

#### Declaration

```cpp
HRESULT TrimTo(UINT64 SizeBytes, D3D12_SHADER_CACHE_TRIM_FLAGS Flags);
```

#### Behavior

Trims a writable cache to a byte limit.

#### Parameters

`SizeBytes`

[in] The requested size. Zero requests compaction without changing the maximum.

`Flags`

[in] With `NONE`, a nonzero size sets the maximum. `KEEP_MAXIMUM_SIZE` preserves the existing maximum.

#### Return values

The method returns `S_OK` on success, `DXGI_ERROR_UNSUPPORTED` without
`TRIM_TO` support, `E_INVALIDARG` for unknown flags or a read-only session,
or `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE` for a disabled cache kind.
Cache errors can propagate.

<a id="id3d12shadercachesession-setdeleteondestroy"></a>

### ID3D12ShaderCacheSession::SetDeleteOnDestroy

#### Declaration

```cpp
void SetDeleteOnDestroy();
```

<a id="shared-lifetime"></a>

#### Behavior

The method has no effect on a read-only session. For a writable disk cache, deletion requires [`D3D12_SHADER_CACHE_SUPPORT_SHADER_SESSION_DELETE`](#d3d12-shader-cache-support-flags). If supported, the runtime deletes the cache when the last corresponding session object is destroyed. Otherwise, `SetDeleteOnDestroy` has no effect.

See [`D3D12_SHADER_CACHE_MODE`](#d3d12-shader-cache-mode) for other ways to clear `DISK` caches.

<a id="id3d12device16-deleteshadercache"></a>

### ID3D12Device16::DeleteShaderCache

#### Declaration

```cpp
HRESULT DeleteShaderCache(const D3D12_SHADER_CACHE_SESSION_DESC1* pDesc);
```

#### Behavior

The method deletes a cache file without opening a session. The runtime locates the file
as it would for [`CreateShaderCacheSession1`](#create-session1).
To request deletion when the last session is destroyed, use
[`SetDeleteOnDestroy`](#id3d12shadercachesession-setdeleteondestroy).

#### Parameters

[`pDesc`](#session-desc1)

[in] A non-null description of a `DISK` or `FILE` cache. The application
must not set `D3D12_SHADER_CACHE_FLAG_READ_ONLY` in `Disk.Flags` or
`D3D12_SHADER_CACHE_SESSION_FILE_FLAG_READ_ONLY` in `File.Flags`.
For `FILE`, the application must set `NumDescs` to 1 and supply a non-null
`pDescs` pointing to a description with a non-null `pPath`.

#### Return values

The method returns `E_INVALIDARG` if `pDesc` is null or `Mode` is neither
`D3D12_SHADER_CACHE_MODE_DISK` nor `D3D12_SHADER_CACHE_MODE_FILE`.
It then checks for [`DELETE_BY_DESC` support](#cache-support) and returns
`DXGI_ERROR_UNSUPPORTED` if it is absent. On a supporting device, the
method returns `E_INVALIDARG` for a read-only description or, in `FILE`
mode, if `NumDescs` is not 1 or `pDescs` or `pPath` is null.

The method returns `S_OK` on deletion or `DXGI_ERROR_NOT_FOUND` if the
file or its path is missing. It returns `DXGI_ERROR_ACCESS_DENIED` if
a matching session is open in this process or if file access or sharing
restrictions prevent deletion. Other errors locating or deleting the file
propagate as `HRESULT` values.

<a id="psdb-subobject"></a>

## Selecting a cache session for object creation

The [pipeline state stream](pipeline-state.md#stream-tags) and
[state object](state-objects.md#createstateobject) `PSDB` subobjects
select one session for the entire creation operation.

For [`CreateStateObject`](state-objects.md#createstateobject) and [`AddToStateObject`](state-objects.md#addtostateobject), the application may specify at most one non-null session per call. The `PSDB` subobject cannot be associated with individual exports or listed in a generic program.

### D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC

```cpp
typedef enum D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS
{
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_NONE = 0x0,
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_CREATE_ONLY = 0x1,
} D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS;

typedef struct D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC
{
    ID3D12ShaderCacheSession1* pSession;
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS Flags;
} D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC;
```

#### Members

`pSession`

An `ID3D12ShaderCacheSession1` for precompiled lookup. Any of the four
session modes can supply it. A non-null pointer requires
[explicit PSDB support and application identity](#explicit-psdbs).
Omitting the subobject or specifying null with `NONE` follows
[device selection](runtime-cache-discovery.md#psdb-selection).

`Flags`

Use `NONE` for a null session. For a non-null session, `NONE` retains
the session for later object lookups. `CREATE_ONLY` limits its use to
creation. Other bits are invalid. Invalid session and flag combinations
cause creation to fail with `E_INVALIDARG`.

## Cache control

<a id="d3d12-shader-cache-kind-flags"></a>

### D3D12_SHADER_CACHE_KIND_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_KIND_FLAGS
{
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CACHE_FOR_DRIVER = 0x1,
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CONVERSIONS = 0x2,
    D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_DRIVER_MANAGED = 0x4,
    D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED = 0x8,
    D3D12_SHADER_CACHE_KIND_FLAG_PSDB = 0x10,
} D3D12_SHADER_CACHE_KIND_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CACHE_FOR_DRIVER` | Refers to the cache which is managed by D3D12 to store driver compilations of application shaders. |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_D3D_CONVERSIONS` | Refers to the cache which is used to store D3D12's conversions of one shader type to another (e.g. DXBC shaders to DXIL shaders). |
| `D3D12_SHADER_CACHE_KIND_FLAG_IMPLICIT_DRIVER_MANAGED` | Refers to the cache which is managed by the driver. Operations for this cache are hints. |
| `D3D12_SHADER_CACHE_KIND_FLAG_APPLICATION_MANAGED` | Refers to all shader cache sessions created by the `CreateShaderCacheSession` API. It also covers `FILE`, `DISK` and `MEMORY` sessions created by `CreateShaderCacheSession1`, including when selected for precompiled lookup. See [clearing scope](#cache-control-scope). |
| `D3D12_SHADER_CACHE_KIND_FLAG_PSDB` | Controls the automatically opened precompiled shader database (PSDB) and `REGISTERED` sessions. |

Any one of these caches may or may not exist.

<a id="d3d12-shader-cache-control-flags"></a>

### D3D12_SHADER_CACHE_CONTROL_FLAGS

```cpp
typedef enum D3D12_SHADER_CACHE_CONTROL_FLAGS
{
    D3D12_SHADER_CACHE_CONTROL_FLAG_DISABLE = 0x1,
    D3D12_SHADER_CACHE_CONTROL_FLAG_ENABLE = 0x2,
    D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR = 0x4,
} D3D12_SHADER_CACHE_CONTROL_FLAGS;
```

| Value | Meaning |
| --- | --- |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_DISABLE` | The cache should not be used to look up data, and should not have new data stored in it. Creating a session, looking up an entry or storing an entry while the cache kind is disabled returns `DXGI_ERROR_NOT_CURRENTLY_AVAILABLE`. |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_ENABLE` | Resumes use of the cache. |
| `D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR` | Any existing contents of the cache should be deleted. `CLEAR` skips [read-only sessions](#cache-control-scope) and has no effect on `D3D12_SHADER_CACHE_KIND_FLAG_PSDB`. |

<a id="id3d12device9-shadercachecontrol"></a>

### ID3D12Device9::ShaderCacheControl

#### Declaration

```cpp
HRESULT ShaderCacheControl(D3D12_SHADER_CACHE_KIND_FLAGS Kinds, D3D12_SHADER_CACHE_CONTROL_FLAGS Control);
```

#### Behavior

Modifies application and implicit caches selected by `Kinds`.
`CLEAR` alone is permitted without developer mode when
`D3D12_SHADER_CACHE_SUPPORT_SHADER_CONTROL_CLEAR` is reported.
`ENABLE` and `DISABLE` require developer mode, including when combined with
`CLEAR`. See [Control scope and failure ordering](#cache-control-scope).

#### Parameters

[`Kinds`](#d3d12-shader-cache-kind-flags)

[in] The caches to modify. Specify at least one defined kind bit.

[`Control`](#d3d12-shader-cache-control-flags)

[in] Specify at least one defined control bit. The application must not combine `ENABLE` with `DISABLE`. `CLEAR` may accompany either or be used by itself.

#### Return values

The method returns `S_OK` on success. It returns `E_INVALIDARG` for
unrecognized bits, empty masks, a combination of `ENABLE` and `DISABLE`,
enabling an already-enabled kind or disabling an already-disabled kind.
Enabling or disabling caches without developer mode returns
`DXGI_ERROR_SDK_COMPONENT_MISSING`. Operating system failures can propagate.

<a id="cache-control-scope"></a>

#### Scope and failure ordering

`D3D12_SHADER_CACHE_CONTROL_FLAG_CLEAR` has no effect with `D3D12_SHADER_CACHE_KIND_FLAG_PSDB`.

`CLEAR` skips read-only sessions. Disabling a cache kind makes its sessions unavailable
for lookup. It does not replace the [selected session](runtime-cache-discovery.md#psdb-selection).

Enable/disable state belongs to the device on which `ShaderCacheControl` is
called. For `APPLICATION_MANAGED`, `CLEAR` covers active sessions on this
device and ordinary on-disk caches in the application's namespace created
without `D3D12_SHADER_CACHE_FLAG_USE_WORKING_DIR`. A clear can therefore affect
backing data shared with other sessions or devices without changing those
devices' enable/disable state. The runtime sends driver-managed control hints
through the current device.

After successful validation, `ENABLE` or `DISABLE` changes the current
device's selected state before any requested clear. A clear can fail
after that change or after some caches have been cleared. Rollback is not guaranteed.
Later selected caches or the driver hint need not have been processed.

## Legacy pipeline caching

An application can save opaque data for one PSO in a [cached blob](#cached-pso-blobs) or store named PSOs in a [pipeline library](#pipeline-libraries).

<a id="pipeline-libraries"></a>

<a id="supported-legacy-pipeline-libraries"></a>

### Pipeline libraries

A pipeline library groups compatible PSOs by name. [`StorePipeline`](#id3d12pipelinelibrary-storepipeline) adds a PSO and [`Serialize`](#id3d12pipelinelibrary-serialize) writes the library to a contiguous block of memory.

[LoadGraphicsPipeline](#id3d12pipelinelibrary-loadgraphicspipeline),
[LoadComputePipeline](#id3d12pipelinelibrary-loadcomputepipeline) and
[LoadPipeline](#id3d12pipelinelibrary1-loadpipeline) use
[PSDB selection](runtime-cache-discovery.md#psdb-selection) when creating
a new PSO. Only `LoadPipeline` accepts a stream with a `PSDB` subobject.
The runtime validates that selection even on reuse. It does not include
it in the description match or change the association of a reused PSO.

Each load requires `pName`, `pDesc` and `ppPipelineState`. The name is
case-sensitive. The complete PSO description must match the named entry,
including its pipeline kind. On success, `ppPipelineState` receives the
requested `riid` interface, which can refer to a PSO the library already
retains. The caller must release the returned reference.

When a load creates a PSO, the runtime performs [creation validation](pipeline-state.md#creation-validation).
Reusing a retained PSO does not repeat creation validation.

<a id="library-thread-safety"></a>

#### Library thread safety

The pipeline library is thread-safe to use, and will internally synchronize as necessary, with one exception: multiple threads loading the same PSO should synchronize themselves, as this act may modify the state of that pipeline within the library in a non-thread-safe manner.

<a id="id3d12device1-createpipelinelibrary"></a>

#### ID3D12Device1::CreatePipelineLibrary

##### Declaration

```cpp
HRESULT CreatePipelineLibrary(const void *pLibraryBlob, SIZE_T BlobLength, REFIID riid, void** ppPipelineLibrary);
```

##### Behavior

Creates a cached pipeline library. For pipeline state objects (PSOs) that are expected to share data together, grouping them into a library before serializing them means that there's less overhead due to metadata, as well as the opportunity to avoid redundant or duplicated data being written to disk.

If [`D3D12_FEATURE_DATA_SHADER_CACHE`](devices-and-capabilities.md#d3d12_feature_data_shader_cache) does not report [`D3D12_SHADER_CACHE_SUPPORT_LIBRARY`](#d3d12-shader-cache-support-flags), the method returns `DXGI_ERROR_UNSUPPORTED`.

##### Parameters

`pLibraryBlob`

[in] If the input library blob is empty, then the initial content of the library is empty. If the input library blob is not empty, then it is validated for integrity, parsed, and the pointer is stored. The pointer provided as input to this method must remain valid for the lifetime of the object returned. For efficiency reasons, the data is not copied.

With `BlobLength == 0`, no input bytes are consumed. For nonzero length,
`pLibraryBlob` must point to that many readable, unchanging bytes.

The serialized library uses an opaque format specific to the runtime, driver and hardware.

`BlobLength`

[in] Specifies the length of `pLibraryBlob` in bytes.

`riid`

[in] Specifies a unique `REFIID` for the [`ID3D12PipelineLibrary`](#pipeline-libraries) object. Typically set this and the following parameter with the macro `IID_PPV_ARGS(&Library)`, where **Library** is the name of the object.

`ppPipelineLibrary`

[out, optional] Returns a pointer to the created library.

##### Return values

The method returns `S_OK` when it creates a library. On failure, it returns an [`HRESULT` error code](devices-and-capabilities.md#api-result-codes), including `E_INVALIDARG` if the blob is corrupted or unrecognized, `D3D12_ERROR_DRIVER_VERSION_MISMATCH` if the provided data came from an old driver or runtime, and `D3D12_ERROR_ADAPTER_NOT_FOUND` if the data came from different hardware.

If `ppPipelineLibrary` is null, the runtime checks the header,
compatibility and integrity of any supplied blob. On success, the method
returns `S_FALSE` without
creating the library, validating the driver's private format or querying
the requested interface.

Malformed or truncated blobs also return `E_INVALIDARG`. Machine incompatibility can return
`D3D12_ERROR_DRIVER_VERSION_MISMATCH`.

##### Remarks

At no point in the lifecycle of a pipeline library is there duplication between PSOs with identical sub-components.

A recommended solution for managing the lifetime of the provided pointer while only having to ref-count the returned interface is to leverage [`ID3D12Object::SetPrivateDataInterface`](devices-and-capabilities.md#id3d12object-setprivatedatainterface), and use an object which implements `IUnknown`, and frees the memory when the ref-count reaches 0.

<a id="id3d12pipelinelibrary-storepipeline"></a>

#### ID3D12PipelineLibrary::StorePipeline

##### Declaration

```cpp
HRESULT StorePipeline(LPCWSTR pName, ID3D12PipelineState *pPipeline);
```

##### Behavior

Adds the input PSO to an internal database with the corresponding name.

<a id="names-and-object-lifetime"></a>

##### Parameters

`pName`

[in, optional] PSO entry names are null-terminated wide strings, case-sensitive
and unique within the library. Overwriting is not supported. An empty string
is a name. Null `pName` uses the PSO's previously assigned
[object name](diagnostics.md#id3d12object-setname). If no name exists, the
call returns `E_INVALIDARG`. The application need not retain the name string
after the call.

`pPipeline`

[in] The [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state)
to add must belong to the library's device. The library retains the stored
PSO information, so releasing the application's PSO reference does not
invalidate the library entry. Renaming the PSO afterward does not rename
an existing library entry.

##### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the name already exists, `E_OUTOFMEMORY` if unable to allocate storage in the library.

`StorePipeline` returns `E_INVALIDARG` if the PSO was created with
[`D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB`](pipeline-state.md#d3d12-pipeline-state-flags).

A failed `StorePipeline` must leave the library's application-visible
name/entry mapping unchanged.

<a id="id3d12pipelinelibrary-loadgraphicspipeline"></a>

#### ID3D12PipelineLibrary::LoadGraphicsPipeline

##### Declaration

```cpp
HRESULT LoadGraphicsPipeline(LPCWSTR pName, const D3D12_GRAPHICS_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

<a id="description-references-and-concurrency"></a>

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Specifies a description of the required PSO in a [`D3D12_GRAPHICS_PIPELINE_STATE_DESC`](pipeline-state.md#graphics-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.

`ppPipelineState`

[out] Specifies a pointer that will reference the returned PSO.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

<a id="id3d12pipelinelibrary-loadcomputepipeline"></a>

#### ID3D12PipelineLibrary::LoadComputePipeline

##### Declaration

```cpp
HRESULT LoadComputePipeline(LPCWSTR pName, const D3D12_COMPUTE_PIPELINE_STATE_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

<a id="description-references-and-concurrency-1"></a>

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Specifies a description of the required PSO in a [`D3D12_COMPUTE_PIPELINE_STATE_DESC`](pipeline-state.md#compute-description) structure. This input description is matched against the data in the current library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object. Typically set this, and the following parameter, with the macro `IID_PPV_ARGS(&PSO1)`, where `PSO1` is the name of the object.

`ppPipelineState`

[out] Specifies a pointer that will reference the returned PSO.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn’t exist, or if the input description doesn’t match the data in the library, and `E_OUTOFMEMORY` if unable to allocate the return PSO.

<a id="id3d12pipelinelibrary1-loadpipeline"></a>

#### ID3D12PipelineLibrary1::LoadPipeline

##### Declaration

```cpp
HRESULT LoadPipeline(LPCWSTR pName, const D3D12_PIPELINE_STATE_STREAM_DESC* pDesc, REFIID riid, void** ppPipelineState);
```

##### Behavior

Retrieves the requested PSO from the library.

##### Parameters

`pName`

[in] The unique name of the PSO.

`pDesc`

[in] Describes the required PSO using a [`D3D12_PIPELINE_STATE_STREAM_DESC`](pipeline-state.md#streams) structure. This description is matched against the library database, and stored in order to prevent duplication of PSO contents.

`riid`

[in] Specifies a `REFIID` for the [`ID3D12PipelineState`](pipeline-state.md#ordinary-pipeline-state) object.

Your app should typically set this argument and the following argument, `ppPipelineState`, by using the macro `IID_PPV_ARGS(&PSO1)`, where PSO1 is the name of the object.

`ppPipelineState`

[out] Specifies the pointer that will reference the PSO after the function successfully returns.

##### Return values

This method returns an `HRESULT` success or error code, which can include `E_INVALIDARG` if the name doesn't exist or the stream description doesn't match the data in the library, and `E_OUTOFMEMORY` if the function is unable to allocate the resulting PSO.

<a id="stream-dependencies-and-references"></a>

A malformed stream can also return `E_INVALIDARG`.

<a id="id3d12pipelinelibrary-getserializedsize"></a>

#### ID3D12PipelineLibrary::GetSerializedSize

##### Declaration

```cpp
SIZE_T GetSerializedSize();
```

##### Behavior

Returns the amount of memory required to serialize the current contents of the database.

##### Return values

This method returns a `SIZE_T` object, containing the size required in bytes.

##### Snapshot scope

The application must
synchronize modifications across a size query/serialization pair if it relies
on that pair describing the same contents. An empty library can still require
nonzero serialization metadata.

<a id="id3d12pipelinelibrary-serialize"></a>

#### ID3D12PipelineLibrary::Serialize

##### Declaration

```cpp
HRESULT Serialize(void* pData, SIZE_T DataSizeInBytes);
```

##### Behavior

Writes the contents of the library to the provided memory, to be provided back to the runtime at a later time.

<a id="output-storage-and-races"></a>
<a id="output-storage"></a>

##### Parameters

`pData`

[out] A non-null pointer to application-owned storage that must be readable and writable for `DataSizeInBytes` bytes. This data can be saved and provided to [CreatePipelineLibrary](#id3d12device1-createpipelinelibrary) at a later time, including future instances of this or other processes. The data becomes invalidated if the runtime or driver is updated, and is not portable to other hardware or devices.

`DataSizeInBytes`

[in] The size provided must be at least the size returned from [GetSerializedSize](#id3d12pipelinelibrary-getserializedsize).

##### Return values

This method returns an `HRESULT` success or error code, including `E_INVALIDARG` if the buffer provided isn’t big enough.

If serialization fails, the destination can contain partial data. The application must not use it as a serialized library.

<a id="cached-pso-blobs"></a>

<a id="supported-legacy-cached-pso-blobs"></a>

### Cached PSO blobs

A cached PSO blob is an opaque optimization input for later pipeline creation.

The ordinary `CachedPSO` creation input must remain readable for the duration of
that creation call. Unlike the serialized library passed to
`CreatePipelineLibrary`, it need not be retained after the call.

<a id="d3d12-cached-pipeline-state"></a>

#### D3D12_CACHED_PIPELINE_STATE

```cpp
typedef struct D3D12_CACHED_PIPELINE_STATE
{
    const void* pCachedBlob;
    SIZE_T CachedBlobSizeInBytes;
} D3D12_CACHED_PIPELINE_STATE;
```

The application fills `D3D12_CACHED_PIPELINE_STATE` with data retrieved from [ID3D12PipelineState::GetCachedBlob](#id3d12pipelinestate-getcachedblob). The data is specific to the hardware, driver and machine that produced it. The application must supply a complete, valid creation description that matches the cached data. A mismatch may cause the creation method to return `E_INVALIDARG`.

A driver or runtime version mismatch can result in `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. A different adapter can result in `D3D12_ERROR_ADAPTER_NOT_FOUND`.

`CachedPSO.pCachedBlob == nullptr` with `CachedBlobSizeInBytes == 0` supplies no cache input.

##### Members

`pCachedBlob`

Specifies a pointer that references the memory location of the cache.

`CachedBlobSizeInBytes`

Specifies the size of the cache in bytes.

<a id="id3d12pipelinestate-getcachedblob"></a>

#### ID3D12PipelineState::GetCachedBlob

##### Declaration

```cpp
HRESULT GetCachedBlob(ID3DBlob** ppBlob);
```

##### Behavior

Gets the cached blob representing the pipeline state.

<a id="ownership-and-legacy-behavior"></a>
<a id="ownership-and-errors"></a>

##### Parameters

`ppBlob`

[out] A required pointer that receives an `ID3DBlob` interface on success.
The caller owns the returned reference and must release it.
`ID3DBlob::GetBufferPointer` and `GetBufferSize` expose the blob's bytes and
byte length. The pointer is valid only while the blob's storage remains alive.

##### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

`GetCachedBlob` returns `E_INVALIDARG` if the PSO was created with
[`D3D12_PIPELINE_STATE_FLAG_DISABLE_CACHED_BLOB`](pipeline-state.md#d3d12-pipeline-state-flags).

Allocation failure can return `E_OUTOFMEMORY`.

<a id="driver-cache-contract"></a>

## Runtime and driver cache responsibilities

Application cache sessions are runtime-managed.

[`D3D12DDI_D3D12_OPTIONS_DATA_0089::DriverManagedShaderCachePresent`](devices-and-capabilities.md#d3d12ddi_d3d12_options_data_0089) reports the driver-managed cache.

<a id="cache-ddi-declarations"></a>

<a id="published-cache-control-and-pipeline-library-callback-declarations"></a>

<a id="published-cache-control-and-pipeline-library-ddi-declarations"></a>

<a id="parameters-23"></a>
<a id="driver-implicit-cache-control"></a>

### PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080

```cpp
typedef enum D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080
{
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_DISABLE = 1,
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_ENABLE  = 2,
    D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAG_0080_CLEAR   = 4,
} D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080;

typedef void ( APIENTRY* PFND3D12DDI_IMPLICITSHADERCACHECONTROL_0080 )(
    D3D12DDI_HDEVICE hDevice, D3D12DDI_IMPLICIT_SHADER_CACHE_CONTROL_FLAGS_0080 Flags );
```

When processing `IMPLICIT_DRIVER_MANAGED` requests from [`ShaderCacheControl`](#id3d12device9-shadercachecontrol), the runtime calls `pfnImplicitShaderCacheControl` if the driver reports `DriverManagedShaderCachePresent`. These requests are hints that the driver may act on.

If the driver reports true for `DriverManagedShaderCachePresent`, then the driver should also provide a non-null function for `D3D12DDI_DEVICE_FUNCS_CORE_0121::pfnImplicitShaderCacheControl`.

During device initialization, the runtime can notify the driver that the cache is already disabled.

<a id="pipeline-library-driver-slots"></a>
<a id="exact-current-slot-associations"></a>

### Pipeline library device function slots

| `D3D12DDI_DEVICE_FUNCS_CORE_0121` slot | Published signature |
|---|---|
| `pfnCalcPrivatePipelineLibrarySize` | [`PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010) |
| `pfnCreatePipelineLibrary` | [`PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-create-pipeline-library-0010) |
| `pfnDestroyPipelineLibrary` | [`PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010`](#ddi-pfnd3d12ddi-destroy-pipeline-library-0010) |
| `pfnAddPipelineStateToLibrary` | [`PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010`](#ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010) |
| `pfnCalcSerializedLibrarySize` | [`PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010`](#ddi-pfnd3d12ddi-calc-serialized-library-size-0010) |
| `pfnSerializeLibrary` | [`PFND3D12DDI_SERIALIZE_LIBRARY_0010`](#ddi-pfnd3d12ddi-serialize-library-0010) |

```cpp
typedef struct D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010
{
    SIZE_T InitialDataSize;
    CONST VOID* pInitialData;
} D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010;

typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_PIPELINE_LIBRARY_SIZE_0010 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010* pArgs );
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_PIPELINE_LIBRARY_0010 )( D3D12DDI_HDEVICE hDevice, _In_ CONST D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010* pArgs, D3D12DDI_HPIPELINELIBRARY hPipelineLibrary );
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_PIPELINE_LIBRARY_0010 )( D3D12DDI_HDEVICE hDevice, D3D12DDI_HPIPELINELIBRARY hPipelineLibrary );

typedef HRESULT ( APIENTRY* PFND3D12DDI_ADD_PIPELINE_STATE_TO_LIBRARY_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary,
    D3D12DDI_HPIPELINESTATE hPipelineState,
    UINT PipelineIndex);
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_SERIALIZED_LIBRARY_SIZE_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary );
typedef HRESULT ( APIENTRY* PFND3D12DDI_SERIALIZE_LIBRARY_0010 )(
    D3D12DDI_HDEVICE hDevice,
    D3D12DDI_HPIPELINELIBRARY hLibrary,
    _Out_ VOID *pBlob );
```

<a id="parameters-17"></a>
<a id="pfnd3d12ddi_calc_private_pipeline_library_size_0010"></a>
<a id="ddi-pfnd3d12ddi-calc-private-pipeline-library-size-0010"></a>
<a id="parameters-18"></a>
<a id="pfnd3d12ddi_create_pipeline_library_0010"></a>
<a id="ddi-pfnd3d12ddi-create-pipeline-library-0010"></a>
<a id="parameters-19"></a>
<a id="pfnd3d12ddi_destroy_pipeline_library_0010"></a>
<a id="ddi-pfnd3d12ddi-destroy-pipeline-library-0010"></a>
<a id="pipeline-library-driver"></a>

### Pipeline library driver objects and initial bytes

The runtime allocates the private storage requested by the driver. The driver initializes that storage and leaves it to the runtime to free. If creation fails, the driver must release any state it acquired before returning.

The private size query and creation receive the same driver-private initial bytes through `pArgs` [in], not the runtime-wrapped API blob. Fresh driver-library creation uses a zero byte count and null pointer.

The driver may retain the caller's immutable library data for the lifetime of the library. The `D3D12DDIARG_CREATE_PIPELINE_LIBRARY_0010` structure is valid only during creation. See [pipeline library input lifetime](#id3d12device1-createpipelinelibrary).

Creation, not the private size query, validates the driver's serialized format.

<a id="parameters-20"></a>
<a id="pfnd3d12ddi_add_pipeline_state_to_library_0010"></a>
<a id="ddi-pfnd3d12ddi-add-pipeline-state-to-library-0010"></a>
<a id="pipeline-library-driver-indices"></a>

### Names, indices, PSOs and load references

The runtime assigns the name passed to [StorePipeline](#id3d12pipelinelibrary-storepipeline) a `UINT` index local to the library. It passes that index to the driver in `PipelineIndex`.

Multiple indices may refer to the same PSO information. Successful add makes the PSO's cache information available through that index.

```cpp
typedef struct D3D12DDI_LIBRARY_REFERENCE_0010
{
    D3D12DDI_HPIPELINELIBRARY hLibrary;
    UINT PipelineIndex;
} D3D12DDI_LIBRARY_REFERENCE_0010;
```

The driver must preserve the index associations when it serializes and recreates the library. To load a PSO, the runtime can reuse a retained PSO or create one from the full description. For creation, the runtime supplies the library and index in `D3D12DDI_LIBRARY_REFERENCE_0010`.

<a id="parameters-21"></a>
<a id="pfnd3d12ddi_calc_serialized_library_size_0010"></a>
<a id="ddi-pfnd3d12ddi-calc-serialized-library-size-0010"></a>
<a id="parameters-22"></a>
<a id="pfnd3d12ddi_serialize_library_0010"></a>
<a id="ddi-pfnd3d12ddi-serialize-library-0010"></a>
<a id="pipeline-library-driver-serialization"></a>

<a id="private-object-size-serialized-size-and-output-storage"></a>

### Serialized size and output storage

`CalcSerializedLibrarySize` reports driver bytes. [`GetSerializedSize`](#id3d12pipelinelibrary-getserializedsize) also includes runtime metadata.

`SerializeLibrary` receives no capacity argument. The runtime supplies `pBlob` [out] with the size reported for the same library contents. The driver writes only its private byte stream for [`Serialize`](#id3d12pipelinelibrary-serialize).

The driver must finish writing the output buffer before returning.

<a id="pipeline-library-driver-errors"></a>

### Per-call library results and failures

Size queries and destruction have no recoverable result channel.

The `CreatePipelineLibrary` DDI may return `E_OUTOFMEMORY`. For loading initial data, driver `E_INVALIDARG` maps to API `D3D12_ERROR_DRIVER_VERSION_MISMATCH`. `E_INVALIDARG` is not a valid recoverable result for fresh driver-library creation.

`AddPipelineStateToLibrary` and `SerializeLibrary` permit recoverable `E_OUTOFMEMORY`, not `E_INVALIDARG`. Undersized API serialization buffers are rejected before the driver call. Other failures follow [device error normalization](pipeline-state.md#driver-creation-errors).
