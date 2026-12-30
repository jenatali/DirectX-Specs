# Synchronization and barriers

Graphics processors are designed to execute as much work in parallel as possible.  Any GPU work that depends on previous GPU work must be synchronized before accessing dependent data.

In earlier versions of Direct3D, the runtime and driver tracked resource usage through resource bindings and performed the necessary synchronization on behalf of the application. For example, binding a resource as a shader resource after rendering to it could require the driver to synchronize rendering and make the results visible to shader reads.

Two aspects of D3D12 make this approach impractical:

- Applications can record command lists concurrently on multiple threads. When recording a command list, the driver does not know which commands in other command lists will execute before or after it.
- Shaders can dynamically select resources from descriptor heaps. The driver cannot generally determine which resources a draw or dispatch will access by inspecting the bindings.

The application is therefore responsible for identifying dependencies between resource accesses and specifying the synchronization required to satisfy them.

<a id="foundations"></a>

## Dependencies, visibility and layout

A resource dependency can require three separate operations:

1. Synchronize GPU work
2. Perform any necessary cache flush operations
3. Perform any necessary layout changes

D3D12 provides two barrier models. [Enhanced barriers](#enhanced-barriers) allow applications to control synchronization, memory access and texture layout separately. [Legacy resource barriers](#legacy-barriers) express these requirements through resource states. Applications can use both models under the [interoperation rules](#model-interoperation).

<a id="submission-scope"></a>

### Submission and queue scope

For successive submissions on the same queue, `ExecuteCommandLists` completion includes a full finish and flush of all GPU work. See [submission boundaries](execution.md#submission-barriers). When work on one queue depends on work on another, the application must synchronize the queues with a fence. For example, after copying a texture on a copy queue, [signal](execution.md#queue-signal) a fence on that queue and [wait](execution.md#queue-waits) for the same value on the direct queue before sampling the texture. [Fence barriers](#external-dependencies) can also express cross-queue dependencies at Tier 2.

<a id="enhanced-barriers"></a>

## Enhanced barriers

Enhanced barriers express resource dependencies using independent synchronization, access, and layout properties.

[`D3D12_FEATURE_DATA_D3D12_OPTIONS12::EnhancedBarriersSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options12) reports enhanced barrier support. `Barrier` calls and resource creation using enhanced initial layouts require that support. Legacy `ResourceBarrier` support is independent of this optional capability.

<a id="barrier-operations"></a>

### Barrier types

<a id="d3d12_barrier_type"></a>

#### D3D12_BARRIER_TYPE

```cpp
typedef enum D3D12_BARRIER_TYPE
{
    D3D12_BARRIER_TYPE_GLOBAL,
    D3D12_BARRIER_TYPE_TEXTURE,
    D3D12_BARRIER_TYPE_BUFFER,
} D3D12_BARRIER_TYPE;
```

| Value | Barrier structure | Definition |
|---|---|---|
| `D3D12_BARRIER_TYPE_GLOBAL` | [`D3D12_GLOBAL_BARRIER`](#d3d12_global_barrier) | Global barriers control cache flush and synchronization for all indicated resource access types in a single command queue. Global barriers have no effect on texture layout. |
| `D3D12_BARRIER_TYPE_TEXTURE` | [`D3D12_TEXTURE_BARRIER`](#d3d12_texture_barrier) | Texture barriers control cache flush, memory layout and synchronization for texture subresources. Texture barriers must only be used with texture resources. Texture barriers allow a selection of a single subresource, all subresources, or a coherent [range of subresources](#d3d12_barrier_subresource_range) (i.e. mip range and array range). Texture barriers must provide a valid, non-NULL resource pointer. |
| `D3D12_BARRIER_TYPE_BUFFER` | [`D3D12_BUFFER_BARRIER`](#d3d12_buffer_barrier) | Buffer barriers control cache flush and synchronization for buffer resources. Buffer barriers must only be used with buffer resources. Unlike textures, buffers have only a single subresource and do not have a transitionable layout. Buffer barriers must provide a valid, non-NULL resource pointer. See [whole-buffer requirements](#d3d12_buffer_barrier) and [simultaneous access](#simultaneous-access). |

Since global barriers do not transition texture layout, global barriers may not be used in transitions that otherwise would require a layout change. For example, a global barrier cannot be used to transition a non-simultaneous-access texture from `D3D12_BARRIER_ACCESS_RENDER_TARGET` to `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`, since that would also require a change from `D3D12_BARRIER_LAYOUT_RENDER_TARGET` to `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE`.

<a id="fence-barriers"></a>

### Fence barriers

Fence barriers synchronize barrier work with a [fence](execution.md#fence-operations) within a submission. [`SignalBarrier`](#signal-barrier) executes its barriers before signaling the fence. [`WaitBarrier`](#wait-barrier) waits for all specified fence values before executing its barriers.

See [local split dependencies](#split-dependencies), [external dependencies](#external-dependencies) and [fence barrier commands](#fence-barrier-commands).

<a id="barrier-sync"></a>

### Synchronization scopes

```cpp
typedef enum D3D12_BARRIER_SYNC
{
    D3D12_BARRIER_SYNC_NONE                                                     = 0x0,
    D3D12_BARRIER_SYNC_ALL                                                      = 0x1,
    D3D12_BARRIER_SYNC_DRAW                                                     = 0x2,
    D3D12_BARRIER_SYNC_INDEX_INPUT                                              = 0x4,
    D3D12_BARRIER_SYNC_VERTEX_SHADING                                           = 0x8,
    D3D12_BARRIER_SYNC_PIXEL_SHADING                                            = 0x10,
    D3D12_BARRIER_SYNC_DEPTH_STENCIL                                            = 0x20,
    D3D12_BARRIER_SYNC_RENDER_TARGET                                            = 0x40,
    D3D12_BARRIER_SYNC_COMPUTE_SHADING                                          = 0x80,
    D3D12_BARRIER_SYNC_RAYTRACING                                               = 0x100,
    D3D12_BARRIER_SYNC_COPY                                                     = 0x200,
    D3D12_BARRIER_SYNC_RESOLVE                                                  = 0x400,
    D3D12_BARRIER_SYNC_EXECUTE_INDIRECT                                         = 0x800,
    D3D12_BARRIER_SYNC_PREDICATION                                              = 0x800, // Aliased with SYNC_EXECUTE_INDIRECT
    D3D12_BARRIER_SYNC_ALL_SHADING                                              = 0x1000,
    D3D12_BARRIER_SYNC_NON_PIXEL_SHADING                                        = 0x2000,
    D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO    = 0x4000,
    D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW                              = 0x8000,
    D3D12_BARRIER_SYNC_VIDEO_DECODE                                             = 0x100000,
    D3D12_BARRIER_SYNC_VIDEO_PROCESS                                            = 0x200000,
    D3D12_BARRIER_SYNC_VIDEO_ENCODE                                             = 0x400000,
    D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE                  = 0x800000,
    D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE                   = 0x1000000,
    D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX                            = 0x20000000,
    D3D12_BARRIER_SYNC_SPLIT                                                    = 0x80000000,
} D3D12_BARRIER_SYNC;
```

The enhanced Barrier APIs use explicit `SyncBefore` and `SyncAfter` values as bitfield masks that can describe one or more combined synchronization scopes.  A Barrier must wait for all preceding command `SyncBefore` scopes to complete before executing the barrier.  Similarly, a Barrier must block all subsequent `SyncAfter` scopes until the barrier completes.

For ordinary non-fence barriers, `SyncBefore` value of `D3D12_BARRIER_SYNC_NONE` indicates NO PRECEDING work must complete before executing the barrier.  This MUST be paired with an `AccessBefore` value of `D3D12_BARRIER_ACCESS_NO_ACCESS`.  Additionally, no preceding barriers or accesses to the related subresource are permitted in the same `ExecuteCommandLists` scope. Likewise, a `SyncAfter` value of `D3D12_BARRIER_SYNC_NONE` indicates NO SUBSEQUENT work must wait for the barrier to complete, and MUST be paired with an `AccessAfter` value of `D3D12_BARRIER_ACCESS_NO_ACCESS`.  Additionally, no subsequent barriers or accesses to the related subresource are permitted in the same `ExecuteCommandLists` scope.

For a [local split dependency](#split-dependencies), the initiating [`SignalBarrier`](#signal-barrier) can use `SyncAfter = D3D12_BARRIER_SYNC_NONE` with any `AccessAfter` value. The dependent [`WaitBarrier`](#wait-barrier) can use `SyncBefore = D3D12_BARRIER_SYNC_NONE` with the `AccessBefore` value required to match the initiating `SignalBarrier`.

For `D3D12_DESCRIPTOR_RANGE_FLAG_DATA_STATIC_WHILE_SET_AT_EXECUTE` and `D3D12_ROOT_DESCRIPTOR_FLAG_DATA_STATIC_WHILE_SET_AT_EXECUTE`, the required data must be finalized before the corresponding root binding executes on the GPU. Barriers providing that guarantee precede the relevant [`SetGraphicsRoot*`](binding.md#binding-apis) or [`SetComputeRoot*`](binding.md#binding-apis) command, with `SyncAfter` covering `D3D12_BARRIER_SYNC_DRAW` or `D3D12_BARRIER_SYNC_COMPUTE_SHADING`, respectively.

#### Aggregate scopes

Aggregate synchronization scopes supersede one or more other synchronization scopes, and can effectively be treated as though all of the superseded scope bits are set (see *Figure 2*).

![Figure 2](../images/D3D12PipelineBarriers/OverlappingScopes.png)

*Figure 2*

The following tables list superseded synchronization scope bits for each aggregate synchronization scope bit.

| `D3D12_BARRIER_SYNC_ALL`                         |
|--------------------------------------------------|
| `D3D12_BARRIER_SYNC_DRAW`                        |
| `D3D12_BARRIER_SYNC_INDEX_INPUT`                 |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`              |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`               |
| `D3D12_BARRIER_SYNC_DEPTH_STENCIL`               |
| `D3D12_BARRIER_SYNC_RENDER_TARGET`               |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`             |
| `D3D12_BARRIER_SYNC_RAYTRACING`                  |
| `D3D12_BARRIER_SYNC_COPY`                        |
| `D3D12_BARRIER_SYNC_RESOLVE`                     |
| `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`            |
| `D3D12_BARRIER_SYNC_PREDICATION`                 |
| `D3D12_BARRIER_SYNC_VIDEO_DECODE`                |
| `D3D12_BARRIER_SYNC_VIDEO_PROCESS`               |
| `D3D12_BARRIER_SYNC_VIDEO_ENCODE`                |
| `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW` |
| `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE` |
| `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE` |
| `D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO` |
| `D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX` |

| `D3D12_BARRIER_SYNC_DRAW`           |
|-------------------------------------|
| `D3D12_BARRIER_SYNC_INDEX_INPUT`    |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING` |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`  |
| `D3D12_BARRIER_SYNC_DEPTH_STENCIL`  |
| `D3D12_BARRIER_SYNC_RENDER_TARGET`  |

| `D3D12_BARRIER_SYNC_ALL_SHADING`     |
|--------------------------------------|
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`  |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`   |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING` |
| `D3D12_BARRIER_SYNC_RAYTRACING` |

| `D3D12_BARRIER_SYNC_NON_PIXEL_SHADING` |
|----------------------------------------|
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`    |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`   |

#### Scope meanings

##### D3D12_BARRIER_SYNC_ALL

A `SyncBefore` value of `D3D12_BARRIER_SYNC_ALL` indicates ALL PRECEDING work must complete before executing the barrier.  A `SyncAfter` value of `D3D12_BARRIER_SYNC_ALL` indicates ALL SUBSEQUENT work must wait for the barrier to complete.

##### D3D12_BARRIER_SYNC_DRAW

Synchronize against the following GPU workloads:

- [`DrawInstanced`](vertex-processing.md#drawinstanced)
- [`DrawIndexedInstanced`](vertex-processing.md#drawindexedinstanced)
- [`DispatchMesh`](amplification-and-mesh-shaders.md#dispatchmesh)
- [`SetGraphicsRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setgraphicsrootdescriptortable)
- [`SetGraphicsRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setgraphicsrootshaderresourceview)
- [`SetGraphicsRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setgraphicsrootunorderedaccessview)
- [`SetGraphicsRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setgraphicsrootconstantbufferview)

This is an aggregate scope for all Draw pipeline stages. A `SyncBefore` value of `D3D12_BARRIER_SYNC_DRAW` indicates ALL PRECEDING Draw work must complete before executing the barrier.  A `SyncAfter` value of `D3D12_BARRIER_SYNC_DRAW` indicates ALL SUBSEQUENT Draw work must wait for the barrier to complete.

This scope covers draws and mesh dispatches whether issued directly or through [`ExecuteIndirect`](indirect-execution.md#executeindirect). Reads of the [argument and count buffers](indirect-execution.md#argument-initialization) use `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`.

##### D3D12_BARRIER_SYNC_INDEX_INPUT

This scope synchronizes processing index buffer input.

##### D3D12_BARRIER_SYNC_VERTEX_SHADING

This scope synchronizes all vertex shading stages, including vertex, domain, hull, tessellation, geometry, amplification and mesh shading.

##### D3D12_BARRIER_SYNC_PIXEL_SHADING

This scope synchronizes pixel shader execution.

##### D3D12_BARRIER_SYNC_DEPTH_STENCIL

This scope synchronizes depth/stencil read/write operations. This includes DSV accesses during [`Draw*`](vertex-processing.md#direct-draws) and [`ClearDepthStencilView`](resource-operations.md#cleardepthstencilview). This scope covers [ClearBoundDepthStencilView](resource-operations.md#clearbounddepthstencilview) writes to selected aspects.

##### D3D12_BARRIER_SYNC_RENDER_TARGET

This scope synchronizes render target read/write operations. This includes RTV writes during [`Draw*`](vertex-processing.md#direct-draws) and [`ClearRenderTargetView`](resource-operations.md#clearrendertargetview). This scope covers [ClearBoundRenderTargetViews](resource-operations.md#clearboundrendertargetviews) writes to selected slots.

##### D3D12_BARRIER_SYNC_COMPUTE_SHADING

This scope synchronizes the following GPU workloads:

- [`Dispatch`](compute.md#dispatch)
- Compute nodes of [`DispatchGraph`](work-graphs.md#dispatchgraph)
- [`SetComputeRootDescriptorTable`](binding.md#id3d12graphicscommandlist-setcomputerootdescriptortable)
- [`SetComputeRootShaderResourceView`](binding.md#id3d12graphicscommandlist-setcomputerootshaderresourceview)
- [`SetComputeRootUnorderedAccessView`](binding.md#id3d12graphicscommandlist-setcomputerootunorderedaccessview)
- [`SetComputeRootConstantBufferView`](binding.md#id3d12graphicscommandlist-setcomputerootconstantbufferview)

##### D3D12_BARRIER_SYNC_RAYTRACING

This scope synchronizes [raytracing execution](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays).

##### D3D12_BARRIER_SYNC_COPY

This scope synchronizes [Copy commands](resource-operations.md#copy-commands). This scope also covers [asynchronous copies](#resource-operation-barriers), [ClearTextureSubresources](resource-operations.md#cleartexturesubresources) and [FillBuffers](resource-operations.md#fillbuffers).

##### D3D12_BARRIER_SYNC_RESOLVE

This scope synchronizes [Resolve commands](resource-operations.md#resolve-commands). This scope covers [ResolveSubresourceRegionAsync](resource-operations.md#resolvesubresourceregionasync). [`ResolveQueryData`](counters-queries-and-predication.md#graphics-resolvequerydata) and [`ResolveQueryDataAsync`](counters-queries-and-predication.md#resolvequerydataasync) use the copy scope for result buffer writes.

##### D3D12_BARRIER_SYNC_EXECUTE_INDIRECT

This scope synchronizes reads of the [argument buffer and optional count buffer](indirect-execution.md#argument-initialization) by [`ExecuteIndirect`](indirect-execution.md#executeindirect). The commands it issues use the same synchronization scopes as their direct equivalents. For example, an indirect [`Dispatch`](compute.md#dispatch) uses `D3D12_BARRIER_SYNC_COMPUTE_SHADING` for shader execution.

##### D3D12_BARRIER_SYNC_ALL_SHADING

This scope synchronizes ALL shader execution.

<a id="non-pixel-shading-sync"></a>

##### D3D12_BARRIER_SYNC_NON_PIXEL_SHADING

This scope synchronizes vertex and compute shading.  It exists for compatibility with legacy [`ResourceBarrier`](#legacy-resource-barrier) API.

##### D3D12_BARRIER_SYNC_VIDEO_DECODE

This scope synchronizes [Video Decode](video-decode.md#video-decode) execution.

##### D3D12_BARRIER_SYNC_VIDEO_PROCESS

This scope synchronizes [Video Process](video-processing.md#video-processing) execution.

##### D3D12_BARRIER_SYNC_VIDEO_ENCODE

This scope synchronizes [Video Encode](video-encoding.md#video-encoding) execution.

##### D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE

This scope synchronizes [`ID3D12GraphicsCommandList4::BuildRaytracingAccelerationStructure`](acceleration-structures.md#buildraytracingaccelerationstructure) work.

##### D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE

This scope synchronizes [`ID3D12GraphicsCommandList4::CopyRaytracingAccelerationStructure`](acceleration-structures.md#copyraytracingaccelerationstructure) work.

##### D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW

This scope synchronizes [`ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint`](resource-operations.md#clearunorderedaccessviewuint) and [`ID3D12GraphicsCommandList::ClearUnorderedAccessViewFloat`](resource-operations.md#clearunorderedaccessviewfloat).

##### D3D12_BARRIER_SYNC_PREDICATION

`D3D12_BARRIER_SYNC_PREDICATION` aliases `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`.

##### D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO

This scope synchronizes raytracing acceleration structure [postbuild info emission](acceleration-structures.md#emitraytracingaccelerationstructurepostbuildinfo).

<a id="matrix-conversion-sync"></a>

##### D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX

This scope synchronizes [matrix conversion](resource-operations.md#convertlinearalgebramatrix) reads and writes. It is valid with `D3D12_BARRIER_ACCESS_SHADER_RESOURCE` for the source buffer and `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` for the destination buffer.

<a id="barrier-access"></a>

### Access masks and visibility

```cpp
enum D3D12_BARRIER_ACCESS
{
    D3D12_BARRIER_ACCESS_COMMON                                     = 0,
    D3D12_BARRIER_ACCESS_VERTEX_BUFFER                              = 0x1,
    D3D12_BARRIER_ACCESS_CONSTANT_BUFFER                            = 0x2,
    D3D12_BARRIER_ACCESS_INDEX_BUFFER                               = 0x4,
    D3D12_BARRIER_ACCESS_RENDER_TARGET                              = 0x8,
    D3D12_BARRIER_ACCESS_UNORDERED_ACCESS                           = 0x10,
    D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE                        = 0x20,
    D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ                         = 0x40,
    D3D12_BARRIER_ACCESS_SHADER_RESOURCE                            = 0x80,
    D3D12_BARRIER_ACCESS_STREAM_OUTPUT                              = 0x100,
    D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT                          = 0x200,
    D3D12_BARRIER_ACCESS_PREDICATION                                = 0x200, // Aliased with ACCESS_INDIRECT_ARGUMENT
    D3D12_BARRIER_ACCESS_COPY_DEST                                  = 0x400,
    D3D12_BARRIER_ACCESS_COPY_SOURCE                                = 0x800,
    D3D12_BARRIER_ACCESS_RESOLVE_DEST                               = 0x1000,
    D3D12_BARRIER_ACCESS_RESOLVE_SOURCE                             = 0x2000,
    D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ     = 0x4000,
    D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE    = 0x8000,
    D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE                        = 0x10000,
    D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ                          = 0x20000,
    D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE                         = 0x40000,
    D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ                         = 0x80000,
    D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE                        = 0x100000,
    D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ                          = 0x200000,
    D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE                         = 0x400000,
    D3D12_BARRIER_ACCESS_GLOBAL                                     = 0x40000000,
    D3D12_BARRIER_ACCESS_NO_ACCESS                                  = 0x80000000
};
```

Since many GPU-write operations are cached, any Barrier from a write access to another write access or a read-only access may require a cache flush.  The enhanced Barrier APIs use access transitions to indicate that a subresource's memory needs to be made visible for a specific new access type.  Like the layout transitions, some access transitions may not be needed if it is known that the memory of the associated subresource is already accessible for the desired use.

Barrier `AccessBefore` and/or `AccessAfter` values may be a bitwise-or combination of `D3D12_BARRIER_ACCESS` bits when more than one access type applies before or after the barrier.

Access transitions for textures are expressed as part of the `D3D12_TEXTURE_BARRIER` structure data.  Access transitions for buffers are expressed using the `D3D12_BUFFER_BARRIER` structure.

Access transitions do not perform synchronization.  It is expected that synchronization between dependent accesses is handled using appropriate `SyncBefore` and `SyncAfter` values in the barrier.

An `AccessBefore` made visible to a specified `AccessAfter` DOES NOT guarantee that the resource memory is also visible for a *different* access type.  For example:

```c++
MyTexBarrier.AccessBefore=D3D12_BARRIER_ACCESS_UNORDERED_ACCESS;
MyTexBarrier.AccessAfter=D3D12_BARRIER_ACCESS_SHADER_RESOURCE|D3D12_BARRIER_ACCESS_COPY_SOURCE;
```

This access transition indicates that subsequent shader resource and copy-source accesses depend on a preceding unordered access write. However, this may not actually flush the UAV cache if the hardware is capable of reading shader resource and copy-source data directly from the UAV cache.

Resource access must be compatible with the resource's creation properties. Texture render target, depth/stencil and UAV accesses require the corresponding usage flags. UAV buffers require unordered access support. Acceleration structure accesses require the acceleration structure buffer classification. Vertex buffer, index buffer, constant buffer, stream output and indirect argument accesses apply only to compatible buffer resources.

<a id="asb-access"></a>

#### Acceleration structure buffers

For [acceleration structure buffers (ASBs)](acceleration-structures.md#storage-and-lifetime), only [raytracing acceleration structure (RTAS) writes](acceleration-structures.md#enhanced-barrier-access-restrictions) are permitted.

A buffer barrier whose `pResource` is an ASB is invalid if its
`AccessAfter` includes any of these non-RTAS write accesses:
`D3D12_BARRIER_ACCESS_COPY_DEST`,
`D3D12_BARRIER_ACCESS_RESOLVE_DEST`,
`D3D12_BARRIER_ACCESS_STREAM_OUTPUT`,
`D3D12_BARRIER_ACCESS_RENDER_TARGET`,
`D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE`,
`D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE`,
`D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE`, or
`D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE`.
`D3D12_BARRIER_ACCESS_COMMON` is also invalid in `AccessAfter` for such a
barrier, because it permits any subsequent access, including those
non-RTAS writes. Name the specific RTAS or read accesses instead.
`D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` may be included in `AccessAfter`
to synchronize UAV reads, but this does not permit UAV writes to an ASB.
The `AccessAfter` restriction applies only to buffer barriers that name
an ASB; it does not apply to global barriers, which may combine RTAS
access to ASBs with `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` access to
other resources.

This restriction does not prohibit `AccessAfter` values for
`D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ`,
`D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE`,
`D3D12_BARRIER_ACCESS_NO_ACCESS`, or non-RTAS read access, such as
`D3D12_BARRIER_ACCESS_SHADER_RESOURCE` or
`D3D12_BARRIER_ACCESS_COPY_SOURCE`; `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`
may also be used to synchronize UAV reads. Other barrier requirements
still apply. Non-RTAS reads remain governed by their ordinary access
rules; ASB contents remain opaque.

<a id="access-common"></a>

#### COMMON access

`D3D12_BARRIER_ACCESS_COMMON` is a special access type that indicates any layout-compatible access. Transitioning to `D3D12_BARRIER_ACCESS_COMMON` means that subresource data must be available for any layout-compatible access after a barrier. Since buffers have no layout, `D3D12_BARRIER_ACCESS_COMMON` simply means any buffer-compatible access.

`D3D12_BARRIER_ACCESS_COMMON` is the default initial access for all resources in a given `ExecuteCommandLists` scope.  It supports any type of access compatible with current layout and resource properties, including no more than one write access.  For buffers and for textures in `D3D12_BARRIER_LAYOUT_COMMON`, concurrent reads and writes are subject to the [simultaneous access rules](#simultaneous-access).

Specifying `D3D12_BARRIER_ACCESS_COMMON` as `AccessBefore` in a barrier implies the set of all write-access types. Using `D3D12_BARRIER_ACCESS_COMMON` as `AccessBefore` is strongly discouraged since this could result in costly, unintended cache flushes. Instead, developers are encouraged to use only the most narrowly required write-access bits to properly constrain barrier overhead. A debug layer warning is issued when `AccessBefore` is set to `D3D12_BARRIER_ACCESS_COMMON`.

When used as `AccessAfter`, `D3D12_BARRIER_ACCESS_COMMON` may be used to return a resource back to common accessibility.  Note, this may force unnecessary cache flushes if used incorrectly.  When possible, `AccessAfter` should be limited to explicit access bits.

`D3D12_BARRIER_ACCESS_COMMON` is not a valid `AccessAfter` for a buffer barrier that names a [buffer holding raytracing acceleration structures](#asb-access).

#### NO_ACCESS

A resource is either not accessed before/after the barrier in the same `ExecuteCommandLists` context, or the data is no longer needed. `D3D12_BARRIER_ACCESS_NO_ACCESS` may not be combined with other access bits.

Using `AccessBefore=D3D12_BARRIER_ACCESS_NO_ACCESS` with `SyncBefore=D3D12_BARRIER_SYNC_NONE` implies that a subresource was not accessed before the barrier in the current `ExecuteCommandLists` scope. Likewise, using `AccessAfter=D3D12_BARRIER_ACCESS_NO_ACCESS` with `SyncAfter=D3D12_BARRIER_SYNC_NONE` implies that a subresource is not accessed after the barrier in the same `ExecuteCommandLists` scope. This is useful for initiating a layout transition as the final act on a resource before the end of an `ExecuteCommandLists` scope.

Barriers used for aliased resource transitions can set `AccessBefore` or `AccessAfter` to `D3D12_BARRIER_ACCESS_NO_ACCESS` to indicate that aliased subresources do not share data across synchronization boundaries. This can help avoid unnecessary cache flushes and layout transitions.

This value is useful in aliasing barriers when subresource is not needed for a sufficiently long time that it makes sense to purge the subresource from any read cache.

<a id="no-access-exception"></a>

`D3D12_BARRIER_ACCESS_NO_ACCESS` may be used when synchronizing between CPU and GPU access if there are no writes to flush or caches do not need invalidating. This is typically the case with write-after-read barriers.

<a id="global-access-legality"></a>

#### GLOBAL access

`D3D12_BARRIER_ACCESS_GLOBAL` is valid only in `AccessAfter` for [`SignalBarrier`](#signal-barrier) and `AccessBefore` for [`WaitBarrier`](#wait-barrier). It may be combined with other access bits except [`D3D12_BARRIER_ACCESS_NO_ACCESS`](#no_access).

See [external dependencies](#external-dependencies) for cache coherency requirements.

#### Access meanings

##### D3D12_BARRIER_ACCESS_VERTEX_BUFFER

The input assembler fetches vertex data from [vertex buffers](vertex-processing.md#iasetvertexbuffers) in the `D3D12_BARRIER_SYNC_VERTEX_SHADING` scope.

##### D3D12_BARRIER_ACCESS_CONSTANT_BUFFER

Shaders read a buffer through a [constant buffer view](binding.md#id3d12device-createconstantbufferview), including a view bound as a [root descriptor](binding.md#root-descriptors).

##### D3D12_BARRIER_ACCESS_INDEX_BUFFER

The input assembler reads vertex indices from the [index buffer](vertex-processing.md#iasetindexbuffer) in the `D3D12_BARRIER_SYNC_INDEX_INPUT` scope.

##### D3D12_BARRIER_ACCESS_RENDER_TARGET

The output merger reads and writes [render targets](output-merger.md#omsetrendertargets). [Render target clears](#resource-operation-barriers) also use this access.

<a id="d3d12_barrier_access_unordered_access"></a>

##### D3D12_BARRIER_ACCESS_UNORDERED_ACCESS

This access covers reads and writes through [unordered access views](binding.md#id3d12device-createunorderedaccessview), including shader writes to a [sampler feedback map](common-shader-internals.md#sampler-feedback). [UAV clears and matrix conversion destinations](#resource-operation-barriers) also use this access.

##### D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE

This access covers writable depth or stencil aspects during [depth/stencil testing](output-merger.md#depth-stencil) and the aspects selected by a [depth/stencil clear](#resource-operation-barriers).

##### D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ

The output merger reads a read-only depth or stencil aspect during [depth/stencil testing](output-merger.md#depth-stencil). Shader reads through a shader resource view use `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`.

##### D3D12_BARRIER_ACCESS_SHADER_RESOURCE

This access covers buffer and texture reads through [shader resource views](binding.md#id3d12device-createshaderresourceview). It also covers reads of [geometry and instance data for acceleration structure builds](acceleration-structures.md#build-inputs-and-flags), [ray generation records and shader tables](raytracing-pipelines.md#shader-table-access), [work graph GPU inputs](work-graphs.md#dispatch-inputs) and [matrix conversion sources](#resource-operation-barriers).

##### D3D12_BARRIER_ACCESS_STREAM_OUTPUT

[Stream output](geometry-shaders-and-stream-output.md#stream-output) writes vertex data to the target buffer and reads and updates the [filled size](geometry-shaders-and-stream-output.md#filled-size), which may reside in a separate buffer.

##### D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT

`ExecuteIndirect` reads the [argument buffer and optional count buffer](indirect-execution.md#argument-initialization) using this access.

##### D3D12_BARRIER_ACCESS_PREDICATION

The GPU reads the [predicate value](counters-queries-and-predication.md#predication) to determine whether to execute a command. This bit aliases `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`.

##### D3D12_BARRIER_ACCESS_COPY_DEST

[Copy commands](resource-operations.md#copy-commands) write the destination resource. [Buffer fills, immediate writes, texture subresource clears and GPU query resolves](#resource-operation-barriers) also use this access for their destinations.

##### D3D12_BARRIER_ACCESS_COPY_SOURCE

[Copy commands](resource-operations.md#copy-commands) read the source resource.

##### D3D12_BARRIER_ACCESS_RESOLVE_DEST

[Resolve commands](resource-operations.md#resolve-commands) use this access to write resolved samples. [Sampler feedback transcoding](resource-operations.md#feedback-transcoding) uses it to write the opaque map when encoding or the decoded data when decoding.

##### D3D12_BARRIER_ACCESS_RESOLVE_SOURCE

[Resolve commands](resource-operations.md#resolve-commands) use this access to read multisampled data. [Sampler feedback transcoding](resource-operations.md#feedback-transcoding) uses it to read the opaque map when decoding or the decoded data when encoding.

[In-place decompression](resource-operations.md#regional-resolve-support) uses resolve-source access on both sides.

##### D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ

This access covers reads of an [acceleration structure](acceleration-structures.md#storage-and-lifetime) during ray traversal, as a source for an [update](acceleration-structures.md#buildraytracingaccelerationstructure) or [copy](acceleration-structures.md#copyraytracingaccelerationstructure), or to [emit postbuild information](acceleration-structures.md#emitraytracingaccelerationstructurepostbuildinfo). The resource must be an [acceleration structure buffer](#asb-access).

##### D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE

[Builds and updates](acceleration-structures.md#buildraytracingaccelerationstructure) and [copies](acceleration-structures.md#copyraytracingaccelerationstructure) use this access when writing an acceleration structure. Only this access may write to an [acceleration structure buffer](#asb-access). [Scratch and postbuild information buffers](acceleration-structures.md#enhanced-barrier-access-restrictions) use unordered access instead.

##### D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE

A draw reads the [shading rate image](pixel-shaders.md#vrs) bound by [`RSSetShadingRateImage`](pixel-shaders.md#rssetshadingrateimage) in the `D3D12_BARRIER_SYNC_PIXEL_SHADING` scope.

##### D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ

The [video decoder](video-decode.md#video-decode-resources) reads the compressed bitstream and reference pictures.

##### D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE

The [video decoder](video-decode.md#video-decode-resources) writes the output picture, native conversion destination and enabled histogram buffers.

##### D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ

The [video processor](video-processing.md#processing-model-and-shared-contracts) reads current and reference pictures.

##### D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE

The [video processor](video-processing.md#processing-model-and-shared-contracts) writes output pictures.

##### D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ

The [video encoder](video-encoding.md#encoding-recording) reads input pictures, reference pictures and resolved input maps. [Motion estimation](video-motion-estimation.md#motion-model) uses this access for the input and reference pictures.

##### D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE

The [video encoder](video-encoding.md#encoding-recording) writes reconstructed pictures, compressed bitstreams and opaque metadata. [Motion vector resolution](video-motion-estimation.md#motion-model) uses this access for the destination texture.

<a id="barrier-layout"></a>

### Texture layouts

```cpp
typedef enum D3D12_BARRIER_LAYOUT
{
    D3D12_BARRIER_LAYOUT_UNDEFINED = 0xffffffff,
    D3D12_BARRIER_LAYOUT_COMMON                                             = 0,
    D3D12_BARRIER_LAYOUT_PRESENT                                            = 0,
    D3D12_BARRIER_LAYOUT_GENERIC_READ                                       = 1,
    D3D12_BARRIER_LAYOUT_RENDER_TARGET                                      = 2,
    D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS                                   = 3,
    D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE                                = 4,
    D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_READ                                 = 5,
    D3D12_BARRIER_LAYOUT_SHADER_RESOURCE                                    = 6,
    D3D12_BARRIER_LAYOUT_COPY_SOURCE                                        = 7,
    D3D12_BARRIER_LAYOUT_COPY_DEST                                          = 8,
    D3D12_BARRIER_LAYOUT_RESOLVE_SOURCE                                     = 9,
    D3D12_BARRIER_LAYOUT_RESOLVE_DEST                                       = 10,
    D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE                                = 11,
    D3D12_BARRIER_LAYOUT_VIDEO_DECODE_READ                                  = 12,
    D3D12_BARRIER_LAYOUT_VIDEO_DECODE_WRITE                                 = 13,
    D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_READ                                 = 14,
    D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_WRITE                                = 15,
    D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_READ                                  = 16,
    D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_WRITE                                 = 17,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COMMON                                = 18,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ                          = 19,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_UNORDERED_ACCESS                      = 20,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE                       = 21,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_SOURCE                           = 22,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_DEST                             = 23,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COMMON                               = 24,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_GENERIC_READ                         = 25,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_UNORDERED_ACCESS                     = 26,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_SHADER_RESOURCE                      = 27,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_SOURCE                          = 28,
    D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_DEST                            = 29,
    D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE = 31,

} D3D12_BARRIER_LAYOUT;
```

#### D3D12_BARRIER_LAYOUT_UNDEFINED

Provides support for subresource layout changes where the previous layout is irrelevant or undefined.  Typically, this is used for full-subresource Clear, Discard, and Copy commands.

A layout transition with BOTH `LayoutBefore` AND `LayoutAfter` set to `D3D12_BARRIER_LAYOUT_UNDEFINED` indicates a memory-access-only barrier.  Many write operations support more than one layout (e.g. Copy operations support `D3D12_BARRIER_LAYOUT_COMMON` or `D3D12_BARRIER_LAYOUT_COPY_DEST`). A memory-access-only barrier can be used to flush writes to a texture without inadvertently changing the texture layout.

Except for memory-access-only barriers, `D3D12_BARRIER_LAYOUT_UNDEFINED` and `D3D12_BARRIER_ACCESS_NO_ACCESS` must be used together. When the corresponding synchronization scope is `D3D12_BARRIER_SYNC_NONE` or `D3D12_BARRIER_SYNC_SPLIT`, `NO_ACCESS` may also be used with a defined layout.

When aliasing a texture, transitioning it to `D3D12_BARRIER_LAYOUT_UNDEFINED` lets the GPU discard outstanding cache writes.

#### D3D12_BARRIER_LAYOUT_COMMON

This layout supports shader resource reads on direct and compute queues, and copy source and destination access on direct, compute and copy queues. Textures with [simultaneous access](#simultaneous-access) support additional accesses without changing layout.

Swap Chain presentation requires the back buffer is using `D3D12_BARRIER_LAYOUT_COMMON`.

#### D3D12_BARRIER_LAYOUT_PRESENT

Alias for `D3D12_BARRIER_LAYOUT_COMMON`.

#### D3D12_BARRIER_LAYOUT_GENERIC_READ

Provides support for compatible read-only access (e.g. `SHADER_RESOURCE`, `COPY_SOURCE`).  Should only be used for textures that require multiple, concurrent read accesses since this may not be as optimal as a more specific read layout.

### Queue-specific layouts

Some of the layout names indicate a specific queue type. For example `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_UNORDERED_ACCESS` or `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_SOURCE`. Such layouts are useful when sequential accesses to a given texture occur on the same queue or queue type. On some hardware, costly texture decompression can be avoided if accesses on both sides of a layout transition barrier happen on the same queue type. For instance, a texture transitioning from `D3D12_BARRIER_LAYOUT_RENDER_TARGET` to `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE` can be significantly faster than a transition to `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE`. This is because some hardware can access the render target compressed data in SRV operations on direct queues. However, a transition to `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE` necessarily implies subsequent SRV access could potentially happen in a compute queue. As such, decompression is required if the hardware compute queues cannot read render target compression data.

It is common for applications to use a single direct queue for all GPU operations. In such cases, it is strongly recommended that developers always use `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_...` layouts when available. Likewise, any barrier on a texture that is only ever used in a single queue or queue type should use queue type specific layouts.

Queue type specific layouts may only be used within a compatible command queue. For example, a compute queue cannot transition a texture into or out of `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_UNORDERED_ACCESS`.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COMMON

Supports common (barrier free) usage on direct queues only.  May be more optimal than the more general `D3D12_BARRIER_LAYOUT_COMMON`.  Can only be used in barriers on direct queues.

Note that this cannot be used for Present.  `D3D12_BARRIER_LAYOUT_COMMON` (a.k.a `D3D12_BARRIER_LAYOUT_PRESENT`) is still the required layout for Presentation.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ

Same as `D3D12_BARRIER_LAYOUT_GENERIC_READ` except with optimizations specific for direct queues. Can only be used in barriers on direct queues.

In addition, `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ` includes support for read-only depth, shading-rate source, and resolve source accesses on direct queues.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_UNORDERED_ACCESS

Same as `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS` except with optimizations specific for direct queues. Can only be used in barriers on direct queues.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE

Same as `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE` except with optimizations specific for direct queues. Can only be used in barriers on direct queues.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_SOURCE

Same as `D3D12_BARRIER_LAYOUT_COPY_SOURCE` except with optimizations specific for direct queues. Can only be used in barriers on direct queues.

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_DEST

Same as `D3D12_BARRIER_LAYOUT_COPY_DEST` except with optimizations specific for direct queues. Can only be used in barriers on direct queues. Can prevent costly, and unnecessary decompression on some layout transitions on resources with next access in a Direct queue.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COMMON

Supports common (barrier free) usage on compute queues only. May be more optimal than the more general `D3D12_BARRIER_LAYOUT_COMMON`. Can only be used in barriers on compute queues.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_GENERIC_READ

Same as `D3D12_BARRIER_LAYOUT_GENERIC_READ` except with optimizations specific for compute queues. Can only be used in barriers on compute queues.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_UNORDERED_ACCESS

Same as `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS` except with optimizations specific for compute queues. Can only be used in barriers on compute queues.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_SHADER_RESOURCE

Same as `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE` except with optimizations specific for compute queues. Can only be used in barriers on compute queues.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_SOURCE

Same as `D3D12_BARRIER_LAYOUT_COPY_SOURCE` except with optimizations specific for compute queues. Can only be used in barriers on compute queues.

#### D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_DEST

Same as `D3D12_BARRIER_LAYOUT_COPY_DEST` except with optimizations specific for compute queues. Can only be used in barriers on compute queues.

<a id="direct-queue-generic-read-compute-queue-accessible"></a>

#### D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE

Direct and compute command lists can use this layout. The [layout/access table](#layout-access-compatibility) lists its supported accesses, subject to [queue compatibility](#queue-compatibility).

Although compute queues may access resources using this layout, only direct queues can transition resources into or out of `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE`.

<a id="layout-transitions"></a>

### Layout transitions

Texture subresources may use different layouts for various access methods.  For example, textures are often compressed when used as a render target or depth stencil and are often uncompressed for shader read or copy commands.  Texture Barriers use `LayoutBefore` and `LayoutAfter` `D3D12_BARRIER_LAYOUT` values to describe layout transitions.

Layout transitions are only needed for textures, therefore they are expressed only in the `D3D12_TEXTURE_BARRIER` data structure.

Both `LayoutBefore` and `LayoutAfter` must be compatible with the type of queue performing the Barrier.  For example, a compute queue cannot transition a subresource into or out of `D3D12_BARRIER_LAYOUT_RENDER_TARGET`.

After a sequence of barriers, the subresource has the `LayoutAfter` of the last layout transition. A [memory-access-only barrier](#d3d12_barrier_layout_undefined) leaves the layout unchanged.

Within one `ExecuteCommandLists` scope, two layout transitions by `SignalBarrier` on the same subresource require an intervening `WaitBarrier`, and vice versa. The [corresponding wait](#fence-barrier-layouts) must use the signal’s `LayoutAfter` or `D3D12_BARRIER_LAYOUT_UNDEFINED` for `LayoutBefore`.

<a id="transition-sample-positions"></a>

#### Sample positions during transitions

When transitioning a depth subresource out of a depth read or write layout, the application must set the [sample positions](rasterization.md#programmable-samples) used to generate its depth data. This applies even when transitioning to a copy or resolve source. The implementation may need to decompress the depth data. Each subsequent transition must use those same positions while the subresource retains that depth data.

These requirements also apply to [legacy state transitions](#legacy-barrier-types) out of `DEPTH_READ` or `DEPTH_WRITE`.

In contrast, decompression of color data when leaving a render target layout or state is independent of the current sample positions. A transition out of `RENDER_TARGET` to a state other than `COPY_SOURCE` or `RESOLVE_SOURCE` may require color decompression.

<a id="barrier-free-access"></a>

### Common layouts and initial access

Since there must be no pending commands or cache flush operations between `ExecuteCommandLists` boundaries, buffers MAY be initially accessed in an `ExecuteCommandLists` scope without a Barrier.  Likewise, texture subresources may also be initially accessed without a barrier under the following conditions:

- The subresource layout is compatible with the access type
- Any necessary compression metadata has been initialized

Texture subresources in layout `D3D12_BARRIER_LAYOUT_COMMON` or one of the queue-specific common layouts (e.g. `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COMMON`), with no potentially outstanding read or write operations, MAY be accessed in an `ExecuteCommandLists` command stream without a Barrier using any of the following access types:

- `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`
- `D3D12_BARRIER_ACCESS_COPY_DEST`

Additionally, a texture using a queue-specific common layout can use `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` without a barrier.

Buffers and Simultaneous-Access Textures (Textures created with the `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` flag) MAY be initially accessed in an `ExecuteCommandLists` command stream without a Barrier using any of the following access types:

- `D3D12_BARRIER_ACCESS_VERTEX_BUFFER`
- `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER`
- `D3D12_BARRIER_ACCESS_INDEX_BUFFER`
- `D3D12_BARRIER_ACCESS_RENDER_TARGET`
- `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`
- `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`
- `D3D12_BARRIER_ACCESS_STREAM_OUTPUT`
- `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`
- `D3D12_BARRIER_ACCESS_COPY_DEST`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`
- `D3D12_BARRIER_ACCESS_RESOLVE_DEST`
- `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE`
- `D3D12_BARRIER_ACCESS_PREDICATION`

Subsequent accesses MAY also be made without a barrier with no more than one write access type.  However, with the exception of `D3D12_BARRIER_ACCESS_RENDER_TARGET`, barriers MUST be used to flush sequential writes to the same resource.

These barrier-free access allowances do not authorize non-RTAS writes to [acceleration structure buffers](#asb-access). Non-RTAS reads remain governed by the rules above.

<a id="simultaneous-access"></a>

### Simultaneous access

The GPU is allowed to reorder commands or execute them concurrently if there are no intervening barriers. Any subresources accessed by two or more commands in the same queue without an intervening barrier or completion of an `ExecuteCommandLists` scope are potentially being accessed simultaneously. Likewise, any subresources accessed by operations in two or more concurrently running command queues are being accessed simultaneously.

D3D12 provides a `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` flag to declare a resource as supporting concurrent read operations along with up to one write operation without the need for an intervening barrier.

Buffers are implicitly simultaneous-access and have no layout. Simultaneous-access textures have an immutable layout. Neither requires a layout transition. This means that barriers are only needed to mitigate read-after-write, write-after-read, and write-after-write hazards. If a write operation is independent of a set of read operations, then there are no hazards. Unfortunately, due to how many GPUs manage resource caches, concurrent write operations to seemingly non-overlapping regions of the same subresource may still result in data corruption without a barrier. Therefore, buffers and simultaneous-access textures may be accessed by any number of read operations and up to one write operation concurrently as long as the read regions do not intersect the write regions.

Note that accessing simultaneous-access textures is generally much slower than standard texture accesses. Also note that simultaneous-access textures have some important usage limitations. For more information on this, see [`D3D12_RESOURCE_FLAGS`](resources.md#resource-flags).

<a id="self-copy"></a>

To [copy within one texture subresource](resource-operations.md#copy-self-and-alias), use a common layout and nonoverlapping regions.

<a id="barrier-groups"></a>

### Barrier structures and groups

<a id="d3d12_barrier_subresource_range"></a>

#### D3D12_BARRIER_SUBRESOURCE_RANGE

```cpp
typedef struct D3D12_BARRIER_SUBRESOURCE_RANGE
{
    UINT IndexOrFirstMipLevel;
    UINT NumMipLevels;
    UINT FirstArraySlice;
    UINT NumArraySlices;
    UINT FirstPlane;
    UINT NumPlanes;
} D3D12_BARRIER_SUBRESOURCE_RANGE;
```

| Members                |                                                                                                                                                                       |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `IndexOrFirstMipLevel` | Subresource Index (If `NumMipLevels` is zero) or index of first mip level in the range. May be `0xffffffff` if used as subresource index to specify all subresources. |
| `NumMipLevels`         | Number of mip levels in the range, or zero to indicate `IndexOrFirstMipLevel` is a subresource index.                                                                 |
| `FirstArraySlice`      | Index of first array slice in the range. Ignored if `NumMipLevels` is zero.                                                                                           |
| `NumArraySlices`       | Number of array slices in the range. Ignored if `NumMipLevels` is zero.                                                                                               |
| `FirstPlane`           | First plane slice in the range.  Ignored if `NumMipLevels` is zero.                                                                                                   |
| `NumPlanes`            | Number of plane slices in the range.  Ignored if `NumMipLevels` is zero.                                                                                              |

A selected texture subresource index must exist, unless ALL_SUBRESOURCES is used. In range form, the selected mip, array and plane intervals must lie within the resource's corresponding dimensions.

<a id="d3d12_global_barrier"></a>

#### D3D12_GLOBAL_BARRIER

```cpp
typedef struct D3D12_GLOBAL_BARRIER
{
    D3D12_BARRIER_SYNC SyncBefore;
    D3D12_BARRIER_SYNC SyncAfter;
    D3D12_BARRIER_ACCESS AccessBefore;
    D3D12_BARRIER_ACCESS AccessAfter;
} D3D12_GLOBAL_BARRIER;
```

| Member         |                                                                                                                                                                                                              |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SyncBefore`   | Synchronization scope bits of all preceding GPU work that must be completed before executing the barrier. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.                             |
| `SyncAfter`    | Synchronization scope bits of all subsequent GPU work that must wait until the barrier execution is finished. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.                         |
| `AccessBefore` | Access bits corresponding with any relevant resource usage since the preceding barrier or the start of `ExecuteCommandLists` scope. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits. |
| `AccessAfter`  | Access bits corresponding with any relevant resource usage after the barrier completes. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits.                                             |

For an ordinary global `Barrier`, `AccessBefore = D3D12_BARRIER_ACCESS_COMMON` requires `AccessAfter = D3D12_BARRIER_ACCESS_COMMON`.

<a id="d3d12_texture_barrier_flags"></a>

#### D3D12_TEXTURE_BARRIER_FLAGS

```cpp
typedef enum D3D12_TEXTURE_BARRIER_FLAGS
{
    D3D12_TEXTURE_BARRIER_FLAG_NONE = 0x0,
    D3D12_TEXTURE_BARRIER_FLAG_DISCARD = 0x1,
} D3D12_TEXTURE_BARRIER_FLAGS;
```

##### D3D12_TEXTURE_BARRIER_FLAG_DISCARD

`D3D12_TEXTURE_BARRIER_FLAG_DISCARD` can only be used when `LayoutBefore` is `D3D12_BARRIER_LAYOUT_UNDEFINED`.  Typically, this is used to initialize compression metadata as part of a barrier that activates an aliased resource.

When `D3D12_TEXTURE_BARRIER_FLAG_DISCARD` is specified, `LayoutAfter` may be any valid layout appropriate for the resource and barrier command list type.  As such, applications can discard-initialize a subresource directly into the layout needed for subsequent access, without barrier layout restriction.

<a id="d3d12_texture_barrier"></a>

#### D3D12_TEXTURE_BARRIER

```cpp
typedef struct D3D12_TEXTURE_BARRIER
{
    D3D12_BARRIER_SYNC SyncBefore;
    D3D12_BARRIER_SYNC SyncAfter;
    D3D12_BARRIER_ACCESS AccessBefore;
    D3D12_BARRIER_ACCESS AccessAfter;
    D3D12_BARRIER_LAYOUT LayoutBefore;
    D3D12_BARRIER_LAYOUT LayoutAfter;
    ID3D12Resource *pResource;
    D3D12_BARRIER_SUBRESOURCE_RANGE Subresources;
    D3D12_TEXTURE_BARRIER_FLAGS Flags;
} D3D12_TEXTURE_BARRIER;
```

| Member         |                                                                                                                                                                                                 |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SyncBefore`   | Synchronization scope bits of all preceding GPU work that must be completed before executing the barrier. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.                |
| `SyncAfter`    | Synchronization scope bits of all subsequent GPU work that must wait until the barrier execution is finished. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.            |
| `AccessBefore` | Access bits corresponding with resource usage since the preceding barrier or the start of `ExecuteCommandLists` scope. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits. |
| `AccessAfter`  | Access bits corresponding with resource usage after the barrier completes. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits.                                             |
| `LayoutBefore` | Layout of texture preceding the barrier execution.                                                                                                                                              |
| `LayoutAfter`  | Layout of texture upon completion of barrier execution.                                                                                                                                         |
| `pResource`    | Pointer to the texture resource used by the barrier.                                                                                                                                         |
| `Subresources` | Range of texture subresources being barriered.                                                                                                                                                  |
| `Flags`        | Optional flags values.                                                                                                                                                                          |

<a id="d3d12_buffer_barrier"></a>

#### D3D12_BUFFER_BARRIER

```cpp
typedef struct D3D12_BUFFER_BARRIER
{
    D3D12_BARRIER_SYNC SyncBefore;
    D3D12_BARRIER_SYNC SyncAfter;
    D3D12_BARRIER_ACCESS AccessBefore;
    D3D12_BARRIER_ACCESS AccessAfter;
    ID3D12Resource *pResource;
    UINT64 Offset;
    UINT64 Size;
} D3D12_BUFFER_BARRIER;
```

| Member         |                                                                                                                                                                                                 |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SyncBefore`   | Synchronization scope bits of all preceding GPU work that must be completed before executing the barrier. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.                |
| `SyncAfter`    | Synchronization scope bits of all subsequent GPU work that must wait until the barrier execution is finished. Can be a bitwise-or combination of multiple `D3D12_BARRIER_SYNC` bits.            |
| `AccessBefore` | Access bits corresponding with resource usage since the preceding barrier or the start of `ExecuteCommandLists` scope. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits. |
| `AccessAfter`  | Access bits corresponding with resource usage after the barrier completes. Can be a bitwise-or combination of multiple `D3D12_BARRIER_ACCESS` bits.                                             |
| `pResource`    | Pointer to the buffer resource used by the barrier.                                                                                                                                              |
| `Offset`       | Offset value must be `0`.                                                                                                                                                                       |
| `Size`         | Size must either be `UINT64_MAX` or the size of the buffer in bytes.                                                                                                                            |

<a id="d3d12_barrier_group"></a>

#### D3D12_BARRIER_GROUP

```cpp
typedef struct D3D12_BARRIER_GROUP
{
    D3D12_BARRIER_TYPE Type;
    UINT32 NumBarriers;
    union
    {
        const D3D12_GLOBAL_BARRIER *pGlobalBarriers;
        const D3D12_TEXTURE_BARRIER *pTextureBarriers;
        const D3D12_BUFFER_BARRIER *pBufferBarriers;
    };
} D3D12_BARRIER_GROUP;
```

[`Type`](#d3d12_barrier_type) selects the corresponding pointer in the union, and `NumBarriers` is the number of barriers in that array.

For a nonzero barrier count, the selected group array must be valid. A zero group count is valid and specifies no barriers. A group with zero barriers contributes no barrier work.

### Barrier ordering

Barriers are queued in forward order (API-call order, barrier-group-index, barrier-array-index).  Multiple barriers on the same subresource must function as though the barriers complete in queued order.

Queued Barriers with matching `SyncAfter` scopes that potentially write to the same memory must complete all writes in queued order.  This is necessary to avoid data races on barriers that support resource aliasing.  For example a barrier that 'deactivates' a resource must flush any caches before another barrier that 'activates' a different resource on the same memory, possible clearing metadata.

Enhanced and legacy barriers recorded inside a render pass must obey the [render pass dependency restrictions](#render-pass-barriers).

#### Sequential barriers

Any barrier subsequent to another barrier on the same subresource in the same `ExecuteCommandLists` scope must use a `SyncBefore` value that fully-contains the preceding barrier `SyncAfter` scope bits.

To provide well-defined barrier ordering, sequential, adjacent barriers on the same subresource with no intervening commands behave as though all `SyncBefore` and `SyncAfter` bits are bitwise combined.

<a id="enhanced-split-barriers"></a>

### Enhanced split barriers

#### Resource split barriers using `D3D12_BARRIER_SYNC_SPLIT`

A split barrier separates the beginning and completion of a resource transition between two points in a command stream, even across `ExecuteCommandLists` boundaries.  Drivers may complete the required layout transitions and cache flushes any time between the start and end of a split barrier.

Enhanced Barrier APIs allow SPLIT synchronization.  Split barriers are represented by a pair of barriers where the initial barrier uses a `D3D12_BARRIER_SYNC_SPLIT` `SyncAfter` value, and the final barrier uses a `D3D12_BARRIER_SYNC_SPLIT` `SyncBefore` value. The application must not combine `D3D12_BARRIER_SYNC_SPLIT` with other synchronization bits.

Split barrier pairs must use identical `LayoutBefore`, `LayoutAfter`, `AccessBefore`, and `AccessAfter` values for both the initial and final barriers.

The two halves identify the same resource and subresources. No intervening GPU access or unrelated barrier may use a subresource with a pending split transition.

```c++
// BEGIN split from compute shader UAV to pixel shader SRV
splitBarrierBegin.SyncBefore = D3D12_BARRIER_SYNC_COMPUTE_SHADING;
splitBarrierBegin.SyncAfter = D3D12_BARRIER_SYNC_SPLIT;
splitBarrierBegin.AccessBefore = D3D12_BARRIER_ACCESS_UNORDERED_ACCESS;
splitBarrierBegin.AccessAfter = D3D12_BARRIER_ACCESS_SHADER_RESOURCE;
splitBarrierBegin.LayoutBefore = D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS;
splitBarrierBegin.LayoutAfter = D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE;

// END split from compute shader UAV to pixel shader SRV
splitBarrierEnd.SyncBefore = D3D12_BARRIER_SYNC_SPLIT;
splitBarrierEnd.SyncAfter = D3D12_BARRIER_SYNC_PIXEL_SHADING;
splitBarrierEnd.AccessBefore = D3D12_BARRIER_ACCESS_UNORDERED_ACCESS;
splitBarrierEnd.AccessAfter = D3D12_BARRIER_ACCESS_SHADER_RESOURCE;
splitBarrierEnd.LayoutBefore = D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS;
splitBarrierEnd.LayoutAfter = D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE;
```

Split barriers across `ExecuteCommandLists` boundaries are allowed.  In this case all `AccessBefore` and `AccessAfter` values are effectively ignored since the `ExecuteCommandLists` boundaries take care of any cache flushing.  Essentially, cross-`ExecuteCommandLists` split barriers are layout-only barriers.  Therefore, splitting a buffer barrier or a simultaneous-access texture barrier across `ExecuteCommandLists` boundaries serves no purpose.  An unmatched BEGIN or END split barrier on a buffer or simultaneous-access texture in a given `ExecuteCommandLists` scope is effectively unused and the Debug Layer produces a warning.

To [split a global barrier](#split-dependencies), use `SignalBarrier` and `WaitBarrier` with a command list scoped fence. `D3D12_BARRIER_SYNC_SPLIT` requires a resource to track completion.

<a id="enhanced-aliasing"></a>

### Aliasing and metadata initialization

Enhanced Barrier APIs do not explicitly provide native Aliasing Barrier transitions at the API-level.  Instead, enhanced Barrier APIs support the necessary synchronization, layout transitions and memory access needed for safe reuse of aliased memory.

For each "before resource":

- If needed: Wait for all accesses to complete.
  - Not needed if the access occurred in a different `ExecuteCommandLists` scope.
- If needed: Flush writes.
- If needed: Transition to layout compatible with subsequent use of the resource memory.
  - This spec does not define compatible layouts between aliased resources.
- Barriers may set `AccessAfter` to `D3D12_BARRIER_ACCESS_NO_ACCESS` to indicate the subresource is being 'deactivated'
  - On some drivers, this may reduce cache burden.
  - The subresource is inaccessible until 'activated' using a barrier with `D3D12_BARRIER_ACCESS_NO_ACCESS` set in `AccessBefore`.

For each "after resource":

- If needed: Wait for all "before resource" accesses to complete.
- If needed: Specify desired layout.
  - Use `LayoutBefore` of `D3D12_BARRIER_LAYOUT_UNDEFINED` to avoid modifying memory as part of the barrier.
- If needed: Perform a full-subresource discard using `D3D12_TEXTURE_BARRIER_FLAG_DISCARD`.
  - Must not use this flag if any of the "before resource" barriers transition layout or flush memory writes.
- If needed: Set `AccessBefore` to `D3D12_BARRIER_ACCESS_NO_ACCESS` to 'activate' a subresource previously 'deactivated' in the same `ExecuteCommandLists` scope.

Note that each of these is tagged as 'If needed'.  There are aliasing scenarios where resource aliasing can be accomplished without any barriers at all.  For example: all "before" and "after" resources are buffers (thus no layout), and accesses to all "before" resources occurred in a separate `ExecuteCommandLists` scope than all "after" resources.

Successive `ExecuteCommandLists` calls on the same queue provide the required ordering. Across queues, the application must establish a fence dependency.

Since barriers on different subresources have no guaranteed order, care must be taken to avoid combining barriers that potentially modify the same memory. This includes Layout transitions and barriers using `D3D12_TEXTURE_BARRIER_FLAG_DISCARD`.

Possible but not expected to be common: If aliased memory write flushes were needed on any "before resources", then use a separate Discard/Clear/Copy to initialize "after resource" memory rather than using the `D3D12_TEXTURE_BARRIER_FLAG_DISCARD` flag.

The reserved resource [mapping operations](resources.md#update-tile-mappings) change page backing, not resource contents. See [shared tile compatibility and mapping-local metadata](resources.md#tiled-data-compatibility).

Newly placed or aliased texture resources may have compression metadata that requires initialization before use. This also applies to reserved textures with newly updated tile mappings.

Enhanced Barriers support an option to Discard as part of a barrier.  Barrier layout transitions from `D3D12_BARRIER_LAYOUT_UNDEFINED` to any potentially-compressed layout (e.g. `D3D12_BARRIER_LAYOUT_RENDER_TARGET`, `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE`, `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS`) MUST initialize compression metadata when `D3D12_TEXTURE_BARRIER_FLAG_DISCARD` is present in the `D3D12_TEXTURE_BARRIER::Flags` member.

In addition to render target and depth/stencil resources, there are similar UAV texture compression optimizations supported by enhanced barriers.

<a id="heap-access"></a>

### Upload and readback access

Upload and readback heap resources are buffers and thus have no layout.

Resources in `D3D12_HEAP_TYPE_UPLOAD` heaps are limited to the following access types. This limit does not apply to [`D3D12_HEAP_TYPE_GPU_UPLOAD`](resources.md#gpu-upload) heaps.

- `D3D12_BARRIER_ACCESS_VERTEX_BUFFER`
- `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER`
- `D3D12_BARRIER_ACCESS_INDEX_BUFFER`
- `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`
- `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`
- `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` [^1]

[^1]: `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` is available only on devices that support Sampler Feedback.

Readback Heap resources can be written to either by Copy or Resolve operations (Resolve only supported on devices that also support Sampler Feedback).  As such, Readback Heap resources may require barriers to manage write-after-write hazards.

Readback Heap resources support the following accesses:

- `D3D12_BARRIER_ACCESS_COPY_DEST`
- `D3D12_BARRIER_ACCESS_RESOLVE_DEST` [^2]

[^2]: `D3D12_BARRIER_ACCESS_RESOLVE_DEST` MUST be available on hardware that supports Sampler Feedback.

<a id="queue-compatibility"></a>

### Queue compatibility

#### Queue/layout compatibility

Resource layouts must be compatible with the queue using them:

`D3D12_COMMAND_LIST_TYPE_DIRECT`

- `D3D12_BARRIER_LAYOUT_COMMON`
- `D3D12_BARRIER_LAYOUT_GENERIC_READ`
- `D3D12_BARRIER_LAYOUT_RENDER_TARGET`
- `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS`
- `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE`
- `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_READ`
- `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE`
- `D3D12_BARRIER_LAYOUT_COPY_SOURCE`
- `D3D12_BARRIER_LAYOUT_COPY_DEST`
- `D3D12_BARRIER_LAYOUT_RESOLVE_SOURCE`
- `D3D12_BARRIER_LAYOUT_RESOLVE_DEST`
- `D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COMMON`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_UNORDERED_ACCESS`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_SOURCE`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_DEST`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE`

`D3D12_COMMAND_LIST_TYPE_COMPUTE`

- `D3D12_BARRIER_LAYOUT_COMMON`
- `D3D12_BARRIER_LAYOUT_GENERIC_READ`
- `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS`
- `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE`
- `D3D12_BARRIER_LAYOUT_COPY_SOURCE`
- `D3D12_BARRIER_LAYOUT_COPY_DEST`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COMMON`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_GENERIC_READ`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_UNORDERED_ACCESS`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_SHADER_RESOURCE`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_SOURCE`
- `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_DEST`
- `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE`

`D3D12_COMMAND_LIST_TYPE_COPY`

- `D3D12_BARRIER_LAYOUT_COMMON`

`D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`

- `D3D12_BARRIER_LAYOUT_COMMON`
- `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_READ`
- `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_WRITE`

`D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS`

- `D3D12_BARRIER_LAYOUT_COMMON`
- `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_READ`
- `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_WRITE`

`D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`

- `D3D12_BARRIER_LAYOUT_COMMON`
- `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_READ`
- `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_WRITE`

Compute queues may use `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE` without changing it (`LayoutBefore == LayoutAfter`). Only direct queues may transition a texture into or out of that layout.

#### Queue/access compatibility

Resource Accesses MUST be compatible with the type of Queue accessing the resource:

`D3D12_COMMAND_LIST_TYPE_DIRECT`

- `D3D12_BARRIER_ACCESS_VERTEX_BUFFER`
- `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER`
- `D3D12_BARRIER_ACCESS_INDEX_BUFFER`
- `D3D12_BARRIER_ACCESS_RENDER_TARGET`
- `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`
- `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE`
- `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`
- `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`
- `D3D12_BARRIER_ACCESS_STREAM_OUTPUT`
- `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`
- `D3D12_BARRIER_ACCESS_COPY_DEST`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`
- `D3D12_BARRIER_ACCESS_RESOLVE_DEST`
- `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE`
- `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ`
- `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE`
- `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE`
- `D3D12_BARRIER_ACCESS_PREDICATION`

`D3D12_COMMAND_LIST_TYPE_COMPUTE`

- `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER`
- `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`
- `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`
- `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`
- `D3D12_BARRIER_ACCESS_COPY_DEST`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`
- `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ`
- `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE`
- `D3D12_BARRIER_ACCESS_PREDICATION`

`D3D12_COMMAND_LIST_TYPE_COPY`

- `D3D12_BARRIER_ACCESS_COPY_DEST`
- `D3D12_BARRIER_ACCESS_COPY_SOURCE`

`D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`

- `D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ`
- `D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE`
- `D3D12_BARRIER_ACCESS_COPY_DEST` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_ACCESS_PREDICATION` for the corresponding `SetPredication` operation

`D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS`

- `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ`
- `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE`
- `D3D12_BARRIER_ACCESS_COPY_DEST` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_ACCESS_PREDICATION` for the corresponding `SetPredication` operation

`D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`

- `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ`
- `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE`
- `D3D12_BARRIER_ACCESS_COPY_DEST` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_ACCESS_PREDICATION` for the corresponding `SetPredication` operation


#### Queue/synchronization compatibility

`D3D12_COMMAND_LIST_TYPE_DIRECT`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_DRAW`
- `D3D12_BARRIER_SYNC_INDEX_INPUT`
- `D3D12_BARRIER_SYNC_VERTEX_SHADING`
- `D3D12_BARRIER_SYNC_PIXEL_SHADING`
- `D3D12_BARRIER_SYNC_DEPTH_STENCIL`
- `D3D12_BARRIER_SYNC_RENDER_TARGET`
- `D3D12_BARRIER_SYNC_COMPUTE_SHADING`
- `D3D12_BARRIER_SYNC_RAYTRACING`
- `D3D12_BARRIER_SYNC_COPY`
- `D3D12_BARRIER_SYNC_RESOLVE`
- `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`
- `D3D12_BARRIER_SYNC_PREDICATION`
- `D3D12_BARRIER_SYNC_ALL_SHADING`
- `D3D12_BARRIER_SYNC_NON_PIXEL_SHADING`
- `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE`
- `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE`
- `D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO`
- `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW`
- `D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX`
- `D3D12_BARRIER_SYNC_SPLIT`

`D3D12_COMMAND_LIST_TYPE_COMPUTE`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_COMPUTE_SHADING`
- `D3D12_BARRIER_SYNC_RAYTRACING`
- `D3D12_BARRIER_SYNC_COPY`
- `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`
- `D3D12_BARRIER_SYNC_ALL_SHADING`
- `D3D12_BARRIER_SYNC_NON_PIXEL_SHADING`
- `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE`
- `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE`
- `D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO`
- `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW`
- `D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX`
- `D3D12_BARRIER_SYNC_SPLIT`

`D3D12_COMMAND_LIST_TYPE_COPY`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_COPY`
- `D3D12_BARRIER_SYNC_SPLIT`

`D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_VIDEO_DECODE`
- `D3D12_BARRIER_SYNC_SPLIT`
- `D3D12_BARRIER_SYNC_COPY` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_SYNC_PREDICATION` for the corresponding `SetPredication` operation

`D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_VIDEO_PROCESS`
- `D3D12_BARRIER_SYNC_SPLIT`
- `D3D12_BARRIER_SYNC_COPY` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_SYNC_PREDICATION` for the corresponding `SetPredication` operation

`D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE`

- `D3D12_BARRIER_SYNC_ALL`
- `D3D12_BARRIER_SYNC_VIDEO_ENCODE`
- `D3D12_BARRIER_SYNC_SPLIT`
- `D3D12_BARRIER_SYNC_COPY` for supported `WriteBufferImmediate`
- `D3D12_BARRIER_SYNC_PREDICATION` for the corresponding `SetPredication` operation

For video command lists, `D3D12_FEATURE_DATA_D3D12_OPTIONS3::WriteBufferImmediateSupportFlags` reports support for [`WriteBufferImmediate`](resource-operations.md#writebufferimmediate-contract).

#### Copy queues

Texture subresources used on Copy queues use `D3D12_BARRIER_LAYOUT_COMMON`.

Copy queues do not support layout transition Barriers, thus any subresources accessed in a Copy queue remain in the common layout at completion of the Copy queue `ExecuteCommandLists` scope.

<a id="layout-access-compatibility"></a>

### Layout/access compatibility

The following tables describe the Access types compatible with a given layout:

| `D3D12_BARRIER_LAYOUT_UNDEFINED`                                                  |
|-----------------------------------------------------------------------------------|
| Any access bits (only when BOTH `LayoutBefore` AND `LayoutAfter` are `UNDEFINED`) |
| `D3D12_BARRIER_ACCESS_NO_ACCESS`                                                  |

The `D3D12_BARRIER_LAYOUT_COMMON` table applies to textures without simultaneous access. For textures with an immutable layout, see [initial access](#barrier-free-access) and [simultaneous access](#simultaneous-access).

| `D3D12_BARRIER_LAYOUT_COMMON`          |
|----------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE` |
| `D3D12_BARRIER_ACCESS_COPY_DEST`       |
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`     |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COMMON` |
|--------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`         |
| `D3D12_BARRIER_ACCESS_COPY_DEST`           |
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`     |
| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`    |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COMMON` |
|---------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`          |
| `D3D12_BARRIER_ACCESS_COPY_DEST`            |
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`      |
| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`     |

| `D3D12_BARRIER_LAYOUT_GENERIC_READ`        |
|--------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`     |
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`         |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ` |
|--------------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`           |
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`               |
| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`        |
| `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE`       |
| `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE`            |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_GENERIC_READ` |
|---------------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`            |
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`                |

| `D3D12_BARRIER_LAYOUT_RENDER_TARGET` |
|--------------------------------------|
| `D3D12_BARRIER_ACCESS_RENDER_TARGET` |

| `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS` |
|-----------------------------------------|
| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_UNORDERED_ACCESS` |
|------------------------------------------------------|
| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`              |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_UNORDERED_ACCESS` |
|-------------------------------------------------------|
| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`               |

| `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE` |
|--------------------------------------------|
| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`  |
| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE` |

| `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_READ` |
|-------------------------------------------|
| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ` |

| `D3D12_BARRIER_LAYOUT_SHADER_RESOURCE` |
|----------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE` |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_SHADER_RESOURCE` |
|-----------------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`              |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_SHADER_RESOURCE` |
|------------------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`               |

| `D3D12_BARRIER_LAYOUT_COPY_SOURCE` |
|------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_SOURCE` |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_SOURCE` |
|-------------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`              |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_SOURCE` |
|--------------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`               |

| `D3D12_BARRIER_LAYOUT_COPY_DEST` |
|----------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_DEST` |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_COPY_DEST` |
|-----------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_DEST`              |

| `D3D12_BARRIER_LAYOUT_COMPUTE_QUEUE_COPY_DEST` |
|------------------------------------------------|
| `D3D12_BARRIER_ACCESS_COPY_DEST`               |

| `D3D12_BARRIER_LAYOUT_RESOLVE_SOURCE` |
|---------------------------------------|
| `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` |

| `D3D12_BARRIER_LAYOUT_RESOLVE_DEST` |
|-------------------------------------|
| `D3D12_BARRIER_ACCESS_RESOLVE_DEST` |

| `D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE` |
|--------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE` |

| `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_READ` |
|------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ` |

| `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_WRITE` |
|-------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE` |

| `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_READ` |
|-------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ` |

| `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_WRITE` |
|--------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE` |

| `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_READ` |
|------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ` |

| `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_WRITE` |
|-------------------------------------------|
| `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE` |

| `D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE` |
|------------------------------------------------------------------------------|
| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`                                       |
| `D3D12_BARRIER_ACCESS_COPY_SOURCE`                                           |
| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`                                    |
| `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE`                                   |
| `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE`                                        |

<a id="access-sync-compatibility"></a>

### Access/synchronization compatibility

For each access bit below, the application must specify at least one of the listed synchronization scopes on the same side of the barrier. This requirement does not apply on the side marked `D3D12_BARRIER_SYNC_SPLIT` in a [resource split barrier](#enhanced-split-barriers). The two [`D3D12_BARRIER_SYNC_NONE` pairings](#barrier-sync) for [local split dependencies](#split-dependencies) are exceptions to this requirement.

| `D3D12_BARRIER_ACCESS_COMMON`                    |
|--------------------------------------------------|
| Any valid sync bits                              |

| `D3D12_BARRIER_ACCESS_VERTEX_BUFFER` |
|--------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`             |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`  |
| `D3D12_BARRIER_SYNC_DRAW`            |
| `D3D12_BARRIER_SYNC_ALL_SHADING`     |

| `D3D12_BARRIER_ACCESS_CONSTANT_BUFFER` |
|----------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`               |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`    |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`     |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`   |
| `D3D12_BARRIER_SYNC_DRAW`              |
| `D3D12_BARRIER_SYNC_ALL_SHADING`       |

| `D3D12_BARRIER_ACCESS_INDEX_BUFFER` |
|-------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`            |
| `D3D12_BARRIER_SYNC_INDEX_INPUT`    |
| `D3D12_BARRIER_SYNC_DRAW`           |

| `D3D12_BARRIER_ACCESS_RENDER_TARGET` |
|--------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`             |
| `D3D12_BARRIER_SYNC_DRAW`            |
| `D3D12_BARRIER_SYNC_RENDER_TARGET`   |

| `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`                                    |
|----------------------------------------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                                                   |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`                                        |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`                                         |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`                                       |
| `D3D12_BARRIER_SYNC_DRAW`                                                  |
| `D3D12_BARRIER_SYNC_ALL_SHADING`                                           |
| `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW`                           |
| `D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO` |
| `D3D12_BARRIER_SYNC_RAYTRACING`                                            |
| `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE` |
| `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE` |
| `D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX` |

| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE` |
|--------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                   |
| `D3D12_BARRIER_SYNC_DRAW`                  |
| `D3D12_BARRIER_SYNC_DEPTH_STENCIL`         |

| `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ` |
|-------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                  |
| `D3D12_BARRIER_SYNC_DRAW`                 |
| `D3D12_BARRIER_SYNC_DEPTH_STENCIL`        |

| `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`                       |
|--------------------------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                                     |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`                          |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`                           |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`                         |
| `D3D12_BARRIER_SYNC_DRAW`                                    |
| `D3D12_BARRIER_SYNC_ALL_SHADING`                             |
| `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE` |
| `D3D12_BARRIER_SYNC_RAYTRACING`                              |
| `D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX` |

| `D3D12_BARRIER_ACCESS_STREAM_OUTPUT` |
|--------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`             |
| `D3D12_BARRIER_SYNC_VERTEX_SHADING`  |
| `D3D12_BARRIER_SYNC_DRAW`            |
| `D3D12_BARRIER_SYNC_ALL_SHADING`     |

| `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT` |
|------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                 |
| `D3D12_BARRIER_SYNC_EXECUTE_INDIRECT`    |

| `D3D12_BARRIER_ACCESS_PREDICATION` |
|------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`           |
| `D3D12_BARRIER_SYNC_PREDICATION`   |

| `D3D12_BARRIER_ACCESS_COPY_DEST` |
|----------------------------------|
| `D3D12_BARRIER_SYNC_ALL`         |
| `D3D12_BARRIER_SYNC_COPY`        |

| `D3D12_BARRIER_ACCESS_COPY_SOURCE` |
|------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`           |
| `D3D12_BARRIER_SYNC_COPY`          |

| `D3D12_BARRIER_ACCESS_RESOLVE_DEST` |
|-------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`            |
| `D3D12_BARRIER_SYNC_RESOLVE`        |

| `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` |
|---------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`              |
| `D3D12_BARRIER_SYNC_RESOLVE`          |

| `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ`              |
|----------------------------------------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                                                   |
| `D3D12_BARRIER_SYNC_COMPUTE_SHADING`                                       |
| `D3D12_BARRIER_SYNC_RAYTRACING`                                            |
| `D3D12_BARRIER_SYNC_ALL_SHADING`                                           |
| `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE`               |
| `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE`                |
| `D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO` |

| `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE` |
|----------------------------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                                       |
| `D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE`   |
| `D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE`    |

| `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE` |
|--------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                   |
| `D3D12_BARRIER_SYNC_PIXEL_SHADING`         |
| `D3D12_BARRIER_SYNC_ALL_SHADING`           |

| `D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ` |
|------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                 |
| `D3D12_BARRIER_SYNC_VIDEO_DECODE`        |

| `D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE` |
|-------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                  |
| `D3D12_BARRIER_SYNC_VIDEO_DECODE`         |

| `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ` |
|-------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                  |
| `D3D12_BARRIER_SYNC_VIDEO_PROCESS`        |

| `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE` |
|--------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                   |
| `D3D12_BARRIER_SYNC_VIDEO_PROCESS`         |

| `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ` |
|------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                 |
| `D3D12_BARRIER_SYNC_VIDEO_ENCODE`        |

| `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE` |
|-------------------------------------------|
| `D3D12_BARRIER_SYNC_ALL`                  |
| `D3D12_BARRIER_SYNC_VIDEO_ENCODE`         |

| `D3D12_BARRIER_ACCESS_NO_ACCESS` |
|----------------------------------|
| Any valid sync bits              |

An [aggregate scope](#aggregate-scopes) that contains a listed scope also satisfies the requirement. An aggregate does not grant access types unsupported by the queue or resource.

<a id="enhanced-commands"></a>

### Enhanced barrier commands

<a id="requirements-and-results"></a>
<a id="requirements-and-results-1"></a>
<a id="requirements-and-results-2"></a>
<a id="requirements-and-results-3"></a>

The `Barrier` methods report [deferred recording errors](execution.md#lifecycle-driver-errors) through `Close`.

<a id="enhanced-barrier"></a>

#### ID3D12GraphicsCommandList7::Barrier

##### Declaration

```cpp
void Barrier(
    UINT32 NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups);
```

##### Behavior

Adds a collection of barriers into a graphics command list recording.

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

<a id="decode-enhanced-barrier"></a>

#### ID3D12VideoDecodeCommandList3::Barrier

##### Declaration

```cpp
void Barrier(
    UINT32 NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups);
```

##### Behavior

Adds a collection of barriers into a video decode command list recording.

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

<a id="process-enhanced-barrier"></a>

#### ID3D12VideoProcessCommandList3::Barrier

##### Declaration

```cpp
void Barrier(
    UINT32 NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups);
```

##### Behavior

Adds a collection of barriers into a video process command list recording.

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

<a id="encode-enhanced-barrier"></a>

#### ID3D12VideoEncodeCommandList3::Barrier

##### Declaration

```cpp
void Barrier(
    UINT32 NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups);
```

##### Behavior

Adds a collection of barriers into a video encode command list recording.

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

<a id="fence-barrier-commands"></a>

### Fence barrier commands

A command list can record `SignalBarrier` and `WaitBarrier` only if the [feature query](devices-and-capabilities.md#d3d12-feature-data-fence-barriers) reports a tier other than `D3D12_FENCE_BARRIERS_TIER_NOT_SUPPORTED` for its node and command list type. See [graphics command lists](execution.md#list-types-queries) and [video command lists](execution.md#video-list-types) for the list types that can record them.

| Signal method | Wait method |
| --- | --- |
| <a id="id3d12graphicscommandlist11-signalbarrier"></a>[`ID3D12GraphicsCommandList11::SignalBarrier`](#signal-barrier) | <a id="id3d12graphicscommandlist11-waitbarrier"></a>[`ID3D12GraphicsCommandList11::WaitBarrier`](#wait-barrier) |
| <a id="id3d12videodecodecommandlist4-signalbarrier"></a>[`ID3D12VideoDecodeCommandList4::SignalBarrier`](#signal-barrier) | <a id="id3d12videodecodecommandlist4-waitbarrier"></a>[`ID3D12VideoDecodeCommandList4::WaitBarrier`](#wait-barrier) |
| <a id="id3d12videoprocesscommandlist4-signalbarrier"></a>[`ID3D12VideoProcessCommandList4::SignalBarrier`](#signal-barrier) | <a id="id3d12videoprocesscommandlist4-waitbarrier"></a>[`ID3D12VideoProcessCommandList4::WaitBarrier`](#wait-barrier) |
| <a id="id3d12videoencodecommandlist5-signalbarrier"></a>[`ID3D12VideoEncodeCommandList5::SignalBarrier`](#signal-barrier) | <a id="id3d12videoencodecommandlist5-waitbarrier"></a>[`ID3D12VideoEncodeCommandList5::WaitBarrier`](#wait-barrier) |

See [fence creation and eligibility](execution.md#fence-flags) and [barrier structures and groups](#barrier-groups).

| Fence signaled by `SignalBarrier` | Tier 1 consumer |
| --- | --- |
| [Command list scoped](execution.md#command-list-scoped-fences) (without `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`) | [`WaitBarrier`](#wait-barrier) in the same `ExecuteCommandLists` submission, including a [local split dependency](#split-dependencies), or in another submission if the application guarantees the wait condition is already satisfied before the GPU executes the wait. |
| With [`D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`](execution.md#allow-queue-and-cpu-sync) | A [queue wait](execution.md#queue-waits) or CPU notification for [one](execution.md#id3d12fenceseteventoncompletion) or [multiple fences](execution.md#multiple-fence-completion). Tier 1 `WaitBarrier` cannot wait on this fence. See [external dependencies](#external-dependencies). |

Both commands are [unpredicated](counters-queries-and-predication.md#predication-operation-matrix). In an open direct command list render pass, both must satisfy the [pass dependency restrictions](#render-pass-barriers).

Recording failures are reported through `Close` on the owning graphics or video command list interface, following [deferred recording error rules](execution.md#lifecycle-driver-errors).

<a id="access-and-producer-order"></a>

#### Ordering signals on a fence

The application must order successive `SignalBarrier` operations on the same fence so that each signal completes before the next. The next signal barrier or an intervening barrier must resolve the preceding signal's outstanding synchronization scopes.

<a id="split-dependencies"></a>

#### Local split dependencies using a fence

Within a single [`ExecuteCommandLists`](execution.md#execute-command-lists) scope, a `SignalBarrier` and a dependent `WaitBarrier` on a [command list scoped fence](execution.md#command-list-scoped-fences) allow barrier processing to overlap independent work. An outstanding local split barrier dependency must be completed by a `WaitBarrier` with matching fence/value pairs before its dependent operations.

To initiate a split barrier using a command list scoped fence, a `SignalBarrier` operation specifies any layout transition and access after bits, setting `SyncAfter` to `D3D12_BARRIER_SYNC_NONE` since the barrier is not expected to block subsequent command processing other than a dependent `WaitBarrier`. The values of `AccessBefore` and `AccessAfter` reflect the before and after accesses upon completion of the dependent `WaitBarrier`.

The split barrier is terminated by a dependent `WaitBarrier`, satisfied when the initiating `SignalBarrier` completes texture layout transition and cache flush. The terminating `WaitBarrier` typically sets `SyncBefore` to `D3D12_BARRIER_SYNC_NONE` since it only needs to sync with the fence condition. For texture barriers, `LayoutBefore` and `LayoutAfter` are set to `D3D12_BARRIER_LAYOUT_UNDEFINED` since all the layout transitions are completed by the time the fence is signaled. The values of `AccessBefore` and `AccessAfter` must match those of the initiating `SignalBarrier` to properly invalidate any relevant caches.

Fence barriers using a command list scoped fence are the only way to split global barriers. [Classic split barriers](#enhanced-split-barriers) require drivers to set aside storage in resource memory to track completion state. Thus, global barriers cannot be split using `D3D12_BARRIER_SYNC_SPLIT` since no resource is provided.

<a id="fence-barrier-layouts"></a>

#### Texture transitions with fence barriers

`SignalBarrier` is still a normal barrier operation, and the transitioning subresource can still be accessed in the `ExecuteCommandLists` scope based on the `AccessAfter` bits used in the barrier. This includes write operations so long as the resource is simultaneous-access and no external dependent accesses write to the resource. However, consecutive layout transitioning `SignalBarrier` operations with no intervening `WaitBarrier` on a given texture subresource in a single `ExecuteCommandLists` scope are invalid since they risk racing with external dependent accesses.

Consecutive layout transitioning `WaitBarrier` operations with no intervening `SignalBarrier` on a given texture subresource in a single `ExecuteCommandLists` scope are invalid. Such a scenario would imply concurrent write operations to the same subresource, which is not supported.

If a wait barrier on a texture subresource corresponds to a preceding signal barrier, `LayoutBefore` on the wait barrier must match the `LayoutAfter` from the signal barrier or be set to `D3D12_BARRIER_LAYOUT_UNDEFINED`. For a memory-access-only wait, set both layouts to [`D3D12_BARRIER_LAYOUT_UNDEFINED`](#d3d12_barrier_layout_undefined).

<a id="external-dependencies"></a>

#### External dependencies

At Tier 1, use a [queue wait](execution.md#queue-waits) on a fence that supports queue synchronization if another queue's signal may still be pending. At Tier 2, `WaitBarrier` can itself wait for that signal on a fence created with both `D3D12_FENCE_FLAG_ALLOW_COMMAND_LIST_BARRIERS` and `D3D12_FENCE_FLAG_ALLOW_QUEUE_AND_CPU_SYNC`.

Resource caches on the GPU are required to be coherent at the start of `ExecuteCommandLists` workloads, and completion of `ExecuteCommandLists` guarantees that all caches are flushed to main memory. However, with fence barriers it is possible to represent dependencies that do not benefit from this coherency guarantee.

It is expected that all caches are coherent across all COMPUTE and DIRECT queues on the same device. However, CPU/GPU dependencies or cross-queue dependencies involving other queue types such as COPY and VIDEO queues may require full cache flush or invalidation.

For these external dependencies, the application must set `D3D12_BARRIER_ACCESS_GLOBAL` in `AccessAfter` for a `SignalBarrier` or in `AccessBefore` for a `WaitBarrier` to guarantee data coherency. For [CPU/GPU synchronization](#no-access-exception), `D3D12_BARRIER_ACCESS_NO_ACCESS` is permitted when there are no writes to flush or no caches to invalidate.

Unnecessary cache flushes and cache invalidation can be costly. Cross-queue dependencies specifically between COMPUTE and DIRECT queues on the same device should avoid using the `D3D12_BARRIER_ACCESS_GLOBAL` bit to avoid unneeded overhead.

<a id="signal-barrier"></a>

#### SignalBarrier

##### Declaration

```cpp
void SignalBarrier(
    UINT NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups,
    ID3D12Fence *pFence,
    UINT64 FenceValue
);
```

##### Behavior

`SignalBarrier` executes the provided barriers, signalling a fence after all barrier transactions have fully completed.

The [target fence](execution.md#fence-flags) must be writable and enabled for command list barriers. [Read-only status fences](execution.md#status-fences) cannot be signaled.

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

`pFence`

[in] Fence to signal upon completion of barriers.

`FenceValue`

[in] Fence value to signal.

<a id="wait-barrier"></a>

#### WaitBarrier

##### Declaration

```cpp
void WaitBarrier(
    UINT NumBarrierGroups,
    const D3D12_BARRIER_GROUP *pBarrierGroups,
    UINT NumFences,
    ID3D12Fence * const *ppFences,
    const UINT64 *pFenceValues
);
```

##### Behavior

`WaitBarrier` waits for the full set of fence/value pairs to be satisfied, then executes the provided barrier operations.

At Tier 1, each `ppFences[i]` must be a [command list scoped fence](execution.md#command-list-scoped-fences). At Tier 2, `WaitBarrier` also accepts fences enabled for [queue and CPU synchronization](execution.md#allow-queue-and-cpu-sync). See [external dependencies](#external-dependencies).

##### Parameters

`NumBarrierGroups`

[in] Number of barrier groups pointed to by `pBarrierGroups`.

[`pBarrierGroups`](#d3d12_barrier_group)

[in] Pointer to an array of `D3D12_BARRIER_GROUP` objects.

`NumFences`

[in] Number of fence/value pairs.

`ppFences`

[in] Pointer to an array of `ID3D12Fence` pointers of size `NumFences`.

`pFenceValues`

[in] Array of `NumFences` values. Each `ppFences[i]` must reach or exceed `pFenceValues[i]`.

<a id="legacy-barriers"></a>

## Legacy resource barriers

<a id="legacy-resource-states"></a>

### Legacy resource state model

At any given time, a [subresource](resources.md#subresources) is in exactly one state, determined by the set of [`D3D12_RESOURCE_STATES`](#legacy-states) flags.

The resource state usage bits that are used to describe a resource state are divided into read-only and read/write states. The reference topic for the [`D3D12_RESOURCE_STATES`](#legacy-states) indicates the read/write access level for each bit in the enumeration.

At most, only one read/write bit can be set in a subresource's state. If a write bit is set, then no read-only bit may be set in that state. If no write bit is set, then any number of read bits may be set.

**Historical note**: This model conflates persistent state (texture layouts) with transient state (cache coherency, pipeline synchronization). It is a poor match for GPU hardware and it is recommended to use [enhanced barriers](#enhanced-barriers) instead.

<a id="legacy-promotion-and-decay"></a>

#### Common state promotion and decay

Resources can only be "promoted" out of `D3D12_RESOURCE_STATE_COMMON`. Similarly, resources will only "decay" to `D3D12_RESOURCE_STATE_COMMON`.

Promotion and decay are attempts to model the fact that texture layouts are persistent state, while other parts of the state model are transient. For example, a texture subresource in `COMMON` can be promoted to `PIXEL_SHADER_RESOURCE` for a shader read and decay back to `COMMON` when the GPU finishes the `ExecuteCommandLists` call. With [enhanced barriers](#barrier-free-access), the same read can use `D3D12_BARRIER_LAYOUT_COMMON` throughout. Only the access changes.

<a id="legacy-common-state-promotion"></a>

##### Common state promotion

All buffer resources as well as textures with the `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` flag set are implicitly promoted from `D3D12_RESOURCE_STATE_COMMON` to the relevant state on first GPU access, including `GENERIC_READ` to cover any read scenario. Any resource in the `COMMON` state can be accessed as though it were in a single state with 1 WRITE flag, or 1 or more READ flags.

Resources can be promoted from the `COMMON` state based on the following table:

| State flag | Buffers and Simultaneous-Access Textures | Non-Simultaneous-Access Textures |
| --- | --- | --- |
| `VERTEX_AND_CONSTANT_BUFFER` | Yes | No |
| `INDEX_BUFFER` | Yes | No |
| `RENDER_TARGET` | Yes | No |
| `UNORDERED_ACCESS` | Yes | No |
| `DEPTH_WRITE` | No\* | No |
| `DEPTH_READ` | No\* | No |
| `NON_PIXEL_SHADER_RESOURCE` | Yes | Yes |
| `PIXEL_SHADER_RESOURCE` | Yes | Yes |
| `STREAM_OUT` | Yes | No |
| `INDIRECT_ARGUMENT` | Yes | No |
| `COPY_DEST` | Yes | Yes |
| `COPY_SOURCE` | Yes | Yes |
| `RESOLVE_DEST` | Yes | No |
| `RESOLVE_SOURCE` | Yes | No |
| `PREDICATION` | Yes | No |

\*Depth-stencil resources must be non-simultaneous-access textures and thus can never be implicitly promoted.

When this access occurs the promotion acts like an implicit resource barrier. For subsequent accesses, resource barriers will be required to change the resource state if necessary. Note that promotion from one promoted read state into multiple read state is valid, but this is not the case for write states. For example, if a resource in the common state is promoted to `PIXEL_SHADER_RESOURCE` in a Draw call, it can still be promoted to `NON_PIXEL_SHADER_RESOURCE` | `PIXEL_SHADER_RESOURCE` in another Draw call. However, if it is used in a write operation, such as a copy destination, a resource state transition barrier from the combined promoted read states, here `NON_PIXEL_SHADER_RESOURCE` | `PIXEL_SHADER_RESOURCE`, to `COPY_DEST` is needed. Similarly, if promoted from `COMMON` to `COPY_DEST`, a barrier is still required to transition from `COPY_DEST` to `RENDER_TARGET`.

Note that common state promotion is "free" in that there is no need for the GPU to perform any synchronization waits. The promotion represents the fact that resources in the `COMMON` state should not require additional GPU work or driver tracking to support certain accesses.

<a id="legacy-state-decay"></a>

##### State decay to COMMON

The flip-side of common state promotion is decay back to `D3D12_RESOURCE_STATE_COMMON`. Resources that meet certain requirements are considered to be stateless and effectively return to the common state when the GPU finishes execution of an [`ExecuteCommandLists`](execution.md#execute-command-lists) operation. Decay does not occur between command lists executed together in the same `ExecuteCommandLists` call.

The following resources will decay when an [`ExecuteCommandLists`](execution.md#execute-command-lists) operation is completed on the GPU:

- Resources being accessed on a Copy queue, *or*
- Buffer resources on any queue type, *or*
- Texture resources on any queue type that have the `D3D12_RESOURCE_FLAG_ALLOW_SIMULTANEOUS_ACCESS` flag set, *or*
- Any resource implicitly promoted to a read-only state.

Like common state promotion, the decay is free in that no additional synchronization is needed. Combining common state promotion and decay can help to eliminate many unnecessary [`ResourceBarrier`](#legacy-resource-barrier) transitions. In some cases, this can provide significant performance improvements.

Buffers and Simultaneous-Access resources will decay to the common state regardless of whether they were explicitly transitioned using resource barriers or implicitly promoted.

Promotion and decay do not transition a fixed legacy raytracing acceleration structure out of its required state and do not override the UPLOAD or READBACK heap usage restrictions.

##### Explicit transitions from COMMON

When recording explicit [**ResourceBarrier**](#legacy-resource-barrier) transitions on resources in the common state, it is correct to use either `D3D12_RESOURCE_STATE_COMMON` or any promotable state as the `StateBefore` value in the `D3D12_RESOURCE_TRANSITION_BARRIER` structure. This allows traditional state management that ignores automatic decay of buffers and simultaneous-access textures. This may not be desirable though, as avoiding transition **ResourceBarrier** calls with resources known to be in the common state can significantly improve performance. Resource barriers can be expensive. They are designed to force cache flushes, memory layout changes and other synchronization that may not be necessary for resources already in the common state. A command list that uses a resource barrier from a non-common state to another non-common state on a resource currently in the common state can introduce a lot of unneeded overhead.

<a id="legacy-states"></a>

### D3D12_RESOURCE_STATES

<a id="d3d12-resource-states"></a>

```cpp
typedef enum D3D12_RESOURCE_STATES
{
    D3D12_RESOURCE_STATE_COMMON = 0,

    D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER = 0x00001,
    D3D12_RESOURCE_STATE_INDEX_BUFFER = 0x00002,
    D3D12_RESOURCE_STATE_RENDER_TARGET = 0x00004,
    D3D12_RESOURCE_STATE_UNORDERED_ACCESS = 0x00008,
    D3D12_RESOURCE_STATE_DEPTH_WRITE = 0x00010,
    D3D12_RESOURCE_STATE_DEPTH_READ = 0x00020,
    D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE = 0x00040,
    D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE = 0x00080,
    D3D12_RESOURCE_STATE_STREAM_OUT = 0x00100,
    D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT = 0x00200,
    D3D12_RESOURCE_STATE_COPY_DEST = 0x00400,
    D3D12_RESOURCE_STATE_COPY_SOURCE = 0x00800,
    D3D12_RESOURCE_STATE_RESOLVE_DEST = 0x01000,
    D3D12_RESOURCE_STATE_RESOLVE_SOURCE = 0x02000,
    D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE = 0x400000,
    D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE = 0x1000000,

    D3D12_RESOURCE_STATE_RESERVED_INTERNAL_8000 = 0x8000,
    D3D12_RESOURCE_STATE_RESERVED_INTERNAL_4000 = 0x4000,
    D3D12_RESOURCE_STATE_RESERVED_INTERNAL_100000 = 0x100000,
    D3D12_RESOURCE_STATE_RESERVED_INTERNAL_40000000 = 0x40000000,
    D3D12_RESOURCE_STATE_RESERVED_INTERNAL_80000000 = 0x80000000,

    D3D12_RESOURCE_STATE_GENERIC_READ =
        /*D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER*/ 0x0001 |
        /*D3D12_RESOURCE_STATE_INDEX_BUFFER*/               0x0002 |
        /*D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE*/  0x0040 |
        /*D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE*/      0x0080 |
        /*D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT*/          0x0200 |
        /*D3D12_RESOURCE_STATE_COPY_SOURCE*/                0x0800,

    D3D12_RESOURCE_STATE_ALL_SHADER_RESOURCE =
        /*D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE*/ 0x40 |
        /*D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE*/     0x80,

    D3D12_RESOURCE_STATE_PRESENT                = 0,
    D3D12_RESOURCE_STATE_PREDICATION            = /*D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT*/ 0x0200,

    D3D12_RESOURCE_STATE_VIDEO_DECODE_READ          = 0x00010000,
    D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE         = 0x00020000,
    D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ         = 0x00040000,
    D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE        = 0x00080000,
    D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ          = 0x00200000,
    D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE         = 0x00800000,

} D3D12_RESOURCE_STATES;
```

#### D3D12_RESOURCE_STATE_COMMON

A subresource in `COMMON` can be used without an explicit transition if its first GPU access qualifies for [implicit promotion](#legacy-common-state-promotion). On a copy queue, promotion covers all supported uses.

When a resource passes from a direct or compute queue to a copy queue, or vice versa, it must be in `COMMON` before the receiving queue uses it. [State decay](#legacy-state-decay) can satisfy this requirement. Switching between direct and compute queues does not require `COMMON`.

A CPU-accessible texture must be in `COMMON` before the CPU reads or writes it. Buffers have no such requirement.

#### D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER

A subresource must be in this state when it is accessed by the GPU as a vertex buffer or constant buffer. This is a read-only state.

#### D3D12_RESOURCE_STATE_INDEX_BUFFER

A subresource must be in this state when it is accessed by the 3D pipeline as an index buffer. This is a read-only state.

#### D3D12_RESOURCE_STATE_RENDER_TARGET

The resource is used as a render target. A subresource must be in this state when it is rendered to, or when it is cleared with [ID3D12GraphicsCommandList::ClearRenderTargetView](resource-operations.md#clearrendertargetview).

`D3D12_RESOURCE_STATE_RENDER_TARGET` is a write state and cannot be combined with other state flags.

<a id="d3d12_resource_state_unordered_access"></a>

#### D3D12_RESOURCE_STATE_UNORDERED_ACCESS

The resource is used for unordered access. A subresource must be in this state when it is accessed by the GPU via an unordered access view, including when a shader writes to a [sampler feedback map](common-shader-internals.md#sampler-feedback). A subresource must also be in this state when it is cleared with [ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint](resource-operations.md#clearunorderedaccessviewuint) or [ID3D12GraphicsCommandList::ClearUnorderedAccessViewFloat](resource-operations.md#clearunorderedaccessviewfloat). The [matrix conversion](#resource-operation-barriers) destination buffer must be in this state. This is a read/write state.

#### D3D12_RESOURCE_STATE_DEPTH_WRITE

`D3D12_RESOURCE_STATE_DEPTH_WRITE` is mutually exclusive with other states. For [ClearDepthStencilView](resource-operations.md#cleardepthstencilview), the subresources for the aspects selected by [`ClearFlags`](resource-operations.md#d3d12-clear-flags) must be in this state. For draws, the application should use this state for a writable depth aspect when the [pipeline state](pipeline-state.md#d3d12-depth-stencil-desc) enables depth writes.

#### D3D12_RESOURCE_STATE_DEPTH_READ

The application should use `D3D12_RESOURCE_STATE_DEPTH_READ` for a read-only depth/stencil aspect or for depth when the [pipeline state](pipeline-state.md#d3d12-depth-stencil-desc) disables depth writes. It can be combined with other read states such as `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`. To test an aspect and read it through a shader resource view in the same draw, the application must make that aspect [read-only in the depth/stencil view](output-merger.md#read-only-depth-stencil). Using this state for an aspect written by a draw or clear is invalid.

#### D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE

The resource is used with a shader other than the pixel shader or as the source buffer for [matrix conversion](#resource-operation-barriers). A subresource must be in this state before being read by any stage (except for the pixel shader stage) via a shader resource view. You can still use the resource in a pixel shader with this flag as long as it also has the flag `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE` set. This is a read-only state.

#### D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE

The resource is used with a pixel shader. A subresource must be in this state before being read by the pixel shader via a shader resource view. This is a read-only state.

#### D3D12_RESOURCE_STATE_STREAM_OUT

The resource is used with stream output. A subresource must be in this state when it is accessed by the 3D pipeline as a stream-out target. This is a write-only state.

#### D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT

The [argument buffer and any count buffer](indirect-execution.md#argument-initialization) used by [ExecuteIndirect](indirect-execution.md#executeindirect) must be in this state. This is a read-only state.

#### D3D12_RESOURCE_STATE_COPY_DEST

A subresource must be in this state when it is the destination of a copy or blt operation. This is a write-only state.

#### D3D12_RESOURCE_STATE_COPY_SOURCE

A subresource must be in this state when it is the source of a copy or blt operation. This is a read-only state.

#### D3D12_RESOURCE_STATE_RESOLVE_DEST

The resource is used as the destination in a resolve operation. For [sampler feedback transcoding](resource-operations.md#feedback-transcoding), the destination is the opaque map when encoding and the decoded output when decoding. [In-place decompression](resource-operations.md#regional-resolve-support) uses `D3D12_RESOURCE_STATE_RESOLVE_SOURCE` instead.

#### D3D12_RESOURCE_STATE_RESOLVE_SOURCE

The resource is used as the source in a resolve operation. For [sampler feedback transcoding](resource-operations.md#feedback-transcoding), the source is the opaque map when decoding and the decoded input when encoding.

#### D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE

When a buffer is created with this as its initial state, it indicates that the resource is a raytracing acceleration structure, for use in [ID3D12GraphicsCommandList4::BuildRaytracingAccelerationStructure](acceleration-structures.md#buildraytracingaccelerationstructure), [ID3D12GraphicsCommandList4::CopyRaytracingAccelerationStructure](acceleration-structures.md#copyraytracingaccelerationstructure), or [ID3D12Device::CreateShaderResourceView](binding.md#id3d12device-createshaderresourceview) for the [`D3D12_SRV_DIMENSION_RAYTRACING_ACCELERATION_STRUCTURE`](binding.md#d3d12-srv-dimension) dimension.

A resource to be used for the `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE` state must be created in that state, and then never transitioned out of it. Nor may a resource that was created not in that state be transitioned into it. For more info, see [Acceleration structure storage and lifetime](acceleration-structures.md#storage-and-lifetime).

#### D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE

A [shading rate image](pixel-shaders.md#vrs) must be in this read-only state when a draw executes with the image bound.

#### D3D12_RESOURCE_STATE_GENERIC_READ

`D3D12_RESOURCE_STATE_GENERIC_READ` is a logically OR'd combination of other read-state bits. Resources in `D3D12_HEAP_TYPE_UPLOAD` heaps must be created in this state and remain in it. This restriction does not apply to [`D3D12_HEAP_TYPE_GPU_UPLOAD`](resources.md#gpu-upload) heaps. Your application should generally avoid transitioning to `D3D12_RESOURCE_STATE_GENERIC_READ` when possible, since that can result in premature cache flushes, or resource layout changes (for example, compress/decompress), causing unnecessary pipeline stalls. You should instead transition resources only to the actually-used states.

#### D3D12_RESOURCE_STATE_ALL_SHADER_RESOURCE

Equivalent to `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE | D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`.

#### D3D12_RESOURCE_STATE_PRESENT

Synonymous with `D3D12_RESOURCE_STATE_COMMON`.

#### D3D12_RESOURCE_STATE_PREDICATION

The resource is used for [Predication](counters-queries-and-predication.md#predication).

#### D3D12_RESOURCE_STATE_VIDEO_DECODE_READ

The resource is used as a source in a decode operation. Examples include reading the compressed bitstream and reading from decode references.

#### D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE

The resource is used as a destination in the decode operation. This state is used for decode output and histograms.

#### D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ

The resource is used to read video data during video processing.

#### D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE

The resource is used to write video data during video processing.

#### D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ

The resource is used as the source in an encode operation. This state is used for the input and reference of motion estimation.

#### D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE

This resource is used as the destination in an encode operation. This state is used for the destination texture of a resolve motion vector heap operation.

<a id="legacy-initial-state"></a>

### Initial state, presentation and discard

The legacy creation and usage restrictions for `UPLOAD` and `READBACK` heaps also apply to buffers used with enhanced barriers. See [resource creation](resources.md#creation-contracts).

Before a back buffer is presented, it must be in the `D3D12_RESOURCE_STATE_COMMON` state. Note, the resource state `D3D12_RESOURCE_STATE_PRESENT` is a synonym for `D3D12_RESOURCE_STATE_COMMON`, and they both have a value of 0. If [**IDXGISwapChain::Present**](https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nf-dxgi-idxgiswapchain-present) (or [**IDXGISwapChain1::Present1**](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgiswapchain1-present1)) is called on a resource that is not currently in this state, a debug layer warning is emitted.

See [ID3D12GraphicsCommandList::DiscardResource](resource-operations.md#discardresource) for the legacy state requirements on direct and compute command lists.

<a id="legacy-barrier-types"></a>

### Legacy barrier descriptions

There are three types of resource barriers:

- **Transition barrier**. A transition barrier indicates that a set of subresources transition between different usages. A [`D3D12_RESOURCE_TRANSITION_BARRIER`](#legacy-barrier-types) structure is used to specify the subresource that is transitioning as well as the *before* and *after* states of the subresource.

    The debug layer checks that subresource transitions in a command list are consistent with previous transitions in the same command list. The debug layer further tracks subresource state to find other errors however this validation is conservative and not exhaustive.

    Note that you can use the `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES` flag to specify that all subresources within a resource are being transitioned.

- **Aliasing barrier**. An aliasing barrier indicates a transition between usages of two different resources which have overlapping mappings into the same heap. This applies to both reserved and placed resources. A [`D3D12_RESOURCE_ALIASING_BARRIER`](#legacy-barrier-types) structure is used to specify both the *before* resource and the *after* resource.

    Note that one or both resources can be NULL, which indicates that any overlapping resource could cause aliasing. For more information about using tiled resources, see [Tiled resources](resources.md#tiled-resources).
- **Unordered access view (UAV) barrier**. A UAV barrier indicates that all read or write UAV accesses to a particular resource must complete before any future read or write UAV accesses to that same resource can begin. Except that it's not necessary for an app to put a UAV barrier between two draw or dispatch calls that only *read* from a UAV. Also, it's not necessary to put a UAV barrier between two draw or dispatch calls that write to the same UAV if the application knows that it is safe to execute the UAV access in any order. A [`D3D12_RESOURCE_UAV_BARRIER`](#legacy-barrier-types) structure is used to specify the UAV resource to which the barrier applies. The application can specify NULL for the barrier's UAV, which indicates that any UAV access could require the barrier.

#### D3D12_RESOURCE_BARRIER_TYPE

```cpp
typedef enum D3D12_RESOURCE_BARRIER_TYPE
{
    D3D12_RESOURCE_BARRIER_TYPE_TRANSITION,
    D3D12_RESOURCE_BARRIER_TYPE_ALIASING,
    D3D12_RESOURCE_BARRIER_TYPE_UAV,
} D3D12_RESOURCE_BARRIER_TYPE;
```

#### D3D12_RESOURCE_TRANSITION_BARRIER

```cpp
typedef struct D3D12_RESOURCE_TRANSITION_BARRIER
{
    ID3D12Resource* pResource;
    UINT Subresource;
    D3D12_RESOURCE_STATES StateBefore;
    D3D12_RESOURCE_STATES StateAfter;
} D3D12_RESOURCE_TRANSITION_BARRIER;
```

For transitions out of `DEPTH_READ` or `DEPTH_WRITE`, see [Sample positions during transitions](#transition-sample-positions).

#### D3D12_RESOURCE_ALIASING_BARRIER

```cpp
typedef struct D3D12_RESOURCE_ALIASING_BARRIER
{
    ID3D12Resource* pResourceBefore;
    ID3D12Resource* pResourceAfter;
} D3D12_RESOURCE_ALIASING_BARRIER;
```

Neither `pResourceBefore` nor `pResourceAfter` may refer to a committed resource. If both refer to placed resources, the resources must occupy overlapping byte ranges in the same heap.

#### D3D12_RESOURCE_UAV_BARRIER

```cpp
typedef struct D3D12_RESOURCE_UAV_BARRIER
{
    ID3D12Resource* pResource;
} D3D12_RESOURCE_UAV_BARRIER;
```

If `pResource` is non-null, the resource must have been created with `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS`.

Video command lists do not support UAV barriers.

#### D3D12_RESOURCE_BARRIER_FLAGS

```cpp
typedef enum D3D12_RESOURCE_BARRIER_FLAGS
{
    D3D12_RESOURCE_BARRIER_FLAG_NONE       = 0x0,
    D3D12_RESOURCE_BARRIER_FLAG_BEGIN_ONLY = 0x1,
    D3D12_RESOURCE_BARRIER_FLAG_END_ONLY   = 0x2,
} D3D12_RESOURCE_BARRIER_FLAGS;
```

#### D3D12_RESOURCE_BARRIER

```cpp
typedef struct D3D12_RESOURCE_BARRIER
{
    D3D12_RESOURCE_BARRIER_TYPE    Type;
    D3D12_RESOURCE_BARRIER_FLAGS    Flags;

    union
    {
        D3D12_RESOURCE_TRANSITION_BARRIER Transition;
        D3D12_RESOURCE_ALIASING_BARRIER   Aliasing;
        D3D12_RESOURCE_UAV_BARRIER        UAV;
    };
} D3D12_RESOURCE_BARRIER;
```

```cpp
const UINT D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES = 0xffffffff;
```

When [**ResourceBarrier**](#legacy-resource-barrier) is called with an array of resource barrier descriptions, the API behaves as if it was called once for each element, in the order in which they were supplied.

`Type` selects the union member. A transition requires a non-null resource and either a valid subresource index or `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES`. The before and after states must differ and must be valid for the resource and queue. Specify exactly one of `NONE`, `BEGIN_ONLY` or `END_ONLY` for a transition. UAV and aliasing barriers require `NONE`.

Direct and compute queues support the resource states for their respective operations. Use `COMMON` as described above when transferring resources to or from a copy queue. Video decode, process and encode states apply only to their corresponding video queues.

<a id="legacy-split-barriers"></a>

### Legacy split barriers

A resource transition barrier with the `D3D12_RESOURCE_BARRIER_FLAG_BEGIN_ONLY` flag begins a split barrier and the transition barrier is said to be pending. While the barrier is pending the (sub)resource cannot be read or written by the GPU. The only legal transition barrier that can be applied to a (sub)resource with a pending barrier is one with the same *before* and *after* states and the `D3D12_RESOURCE_BARRIER_FLAG_END_ONLY` flag, which barrier completes the pending transition.

Split barriers provide hints to the GPU that a resource in state *A* will next be used in state *B* sometime later. This gives the GPU the option to optimize the transition workload, possibly reducing or eliminating execution stalls. Issuing the end-only barrier guarantees that all GPU transition work is finished before moving onto the next command.

Using split barriers can help to improve performance, especially in multi-engine scenarios or where resources are read/write transitioned sparsely throughout one or more command lists.

<a id="legacy-aliasing"></a>

### Legacy aliasing and data inheritance

For successive submissions on the same queue, the synchronization definition of `ExecuteCommandLists` is equivalent to an aliasing barrier. Therefore, applications may either insert an aliasing barrier between reusing physical memory, or ensure the two aliased usages of physical memory occurs in two separate calls to `ExecuteCommandLists`.

Placed resources enable the most data inheritance for textures, even with undefined memory layouts and compression metadata. To mimic the capabilities that shared committed resources enable, the application may locate two textures with identical resource properties at the same offset in a shared heap. The entire resource description must be identical, including the optimized clear value and type of resource creation method (placed vs. reserved). But, both resources may have had different initial transition barrier states.

Per-tile inheritance is now possible; but the opportunities are much more limited due to an inability to inherit compression metadata.

To inherit data, both resources must be in a compatible resource transition barrier state:

1. For buffers, simultaneous access textures, and cross-adapter textures, the resource transition state is not important and they are all "compatible".
2. For reserved textures, the resource transition barrier state must be in the common state.
3. For per-tile inheritance through `64KB_UNDEFINED_SWIZZLE` or `64KB_STANDARD_SWIZZLE`, the resource transition barrier state for the tile must be in the common state.
4. For all other textures, where the resource descriptions match exactly, the resource transition barrier state must either
    1. Be in the common state
    2. Be equal when the state has the same GPU-write flag in them

When supporting standard swizzle, buffers and textures may be aliased to the same memory and inherit data between them. The application can manipulate texels from the buffer representation, because the standard swizzle pattern describes how texels are laid out in memory. In other words, the CPU-visible swizzle pattern must also be GPU-visible from buffers, as well.

As an example, consider two placed resources as equivalent if the resources are at the same heap offset and have identical resource properties. Equivalent placed resources allow inheritance of the compression data when on a shared heap. Conversely, placed resource ***A*** is invalidated (and requires re-initialization) when a write occurs to a resource ***B*** that is *non-equivalent* and *overlaps* with ***A***. This example is valid, when **A** and **B** are textures with undefined layouts.

However, resources with more transparent layouts have more refined rules regarding initialization and invalidation.

1. Rather than requiring a full-resource clear or copy, each tile of a resource with `64KB_UNDEFINED_SWIZZLE` or `64KB_STANDARD_SWIZZLE` may be initialized individually using a single copy or clear operation that covers the tile.

2. Rather than experiencing an invalidation to the entire resource, resources with transparent layouts experience invalidations at 64KB tile granularities within their "resource data" regions. Transparent layouts include `64KB_UNDEFINED_SWIZZLE`, `64KB_STANDARD_SWIZZLE`, and `ROW_MAJOR`. Invalidations to a texture's metadata region, though, continue to invalidate the whole texture.

Example: An application can create a 2D render target texture array with 2 array slices, a single mip level, and the `64KB_UNDEFINED_SWIZZLE` layout. Assume the application understands each array slice occupies 100 64KB tiles. The application can forgo using array slice 0, and re-use that memory for either a ~6MB buffer, a ~6MB texture with undefined layout, etc. Going further, assume the application knew it no longer required the first tile of array slice 1. Then, the application could also locate a 64KB buffer there until rendering would again require the first tile of array slice 1. The application would have to do a full tile clear or copy in order to re-use the first tile with the texture array again.

<a id="legacy-commands"></a>

### Legacy barrier commands

<a id="requirements-and-results-4"></a>
<a id="requirements-and-results-5"></a>
<a id="requirements-and-results-6"></a>
<a id="requirements-and-results-7"></a>

The `ResourceBarrier` methods report [deferred recording errors](execution.md#lifecycle-driver-errors) through `Close`.

<a id="legacy-resource-barrier"></a>

#### ID3D12GraphicsCommandList::ResourceBarrier

##### Declaration

```cpp
void ResourceBarrier(
    UINT NumBarriers,
    const D3D12_RESOURCE_BARRIER* pBarriers);
```

##### Behavior

Notifies the driver that it needs to synchronize multiple accesses to resources.

##### Parameters

`NumBarriers`

[in] The number of submitted barrier descriptions.

[`pBarriers`](#d3d12_resource_barrier)

[in] Pointer to an array of barrier descriptions.

<a id="decode-resource-barrier"></a>

#### ID3D12VideoDecodeCommandList::ResourceBarrier

##### Declaration

```cpp
void ResourceBarrier(
    UINT NumBarriers,
    const D3D12_RESOURCE_BARRIER* pBarriers);
```

##### Behavior

Notifies the driver that it needs to synchronize multiple accesses to resources.

##### Parameters

`NumBarriers`

[in] The number of submitted barrier descriptions.

[`pBarriers`](#d3d12_resource_barrier)

[in] Pointer to an array of barrier descriptions.

<a id="process-resource-barrier"></a>

#### ID3D12VideoProcessCommandList::ResourceBarrier

##### Declaration

```cpp
void ResourceBarrier(
    UINT NumBarriers,
    const D3D12_RESOURCE_BARRIER* pBarriers);
```

##### Behavior

Notifies the driver that it needs to synchronize multiple accesses to resources.

##### Parameters

`NumBarriers`

[in] The number of submitted barrier descriptions.

[`pBarriers`](#d3d12_resource_barrier)

[in] Pointer to an array of barrier descriptions.

<a id="encode-resource-barrier"></a>

#### ID3D12VideoEncodeCommandList::ResourceBarrier

##### Declaration

```cpp
void ResourceBarrier(
    UINT NumBarriers,
    const D3D12_RESOURCE_BARRIER* pBarriers);
```

##### Behavior

Notifies the driver that it needs to synchronize multiple accesses to resources.

##### Parameters

`NumBarriers`

[in] The number of submitted barrier descriptions.

[`pBarriers`](#d3d12_resource_barrier)

[in] Pointer to an array of barrier descriptions.

## Operation-specific contracts

<a id="resource-operation-barriers"></a>

### Copy, clear, resolve and conversion barriers

With [enhanced barriers](#enhanced-barriers), use the [synchronization scope](#barrier-sync) and [access](#barrier-access) for the operation. The last column gives the corresponding [legacy resource state](#legacy-resource-states). A dash identifies an [asynchronous command](resource-operations.md#async-recording).

For each texture subresource, choose a [layout](#barrier-layout) that supports the [required access](#layout-access-compatibility) on the [executing queue](#queue-compatibility). The table lists the layouts named for each access. Other compatible layouts can also be used. [Simultaneous-access textures](#simultaneous-access) have an immutable layout. Buffers have no layout.

| Method | Enhanced barrier synchronization scope | Enhanced barrier access | Enhanced barrier layout | Legacy resource state |
|---|---|---|---|---|
| [`CopyBufferRegion`](resource-operations.md#copybufferregion) | `COPY` | `COPY_SOURCE` / `COPY_DEST` | Not applicable (buffers) | `COPY_SOURCE` / `COPY_DEST` |
| [`AtomicCopyBufferUINT`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint), [`AtomicCopyBufferUINT64`](resource-operations.md#id3d12graphicscommandlist1-atomiccopybufferuint64) | `COPY` | `COPY_SOURCE` / `COPY_DEST` | Not applicable (buffers) | `COPY_SOURCE` / `COPY_DEST` |
| [`CopyTextureRegion`](resource-operations.md#copytextureregion), [`CopyResource`](resource-operations.md#copyresource), [`CopyTiles`](resource-operations.md#copytiles) | `COPY` | `COPY_SOURCE` / `COPY_DEST` | `COPY_SOURCE` / `COPY_DEST` | `COPY_SOURCE` / `COPY_DEST` |
| [`CopyBufferRegions`](resource-operations.md#copybufferregions) | `COPY` | `COPY_SOURCE` / `COPY_DEST` | Not applicable (buffers) | — |
| [`CopyTextureRegions`](resource-operations.md#copytextureregions), [`CopyResources`](resource-operations.md#copyresources), [`CopyTilesAsync`](resource-operations.md#copytilesasync) | `COPY` | `COPY_SOURCE` / `COPY_DEST` | `COPY_SOURCE` / `COPY_DEST` | — |
| [`ClearTextureSubresources`](resource-operations.md#cleartexturesubresources) | `COPY` | `COPY_DEST` | `COPY_DEST` | — |
| [`WriteBufferImmediate`](resource-operations.md#id3d12graphicscommandlist2-writebufferimmediate) | `COPY` | `COPY_DEST` | Not applicable (buffers) | `COPY_DEST` |
| [`ResolveQueryData`](counters-queries-and-predication.md#graphics-resolvequerydata), result buffer | `COPY` | `COPY_DEST` | Not applicable (buffers) | `COPY_DEST` |
| [`FillBuffers`](resource-operations.md#fillbuffers), [`ResolveQueryDataAsync`](counters-queries-and-predication.md#resolvequerydataasync) | `COPY` | `COPY_DEST` | Not applicable (buffers) | — |
| [`ClearRenderTargetView`](resource-operations.md#clearrendertargetview) | `RENDER_TARGET` | `RENDER_TARGET` | `RENDER_TARGET` | `RENDER_TARGET` |
| [`ClearBoundRenderTargetViews`](resource-operations.md#clearboundrendertargetviews) | `RENDER_TARGET` | `RENDER_TARGET` | `RENDER_TARGET` | — |
| [`ClearDepthStencilView`](resource-operations.md#cleardepthstencilview), selected aspects | `DEPTH_STENCIL` | `DEPTH_STENCIL_WRITE` | `DEPTH_STENCIL_WRITE` | `DEPTH_WRITE` |
| [`ClearBoundDepthStencilView`](resource-operations.md#clearbounddepthstencilview), selected aspects | `DEPTH_STENCIL` | `DEPTH_STENCIL_WRITE` | `DEPTH_STENCIL_WRITE` | — |
| [`ClearUnorderedAccessViewFloat`](resource-operations.md#clearunorderedaccessviewfloat), [`ClearUnorderedAccessViewUint`](resource-operations.md#clearunorderedaccessviewuint) | `CLEAR_UNORDERED_ACCESS_VIEW` | `UNORDERED_ACCESS` | `UNORDERED_ACCESS` | `UNORDERED_ACCESS` |
| [`ResolveSubresource`](resource-operations.md#resolvesubresource), [`ResolveSubresourceRegion`](resource-operations.md#resolvesubresourceregion) | `RESOLVE` | `RESOLVE_SOURCE` / `RESOLVE_DEST` | `RESOLVE_SOURCE` / `RESOLVE_DEST` | `RESOLVE_SOURCE` / `RESOLVE_DEST` |
| [`ResolveSubresourceRegionAsync`](resource-operations.md#resolvesubresourceregionasync) | `RESOLVE` | `RESOLVE_SOURCE` / `RESOLVE_DEST` | `RESOLVE_SOURCE` / `RESOLVE_DEST` | — |
| [`ConvertLinearAlgebraMatrix`](resource-operations.md#convertlinearalgebramatrix) | [`CONVERT_LINEAR_ALGEBRA_MATRIX`](#matrix-conversion-sync) | `SHADER_RESOURCE` / `UNORDERED_ACCESS` | Not applicable (buffers) | `NON_PIXEL_SHADER_RESOURCE` / `UNORDERED_ACCESS` |

Paired entries list the source first and the destination second. The last four columns omit the prefixes `D3D12_BARRIER_SYNC_`, `D3D12_BARRIER_ACCESS_`, `D3D12_BARRIER_LAYOUT_` and `D3D12_RESOURCE_STATE_`, respectively. For `CopyTiles` and `CopyTilesAsync`, the copy direction determines which resource is the source and which is the destination.

On direct and compute queues, `COPY_SOURCE` and `COPY_DEST` access also permit the corresponding queue-specific copy layouts and [common layouts](#barrier-free-access). `COPY_SOURCE` additionally permits `GENERIC_READ` and its queue-specific variants. On a copy queue, textures must use `COMMON`.

With legacy barriers, eligible resources in `COMMON` can be [implicitly promoted](#legacy-promotion-and-decay) to `COPY_SOURCE` or `COPY_DEST`. The [`GENERIC_READ` state](#d3d12-resource-states) includes `COPY_SOURCE`.

UAV clears use `D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW`, not `D3D12_BARRIER_SYNC_COMPUTE_SHADING`. D3D12 does not guarantee [implicit ordering](resource-operations.md#uav-clear-values) between UAV clears or between UAV clears and other UAV accesses, including dispatches. See [barrier-free access](#barrier-free-access) and [barrier model interoperation](#model-interoperation) for when a barrier is required.

For [in-place decompression](resource-operations.md#regional-resolve-support), the source and destination specify the same subresource and region. Both `ResolveSubresourceRegion` and `ResolveSubresourceRegionAsync` require only `RESOLVE_SOURCE` access in this case.

For [`DiscardResource`](resource-operations.md#discard-access-requirements), the command list type and resource flags determine the requirements. On a direct command list, use `RENDER_TARGET` for render targets. For depth/stencil resources, use `DEPTH_STENCIL_WRITE` access and layout or the legacy `DEPTH_WRITE` state. On a compute command list, the resource must allow unordered access and use `UNORDERED_ACCESS`. These requirements do not apply to [video command lists](resource-operations.md#discard-commands).

### Work graphs

Command list processing does not proceed further until all records in the `DispatchGraph()` call have been submitted.  The GPU may still be executing the submitted work (and even work submitted beforehand) as subsequent commands on the command list are processed.  If an app wants to force completion a UAV barrier must be used (effectively a wait-for-idle) or other more nuanced synchronization mechanism must be used if available.

It is invalid for command lists that reference the same work graph backing memory to be submitted to multiple device queues such that they might run in parallel.  Behavior is undefined in this case.

See [backing memory](work-graphs.md#backing-memory), [work graph initialization](state-objects.md#d3d12_set_work_graph_flags), [graph dispatch inputs](work-graphs.md#dispatch-inputs), and [record completion and UAV handoff](work-graphs.md#producer---consumer-dataflow-through-uavs).

### Video operations

[Motion estimation and vector resolution](video-motion-estimation.md#motion-model) use opaque motion vector heaps, which are not `ID3D12Resource` barrier targets. Estimator reuse across queues additionally obeys its [object-specific exclusion](video-motion-estimation.md#motion-model).

Video extension [resource parameters](video-extension-commands.md#extension-resources) specify reads and writes for the reported decode, process or encode operation. Apply the access, layout and queue requirements for that operation. The command defines any additional dependencies and restrictions on aliasing, simultaneous access and CPU use.

Video encoding contributes these resource uses and dependencies:

- [Input/read and reconstruction/bitstream/metadata write uses](video-encoding.md#encoding-recording)
- [GPU input map resolve-before-encode dependencies](video-encoding-controls.md#family-texture-qpmap-dirtymap-motionvectors)
- [Subregion fence signals with completed byte intervals](video-encoding.md#source-s04-009). Early subregion availability is not whole-frame completion or availability of AV1 post-encode header values.
- [External downscale/mirrored-DPB dependencies](video-encoding-controls.md#family-lowerresolution-2pass)

<a id="render-pass-barriers"></a>

### Render pass dependencies

Access declarations made when [recording a render pass](output-merger.md#render-pass-recording) do not replace barrier or layout requirements.

An application may not use a barrier to consume writes
that occurred within the same render pass. This disallows certain
barriers, for example from `RENDER_TARGET` to `SHADER_RESOURCE` on the
currently-bound render target (and the debug layer will error to that
effect). But, that same barrier on a render target that was written
*outside* the current Render Pass is completely valid, as the writes
should have all completed ahead of the Render Pass even starting.

So as a (crucial) optimization, given a conformant workload, the UMD is
free to assume that the application is not depending on any writes
within a Render Pass, and thus it is free to automatically move any
barriers encountered in a Render Pass to the beginning of the Render
Pass, where they can be coalesced (and not interfere with any
tiling/binning operations). This should be valid, as all writes should
have been finished by the time the Render Pass starts.

Example non-conformant legacy barriers:

- `RENDER_TARGET`/`DEPTH_WRITE` to *any read state* on currently-bound
    RTVs/DSVs

- Any aliasing barrier

- UAV barriers

Example conformant legacy barriers:

- `UNORDERED_ACCESS` to `INDIRECT_ARGUMENT` (the UMD can assume the UAV
    writes occurred before the Render Pass)

- `COPY_DEST` to `PIXEL_SHADER_RESOURCE` (the UMD can assume that the
    copy occurred before the Render Pass started).

<a id="barrier-validation"></a>

## Validation and assertions

### Enhanced barrier validation

During command list recording, the initial layout, sync scope, and accessibility of a resource is indeterminate.  As such, the debug layer sets these to assumed values and reconciles these assumptions at the `ExecuteCommandLists` call-site phase.  Subsequent record-time validation builds on that initial assumption.

For barrier tracking, texture layout is the only transient property of resources that propagates from one `ExecuteCommandLists` call to the next.  When Synchronized Command Queue Execution is enabled, texture layout can be accurately resolved to enable validation of record-time layout assumptions.  This applies only to non-simultaneous-access texture resources.  Simultaneous-access textures use an opaque, immutable layout, and buffers have no layout.

For enhanced barriers, the debug layer tracks texture layout transitions, including those made by [fence barriers](#fence-barrier-layouts). For legacy resource barriers, it must also account for resource state promotion and decay.

The debug layer validates the following during `Barrier` calls:

- Underlying device supports enhanced barriers.
- Not bundle command list.
- Verify texture barrier `Subresources` match texture subresource bounds.
- Barrier type matches resource type.
- `LayoutBefore` and `AccessBefore` match known or assumed resource layout and access.
- `SyncBefore`, `AccessBefore` and `LayoutBefore` are compatible.
- `SyncAfter`, `AccessAfter` and `LayoutAfter` are compatible.
- End-split barriers match preceding Begin-split barriers.

The debug layer warns when `Barrier` is called with `NumBarrierGroups` equal to zero.

At `ExecuteCommandLists`, the debug layer warns about [unmatched split barriers](#enhanced-split-barriers) on buffers and simultaneous-access textures.

### Assertion behavior

For `AssertResourceAccess` and `AssertTextureLayout`, the debug layer tracks the resource as in use by the queue until the queue assertion finishes executing or, for a command list assertion, until the command list recording finishes executing on the GPU. Attempts to evict or destroy an in-use resource produce a debug layer error.

`AssertResourceAccess` checks resource creation flags and, for textures, layout. It does not check for missing synchronization or cache flushes.

`AssertTextureLayout` does nothing when `pResource` is a buffer resource.

<a id="debug-queue-assert-access"></a>

### Queue access assertions

[ID3D12DebugCommandQueue1::AssertResourceAccess](diagnostics.md#id3d12debugcommandqueue1-assertresourceaccess) triggers a debug layer error if the given resource does not support the asserted access at the moment the `AssertResourceAccess` begins execution on the command queue GPU timeline.

<a id="debug-queue-assert-layout"></a>

### Queue layout assertions

[ID3D12DebugCommandQueue1::AssertTextureLayout](diagnostics.md#id3d12debugcommandqueue1-asserttexturelayout) triggers a debug layer error if the given texture resource layout does not match the asserted layout at the moment the `AssertTextureLayout` begins execution on the command queue GPU timeline.

<a id="debug-list-assert-access"></a>

### Command list access assertions

[ID3D12DebugCommandList3::AssertResourceAccess](diagnostics.md#id3d12debugcommandlist3-assertresourceaccess) triggers a debug layer error if the given resource does not support the asserted access at the assertion's recorded position in the command stream, reconciling an unknown initial assumption when necessary.

<a id="debug-list-assert-layout"></a>

### Command list layout assertions

[ID3D12DebugCommandList3::AssertTextureLayout](diagnostics.md#id3d12debugcommandlist3-asserttexturelayout) triggers a debug layer error if the given texture resource layout does not match the asserted layout at the assertion's recorded position in the command stream, reconciling an unknown initial assumption when necessary.

<a id="model-interoperation"></a>

## Interoperation and driver translation

Interop between enhanced Barrier APIs and legacy `D3D12_RESOURCE_STATES` is supported.  However, mixing legacy and enhanced barriers on the same subresource can introduce extra performance overhead, especially when combined in the same `ExecuteCommandLists` scope. Therefore, it is strongly recommended that applications avoid mixing barrier types on the same subresource as much as possible.

Buffers and texture subresources assigned any legacy state (either via state promotion or `ResourceBarrier`) other than `D3D12_RESOURCE_STATE_COMMON` must be transitioned to `D3D12_RESOURCE_STATE_COMMON` before being referenced using an enhanced Barrier. Conversely, texture subresources with an enhanced layout must be placed by barrier into `D3D12_BARRIER_LAYOUT_COMMON`, with all preceding accesses finished and flushed, before being referenced by a legacy `ResourceBarrier`. Although simultaneous-access texture subresources are already immutably in `D3D12_BARRIER_LAYOUT_COMMON`, any preceding accesses must still be finished and flushed using a barrier. Similarly, buffer resources that do not have an explicit legacy state must finish and flush all preceding accesses before using in a legacy barrier (effectively placing the buffer in `D3D12_RESOURCE_STATE_COMMON`).

For buffers and simultaneous-access textures, [state decay](#legacy-state-decay) can satisfy the `D3D12_RESOURCE_STATE_COMMON` requirement between `ExecuteCommandLists` calls. A buffer created in `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE` never decays or transitions to `COMMON`.

Enhanced barriers distinguish acceleration structure [reads](#d3d12_barrier_access_raytracing_acceleration_structure_read) and [writes](#d3d12_barrier_access_raytracing_acceleration_structure_write). For legacy barriers, see the [fixed acceleration structure state](#d3d12_resource_state_raytracing_acceleration_structure) and [UAV barrier equivalence](#equivalent-legacy-uav-barriers).

### Initial legacy state and enhanced layout

Legacy D3D12 resource creation APIs require an initial state.  For texture resources, this initial state implies an initial layout according to the table in [Equivalent `D3D12_BARRIER_LAYOUT` for each `D3D12_RESOURCE_STATES` bit](#driver-translation).

For enhanced barrier interpretation, although legacy resource creation APIs specify an Initial State, buffers do not have a layout, and thus are treated as though they have an initial state of `D3D12_RESOURCE_STATE_COMMON`.  This includes Upload Heap and Readback Heap buffers, despite being documented as requiring `D3D12_RESOURCE_STATE_GENERIC_READ` and `D3D12_RESOURCE_STATE_COPY_DEST` respectively.  The exception to this is buffers intended to be used as raytracing acceleration structures.  See [Storage and lifetime](acceleration-structures.md#storage-and-lifetime) for how those buffers are identified and the [access restrictions](#asb-access) that apply to them.

Swap Chain textures are initially created in `D3D12_BARRIER_LAYOUT_COMMON`.

### Equivalent legacy UAV barriers

For ordinary shader UAV use, UAV barriers are synchronization barriers between preceding and subsequent shader execution scopes, with possible UAV cache flush.  A UAV barrier can be achieved using enhanced Barrier APIs by setting `SyncBefore` to the scope where the preceding UAV access occurred, and a `SyncAfter` to the scope where the subsequent UAV access is to be made.  `AccessBefore` and `AccessAfter` must both be `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`.  For a texture, the before and after layouts remain unchanged and must support the UAV access; this includes compatible queue-specific UAV layouts or immutable COMMON for simultaneous access textures.

UAV barriers synchronize shader UAV accesses, matrix conversion destination writes and raytracing acceleration structure accesses.  For a named buffer or NULL/global legacy UAV barrier in a graphics command list, the equivalent scopes and accesses are:

```c++
UAVBarrier.SyncBefore =
UAVBarrier.SyncAfter =
    D3D12_BARRIER_SYNC_ALL_SHADING |
    D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW |
    D3D12_BARRIER_SYNC_BUILD_RAYTRACING_ACCELERATION_STRUCTURE |
    D3D12_BARRIER_SYNC_COPY_RAYTRACING_ACCELERATION_STRUCTURE |
    D3D12_BARRIER_SYNC_EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO |
    D3D12_BARRIER_SYNC_CONVERT_LINEAR_ALGEBRA_MATRIX;

UAVBarrier.AccessBefore =
UAVBarrier.AccessAfter =
    D3D12_BARRIER_ACCESS_UNORDERED_ACCESS |
    D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE |
    D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ;
```

Applications using Enhanced Barriers natively can leave out the acceleration structure bits if they are not needed.

Legacy Resource Barriers support `NULL` UAV barriers.  These are equivalent to enhanced Barrier global barriers.

A named texture's legacy UAV barrier instead uses `D3D12_BARRIER_SYNC_ALL_SHADING | D3D12_BARRIER_SYNC_CLEAR_UNORDERED_ACCESS_VIEW` synchronization with `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS` on both sides and a compatible unchanged texture layout.

<a id="barrier-ddi-tables-and-legacy-ddi"></a>
<a id="driver-current-barrier-roles"></a>
<a id="current-legacy-and-enhanced-barrier-roles"></a>

### Barrier DDI tables

The command list tables `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124`, `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0117`, `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0117` and `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0117` use the following barrier DDIs:

- `pfnBarrier` uses [`PFND3D12DDI_BARRIER_0094`](#pfnd3d12ddi_barrier_0094) for [`Barrier`](#enhanced-commands).
- `pfnResourceBarrier` uses [`PFND3D12DDI_RESOURCEBARRIER_0022`](#pfnd3d12ddi_resourcebarrier_0022) for [`ResourceBarrier`](#legacy-commands).
- `pfnSignalBarrier` uses [`PFND3D12DDI_SIGNALBARRIER_0114`](#pfnd3d12ddi_signalbarrier_0114) for [`SignalBarrier`](#signal-barrier).
- `pfnWaitBarrier` uses [`PFND3D12DDI_WAITBARRIER_0114`](#pfnd3d12ddi_waitbarrier_0114) for [`WaitBarrier`](#wait-barrier).

The fence barrier entries are part of the 3D command list table starting at core DDI revision 0124 and the video command list tables starting at video feature version 48 (`D3D12DDI_FEATURE_VERSION_VIDEO_0117_0`). The runtime determines [fence barrier support](execution.md#ddi-fence-barrier-support) separately for each node and queue type.

On drivers that support enhanced barriers, the D3D12 runtime internally translates all `ResourceBarrier` calls to equivalent Enhanced Barriers at the driver interface.  Legacy barrier DDIs are never invoked on a driver supporting enhanced barriers.

Drivers without enhanced barrier support retain the [legacy `PFND3D12DDI_RESOURCEBARRIER_0022` DDI](#pfnd3d12ddi_resourcebarrier_0022).

<a id="driver-translation"></a>

### Legacy state translation tables

<a id="legacy-driver-layouts"></a>

A legacy texture transition can specify a [promotable state](#legacy-common-state-promotion) in `StateBefore` when the subresource is actually in `D3D12_RESOURCE_STATE_COMMON`. For the four driver-only `D3D12DDI_BARRIER_LAYOUT_LEGACY_*` values in the table, the driver must determine whether the texture is in the common layout or the layout specific to the indicated use.

| State bit                                                | Layout                                         |
|----------------------------------------------------------|------------------------------------------------|
| `D3D12_RESOURCE_STATE_COMMON`                            | `D3D12_BARRIER_LAYOUT_COMMON`                  |
| `D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER`                     | N/A                                            |
| `D3D12_RESOURCE_STATE_INDEX_BUFFER`                      | N/A                                            |
| `D3D12_RESOURCE_STATE_RENDER_TARGET`                     | `D3D12_BARRIER_LAYOUT_RENDER_TARGET`           |
| `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`                  | `D3D12_BARRIER_LAYOUT_UNORDERED_ACCESS`        |
| `D3D12_RESOURCE_STATE_DEPTH_WRITE`                       | `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE`     |
| `D3D12_RESOURCE_STATE_DEPTH_READ`                        | `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_READ`      |
| `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`         | `D3D12DDI_BARRIER_LAYOUT_LEGACY_SHADER_RESOURCE` |
| `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`             | `D3D12DDI_BARRIER_LAYOUT_LEGACY_PIXEL_SHADER_RESOURCE` |
| `D3D12_RESOURCE_STATE_STREAM_OUT`                        | N/A                                            |
| `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT`                 | N/A                                            |
| `D3D12_RESOURCE_STATE_PREDICATION`                       | N/A                                            |
| `D3D12_RESOURCE_STATE_COPY_DEST`                         | `D3D12DDI_BARRIER_LAYOUT_LEGACY_COPY_DEST`    |
| `D3D12_RESOURCE_STATE_COPY_SOURCE`                       | `D3D12DDI_BARRIER_LAYOUT_LEGACY_COPY_SOURCE`  |
| `D3D12_RESOURCE_STATE_RESOLVE_DEST`                      | `D3D12_BARRIER_LAYOUT_RESOLVE_DEST`            |
| `D3D12_RESOURCE_STATE_RESOLVE_SOURCE`                    | `D3D12_BARRIER_LAYOUT_RESOLVE_SOURCE`          |
| `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE` | N/A                                            |
| `D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE`               | `D3D12_BARRIER_LAYOUT_SHADING_RATE_SOURCE`     |
| `D3D12_RESOURCE_STATE_VIDEO_DECODE_READ` | `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE` | `D3D12_BARRIER_LAYOUT_VIDEO_DECODE_WRITE` |
| `D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ` | `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE` | `D3D12_BARRIER_LAYOUT_VIDEO_PROCESS_WRITE` |
| `D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ` | `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE` | `D3D12_BARRIER_LAYOUT_VIDEO_ENCODE_WRITE` |

When a texture state combines `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE` with other read bits, the runtime uses the public [`D3D12_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE`](#direct-queue-generic-read-compute-queue-accessible) layout. The DDI names `D3D12DDI_BARRIER_LAYOUT_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE` and `D3D12DDI_BARRIER_LAYOUT_LEGACY_DIRECT_QUEUE_GENERIC_READ_COMPUTE_QUEUE_ACCESSIBLE` denote the same value.

In the access and synchronization tables, `+` denotes bitwise OR.

| State bit                                                | Access bits                                                                 |
|----------------------------------------------------------|-----------------------------------------------------------------------------|
| `D3D12_RESOURCE_STATE_COMMON`                            | `D3D12_BARRIER_ACCESS_COMMON`                                               |
| `D3D12_RESOURCE_STATE_VERTEX_AND_CONSTANT_BUFFER` | `D3D12_BARRIER_ACCESS_VERTEX_BUFFER + D3D12_BARRIER_ACCESS_CONSTANT_BUFFER` |
| `D3D12_RESOURCE_STATE_INDEX_BUFFER`                      | `D3D12_BARRIER_ACCESS_INDEX_BUFFER`                                         |
| `D3D12_RESOURCE_STATE_RENDER_TARGET`                     | `D3D12_BARRIER_ACCESS_RENDER_TARGET`                                        |
| `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`                  | `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`                                     |
| `D3D12_RESOURCE_STATE_DEPTH_WRITE`                       | `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE`                                  |
| `D3D12_RESOURCE_STATE_DEPTH_READ`                        | `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`                                   |
| `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`         | `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`                                      |
| `D3D12_RESOURCE_STATE_PIXEL_SHADER_RESOURCE`             | `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`                                      |
| `D3D12_RESOURCE_STATE_STREAM_OUT`                        | `D3D12_BARRIER_ACCESS_STREAM_OUTPUT`                                        |
| `D3D12_RESOURCE_STATE_INDIRECT_ARGUMENT`                 | `D3D12_BARRIER_ACCESS_INDIRECT_ARGUMENT`                                    |
| `D3D12_RESOURCE_STATE_PREDICATION`                       | `D3D12_BARRIER_ACCESS_PREDICATION`                                          |
| `D3D12_RESOURCE_STATE_COPY_DEST`                         | `D3D12_BARRIER_ACCESS_COPY_DEST`                                            |
| `D3D12_RESOURCE_STATE_COPY_SOURCE`                       | `D3D12_BARRIER_ACCESS_COPY_SOURCE`                                          |
| `D3D12_RESOURCE_STATE_RESOLVE_DEST`                      | `D3D12_BARRIER_ACCESS_RESOLVE_DEST`                                         |
| `D3D12_RESOURCE_STATE_RESOLVE_SOURCE`                    | `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE`                                       |
| `D3D12_RESOURCE_STATE_RAYTRACING_ACCELERATION_STRUCTURE` | `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ` + `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE`                    |
| `D3D12_RESOURCE_STATE_SHADING_RATE_SOURCE`               | `D3D12_BARRIER_ACCESS_SHADING_RATE_SOURCE`                                  |
| `D3D12_RESOURCE_STATE_VIDEO_DECODE_READ` | `D3D12_BARRIER_ACCESS_VIDEO_DECODE_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_DECODE_WRITE` | `D3D12_BARRIER_ACCESS_VIDEO_DECODE_WRITE` |
| `D3D12_RESOURCE_STATE_VIDEO_PROCESS_READ` | `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_PROCESS_WRITE` | `D3D12_BARRIER_ACCESS_VIDEO_PROCESS_WRITE` |
| `D3D12_RESOURCE_STATE_VIDEO_ENCODE_READ` | `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_READ` |
| `D3D12_RESOURCE_STATE_VIDEO_ENCODE_WRITE` | `D3D12_BARRIER_ACCESS_VIDEO_ENCODE_WRITE` |

For non-simultaneous-access textures in `D3D12_BARRIER_LAYOUT_COMMON`, see [layout/access compatibility](#layout-access-compatibility). Simultaneous-access textures and buffers other than [acceleration structure buffers](acceleration-structures.md#storage-and-lifetime) support any access type except `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_WRITE`, `D3D12_BARRIER_ACCESS_DEPTH_STENCIL_READ`, `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_READ` and `D3D12_BARRIER_ACCESS_RAYTRACING_ACCELERATION_STRUCTURE_WRITE`, subject to resource, heap, queue and hazard restrictions.

The following table gives the synchronization scopes equivalent to each legacy state. In this table, state names have prefix `D3D12_RESOURCE_STATE_` and scope names have prefix `D3D12_BARRIER_SYNC_`.

| Legacy state | Resource kind | Equivalent synchronization |
|---|---|---|
| `COMMON` | Compatible resource | `ALL` |
| `VERTEX_AND_CONSTANT_BUFFER` | Buffer | `ALL_SHADING` |
| `INDEX_BUFFER` | Buffer | `INDEX_INPUT` |
| `RENDER_TARGET` | Texture | `RENDER_TARGET` |
| `UNORDERED_ACCESS` | Texture | `ALL_SHADING + CLEAR_UNORDERED_ACCESS_VIEW` |
| `UNORDERED_ACCESS` | Buffer | `ALL_SHADING + CLEAR_UNORDERED_ACCESS_VIEW + BUILD_RAYTRACING_ACCELERATION_STRUCTURE + COPY_RAYTRACING_ACCELERATION_STRUCTURE + EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO + CONVERT_LINEAR_ALGEBRA_MATRIX` |
| `DEPTH_WRITE` | Texture | `DEPTH_STENCIL` |
| `DEPTH_READ` | Texture | `DEPTH_STENCIL` |
| `NON_PIXEL_SHADER_RESOURCE` | Texture | `VERTEX_SHADING + COMPUTE_SHADING + RAYTRACING` |
| `NON_PIXEL_SHADER_RESOURCE` | Buffer | `VERTEX_SHADING + COMPUTE_SHADING + RAYTRACING + BUILD_RAYTRACING_ACCELERATION_STRUCTURE + CONVERT_LINEAR_ALGEBRA_MATRIX` |
| `PIXEL_SHADER_RESOURCE` | Compatible resource | `PIXEL_SHADING` |
| `STREAM_OUT` | Buffer | `VERTEX_SHADING` |
| `INDIRECT_ARGUMENT` | Buffer | `EXECUTE_INDIRECT` |
| `PREDICATION` | Buffer | `PREDICATION` |
| `COPY_DEST` | Compatible resource | `COPY` |
| `COPY_SOURCE` | Compatible resource | `COPY` |
| `RESOLVE_DEST` | Supported resolve resource | `RESOLVE` |
| `RESOLVE_SOURCE` | Supported resolve resource | `RESOLVE` |
| `RAYTRACING_ACCELERATION_STRUCTURE` | Acceleration structure buffer | `ALL_SHADING + BUILD_RAYTRACING_ACCELERATION_STRUCTURE + COPY_RAYTRACING_ACCELERATION_STRUCTURE + EMIT_RAYTRACING_ACCELERATION_STRUCTURE_POSTBUILD_INFO` |
| `SHADING_RATE_SOURCE` | Texture | `PIXEL_SHADING` |
| `VIDEO_DECODE_READ` | Compatible video resource | `VIDEO_DECODE` |
| `VIDEO_DECODE_WRITE` | Compatible video resource | `VIDEO_DECODE` |
| `VIDEO_PROCESS_READ` | Compatible video resource | `VIDEO_PROCESS` |
| `VIDEO_PROCESS_WRITE` | Compatible video resource | `VIDEO_PROCESS` |
| `VIDEO_ENCODE_READ` | Compatible video resource | `VIDEO_ENCODE` |
| `VIDEO_ENCODE_WRITE` | Compatible video resource | `VIDEO_ENCODE` |

<a id="enhanced-driver"></a>

### Enhanced driver barrier payload

#### D3D12DDI_BARRIER_TYPE

```cpp
typedef enum D3D12DDI_BARRIER_TYPE {
  D3D12DDI_BARRIER_TYPE_GLOBAL,
  D3D12DDI_BARRIER_TYPE_TEXTURE,
  D3D12DDI_BARRIER_TYPE_BUFFER,
  D3D12DDI_BARRIER_TYPE_RANGED
} D3D12DDI_BARRIER_TYPE;
```

#### D3D12DDI_BARRIER_SUBRESOURCE_RANGE_0088

```cpp
typedef struct D3D12DDI_BARRIER_SUBRESOURCE_RANGE_0088 {
  UINT32 IndexOrFirstMipLevel;
  UINT32 NumMipLevels;
  UINT32 FirstArraySlice;
  UINT32 NumArraySlices;
  UINT32 FirstPlane;
  UINT32 NumPlanes;
} D3D12DDI_BARRIER_SUBRESOURCE_RANGE_0088;
```

#### D3D12DDI_TEXTURE_BARRIER_FLAGS_0088

```cpp
typedef enum D3D12DDI_TEXTURE_BARRIER_FLAGS_0088 {
  D3D12DDI_TEXTURE_BARRIER_FLAG_NONE = 0x0,
  D3D12DDI_TEXTURE_BARRIER_FLAG_DISCARD = 0x1
} D3D12DDI_TEXTURE_BARRIER_FLAGS_0088;
```

#### D3D12DDI_GLOBAL_BARRIER_0088

```cpp
typedef struct D3D12DDI_GLOBAL_BARRIER_0088 {
  D3D12DDI_BARRIER_SYNC   SyncBefore;
  D3D12DDI_BARRIER_SYNC   SyncAfter;
  D3D12DDI_BARRIER_ACCESS AccessBefore;
  D3D12DDI_BARRIER_ACCESS AccessAfter;
} D3D12DDI_GLOBAL_BARRIER_0088;
```

#### D3D12DDI_TEXTURE_BARRIER_0088

```cpp
typedef struct D3D12DDI_TEXTURE_BARRIER_0088 {
  D3D12DDI_BARRIER_SYNC                   SyncBefore;
  D3D12DDI_BARRIER_SYNC                   SyncAfter;
  D3D12DDI_BARRIER_ACCESS                 AccessBefore;
  D3D12DDI_BARRIER_ACCESS                 AccessAfter;
  D3D12DDI_BARRIER_LAYOUT                 LayoutBefore;
  D3D12DDI_BARRIER_LAYOUT                 LayoutAfter;
  D3D12DDI_HRESOURCE                      hResource;
  D3D12DDI_BARRIER_SUBRESOURCE_RANGE_0088 Subresources;
  D3D12DDI_TEXTURE_BARRIER_FLAGS_0088     Flags;
} D3D12DDI_TEXTURE_BARRIER_0088;
```

#### D3D12DDI_BUFFER_BARRIER_0088

```cpp
typedef struct D3D12DDI_BUFFER_BARRIER_0088 {
  D3D12DDI_BARRIER_SYNC   SyncBefore;
  D3D12DDI_BARRIER_SYNC   SyncAfter;
  D3D12DDI_BARRIER_ACCESS AccessBefore;
  D3D12DDI_BARRIER_ACCESS AccessAfter;
  D3D12DDI_HRESOURCE      hResource;
} D3D12DDI_BUFFER_BARRIER_0088;
```

#### D3D12DDI_RANGED_BARRIER_FLAGS_0094

```cpp
typedef enum D3D12DDI_RANGED_BARRIER_FLAGS_0094 {
  D3D12DDI_RANGED_BARRIER_FLAG_NONE_0094 = 0,
  D3D12DDI_RANGED_BARRIER_FLAG_ATOMIC_COPY_0094 = 0x1,
  D3D12DDI_RANGED_BARRIER_FLAG_ACQUIRE_0094 = 0x2,
  D3D12DDI_RANGED_BARRIER_FLAG_RELEASE_0094 = 0x4
} D3D12DDI_RANGED_BARRIER_FLAGS_0094;
```

#### D3D12DDI_RANGE

```cpp
typedef struct D3D12DDI_RANGE {
  UINT64 Begin;
  UINT64 End;
} D3D12DDI_RANGE;
```

#### D3D12DDI_RANGED_BARRIER_0094

[Atomic buffer copies](resource-operations.md#atomic-copy-driver) use the internal ranged acquire/release payloads around the primary-element copy.

```cpp
typedef struct D3D12DDI_RANGED_BARRIER_0094 {
  D3D12DDI_RANGED_BARRIER_FLAGS_0094 Flags;
  D3D12DDI_HRESOURCE                 hResource;
  UINT                               Subresource;
  D3D12DDI_RANGE                     Range;
} D3D12DDI_RANGED_BARRIER_0094;
```

#### D3D12DDIARG_BARRIER_0094

```cpp
typedef struct D3D12DDIARG_BARRIER_0094 {
  D3D12DDI_BARRIER_TYPE Type;
  union {
    D3D12DDI_GLOBAL_BARRIER_0088  GlobalBarrier;
    D3D12DDI_TEXTURE_BARRIER_0088 TextureBarrier;
    D3D12DDI_BUFFER_BARRIER_0088  BufferBarrier;
    D3D12DDI_RANGED_BARRIER_0094  RangedBarrier;
  };
} D3D12DDIARG_BARRIER_0094;
```

Driver buffer barriers have no API `Offset` or `Size` fields. The internal ranged barrier instead has a scalar `Subresource` index.

#### PFND3D12DDI_BARRIER_0094

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_BARRIER_0094 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT32 NumBarriers,
    _In_reads_(NumBarriers) CONST D3D12DDIARG_BARRIER_0094 *pBarriers );
```

##### Parameters

`hDrvCommandList`

[in] Driver command list for the operation.

`NumBarriers`

[in] Number of flat driver barrier records in `pBarriers`, not the number of API barrier groups.

`pBarriers`

[in] The driver consumes or captures the array of enhanced barrier records during recording.

<a id="fence-barrier-ddis"></a>

#### Fence barrier DDIs

For both entries, the runtime flattens the API barrier groups into the same [barrier records](#d3d12ddiarg_barrier_0094) used by `pfnBarrier`. `NumBarriers` counts records, not groups. The runtime replaces each fence interface pointer with its driver handle. For a wait, `phFences[i]` corresponds to `pFenceValues[i]`. The driver must consume or copy the input arrays before returning.

<a id="pfnd3d12ddi_signalbarrier_0114"></a>

##### PFND3D12DDI_SIGNALBARRIER_0114

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SIGNALBARRIER_0114 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT32 NumBarriers,
    _In_reads_(NumBarriers) CONST D3D12DDIARG_BARRIER_0094 *pBarriers,
    D3D12DDI_HFENCE hFence,
    UINT64 FenceValue );
```

<a id="pfnd3d12ddi_waitbarrier_0114"></a>

##### PFND3D12DDI_WAITBARRIER_0114

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_WAITBARRIER_0114 )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT32 NumBarriers,
    _In_reads_(NumBarriers) CONST D3D12DDIARG_BARRIER_0094 *pBarriers,
    UINT32 NumFences,
    _In_reads_(NumFences) CONST D3D12DDI_HFENCE* phFences,
    _In_reads_(NumFences) CONST UINT64 *pFenceValues );
```

### Legacy barrier DDI

```cpp
typedef enum D3D12DDI_RESOURCE_BARRIER_TYPE
{
    D3D12DDI_RESOURCE_BARRIER_TYPE_TRANSITION,
    D3D12DDI_RESOURCE_BARRIER_TYPE_ALIASING, // Deprecated by D3D12DDI_RESOURCE_BARRIER_TYPE_0022_RANGED
    D3D12DDI_RESOURCE_BARRIER_TYPE_UAV,
    D3D12DDI_RESOURCE_BARRIER_TYPE_0022_RANGED,
} D3D12DDI_RESOURCE_BARRIER_TYPE;

typedef enum D3D12DDI_RESOURCE_BARRIER_FLAGS
{
    D3D12DDI_RESOURCE_BARRIER_FLAG_NONE       = 0x0,
    D3D12DDI_RESOURCE_BARRIER_FLAG_BEGIN_ONLY = 0x1,
    D3D12DDI_RESOURCE_BARRIER_FLAG_END_ONLY   = 0x2,
    D3D12DDI_RESOURCE_BARRIER_FLAG_0022_ATOMIC_COPY = 0x4,
    D3D12DDI_RESOURCE_BARRIER_FLAG_0022_ALIASING = 0x8,
} D3D12DDI_RESOURCE_BARRIER_FLAGS;

typedef struct D3D12DDI_RESOURCE_TRANSITION_BARRIER_0003
{
    D3D12DDI_HRESOURCE hResource;
    UINT Subresource;
    D3D12DDI_RESOURCE_STATES StateBefore;
    D3D12DDI_RESOURCE_STATES StateAfter;
} D3D12DDI_RESOURCE_TRANSITION_BARRIER_0003;

typedef struct D3D12DDI_RESOURCE_RANGED_BARRIER_0022
{
    D3D12DDI_HRESOURCE hResource;
    UINT Subresource;
    D3D12DDI_RANGE Range;
} D3D12DDI_RESOURCE_RANGED_BARRIER_0022;

typedef struct D3D12DDI_RESOURCE_UAV_BARRIER
{
    D3D12DDI_HRESOURCE hResource;
} D3D12DDI_RESOURCE_UAV_BARRIER;

typedef struct D3D12DDIARG_RESOURCE_BARRIER_0022
{
    D3D12DDI_RESOURCE_BARRIER_TYPE    Type;
    D3D12DDI_RESOURCE_BARRIER_FLAGS   Flags;

    union
    {
        D3D12DDI_RESOURCE_TRANSITION_BARRIER_0003 Transition;
        D3D12DDI_RESOURCE_RANGED_BARRIER_0022     Ranged;
        D3D12DDI_RESOURCE_UAV_BARRIER             UAV;
    };
} D3D12DDIARG_RESOURCE_BARRIER_0022;
```

The legacy ranged encoding and flags differ from the application’s two-resource aliasing structure. The deprecated aliasing enumerator has no corresponding union member. See [atomic copy driver contract](resource-operations.md#atomic-copy-driver).

#### PFND3D12DDI_RESOURCEBARRIER_0022

##### Declaration

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCEBARRIER_0022 )(
    D3D12DDI_HCOMMANDLIST hCommandList, UINT Count, _In_reads_(Count) CONST D3D12DDIARG_RESOURCE_BARRIER_0022* pArgs );
```

##### Parameters

`hCommandList`

[in] Driver command list for the operation.

`Count`

[in] Number of entries to process.

`pArgs`

[in] Array of `Count` legacy resource barrier records.
