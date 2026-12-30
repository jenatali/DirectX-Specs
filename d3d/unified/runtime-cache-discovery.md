<a id="runtime-cache-discovery"></a>

# Runtime cache discovery and compatibility selection

The runtime uses D3D Shader Cache Registration (D3DSCR) to find a precompiled shader database (PSDB) for the application and adapter. A lookup hits only if the runtime opens a compatible database and finds the requested entry.

The runtime looks for a registered PSDB when it initializes a device. When creating a pipeline state object or state object, it can [select an explicit session](#psdb-selection) instead.

<a id="runtime-workflow"></a>

## Runtime workflow

![Diagram representing the workflow of how the Shader Cache registration API should be used during runtime](../images/AdvancedShaderDelivery/D3DShaderCacheRegistrationAPI_Runtime.png "Runtime Scenario")

This diagram demonstrates the interaction between the D3D12 runtime and D3DSCR API during game execution time for automatic discovery. The game can still benefit from pre-compiled shaders if a [state object database (SODB)](state-object-databases-and-identity.md#database-inputs) can be collected via playthrough. A typical process in this scenario is as follows:

1. The game installer launches the game (after first running through the [install/update workflow](shader-cache-registration.md#installation-and-updates) if applicable).
2. The game loads the D3D12 runtime and calls [D3D12CreateDevice](devices-and-capabilities.md#d3d12createdevice).
3. When initializing a device, the D3D12 runtime uses D3DSCR to look up the current process's application registration by its executable path and discover the default component's PSDB path for the current adapter family. See [Default component discovery](#default-discovery).
4. When the game creates pipeline state objects (PSOs) or state objects (SOs), the D3D12 runtime can use the [selected PSDB](#psdb-selection) to avoid runtime compilation.

<a id="effective-identity"></a>

## Effective application identity and configuration

The D3D12 runtime and drivers currently match metadata about the process that has loaded their respective dlls, such as executable name, parent directory, etc. to determine which application is running.  The D3D12 runtime does this to determine default adapter preference in systems with multiple GPUs and disable features that cause compatibility issues with games.  Drivers use this information to enable targeted optimizations and fixes.  However, offline compilers are not run in the application's process to determine this information.  To maintain this capability in an offline compiled world, game store services are expected to supply this information when submitting titles and their SODBs for compilation, and also supply this same information when registering applications.

When compiling offline, the metadata passed to the store is shared with the compiler.  When a title is run, the D3D12 runtime acquires this information from the [Shader Cache Registration API](shader-cache-registration.md#shader-cache-registration) and shares it with the driver.

The driver can combine the application description or `AppId` with its other inputs for application detection and profile selection. See [Application-specific driver state](devices-and-capabilities.md#application-specific-driver-state).

The effective application identity is the [application metadata](state-object-databases-and-identity.md#application-metadata) the runtime selects for a device. It can include the executable filename, application name and version, and engine name and version. Identity is used to validate precompiled shader compatibility.

The runtime determines this identity and looks for the default PSDB when it initializes a device. A call to [D3D12CreateDevice](devices-and-capabilities.md#d3d12createdevice) or [factory CreateDevice](devices-and-capabilities.md#id3d12devicefactory-createdevice) can return an existing device under the [singleton and independent-device compatibility rules](devices-and-capabilities.md#device-compatibility). Returning that device does not reinitialize its effective identity or reopen its registered PSDB. Later changes to the factory or global identity apply only to newly initialized devices.

The runtime uses the application description configured with [`SetApplicationIdentity`](state-object-databases-and-identity.md#id3d12applicationidentity-setapplicationidentity) if present. Otherwise, it looks up the current process's registration by the full path of its executable, even if the identifying filename differs. If the runtime cannot obtain the registration or read its description with `GetDesc`, it uses the executable filename when available. Neither the identifying filename nor the version 4 `AppId` replaces the full path as the lookup key.

<a id="default-discovery"></a>

## Registered application and default component discovery

1. The runtime calls [CreateExplorer](shader-cache-registration.md#id3dshadercacheinstallerfactory-createexplorer) with no explicitly supplied device or adapter context and looks up the current process's full executable path with [GetApplicationFromExePath](shader-cache-registration.md#id3dshadercacheexplorer-getapplicationfromexepath).
2. For an application found in the catalog, [GetDesc](shader-cache-registration.md#id3dshadercacheapplication-getdesc) supplies its registered identity metadata. [GetComponentCount](shader-cache-registration.md#id3dshadercacheapplication-getcomponentcount), [GetComponent](shader-cache-registration.md#id3dshadercacheapplication-getcomponent) and [GetComponentName](shader-cache-registration.md#id3dshadercachecomponent-getcomponentname) locate the component whose name is [`default`](shader-cache-registration.md#id3dshadercacheapplication-registercomponent) (case-sensitive).
3. [GetPrecompiledCachePath](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath) supplies that component's path for the current adapter family. The runtime attempts to open this path only when the adapter/runtime supports PSDB consumption. The [device shader cache ABI query](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support) supplies the adapter's compatibility information.

<a id="compatibility"></a>

## Recognized databases and compatibility

For automatic read-only consumption, the file must be readable as a recognized [PSDB](offline-compilation.md#psdb-format), contain the required identity metadata and satisfy the application and target compatibility checks.

[`D3D_SHADER_CACHE_COMPILER_PROPERTIES`](shader-cache-registration.md#d3d_shader_cache_compiler_properties) are used to determine compatibility with the compiler parameters used to produce a PSDB:

```cpp
// A PSDB for a title is usable by an adapter if the adapter family matches, the psdb abi version is between
// the supported min/max Abi version inclusive, and the top 32 bits of the application profile version matches.
// Incompatible psdbs are not usable by the target adapter driver, and are rejected by the runtime.
bool IsPsdbCompatible(
    const std::wstring& psdbAdapterFamily,
    UINT64 psdbAbiVersion,
    UINT64 psdbApplicationProfileVersion,
    const D3D_SHADER_CACHE_COMPILER_PROPERTIES& compilerProperties)
{
    return psdbAdapterFamily == compilerProperties.szAdapterFamily
        && psdbAbiVersion >= compilerProperties.MinimumABISupportVersion
        && psdbAbiVersion <= compilerProperties.MaximumABISupportVersion
        && HIDWORD(psdbApplicationProfileVersion) == HIDWORD(compilerProperties.ApplicationProfileVersion.Version);
}
```

Application eligibility additionally checks the PSDB's stored application name against the resolved application name or the registered application name, using a case-insensitive comparison. Exact application version, engine version and executable filename equality are not additional direct comparisons in this eligibility check, although those fields can influence the driver's selected application profile.

Unlike application names, adapter family names must match exactly, including case.

The offline compiler may not support every ABI version in the driver's range. To produce a compatible PSDB, choose a version in that range from the list returned by [`EnumerateAdapterFamilyABIVersions`](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilyabiversions).

<a id="delivery-selection-and-reporting"></a>
<a id="delivery-selection-and-reporting-reference"></a>
<a id="preference-and-reporting"></a>
<a id="selection-recommendations-and-driver-reporting"></a>
<a id="cache-update-flow"></a>
<a id="delivery-selection-and-updates"></a>
<a id="selection-recommendations"></a>
<a id="example-cache-update-flow"></a>

For installer choices among compatible PSDBs, see [Selection recommendations](shader-cache-registration.md#preference-and-reporting) and the [example cache update flow](shader-cache-registration.md#cache-update-flow).

<a id="failure-and-lifetime"></a>

## Absence, failures, controls and retained state

The runtime skips components it cannot acquire or whose names it cannot read. Automatic discovery requires a registered application, a component named `default` and a path for the current adapter family. If any is missing, the runtime opens no default PSDB.

The runtime opens the default PSDB read-only. It does not create a missing file, clear its contents or change its identity metadata. If the open fails, for example because the file is unreadable, unrecognized or incompatible, the runtime records the failing `HRESULT` and continues device initialization without a default PSDB.

If the runtime obtains a registered application during device cache initialization, it reads the description with [GetDesc](shader-cache-registration.md#id3dshadercacheapplication-getdesc). Failure of this call or of the required driver ABI query can propagate instead of triggering the filename fallback of [initial identity resolution](#effective-identity). Allocation failures outside the unsuccessful-open result handling can also fail initialization with `E_OUTOFMEMORY`.

During initialization, the runtime copies the configuration, the identity strings owned by the [application object](shader-cache-registration.md#id3dshadercacheapplication-getdesc) and the path owned by the [component](shader-cache-registration.md#id3dshadercachecomponent-getprecompiledcachepath). The device retains the opened session for its lifetime. Changes to registration or driver compatibility information affect subsequent initializations.

See [Control scope and failure ordering](shader-delivery-and-caching.md#cache-control-scope) for the per-device effects of [ShaderCacheControl](shader-delivery-and-caching.md#id3d12device9-shadercachecontrol) and shared cache clearing.

<a id="registration-override"></a>

## Overriding registration for testing

To test a PSDB on Windows without changing the registration catalog, set the D3DConfig `device` option `precompiled-db-path` to the file's path before starting the application. The runtime uses this file instead of the registered `default` component. It reads the settings once per process. An empty path leaves normal discovery in effect.

By default, `precompiled-db-registration-override` is `true`. The runtime takes the [application description](#effective-identity) from the specified file in preference to `SetApplicationIdentity` and registration. A [version 5 PSDB](offline-compilation.md#psdb-format) contains no application GUID, so the runtime uses `GUID_NULL`. The usual [PSDB compatibility checks](#compatibility) apply. If the runtime cannot read the description, it does not fall back to another identity source or open the registered PSDB.

Setting `precompiled-db-registration-override` to `false` overrides only the path. The runtime selects the application identity as usual but skips the compiler and application identity checks for the specified file.

<a id="psdb-selection"></a>

## Selecting a PSDB for object creation

Before the first lookup, the runtime selects one precompiled session and
its flags for the operation. It uses the first applicable choice:

1. A non-null `pSession` in a [PSDB subobject](shader-delivery-and-caching.md#psdb-subobject)
   in the pipeline state stream or state object description.
2. The device's [explicit default](#set-default-psdb), initially unset.
3. The session opened by [automatic discovery](#default-discovery) or the [registration override](#registration-override).

If `pSession` is null and `Flags` is `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_NONE`, the runtime treats the PSDB subobject as omitted. If none of the choices applies, the runtime selects no PSDB. If the selected session is disabled or a lookup misses, the runtime does not try another PSDB.

The selection applies to size queries, object code and metadata retrieval,
including shader lookups and pipelines created internally for that operation.
An operation retains its selected session while creation is in progress.

The runtime or driver may reuse existing shaders and other compiled objects with their original associations. Any new PSDB lookups for the operation use its selected session.

With `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_NONE`, the created object retains the selected explicit session for
its lifetime. With `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_CREATE_ONLY`, the object releases the association at
the end of creation. Later lookups for an object without a retained explicit
session use the automatically opened PSDB, if any. They do not consult
the current explicit default.

<a id="set-default-psdb"></a>

### ID3D12Device17::SetDefaultPrecompiledShaderCacheSession

#### Declaration

```cpp
HRESULT SetDefaultPrecompiledShaderCacheSession(
    ID3D12ShaderCacheSession1* pSession,
    D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAGS Flags
);
```

#### Behavior

Sets or clears the default explicit PSDB for this device.

The device retains its current non-null explicit default until the default
is replaced, cleared, or the device is destroyed, including when the default
uses `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_CREATE_ONLY`. The application may release its own reference after this
method returns successfully. Replacing or clearing the default releases the
device's reference to the previous session. It leaves the references held
by operations in progress and existing objects unchanged.

#### Parameters

`pSession`

[in, optional] A session in any of the four modes. A non-null session requires [explicit PSDB support](shader-delivery-and-caching.md#explicit-psdbs) and an application identity configured before device creation. Null clears the override even if either requirement is unmet.

`Flags`

[in] If `pSession` is null, `Flags` must be `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_NONE`. Otherwise, use that flag to let created objects retain the session for their lifetime or `D3D12_SHADER_CACHE_SESSION_SUBOBJECT_FLAG_CREATE_ONLY` to limit their [use of the session](#psdb-selection) to creation.

#### Return values

The method returns `S_OK` on success. It returns `E_INVALIDARG` for invalid flags, a null session with nonzero flags, or a non-null session without support or identity. Failure leaves the previous session and flags unchanged.

#### Concurrent creation and default changes

`SetDefaultPrecompiledShaderCacheSession` may be called concurrently with
creation operations and with other calls to `SetDefaultPrecompiledShaderCacheSession`.

Each successful setter call changes the device default session and its flags
atomically with respect to [PSDB selection](#psdb-selection). Concurrent setter
calls take effect in an order consistent with calls that do not overlap.
A creation operation overlapping a setter may select the session and flags
from before or after that change, but does not mix the two selections.

A creation operation begun after a successful setter returns observes that
change, unless another setter has subsequently changed the default. An
operation that has already selected a PSDB continues using that session
and its selected flags for the duration of creation.

The setter is not a completion barrier for creation operations. It may
return while operations using the previous default remain in progress.

<a id="device-state-object-statistics"></a>

## Device pipeline and state object creation statistics

[GetStateObjectStatistics](#api-id3d12devicestatistics-getstateobjectstatistics) reports separate creation and cache counters for pipeline state objects and state objects. It also reports whether an automatically opened PSDB is available.

### D3D12_CREATE_STATE_OBJECT_STATISTICS

```cpp
typedef struct D3D12_CREATE_STATE_OBJECT_STATISTICS
    {
    UINT NumCreated;
    UINT NumPSDBCacheMissed;
    UINT NumTotalCacheMissed;
    UINT NumCacheUnknown;
    } 	D3D12_CREATE_STATE_OBJECT_STATISTICS;
```

#### Members

`NumCreated`

The total number of objects successfully created.

`NumPSDBCacheMissed`

The subset of objects successfully created where all [required lookups](#runtime-cache-get-flags) were satisfied by caches observed by the runtime, but not all by a PSDB. This excludes objects counted in `NumTotalCacheMissed` or `NumCacheUnknown`. Partial PSDB lookup success, such as one shader in a PSO being found in the PSDB, counts here only if the remaining lookups were satisfied by other observed caches.

`NumTotalCacheMissed`

The number of successfully created objects for which at least one required lookup missed in all caches observed by the runtime, even if other required lookups succeeded.

`NumCacheUnknown`

The number of successfully created objects for which the runtime counted no required cache lookup. The cache hit status of these objects is unknown.

#### Remarks

Drivers that do not support the Advanced Shader Delivery DDIs can use internal caches that the runtime does not observe.

When neither a default nor an explicit PSDB is used, each successful creation is counted in `NumPSDBCacheMissed`, `NumTotalCacheMissed` or `NumCacheUnknown`, depending on the observed cache lookup results and driver support. These categories are mutually exclusive.

The number of PSDB cache hits is:

`NumPSDBCacheHits = NumCreated - NumPSDBCacheMissed - NumTotalCacheMissed - NumCacheUnknown;`

The number of cache hits from any cache, including PSDB and local caches:

`NumConfirmedHitsInAnyCache = NumCreated - NumTotalCacheMissed - NumCacheUnknown;`

### D3D12_STATE_OBJECT_STATISTICS

```cpp
typedef struct D3D12_STATE_OBJECT_STATISTICS
    {
    BOOL DefaultPSDBRegistered;
    D3D12_CREATE_STATE_OBJECT_STATISTICS PipelineStateObjectStatistics;
    D3D12_CREATE_STATE_OBJECT_STATISTICS StateObjectStatistics;
    } 	D3D12_STATE_OBJECT_STATISTICS;
```

#### Members

`DefaultPSDBRegistered`

`DefaultPSDBRegistered` indicates whether the device has an automatically opened PSDB available. Setting or clearing an explicit default does not change this value.
See [discovery](#default-discovery), [compatibility](#compatibility), and [opening requirements](#failure-and-lifetime).

`PipelineStateObjectStatistics`

Statistics for pipeline state objects created by the device.

`StateObjectStatistics`

Statistics for state objects created by the device.

<a id="api-id3d12devicestatistics-getstateobjectstatistics"></a>

### ID3D12DeviceStatistics::GetStateObjectStatistics

`ID3D12DeviceStatistics` derives from `IUnknown`. Retrieve it by querying a
device interface for `ID3D12DeviceStatistics`.

#### Declaration

```cpp
HRESULT GetStateObjectStatistics(
    D3D12_STATE_OBJECT_STATISTICS *pStatistics);
```

#### Parameters

`pStatistics`

[out] Receives the device's [statistics](#device-state-object-statistics).

#### Return values

Returns `S_OK` on success or a failure `HRESULT`.

#### Concurrent observations

Individual statistic counters are atomically updated, but each group of statistics is not synchronized with the API they represent.  For example, if calling ID3D12Device2::CreatePipelineState simultaneously with this API, you may retrieve statistics in between updating the PipelineStateObjectStatistics object creation counter and the miss counter.  If simultaneous statistics retrieval is required, it must be externally synchronized.

<a id="runtime-shader-cache-ddi"></a>

## Runtime shader cache DDI reference

The offline producer stores [vendor-keyed compiled values](offline-compilation.md#output-storage). Ordinary object creation consumes those values through the runtime shader cache callbacks.

For ordinary PSO or SO creation, the driver receives the full object description, and derives the same keys for looking up all values via shader cache callbacks. <ins><!-- d3d12-review-inline:begin:state-objects:D148-id3d12device5-createstateobject:0:authored:migration-e074d6923298f1fb-0 -->The runtime uses `D3D12_STATE_SUBOBJECT_TYPE_PSDB` for [session selection](#psdb-selection) and does not pass the subobject to the driver.<!-- d3d12-review-inline:end:state-objects:D148-id3d12device5-createstateobject:0:authored:migration-e074d6923298f1fb-0 --></ins>

This path contributes to [CreateGraphicsPipelineState](pipeline-state.md#id3d12device-creategraphicspipelinestate), [CreateComputePipelineState](pipeline-state.md#id3d12device-createcomputepipelinestate), [CreatePipelineState](pipeline-state.md#id3d12device2-createpipelinestate), [CreateStateObject](state-objects.md#createstateobject) and [AddToStateObject](state-objects.md#addtostateobject). The driver-derived compiled value key is not the application's SODB object key or compiler value group key. One object can require several values, and a value can be shared by several objects.

The driver can reuse compiled code from a [cached PSO blob](shader-delivery-and-caching.md#cached-pso-blobs) without looking it up through the shader cache callbacks. A [pipeline library](shader-delivery-and-caching.md#pipeline-libraries) can return an existing PSO without creating a new one.

The driver calls the runtime through the `D3D12DDI_TABLE_TYPE_0021_SHADERCACHE_CALLBACKS` table for `D3D12DDI_FEATURE_0021_SHADERCACHING`.

On Windows, the runtime reports [explicit PSDB support](shader-delivery-and-caching.md#explicit-psdbs)
for shader caching feature version `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0114_0`
or later.

The current interface uses `D3D12DDI_FEATURE_VERSION_SHADERCACHE_0118_0` (3), `D3D12DDI_SHADERCACHE_CALLBACKS_0118` and `D3D12DDI_SHADERCACHE_FUNCS_0118`.

<a id="runtime-cache-current-roles"></a>

### Current layouts and role associations

```cpp
typedef struct D3D12DDI_HANDLE_AND_TYPE
{
    VOID* Handle;
    D3D12DDI_HANDLETYPE Type;
} D3D12DDI_HANDLE_AND_TYPE;
```

```cpp
typedef struct D3D12DDI_SHADER_CACHE_VALUE
{
    _Field_size_bytes_opt_(ValueSize) void* pValue;
    SIZE_T ValueSize;
} D3D12DDI_SHADER_CACHE_VALUE;
```

```cpp
typedef union D3D12DDI_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D12DDI_VERSION_NUMBER;

typedef enum D3D12DDICAPS_TYPE_SHADERCACHE
{
    D3D12DDICAPS_TYPE_SHADERCACHE_ABI_SUPPORT   = 0,
} D3D12DDICAPS_TYPE_SHADERCACHE;

typedef struct D3D12DDIARG_SHADERCACHE_GETCAPS
{
    D3D12DDICAPS_TYPE_SHADERCACHE Type;
    VOID* pInfo;
    VOID* pData;
    UINT DataSize;
} D3D12DDIARG_SHADERCACHE_GETCAPS;
```

```cpp
typedef enum D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS
{
    D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAG_NONE                           = 0x00000000,

} D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS;

typedef struct D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118
{
    WCHAR szAdapterFamily[128];
    UINT64 MinimumABISupportVersion;
    UINT64 MaximumABISupportVersion;
    D3D12DDI_VERSION_NUMBER CompilerVersion;
    D3D12DDI_VERSION_NUMBER ApplicationProfileVersion;
} D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118;
```

```cpp
typedef struct D3D12DDI_SHADERCACHE_CALLBACKS_0118
{
    PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114   pfnShaderCacheGetValueCb;
    PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114 pfnShaderCacheStoreValueCb;
    PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB     pfnShaderCacheUnusedValueCb;
} D3D12DDI_SHADERCACHE_CALLBACKS_0118;

typedef struct D3D12DDI_SHADERCACHE_FUNCS_0118
{
    PFND3D12DDI_SHADERCACHE_GETCAPS             pfnShaderCacheGetCaps;
} D3D12DDI_SHADERCACHE_FUNCS_0118;
```

| Current role | Direction | Contract |
| --- | --- | --- |
| `D3D12DDI_DEVICE_FUNCS_CORE_0119::pfnImplicitShaderCacheControl` | runtime-to-driver | [Responsibility](shader-delivery-and-caching.md#driver-implicit-cache-control) |
| `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheGetValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-get) |
| `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheStoreValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-store) |
| `D3D12DDI_SHADERCACHE_CALLBACKS_0118::pfnShaderCacheUnusedValueCb` | driver-to-runtime | [Responsibility](runtime-cache-discovery.md#runtime-cache-unused-value) |
| `D3D12DDI_SHADERCACHE_FUNCS_0118::pfnShaderCacheGetCaps` | runtime-to-driver | [Responsibility](runtime-cache-discovery.md#runtime-cache-driver-caps) |
| `PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114::pCallbackFunc` | runtime-to-driver | [Responsibility](runtime-cache-discovery.md#runtime-cache-allocator) |

<a id="runtime-cache-driver-caps"></a>

### PFND3D12DDI_SHADERCACHE_GETCAPS

```cpp
typedef HRESULT (APIENTRY *PFND3D12DDI_SHADERCACHE_GETCAPS)(
    D3D12DDI_HDEVICE hDrvDevice,
    _In_ CONST D3D12DDIARG_SHADERCACHE_GETCAPS* pArgs
    );
```

Once the runtime and driver select this shader caching interface, the driver must support the ABI query. If the query fails, the runtime reports `DXGI_ERROR_DRIVER_INTERNAL_ERROR`.

On success, the driver fills the family, ABI, compiler and profile fields. See [Compiler version and application profile reporting](#driver-version-reporting).

#### Parameters

`hDrvDevice`

[in] <ins><!-- d3d12-review-inline:begin:runtime-cache-discovery:destination-20261218:40:authored:revision -->Driver device receiving the call.<!-- d3d12-review-inline:end:runtime-cache-discovery:destination-20261218:40:authored:revision --></ins>

`pArgs`

[in] For `D3D12DDICAPS_TYPE_SHADERCACHE_ABI_SUPPORT`, `pInfo` is null, `pData` addresses `D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118`, and `DataSize` is its `sizeof`. The header and output storage are borrowed for the call.

<a id="driver-version-reporting"></a>

### Compiler version and application profile reporting

[`D3D_SHADER_CACHE_COMPILER_PROPERTIES`](shader-cache-registration.md#d3d_shader_cache_compiler_properties) indicates the version information that the driver's compiler uses if compiling at application runtime.  It compiles at `MaximumABISupportVersion` with the indicated `CompilerVersion` and `ApplicationProfileVersion`.

CompilerVersion is provided for informational purposes.  It indicates the version of the compiler itself, and may not rev when application profiles do.

The driver's `ApplicationProfileVersion` is determined by inspecting the D3D12DDI_APPLICATION_DESC retrieved from D3DDDI_QUERYADAPTERTYPE_APPLICATIONDESC.  When the desc is not available or does not match a profile, this value should be zero.  When D3DDDI_QUERYADAPTERTYPE_APPLICATIONSPECIFICDRIVERBLOB is used, the blob should allow returning a value here that is consistent with when the blob was captured for replay scenarios.

The values in `D3D12DDI_SHADERCACHE_ABI_SUPPORT_DATA_0118` are expected to match the locally registered compiler:

- `szAdapterFamily` must be supported by the compiler plugin.
- `MaximumABISupportVersion` must be supported by the compiler plugin.
- `CompilerVersion` must match the `CompilerVersion` of the corresponding compiler registered for this driver.
- `ApplicationProfileVersion` must also match the compiler given the same adapter family and application description.

See
[D3D12_FEATURE_DATA_SHADERCACHE_ABI_SUPPORT](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support)
for the API payload and field widths. The [stored PSDB compatibility test](#compatibility) does not require compiler version equality. See
[GetApplicationProfileVersion](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion)
for the compiler API query and
[PFND3D12DDI_COMPILER_GET_APPLICATION_PROFILE_VERSION](offline-compilation.md#ddi-profile-version)
for the plugin DDI.

<a id="compiled-value-lookup"></a>

### Compiled value lookup during ordinary creation

For ordinary creation's typed runtime lookup, the precompiled slot is the session from [PSDB selection](#psdb-selection) and the dynamic slot is the device's default writable cache for the driver. `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_STORED_VALUES_ONLY` excludes the precompiled slot. Otherwise the callback searches the precompiled slot before the dynamic slot, advancing only after `DXGI_ERROR_NOT_FOUND` or `D3DDDIERR_NOTAVAILABLE`. Disabled sessions report unavailability. This is callback routing, not precedence over a driver’s internal cache, legacy cached PSO input or pipeline library reuse.

With otherwise valid arguments, get returns `D3DDDIERR_NOTAVAILABLE` if it has no eligible session to search. Store returns `D3DDDIERR_NOTAVAILABLE` if the writable cache is unavailable.

The driver must keep the key, input value buffers and allocator context valid until the callback returns. The runtime consumes the input data during the store call. Separate probes, fetches and lookups of different keys can observe different cache contents.

A PSDB miss can still be satisfied by a local cache. Callback failures are returned to the driver. They are not a new application-visible cache mismatch result. The ordinary creation result depends on the remaining creation work and the driver's result, not solely on the cache result.

<a id="runtime-cache-get"></a>

### PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114

```cpp
typedef HRESULT (APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHEGETVALUE_CB_0114)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeyLen) const void* pKey,
    SIZE_T KeyLen,
    D3D12DDI_SHADER_CACHE_GET_VALUE_FLAGS Flags,
    _Inout_opt_ D3D12DDI_SHADER_CACHE_VALUE* pObjectCode,
    _Inout_opt_ D3D12DDI_SHADER_CACHE_VALUE* pCompilerMetadata,
    _In_opt_ PFND3D12DDI_SHADERCACHEALLOCATIONFUNC pCallbackFunc,
    _Inout_opt_ void* pContext);
```

`pObjectCode` and `pCompilerMetadata` are independently optional get outputs. When the driver supplies either output, the runtime looks up both object code and compiler metadata. It reports results only through the supplied outputs.

If the driver omits both outputs, the runtime performs a legacy untyped lookup without returning data. In a registered read-only PSDB, this tests for object code. If the entry contains only compiler metadata, the runtime proceeds to the next eligible cache.

For each supplied output, `ValueSize` is the input capacity in bytes and the output stored size. The input capacity must not exceed `UINT_MAX`. A missing requested type has output size zero. After a successful lookup, the runtime does not search the next cache for missing types. If the driver supplies just one output and the cache contains only the other kind of value, the lookup is a hit. The callback returns `S_OK` with `ValueSize` set to zero for the supplied output.

A nonzero capacity requires a valid `pValue` buffer. If a found value fits, the runtime copies it into that buffer. With zero capacity and no allocation callback, get reports the required size without copying bytes. With nonzero insufficient capacity, it reports `DXGI_ERROR_MORE_DATA` and the required size. It can still process the other requested type.

The runtime does not return a pointer to database-owned storage.

#### Parameters

`hRTDevice`

[in] Runtime device callback context.

`hRTObject`

[in] A non-null `hRTObject.Handle` for get identifies a PSO (`D3D12DDI_HT_PIPELINE_STATE`) or SO (`D3D12DDI_HT_0054_STATE_OBJECT`) through `hRTObject.Type`. Other non-null get object types return `E_INVALIDARG`. A null get object handle during a shader lookup uses the active [creation selection](#psdb-selection) on the calling thread. Outside that context the runtime uses the implicit device caches. These are runtime object handles, not per-invocation compiler cache session handles.

`pKey`

[in] `pKey` must identify a nonempty byte sequence.

`KeyLen`

[in] Size of `pKey`, in bytes. `KeyLen` must not exceed `UINT_MAX`.

<a id="runtime-cache-get-flags"></a>

`Flags`

[in] `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_NONE` is zero. `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_STORED_VALUES_ONLY` (`0x1`) skips the precompiled slot in the [lookup order](#compiled-value-lookup). `D3D12DDI_SHADER_CACHE_GET_VALUE_FLAG_0118_PSDB_MISS_EXPECTED` (`0x2`) marks the lookup as optional for [creation statistics](#device-state-object-statistics). It does not change the selected cache slots. Unrecognized get flags return `E_INVALIDARG`.

`pObjectCode`

[in, out, optional] Object code value storage and byte size.

`pCompilerMetadata`

[in, out, optional] Compiler metadata value storage and byte size.

`pCallbackFunc`

[in, optional] [Allocator for retrieved cache values](#runtime-cache-allocator).

`pContext`

[in, out, optional] Caller context passed to the allocation function.

#### Return values

If the key length or an input capacity exceeds its upper bound, the callback returns `E_INVALIDARG` before searching the caches.

The typed get path returns `S_OK` for a successful lookup/probe, `DXGI_ERROR_NOT_FOUND` for absence, `DXGI_ERROR_MORE_DATA` for insufficient nonzero capacity, `E_OUTOFMEMORY` for allocation failure and `E_INVALIDARG` for invalid arguments. Recognized cache-full, corruption and hash-collision errors can also propagate. Other underlying session failures are mapped to `D3DDDIERR_NOTAVAILABLE`.

<a id="runtime-cache-allocator"></a>

### PFND3D12DDI_SHADERCACHEALLOCATIONFUNC

```cpp
typedef VOID* (APIENTRY *PFND3D12DDI_SHADERCACHEALLOCATIONFUNC) (
    SIZE_T SizeInBytes,
    _Inout_opt_ VOID* pContext);
```

With zero capacity and `pCallbackFunc` supplied, the runtime calls that allocator synchronously with the found value's byte size and `pContext`, copies the value into the returned storage, and returns its pointer in `pValue`. A null allocation result produces `E_OUTOFMEMORY`. Other outputs can already have been processed.

The driver owns the output storage and must release any buffers its allocator returned, even if the lookup fails.

#### Parameters

`SizeInBytes`

[in] Requested allocation size, in bytes.

`pContext`

[in, out, optional] Context supplied to the callback.

<a id="runtime-cache-store"></a>

### PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114

```cpp
typedef HRESULT(APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHESTOREVALUE_CB_0114)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeyLen) const void* pKey,
    SIZE_T KeyLen,
    _In_ CONST D3D12DDI_SHADER_CACHE_VALUE* pObjectCode,
    _In_opt_ CONST D3D12DDI_SHADER_CACHE_VALUE* pCompilerMetadata);
```

For ordinary creation, the typed store callback writes to the device's default writable cache for the driver, not the precompiled slot, even when the selected session is writable. A store does not guarantee later residency.

#### Parameters

`hRTDevice`

[in] Runtime device callback context.

`hRTObject`

[in] Runtime pipeline state or state object association for the cache operation.

`pKey`

[in] The key must identify a nonempty byte sequence. Key and value byte counts must not exceed `UINT_MAX` even though the DDI uses `SIZE_T`.

`KeyLen`

[in] Size of `pKey`, in bytes.

`pObjectCode`

[in] Object code is required. Each supplied `D3D12DDI_SHADER_CACHE_VALUE` must identify a non-null buffer containing a nonempty value.

`pCompilerMetadata`

[in, optional] Compiler metadata value storage and byte size.

#### Return values

Store can report unavailable storage before validating its inputs. Store can return `DXGI_ERROR_ALREADY_EXISTS`, `DXGI_ERROR_CACHE_FULL` or `E_OUTOFMEMORY`, as well as invalid-argument and unavailable results. See [cache availability](#compiled-value-lookup).

<a id="runtime-cache-unused-value"></a>

### PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB

```cpp
typedef HRESULT(APIENTRY CALLBACK *PFND3D12DDI_SHADERCACHEUNUSEDVALUE_CB)(
    D3D12DDI_HRTDEVICE hRTDevice,
    D3D12DDI_HANDLE_AND_TYPE hRTObject,
    _In_reads_bytes_(KeySize) const void* pKey,
    SIZE_T KeySize,
    D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAGS Flags
    );
```

`pfnShaderCacheUnusedValueCb` reports an unused compiled value hit for a runtime object. The driver must supply valid runtime handles and input storage for the synchronous call.

<ins><!-- d3d12-review-inline:begin:asd-exchange:unused:0:authored:example -->For example, the driver can find compiled code in the cache but decide not to use it after inspecting the accompanying compiler metadata. It can report that hit as unused without evicting the code.<!-- d3d12-review-inline:end:asd-exchange:unused:0:authored:example --></ins>

#### Parameters

`hRTDevice`

[in] Runtime device callback context.

`hRTObject`

[in] Runtime pipeline state or state object association. A null object handle leaves the notification unassociated with an individual object.

`pKey`

[in] Driver-compiled value key bytes.

`KeySize`

[in] Size of `pKey`, in bytes. The key byte count must fit `UINT_MAX`.

`Flags`

[in] The driver must specify `D3D12DDI_SHADER_CACHE_UNUSED_VALUE_FLAG_NONE` (zero).

#### Return values

An accepted unused-value notification returns `S_OK` and updates accounting only. It does not look up or evict the cache entry.

The callback returns `E_INVALIDARG` for unknown flag bits or a key byte count greater than `UINT_MAX`.
