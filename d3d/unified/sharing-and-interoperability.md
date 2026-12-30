# Sharing and interoperability

Devices and processes can share resource or heap storage, fences and protected resource sessions. A shared NT handle identifies the kernel object. Opening the handle gives the caller an interface on the opening device.

Sharing storage does not permit an application to pass one device's resource object or descriptors directly to another device, including an [independent device](devices-and-capabilities.md#independent-devices) that uses the same adapter.

<a id="shared-backing"></a>

## Shared backing and resource descriptions

Shared heaps enable two things: sharing data in a heap across one or more processes, and precluding a non-deterministic choice of undefined texture layout for resources placed within the heap.

Both heaps and committed resources can be shared. Sharing a committed resource actually shares the implicit heap along with the committed resource description, such that a compatible resource description can be mapped to the heap from another device.

When thinking of shared resources, two limiting factors impact support:

- D3D12 sharing does not share page tables between multiple processes.
- The runtime and driver private data must be known at kernel resource creation time.

Processes sharing resources, synchronization objects or protected resource sessions can use different runtime versions. The runtime versions the private data it exchanges between processes, maintains backward compatibility with all supported runtime releases and checks for incompatible data.

The same storage can have different GPU virtual addresses on different devices or in different processes. Use the opening device's resource object and, where applicable, its GPU virtual address.

A raw shared heap carries storage, not an application's placed resource arrangement. When sharing placed resources, each participating device creates its own placed resources on the opened heap. The application must communicate heap offsets and compatible resource descriptions separately. See [legacy aliasing](synchronization.md#legacy-aliasing), [enhanced aliasing](synchronization.md#enhanced-aliasing), and [shared tiles and compatible data inheritance](resources.md#tiled-data-compatibility).

<a id="shared-objects"></a>

