<a id="shader-cache-registration"></a>

# Shader cache registration lifecycle and target discovery

The D3D Shader Cache Registration (D3DSCR) API is a nano-COM-based API for managing the registration of and enumeration of State Object Databases (SODBs) and Pre-Compiled Shader Databases (PSDBs) on the end-user system. This API is intended to be used by game installers such as the Xbox Store, Steam etc. during their game installation and update process.

<a id="catalog-identity"></a>

## Catalog identity and persistence

`ID3DShaderCacheApplication` represents an application or game installed on a system. Each application can have zero or more Components which represent cached shader objects.

A shader component has a name, an optional SODB path and zero or more PSDB paths indexed by adapter family. An installer can [register PSDBs](#id3dshadercacheapplication-registercomponent) without installing the SODB used to compile them.

`ID3DShaderCacheExplorer` creates a read-only view of the current state of the shader cache registration on the system. Any mutable operations on `ID3DShaderCacheApplication` or `ID3DShaderCacheComponent` objects obtained through this interface will fail and no state will be updated.

`D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE` defines the user account scope of shader cache application registration. In practice this will determine the root path in the Windows registry where data will be stored. For example, if the installer is run with Windows Administrator privilege level then `D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM` should be used.

Registrations persist independently of the interfaces returned to the caller. User registrations apply to the current user and system registrations are machine-wide. The caller must have write access to the selected scope. Selecting a scope does not elevate the caller.

Persistent installer, application, component and adapter family keys are case-insensitive. Installer names that differ only in case can be [active at the same time](#id3dshadercacheinstallerfactory-createinstaller) but write to the same catalog within a scope. The client must return a consistent installer name throughout its installer object's lifetime.

Within an installer and its scope, reusing a registered application name updates its description and executable path while retaining its components. Explorer lookup uses the full executable path, which need not be unique across names or installers. The API specifies no general precedence among scopes or installers. `pExeFilename` identifies the game even if the executable is renamed.

Component registration updates the named component's SODB path and replaces the paths for the supplied adapter families. It retains mappings for omitted families. Removing the component removes the entire association. Registering a path does not validate file contents or transfer file ownership. Removing a registration does not delete files.

Application and component objects own the metadata returned by their pointer getters. Previously acquired objects need not refresh together when the catalog changes. Catalog changes and access failures can affect counts and enumeration. A count does not lock the catalog or guarantee stable indices.

Registration updates do not replace a device's [already-open default cache session](runtime-cache-discovery.md#failure-and-lifetime).

<a id="installation-and-updates"></a>

## Installation and updates

![Diagram representing the workflow of how the Shader Cache registration API should be used for the game store Install/Update scenario](../images/AdvancedShaderDelivery/D3DShaderCacheRegistrationAPI_Install.png "Install / Update Scenario")

This diagram demonstrates the interactions between the Game Store/Installer and the D3DSCR API during the game install and update process. A typical process is as follows:

1. The game's files are installed to the end user's machine. The SODBs may or may not be included with that step. If SODBs are part of the game's content, they'll be present, but if SODBs are add-ons only used to drive offline compilation, they are not required on end user machines.
2. The installer will instantiate the D3DSCR API and proceed to register the game that was just installed, providing its executable path on disk and application description to [`RegisterApplication`](#id3dshadercacheinstaller-registerapplication), then registering each component with [`RegisterComponent`](#id3dshadercacheapplication-registercomponent).
3. The installer uses [target discovery](#target-discovery) to determine which graphics adapter families and compiler ABI versions the installed game should target. The [example](#registration-example) calls the application's [`GetPrecompileTargetCount`](#id3dshadercacheapplication-getprecompiletargetcount) and [`GetPrecompileTargets`](#id3dshadercacheapplication-getprecompiletargets).
4. With the adapter and compiler information in hand the installer will fetch a [PSDB](#preference-and-reporting) which matches the application and compiler combination from a compilation service.
5. The PSDB is installed by the installer to a disk location of its choice.
6. The installer will use D3DSCR to register the newly installed PSDB for the game's component with [`RegisterComponent`](#id3dshadercacheapplication-registercomponent).

<a id="target-discovery"></a>

## Target discovery

Installer target discovery returns compiler compatibility information for each eligible GPU adapter that supports PSDBs. Multiple adapters can belong to the same family.

The installer captures its adapter records at creation. The installer skips records without offline cache ABI metadata, records with an empty adapter family and records for adapters that are no longer present. Later driver or compiler changes can affect profile queries and cause adapter omission or discovery failure without automatically refreshing the [upper bound](#id3dshadercacheinstaller-getmaxprecompiletargetcount). An application object retains its discovered target records. Driver update callbacks do not automatically refresh those records.

When the installer supplies a [`D3D_SHADER_CACHE_APPLICATION_DESC`](#d3d_shader_cache_application_desc), system target discovery must filter eligible adapter records to the adapters preferred for that application and sort the results by application preference. Target records of application objects created by an installer are discovered the same way. No particular Windows settings algorithm, order among equally preferred adapters, or stability across updates is specified.

Without an application description, installer discovery applies no application preference filter, skips the profile query and sets `ApplicationProfileVersion` to zero. This allows initial negotiation with a service without application identity. Before downloading PSDBs, the installer should check `ApplicationProfileVersion` for compatibility. To restrict discovery to preferred adapters, the installer must supply application identity.

If the caller selects a device or adapter, the explorer must use that selection even when the system lists other application preferences. A catalog-only explorer has no adapter targets.

For an application-dependent profile query, registration resolves the adapter's family in its registered compiler, enumerates that compiler's [supported family ABI set](offline-compilation.md#id3d12compilerfactory-enumerateadapterfamilyabiversions), and chooses the greatest member within the driver's inclusive minimum/maximum ABI interval. It queries the [application profile](offline-compilation.md#id3d12compilerfactory-getapplicationprofileversion) for that compiler target and the supplied application metadata.

An incompatible compiler family or an empty intersection with the driver's interval fails discovery with `DXGI_ERROR_DRIVER_INTERNAL_ERROR`. A missing registered compiler path can omit the adapter. Other compiler/adapter query failures can fail discovery. The returned record still reports the driver's ABI interval and compiler version, not a contiguous expansion of the compiler's supported ABI set and not necessarily the ABI chosen to query the profile. See [Version domains](offline-compilation.md#version-domains) and the device's [shader cache ABI support payload](devices-and-capabilities.md#d3d12_feature_data_shadercache_abi_support).

`CompilerVersion` is provided for informational purposes. It indicates the version of the compiler itself, and may not rev when application profiles do.

<a id="delivery-selection-and-reporting"></a>

## Delivery selection and updates

<a id="delivery-selection-and-reporting-reference"></a>

<a id="preference-and-reporting"></a>

### Selection recommendations

<a id="selection-recommendations-and-driver-reporting"></a>

When choosing among compatible PSDBs to register, the installer or service should prefer the highest ABI version, breaking ties by choosing the highest application profile version.

<a id="cache-update-flow"></a>

### Example cache update flow

Below is an example of how a client could check for updates to precompiled caches.   Besides checking cache/driver compatibility on the client, the driver ABI version range is used to check for compiler updates:

- The client constructs a URL to ask "What's the compiler version of the latest cache for ABI version X and adapter family Y?"
- The server responds with compiler version Z by just serving a cached file.
- The client checks "Is my cache older than Z?"
- If so, the client asks "Give me cache version Z for adapter family Y" by constructing a URL. The server responds with a cached file. The client registers the file with the [Shader Cache Registration API](#installation-and-updates).

<a id="registration-abi"></a>
<a id="d3d_shader_cache_psdb_properties"></a>
<a id="d3d_version_number"></a>
<a id="d3d_shader_cache_compiler_properties"></a>

## Public registration ABI

The registration ABI defines its own types, distinct from similarly named compiler and D3D12 types. The runtime interfaces derive from `IUnknown`. The caller implements [`ID3DShaderCacheInstallerClient`](#id3dshadercacheinstallerclient), which has exactly three methods and does not derive from `IUnknown`.

```cpp
typedef enum D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE
{
    D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER,
    D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM
} D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE;

typedef struct D3D_SHADER_CACHE_PSDB_PROPERTIES
{
    const wchar_t* pAdapterFamily;
    const wchar_t* pPsdbPath;
} D3D_SHADER_CACHE_PSDB_PROPERTIES;

typedef enum D3D_SHADER_CACHE_TARGET_FLAGS
{
    D3D_SHADER_CACHE_TARGET_FLAG_NONE = 0,
}D3D_SHADER_CACHE_TARGET_FLAGS;

typedef union D3D_VERSION_NUMBER
{
    UINT64 Version;
    UINT16 VersionParts[4];
} D3D_VERSION_NUMBER;

typedef struct D3D_SHADER_CACHE_COMPILER_PROPERTIES
{
    wchar_t szAdapterFamily[128];
    UINT64 MinimumABISupportVersion;
    UINT64 MaximumABISupportVersion;
    D3D_VERSION_NUMBER CompilerVersion;
    D3D_VERSION_NUMBER ApplicationProfileVersion;
} D3D_SHADER_CACHE_COMPILER_PROPERTIES;

DEFINE_ENUM_FLAG_OPERATORS(D3D_SHADER_CACHE_TARGET_FLAGS)

typedef struct SC_HANDLE__ *SC_HANDLE;
```

`D3D_VERSION_NUMBER` uses the encoding described in [Version numbers](state-object-databases-and-identity.md#d3d12_version_number).

`D3D_SHADER_CACHE_TARGET_FLAGS` contains flags to modify target lookup behavior. The flags are currently reserved.

`D3D_SHADER_CACHE_PSDB_PROPERTIES::pAdapterFamily` and `pPsdbPath` must be
NUL-terminated strings. The compiler properties' inline family storage holds
128 wide characters including the terminating NUL. See
[Version domains](offline-compilation.md#version-domains) and
[Target discovery](#target-discovery) for the target ABI, inclusive driver
interval and application profile meanings.

<a id="d3d_shader_cache_application_desc"></a>

### D3D_SHADER_CACHE_APPLICATION_DESC

```cpp
typedef struct D3D_SHADER_CACHE_APPLICATION_DESC
{
    const wchar_t* pExeFilename;
    const wchar_t* pName;
    D3D_VERSION_NUMBER Version;
    const wchar_t* pEngineName;
    D3D_VERSION_NUMBER EngineVersion;
} D3D_SHADER_CACHE_APPLICATION_DESC;
```

The application desc is metadata used for drivers, compilers, and the D3D12 runtime to uniquely identify an application.

#### Members

`pExeFilename`

`pExeFilename` should be the filename for the main game exe, not any storefront or other game launchers.  The filename should be the game's typical filename, and does not have to match the exe filename on disk.  For example, if the game exe were simply renamed, the `pExeFilename` passed to this API does not change.

`pName`

The application title. This is the registration name within the installer and its scope, distinct from the executable filename.

<a id="factory-bootstrap"></a>

## Factory bootstrap and ownership

[`ID3DShaderCacheInstallerFactory`](#id3dshadercacheinstallerfactory) creates [installers](#id3dshadercacheinstallerfactory-createinstaller) and [explorers](#id3dshadercacheinstallerfactory-createexplorer). To obtain the factory, call [`D3D12GetInterface`](devices-and-capabilities.md#d3d12getinterface) with `CLSID_D3DShaderCacheInstallerFactory` and `IID_ID3DShaderCacheInstallerFactory`.

The caller owns each returned `IUnknown` reference and must release it. When an interface output is requested from a registration API method, the method sets that output to null if interface negotiation rejects `riid`. Earlier failures do not necessarily clear the output.

<a id="id3dshadercacheinstallerfactory"></a>

## ID3DShaderCacheInstallerFactory

<a id="id3dshadercacheinstallerfactory-createinstaller"></a>

### ID3DShaderCacheInstallerFactory::CreateInstaller

#### Declaration

```cpp
HRESULT CreateInstaller( ID3DShaderCacheInstallerClient* pClient, REFIID riid, void** ppvInstaller);
```

#### Behavior

Creates a shader cache installer.

For USER scope, only a single instance of a given installer name may be active within a Windows session. For SYSTEM scope, only a single instance of a given installer name may be active across the machine. Active installer names are compared case-sensitively. Installers are identified by the name returned by the `ID3DShaderCacheInstallerClient` interface at creation time.

The installer calls [`GetInstallerName`](#id3dshadercacheinstallerclient-getinstallername) and [`GetInstallerScope`](#id3dshadercacheinstallerclient-getinstallerscope) at creation. It retains the client pointer for notifications.

#### Parameters

[`pClient`](#id3dshadercacheinstallerclient)

[in] Required. The client must remain alive until the installer and any notification teardown have completed. The client has no `AddRef`/`Release` protocol. A caller must not unload a DLL that supplies a still-live client implementation or runtime interface.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheInstaller`.

`ppvInstaller`

[out] Required. Receives the installer interface on success.

#### Return values

Returns `S_OK` on success. A null client or output returns `E_INVALIDARG`. An unsupported requested interface returns `E_NOINTERFACE`. Allocation failure returns `E_OUTOFMEMORY`.

A duplicate active identity can fail with `HRESULT_FROM_WIN32(ERROR_ALREADY_EXISTS)`. Access and other initialization errors propagate.

<a id="id3dshadercacheinstallerfactory-createexplorer"></a>

### ID3DShaderCacheInstallerFactory::CreateExplorer

#### Declaration

```cpp
HRESULT CreateExplorer( IUnknown* pUnknown, REFIID riid, void** ppvExplorer);
```

#### Behavior

Creates a read-only shader cache explorer. The caller need not keep the device or adapter alive to keep the returned objects' copied registration metadata valid.

#### Parameters

`pUnknown`

[in, optional] A device or adapter that supplies the context for [target discovery](#target-discovery). A non-null object must expose `ID3D12Device`, `IDXCoreAdapter` or `IDXGIAdapter4`. A base `IDXGIAdapter` pointer is acceptable if its object supports querying `IDXGIAdapter4`. A null pointer permits catalog-only exploration with no adapter targets.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheExplorer`.

`ppvExplorer`

[out] Required. Receives the explorer interface on success.

#### Return values

Returns `S_OK` on success. A null output or unsupported non-null context returns `E_INVALIDARG`. An unsupported requested output interface returns `E_NOINTERFACE`. Allocation failure returns `E_OUTOFMEMORY`.

Device feature query and adapter/context discovery failures propagate.

<a id="id3dshadercacheinstallerclient"></a>

## ID3DShaderCacheInstallerClient

The user should instantiate their own final implementation of this interface and pass it to the D3DSCR API during `ID3DShaderCacheInstaller` creation. This object must persist for the lifetime of the `ID3DShaderCacheInstaller` object it is used with.

<a id="id3dshadercacheinstallerclient-getinstallername"></a>

### ID3DShaderCacheInstallerClient::GetInstallerName

#### Declaration

```cpp
HRESULT GetInstallerName( SIZE_T* pNameLength, wchar_t* pName);
```

#### Behavior

The runtime first queries the character count. If the query fails, installer creation fails without a second call. After allocating the buffer, the runtime calls the method again to retrieve the name. Unlike [`ID3DShaderCacheApplication::GetInstallerName`](#id3dshadercacheapplication-getinstallername), this method fills a buffer supplied by the runtime.

#### Parameters

`pNameLength`

[in, out] Required. With `pName == nullptr`, write the required count of `wchar_t` characters including the terminating NUL. Otherwise the input count is the buffer capacity in characters and must be at least the required count.

`pName`

[out, optional] If non-null, write the NUL-terminated name within the supplied capacity. The client must not write beyond an undersized buffer.

#### Return values

The client returns `S_OK` when it supplies the requested length or name and a failure `HRESULT` otherwise. Installer creation propagates a failed client result. The [example](#registration-example) uses `E_INVALIDARG` for null `pNameLength` or insufficient capacity. The short-buffer code is implementation-specific.

<a id="id3dshadercacheinstallerclient-getinstallerscope"></a>

### ID3DShaderCacheInstallerClient::GetInstallerScope

#### Declaration

```cpp
D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE GetInstallerScope();
```

#### Behavior

Returns the [registration scope](#catalog-identity) selected by the client.

#### Return values

`D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER` or `D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_SYSTEM`.

<a id="id3dshadercacheinstallerclient-handledriverupdate"></a>

### ID3DShaderCacheInstallerClient::HandleDriverUpdate

#### Declaration

```cpp
HRESULT HandleDriverUpdate( ID3DShaderCacheInstaller* pInstaller);
```

#### Behavior

The system calls this method asynchronously to notify a [subscribed installer](#id3dshadercacheinstaller-registerdriverupdatelistener) of a graphics driver installation or update. Notification does not download, recompile or replace caches or update the catalog.

#### Parameters

`pInstaller`

[in] A borrowed pointer to the notifying installer. The client must remain valid throughout callbacks and [listener teardown](#id3dshadercacheinstaller-unregisterdriverupdatelistener).

#### Return values

The client returns an `HRESULT` describing its handling.

<a id="id3dshadercacheinstaller"></a>

## ID3DShaderCacheInstaller

`ID3DShaderCacheInstaller` manages the registration of applications and their associated SODBs and PSDBs.

<a id="id3dshadercacheinstaller-registerapplication"></a>

### ID3DShaderCacheInstaller::RegisterApplication

#### Declaration

```cpp
HRESULT RegisterApplication( const wchar_t* pExePath, const D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc, REFIID riid, void** ppvApp);
```

#### Behavior

Registers or updates application metadata within this installer and scope. See [Catalog identity and persistence](#catalog-identity).

#### Parameters

`pExePath`

[in] Required. The nonempty, NUL-terminated full path to the main game executable. Explorer lookup uses this path, so consider any hard links.

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[in] Required. `pName` and `pExeFilename` must be nonempty, NUL-terminated strings. `pEngineName` may be null and is then read back as an empty string. The method copies the input strings, including the executable path, so the caller need not retain them after the call.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheApplication`. The method skips interface negotiation if the output pointer is null.

`ppvApp`

[out, optional] Receives the application interface. If `ppvApp` is null, the method registers the application without returning an object.

#### Return values

Returns `S_OK` on success. The described missing or empty required values return `E_INVALIDARG`. An unsupported requested interface returns `E_NOINTERFACE` when an object is requested. Allocation, permission and persistent catalog errors can propagate.

Persistent registration can complete before output object creation or interface negotiation fails.

<a id="id3dshadercacheinstaller-removeapplication"></a>

### ID3DShaderCacheInstaller::RemoveApplication

#### Declaration

```cpp
HRESULT RemoveApplication( ID3DShaderCacheApplication* pApplication);
```

#### Behavior

Removes the application's registration and its component registrations from this installer's catalog.

Successful removal invalidates the object supplied in `pApplication`. The caller retains responsibility for releasing its reference and should treat cached application indices as invalid.

#### Parameters

`pApplication`

[in] Required. A runtime-provided application object identifying a registration belonging to this installer and scope. Holding a read-only application view does not prevent a separately held mutable installer from removing its registration.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` for a null object or a mismatched installer identity. Allocation, permission and catalog errors can also occur. The method can invalidate the object before deletion from the catalog fails.

<a id="id3dshadercacheinstaller-getapplicationcount"></a>

### ID3DShaderCacheInstaller::GetApplicationCount

#### Declaration

```cpp
UINT GetApplicationCount();
```

#### Behavior

Counts this installer's registered applications in its selected scope.

#### Return values

The application count. A catalog read failure can yield zero.

<a id="id3dshadercacheinstaller-getapplication"></a>

### ID3DShaderCacheInstaller::GetApplication

#### Declaration

```cpp
HRESULT GetApplication( UINT index, REFIID riid, void** ppvApp);
```

#### Behavior

Retrieves an application from this installer's catalog. Removals and other catalog changes can invalidate cached positions.

#### Parameters

`index`

[in] The zero-based index of an existing application.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheApplication`.

`ppvApp`

[out] Required. Receives the application interface on success.

#### Return values

Returns `S_OK` on success, `E_INVALIDARG` for an index at or beyond the current count and `E_NOINTERFACE` for an unsupported interface. Catalog and allocation failures can propagate.

<a id="id3dshadercacheinstaller-clearallstate"></a>

### ID3DShaderCacheInstaller::ClearAllState

#### Declaration

```cpp
HRESULT ClearAllState();
```

#### Behavior

Clears the application and component registrations belonging to this installer in its selected scope. Files, listener subscriptions and service triggers remain intact. Outstanding application and component objects need not refresh or become invalid together.

#### Return values

Returns `S_OK` on success. Permission, catalog and allocation errors can propagate. The operation does not guarantee rollback on failure.

<a id="id3dshadercacheinstaller-getmaxprecompiletargetcount"></a>

### ID3DShaderCacheInstaller::GetMaxPrecompileTargetCount

#### Declaration

```cpp
UINT GetMaxPrecompileTargetCount();
```

#### Behavior

Provides an upper bound for sizing the installer's [`GetPrecompileTargets`](#id3dshadercacheinstaller-getprecompiletargets) array from the adapter records [captured at creation](#target-discovery). Later adapter removal does not automatically reduce the bound.

#### Return values

An upper bound on the target count. Application preference filtering and later profile query omissions can produce fewer entries.

<a id="id3dshadercacheinstaller-getprecompiletargets"></a>

### ID3DShaderCacheInstaller::GetPrecompileTargets

#### Declaration

```cpp
HRESULT GetPrecompileTargets( const D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc, UINT* pArraySize, D3D_SHADER_CACHE_COMPILER_PROPERTIES* pArray, D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

Retrieves compiler properties from the installer's [captured adapter records](#target-discovery).

#### Parameters

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[in, optional] Null requests profile-independent [target discovery](#target-discovery). Otherwise `pExeFilename` and `pName` must be readable NUL-terminated strings. `pEngineName` is optional and must be readable and NUL-terminated when non-null. The description and strings must remain valid for the call. The method does not retain them.

`pArraySize`

[in, out] Required. On input, the array capacity in structures. On `S_OK` or `DXGI_ERROR_MORE_DATA`, the available count, which can exceed that capacity. [`GetMaxPrecompileTargetCount`](#id3dshadercacheinstaller-getmaxprecompiletargetcount) provides an upper bound.

[`pArray`](#d3d_shader_cache_compiler_properties)

[out, optional] Caller-owned storage for the input capacity. The method writes the prefix that fits and zero-initializes unused elements. With zero capacity it writes no elements. `pArray` may be null only with zero capacity. Family strings are stored inline and need no separate release.

`flags`

[in] Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.

#### Return values

The method writes the available count and returns `S_OK` if all entries fit, including when the count is zero. If the count exceeds capacity, it returns `DXGI_ERROR_MORE_DATA` and may have written a prefix of the entries. The count can change between calls.

The method returns `E_INVALIDARG` for nonzero reserved flags or `DXGI_ERROR_DRIVER_INTERNAL_ERROR` if the compiler family is incompatible or no supported compiler ABI falls within the driver interval. Allocation and discovery errors propagate.

<a id="id3dshadercacheinstaller-registerdriverupdatelistener"></a>

### ID3DShaderCacheInstaller::RegisterDriverUpdateListener

#### Declaration

```cpp
HRESULT RegisterDriverUpdateListener();
```

#### Behavior

Subscribes the installer to graphics driver installation and update notifications through [`HandleDriverUpdate`](#id3dshadercacheinstallerclient-handledriverupdate).

When a new driver is available on the system the installer will need to review applications it has registered to determine if the PSDBs associated with the device have been [invalidated](runtime-cache-discovery.md#compatibility).

There is one active listener subscription per installer object.

#### Return values

Returns `S_OK` on successful subscription. Repeated registration on an already subscribed installer returns `DXGI_ERROR_ALREADY_EXISTS`. Notification query or subscription failure returns `E_FAIL`.

<a id="id3dshadercacheinstaller-unregisterdriverupdatelistener"></a>

### ID3DShaderCacheInstaller::UnregisterDriverUpdateListener

#### Declaration

```cpp
HRESULT UnregisterDriverUpdateListener();
```

#### Behavior

Removes this installer's listener subscription. Successful removal and installer destruction both wait for outstanding notifications to complete. Installer destruction tears down the subscription. Neither operation removes a separately configured service trigger.

#### Return values

Returns `S_OK` on successful removal. With no registered listener, the method returns `E_INVALIDARG`. Notification teardown failure returns `E_FAIL`.

Callbacks may continue after a failed removal.

<a id="id3dshadercacheinstaller-registerservicedriverupdatetrigger"></a>

### ID3DShaderCacheInstaller::RegisterServiceDriverUpdateTrigger

#### Declaration

```cpp
HRESULT RegisterServiceDriverUpdateTrigger(SC_HANDLE hServiceHandle);
```

#### Behavior

This function registers a Windows service trigger that will automatically start a service when a driver is installed or updated. This service trigger should be used to review registered applications to determine if the PSDBs associated with the device have been invalidated.

`ChangeServiceConfig2W` and related Win32 APIs can be used to modify the supplied service's `SERVICE_CONFIG_TRIGGER_INFO` if required.

The method preserves unrelated triggers. The service configuration persists independently of the installer object and its in-process listener. Starting the service does not itself update registrations or fetch PSDBs.

#### Parameters

`hServiceHandle`

[in] A borrowed Windows service handle with `SERVICE_QUERY_CONFIG` and `SERVICE_CHANGE_CONFIG` access. The caller keeps the handle valid for the call and closes it using the service API.

#### Return values

Returns `S_OK` on success. An existing matching trigger returns `DXGI_ERROR_ALREADY_EXISTS`. Denied service configuration access returns `E_ACCESSDENIED`. An invalid service handle detected during query returns `E_INVALIDARG`. Other query or change failures return `E_FAIL`.

<a id="id3dshadercacheinstaller-unregisterservicedriverupdatetrigger"></a>

### ID3DShaderCacheInstaller::UnregisterServiceDriverUpdateTrigger

#### Declaration

```cpp
HRESULT UnregisterServiceDriverUpdateTrigger(SC_HANDLE hServiceHandle);
```

#### Behavior

Removes matching driver update trigger data from the specified service, retaining unrelated trigger data and triggers. Removal does not stop the service or remove a live installer listener.

#### Parameters

`hServiceHandle`

[in] A borrowed Windows service handle with `SERVICE_QUERY_CONFIG` and `SERVICE_CHANGE_CONFIG` access. The caller keeps the handle valid for the call and closes it using the service API.

#### Return values

Returns `S_OK` on success. If no matching trigger is present, the method returns `DXGI_ERROR_NOT_FOUND`. Denied access returns `E_ACCESSDENIED`. An invalid service handle detected during query returns `E_INVALIDARG`. Other query or change failures return `E_FAIL`.

<a id="id3dshadercacheexplorer"></a>

## ID3DShaderCacheExplorer

<a id="id3dshadercacheexplorer-getapplicationfromexepath"></a>

### ID3DShaderCacheExplorer::GetApplicationFromExePath

#### Declaration

```cpp
HRESULT GetApplicationFromExePath( const wchar_t* pFullExePath, REFIID riid, void** ppvApp);
```

#### Behavior

Searches system and current-user registrations by full executable path and returns a read-only application object.

#### Parameters

`pFullExePath`

[in] Required. The NUL-terminated full executable path, not the application's `pExeFilename` metadata.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheApplication`.

`ppvApp`

[out] Required. Receives the application interface on success.

#### Return values

`S_OK` on success; `E_INVALIDARG` for a null path or output; `E_NOINTERFACE` for an unsupported requested interface. A catalog search that completes without a matching application returns `E_FAIL`. Catalog/allocation/context-dependent discovery errors can propagate.

<a id="id3dshadercacheapplication"></a>

## ID3DShaderCacheApplication

<a id="id3dshadercacheapplication-getexepath"></a>

### ID3DShaderCacheApplication::GetExePath

#### Declaration

```cpp
HRESULT GetExePath( const wchar_t** pExePath);
```

#### Behavior

Retrieves the full executable path used to look up the registration. This path can differ from the application's `pExeFilename` metadata.

#### Parameters

`pExePath`

[out] `pExePath` is required. On success it receives a borrowed NUL-terminated wide string pointer owned by the application object. The caller must not use the string after releasing the application.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for a null output pointer or `DXGI_ERROR_NOT_CURRENT` if the application has been explicitly invalidated. On failure, the method does not clear a valid output variable.

<a id="id3dshadercacheapplication-getdesc"></a>

### ID3DShaderCacheApplication::GetDesc

#### Declaration

```cpp
HRESULT GetDesc( D3D_SHADER_CACHE_APPLICATION_DESC* pApplicationDesc);
```

#### Behavior

Retrieves the application object's retained description.

#### Parameters

[`pApplicationDesc`](#d3d_shader_cache_application_desc)

[out] `pApplicationDesc` is required and points to caller-owned structure storage. The returned string pointers are borrowed from the application object and must not be freed or used after it is released. The version values are copied.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for a null output pointer or `DXGI_ERROR_NOT_CURRENT` if the application has been explicitly invalidated. On failure, the structure and its pointers may be uninitialized.

<a id="id3dshadercacheapplication-getinstallername"></a>

### ID3DShaderCacheApplication::GetInstallerName

#### Declaration

```cpp
HRESULT GetInstallerName( const wchar_t** pInstallerName);
```

#### Behavior

Retrieves the installer's name.

#### Parameters

`pInstallerName`

[out] `pInstallerName` is required. The returned pointer addresses a NUL-terminated wide string valid for the lifetime of the application object.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for a null output pointer or `DXGI_ERROR_NOT_CURRENT` if the application has been explicitly invalidated. On failure, the output may remain unchanged.

<a id="id3dshadercacheapplication-registercomponent"></a>

### ID3DShaderCacheApplication::RegisterComponent

#### Declaration

```cpp
HRESULT RegisterComponent( const wchar_t* pName, const wchar_t* pStateObjectDBPath, UINT NumPSDB, const D3D_SHADER_CACHE_PSDB_PROPERTIES* pPSDBs, REFIID riid, void** ppvComponent);
```

#### Behavior

Registers or updates a named component's SODB path and the PSDB mappings for the supplied adapter families. Mappings for omitted families remain unchanged. Registration through a [read-only catalog view](#catalog-identity) fails.

There is a special component name, [`default`](runtime-cache-discovery.md#default-discovery) (case-sensitive) that should be used when the application is not explicitly expecting to find a component by a different name.

#### Parameters

`pName`

[in] Required. A nonempty, NUL-terminated component name.

`pStateObjectDBPath`

[in] A non-null pointer to a NUL-terminated string containing the SODB path. To register a component without an SODB, pass `D3D_SHADER_CACHE_NO_SODB` (`L""`).

`NumPSDB`

[in] The number of PSDB properties in `pPSDBs`.

[`pPSDBs`](#d3d_shader_cache_psdb_properties)

[in, optional] An array of `NumPSDB` structures with required NUL-terminated family and path strings. With zero entries the method does not dereference the array. The method copies the input strings.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheComponent`. The method skips interface negotiation if the output pointer is null.

`ppvComponent`

[out, optional] Receives the component interface. If `ppvComponent` is null, the method registers the component without returning an object.

#### Return values

Returns `S_OK` on success. A missing or empty name returns `E_INVALIDARG`. An explicitly invalidated application returns `DXGI_ERROR_NOT_CURRENT`. An unsupported requested output interface returns `E_NOINTERFACE`. Permission, allocation and catalog failures can propagate.

Registration can complete before output object creation or interface negotiation fails.

<a id="id3dshadercacheapplication-removecomponent"></a>

### ID3DShaderCacheApplication::RemoveComponent

#### Declaration

```cpp
HRESULT RemoveComponent( ID3DShaderCacheComponent* pComponent);
```

#### Behavior

Removes the component registration and its family-to-PSDB mappings. See [Catalog identity and persistence](#catalog-identity).

Successful removal invalidates the object supplied in `pComponent`. The caller retains responsibility for releasing its reference and should treat cached component indices as invalid.

#### Parameters

`pComponent`

[in] Required. The component must belong to this application.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` for a null component. Permission, allocation and catalog errors can also occur. The method can invalidate the component before deletion from the catalog fails.

<a id="id3dshadercacheapplication-getcomponentcount"></a>

### ID3DShaderCacheApplication::GetComponentCount

#### Declaration

```cpp
UINT GetComponentCount();
```

#### Behavior

Counts registered components of this application.

#### Return values

The component count. Missing component state or a catalog read failure can produce zero.

<a id="id3dshadercacheapplication-getcomponent"></a>

### ID3DShaderCacheApplication::GetComponent

#### Declaration

```cpp
HRESULT GetComponent( UINT index, REFIID riid, void** ppvComponent);
```

#### Behavior

Retrieves a registered component of this application.

#### Parameters

`index`

[in] The zero-based index of an existing component.

`riid`

[in] The requested interface identifier, normally `IID_ID3DShaderCacheComponent`.

`ppvComponent`

[out] Required. Receives the component interface on success.

#### Return values

On success, the method supplies the requested component interface and returns `S_OK`. It returns `E_INVALIDARG` for an index outside the current enumeration or `E_NOINTERFACE` for an unsupported interface. Enumeration, read and open errors propagate, including failures caused by catalog changes between enumeration and opening.

<a id="id3dshadercacheapplication-getprecompiletargetcount"></a>

### ID3DShaderCacheApplication::GetPrecompileTargetCount

#### Declaration

```cpp
UINT GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

Counts this application's [retained target records](#target-discovery) for [`GetPrecompileTargets`](#id3dshadercacheapplication-getprecompiletargets).

#### Parameters

`flags`

[in] Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.

#### Return values

The target count, or zero for nonzero reserved flags or an explicitly invalidated application.

<a id="id3dshadercacheapplication-getprecompiletargets"></a>

### ID3DShaderCacheApplication::GetPrecompileTargets

#### Declaration

```cpp
HRESULT GetPrecompileTargets( UINT ArraySize, D3D_SHADER_CACHE_COMPILER_PROPERTIES* pArray, D3D_SHADER_CACHE_TARGET_FLAGS flags);
```

#### Behavior

Copies the prefix of this application's retained target records that fits `ArraySize`. A short array is not an [installer-style count query](#id3dshadercacheinstaller-getprecompiletargets) and does not report the number omitted. Capacity larger than the count does not define values for the unused tail.

#### Parameters

`ArraySize`

[in] The capacity in structures. [`GetPrecompileTargetCount`](#id3dshadercacheapplication-getprecompiletargetcount) gives the full count. Zero capacity copies no elements.

[`pArray`](#d3d_shader_cache_compiler_properties)

[out, optional] Caller-owned writable storage for the copied elements. `pArray` must be non-null for positive capacity. Family strings are stored inline.

`flags`

[in] Must be `D3D_SHADER_CACHE_TARGET_FLAG_NONE`.

#### Return values

Returns `S_OK` for a valid prefix copy, even when the capacity is zero or too small for all targets. The method returns `E_INVALIDARG` for nonzero reserved flags and `DXGI_ERROR_NOT_CURRENT` for an explicitly invalidated application. Output initialization on failure is unspecified.

<a id="id3dshadercachecomponent"></a>

## ID3DShaderCacheComponent

<a id="id3dshadercachecomponent-getcomponentname"></a>

### ID3DShaderCacheComponent::GetComponentName

#### Declaration

```cpp
HRESULT GetComponentName( const wchar_t** pName);
```

#### Behavior

Retrieves the name of the component.

#### Parameters

`pName`

[out] `pName` is required. On success it receives a borrowed NUL-terminated wide string owned by the component. Keep the component alive. Do not modify or free the string.

#### Return values

The method returns `S_OK` on success or `E_INVALIDARG` for a null output pointer. If the component has been explicitly invalidated, it sets `*pName` to null and returns `DXGI_ERROR_NOT_CURRENT`.

<a id="id3dshadercachecomponent-getstateobjectdatabasepath"></a>

### ID3DShaderCacheComponent::GetStateObjectDatabasePath

#### Declaration

```cpp
HRESULT GetStateObjectDatabasePath( const wchar_t** pPath);
```

#### Behavior

Retrieves the component's registered SODB path without opening or validating the SODB.

#### Parameters

`pPath`

[out] `pPath` is required and receives a borrowed NUL-terminated wide string owned by the component. If the component was [registered without an SODB](#id3dshadercacheapplication-registercomponent), the string is empty.

#### Return values

The method returns `S_OK` on success, `E_INVALIDARG` for a null output pointer or `DXGI_ERROR_NOT_CURRENT` after explicit invalidation. On invalidation, the output pointer may retain its previous value.

<a id="id3dshadercachecomponent-getprecompiledcachepath"></a>

### ID3DShaderCacheComponent::GetPrecompiledCachePath

#### Declaration

```cpp
HRESULT GetPrecompiledCachePath( const wchar_t* pAdapterFamily, const wchar_t** pPath);
```

#### Behavior

Looks up the component object's retained PSDB path by exact, case-sensitive adapter family name comparison. The [persistent catalog](#catalog-identity) compares family keys case-insensitively.

#### Parameters

`pAdapterFamily`

[in] Required. A NUL-terminated adapter family identifier.

`pPath`

[out] Required. On success, receives a borrowed NUL-terminated string owned by the component.

#### Return values

Returns `S_OK` on a matching family. If no retained mapping matches the family, the method returns `DXGI_ERROR_NOT_FOUND`. Null family or output pointers return `E_INVALIDARG`. An explicitly invalidated component returns `DXGI_ERROR_NOT_CURRENT`.

No output reset is guaranteed on failure.

<a id="id3dshadercachecomponent-getprecompiledshaderdatabasecount"></a>

### ID3DShaderCacheComponent::GetPrecompiledShaderDatabaseCount

#### Declaration

```cpp
UINT GetPrecompiledShaderDatabaseCount();
```

#### Behavior

Counts retained nonempty PSDB path mappings by family in this component object.

#### Return values

The number of retained family mappings, or zero for an explicitly invalidated component.

<a id="id3dshadercachecomponent-getprecompiledshaderdatabases"></a>

### ID3DShaderCacheComponent::GetPrecompiledShaderDatabases

#### Declaration

```cpp
HRESULT GetPrecompiledShaderDatabases( UINT ArraySize, D3D_SHADER_CACHE_PSDB_PROPERTIES * pPSDBs);
```

#### Behavior

Returns the component object's retained family/path mappings.

#### Parameters

`ArraySize`

[in] Must equal the result of [`GetPrecompiledShaderDatabaseCount`](#id3dshadercachecomponent-getprecompiledshaderdatabasecount) for this component.

[`pPSDBs`](#d3d_shader_cache_psdb_properties)

[out] Required even when the count is zero. The caller supplies structure storage. Each returned family or path pointer is borrowed from the component and must not be modified, freed or used after the component's lifetime.

#### Return values

The method returns `S_OK` on success. The array size must match the count exactly and the pointer must be non-null even for a zero count. Otherwise, the method returns `E_INVALIDARG`. Explicit invalidation causes `DXGI_ERROR_NOT_CURRENT`. Array contents are unspecified on failure.

<a id="registration-example"></a>

## Example

The example uses an isolated installer catalog because [`ClearAllState`](#id3dshadercacheinstaller-clearallstate) clears all of that installer's registrations in the selected scope. The single placeholder path stands for the PSDB selected for each registered family. Adapters in the same family share a mapping. The example assumes the catalog and target families remain unchanged between registration and readback. It uses store-owned paths, skips PSDB content verification and allows zero targets. It assumes `VERIFY_SUCCEEDED`, a COM smart pointer and standard C++ library types.

The example reads back the named component `PsoLib`. [Automatic discovery](runtime-cache-discovery.md#default-discovery) looks for `default`.

```cpp
    struct BasicClient : public ID3DShaderCacheInstallerClient
    {
        BasicClient(const wchar_t* pName) : m_name(pName) {}

        HRESULT __stdcall GetInstallerName(SIZE_T* pNameLength,wchar_t* pName) override
        {
            if (pNameLength == nullptr)
            {
                return E_INVALIDARG;
            }

            if (pName == nullptr)
            {
                *pNameLength = m_name.length() + 1;
                return S_OK;
            }

            if (*pNameLength < m_name.length() + 1)
            {
                return E_INVALIDARG;
            }

            wcscpy_s(pName, *pNameLength, m_name.c_str());

            return S_OK;
        }

        D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE __stdcall GetInstallerScope(void) override
        {
            return D3D_SHADER_CACHE_APP_REGISTRATION_SCOPE_USER;
        }
        HRESULT __stdcall HandleDriverUpdate(ID3DShaderCacheInstaller* pInstaller) override
        {
            UNREFERENCED_PARAMETER(pInstaller);
            return E_NOTIMPL;
        }

        const std::wstring m_name;
    };

    void RegisterApplications()
    {
        BasicClient Client(L"AGameStore");

        CComPtr<ID3DShaderCacheInstallerFactory> pInstallerFactory;

        VERIFY_SUCCEEDED(D3D12GetInterface(CLSID_D3DShaderCacheInstallerFactory, IID_PPV_ARGS(&pInstallerFactory)));

        CComPtr<ID3DShaderCacheInstaller> pInstaller;
        VERIFY_SUCCEEDED(pInstallerFactory->CreateInstaller(&Client, IID_PPV_ARGS(&pInstaller)));

        VERIFY_SUCCEEDED(pInstaller->ClearAllState());

        const std::wstring appInstallPath = LR"(C:\Program Files\AGame\)";
        const std::wstring appName = L"AGame";
        const std::wstring appExe = L"AGame.exe";
        const std::wstring engineName = L"TaefEngine";
        const std::wstring fullExePath = appInstallPath + appExe;
        const std::wstring sodbName = L"AGame.sodb";
        const std::wstring sodbPath = appInstallPath + sodbName;
        const std::wstring psdbName = L"AGame_target.psdb";
        const std::wstring psdPath = appInstallPath + psdbName;
        const std::wstring componentName = L"PsoLib";

        const UINT64 appVersion = 101101;
        const UINT64 engineVersion = 122122;

        // 'Install' an application
        {
            D3D_SHADER_CACHE_APPLICATION_DESC appDesc = {};
            appDesc.pName = appName.c_str();
            appDesc.pExeFilename = appExe.c_str();
            appDesc.pEngineName = engineName.c_str();
            appDesc.Version.Version = appVersion;
            appDesc.EngineVersion.Version = engineVersion;

            CComPtr<ID3DShaderCacheApplication> pApp;
            VERIFY_SUCCEEDED(pInstaller->RegisterApplication(fullExePath.c_str(), &appDesc, IID_PPV_ARGS(&pApp)));

            UINT numPrecompileTargets = pApp->GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAG_NONE);

            std::vector<D3D_SHADER_CACHE_COMPILER_PROPERTIES> compileParams(numPrecompileTargets);
            VERIFY_SUCCEEDED(pApp->GetPrecompileTargets(numPrecompileTargets, compileParams.data(), D3D_SHADER_CACHE_TARGET_FLAG_NONE));

            std::vector<D3D_SHADER_CACHE_PSDB_PROPERTIES> psdbParams;
            for (auto& target : compileParams)
            {
                // < select the appropriate PSDB for this application and reported target >
                // < download the selected PSDB >

                psdbParams.push_back({ target.szAdapterFamily, psdPath.c_str() });
            }

            CComPtr<ID3DShaderCacheComponent> component;
            VERIFY_SUCCEEDED(pApp->RegisterComponent(componentName.c_str(),
                sodbPath.c_str(),
                UINT(psdbParams.size()),
                psdbParams.data(),
                IID_PPV_ARGS(&component)));
        }

        // Read back info about the app
        {
            UINT numApps = pInstaller->GetApplicationCount();

            CComPtr<ID3DShaderCacheApplication> pApp;
            VERIFY_SUCCEEDED(pInstaller->GetApplication(0, IID_PPV_ARGS(&pApp)));

            // Verify
            {
                D3D_SHADER_CACHE_APPLICATION_DESC info = {};

                VERIFY_SUCCEEDED(pApp->GetDesc(&info));

                UINT numComponents = pApp->GetComponentCount();
                for (UINT i = 0; i < numComponents; i++)
                {
                    CComPtr<ID3DShaderCacheComponent> component;
                    VERIFY_SUCCEEDED(pApp->GetComponent(i, IID_PPV_ARGS(&component)));

                    // Component name
                    const wchar_t* componentNameReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetComponentName(&componentNameReadback));

                    // SODB path
                    const wchar_t* sodbPathReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetStateObjectDatabasePath(&sodbPathReadback));

                    UINT numPrecompileTargets = pApp->GetPrecompileTargetCount(D3D_SHADER_CACHE_TARGET_FLAG_NONE);
                    if (numPrecompileTargets == 0) { continue; }

                    D3D_SHADER_CACHE_COMPILER_PROPERTIES compileParams;

                    VERIFY_SUCCEEDED(pApp->GetPrecompileTargets(1, &compileParams, D3D_SHADER_CACHE_TARGET_FLAG_NONE));

                    const wchar_t* psdPathReadback = nullptr;
                    VERIFY_SUCCEEDED(component->GetPrecompiledCachePath(compileParams.szAdapterFamily, &psdPathReadback));

                    UINT numPSDBs = component->GetPrecompiledShaderDatabaseCount();
                    std::vector<D3D_SHADER_CACHE_PSDB_PROPERTIES> psdbs(numPSDBs ? numPSDBs : 1u);
                    VERIFY_SUCCEEDED(component->GetPrecompiledShaderDatabases(numPSDBs, psdbs.data()));
                }
            }
        }
    }

```