| Object | Creation requirement | What is shared or opened |
|---|---|---|
| [`ID3D12Heap`](resources.md#heap-description) | `D3D12_HEAP_FLAG_SHARED` | Heap backing. |
| Committed [`ID3D12Resource`](resources.md#resource-storage) | Its implicit heap has `D3D12_HEAP_FLAG_SHARED` | Implicit heap and committed resource description. Open as a resource, not as a raw heap. |
| [`ID3D12Fence`](execution.md#fence-operations) | `D3D12_FENCE_FLAG_SHARED` | The fence, with its existing value and creation properties. |
| [`ID3D12ProtectedResourceSession`](resources.md#protected-resource-sessions) | Protected resource sessions are always shared. They require no heap or fence flags. | The protected resource session on a compatible device, not an ordinary shared fence export of its status timeline. |

For a placed resource, share the heap rather than the resource. For reserved resources, each device or process creates its own resource and maps its tiles to the shared heap, subject to [tiled resource compatibility](resources.md#tiled-data-compatibility). `CreateSharedHandle` cannot export a placed or reserved resource. Reserved resources cannot be shared across adapters.

<a id="adapter-domains"></a>

## Same adapter, linked nodes, and different adapters

When two devices represent the same adapter, one device can open a shared handle to a heap or committed resource created by the other. If the devices represent different adapters, sharing that storage requires the [cross-adapter heap and resource flags](#cross-adapter-heaps), compatible layouts and shared cross-adapter fences.

A single device can expose several linked physical adapters as *nodes*. [`GetNodeCount`](devices-and-capabilities.md#id3d12device-getnodecount) reports how many. Within that device, the heap's [node masks](resources.md#heap-properties) select the node on which the heap is created and the nodes that can access it. Making the heap visible to another node requires no shared handle.

For a heap, [ID3D12Heap::GetDesc](resources.md#heap-get-desc) supplies the node masks in `D3D12_HEAP_DESC::Properties`. For a committed or placed resource, [ID3D12Resource::GetHeapProperties](resources.md#resource-get-heap-properties) supplies them in `D3D12_HEAP_PROPERTIES`. These masks are also available for [opened objects](#id3d12device-opensharedhandle).

`D3D12_CROSS_NODE_SHARING_TIER` applies to linked nodes of one adapter. [D3D12_FEATURE_DATA_D3D12_OPTIONS::CrossNodeSharingTier](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) and [D3D12_FEATURE_DATA_CROSS_NODE::SharingTier](devices-and-capabilities.md#d3d12_feature_data_cross_node) report the tier. For shader atomics across nodes, see [D3D12_FEATURE_DATA_CROSS_NODE::AtomicShaderInstructions](devices-and-capabilities.md#d3d12_feature_data_cross_node) and [D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS](resources.md#heap-flags).

<a id="cross-node-sharing-tier"></a>

### D3D12_CROSS_NODE_SHARING_TIER

```cpp
typedef enum D3D12_CROSS_NODE_SHARING_TIER {
  D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED = 0,
  D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED = 1,
  D3D12_CROSS_NODE_SHARING_TIER_1 = 2,
  D3D12_CROSS_NODE_SHARING_TIER_2 = 3,
  D3D12_CROSS_NODE_SHARING_TIER_3 = 4
} D3D12_CROSS_NODE_SHARING_TIER;
```

| Tier | Linked node support |
|---|---|
| `D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED` | If an adapter has only 1 node, then cross-node sharing doesn't apply, so the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure is set to `D3D12_CROSS_NODE_SHARING_TIER_NOT_SUPPORTED`. |
| `D3D12_CROSS_NODE_SHARING_TIER_1` | Tier 1. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_1` only support the following cross-node copy operations:<br>- [ID3D12GraphicsCommandList::CopyBufferRegion](resource-operations.md#copybufferregion)<br>- [ID3D12GraphicsCommandList::CopyTextureRegion](resource-operations.md#copytextureregion)<br>- [ID3D12GraphicsCommandList::CopyResource](resource-operations.md#copyresource)<br><br>Additionally, the cross-node resource must be the destination of the copy operation. |
| `D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED` | Tier 1 Emulated. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_1_EMULATED` have Tier 1 support. However, drivers stage these copy operations through a driver-internal system memory allocation. This will cause these copy operations to consume time on the destination GPU as well as the source. |
| `D3D12_CROSS_NODE_SHARING_TIER_2` | Tier 2. Devices that set the **CrossNodeSharingTier** member of the [D3D12_FEATURE_DATA_D3D12_OPTIONS](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) structure to `D3D12_CROSS_NODE_SHARING_TIER_2` support all operations across nodes, except for the following:<br>- Render target views.<br>- Depth stencil views.<br>- UAV atomic operations. Similar to CPU/GPU interop, shaders may perform UAV atomic operations; however, no atomicity across linked nodes is guaranteed. |
| `D3D12_CROSS_NODE_SHARING_TIER_3` | Indicates support for [**`D3D12_HEAP_FLAG_ALLOW_SHADER_ATOMICS`**](resources.md#heap-flags) on heaps that are visible to multiple nodes. |

<a id="shared-heaps"></a>

## Sharing heaps across processes

Shared heaps are specified with the `D3D12_HEAP_FLAG_SHARED` member of the [**`D3D12_HEAP_FLAGS`**](resources.md#heap-flags) enum.

Creating shared heaps with `D3D12_HEAP_FLAG_SHARED` is not supported on CPU-accessible heaps: `D3D12_HEAP_TYPE_UPLOAD`, `D3D12_HEAP_TYPE_READBACK`, and `D3D12_HEAP_TYPE_CUSTOM` without `D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE`.

The CPU-accessible [GPU upload heap](resources.md#gpu-upload) likewise does not support creation with shared heap flags.

These CPU access restrictions apply when creating a shared heap. Applications can still open [compatible existing or imported CPU-accessible backing](resources.md#existing-memory-heaps).

Precluding a non-deterministic choice of undefined texture layout can significantly impair deferred rendering scenarios on some GPUs, so it is not the default behavior for placed and committed resources. Deferred rendering is impaired on some GPU architectures because deterministic texture layouts decrease the effective memory bandwidth achieved when rendering simultaneously to multiple render target textures of the same format and size. GPU architectures are evolving away from leveraging non-deterministic texture layouts in order to support standardized swizzle patterns and standardized layouts efficiently for deferred rendering.

Shared heaps come with other minor costs as well:

- Shared heap data can't be recycled as flexibly as in-process heaps due to information disclosure concerns, so physical memory is zero'ed more often.
- There is a minor additional CPU overhead and increased system memory usage during creation and destruction of shared heaps.

<a id="cross-adapter-heaps"></a>

## Sharing heaps across adapters

Sharing heaps across adapters is specified with the `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` member of the [**`D3D12_HEAP_FLAGS`**](resources.md#heap-flags) enum.

Cross-adapter shared heaps enable multiple adapters to share data without the CPU marshaling the data between them. While varying adapter capabilities determine how efficiently adapters can pass data between them, merely enabling GPU copies increases the effective bandwidth achieved.

Cross-adapter sharing works with heaps created by calling [**ID3D12Device::CreateHeap**](resources.md#create-heap). Your application can then create resources via [**CreatePlacedResource**](resources.md#create-placed-resource). It is also allowed by resources/heaps created by [**CreateCommittedResource**](resources.md#create-committed-resource) but only for [row-major `D3D12_RESOURCE_DIMENSION_TEXTURE2D` resources](resources.md#shared-cross-adapter-creation) (refer to [**`D3D12_RESOURCE_DIMENSION`**](resources.md#resource-dimensions)). Cross-adapter sharing does not work with [**CreateReservedResource**](resources.md#create-reserved-resource).

Cross-adapter shared resources are only supported in system memory. There is no mechanism to share cross-adapter resources across Direct3D API versions.

Your application should confine the usage of cross-adapter heaps to only those scenarios which require the functionality they provide. Cross-adapter heaps are located in `D3D12_MEMORY_POOL_L0`, which is not always what [GetCustomHeapProperties](resources.md#get-custom-heap-properties) suggests. That memory pool is not efficient for discrete or NUMA adapter architectures. And the most efficient texture layouts are not always available.

When creating a cross-adapter heap, including the implicit heap of a committed resource, the following restrictions apply. For imported backing, see [existing memory heaps](resources.md#existing-memory-heaps).

- The heap flags related to heap tiers must be `D3D12_HEAP_FLAG_ALLOW_ALL_BUFFERS_AND_TEXTURES`.
- `D3D12_HEAP_FLAG_SHARED` must also be set.
- Either `D3D12_HEAP_TYPE_DEFAULT` must be set or `D3D12_HEAP_TYPE_CUSTOM` with `D3D12_MEMORY_POOL_L0` and `D3D12_CPU_PAGE_PROPERTY_NOT_AVAILABLE` must be set.
- A protected session can't be passed into the creation of the heap when `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER` is specified.

`D3D12_RESOURCE_FLAG_ALLOW_CROSS_ADAPTER` is required if and only if the heap has `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`. The resource flag also enables the simultaneous access behavior defined in [resource flags](resources.md#resource-flags) and [simultaneous access](synchronization.md#simultaneous-access).

Cross-adapter placed resources can use `D3D12_TEXTURE_LAYOUT_ROW_MAJOR` or `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE`. Cross-adapter textures in these layouts require one mip level and do not use YUV or planar formats. See [texture layout restrictions](resources.md#texture-layout). The standard swizzle exception for cross-adapter shared heaps does not make a copy-only layout usable as a render target, depth-stencil, or UAV layout.

If [`CrossAdapterRowMajorTextureSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options) is `FALSE`, the device supports only copies to and from cross-adapter row-major textures. If it is `TRUE`, the device also supports shader resource views, unordered access views, and render target views of these textures.

<a id="cross-adapter-guid-layouts"></a>

Cross-adapter sharing with [`D3D12_TEXTURE_LAYOUT_GUID`](resources.md#texture-layout-guid) requires placed resources. Both adapters must support the chosen GUID and agree on its storage layout. Use [CreatePlacedResource3](resources.md#create-placed-resource3) on each adapter. The texture must have one mip level. Supported YUV and planar formats are allowed. [CreateCommittedResource4](resources.md#create-committed-resource4) returns `E_INVALIDARG` for a GUID layout with `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.

<a id="nt-handles"></a>

## NT handles, names, security, and lifetime

To share an object between devices, call [`CreateSharedHandle`](#id3d12device-createsharedhandle) on the device that owns the [shared object](#shared-objects) to obtain an NT handle. On the other device, pass the handle to [`OpenSharedHandle`](#id3d12device-opensharedhandle) to obtain a COM interface for the same object. For a shared heap or resource, both devices access the same storage.

The application must close each returned NT handle with [CloseHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-closehandle) and release each COM reference separately. An open handle can keep the storage alive after the exporting interface is released. The application must keep referenced objects and storage valid until GPU use completes. See [execution lifetime](execution.md#lifetime).

An NT handle value is local to a process. To obtain a handle in another process, use [DuplicateHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-duplicatehandle) or inherit the handle where permitted. If the application supplied a name to `CreateSharedHandle`, the other process can also call [`OpenSharedHandleByName`](#id3d12device-opensharedhandlebyname) with the required access.

When a process opens a shared object by name, Windows checks the requested access against the object's security descriptor. To pass the handle to a child process by inheritance, set `bInheritHandle` to `TRUE` in the [`SECURITY_ATTRIBUTES`](https://learn.microsoft.com/en-us/windows/win32/api/wtypesbase/ns-wtypesbase-security_attributes) passed to `CreateSharedHandle` and enable [handle inheritance](https://learn.microsoft.com/en-us/windows/win32/procthread/inheritance) when creating the child process.

The application must keep any name and security descriptor it supplies to `CreateSharedHandle` valid until the method returns. `CreateSharedHandle` fails if another NT object already has that name in the selected namespace, even if the object is of a different type.

Windows provides a [global namespace and a separate namespace for each session](https://learn.microsoft.com/en-us/windows/win32/termserv/kernel-object-namespaces). By default, processes in a client session use that session's namespace and services use the global namespace. To share an object by name across sessions, use the `Global\` prefix when creating and opening the handle. The `Local\` prefix explicitly selects the caller's session namespace. Both prefixes are case-sensitive.

<a id="id3d12device-createsharedhandle"></a>

## ID3D12Device::CreateSharedHandle

### Declaration

```cpp
HRESULT CreateSharedHandle(
    ID3D12DeviceChild* pObject,
    const SECURITY_ATTRIBUTES* pAttributes,
    DWORD Access,
    LPCWSTR Name,
    HANDLE* pHandle);
```

### Behavior

Creates an NT handle for an existing [shared object](#shared-objects).

### Parameters

[`pObject`](devices-and-capabilities.md#common-object-interfaces)

[in] A valid object that meets the [sharing requirements for its kind](#shared-objects).

[`pAttributes`](https://learn.microsoft.com/en-us/windows/win32/api/wtypesbase/ns-wtypesbase-security_attributes)

[in, optional] Pointer to a structure with an optional security descriptor and a Boolean specifying whether child processes can inherit the handle. If `pAttributes` is null, the handle is not inheritable and the object receives a default security descriptor.

The optional `lpSecurityDescriptor` member of the structure specifies a [SECURITY_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/desktop/api/winnt/ns-winnt-security_descriptor) for the object. If this member is null, the runtime assigns a default security descriptor. The ACLs in the default security descriptor come from the primary or impersonation token of the creator. For more info, see [Synchronization Object Security and Access Rights](https://learn.microsoft.com/en-us/windows/desktop/Sync/synchronization-object-security-and-access-rights).

`Access`

[in] Currently the only value this parameter accepts is `GENERIC_ALL`.

`Name`

[in, optional] A **NULL**-terminated **UNICODE** string that contains the name to associate with the shared object. The name is limited to `MAX_PATH` characters. Name comparison is case-sensitive. A null `Name` requests an unnamed handle.

The case-sensitive prefixes `Global\` and `Local\` select the [global and session namespaces](#nt-handles), respectively. The rest of the name cannot contain a backslash (`\`).

The object can be created in a private namespace. For more information, see [Object Namespaces](https://learn.microsoft.com/en-us/windows/desktop/Sync/object-namespaces).

`pHandle`

[out] Required pointer to writable storage that receives the NT handle.

### Return values

Returns `S_OK` if successful; otherwise, returns one of the following values:

- `E_INVALIDARG` for null required object/output pointers, unsupported object kinds, missing shared creation flags, or an unsupported access value. Other invalid calls can fail with [DXGI_ERROR_INVALID_CALL](devices-and-capabilities.md#api-result-codes).
- [DXGI_ERROR_NAME_ALREADY_EXISTS](devices-and-capabilities.md#api-result-codes) if the supplied name of the resource to share is already associated with another resource.
- `E_ACCESSDENIED` if the object is being created in a protected namespace.
- `E_OUTOFMEMORY` if sufficient memory is not available to create the handle.
- Possibly other error codes that are described in the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes) topic.

<a id="id3d12device-opensharedhandlebyname"></a>

## ID3D12Device::OpenSharedHandleByName

### Declaration

```cpp
HRESULT OpenSharedHandleByName(
    LPCWSTR Name,
    DWORD Access,
    HANDLE* pNTHandle);
```

### Behavior

`OpenSharedHandleByName` opens the shared object identified by `Name` and writes an NT handle to `*pNTHandle`. Pass this handle to [`OpenSharedHandle`](#id3d12device-opensharedhandle) to obtain a COM interface for the object. The handle is not inheritable. To create an inheritable copy, call [`DuplicateHandle`](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-duplicatehandle) with `bInheritHandle` set to `TRUE`.

### Parameters

`Name`

[in] The null-terminated Unicode name of an existing shared object, using the [case-sensitive naming rules of CreateSharedHandle](#id3d12device-createsharedhandle).

`Access`

[in] Must be `GENERIC_ALL`. The caller must have the required access.

`pNTHandle`

[out] Required pointer to writable `HANDLE` storage. A null pointer is not a validation-only request.

### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

A successful call returns `S_OK`. A missing name, access denial, or invalid access request fails rather than creating a new object. On failure the Windows implementation sets `*pNTHandle` to null.

<a id="id3d12device-opensharedhandle"></a>

## ID3D12Device::OpenSharedHandle

### Declaration

```cpp
HRESULT OpenSharedHandle(
    HANDLE NTHandle,
    REFIID riid,
    void** ppvObj);
```

### Behavior

The runtime opens the shared object on this device and writes the requested interface pointer to `*ppvObj` unless the caller requests validation only.

For linked node resources and heaps, node masks are inherited from the shared objects, with the runtime translating driver node remappings as needed.

### Parameters

`NTHandle`

[in] A compatible [NT handle](#nt-handles) valid in the caller’s process. This can include a resource or fence handle exported by a compatible D3D11 sharing path. The caller retains ownership of the handle.

`riid`

[in] The IID of the [interface](#shared-objects) supported by the object represented by `NTHandle`.

`ppvObj`

[out, optional] Pointer to writable storage for the requested interface pointer, or null for validation only.

### Return values

This method returns one of the [D3D12 Return Codes](devices-and-capabilities.md#api-result-codes).

The method returns `E_NOINTERFACE` if the shared object is valid but does not support `riid`. Other failures include an invalid or inaccessible shared handle and an incompatible opening device or description.

<a id="sharing-synchronization"></a>

## Synchronizing access to shared resources

When command queues on different devices access the same storage, the application must order conflicting accesses just as it would for queues on one device. Opening a shared handle does not wait for work on the other device to finish.

To synchronize the queues with a shared fence, create the fence with [`D3D12_FENCE_FLAG_SHARED`](execution.md#fence-observation-requirements) and open it on the other device. If the devices represent different adapters, also specify `D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER` when creating the fence.

For example, suppose one device writes a shared buffer and another reads it. Queue a [signal](execution.md#queue-signal) on the writing device after the commands that write the buffer. On the reading device, queue a [wait](execution.md#queue-waits) for that fence value before the commands that read the buffer. Before overwriting the buffer, the writer must wait for the reader to finish. The reader can signal a second shared fence for this purpose.

For cross-adapter sharing, all of the usual cross-queue resource sharing rules still apply. Your application must issue the appropriate barriers to ensure proper synchronization and coherence between the two adapters. Your application should use cross-adapter fences to coordinate the scheduling of command lists submitted to multiple adapters.

<a id="cross-api-compatibility"></a>
<a id="sharing-between-d3d-api-versions"></a>

## Sharing between Direct3D API versions

D3D12 can open any resource that D3D11 shares through an NT handle on the same adapter. Pass the handle to [`ID3D12Device::OpenSharedHandle`](#id3d12device-opensharedhandle).

Of the resources and heaps that D3D12 can share, only committed resources and certain heaps can be shared with earlier runtimes. For D3D11 to open a shared committed resource, the D3D12 description must match the result of converting a [resource description that D3D11 supports for sharing](#d3d11-description-baseline). Alternatively, the creator can supply the [D3D11 creation flags](#d3d11-resource-flags) explicitly through [`ID3D12CompatibilityDevice::CreateSharedResource`](#id3d12compatibilitydevice-createsharedresource).

D3D11 can open default shared heaps and their custom heap equivalents as shared tile pools. This requires `L1` heaps on discrete adapters or `L0` heaps on UMA adapters, in both cases without CPU access. Heaps that do not match these D3D11-compatible default heap properties can only be opened by D3D12.

The [D3D12_FEATURE_DATA_D3D12_OPTIONS4](devices-and-capabilities.md#d3d12_feature_data_d3d12_options4) payload reports the cross-API sharing tier as a `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER` value. Each tier includes the formats of the lower tiers. The separate [D3D12_FEATURE_DATA_DISPLAYABLE](devices-and-capabilities.md#d3d12_feature_data_displayable) query uses the same enum for a different capability.

The resource data formats mentioned are members of the [DXGI_FORMAT enumeration](formats.md#dxgi-format).

```cpp
typedef enum D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER {
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_0 = 0,
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_1,
  D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_2
} D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER;
```

<a id="sharing-formats"></a>

> **Pending confirmation:** The Tier 1 format families and the format added at Tier 2 remain unresolved. The D3D12 table lists `NV12` at Tier 2, while the corresponding D3D11 Tier 3 reference lists `DXGI_FORMAT_R11G11B10_FLOAT`. The resource must also meet the consuming API's format, dimension and creation requirements.

| Tier | Related D3D11 tier | Formats added at this tier |
|---|---|---|
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_0` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_1](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_R8G8B8A8_UNORM`<br>• `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`<br>• `DXGI_FORMAT_B8G8R8A8_UNORM`<br>• `DXGI_FORMAT_B8G8R8A8_UNORM_SRGB`<br>• `DXGI_FORMAT_B8G8R8X8_UNORM`<br>• `DXGI_FORMAT_B8G8R8X8_UNORM_SRGB`<br>• `DXGI_FORMAT_R10G10B10A2_UNORM`<br>• `DXGI_FORMAT_R16G16B16A16_FLOAT` |
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_1` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_2](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_R16G16B16A16_TYPELESS`<br>• `DXGI_FORMAT_R10G10B10A2_TYPELESS`<br>• `DXGI_FORMAT_R8G8B8A8_TYPELESS`<br>• `DXGI_FORMAT_B8G8R8X8_TYPELESS`<br>• `DXGI_FORMAT_R16G16_TYPELESS`<br>• `DXGI_FORMAT_R8G8_TYPELESS`<br>• `DXGI_FORMAT_R32_TYPELESS`<br>• `DXGI_FORMAT_R16_TYPELESS`<br>• `DXGI_FORMAT_R8_TYPELESS`<br>This level of support is built into WDDM 2.4. Also see [Extended support for shared Texture2D resources](https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-1-features#extended-support-for-shared-texture2d-resources). |
| `D3D12_SHARED_RESOURCE_COMPATIBILITY_TIER_2` | [D3D11_SHARED_RESOURCE_TIER::D3D11_SHARED_RESOURCE_TIER_3](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_shared_resource_tier) | • `DXGI_FORMAT_NV12` (also see [Extended NV12 texture support](https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-4-features#extended-nv12-texture-support)) |

Use the table to compare D3D11 and D3D12 tiers rather than matching their numeric values. D3D11 imposes additional format requirements for NT handles.

For NT handle interoperation, D3D11 opens a shared resource through [ID3D11Device1::OpenSharedResource1](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nf-d3d11_1-id3d11device1-opensharedresource1) and a shared fence through [ID3D11Device5::OpenSharedFence](https://learn.microsoft.com/en-us/windows/win32/api/d3d11_4/nf-d3d11_4-id3d11device5-opensharedfence).

For formats that support cross-API sharing, a heap or resource created with the [standard hardware protection type](resources.md#protected-resource-sessions) in D3D12 maps to `D3D11_RESOURCE_MISC_HW_PROTECTED` in D3D11. Conversely, a D3D11 resource shared with this flag uses the standard hardware-protected session in D3D12. Starting with WDDM 2.4, hardware protection is required in both APIs even when no DRM system has been initialized.

<a id="d3d11-description-baseline"></a>

### D3D11 description baseline

D3D11.1 guarantees sharing for single-sample `Texture2D` resources in the eight formats listed for [tier 0](#sharing-formats). For this guarantee, the resources must be created with one mip level, an array size of 1, bind flags of [**`D3D11_BIND_SHADER_RESOURCE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_bind_flag) and [**`D3D11_BIND_RENDER_TARGET`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_bind_flag) combined, usage default ([**`D3D11_USAGE_DEFAULT`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_usage)), and only these [**`D3D11_RESOURCE_MISC_FLAG`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag) values:

- [**`D3D11_RESOURCE_MISC_SHARED`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_SHARED_NTHANDLE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)
- [**`D3D11_RESOURCE_MISC_GDI_COMPATIBLE`**](https://learn.microsoft.com/en-us/windows/desktop/api/D3D11/ne-d3d11-d3d11_resource_misc_flag)

For this guarantee, specify `D3D11_RESOURCE_MISC_SHARED`, `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX`, or `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` together with `D3D11_RESOURCE_MISC_SHARED_NTHANDLE`.

The [qualified cross-API tier table](#cross-api-compatibility) specifies the formats covered by this guarantee. Other resource descriptions can be supported when the sharing tier and the consuming API both allow them.

<a id="compatibility-creation"></a>

## Compatibility creation and stored properties

API implementations layered on D3D12 use [CreateSharedResource](#id3d12compatibilitydevice-createsharedresource) and [CreateSharedHeap](#id3d12compatibilitydevice-createsharedheap) to record sharing properties at creation. [ReflectSharedProperties](#id3d12compatibilitydevice-reflectsharedproperties) copies a selected property into caller-provided storage.

`ID3D12CompatibilityDevice` is an `IUnknown`-derived interface obtained from a D3D12 device using `QueryInterface`.

Compatibility creation cannot add a keyed mutex, change NT versus non-NT sharing, or add D3D11 creation flags to an already-created resource. The compatibility flags must agree with the resource's actual capabilities.

<a id="compatibility-flags"></a>

### D3D12_COMPATIBILITY_SHARED_FLAGS

```cpp
typedef enum D3D12_COMPATIBILITY_SHARED_FLAGS
{
    D3D12_COMPATIBILITY_SHARED_FLAG_NONE          = 0,
    D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE = 0x1,
    D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX = 0x2,
    D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12 = 0x4,

} D3D12_COMPATIBILITY_SHARED_FLAGS;
```

| Flag | Meaning |
|---|---|
| `D3D12_COMPATIBILITY_SHARED_FLAG_NONE` | Default NT handle sharing mode; no keyed mutex or 9-on-12 allocation attribution is requested. |
| `D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE` | Requests legacy non-NT shared handle compatibility rather than NT handle export. |
| `D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX` | Requests keyed mutex compatibility metadata and backing synchronization objects. This flag does not itself acquire or release the mutex. |
| `D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12` | Identifies allocation compatibility for a resource created by 9-on-12. |

<a id="non-nt-lifetime"></a>

An application must not set undeclared flag bits. The application must not call `CloseHandle` or `DuplicateHandle` on a reflected non-NT handle. Its validity is tied to the backing's lifetime. The creator must keep the shared resource alive until intended consumers have opened it.

<a id="d3d11-resource-flags"></a>

### D3D11_RESOURCE_FLAGS metadata

```cpp
typedef struct D3D11_RESOURCE_FLAGS {
  UINT BindFlags;
  UINT MiscFlags;
  UINT CPUAccessFlags;
  UINT StructureByteStride;
} D3D11_RESOURCE_FLAGS;
```

| Field | Stored meaning | Compatibility constraint |
|---|---|---|
| `BindFlags` | A `D3D11_BIND_FLAG` mask. | Requested binds must be supported by the D3D12 resource, not merely by the D3D11 enum. Buffers can carry vertex, index, constant buffer, and stream output attribution. Shader resource binding requires that `D3D12_RESOURCE_FLAG_DENY_SHADER_RESOURCE` is clear; render target, depth-stencil, and UAV binds require `D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET`, `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, and `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`, respectively. Decoder and video encoder attribution is permitted for a shared `Texture2D` with `D3D12_HEAP_FLAG_ALLOW_DISPLAY`. Otherwise it requires that `ALLOW_DISPLAY` is absent and the format is shareable across Direct3D API versions. |
| `MiscFlags` | A `D3D11_RESOURCE_MISC_FLAG` mask retained with the resource. | Shared and keyed mutex/NT handle declarations must agree with `CompatibilityFlags`. See [CreateSharedResource](#id3d12compatibilitydevice-createsharedresource). |
| `CPUAccessFlags` | A `D3D11_CPU_ACCESS_FLAG` mask. | The requested access must be supported by the D3D12 heap. Ordinary shared creation uses CPU-inaccessible heaps, so it cannot gain CPU access through this metadata. |
| `StructureByteStride` | Size in bytes of each element when the buffer is a D3D11 structured buffer. | — |

The [D3D11 bind flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_bind_flag), [miscellaneous flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_resource_misc_flag), and [CPU access flags](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_cpu_access_flag) retain their D3D11 meanings. The flag inference and `Map` behavior of [CreateWrappedResource](https://learn.microsoft.com/en-us/windows/win32/api/d3d11on12/nf-d3d11on12-id3d11on12device-createwrappedresource) do not apply to `CreateSharedResource`.

<a id="id3d12compatibilitydevice-createsharedresource"></a>

## ID3D12CompatibilityDevice::CreateSharedResource

### Declaration

```cpp
HRESULT CreateSharedResource(
    const D3D12_HEAP_PROPERTIES* pHeapProperties,
    D3D12_HEAP_FLAGS HeapFlags,
    const D3D12_RESOURCE_DESC* pDesc,
    D3D12_RESOURCE_STATES InitialResourceState,
    const D3D12_CLEAR_VALUE* pOptimizedClearValue,
    const D3D11_RESOURCE_FLAGS* pFlags11,
    D3D12_COMPATIBILITY_SHARED_FLAGS CompatibilityFlags,
    ID3D12LifetimeTracker* pLifetimeTracker,
    ID3D12SwapChainAssistant* pOwningSwapchain,
    REFIID riid,
    void** ppResource);
```

### Behavior

Creates a committed resource and its implicit heap, with compatibility sharing properties and optional D3D11 creation metadata. Resource creation follows the full [committed resource creation contract](resources.md#create-committed-resource), [common creation validation](resources.md#creation-contracts), [optimized clear value requirements](resources.md#optimized-clear-value), and [initial resource state rules](synchronization.md#legacy-initial-state).

### Parameters

[`pHeapProperties`](resources.md#heap-properties)

[in] Required heap properties for the implicit heap. The [shared heap](#shared-heaps) must not be CPU-accessible.

[`HeapFlags`](resources.md#heap-flags)

[in] Flags for the implicit heap.

`HeapFlags` must contain `D3D12_HEAP_FLAG_SHARED`. If it contains `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`, `CompatibilityFlags` must be `D3D12_COMPATIBILITY_SHARED_FLAG_NONE`. The [cross-adapter heap restrictions](#cross-adapter-heaps) and [committed resource restrictions](resources.md#shared-cross-adapter-creation) also apply.

[`pDesc`](resources.md#resource-description)

[in] Required pointer to the resource description.

[`InitialResourceState`](synchronization.md#legacy-states)

[in] The resource's initial state.

[`pOptimizedClearValue`](resources.md#optimized-clear-value)

[in, optional] Pointer to the optimized clear value.

[`pFlags11`](#d3d11-resource-flags)

[in, optional] D3D11 creation metadata. The caller owns this input storage. The resource retains the metadata value, not the caller’s pointer.

When `pFlags11` is non-null:

- `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` must be present if and only if `D3D12_COMPATIBILITY_SHARED_FLAG_KEYED_MUTEX` is present.
- `D3D11_RESOURCE_MISC_SHARED_NTHANDLE` must be present if and only if `D3D12_COMPATIBILITY_SHARED_FLAG_NON_NT_HANDLE` is absent.
- At least one of `D3D11_RESOURCE_MISC_SHARED` and `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` must be present.
- Requested bind flags and CPU access flags must be supported by the D3D12 resource and heap, as defined by [the metadata fields](#d3d11-resource-flags).
- A non-buffer resource must have a D3D11-shareable format for the applicable D3D11 feature/capability set, unless `D3D12_COMPATIBILITY_SHARED_FLAG_9_ON_12` is set. That compatibility flag changes the applicable D3D11-format validation, not the D3D12 resource creation rules or the consuming API's actual format support.

The metadata is retained with the shared resource for [ReflectSharedProperties](#id3d12compatibilitydevice-reflectsharedproperties). Passing a null `pFlags11` does not guarantee that D3D11 creation flags can later be reflected.

[`CompatibilityFlags`](#compatibility-flags)

[in] Compatibility sharing properties to retain with the resource.

[`pLifetimeTracker`](devices-and-capabilities.md#api-id3d12device5-createlifetimetracker)

[in, optional] A lifetime tracker to associate with the resource.

The runtime notifies the owner through [`ID3D12LifetimeOwner::LifetimeStateUpdated`](devices-and-capabilities.md#api-id3d12lifetimeowner-lifetimestateupdated) when the tracker’s aggregate state changes. This notification does not indicate GPU completion. See [`DestroyOwnedObject`](devices-and-capabilities.md#api-id3d12lifetimetracker-destroyownedobject) for destruction of a tracked resource.

<a id="external-api-boundaries"></a>

[`pOwningSwapchain`](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nn-d3d12-id3d12swapchainassistant)

[in, optional] The assistant for the resource’s owning swap chain.

The association allows the runtime to track writes to the resource for presentation and scan-out synchronization.

`riid`

[in] The requested resource interface IID.

`ppResource`

[out, optional] Pointer to writable storage for the requested resource interface. On successful creation, the application owns the returned COM reference. A null pointer requests validation only.

### Return values

The method returns `S_OK` on creation or `S_FALSE` on successful validation with `ppResource` set to null. Invalid sharing or compatibility flags, inconsistent D3D11 metadata and incompatible descriptions can cause `E_INVALIDARG`. Validation, interface and allocation errors propagate.

If validation fails and `ppResource` is non-null, the method sets `*ppResource` to null.

<a id="id3d12compatibilitydevice-createsharedheap"></a>

## ID3D12CompatibilityDevice::CreateSharedHeap

### Declaration

```cpp
HRESULT CreateSharedHeap(
    const D3D12_HEAP_DESC* pHeapDesc,
    D3D12_COMPATIBILITY_SHARED_FLAGS CompatibilityFlags,
    REFIID riid,
    void** ppHeap);
```

### Behavior

Creates a shared heap with compatibility sharing properties under the [CreateHeap contract](resources.md#create-heap).

### Parameters

[`pHeapDesc`](resources.md#heap-description)

[in] Required pointer to the heap description.

`pHeapDesc->Flags` must contain `D3D12_HEAP_FLAG_SHARED` and must not contain `D3D12_HEAP_FLAG_SHARED_CROSS_ADAPTER`.

[`CompatibilityFlags`](#compatibility-flags)

[in] Compatibility sharing properties to retain with the heap.

`riid`

[in] IID of the requested heap interface.

`ppHeap`

[out, optional] Pointer to writable storage for the returned heap interface. The application owns the returned COM reference. A null pointer requests validation only.

### Return values

The method returns `S_OK` on creation or `S_FALSE` on successful validation with `ppHeap` set to null. It returns `E_INVALIDARG` if `SHARED` is absent, `SHARED_CROSS_ADAPTER` is set, the compatibility flags contain unknown bits or the heap description is invalid. Interface and allocation errors propagate.

If validation fails and `ppHeap` is non-null, the method sets `*ppHeap` to null.

<a id="reflection-selectors"></a>

## D3D12_REFLECT_SHARED_PROPERTY

```cpp
typedef enum D3D12_REFLECT_SHARED_PROPERTY
{
    D3D12_REFLECT_SHARED_PROPERTY_D3D11_RESOURCE_FLAGS,       // D3D11_RESOURCE_FLAGS
    D3D12_REFELCT_SHARED_PROPERTY_COMPATIBILITY_SHARED_FLAGS, // D3D12_COMPATIBILITY_SHARED_FLAGS
    D3D12_REFLECT_SHARED_PROPERTY_NON_NT_SHARED_HANDLE,       // HANDLE
} D3D12_REFLECT_SHARED_PROPERTY;
```

| Selector | Payload | Value written by `ReflectSharedProperties` |
|---|---|---|
| `D3D12_REFLECT_SHARED_PROPERTY_D3D11_RESOURCE_FLAGS` | `D3D11_RESOURCE_FLAGS` | For a resource created or opened with D3D11 creation metadata, the method copies the retained D3D11 flags. |
| `D3D12_REFELCT_SHARED_PROPERTY_COMPATIBILITY_SHARED_FLAGS` | `D3D12_COMPATIBILITY_SHARED_FLAGS` | The method copies the compatibility flags of the shared heap. For a committed resource, it uses the flags of the implicit heap. For a placed resource, it uses the flags of the heap on which the resource was placed. |
| `D3D12_REFLECT_SHARED_PROPERTY_NON_NT_SHARED_HANDLE` | `HANDLE` | For a shared heap or committed resource with non-NT handle compatibility, the method writes a [borrowed non-NT shared handle](#non-nt-lifetime). For a resource placed on such a heap, the method writes the heap's handle. |

<a id="id3d12compatibilitydevice-reflectsharedproperties"></a>

## ID3D12CompatibilityDevice::ReflectSharedProperties

### Declaration

```cpp
HRESULT ReflectSharedProperties(
    ID3D12Object* pHeapOrResource,
    D3D12_REFLECT_SHARED_PROPERTY ReflectType,
    void* pData,
    UINT DataSize);
```

### Behavior

Copies the selected [retained property](#reflection-selectors) into caller-owned storage.

### Parameters

`pHeapOrResource`

[in] Required pointer to a resource or heap that supports the selected property. The [selector table](#reflection-selectors) specifies the required object kinds.

[`ReflectType`](#reflection-selectors)

[in] One declared property selector.

`pData`

[out] Required. Points to writable storage aligned for the selected property. The caller must keep this storage valid until the method returns.

`DataSize`

[in] The exact byte size of the selected payload.

### Return values

The method returns `S_OK` after copying the property. It returns `E_INVALIDARG` for an unknown selector or a `DataSize` that differs from the size of the selected property. The object and sharing mode must support that property. Retrieving D3D11 resource flags also requires retained D3D11 creation metadata.

<a id="creator-identity"></a>

## Creator identity

Creator identifiers in `d3d12compatibility.h` identify components that implement APIs on D3D12. [ID3D12Device9::CreateCommandQueue1](command-queues.md#id3d12device9-createcommandqueue1) accepts a [`CreatorID`](command-queues.md#creator-ids) independently of the `riid` for the returned queue.

- `D3D11On12CreatorID`
- `D3D9On12CreatorID`
- `OpenGLOn12CreatorID`
- `OpenCLOn12CreatorID`
- `VulkanOn12CreatorID`
- `DirectMLTensorFlowCreatorID`
- `DirectMLPyTorchCreatorID`
- `DirectMLWebNNCreatorID`

<a id="sharing-driver"></a>

## Driver responsibilities and shared private data

Drivers must be sure that GPU read/write operations to cross-adapter shared heaps are coherent with other GPUs on the system. For example, the driver may need to exclude the heap data from residing in GPU caches that typically don’t need to be flushed when the CPU can't directly access the heap data.

For a shared fence, the runtime uses [CreateFence](execution.md#fence-creation-lifecycle) to initialize driver state. Opening a protected resource session uses the [protected session driver lifecycle](resources.md#protected-session-driver-lifecycle).

<a id="published-open-ddi"></a>
<a id="published-heapresource-open-abi"></a>

### Opening shared heaps and resources

When the runtime opens a shared heap or resource, the driver receives the kernel allocation information and driver-private metadata.

Opening a shared resource across DDI versions requires compatible resource properties and compatible representations of allocations and driver-private data.

For a [D3D11-compatible default heap](#cross-api-compatibility), the driver must construct private data that its D3D11 driver can interpret as a shared tile pool.

Heap and resource opening uses the [common open lifecycle](resources.md#open-heap-resource-ddi) and [private storage sizing](resources.md#heap-resource-private-sizing).
