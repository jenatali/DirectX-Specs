<a id="resource-operations"></a>

# Resource operations

<a id="recording-and-access"></a>

## Recording, access and availability

Resource operations are recorded GPU commands that copy, clear, resolve, discard, convert or directly write resource contents. See [command list type compatibility](execution.md#list-types-resources) for the supported recording types.

Record copies, resolves, fills, discards and matrix conversions outside a render pass. To clear an attachment during a render pass on a direct command list, use [`ClearBoundRenderTargetViews`](#clearboundrendertargetviews) or [`ClearBoundDepthStencilView`](#clearbounddepthstencilview). All other clear commands must be recorded outside the pass. The [pass access types](output-merger.md#render-pass-access) specify which clears, resolves and discards can occur at the beginning or end of a pass.

For command-specific recording rules, see [atomic buffer copies](#atomic-buffer-copies), [immediate buffer writes](#immediate-buffer-writes) and [video discard](#discard-commands).

The [predication operation matrix](counters-queries-and-predication.md#predication-operation-matrix) identifies which commands use the current [predicate state](counters-queries-and-predication.md#predicate-state). For recording failures and `Close` results, see [command list errors](execution.md#close).

<a id="async-recording"></a>
<a id="recording-and-dependencies"></a>
<a id="async-layouts"></a>
<a id="texture-layouts-for-asynchronous-copies-and-clears"></a>

### Access and synchronization

See [Copy, clear, resolve and conversion barriers](synchronization.md#resource-operation-barriers) for the required synchronization scopes, accesses, texture layouts and legacy resource states.

[Asynchronous commands](#async-commands) allow independent operations to overlap. The application must use enhanced barriers to order dependent copies, resolves, texture clears and fills when either command is asynchronous. It can use aggregate scopes that cover the required operations and accesses.

For example, two `CopyBufferRegion` calls on the same command list that write overlapping bytes perform those writes in order. If either call uses `CopyBufferRegions` instead, the application must insert an enhanced barrier between the calls to guarantee that order.

[Bound clears](#bound-clears) follow raster order with draws and other bound clears. Consecutive raster writes to the same output need no intervening barrier. Other dependencies involving bound clears require enhanced barriers.

[Protected resource operations](resources.md#protected-resource-sessions) that read protected input require protected output. See [command list protection](command-list-state.md#protection) and [protected resource creation](resources.md#protected-creation).

For `CopyBufferRegions`, `CopyResources` and `ResolveSubresourceRegionAsync`, the runtime records `E_INVALIDARG` if the source has a protected resource session but the destination does not.

<a id="async-commands"></a>
<a id="asynchronous-commands"></a>

## Asynchronous command support

Although D3D12 provides explicit synchronization for [UAV clears](#uav-clear-values), compatibility with existing applications limits the ability of drivers to execute these clears asynchronously. [`ClearTextureSubresources`](#cleartexturesubresources) and [`FillBuffers`](#fillbuffers) provide alternatives with explicit synchronization requirements. Drivers can overlap independent work without inheriting the ordering expectations of legacy UAV clears.

Query [`D3D12_FEATURE_ASYNC_COMMANDS`](#d3d12_feature_data_async_commands) to determine whether the device supports the asynchronous commands on `ID3D12GraphicsCommandList12`. If `Impl` is `D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED`, recording an asynchronous command in an otherwise valid context causes [`Close`](execution.md#close) to return `E_INVALIDARG`.

<a id="d3d12_async_commands_impl"></a>

### D3D12_ASYNC_COMMANDS_IMPL

#### Declaration

```cpp
typedef enum D3D12_ASYNC_COMMANDS_IMPL
{
    D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED    = 0,
    D3D12_ASYNC_COMMANDS_IMPL_FALLBACK         = 1,
    D3D12_ASYNC_COMMANDS_IMPL_NATIVE           = 2,
} D3D12_ASYNC_COMMANDS_IMPL;
```

#### Constants

`D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED`

The device does not support asynchronous commands.

`D3D12_ASYNC_COMMANDS_IMPL_FALLBACK`

The device uses the [runtime fallback](#async-runtime-fallback).

`D3D12_ASYNC_COMMANDS_IMPL_NATIVE`

The device supports the commands natively.

<a id="d3d12_feature_data_async_commands"></a>

### D3D12_FEATURE_DATA_ASYNC_COMMANDS

#### Declaration

```cpp
typedef struct D3D12_FEATURE_DATA_ASYNC_COMMANDS
{
    D3D12_ASYNC_COMMANDS_IMPL Impl;
} D3D12_FEATURE_DATA_ASYNC_COMMANDS;
```

[ID3D12Device::CheckFeatureSupport](devices-and-capabilities.md#id3d12device-checkfeaturesupport) uses this structure with `D3D12_FEATURE_ASYNC_COMMANDS`.

#### Members

[`Impl`](#d3d12_async_commands_impl)

[out] Identifies the implementation selected for this device.

<a id="async-runtime-fallback"></a>

### Runtime fallback

The runtime picks the value of [`Impl`](#d3d12_feature_data_async_commands) once, at device creation:

- `D3D12_ASYNC_COMMANDS_IMPL_FALLBACK` if the device supports enhanced barriers and either the fallback is forced, or the application [enabled fallback](devices-and-capabilities.md#async-fallback) and the driver does not support asynchronous commands natively.
- Otherwise `D3D12_ASYNC_COMMANDS_IMPL_NATIVE` if the driver reports the asynchronous commands DDI and feature version.
- Otherwise `D3D12_ASYNC_COMMANDS_IMPL_NOT_SUPPORTED`.

Developers can force the fallback on a device that supports enhanced barriers with `d3dconfig device force-async-commands-fallback=true`, even if the driver supports asynchronous commands natively. Forcing doesn't require the app to opt in.

The forced setting is kept separate from the app's own opt-in, so turning forcing off doesn't change what the app asked for.

The enhanced barriers requirement only applies to the fallback. A native driver on a device without enhanced barriers still reports `D3D12_ASYNC_COMMANDS_IMPL_NATIVE`.

`CopyBufferRegions`, `CopyTextureRegions`, and `CopyResources` loop over the matching legacy call. `CopyTilesAsync` becomes one `CopyTiles` call, with `Flags` passed through unchanged. `ResolveSubresourceRegionAsync` and `ResolveQueryDataAsync` use `ResolveSubresourceRegion` and `ResolveQueryData`, respectively.

The fallback preserves the [predication rules](counters-queries-and-predication.md#predication-operation-matrix) of each command. Staging data is refreshed on each call so that a later command cannot use the result of a staging copy skipped by predication.

The fallback implementation requires a direct command list for [`ClearBoundDepthStencilView`](#clearbounddepthstencilview) and [`ClearBoundRenderTargetViews`](#clearboundrendertargetviews). Recording either command in a bundle with fallback causes [Close](execution.md#close) to fail with `E_FAIL`.

<a id="copy-commands"></a>

## Copy commands

The GPU can copy [an entire resource](#copyresource), a [byte range in a buffer](#buffer-copies), a [region of texture data](#copy-representation) or [tiles in a reserved resource](#tile-types). For example, uploading rows of texels from a buffer to a texture uses a texture copy. Copying those same bytes between two buffer offsets uses a buffer copy.

On devices whose maximum supported feature level is [GENERIC](devices-and-capabilities.md#generic-feature-level), [`D3D12_FEATURE_DATA_HARDWARE_COPY::Supported`](devices-and-capabilities.md#d3d12_feature_data_hardware_copy) reports whether hardware copies are available. If it is `FALSE`, applications must transfer data through CPU-accessible heaps using [Map](resources.md#resource-map), [Unmap](resources.md#resource-unmap) and, for eligible textures, [WriteToSubresource](resources.md#resource-write-to-subresource) and [ReadFromSubresource](resources.md#resource-read-from-subresource).

<a id="copy-self-and-alias"></a>

### Self-copy, overlap and alias initialization

With enhanced barriers, [`CopyBufferRegion`](#copybufferregion) can copy within one buffer. Buffers have no texture layout. [`CopyTextureRegion`](#copytextureregion) can copy within one texture subresource if it is in a [common layout](synchronization.md#barrier-free-access). Copies between intersecting source and destination memory regions produce undefined results. The debug layer checks for overlap.

The [legacy state model](synchronization.md#legacy-states) cannot combine `COPY_SOURCE` and `COPY_DEST` on the same subresource, including by implicit promotion. `CopyResource` separately requires different resources.

[Enhanced alias initialization](synchronization.md#enhanced-aliasing) and [legacy activation/initialization](synchronization.md#legacy-aliasing) define when clear, full copy or discard initializes reused storage. A copy used for initialization must still have nonoverlapping source and destination memory regions. See [duplicate tile mappings in CopyTiles](#copytiles).

For reserved resources, see [data compatibility across tiled resources sharing tiles](resources.md#tiled-data-compatibility).

<a id="reference-only-copy-restrictions"></a>

### Reference-only allocations

Ordinary copies must not use allocations created with `D3D12_RESOURCE_FLAG_VIDEO_DECODE_REFERENCE_ONLY` or `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY`, including when the source and destination flags match.

The [reference-only DPB scaling operation](video-processing.md#source-s08-032) uses video processing. Readable reconstructed-picture support uses appropriately created ordinary textures. An allocation with `D3D12_RESOURCE_FLAG_VIDEO_ENCODE_REFERENCE_ONLY` is not a shader resource.

<a id="buffer-copies"></a>

## Copying buffer regions

[`CopyBufferRegion`](#copybufferregion) copies a byte range from one buffer offset to another. [`CopyBufferRegions`](#copybufferregions) batches multiple copies, each with its own source and destination buffers, offsets and byte count.

A buffer copy operates on bytes, with no view to provide structures or types on top of the buffer memory. See [counter interactions](#counter-interactions) for copies that include UAV counter storage.

<a id="copybufferregion"></a>

### ID3D12GraphicsCommandList::CopyBufferRegion

#### Declaration

```cpp
void CopyBufferRegion(
    ID3D12Resource* pDstBuffer,
    UINT64 DstOffset,
    ID3D12Resource* pSrcBuffer,
    UINT64 SrcOffset,
    UINT64 NumBytes
    );
```

#### Behavior

Copies `NumBytes` bytes from the source buffer range to the destination buffer range.

Both resources must be buffers. `SrcOffset` and `DstOffset` are byte offsets. Each `NumBytes` range must fit in its buffer without unsigned overflow. The offsets need no special alignment. A zero-byte copy transfers no data. With enhanced barriers, the application can [copy between nonoverlapping ranges of the same buffer](#copy-self-and-alias).

#### Parameters

[`pDstBuffer`](resources.md#resource-storage)

[in] Specifies the destination [ID3D12Resource](resources.md#resource-storage).

`DstOffset`

[in] Specifies a UINT64 offset (in bytes) into the destination resource.

[`pSrcBuffer`](resources.md#resource-storage)

[in] Specifies the source [ID3D12Resource](resources.md#resource-storage).

`SrcOffset`

[in] Specifies a UINT64 offset (in bytes) into the source resource, to start the copy from.

`NumBytes`

[in] Specifies the number of bytes to copy.

#### Return values

None

#### Operation requirements

Consider using the [CopyResource](#copyresource) method when copying an entire resource, and use this method for copying regions of a resource.

**CopyBufferRegion** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

<a id="copybufferregions"></a>

### ID3D12GraphicsCommandList12::CopyBufferRegions

#### Declaration

```cpp
void CopyBufferRegions(
    UINT NumRegions,
    ID3D12Resource* const* ppDestBuffers,
    const UINT64* pDestOffsets,
    ID3D12Resource* const* ppSourceBuffers,
    const UINT64* pSourceOffsets,
    const UINT64* pSizes
    );
```

#### Behavior

Copies a set of buffer regions from source buffers to destination buffers. Entries at the same index in all five arrays describe one copy. Both byte ranges must fit in their respective buffers. The [copies](#async-recording) have no guaranteed order. Overlapping destination regions produce nondeterministic data. The debug layer reports destination overlaps and source conflicts with other destinations.

#### Parameters

`NumRegions`

[in] The number of regions to copy.

[`ppDestBuffers`](resources.md#resource-storage)

[in] Pointer to an array of `NumRegions` destination `ID3D12Resource` pointers.

`pDestOffsets`

[in] Pointer to an array of `NumRegions` byte offsets into the destination buffers.

[`ppSourceBuffers`](resources.md#resource-storage)

[in] Pointer to an array of `NumRegions` source `ID3D12Resource` pointers.

`pSourceOffsets`

[in] Pointer to an array of `NumRegions` byte offsets into the source buffers.

`pSizes`

[in] Pointer to an array of `NumRegions` sizes in bytes.

#### Return values

None

<a id="copy-representation"></a>
<a id="locations-regions-and-copy-representation"></a>

## Copying texture regions

[`CopyTextureRegion`](#copytextureregion) copies texture data between two locations. Each location identifies either a subresource in a texture or a region of a buffer that holds texture data.

For a texture, the [subresource index](resources.md#subresource-indexing) selects a mip level, array slice and plane. Coordinates are relative to that mip level and plane. All depth slices of a 3D mip level belong to the same subresource for a given plane.

For a buffer, a *footprint* describes the format, dimensions and row pitch of the texture data. The row pitch is the distance in bytes between successive rows. A *placed footprint* also specifies the byte offset where the data begins. [`GetCopyableFootprints`](resources.md#get-copyable-footprints) computes this adapter-independent layout, including the row counts, unpadded row sizes and total size needed for the transfer.

To copy part of the source, specify a box and the destination coordinates of its top-left-front corner. The box uses unsigned coordinates and excludes the right, bottom and back faces. Omitting the source box copies the entire subresource or footprint.

For example, to upload one mip level, write its rows into an upload buffer using the footprint's row pitch. Use the placed footprint as the source and the texture subresource as the destination. For readback, reverse the direction and use a readback buffer.

<a id="copy-pitch"></a>

### Pitch, placement and unequal dimensions

```cpp
const UINT D3D12_TEXTURE_DATA_PITCH_ALIGNMENT = 256;
const UINT D3D12_TEXTURE_DATA_PLACEMENT_ALIGNMENT = 512;
```

[`D3D12_FEATURE_DATA_D3D12_OPTIONS13.UnrestrictedBufferTextureCopyPitchSupported`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) selects the relaxed buffer/texture copy alignment contract.

With this feature, both offset and row pitch must be aligned only to the whole unit size of the texture's format. For example, copy operations targeting a texture with format `DXGI_FORMAT_R32G32B32A32_FLOAT` must have offset and row pitch aligned to 16 bytes, the size of one texel.

Otherwise the 256-byte row pitch and 512-byte placed footprint offset alignments apply. In both cases the footprint must fit the buffer, and the pitch must cover each complete row.

`GetCopyableFootprints` returns row counts separately from unpadded row sizes. Within a footprint, the address of row `y` of depth slice `z` is the buffer base plus `Offset + z * slicePitch + y * RowPitch`. The slice pitch is the row pitch times the number of rows in a slice. Row padding is not additional texel data. See [resource write boundaries](resources.md#hardware-memory-access).

#### Copies between dimensions

`D3D12_FEATURE_DATA_D3D12_OPTIONS13.TextureCopyBetweenDimensionsSupported` reports support for `CopyTextureRegion` between textures of different dimensions. It does not apply to `CopyResource`, whose source and destination must be the same resource type.

Examples include copying a slice of a 3D resource to a 2D resource or a row of a 3D or 2D resource to a 1D resource.

<a id="copy-formats"></a>

### Format, block and plane rules

Ordinary copies preserve bits between identical formats or formats in the same typeless family. [Reinterpret copy](#reinterpret-copy) defines the equal-bit-width exceptions and 1:4 block/texel scaling. View format casting and explicit resource cast lists are separate [format casting](formats.md#casting) rules.

<a id="plane-copy-layouts"></a>
<a id="copyable-plane-and-format-unit-layouts"></a>

For planar copies, the selected plane determines its [transfer format, dimensions and minimum pitch](resources.md#plane-copy-layouts) and its subsampling alignment. A copy does not interleave the depth and stencil planes. See [buffer staging representations](formats.md#plane-buffer-layouts).

<a id="bc-copy-edges"></a>
<a id="bc-logical-dimensions-tails-and-outer-edges"></a>

#### Copying block-compressed textures

[`CopyTextureRegion`](#copytextureregion) copies whole 4×4 blocks, including blocks that extend past the edge of a mip level. [`UnalignedBlockTexturesSupported`](formats.md#bc-dimensions) indicates that top-level mips can also have blocks that extend past their edges, otherwise only smaller mips may encounter this case.

For a block-compressed subresource, round the logical mip width and height up to multiples of four to obtain the copy bounds. The region in that subresource must fit within these bounds and start and end on block boundaries in X and Y. This applies to both source and destination regions.

For example, a mip level six texels wide occupies two blocks per row. To copy the last column of blocks, set `left` to 4 and `right` to 8, not 6.

To copy an entire 2×2 mip level to a matching mip level, pass `nullptr` for `pSrcBox` and zero for all destination offsets. An explicit source box of `{0, 0, 0, 4, 4, 1}` copies the same single block.

In a [placed footprint](#copy-pitch), `RowPitch` measures the distance in bytes between rows of blocks. BC1 and BC4 use 8 bytes per block. BC2, BC3, BC5, BC6H and BC7 use 16. Even with relaxed alignment, the pitch must be a multiple of the block size and every complete block must fit in the buffer.

For block-compressed regions in `CopyTextureRegions`, see [D3D12_TEXTURE_COPY_REGION](#d3d12_texture_copy_region).

<a id="reinterpret-copy"></a>

#### Reinterpret copy

The following table lists the allowable source and destination formats that you can use in the reinterpretation type of format conversion. The underlying data values are not converted or compressed/decompressed and must be encoded properly for the reinterpretation to work as expected.

For `DXGI_FORMAT_R9G9B9E5_SHAREDEXP`, the source and destination widths must match, and their heights must match (one texel per element).

Block-compressed padded transfer width and height must be 4 times the matching uncompressed element extents (16 texels per block). Logical BC mip dimensions may end inside the final block under the [padded-transfer rule](#bc-copy-edges). For example, an uncompressed 256x256 DXGI\_FORMAT\_R32G32B32A32\_UINT texture will map to a 1024x1024 DXGI\_FORMAT\_BC5\_UNORM compressed texture.

| Bit width | Uncompressed resource | Reinterpreted format | Ratio for width and for height |
| --- | --- | --- | --- |
| 32 | DXGI\_FORMAT\_R32\_UINT DXGI\_FORMAT\_R32\_SINT | `DXGI_FORMAT_R9G9B9E5_SHAREDEXP` | 1:1 |
| 64 | DXGI\_FORMAT\_R16G16B16A16\_UINT DXGI\_FORMAT\_R16G16B16A16\_SINT DXGI\_FORMAT\_R32G32\_UINT DXGI\_FORMAT\_R32G32\_SINT | DXGI\_FORMAT\_BC1\_UNORM[\_SRGB] DXGI\_FORMAT\_BC4\_UNORM DXGI\_FORMAT\_BC4\_SNORM | 1:4 |
| 128 | DXGI\_FORMAT\_R32G32B32A32\_UINT DXGI\_FORMAT\_R32G32B32A32\_SINT | DXGI\_FORMAT\_BC2\_UNORM[\_SRGB] DXGI\_FORMAT\_BC3\_UNORM[\_SRGB] DXGI\_FORMAT\_BC5\_UNORM DXGI\_FORMAT\_BC5\_SNORM DXGI\_FORMAT\_BC6H\_UF16 DXGI\_FORMAT\_BC6H\_SF16 DXGI\_FORMAT\_BC7\_UNORM[\_SRGB] | 1:4 |

<a id="d3d12-box"></a>

### D3D12_BOX

#### Declaration

```cpp
typedef struct D3D12_BOX {
  UINT left;
  UINT top;
  UINT front;
  UINT right;
  UINT bottom;
  UINT back;
} D3D12_BOX;
```

#### Members

`left`

The x position of the left hand side of the box.

`top`

The y position of the top of the box.

`front`

The z position of the front of the box.

`right`

The x position of the right hand side of the box, plus 1. This means that `right - left` equals the width of the box.

`bottom`

The y position of the bottom of the box, plus 1. This means that `bottom - top` equals the height of the box.

`back`

The z position of the back of the box, plus 1. This means that `back - front` equals the depth of the box.

#### Remarks

This structure is used by the methods [WriteToSubresource](resources.md#resource-write-to-subresource), [ReadFromSubresource](resources.md#resource-read-from-subresource) and [CopyTextureRegion](#copytextureregion).

<a id="d3d12-subresource-footprint"></a>

### D3D12_SUBRESOURCE_FOOTPRINT

#### Declaration

```cpp
typedef struct D3D12_SUBRESOURCE_FOOTPRINT {
  DXGI_FORMAT Format;
  UINT        Width;
  UINT        Height;
  UINT        Depth;
  UINT        RowPitch;
} D3D12_SUBRESOURCE_FOOTPRINT;
```

#### Members

`Format`

A [DXGI_FORMAT](formats.md#dxgi-format)-typed value that specifies the viewing format.

`Width`

The width of the subresource.

`Height`

The height of the subresource.

`Depth`

The depth of the subresource.

`RowPitch`

The distance in bytes between successive rows. It must be at least the size of the data in one row. Unless `UnrestrictedBufferTextureCopyPitchSupported` is TRUE, it must be a multiple of `D3D12_TEXTURE_DATA_PITCH_ALIGNMENT` (256). See [pitch and placement](#copy-pitch).

#### Remarks

Use this structure in the [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint) structure.

The helper structure is [CD3DX12_SUBRESOURCE_FOOTPRINT](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/cd3dx12-subresource-footprint).

<a id="d3d12-placed-subresource-footprint"></a>

### D3D12_PLACED_SUBRESOURCE_FOOTPRINT

#### Declaration

```cpp
typedef struct D3D12_PLACED_SUBRESOURCE_FOOTPRINT {
  UINT64                      Offset;
  D3D12_SUBRESOURCE_FOOTPRINT Footprint;
} D3D12_PLACED_SUBRESOURCE_FOOTPRINT;
```

#### Members

`Offset`

The offset of the subresource within the parent resource, in bytes.

This value must be aligned to D3D12\_TEXTURE\_DATA\_PLACEMENT\_ALIGNMENT (512) unless [D3D12_FEATURE_DATA_D3D12_OPTIONS13::UnrestrictedBufferTextureCopyPitchSupported](devices-and-capabilities.md#d3d12_feature_data_d3d12_options13) is TRUE.

`Footprint`

The format, width, height, depth, and row-pitch of the subresource, as a [D3D12_SUBRESOURCE_FOOTPRINT](#d3d12-subresource-footprint) structure.

#### Remarks

This structure is used in the [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location) structure. On success, [ID3D12Device::GetCopyableFootprints](resources.md#get-copyable-footprints) writes placed footprints to `pLayouts`, if supplied.

All the data referenced by the footprint structure must fit within the bounds of the parent resource.

This structure is also used in a number of helper functions (refer to [Helper Structures and Functions for D3D12](https://learn.microsoft.com/en-us/windows/desktop/direct3d12/helper-structures-and-functions-for-d3d12)).

<a id="d3d12-texture-copy-type"></a>

### D3D12_TEXTURE_COPY_TYPE

#### Declaration

```cpp
typedef enum D3D12_TEXTURE_COPY_TYPE {
  D3D12_TEXTURE_COPY_TYPE_SUBRESOURCE_INDEX = 0,
  D3D12_TEXTURE_COPY_TYPE_PLACED_FOOTPRINT = 1
} D3D12_TEXTURE_COPY_TYPE;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TEXTURE_COPY_TYPE_SUBRESOURCE_INDEX` | Indicates a subresource, identified by an index, is to be copied. |
| `D3D12_TEXTURE_COPY_TYPE_PLACED_FOOTPRINT` | Indicates a placed footprint, identified by a [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint) structure, is to be copied. |

#### Remarks

This enum is used by the [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location) structure.

<a id="d3d12-texture-copy-location"></a>

### D3D12_TEXTURE_COPY_LOCATION

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_LOCATION {
  ID3D12Resource          *pResource;
  D3D12_TEXTURE_COPY_TYPE Type;
  union {
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT PlacedFootprint;
    UINT                               SubresourceIndex;
  };
} D3D12_TEXTURE_COPY_LOCATION;
```

#### Members

`pResource`

Specifies the resource which will be used for the copy operation.
When **Type** is D3D12\_TEXTURE\_COPY\_TYPE\_PLACED\_FOOTPRINT, **pResource** must point to a buffer resource. When **Type** is D3D12\_TEXTURE\_COPY\_TYPE\_SUBRESOURCE\_INDEX, **pResource** must point to a texture resource.

`Type`

Specifies which type of resource location this is: a subresource of a texture, or a description of a texture layout which can be applied to a buffer. This [D3D12_TEXTURE_COPY_TYPE](#d3d12-texture-copy-type) enum indicates which union member to use.

`PlacedFootprint`

Specifies a texture layout, with offset, dimensions, and pitches, for the hardware to understand how to treat a section of a buffer resource as a multi-dimensional texture. To fill in the correct data for a [CopyTextureRegion](#copytextureregion) call, see [D3D12_PLACED_SUBRESOURCE_FOOTPRINT](#d3d12-placed-subresource-footprint).

`SubresourceIndex`

Specifies the index of the subresource of an arrayed, mip-mapped, or planar texture that should be used for the copy operation.

#### Remarks

Use this structure with [CopyTextureRegion](#copytextureregion).

<a id="copytextureregion"></a>

### ID3D12GraphicsCommandList::CopyTextureRegion

#### Declaration

```cpp
void CopyTextureRegion(
    const D3D12_TEXTURE_COPY_LOCATION* pDst,
    UINT DstX, UINT DstY, UINT DstZ,
    const D3D12_TEXTURE_COPY_LOCATION* pSrc,
    const D3D12_BOX* pSrcBox
    );
```

#### Behavior

This method uses the GPU to copy texture data between two locations. Both the source and the destination may reference texture data located within either a buffer resource or a texture resource.

A null `pSrcBox` selects the full source subresource or footprint. A non-null box describes half-open source coordinates. When any extent is empty (`right <= left`, `bottom <= top`, or `back <= front`), no data is copied. A box does not select a mip, array slice or plane. The copy location does.

A 2D source box uses `front = 0`, `back = 1`. A 1D box also uses `top = 0`, `bottom = 1`. See [pitch and placement](#copy-pitch) and [format, block and plane rules](#copy-formats).

`CopyTextureRegion` cannot copy feedback maps. Use [`CopyResource`](#feedback-map-copies) instead.

#### Parameters

[`pDst`](#d3d12-texture-copy-location)

[in] Specifies the destination [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location). The destination requires [copy destination access](synchronization.md#resource-operation-barriers), which is `D3D12_RESOURCE_STATE_COPY_DEST` in the legacy state model.

`DstX`

[in] The x-coordinate of the upper left corner of the destination region.

`DstY`

[in] The y-coordinate of the upper left corner of the destination region. For a 1D subresource, this must be zero.

`DstZ`

[in] The z-coordinate of the upper left corner of the destination region. For a 1D or 2D subresource, this must be zero.

[`pSrc`](#d3d12-texture-copy-location)

[in] Specifies the source [D3D12_TEXTURE_COPY_LOCATION](#d3d12-texture-copy-location). The source requires [copy source access](synchronization.md#resource-operation-barriers), which is `D3D12_RESOURCE_STATE_COPY_SOURCE` in the legacy state model.

[`pSrcBox`](#d3d12-box)

[in, optional] Specifies an optional D3D12\_BOX that sets the size of the source texture to copy.

#### Return values

None

#### Operation requirements

For a nonempty region, the source box must fit the selected source transfer bounds. The destination offsets plus the transfer extents must fit the selected destination transfer bounds. For BC textures the [padded whole-block bounds](#bc-copy-edges) can extend past the logical mip width or height, but not past the backing buffer. The [debug layer](diagnostics.md#debug-configuration) reports an error for out-of-bounds copies. Invalid parameters cause undefined behavior and can result in incorrect rendering, clipping, no copy or device removal.

Coordinates are in texels of the selected texture or buffer footprint format; format block/subsampling alignment still applies. `CopyBufferRegion` separately uses byte offsets.

The source and destination locations:

- Must be different subresources (although they can be from the same resource), except for the [enhanced self-copy case](#copy-self-and-alias).
- Must have compatible [DXGI formats](formats.md#dxgi-format). The formats must be identical, belong to the same type group or form a permitted [reinterpret copy](#reinterpret-copy) pair. For example, `DXGI_FORMAT_R32G32B32_FLOAT` and `DXGI_FORMAT_R32G32B32_UINT` belong to the `DXGI_FORMAT_R32G32B32_TYPELESS` group.

Source and destination sample counts must match. For multisampled resources, sample quality levels must also match.

If either resource is multisampled or was created with `D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL`, partial copies require [programmable sample positions](rasterization.md#programmable-samples) Tier 1 or higher. Without that support, a nonempty copy of such a resource must cover the entire subresource. The subresource dimensions must match, all destination offsets must be zero, and `pSrcBox` must be null or cover the entire source subresource.

See Rasterization for the sample position requirements for [color copies](rasterization.md#sample-copy-rendertarget), [full depth/stencil copies](rasterization.md#sample-copy-depthstencil-full-subresource) and [partial depth/stencil copies](rasterization.md#sample-copy-depthstencil-partial-subresource).

`CopyTextureRegion` only supports copy. It does not support any stretch, color key, or blend.
Note that for a depth-stencil texture, the depth and stencil planes are [separate subresources](formats.md#planes) within the texture.

To copy an entire resource, rather than just a region of a subresource, we recommend to use [CopyResource](#copyresource) instead.
**CopyTextureRegion** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

#### Example

The following code snippet copies the box (located at (120,100),(200,220)) from a source texture into the region (10,20),(90,140) in a destination texture.

```cpp
D3D12_BOX sourceRegion;
sourceRegion.left = 120;
sourceRegion.top = 100;
sourceRegion.right = 200;
sourceRegion.bottom = 220;
sourceRegion.front = 0;
sourceRegion.back = 1;

CD3DX12_TEXTURE_COPY_LOCATION dest(pDestTexture, 0);
CD3DX12_TEXTURE_COPY_LOCATION src(pSourceTexture, 0);
pCmdList->CopyTextureRegion(&dest, 10, 20, 0, &src, &sourceRegion);

```

For a 2D texture, `front` and `back` are set to 0 and 1 respectively.

### Batching texture copies

With [`CopyTextureRegions`](#copytextureregions), the application groups regions by source and destination. Each [copy description](#d3d12_texture_copy_desc) selects two texture subresources or a texture subresource and a placed footprint in a buffer. Each [region](#d3d12_texture_copy_region) specifies a destination origin and an optional source box for that pair.

<a id="d3d12_texture_copy_desc_type"></a>

### D3D12_TEXTURE_COPY_DESC_TYPE

For [`CopyTextureRegions`](#copytextureregions), `Type` specifies the copy direction in each [copy description](#d3d12_texture_copy_desc).

#### Declaration

```cpp
typedef enum D3D12_TEXTURE_COPY_DESC_TYPE
{
    D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE,
    D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE,
    D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER
} D3D12_TEXTURE_COPY_DESC_TYPE;
```

#### Constants

`D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE`

Copy between texture subresources.

`D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE`

Copy from a buffer to a texture subresource.

`D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER`

Copy from a texture subresource to a buffer.

<a id="d3d12_texture_copy_region"></a>

### D3D12_TEXTURE_COPY_REGION

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_REGION
{
    UINT DestX;
    UINT DestY;
    UINT DestZ;
    const D3D12_BOX *pSourceBox;
} D3D12_TEXTURE_COPY_REGION;
```

#### Members

`DestX`

X coordinate of the top-left-front corner of the copy destination.

`DestY`

Y coordinate of the top-left-front corner of the copy destination.

`DestZ`

Z coordinate of the top-left-front corner of the copy destination.

[`pSourceBox`](#d3d12-box)

The source region to copy. `NULL` selects the entire source subresource or footprint at the destination coordinates specified by `DestX`, `DestY` and `DestZ`.

For block-compressed textures, `DestX` and `DestY` must be multiples of 4. If `pSourceBox` is non-null, `left` and `top` must also be multiples of 4. Every complete compressed block referenced by a placed footprint must fit in the backing buffer.

<a id="d3d12_texture_texture_copy_desc"></a>

### D3D12_TEXTURE_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_TEXTURE_COPY_DESC
{
    ID3D12Resource* pDest;
    UINT DestSubresourceIndex;
    ID3D12Resource* pSource;
    UINT SourceSubresourceIndex;
} D3D12_TEXTURE_TEXTURE_COPY_DESC;
```

#### Members

[`pDest`](resources.md#resource-storage)

Pointer to the destination texture.

`DestSubresourceIndex`

Index of the destination subresource.

[`pSource`](resources.md#resource-storage)

Pointer to the source texture.

`SourceSubresourceIndex`

Index of the source subresource.

<a id="d3d12_buffer_texture_copy_desc"></a>

### D3D12_BUFFER_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_BUFFER_TEXTURE_COPY_DESC
{
    ID3D12Resource* pBuffer;
    ID3D12Resource* pTexture;
    UINT SubresourceIndex;
    D3D12_PLACED_SUBRESOURCE_FOOTPRINT PlacedFootprint;
} D3D12_BUFFER_TEXTURE_COPY_DESC;
```

#### Members

[`pBuffer`](resources.md#resource-storage)

Buffer involved in the copy operation.

[`pTexture`](resources.md#resource-storage)

Pointer to the texture resource involved in the copy operation.

`SubresourceIndex`

Index of the subresource used in the copy operation.

[`PlacedFootprint`](#d3d12-placed-subresource-footprint)

Placed footprint for the data in the buffer resource.

<a id="d3d12_texture_copy_desc"></a>

### D3D12_TEXTURE_COPY_DESC

#### Declaration

```cpp
typedef struct D3D12_TEXTURE_COPY_DESC
{
    D3D12_TEXTURE_COPY_DESC_TYPE Type;
    UINT NumRegions;
    const D3D12_TEXTURE_COPY_REGION *pCopyRegions;
    union
    {
        D3D12_TEXTURE_TEXTURE_COPY_DESC TextureTextureCopy;
        D3D12_BUFFER_TEXTURE_COPY_DESC BufferTextureCopy;
    };
} D3D12_TEXTURE_COPY_DESC;
```

#### Members

[`Type`](#d3d12_texture_copy_desc_type)

Type of copy operation.

`NumRegions`

Number of copy regions in the array pointed to by `pCopyRegions`. When `NumRegions` is zero, the operation copies the full source region to destination offsets 0, 0, and 0.

[`pCopyRegions`](#d3d12_texture_copy_region)

Pointer to an array of `D3D12_TEXTURE_COPY_REGION` elements. The pointer must be valid when `NumRegions` is greater than zero. The pointer is ignored when `NumRegions` is zero.

[`TextureTextureCopy`](#d3d12_texture_texture_copy_desc)

Used when `Type` is `D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_TEXTURE`. Describes a region copy between two texture subresources.

[`BufferTextureCopy`](#d3d12_buffer_texture_copy_desc)

Used when `Type` is `D3D12_TEXTURE_COPY_DESC_TYPE_BUFFER_TO_TEXTURE` or `D3D12_TEXTURE_COPY_DESC_TYPE_TEXTURE_TO_BUFFER`. Describes a copy of a texture subresource region to or from a buffer.

<a id="copytextureregions"></a>

### ID3D12GraphicsCommandList12::CopyTextureRegions

#### Declaration

```cpp
void CopyTextureRegions(
    UINT NumCopyDescs,
    const D3D12_TEXTURE_COPY_DESC* pCopyDescs
    );
```

#### Behavior

Performs a batched copy of texture regions. The [copy access and layout requirements](synchronization.md#resource-operation-barriers) and the footprint and format constraints of [CopyTextureRegion](#copytextureregion) apply. For block-compressed regions, see [D3D12_TEXTURE_COPY_REGION](#d3d12_texture_copy_region). Other regions must fit the source and destination transfer bounds. Source regions may overlap. The order of individual region copies is not guaranteed. Overlapping destination regions produce nondeterministic data.

The debug layer checks for conflicts between entries in `pCopyDescs`. For texture destinations it checks the same subresource when at least one entry specifies zero regions. For buffer destinations it checks overlapping byte ranges only when both entries specify zero regions.

#### Parameters

`NumCopyDescs`

[in] Number of `D3D12_TEXTURE_COPY_DESC` elements pointed to by `pCopyDescs`.

[`pCopyDescs`](#d3d12_texture_copy_desc)

[in] Pointer to an array of `NumCopyDescs` `D3D12_TEXTURE_COPY_DESC` elements.

#### Return values

None

## Copying entire resources

[`CopyResource`](#copyresource) copies each source subresource to the corresponding destination subresource. [`CopyResources`](#copyresources) batches these transfers for multiple resources. Both methods use the [format compatibility rules](#copy-formats) for texture copies.

<a id="copyresource"></a>

### ID3D12GraphicsCommandList::CopyResource

#### Declaration

```cpp
void CopyResource(
    ID3D12Resource* pDstResource,
    ID3D12Resource* pSrcResource
    );
```

#### Behavior

Copies the entire contents of the source resource to the destination resource.

Textures must have the same depth and equivalent widths and heights for the selected formats. For a reinterpret copy, compare the number of rows of format units and the bytes per row. One uncompressed element holds one 4×4 BC block of 8 or 16 bytes. For example, the four mips of an 8×8 uncompressed texture match the first four mips of a 32×32 BC texture, down to 1×1 elements and 4×4 texels. `CopyResource` cannot copy their full mip chains because the BC texture has two more levels.

`CopyResource` copies the data in every mip level, array slice and plane, including complete compression blocks at the edges of BC mips. The copy size excludes metadata, allocation padding and padding between rows or subresources in a transfer buffer. See [resource write boundaries](resources.md#hardware-memory-access).

To copy an opaque acceleration structure, use [CopyRaytracingAccelerationStructure](acceleration-structures.md#copyraytracingaccelerationstructure).

The [reinterpret-copy table](#reinterpret-copy) gives the exact format exceptions. See also [heap restrictions](resources.md#heap-types), [copy access](synchronization.md#resource-operation-barriers), [programmed depth pattern requirements](rasterization.md#sample-copy-depthstencil-full-subresource), [alias initialization](#copy-self-and-alias) and [feedback map copies](#feedback-map-copies).

See [counter interactions](#counter-interactions) for copies of UAV data and counter storage.

#### Parameters

`pDstResource`

[in] A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the destination resource.

`pSrcResource`

[in] A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the source resource.

#### Return values

None

#### Operation requirements

**CopyResource** operations are performed on the GPU, and do not incur a significant CPU workload linearly dependent on the size of the data to copy.

**CopyResource** can be used to initialize resources that alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

With [legacy barriers](synchronization.md#d3d12-resource-states), the source subresources must be in `D3D12_RESOURCE_STATE_COPY_SOURCE` and the destination subresources in `D3D12_RESOURCE_STATE_COPY_DEST`. The debug layer reports an error for an incorrect state.

#### Restrictions

The source and destination resources:

- Must be different resources.
- Must be the same type.
- Must have the same number of mip levels, array slices and planes.
- Must have the same logical copy payload size.
- Must have identical dimensions (width, height, depth) or be a compatible Reinterpret Copy.
- Must have compatible [formats](#copy-formats).
- Must have identical sample counts and, for multisampled resources, identical quality levels.

`CopyResource` only supports copy. It doesn't support any stretch, color key, or blend.

You can use a [depth-stencil](resources.md#resource-flags) resource as either a source or a destination.

To resolve a multisampled resource into a single-sampled resource, use [`ResolveSubresource`](#resolvesubresource).

Consider using [CopyTextureRegion](#copytextureregion) or [CopyBufferRegion](#copybufferregion) if you only need to copy a portion of the data in a resource.

<a id="feedback-map-copies"></a>

#### Copying sampler feedback maps

`CopyResource` copies a sampler feedback map in its opaque representation. An application can use `CopyResource` to save and restore the map without [transcoding](#feedback-transcoding) if the GPU and driver stay the same and the application does not need to interpret the contents.

<a id="heap-serialization-capability"></a>
<a id="d3d12-heap-serialization-tier"></a>

Feedback map heap serialization requires a reported [`D3D12_HEAP_SERIALIZATION_TIER_10`](devices-and-capabilities.md#d3d12-heap-serialization-tier), discovered through [`D3D12_FEATURE_DATA_SERIALIZATION`](devices-and-capabilities.md#d3d12_feature_data_serialization).

<a id="copyresources"></a>

### ID3D12GraphicsCommandList12::CopyResources

#### Declaration

```cpp
void CopyResources(
    UINT NumSourceDestPairs,
    ID3D12Resource* const* ppDestResources,
    ID3D12Resource* const* ppSourceResources
    );
```

#### Behavior

Copies the entire contents of each source resource to the destination at the same array index. Each pair must satisfy the [copy access and layout requirements](synchronization.md#resource-operation-barriers) and the resource and format compatibility requirements of [CopyResource](#copyresource). The copies can overlap other copy operations. The debug layer reports repeated destinations in a batch.

#### Parameters

`NumSourceDestPairs`

[in] Number of resource pointers in the `ppDestResources` and `ppSourceResources` arrays. The debug layer requires a positive count.

[`ppDestResources`](resources.md#resource-storage)

[in] A pointer to an array of `NumSourceDestPairs` destination `ID3D12Resource` pointers.

[`ppSourceResources`](resources.md#resource-storage)

[in] A pointer to an array of `NumSourceDestPairs` source `ID3D12Resource` pointers.

#### Return values

None

<a id="tile-types"></a>

<a id="tile-coordinates-extents-and-flags"></a>

## Copying tiles

[`CopyTiles`](#copytiles) and [`CopyTilesAsync`](#copytilesasync) transfer whole tiles between a reserved resource and a linear buffer. Specify the starting tile and the region to traverse in the reserved resource, the byte offset in the buffer and the direction of the transfer. Each tile occupies 64 KiB in the buffer.

<a id="d3d12-tiled-resource-coordinate"></a>
<a id="d3d12_tiled_resource_coordinate"></a>
<a id="d3d12-tile-region-size"></a>
<a id="d3d12_tile_region_size"></a>

See [`D3D12_TILED_RESOURCE_COORDINATE`](resources.md#d3d12-tiled-resource-coordinate) and [`D3D12_TILE_REGION_SIZE`](resources.md#d3d12-tile-region-size).

<a id="d3d12-tile-copy-flags"></a>

### D3D12_TILE_COPY_FLAGS

#### Declaration

```cpp
typedef enum D3D12_TILE_COPY_FLAGS {
  D3D12_TILE_COPY_FLAG_NONE = 0,
  D3D12_TILE_COPY_FLAG_NO_HAZARD = 0x1,
  D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE = 0x2,
  D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER = 0x4
} D3D12_TILE_COPY_FLAGS;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_TILE_COPY_FLAG_NONE` | No tile-copy flags are specified. |
| `D3D12_TILE_COPY_FLAG_NO_HAZARD` | Deprecated. Mistakenly inherited from D3D11. |
| `D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE` | Indicates that the [ID3D12GraphicsCommandList::CopyTiles](#copytiles) operation involves copying a linear buffer to a swizzled tiled resource. This means to copy tile data from the specified buffer location, reading tiles sequentially, to the specified tile region (in x,y,z order if the region is a box), swizzling to optimal hardware memory layout as needed. In this **ID3D12GraphicsCommandList::CopyTiles** call, you specify the source data with the *pBuffer* parameter and the destination with the *pTiledResource* parameter. |
| `D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER` | Indicates that the [ID3D12GraphicsCommandList::CopyTiles](#copytiles) operation involves copying a swizzled tiled resource to a linear buffer. This means to copy tile data from the tile region, reading tiles sequentially (in x,y,z order if the region is a box), to the specified buffer location, deswizzling to linear memory layout as needed. In this **ID3D12GraphicsCommandList::CopyTiles** call, you specify the source data with the *pTiledResource* parameter and the destination with the *pBuffer* parameter. |

#### Remarks

This enum is used by the [CopyTiles](#copytiles) method.

<a id="copytiles"></a>

### ID3D12GraphicsCommandList::CopyTiles

#### Declaration

```cpp
void CopyTiles(
    ID3D12Resource* pTiledResource,
    const D3D12_TILED_RESOURCE_COORDINATE* pTileRegionStartCoordinate,
    const D3D12_TILE_REGION_SIZE* pTileRegionSize,
    ID3D12Resource* pBuffer,
    UINT64 BufferStartOffsetInBytes,
    D3D12_TILE_COPY_FLAGS Flags
    );
```

#### Behavior

Copies tiles from buffer to tiled resource or vice versa.

Tile payloads have size `D3D12_TILED_RESOURCE_TILE_SIZE_IN_BYTES` (65536). `BufferStartOffsetInBytes` is a byte offset into the linear buffer and has no alignment requirement. The buffer range from that offset must contain the complete sequence of 64-KB tiles selected by the region, without overflow. The [copy direction](#tile-copy-combinations) determines which resource needs source access and which needs destination access.

For ordinary copies involving reserved resources, duplicate mappings that create hidden source/destination overlap yield undefined results; duplicated destination tiles produce undefined results unless the written data is identical.

On COPY command lists, the debug layer reports an invalid layout if the tiled resource uses `D3D12_TEXTURE_LAYOUT_64KB_STANDARD_SWIZZLE` and `D3D12_FEATURE_DATA_D3D12_OPTIONS.StandardSwizzle64KBSupported` is FALSE.

#### Parameters

`pTiledResource`

[in] A pointer to a tiled resource.

[`pTileRegionStartCoordinate`](resources.md#d3d12-tiled-resource-coordinate)

[in] A pointer to a [D3D12_TILED_RESOURCE_COORDINATE](resources.md#d3d12-tiled-resource-coordinate) structure that describes the starting coordinates of the tiled resource.

[`pTileRegionSize`](resources.md#d3d12-tile-region-size)

[in] A pointer to a [D3D12_TILE_REGION_SIZE](resources.md#d3d12-tile-region-size) structure that describes the size of the tiled region.

`pBuffer`

[in] A pointer to an [ID3D12Resource](resources.md#resource-storage) that represents the linear buffer. Its permitted heap usage is defined by [heap types](resources.md#heap-types).

`BufferStartOffsetInBytes`

[in] The offset in bytes into the buffer at *pBuffer* to start the operation.

[`Flags`](#d3d12-tile-copy-flags)

[in] Selects the [copy direction](#tile-copy-combinations).

#### Return values

None

#### Operation requirements

**CopyTiles** drops write operations to unmapped areas and handles read operations from unmapped areas (except on Tier\_1 tiled resources, where reading and writing unmapped areas is invalid - refer to [D3D12_TILED_RESOURCES_TIER](resources.md#d3d12-tiled-resources-tier)).

If a copy operation involves writing to the same memory location multiple times because multiple locations in the destination resource are mapped to the same tile memory, the resulting write operations to multi-mapped tiles are non-deterministic and non-repeatable; that is, accesses to the tile memory happen in whatever order the hardware happens to execute the copy operation.

The tiles involved in the copy operation can't include tiles that contain packed mipmaps or results of the copy operation are undefined. To transfer data to and from mipmaps that the hardware packs into the one-or-more tiles that constitute the packed mips, you must use the standard (that is, non-tile specific) copy APIs like [CopyTextureRegion](#copytextureregion).

The memory layout of the tiles in the non-tiled buffer resource side of the copy operation is linear in memory within 64 KB tiles, which the hardware and driver swizzle and de-swizzle per tile as appropriate when they transfer to and from a tiled resource. For multisample antialiasing (MSAA) surfaces, the hardware and driver traverse each pixel's samples in sample-index order before they move to the next pixel. At a partially filled right edge, the row pitch is still the byte width of a full tile row. This can leave a gap between rows. The linear layout does not pack small mipmaps together. Use [CopyTextureRegion](#copytextureregion) to copy those mipmaps individually.

<a id="tile-copy-combinations"></a>

#### CopyTiles flag combinations

Exactly one of `D3D12_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE` (buffer to tiled resource) and `D3D12_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER` (tiled resource to buffer) must be specified, whether or not `D3D12_TILE_COPY_FLAG_NO_HAZARD` is also present.

Applications must not set bits outside the [declared flags](#d3d12-tile-copy-flags).

<a id="copytilesasync"></a>

### ID3D12GraphicsCommandList12::CopyTilesAsync

#### Declaration

```cpp
void CopyTilesAsync(
    ID3D12Resource* pTiledResource,
    const D3D12_TILED_RESOURCE_COORDINATE* pTileRegionStartCoordinate,
    const D3D12_TILE_REGION_SIZE* pTileRegionSize,
    ID3D12Resource* pBuffer,
    UINT64 BufferOffset,
    D3D12_TILE_COPY_FLAGS Flags
    );
```

#### Behavior

Copies tiles from a buffer to a tiled resource or vice versa asynchronously with other copy operations. The [CopyTiles](#copytiles) tile mapping, transfer size and alignment requirements apply. The direction determines which resource requires source or destination [access](synchronization.md#resource-operation-barriers).

#### Parameters

[`pTiledResource`](resources.md#resource-storage)

[in] A pointer to a tiled resource.

[`pTileRegionStartCoordinate`](resources.md#d3d12-tiled-resource-coordinate)

[in] A pointer to a `D3D12_TILED_RESOURCE_COORDINATE` structure that describes the starting coordinates of the tiled resource.

[`pTileRegionSize`](resources.md#d3d12-tile-region-size)

[in] A pointer to a `D3D12_TILE_REGION_SIZE` structure that describes the size of the tiled region.

[`pBuffer`](resources.md#resource-storage)

[in] Buffer involved in the copy operation.

`BufferOffset`

[in] Byte offset in `pBuffer` at which the transfer begins.

[`Flags`](#d3d12-tile-copy-flags)

[in] Specify exactly one [copy direction](#tile-copy-combinations). `D3D12_TILE_COPY_FLAG_NO_HAZARD` is deprecated and has no effect on `CopyTilesAsync`.

#### Return values

None

<a id="atomic-buffer-copies"></a>

## Atomic buffer copies

[AtomicCopyBufferUINT](#id3d12graphicscommandlist1-atomiccopybufferuint) and [AtomicCopyBufferUINT64](#id3d12graphicscommandlist1-atomiccopybufferuint64) copy one 32-bit or 64-bit primary element, respectively. The primary element typically holds an address, index or other handle that identifies the dependent resources indirectly. Updates to the listed payload ranges precede publication of the primary element. The operation does not copy the dependent data.

For example, an application can compute a view matrix from the latest user input (such as from the sensors of a head-mounted display). An atomic copy can publish a handle to that matrix for rendering already dispatched to the GPU, reducing the latency between input and rendering.

<a id="atomic-copy-validation"></a>

Both methods require an open command list and are prohibited inside an [open render pass](output-merger.md#render-pass-recording). For the `UINT64` form, every node selected by the command list must report `UMA`.

`pSrcBuffer` and `pDstBuffer` must be non-null and identify buffers. The source and destination addresses must be aligned to the width of the value, and the entire value must fit in each buffer.

The [copy access rules](synchronization.md#resource-operation-barriers) apply to the source and destination. The runtime reads the [dependency arrays](#atomic-copy-dependencies) during recording. The application must keep the referenced resources [alive until GPU use completes](execution.md#lifetime).

The runtime records `E_INVALIDARG` for invalid arguments or a non-UMA node selected for `AtomicCopyBufferUINT64`. If it runs out of memory while recording the command, it records `E_OUTOFMEMORY`. [`Close`](execution.md#close) reports the first recording error.

<a id="atomic-copy-dependencies"></a>

### Dependency ranges

```cpp
typedef struct D3D12_RANGE_UINT64
{
    UINT64 Begin;
    UINT64 End; // One past end, so (End - Begin) = Size
} D3D12_RANGE_UINT64;

typedef struct D3D12_SUBRESOURCE_RANGE_UINT64
{
    UINT Subresource;
    D3D12_RANGE_UINT64 Range;
} D3D12_SUBRESOURCE_RANGE_UINT64;
```

<a id="d3d12-range-uint64"></a>

#### D3D12_RANGE_UINT64

##### Members

`Begin`

The offset, in bytes, denoting the beginning of a memory range.

`End`

The offset, in bytes, denoting the end of a memory range.
**End** is one-past-the-end.

<a id="d3d12-subresource-range-uint64"></a>

#### D3D12_SUBRESOURCE_RANGE_UINT64

##### Members

`Subresource`

The index of the subresource.

`Range`

A memory range within the subresource.

#### Dependency selection

`Dependencies` specifies the number of entries in each array. If it is nonzero, the application must supply both arrays and a non-null resource at every index. Zero specifies no dependencies. The debug layer warns about a zero count, but the call is valid.

`Range` specifies a nonempty byte interval `[Begin, End)`. Set `End` to `UINT64_MAX` to include the remainder of the selected subresource. For `D3D12_RESOURCE_BARRIER_ALL_SUBRESOURCES`, set `Begin` to zero and `End` to `UINT64_MAX`.

The layout names below have the `D3D12_TEXTURE_LAYOUT_` prefix. For a buffer, a single selected `Subresource` is 0, and a finite `End` cannot exceed the buffer size. A selected texture subresource must be in range. Packed mip subresources and textures with `UNKNOWN` or `ROW_MAJOR` layout require `Begin` = 0, `End` = `UINT64_MAX`. For a standard mip of a 64KB-tiled texture, a finite `End` cannot exceed its tile allocation size. For `64KB_UNDEFINED_SWIZZLE`, `Begin` and finite `End` must align to the 64-KiB tile size. This alignment requirement excludes the `UINT64_MAX` sentinel and does not apply to `64KB_STANDARD_SWIZZLE`. These are byte ranges of the resource's representation, not of a tightly packed texture footprint.

<a id="id3d12graphicscommandlist1-atomiccopybufferuint"></a>

### ID3D12GraphicsCommandList1::AtomicCopyBufferUINT

#### Declaration

```cpp
void AtomicCopyBufferUINT( ID3D12Resource* pDstBuffer, UINT64 DstOffset, ID3D12Resource* pSrcBuffer, UINT64 SrcOffset, UINT Dependencies, ID3D12Resource*const* ppDependentResources, const D3D12_SUBRESOURCE_RANGE_UINT64* pDependentSubresourceRanges );
```

#### Behavior

Atomically copies a primary data element of type UINT from one resource to another after updates to the specified dependent ranges.

#### Parameters

`pDstBuffer`

[in] The resource that the UINT primary data element is copied into.

`DstOffset`

[in] An offset into the destination resource buffer that specifies where the primary data element is copied into, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT values.

`pSrcBuffer`

[in] The resource that the UINT primary data element is copied from. This data is typically an address, index, or other handle that shader code can use to locate the most-recent version of latency-sensitive information.

`SrcOffset`

[in] An offset into the source resource buffer that specifies where the primary data element is copied from, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT values.

`Dependencies`

[in] The number of dependent resources.

`ppDependentResources`

[in] An array of resources that contain the dependent elements of the data payload.

[`pDependentSubresourceRanges`](#d3d12-subresource-range-uint64)

[in] An array of subresource ranges that specify the dependent elements of the data payload. These elements are completely updated before the primary data element is itself atomically copied. This ensures that the entire operation is logically atomic; that is, the primary data element never refers to an incomplete data payload.

#### Return values

None

<a id="id3d12graphicscommandlist1-atomiccopybufferuint64"></a>

### ID3D12GraphicsCommandList1::AtomicCopyBufferUINT64

#### Declaration

```cpp
void AtomicCopyBufferUINT64( ID3D12Resource* pDstBuffer, UINT64 DstOffset, ID3D12Resource* pSrcBuffer, UINT64 SrcOffset, UINT Dependencies, ID3D12Resource*const* ppDependentResources, const D3D12_SUBRESOURCE_RANGE_UINT64* pDependentSubresourceRanges );
```

#### Behavior

Atomically copies a primary data element of type UINT64 from one resource to another after updates to the specified dependent ranges.

#### Parameters

`pDstBuffer`

[in] The resource that the UINT64 primary data element is copied into.

`DstOffset`

[in] An offset into the destination resource buffer that specifies where the primary data element is copied into, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT64 values.

`pSrcBuffer`

[in] The resource that the UINT64 primary data element is copied from. This data is typically an address, index, or other handle that shader code can use to locate the most-recent version of latency-sensitive information.

`SrcOffset`

[in] An offset into the source resource buffer that specifies where the primary data element is copied from, in bytes. This offset combined with the base address of the resource buffer must result in a memory address that's naturally aligned for UINT64 values.

`Dependencies`

[in] The number of dependent resources.

`ppDependentResources`

[in] An array of resources that contain the dependent elements of the data payload.

[`pDependentSubresourceRanges`](#d3d12-subresource-range-uint64)

[in] An array of subresource ranges that specify the dependent elements of the data payload. These elements are completely updated before the primary data element is itself atomically copied. This ensures that the entire operation is logically atomic; that is, the primary data element never refers to an incomplete data payload.

#### Return values

None

<a id="immediate-buffer-writes"></a>

## Immediate buffer writes

`WriteBufferImmediate` writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

<a id="writebufferimmediate-contract"></a>

### Parameters, access and availability

```cpp
typedef struct D3D12_WRITEBUFFERIMMEDIATE_PARAMETER
{
    D3D12_GPU_VIRTUAL_ADDRESS Dest;
    UINT32 Value;
} D3D12_WRITEBUFFERIMMEDIATE_PARAMETER;

typedef enum D3D12_WRITEBUFFERIMMEDIATE_MODE
{
    D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT = 0,
    D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN = 0x1,
    D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT = 0x2
} D3D12_WRITEBUFFERIMMEDIATE_MODE;
```

Immediate write operations use 4-byte aligned GPU virtual addresses to designate write destinations. Each of the `Count` entries writes a 32-bit value to a buffer. If supplied, the mode array must contain `Count` entries. Otherwise, every write uses `DEFAULT`. Address, alignment and mode restrictions apply in either case. A zero count writes no values. The runtime may not diagnose every invalid address or mode. Reported recording errors follow the [command list error rules](execution.md#close).

The application can reuse the parameter and mode arrays after recording the command. The destination must remain valid and resident [until the GPU finishes the writes](execution.md#lifetime).

The receiving buffer requires legacy `D3D12_RESOURCE_STATE_COPY_DEST`, or
the corresponding enhanced `D3D12_BARRIER_ACCESS_COPY_DEST` access and
`D3D12_BARRIER_SYNC_COPY` dependency scopes under
[the synchronization contract](synchronization.md#barrier-sync).

Support for the recording list's type is reported by
[`OPTIONS3.WriteBufferImmediateSupportFlags`](devices-and-capabilities.md#d3d12_feature_data_d3d12_options3).
See the [graphics](execution.md#list-types-resources) and
[video](execution.md#video-list-types) command list support tables.

On a direct command list, the application can record `WriteBufferImmediate` inside a [render pass](output-merger.md#render-pass-operation-surface). See the [predication matrix](counters-queries-and-predication.md#predication-operation-matrix) for conditional execution.

<a id="writebufferimmediate-modes"></a>

### Modes and marker ordering

`D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT`

The write operation behaves the same as normal copy write operations.

`D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN`

The write operation is guaranteed to occur after any preceding commands in the stream have started, including previous WriteBufferImmediate operations.

`D3D12_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT`

The write operation is deferred until all previous commands in the stream have completed execution in the GPU pipeline, including previous `WriteBufferImmediate` `MARKER_IN` operations. However, the `MARKER_OUT` write operation may occur before any other caches are flushed, meaning data from previous commands is not guaranteed to be globally visible. `MARKER_OUT` copies do not block subsequent operations from starting execution. If there are no previous operations in the stream, the operation behaves like a `MARKER_IN` copy.

`MARKER_OUT` operations can be reordered in the command stream after subsequent operations except other `MARKER_OUT` `WriteBufferImmediate` operations.

GPU schedulers must not move WriteBufferImmediate operations using MARKER_IN or MARKER_OUT ahead of previous commands. However, subsequent commands can be moved ahead of these WriteBufferImmediate operations. This may help tile-based deferred renderers with batching commands in tiles.

<a id="writebufferimmediate-multicontext"></a>

### Tiled and multi-context execution

Tile-based renderers may repeatedly run commands or ranges of commands on multiple tiles, potentially resulting in “later” commands being completed on one tile while “earlier” commands are started on the next tile. If a GPU-fault occurs during this period, coinciding MARKER_IN and MARKER_OUT writes may appear to be written out-of-sequence. To address this, tile-based deferred rendering (TBDR) drivers can keep the marker writes in sync by reporting marker writes as they complete on a given tile. If a GPU fault occurs, the marker writes must reflect the status of the commands being executed for the faulting tile. If no fault occurs, then the last executed tile markers are expected to be written.

There are cases (such as an implicit linked display adapter) where command lists distribute some operations across multiple GPUs concurrently. Like TBDR, the marker writes must reflect the status of the commands being executed for the faulting context. If no fault occurs, then the order of WriteBufferImmediate writes is undetermined until completion of ExecuteCommandLists.

Here, completion refers to the GPU finishing the submitted work, not the return of `ExecuteCommandLists`. `MARKER_IN` and `MARKER_OUT` constrain the timing of a write within the command stream. The application must still order dependent accesses and use fences to synchronize CPU and GPU work.

<a id="id3d12graphicscommandlist2-writebufferimmediate"></a>

### ID3D12GraphicsCommandList2::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

`Count`

[in] The number of entries in the `pParams` and optional `pModes` arrays.

`pParams`

[in] The address of an array containing a number of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures equal to `Count`.

`pModes`

[in, optional] The address of an array containing a number of  [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements equal to `Count`. The default value is `null`; passing `null` causes the system to write all immediate values using `D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT`.

#### Return values

This method does not return a value.

<a id="id3d12videodecodecommandlist-writebufferimmediate"></a>

### ID3D12VideoDecodeCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

`Count`

[in] The number of elements in the *pParams* and *pModes* arrays.

`pParams`

[in] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

`pModes`

[in, optional] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.

#### Return values

This method does not return a value.

<a id="id3d12videoprocesscommandlist-writebufferimmediate"></a>

### ID3D12VideoProcessCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

`Count`

[in] The number of elements in the *pParams* and *pModes* arrays.

`pParams`

[in] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

`pModes`

[in, optional] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.

#### Return values

This method does not return a value.

<a id="id3d12videoencodecommandlist-writebufferimmediate"></a>

### ID3D12VideoEncodeCommandList::WriteBufferImmediate

#### Declaration

```cpp
void WriteBufferImmediate(
    UINT Count,
    const D3D12_WRITEBUFFERIMMEDIATE_PARAMETER *pParams,
    const D3D12_WRITEBUFFERIMMEDIATE_MODE *pModes
);
```

#### Behavior

Writes a number of 32-bit immediate values to the specified buffer locations directly from the command stream.

#### Parameters

`Count`

[in] The number of elements in the *pParams* and *pModes* arrays.

`pParams`

[in] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_PARAMETER](#writebufferimmediate-contract) structures of size *Count*.

`pModes`

[in, optional] The address of an array of [D3D12_WRITEBUFFERIMMEDIATE_MODE](#writebufferimmediate-modes) elements of size *Count*. The default value is `null`. Passing `null` causes the system to write all immediate values using **D3D12_WRITEBUFFERIMMEDIATE_MODE_DEFAULT**.

#### Return values

This method does not return a value.

<a id="resolve-commands"></a>

## Resolve commands

<a id="resolve-formats"></a>

### Multisample formats, precision and sample patterns

[ResolveSubresource](#resolvesubresource) resolves a multisampled source subresource into a single-sampled destination. For the fixed standard/center sample patterns, it averages the samples within each pixel. Other multisample quality modes use an implementation-dependent resolve algorithm.

Multisample resolve is performed in linear space, so conversion to linear for sRGB formats is
performed prior to any arithmetic operations on the resource data, similar to the requirement for
conversion to linear prior to filtering and blending arithmetic operations.

[`ResolveSubresourceRegion`](#resolvesubresourceregion) and [`ResolveSubresourceRegionAsync`](#resolvesubresourceregionasync) let the application select a source rectangle and a [resolve mode](#resolve-modes). The mode selects the minimum, maximum or average of the samples, or requests decompression without combining samples. Neither method performs arbitrary color format conversion. `ResolveSubresourceRegion` also supports [sampler feedback transcoding](#feedback-transcoding), which operates on feedback maps instead of multisampled data.

[Color resolves](rasterization.md#sample-resolve-rendertarget) ignore sample positions and operate on stored samples. [Depth resolves](rasterization.md#sample-resolve-depthstencil) require the currently set positions to match the source contents; stencil resolves ignore positions. [Depth decompression/transitions](synchronization.md#transition-sample-positions) retain that same pattern association.

To check whether a format supports multisample resolve, query [`D3D12_FEATURE_FORMAT_SUPPORT`](formats.md#d3d12-feature-data-format-support) and check `Support1` for `D3D12_FORMAT_SUPPORT1_MULTISAMPLE_RESOLVE`. Support for multisample rendering and loading is reported separately.

<a id="resolvesubresource"></a>

### ID3D12GraphicsCommandList::ResolveSubresource

#### Declaration

```cpp
void ResolveSubresource(
    ID3D12Resource* pDstResource,
    UINT DstSubresource,
    ID3D12Resource* pSrcResource,
    UINT SrcSubresource,
    DXGI_FORMAT Format
    );
```

#### Behavior

`ResolveSubresource` resolves a multisampled source subresource into a single-sampled destination. The runtime checks the subresource indices, resource dimension types, selected extents, formats and sample counts when the application records the command.

#### Parameters

`pDstResource`

[in] Destination resource. Must be created on a [D3D12_HEAP_TYPE_DEFAULT](resources.md#d3d12-heap-type) heap and be single-sampled. See [ID3D12Resource](resources.md#resource-storage).

`DstSubresource`

[in] A zero-based index that identifies the destination subresource. Use [D3D12CalcSubresource](resources.md#subresources) to calculate the index.

`pSrcResource`

[in] Source resource. Must be multisampled.

`SrcSubresource`

[in] A valid zero-based subresource index in `pSrcResource`.

`Format`

[in] The [format](formats.md#dxgi-format) must support multisample resolve and meet the [format requirements](#resolve-format-compatibility) for both resources.

#### Return values

None

<a id="resolve-format-compatibility"></a>

#### Format requirements

The source and destination resources must have compatible formats. There are three scenarios for this:

| Resource formats | Compatibility requirement | `Format` argument |
|---|---|---|
| Both typed | The formats must be identical. | Specify that format. |
| One typed and one typeless | The typed format must be compatible with the typeless format, for example `DXGI_FORMAT_R32_FLOAT` and `DXGI_FORMAT_R32_TYPELESS`. | Specify the typed format. |
| Both typeless | The typeless formats must be identical. | Specify a compatible format, for example `DXGI_FORMAT_R32_FLOAT` for `DXGI_FORMAT_R32_TYPELESS`. |

#### Selected-subresource shape

`ResolveSubresource` requires the source and destination resources to have the same `Dimension` value. It resolves the entire source subresource into the entire destination subresource. The selected subresources must have the same width and height, even if the top-level mip dimensions differ. For [regional resolves](#regional-resolve-support), only the rectangles need to match in size.

Unlike `CopyResource`, `ResolveSubresource` does not require matching counts of mip levels, array slices and planes. For example, the application can resolve mip 0 of a 128×128 multisampled texture into mip 2 of a 512×512 single-sampled texture. Both subresources are 128×128.

With [legacy barriers](synchronization.md#d3d12-resource-states), the source subresource must be in `D3D12_RESOURCE_STATE_RESOLVE_SOURCE` and the destination subresource in `D3D12_RESOURCE_STATE_RESOLVE_DEST`. The debug layer reports an error for an incorrect state.

<a id="resolve-modes"></a>

### Resolve modes and decompression

`MIN`, `MAX` and `AVERAGE` follow the Direct3D arithmetic precision rules. See [resolve modes](#d3d12-resolve-mode) for supported formats and [region requirements](#regional-resolve-support) for rectangle bounds and sample position tiers.

Implementations can often perform Multisample resolve faster than an
application writing its own shader, but in the worst case an
implementation may need to simply use the same sort of shader an
application would use to perform the resolve.

#### Decompression without sample reduction

The GPU may compress render target or depth data while rendering. `DECOMPRESS` expands that data as needed while preserving each sample's value. For example, given four samples per pixel, `AVERAGE` produces one value per pixel, whereas `DECOMPRESS` preserves all four. The source and destination must have the same sample count and quality.

Transitioning a render target to shader resource access can require the GPU to decompress the entire subresource. If a shader needs only a small rectangle, the application can use `DECOMPRESS` to write that rectangle to a smaller texture and transition the smaller texture for shader access. This can leave the rest of the render target compressed.

The application can also [decompress in place](#regional-resolve-support). The GPU may decompress a larger area than requested and may decompress the source even when the destination is a separate texture. For depth data, the application must set the sample positions used to generate the source data.

`DECOMPRESS` does not decode [block-compressed texture formats](formats.md#block-compressed-formats).

<a id="d3d12-resolve-mode"></a>

#### D3D12_RESOLVE_MODE

##### Declaration

```cpp
typedef enum D3D12_RESOLVE_MODE {
  D3D12_RESOLVE_MODE_DECOMPRESS = 0,
  D3D12_RESOLVE_MODE_MIN = 1,
  D3D12_RESOLVE_MODE_MAX = 2,
  D3D12_RESOLVE_MODE_AVERAGE = 3,
  D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK,
  D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK
} D3D12_RESOLVE_MODE;
```

##### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_RESOLVE_MODE_DECOMPRESS` | Resolves compressed source samples to their uncompressed values. When using this operation, the source and destination resources must have the same sample count, unlike the min, max, and average operations that require the destination to have a sample count of 1. |
| `D3D12_RESOLVE_MODE_MIN` | Resolves the source samples to their minimum value. It can be used with any render target or depth stencil format. |
| `D3D12_RESOLVE_MODE_MAX` | Resolves the source samples to their maximum value. It can be used with any render target or depth stencil format. |
| `D3D12_RESOLVE_MODE_AVERAGE` | Resolves the source samples to their average value. It can be used with any non-integer render target format, including the depth plane. It can't be used with integer render target formats, including the stencil plane. |
| `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK` | Writes an opaque feedback map from its decoded representation. |
| `D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK` | Writes the application-usable representation of an opaque feedback map. |

The feedback modes follow the [sampler feedback transcoding](#feedback-transcoding) prerequisites, indexing, rectangles and value meanings, not the ordinary MSAA sample count rules.

<a id="resolvesubresourceregion"></a>

### ID3D12GraphicsCommandList1::ResolveSubresourceRegion

#### Declaration

```cpp
void ResolveSubresourceRegion(
    ID3D12Resource* pDstResource,
    UINT DstSubresource,
    UINT DstX,
    UINT DstY,
    ID3D12Resource* pSrcResource,
    UINT SrcSubresource,
    D3D12_RECT* pSrcRect,
    DXGI_FORMAT Format,
    D3D12_RESOLVE_MODE ResolveMode
);
```

#### Behavior

`ResolveSubresourceRegion` resolves multisampled data, decompresses hardware metadata or [transcodes sampler feedback](#feedback-transcoding). The operation can cover a region or an entire subresource. Feedback transcoding can also cover the whole resource.

#### Parameters

`pDstResource`

[in] The destination resource. For an ordinary multisample resolve it must be single-sampled and created on a `D3D12_HEAP_TYPE_DEFAULT` heap. For `DECOMPRESS`, its sample count must match the source. See [compatible transcode resources](#feedback-transcoding) for the feedback modes.

`DstSubresource`

[in] A zero-based index that identifies the destination subresource. See [subresource indexing](resources.md#subresources) and the [feedback indexing rules](#feedback-indices) for uses of `UINT_MAX`.

`DstX`

[in] The X coordinate of the left-most edge of the destination region. The width of the destination region is the same as the width of the source rect.

`DstY`

[in] The Y coordinate of the top-most edge of the destination region. The height of the destination region is the same as the height of the source rect.

`pSrcResource`

[in] The source resource. For `MIN`, `MAX` and `AVERAGE`, it must be multisampled. For `DECOMPRESS`, it can be single-sampled or multisampled. Sampler feedback decoding reads an opaque feedback map. Encoding reads its [decoded representation](#feedback-transcoding).

`SrcSubresource`

[in] A zero-based index that identifies the source subresource. This value can be `UINT_MAX` when [transcoding an entire sampler feedback resource](#feedback-indices) or decoding a MinMip feedback map. To decode a single slice of a MinMip array, set `SrcSubresource` to `UINT_MAX` and `DstSubresource` to the slice index.

[`pSrcRect`](rasterization.md#d3d12-rect)

[in, optional] Specifies the rectangular region of the source resource to be resolved. Passing `NULL` for *pSrcRect* specifies that the entire subresource is to be resolved. When [encoding or decoding sampler feedback](#feedback-indices), the application can specify a rectangle only for a single subresource of a MipRegionUsed map. For MinMip maps or whole-resource transcoding, pass `NULL`.

`Format`

[in] A [DXGI_FORMAT](formats.md#dxgi-format) that specifies how the source and destination resource formats are consolidated. For feedback transcoding, specify `DXGI_FORMAT_R8_UINT`.

[`ResolveMode`](#d3d12-resolve-mode)

[in] Selects the operation to perform: multisample resolve, decompression, or sampler feedback encoding or decoding.

#### Return values

None

#### Operation requirements

ResolveSubresourceRegion operates like [ResolveSubresource](#resolvesubresource) but allows for only part of a resource to be resolved and for source samples to be resolved in several ways. Partial resolves can be useful in multi-adapter scenarios; for example, when the rendered area has been partitioned across adapters, each adapter might only need to resolve the portion of a subresource that corresponds to its assigned partition.

<a id="regional-resolve-support"></a>

#### Feature support and region requirements

Regional multisample resolves and decompression require Tier 1 or Tier 2 support in `D3D12_FEATURE_DATA_D3D12_OPTIONS2::ProgrammableSamplePositionsTier`. Feedback encoding and decoding instead require [sampler feedback tier 0.9 or 1.0](devices-and-capabilities.md#d3d12-sampler-feedback-tier) in `D3D12_FEATURE_DATA_D3D12_OPTIONS7::SamplerFeedbackTier`.

For `MIN`, `MAX`, `AVERAGE` and `DECOMPRESS`, the source and destination resources must have the same `Dimension` value. Their selected subresources can differ in size. The destination rectangle starts at the specified destination coordinates and has the width and height of the source rectangle. Each rectangle must fit within its subresource. A null source rectangle selects the entire source subresource. An explicit rectangle requires `left < right` and `top < bottom`.

For an in-place `DECOMPRESS`, the source and destination must identify the same subresource and region. Both use resolve-source access.

When [encoding or decoding sampler feedback](#feedback-indices), specify `pSrcRect`, `DstX` and `DstY` in the coordinate space of the decoded resource. To transcode the entire resource, set both subresource indices to `UINT_MAX` and pass `NULL` for `pSrcRect`.

The runtime checks the resources, subresources, formats, sample counts and rectangles for compatibility. Invalid parameters cause a [recording error](execution.md#close). Using an ordinary regional resolve mode without Tier 1 or higher support causes device removal. The debug layer also checks resolve accesses.

<a id="feedback-transcoding"></a>

#### Sampler feedback transcoding

Feedback maps are transcoded to and from an application-usable format using `ResolveSubresourceRegion` with resolve modes `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK` and `D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK`.

For both [enhanced barrier access and legacy resource state](synchronization.md#resource-operation-barriers), use `RESOLVE_SOURCE` for the input and `RESOLVE_DEST` for the output. The opaque feedback map is the input when decoding and the output when encoding.

See [Sampler feedback map creation](resources.md#sampler-feedback-resources) for opaque formats, paired array sizes and initial contents.

##### Compatible transcode resources

When transcoding an opaque feedback resource to or from a non-opaque one, the non-opaque resource has the following properties:
* It is dimension TEXTURE2D.
* For a feedback map of texture size {FeedbackWidth, FeedbackHeight}, and mip region of {MipRegionWidth, MipRegionHeight}
  * It has a width of at least ceil(FeedbackWidth / MipRegionWidth).
  * It has a height of at least ceil(FeedbackHeight / MipRegionHeight).
* It has the same DepthOrArraySize of the feedback resource.
  * If the feedback resource is of MIN_MIP type, it has mip count 1.
  * If the feedback resource is of MIP_REGION_USED type, it has the mip count of the paired resource.
    * There may be a requirement of padding the transcode resource in order to have the necessary number of mips.
* It has format DXGI_FORMAT_R8_UINT.
* It, like the feedback texture, has sample count 1, sample quality 0.

The following properties are free to be decided by the application for its purposes:
* alignment
* flags
* allocation type (e.g., committed, placed or reserved).

###### Additional semantics for encoding and decoding MinMip feedback maps

For a MinMip feedback map with array size 1, the application can use a buffer instead of a texture for the decoded data.

When using this buffer alternative, the non-opaque resource has the following properties:
* It is a BUFFER.
* For a feedback map of texture size {FeedbackWidth, FeedbackHeight}
  * It has a size of at least ceil(FeedbackWidth / MipRegionWidth) * ceil(FeedbackHeight / MipRegionHeight).
* It, like all buffers, has format DXGI_FORMAT_UNKNOWN.
* It, like all buffers, has sample count 1, sample quality 0.

Applications may choose to decode to a texture if subsequent operations need to operate on a texture. Alternatively, applications may choose to decode to a buffer if direct CPU readback is desired.

##### Transcode resources and padding

A resource used with transcoding may have padding compared to what is strictly required to store feedback.

When transcoding using a non-opaque texture, if the subresource of the transcode resource is larger than necessary, the unused padding is located at the right and bottom. That is to say, when a resource used for transcoding is larger than necessary, the start of the data is locked to the top-left corner.

When transcoding using a non-opaque buffer, if the buffer is larger than necessary, the unused padding is located at the end. That is to say, if the buffer is larger than necessary, then the start of the data is locked to the start of the buffer.

<a id="feedback-indices"></a>

<a id="transcode-indexing-and-clear-operations"></a>

##### Transcode indexing

The source and destination rectangles have the same size. Both use the coordinate space of the decoded resource, not the opaque feedback map.

For feedback transcoding, nonzero destination X and Y are permitted.

When transcoding, the consolidated format is DXGI_FORMAT_R8_UINT.

Source rect semantics are permitted for MipRegionUsed feedback maps. They are not permitted for MinMip feedback maps. This applies to both encode and decode.

To transcode the whole resource at once, specify UINT_MAX as the source and dest subresource indices.

Applications can transcode all subresources using `UINT_MAX` subresource indices, or use sub-rectangle semantics, but not both at the same time.

Some specific semantics are required for MIN_MIP type feedback maps since their transcoded representation has a flattened mip chain:
* For resolve mode DECODE where a MinMip map is a source, SrcSubresource should be UINT_MAX, or -1
* For resolve mode ENCODE where a MinMip map is a dest, DstSubresource should be UINT_MAX (that is, -1)

<a id="feedback-maps-for-texture-arrays"></a>

When resolving arrays:
* The non-opaque transcode array size equals the feedback map array size.
* The subresource index used with the resolve corresponds to the desired array slice to transcode (unless it is -1). Namely:
   * When decoding a MinMip array, the source subresource is -1 and the destination subresource is the desired array slice.
   * When decoding a MipRegionUsed array, the source and destination subresources match the desired subresource (factor of mip and array slice).
   * When encoding a MinMip array, the source subresource is the desired array slice and the destination subresource is -1.
   * When encoding a MipRegionUsed array, the source and destination subresources match the desired subresource (factor of mip and array slice).

##### Transitivity for MipRegionUsed feedback maps

If an application
* has opaque feedback map A
* decodes A into a non-opaque resource B
* encodes B into feedback map C

then A and C contain equivalent feedback.

If an application
* has non-opaque resource A
* encodes A into a feedback map B
* decodes B into resource C

then A and C contain the same data.

Note that this section describes MipRegionUsed feedback maps. Transitivity is not guaranteed for MinMip feedback maps in general.

This is related to the [conservative behavior of sampler feedback](common-shader-internals.md#feedback-small-tail-mips): for example, suppose you're encoding a MinMip feedback map with 5 mips, and the last paired mip is size 1x1.
  * The source buffer you encode contains no mip (0xff) everywhere except a single texel containing index 4.
  * When you decode that feedback, there won't be any feedback which points to no mip (0xff). All the returned mip levels contained in the resulting buffer will be 4.

If a sampling operation instead accesses the tail mip in this example, all decoded mip levels are at most 4. Sampler feedback is most precise at mip zero and becomes less precise at higher mip indices.

<a id="resolvesubresourceregionasync"></a>

### ID3D12GraphicsCommandList12::ResolveSubresourceRegionAsync

#### Declaration

```cpp
void ResolveSubresourceRegionAsync(
    ID3D12Resource* pDestResource,
    UINT DestSubresource,
    UINT DestX,
    UINT DestY,
    ID3D12Resource* pSourceResource,
    UINT SourceSubresource,
    const D3D12_RECT* pSourceRect,
    DXGI_FORMAT Format,
    D3D12_RESOLVE_MODE ResolveMode
    );
```

#### Behavior

This operation can overlap other resolves. `MIN`, `MAX` and `AVERAGE` reduce the samples at each pixel to one value. `DECOMPRESS` preserves each sample. All four [modes](#d3d12-resolve-mode) require programmable sample positions Tier 1 or higher. The debug layer reports an error if programmable sample positions are unsupported.

The [source and destination rectangles](#regional-resolve-support) must be the same size and fit within their respective subresources. To decompress in place, specify the same subresource and match the destination coordinates to the source origin. That subresource uses `D3D12_BARRIER_ACCESS_RESOLVE_SOURCE` instead of both [resolve accesses](synchronization.md#resource-operation-barriers).

#### Parameters

[`pDestResource`](resources.md#resource-storage)

[in] Destination resource. It must be single-sampled for `MIN`, `MAX` and `AVERAGE`. For `DECOMPRESS` its sample count must match the source.

`DestSubresource`

[in] A zero-based index that identifies the destination subresource.

`DestX`

[in] The X coordinate of the left-most edge of the destination region. The width of the destination region is the same as the width of the source rect.

`DestY`

[in] The Y coordinate of the top-most edge of the destination region. The height of the destination region is the same as the height of the source rect.

[`pSourceResource`](resources.md#resource-storage)

[in] Source resource. Must be multisampled or compressed.

`SourceSubresource`

[in] A zero-based index that identifies the source subresource.

[`pSourceRect`](rasterization.md#d3d12-rect)

[in, optional] Specifies the rectangular region of the source resource to be resolved. Passing `NULL` for `pSourceRect` specifies that the entire subresource is to be resolved.

`Format`

[in] A `DXGI_FORMAT` that specifies how the source and destination resource formats are consolidated.

[`ResolveMode`](#d3d12-resolve-mode)

[in] Specifies the operation used to resolve the source samples. `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK` and `D3D12_RESOLVE_MODE_DECODE_SAMPLER_FEEDBACK` are not supported by `ResolveSubresourceRegionAsync`.

#### Return values

None

<a id="clear-commands"></a>

## Clear commands and buffer fills

A clear writes a value throughout a view or a selected region. The application can supply a view descriptor, clear a [bound output](#bound-clears) or use [`ClearTextureSubresources`](#cleartexturesubresources) to select texture subresources directly. [`FillBuffers`](#fillbuffers) repeats a formatted value or a raw byte pattern over a range of buffer memory.

Descriptor-based clears select regions with [rectangles](rasterization.md#d3d12-rect). [Bound clears](#bound-clears) and [`ClearTextureSubresources`](#cleartexturesubresources) use [boxes](#d3d12-box) instead.

<a id="clear-regions"></a>

### Descriptor-based clears

The view descriptor passed to the clear method selects the destination. The descriptor must be initialized, have the required view type and refer to the destination resource. A null descriptor is not a clear destination. `ClearDepthStencilView` must not clear depth or stencil if the supplied view marks that [aspect as read-only](output-merger.md#clear-copy-resolve-interactions).

Draw write masks, blending, sample masks and scissor state do not constrain the clear.

Rectangle coordinates are signed and exclude the right and bottom edges.

With `NumRects == 0`, the clear covers the full view. With a nonzero count, `pRects` must supply that many rectangles. Rectangles are in the coordinate space of the view format. The same rectangles apply to the view's selected array slices. Empty rectangles do not select pixels. Subsampled formats retain whole-sample alignment constraints. A view on a planar format addresses its selected plane, not an implicit whole YUV image. [Feedback map clears](#clearing-feedback-maps) ignore rectangles.

```text
Color Mappings for RTVs and UAVs:
Color[0]: R
Color[1]: G
Color[2]: B
Color[3]: A
(e.g. An RTV of the Y plane of an NV12 surface, of format R8_*, would take the color from R.  An RTV of the UV plane of an NV12 surface, of format R8G8_*, would take the color from RG.)
```

For example, an `R8G8B8A8_UINT` UAV of a 64×64 `YUY2` surface measures 32×64. [ClearUnorderedAccessViewUint](#clearunorderedaccessviewuint) uses rectangles in that 32×64 coordinate space. Each view element holds two horizontally adjacent pixels. If the low bytes of `Values[0]` and `Values[2]` differ, the two luma samples differ, which can produce vertical stripes.

The [programmed-pattern rules](rasterization.md#sample-clear-depthstencil) distinguish depth from stencil: the depth clear pattern must match future depth rendering; uncovered depth contents generated with a different pattern become undefined. Stencil-only and color clears ignore sample positions.

The driver or hardware is responsible for clamping rects to the surface extents.

For `ClearRenderTargetView`, `ClearDepthStencilView` and `ClearUnorderedAccessViewFloat`, the runtime converts denormalized floating-point inputs to zero and preserves NaNs before conversion to the destination format. The debug layer reports denormalized render target colors and depth values as errors.

With [legacy barriers](synchronization.md#d3d12-resource-states), the subresources selected by the view must be in `D3D12_RESOURCE_STATE_RENDER_TARGET` for a render target clear, `D3D12_RESOURCE_STATE_DEPTH_WRITE` for a depth/stencil clear or `D3D12_RESOURCE_STATE_UNORDERED_ACCESS` for either UAV clear. The debug layer reports an error for an incorrect state.

For `ClearDepthStencilView`, the `D3D12_RESOURCE_STATE_DEPTH_WRITE` requirement applies only to the aspects selected by `ClearFlags`, even when the view includes both depth and stencil.

If the runtime rejects the arguments to a descriptor-based clear method, [Close](execution.md#close) returns `E_INVALIDARG`.

<a id="clear-conversion"></a>

### Render target conversion precision

`ClearRenderTargetView` converts each floating-point value in `ColorRGBA` to the format of the corresponding channel in the render target view. For example, `1.0f` writes `255` to an 8-bit UNORM channel and `1` to an 8-bit UINT channel.

Color values are converted/clamped to the destination format as appropriate per Direct3D conversion rules. E.g. if the format of the view is R8G8B8A8\_UNORM, inputs are clamped to 0.0f to 1.0f (NaN to 0).

If the format is integer, such as R8G8B8A8\_UINT, inputs are taken as integral floats, so 235.0f maps to 235 (fractions rounded to zero, out of range/INF values clamped to target range, NaN to 0).

The floating point values passed in through the DDI must be converted to the
fully qualified format type of the View desired to be cleared. The
standard [type conversion rules](numeric-and-data-rules.md#numeric-3-2) indicate how to convert
to most values; but these conversion rules do not explicitly handle the case where the
destination fixed point format contains more integer bits than the floating point format
mantissa. When converting these floating point values to a format such as
DXGI\_FORMAT\_R32G32B32A32\_UINT or \_SINT, the closest value is chosen. When the original floating
point absolute value is larger than 2<sup>24</sup>, the least significant bits of the destination
are to be filled with 0's for \_UINT and positive \_SINT; or 1's for negative \_SINT values.

<a id="clearrendertargetview"></a>

### ID3D12GraphicsCommandList::ClearRenderTargetView

#### Declaration

```cpp
void ClearRenderTargetView(
    D3D12_CPU_DESCRIPTOR_HANDLE RenderTargetView,
    const FLOAT ColorRGBA[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

Sets the selected elements of the render target view to one color.

#### Parameters

[`RenderTargetView`](binding.md#descriptor-heaps)

[in] Specifies the CPU descriptor handle identifying the render target view to be cleared.

`ColorRGBA`

[in] A 4-component array that represents the color to fill the render target with.

`NumRects`

[in] The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

[in] An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. See [rectangle selection](#clear-regions).

#### Return values

None

#### Operation requirements

**ClearRenderTargetView** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

<a id="d3d12-clear-flags"></a>

### D3D12_CLEAR_FLAGS

When clearing a depth/stencil view with [`ClearDepthStencilView`](#cleardepthstencilview) or [`ClearBoundDepthStencilView`](#clearbounddepthstencilview), the application must select depth, stencil or both in `ClearFlags`.

#### Declaration

```cpp
typedef enum D3D12_CLEAR_FLAGS {
  D3D12_CLEAR_FLAG_DEPTH = 0x1,
  D3D12_CLEAR_FLAG_STENCIL = 0x2
} D3D12_CLEAR_FLAGS;
```

#### Constants

| Constant | Meaning |
| --- | --- |
| `D3D12_CLEAR_FLAG_DEPTH` | Indicates the depth buffer should be cleared. |
| `D3D12_CLEAR_FLAG_STENCIL` | Indicates the stencil buffer should be cleared. |

<a id="cleardepthstencilview"></a>

### ID3D12GraphicsCommandList::ClearDepthStencilView

#### Declaration

```cpp
void ClearDepthStencilView(
    D3D12_CPU_DESCRIPTOR_HANDLE DepthStencilView,
    D3D12_CLEAR_FLAGS ClearFlags,
    FLOAT Depth,
    UINT8 Stencil,
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

Clears the depth-stencil resource.

#### Parameters

[`DepthStencilView`](binding.md#descriptor-heaps)

[in] Describes the CPU descriptor handle identifying the depth-stencil view to be cleared.

[`ClearFlags`](#d3d12-clear-flags)

[in] A combination of [D3D12_CLEAR_FLAGS](#d3d12-clear-flags) values that are combined by using a bitwise OR operation. The resulting value identifies the type of data to clear (depth buffer, stencil buffer, or both).

`Depth`

[in] A value to clear the depth buffer with. This value will be clamped between 0 and 1.

`Stencil`

[in] A value to clear the stencil buffer with.

`NumRects`

[in] The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

[in] An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. See [rectangle selection](#clear-regions).

#### Return values

None

#### Operation requirements

Only direct command lists support this operation.

**ClearDepthStencilView** may be used to initialize resources which alias the same heap memory. See [CreatePlacedResource](resources.md#create-placed-resource).

<a id="uav-clear-values"></a>

### UAV clear values, descriptors and counter storage

`ClearRenderTargetView` and `ClearDepthStencilView` identify the view with a CPU descriptor handle. Both UAV clear methods require a CPU descriptor handle, a GPU descriptor handle and the resource pointer. Implementations use different combinations of these inputs to perform the clear.

The CPU and GPU UAV descriptors must describe the same view of `pResource`. The GPU descriptor must be initialized in the currently bound shader-visible CBV/SRV/UAV heap. The CPU descriptor must be initialized in a separate non-shader-visible heap. See [descriptor population](binding.md#descriptor-population) and [descriptor heaps](binding.md#descriptor-heaps).

A fixed-function clear may require the driver to read the CPU descriptor. Shader-visible heaps can use `WRITE_COMBINE` memory, as upload heaps do, which makes CPU reads prohibitively slow.

D3D12 does not guarantee implicit ordering between UAV clears or between UAV clears and other UAV accesses. The application must issue [barriers](synchronization.md#resource-operation-barriers) as needed to order dependent operations. In contrast, `ClearDepthStencilView` and `ClearRenderTargetView` respect command list ordering like draw commands.

**Compatibility note:** Historically, some drivers have serialized UAV clears with other accesses to the same resource. Existing D3D12 applications and the D3D11On12 mapping layer rely on this behavior. In particular, D3D11On12 can issue consecutive UAV clears, or a UAV clear and a draw or dispatch accessing the same UAV, without an intervening UAV barrier. Drivers that omit this implicit synchronization risk breaking existing applications.

`ClearUnorderedAccessViewUint` copies the low bits of each `Values[i]` to the corresponding channel without format conversion. The number of bits copied is the channel width. For example, each channel of `R8G8B8A8_UNORM` receives eight bits. A raw buffer view uses only `Values[0]`, repeated in 32-bit elements. For an `R8_UNORM` UAV, `ClearUnorderedAccessViewUint` with `Values[0] == 0xff` writes the bit pattern `0xff`.

For an [interleaved D32S8 UAV](formats.md#d32s8-uavs), the application must set the upper 24 bits of `Values[1]` to zero when calling `ClearUnorderedAccessViewUint`.

<a id="clearing-feedback-maps"></a>

For a [sampler feedback map](common-shader-internals.md#feedback-map-interpretation), `ClearUnorderedAccessViewUint` ignores `Values` and `pRects` and clears the entire map to indicate that no mips were requested.

* If transcoded, a cleared MinMip feedback map consists of all 255 (0xFF) values.
* If transcoded, a cleared MipRegionUsed feedback map consists of all 0 values.

To set specific feedback values, use [ResolveSubresourceRegion](#resolvesubresourceregion) with `D3D12_RESOLVE_MODE_ENCODE_SAMPLER_FEEDBACK`.

`ClearUnorderedAccessViewFloat` clears a UAV with a float value. It only works on FLOAT, UNORM, and SNORM UAVs, with format conversion from FLOAT to \*NORM where appropriate.

Neither UAV clear method accepts structured buffer UAVs.

Float clears convert values to the destination format and clamp them to the representable range for UNORM and SNORM formats. The runtime converts denormals to zero even when the debug layer reports a diagnostic.

<a id="counter-interactions"></a>

#### Counter interactions

Clearing a UAV does not reset its [counter](binding.md#buffer-uav). The counter occupies four bytes of application-owned buffer storage, possibly in a separate resource. To initialize, copy or read the counter, operate on those bytes directly. Clearing a view that covers those bytes overwrites them.

Copying the data resource does not implicitly copy a separate `pCounterResource`. Copying a buffer range that includes counter storage does copy those bytes. See [buffer UAVs](binding.md#buffer-uav).

For example, the application can copy the four counter bytes into the count buffer for `ExecuteIndirect`. It must [synchronize the copy with the indirect read](indirect-execution.md#argument-initialization) so that `ExecuteIndirect` reads the updated count.

<a id="clearunorderedaccessviewuint"></a>

### ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint

#### Declaration

```cpp
void ClearUnorderedAccessViewUint(
    D3D12_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    ID3D12Resource* pResource,
    const UINT Values[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

Clears the selected elements of the unordered access view using the supplied [integer values](#uav-clear-values). For [sampler feedback maps](#clearing-feedback-maps), the method clears the entire map.

#### Parameters

[`ViewGPUHandleInCurrentHeap`](binding.md#descriptor-heaps)

[in] A [D3D12_GPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) that references an initialized descriptor for the unordered access view (UAV) that is to be cleared. This descriptor must be in a shader-visible descriptor heap, which must be set on the command list via [SetDescriptorHeaps](binding.md#descriptor-heaps).

[`ViewCPUHandle`](binding.md#descriptor-heaps)

[in] A [D3D12_CPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) in a non-shader visible descriptor heap that references an initialized descriptor for the unordered access view (UAV) that is to be cleared.

[`pResource`](resources.md#resource-storage)

[in] A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the unordered access view (UAV) resource to clear.

`Values`

[in] A 4-component array containing the values to fill the unordered access view resource with.

`NumRects`

[in] The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

[in] An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. See [rectangle selection](#clear-regions).

#### Return values

None

<a id="clearunorderedaccessviewfloat"></a>

### ID3D12GraphicsCommandList::ClearUnorderedAccessViewFloat

#### Declaration

```cpp
void ClearUnorderedAccessViewFloat(
    D3D12_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    ID3D12Resource* pResource,
    const FLOAT Values[4],
    UINT NumRects,
    const D3D12_RECT* pRects
    );
```

#### Behavior

Sets the selected elements of the unordered access view to the specified floating-point values. See [UAV clear values, descriptors and ordering](#uav-clear-values).

#### Parameters

[`ViewGPUHandleInCurrentHeap`](binding.md#descriptor-heaps)

[in] A [D3D12_GPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) that references an initialized descriptor for the unordered access view (UAV) that is to be cleared. This descriptor must be in a shader-visible descriptor heap, which must be set on the command list via [SetDescriptorHeaps](binding.md#descriptor-heaps).

[`ViewCPUHandle`](binding.md#descriptor-heaps)

[in] A [D3D12_CPU_DESCRIPTOR_HANDLE](binding.md#descriptor-heaps) in a non-shader visible descriptor heap that references an initialized descriptor for the unordered access view (UAV) that is to be cleared.

[`pResource`](resources.md#resource-storage)

[in] A pointer to the [ID3D12Resource](resources.md#resource-storage) interface that represents the unordered access view (UAV) resource to clear.

`Values`

[in] A 4-component array containing the values to fill the unordered access view resource with.

If you want to clear the UAV to a specific bit pattern, consider using [ID3D12GraphicsCommandList::ClearUnorderedAccessViewUint](#clearunorderedaccessviewuint).

`NumRects`

[in] The number of rectangles in the array that the *pRects* parameter specifies.

[`pRects`](rasterization.md#d3d12-rect)

[in] An array of **D3D12\_RECT** structures for the rectangles in the resource view to clear. See [rectangle selection](#clear-regions).

#### Return values

None

### Clear values and fill patterns

[`ClearBoundRenderTargetViews`](#clearboundrendertargetviews), [`ClearTextureSubresources`](#cleartexturesubresources) and [`FillBuffers`](#fillbuffers) take their values from `D3D12_CLEAR_DATA`. For a formatted operation, the format determines which components supply each channel. For a raw buffer fill, the application supplies the pattern in `Bytes`.

<a id="d3d12_clear_data"></a>

### D3D12_CLEAR_DATA

#### Declaration

```cpp
typedef struct D3D12_CLEAR_DATA
{
    union
    {
        FLOAT Floats[4];
        UINT Uints[4];
        INT Sints[4];
        BYTE Bytes[16];
    };
} D3D12_CLEAR_DATA;
```

#### Members

`Floats`

Floating-point values for floating-point and normalized components. The operation [converts each value to the destination format](numeric-and-data-rules.md#data-conversion). For example, a clear value of `1.0f` writes `0xFF` to an 8-bit UNORM channel.

`Uints`

Values for unsigned integer components. Copy the low bits of each value up to the width of the corresponding channel.

`Sints`

Signed integer values with the same bit selection as `Uints`.

`Bytes`

Array of 16 bytes used for clearing to raw values.

#### Component mapping

| DXGI_FORMAT                            | R           | G           | B           | A           |
|----------------------------------------|-------------|-------------|-------------|-------------|
| `DXGI_FORMAT_R32G32B32A32_FLOAT`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R32G32B32A32_UINT`        | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R32G32B32A32_SINT`        | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R32G32B32_FLOAT`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R32G32B32_UINT`           | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | N/A         |
| `DXGI_FORMAT_R32G32B32_SINT`           | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | N/A         |
| `DXGI_FORMAT_R16G16B16A16_FLOAT`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_UNORM`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_UINT`        | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R16G16B16A16_SNORM`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R16G16B16A16_SINT`        | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R32G32_FLOAT`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R32G32_UINT`              | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32G32_SINT`              | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32_FLOAT_X8X24_TYPELESS` | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_X32_TYPELESS_G8X24_UINT`  | N/A         | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R10G10B10A2_UNORM`        | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R10G10B10A2_UINT`         | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R11G11B10_FLOAT`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R8G8B8A8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_UINT`            | `Uints[0]`  | `Uints[1]`  | `Uints[2]`  | `Uints[3]`  |
| `DXGI_FORMAT_R8G8B8A8_SNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_R8G8B8A8_SINT`            | `Sints[0]`  | `Sints[1]`  | `Sints[2]`  | `Sints[3]`  |
| `DXGI_FORMAT_R16G16_FLOAT`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_UNORM`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_UINT`              | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_SNORM`             | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R16G16_SINT`              | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R32_FLOAT`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R32_UINT`                 | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R32_SINT`                 | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R24_UNORM_X8_TYPELESS`    | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_X24_TYPELESS_G8_UINT`     | N/A         | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_UNORM`               | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_UINT`                | `Uints[0]`  | `Uints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_SNORM`               | `Floats[0]` | `Floats[1]` | N/A         | N/A         |
| `DXGI_FORMAT_R8G8_SINT`                | `Sints[0]`  | `Sints[1]`  | N/A         | N/A         |
| `DXGI_FORMAT_R16_FLOAT`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_UNORM`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_UINT`                 | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_SNORM`                | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R16_SINT`                 | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_UNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_UINT`                  | `Uints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_SNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R8_SINT`                  | `Sints[0]`  | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_A8_UNORM`                 | N/A         | N/A         | N/A         | `Floats[3]` |
| `DXGI_FORMAT_R1_UNORM`                 | `Floats[0]` | N/A         | N/A         | N/A         |
| `DXGI_FORMAT_R9G9B9E5_SHAREDEXP`       | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_R8G8_B8G8_UNORM`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_G8R8_G8B8_UNORM`          | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B5G6R5_UNORM`             | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B5G5R5A1_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8A8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8X8_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B8G8R8A8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |
| `DXGI_FORMAT_B8G8R8X8_UNORM_SRGB`      | `Floats[0]` | `Floats[1]` | `Floats[2]` | N/A         |
| `DXGI_FORMAT_B4G4R4A4_UNORM`           | `Floats[0]` | `Floats[1]` | `Floats[2]` | `Floats[3]` |

Floating point values for `DXGI_FORMAT_R9G9B9E5_SHAREDEXP` must be converted per specified [FLOAT -> RGBE Conversion rules](numeric-and-data-rules.md#numeric-19-3-2-2).

Depth stencil formats use the same `D3D12_CLEAR_DATA` members and indices as the corresponding RGBA format in the same typeless families.

| DXGI_FORMAT                        | D           | S          |
|------------------------------------|-------------|------------|
| `DXGI_FORMAT_D32_FLOAT_S8X24_UINT` | `Floats[0]` | `Uints[1]` |
| `DXGI_FORMAT_D32_FLOAT`            | `Floats[0]` | N/A        |
| `DXGI_FORMAT_D24_UNORM_S8_UINT`    | `Floats[0]` | `Uints[1]` |
| `DXGI_FORMAT_D16_UNORM`            | `Floats[0]` | N/A        |

For YUV formats the caller must convert components to normalized values and supply their raw bits in `Uints`. Each stored component uses the low bits up to its width. Only one value per channel is needed regardless of interleaving.

| YUV DXGI_FORMATS   | Y          | U          | V          | A          |
|--------------------|------------|------------|------------|------------|
| `DXGI_FORMAT_AYUV` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_Y410` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_Y416` | `Uints[0]` | `Uints[1]` | `Uints[2]` | `Uints[3]` |
| `DXGI_FORMAT_NV12` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_P010` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_P016` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_YUY2` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_Y210` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |
| `DXGI_FORMAT_Y216` | `Uints[0]` | `Uints[1]` | `Uints[2]` | N/A        |

For block-compressed formats use the low bytes of `Bytes` up to the size of one encoded block. Palettized formats, video decode output-only formats and sampler feedback formats are not supported.

<a id="bound-clears"></a>

### Clearing bound outputs

The bound clear methods use the [current output bindings](command-list-state.md#output-bindings), including the attachments of an [open render pass](output-merger.md#render-pass-operation-surface). A region is a [box](#d3d12-box) in the bound view. In an array view, `front` and `back` are offsets from `FirstArraySlice`. `front` selects the first slice to clear and `back` is one past the last.

At each pixel, bound clears follow raster order with other bound clears, draws and draw-type `ExecuteIndirect` commands. Consecutive raster writes to the same output need no intervening barrier. Render targets use `D3D12_BARRIER_LAYOUT_RENDER_TARGET`. Depth/stencil aspects being cleared use `D3D12_BARRIER_LAYOUT_DEPTH_STENCIL_WRITE`.

For other dependent accesses, the application must use enhanced barriers with the [depth/stencil or render target synchronization and access scopes](synchronization.md#resource-operation-barriers) for the affected output, or aggregates that cover them.

Neither method initializes a tiled or placed resource. Before clearing an aliased or tiled output, the application must initialize its render target or depth metadata using an enhanced barrier with `D3D12_TEXTURE_BARRIER_FLAG_DISCARD`.

<a id="bound-clears-with-fallback"></a>

#### Bound clears with fallback

The [runtime fallback](#async-runtime-fallback) preserves the application's graphics state and predication. When it uses draws, it issues one draw per nonempty region after clipping. These draws count toward active occlusion and pipeline statistics queries.

Inside a render pass, the fallback uses draws. The runtime records `E_FAIL` if a region extends beyond the smallest bound output or if the runtime cannot restore the application's graphics state. It records `E_INVALIDARG` if the bound outputs differ in sample count or quality.

Outside a render pass, the fallback uses legacy clears instead of draws in those cases. The [render target conversion rules](#clear-conversion) can then prevent an exact clear. The fallback also uses legacy clears for whole depth/stencil views and for whole render target views when all selected formats are floating-point and all values are finite and not subnormal. Other valid clears use draws.

The runtime records `E_FAIL` for a bound clear while a render pass is suspended. It records `E_INVALIDARG` for clearing a read-only depth or stencil aspect or an aspect with `NO_ACCESS` beginning access inside a render pass. [`Close`](execution.md#close) reports recording errors.

The application can reuse the CPU descriptors after `OMSetRenderTargets` or `BeginRenderPass` returns. It must keep the bound resources alive until GPU use completes.

<a id="clearbounddepthstencilview"></a>

### ID3D12GraphicsCommandList12::ClearBoundDepthStencilView

#### Declaration

```cpp
void ClearBoundDepthStencilView(
    D3D12_CLEAR_FLAGS ClearFlags,
    FLOAT Depth,
    UINT8 Stencil,
    UINT NumRegions,
    const D3D12_BOX* pRegions
    );
```

#### Behavior

Clears the selected aspects of the [bound depth/stencil view](#bound-clears). The application must bind the view before clearing it. The selected aspects require [depth/stencil write access](synchronization.md#resource-operation-barriers).

#### Parameters

[`ClearFlags`](#d3d12-clear-flags)

[in] Specify `D3D12_CLEAR_FLAG_DEPTH`, `D3D12_CLEAR_FLAG_STENCIL` or their bitwise OR.

`Depth`

[in] A value to clear the depth buffer with. This value will be clamped between 0 and 1.

`Stencil`

[in] A value to clear the stencil buffer with. This value is ignored if the format of the view being cleared does not include stencil.

`NumRegions`

[in] Number of boxes in `pRegions`. Use zero for a full clear.

[`pRegions`](#d3d12-box)

[in, optional] Array of regions in the view. Regions are clamped to the dimensions of the subresource. This pointer must be `NULL` exactly when `NumRegions` is zero. In that case the method clears the entire view.

The debug layer reports overlapping boxes within the depth/stencil view.

#### Return values

None

<a id="clearboundrendertargetviews"></a>

### ID3D12GraphicsCommandList12::ClearBoundRenderTargetViews

#### Declaration

```cpp
void ClearBoundRenderTargetViews(
    UINT RenderTargetMask,
    const D3D12_CLEAR_DATA* pClearValues,
    const UINT* pNumRegions,
    const D3D12_BOX* const* ppRegions
    );
```

#### Behavior

Clears the selected [bound render target views](#bound-clears) in one command. Each selected slot must have a render target bound with [render target access](synchronization.md#resource-operation-barriers). The slot index selects the corresponding entries in all arrays. For example, mask `0x5` uses entries 0 and 2, not entries 0 and 1.

Inside a render pass, render target slot `i` is the `i`th render target that the render pass binds for drawing. Render targets whose beginning access is `D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_NO_ACCESS`, `D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_SRV`, or `D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_PRESERVE_LOCAL_UAV` aren't bound for drawing, so the render targets after them move down a slot.

#### Parameters

`RenderTargetMask`

[in] Bits 0–7 correspond to slots 0–7. The application must select at least one slot and set bits 8–31 to zero.

[`pClearValues`](#d3d12_clear_data)

[in] Clear values indexed by slot. The declared array extent is eight entries. Integer components require `Uints` or `Sints`, not `Floats`.

`pNumRegions`

[in, optional] Region counts indexed by slot, with a declared extent of eight entries. If `NULL`, all selected views are cleared in full and `ppRegions` must be `NULL`.

[`ppRegions`](#d3d12-box)

[in, optional] Pointers to box arrays indexed by slot, with a declared extent of eight entries. A positive count for a selected slot requires both `ppRegions` and the corresponding pointer to be non-null. Use a zero count and a null entry to clear a selected view in full.

For each selected render target, the debug layer reports overlapping boxes in that target’s region array.

#### Return values

None

<a id="d3d12_clear_texture_desc"></a>

### D3D12_CLEAR_TEXTURE_DESC

#### Declaration

```cpp
typedef struct D3D12_CLEAR_TEXTURE_DESC
{
    ID3D12Resource* pTexture;
    UINT SubresourceIndex;
    D3D12_CLEAR_DATA ClearValue;
    DXGI_FORMAT Format;
    const D3D12_BOX* pRegion;
} D3D12_CLEAR_TEXTURE_DESC;
```

#### Members

[`pTexture`](resources.md#resource-storage)

[in] Pointer to the texture containing the subresource being cleared.

`SubresourceIndex`

[in] Index of the subresource to clear. A single index can select an individual plane. Use `0xFFFFFFFF` with the full resource format to select all subresources, including all planes.

[`ClearValue`](#d3d12_clear_data)

[in] Value to set in the cleared data. Interpretation of this data depends on the value of `Format`.

`Format`

[in] `DXGI_FORMAT_UNKNOWN` selects the resource creation format. The effective clear format must be typed. The debug layer checks that it belongs to the resource format family or appears in the explicit cast list.

[`pRegion`](#d3d12-box)

[in, optional] Box to clear, or `NULL` for the entire selected subresource or subresources. The box cannot select a range of array slices. For an all-subresource clear a non-null box requires identical logical dimensions across all subresources, even if their physical plane sizes differ. Do not supply a box across multiple mip levels.

#### Region alignment

Each horizontal and vertical boundary must align to the largest corresponding block dimension among the selected subresources or equal the logical dimension. Block-compressed textures use 4 by 4 blocks. For video formats the most subsampled plane determines alignment. For example, in `YUY2` two horizontally adjacent pixels share chroma samples. A clear must cover whole pairs of pixels, but it can cover a single row. The table gives alignment for all planes together.

| Format             | Horiz Alignment | Vert Alignment |
|--------------------|-----------------|----------------|
| `DXGI_FORMAT_AYUV` | 1               | 1              |
| `DXGI_FORMAT_Y410` | 1               | 1              |
| `DXGI_FORMAT_Y416` | 1               | 1              |
| `DXGI_FORMAT_NV12` | 2               | 2              |
| `DXGI_FORMAT_P010` | 2               | 2              |
| `DXGI_FORMAT_P016` | 2               | 2              |
| `DXGI_FORMAT_YUY2` | 2               | 1              |
| `DXGI_FORMAT_Y210` | 2               | 1              |
| `DXGI_FORMAT_Y216` | 2               | 1              |

<a id="cleartexturesubresources"></a>

### ID3D12GraphicsCommandList12::ClearTextureSubresources

#### Declaration

```cpp
void ClearTextureSubresources(
    UINT NumClearDescs,
    const D3D12_CLEAR_TEXTURE_DESC* pClearDescs
    );
```

#### Behavior

Clears a set of texture subresource regions. Each selected subresource requires [copy destination access](synchronization.md#resource-operation-barriers). The texture need not allow render target or unordered access use. When the selected subresources use different layouts, barriers must cover the accesses for all affected layouts in the command buffer execution scope. The debug layer reports overlapping destinations.

##### Texture clear fallback

The application must synchronize the destination using `COPY` / `COPY_DEST` whether the [runtime fallback](#async-runtime-fallback) copies the clear value or clears the texture in place. An in-place clear restores the original layout.

For MSAA textures, the fallback requires an unprotected direct command list, an unprotected texture and support for rendering with the specified format, sample count and quality.

Without programmable sample positions, the fallback cannot [copy into part of a depth/stencil or MSAA subresource](#copytextureregion). The fallback clears part of such a subresource in place. The command list must be direct and both the list and texture must be unprotected. The texture must support the corresponding RTV or DSV, must not be 1D or allow simultaneous access, and must have a single plane if it is a color texture. An in-place clear requires a layout known to the runtime (`COMMON`, `COPY_DEST` or their direct queue variants). For single-sample textures the view clear must produce the exact requested bits.

If these requirements are not met, or if a required pattern copy cannot represent the format or region, [`Close`](execution.md#close) returns `E_FAIL`.

#### Parameters

`NumClearDescs`

[in] Number of entries in `pClearDescs`. Must be greater than zero.

[`pClearDescs`](#d3d12_clear_texture_desc)

[in] Pointer to an array of `NumClearDescs` `D3D12_CLEAR_TEXTURE_DESC` elements.

#### Return values

None

<a id="d3d12_fill_buffer_desc"></a>

### D3D12_FILL_BUFFER_DESC

#### Declaration

```cpp
typedef struct D3D12_FILL_BUFFER_DESC
{
    ID3D12Resource* pBuffer;
    UINT64 Offset;
    D3D12_CLEAR_DATA FillValue;
    DXGI_FORMAT Format;
    UINT RawPatternSizeInBytes;
    UINT RepeatCount;
} D3D12_FILL_BUFFER_DESC;
```

#### Members

[`pBuffer`](resources.md#resource-storage)

[in] Pointer to buffer memory to be filled.

`Offset`

[in] Byte offset to the start of the fill region. Align to one byte for a one-byte pattern, two bytes for a two-byte pattern and four bytes for larger patterns.

[`FillValue`](#d3d12_clear_data)

[in] Value to use for fill pattern. If `Format` is `DXGI_FORMAT_UNKNOWN`, the fill pattern is taken from the least significant `RawPatternSizeInBytes` bytes contained in `FillValue.Bytes`. Otherwise, the value is interpreted according to `Format`.

`Format`

[in] Use `DXGI_FORMAT_UNKNOWN` for raw data or a typed format with `D3D12_FORMAT_SUPPORT1_BUFFER`. Formatted fills of tiled buffers require a texel size of 1, 2, 4, 8 or 16 bytes.

`DXGI_FORMAT_R1_UNORM` is not supported by `FillBuffers`. This restriction applies even when `RepeatCount` is zero.

`RawPatternSizeInBytes`

[in] For raw data the size must be 1, 2, 4, 8, 12 or 16 bytes. Tiled buffers exclude 12-byte patterns. For formatted data this member must be zero.

`RepeatCount`

[in] The number of times to repeat the fill pattern contiguously, starting at `Offset`. The debug layer reports `D3D12_MESSAGE_ID_FILLBUFFERS_INVALID_FILL_RANGE` if the requested range extends beyond the buffer. If a repetition would not fully fit within the buffer, it is omitted and the remaining buffer contents are left unchanged.

<a id="fillbuffers"></a>

### ID3D12GraphicsCommandList12::FillBuffers

#### Declaration

```cpp
void FillBuffers(
    UINT NumFillDescs,
    const D3D12_FILL_BUFFER_DESC* pFillDescs
    );
```

#### Behavior

Fills buffer memory with repeating patterns. Overlapping buffer fill regions in a single `FillBuffers` operation can result in nondeterministic data. The debug layer may report overlapping regions.

##### Buffer fill fallback

The application must synchronize the destination using `COPY` / `COPY_DEST` even when the [runtime fallback](#async-runtime-fallback) uses a compute shader. The fallback preserves the application's compute state.

#### Parameters

`NumFillDescs`

[in] Number of entries in `pFillDescs`. Must be greater than zero.

[`pFillDescs`](#d3d12_fill_buffer_desc)

[in] Pointer to an array of `NumFillDescs` `D3D12_FILL_BUFFER_DESC` elements.

#### Return values

None

<a id="discard-commands"></a>

## Resource discard

<a id="discard-initialization"></a>

`DiscardResource` is a legacy method with two uses:

* **Initialize metadata.** Discarding an entire subresource can [initialize render target or depth/stencil metadata](synchronization.md#legacy-aliasing) without defining the pixel values. Applications using enhanced barriers should instead set [`D3D12_TEXTURE_BARRIER_FLAG_DISCARD`](synchronization.md#d3d12_texture_barrier_flag_discard) on a texture barrier.
* **Avoid unnecessary loads and stores.** `DiscardResource` hints that a tile-based renderer can skip loading or storing an attachment. Applications should instead specify the attachment's beginning and ending access in the render pass. Use [`D3D12_RENDER_PASS_BEGINNING_ACCESS_TYPE_DISCARD`](output-merger.md#d3d12_render_pass_beginning_access_discard) when the pass does not need the previous contents. Use [`D3D12_RENDER_PASS_ENDING_ACCESS_TYPE_DISCARD`](output-merger.md#d3d12_render_pass_ending_access_discard) when subsequent work does not need the results.

For example, if the application resolves a multisampled render target and immediately discards it, a tile-based renderer may resolve each tile as it finishes without writing out the multisampled tile data. An immediate discard requires less driver look-ahead than a discard at the next binding.

Multi-GPU systems can also benefit from discard semantics, such as in cases where separate frames are rendered on different GPUs, avoiding the need for cross-GPU data copies.

Video command lists use the same discard hint and initialization rules as [graphics command lists](#discardresource). The DIRECT and COMPUTE resource flag and state requirements apply only to the graphics method. Video discard is [unpredicated](counters-queries-and-predication.md#predication-operation-matrix).

<a id="d3d12-discard-region"></a>

### D3D12_DISCARD_REGION

#### Declaration

```cpp
typedef struct D3D12_DISCARD_REGION {
  UINT             NumRects;
  const D3D12_RECT *pRects;
  UINT             FirstSubresource;
  UINT             NumSubresources;
} D3D12_DISCARD_REGION;
```

#### Members

`NumRects`

The number of rectangles in the array that the **pRects** member specifies.

`pRects`

An array of `NumRects` [rectangles](rasterization.md#d3d12-rect). If `NumRects` is zero, `pRects` may be null and [DiscardResource](#discardresource) discards the entire selected subresource range. A nonzero count requires the array.

The application cannot rely on a rectangular discard to initialize the area outside the rectangles.

`FirstSubresource`

Index of the first subresource in the resource to discard.

`NumSubresources`

The number of subresources in the resource to discard.

The interval of `NumSubresources` starting at `FirstSubresource` must fit within the resource without integer overflow. Zero selects no subresources. If `NumRects` is nonzero and the resource has multiple mip levels, `NumSubresources` must be one.

#### Remarks

Rectangular discard supports buffer resources and 2D texture subresources. A buffer's width is measured in bytes. Its other dimensions retain the [one-dimensional buffer extent](resources.md#buffer-description). Rectangle bounds and the selected subresource interval must be valid. If rectangles are supplied, all selected subresources must have the same dimensions. If the resource also has multiple mip levels, `NumSubresources` must be one. This is a strict usage restriction, including when two array slices would have equal dimensions.

<a id="discardresource"></a>

### ID3D12GraphicsCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
    );
```

#### Behavior

Indicates that the contents of a resource don't need to be preserved. The implementation may still load or store those contents. Discarding a full subresource can also [initialize its metadata](#discard-initialization).

Discard does not request a fill with zero or the optimized clear value. Contents in a discarded region are undefined until written or initialized by an appropriate later operation.

#### Parameters

[`pResource`](resources.md#resource-storage)

[in] A pointer to the [ID3D12Resource](resources.md#resource-storage) interface for the resource to discard.

[`pRegion`](#d3d12-discard-region)

[in, optional] A null `pRegion` selects the whole resource. Otherwise, [`D3D12_DISCARD_REGION`](#d3d12-discard-region) selects the regions to discard.

#### Return values

None

<a id="discard-access-requirements"></a>

#### Operation requirements

With enhanced barriers, a direct command list requires render target access and layout for render target resources and writable depth/stencil access and layout for depth/stencil resources. A compute command list requires unordered access and the `D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS` flag.

To initialize a texture subresource directly in the layout needed for its next use, the application can use a [texture barrier with `D3D12_TEXTURE_BARRIER_FLAG_DISCARD`](synchronization.md#d3d12_texture_barrier_flag_discard) instead of `DiscardResource`. Set `LayoutBefore` to `D3D12_BARRIER_LAYOUT_UNDEFINED` and `LayoutAfter` to a layout valid for the resource and command list type.

##### Legacy resource states

For [D3D12_COMMAND_LIST_TYPE_DIRECT](execution.md#command-list-types), the following two rules apply:

- When a resource has the [D3D12_RESOURCE_FLAG_ALLOW_RENDER_TARGET](resources.md#d3d12-resource-flags) flag, **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_RENDER_TARGET](synchronization.md#d3d12-resource-states) resource barrier state.
- When a resource has the [D3D12_RESOURCE_FLAG_ALLOW_DEPTH_STENCIL](resources.md#d3d12-resource-flags) flag, **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_DEPTH_WRITE](synchronization.md#d3d12-resource-states).

For [D3D12_COMMAND_LIST_TYPE_COMPUTE](execution.md#command-list-types), the following rule applies:
- The resource must have the [D3D12_RESOURCE_FLAG_ALLOW_UNORDERED_ACCESS](resources.md#d3d12-resource-flags) flag, and **DiscardResource** must be called when the discarded subresource regions are in the [D3D12_RESOURCE_STATE_UNORDERED_ACCESS](synchronization.md#d3d12-resource-states) resource barrier state.

<a id="id3d12videodecodecommandlist-discardresource"></a>

### ID3D12VideoDecodeCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

Indicates that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as [ResourceBarrier](synchronization.md#decode-resource-barrier).

#### Parameters

[`pResource`](resources.md#resource-storage)

[in] Identifies the resource.

[`pRegion`](#d3d12-discard-region)

[in, optional] A null pointer selects the whole resource.

#### Return values

This method does not return a value.

<a id="id3d12videoprocesscommandlist-discardresource"></a>

### ID3D12VideoProcessCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

Indicates that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as [ResourceBarrier](synchronization.md#process-resource-barrier).

#### Parameters

[`pResource`](resources.md#resource-storage)

[in] Identifies the resource.

[`pRegion`](#d3d12-discard-region)

[in, optional] A null pointer selects the whole resource.

#### Return values

This method does not return a value.

<a id="id3d12videoencodecommandlist-discardresource"></a>

### ID3D12VideoEncodeCommandList::DiscardResource

#### Declaration

```cpp
void DiscardResource(
    ID3D12Resource* pResource,
    const D3D12_DISCARD_REGION* pRegion
);
```

#### Behavior

Indicates that the current contents of a resource can be discarded.  The current contents of the resource are no longer valid allowing optimizations for subsequent operations such as [ResourceBarrier](synchronization.md#encode-resource-barrier).

#### Parameters

[`pResource`](resources.md#resource-storage)

[in] Identifies the resource.

[`pRegion`](#d3d12-discard-region)

[in, optional] A null pointer selects the whole resource.

#### Return values

This method does not return a value.

<a id="matrix-layout-conversion"></a>

## Matrix layout conversion

[ConvertLinearAlgebraMatrix](#convertlinearalgebramatrix) converts the layout of matrices in GPU buffers. [GetLinearAlgebraMatrixConversionDestinationInfo](#getlinearalgebramatrixconversiondestinationinfo) determines the destination storage requirement.

<a id="matrix-layout"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT

#### Declaration

```cpp
typedef enum D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT
{
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL,
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL
} D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT;
```

#### Constants

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_ROW_MAJOR`

Elements of each row are consecutive.

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_COLUMN_MAJOR`

Elements of each column are consecutive.

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_MUL_OPTIMAL`

An implementation-dependent layout for multiplication.

`D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT_OUTER_PRODUCT_OPTIMAL`

An implementation-dependent layout for outer products.

<a id="matrix-dest-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO

#### Declaration

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO
{
    UINT DestSize;
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT DestLayout;
    UINT DestStride;
    UINT NumRows;
    UINT NumColumns;
    D3D12_LINEAR_ALGEBRA_DATATYPE DestDataType;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO;
```

#### Members

`DestSize`

[in, out] The size query writes the required number of bytes. For conversion, this field specifies the destination size in bytes. The storage required for an optimized layout can vary by implementation. Use the query result to allocate destination storage, then pass the updated description in the `DestInfo` member of the [conversion description](#matrix-conversion-info).

[`DestLayout`](#matrix-layout)

[in] Layout of the destination matrix.

`DestStride`

[in] Stride in bytes between successive rows for row-major layout or columns for column-major layout.

`NumRows`

[in] Number of rows in the matrix.

`NumColumns`

[in] Number of columns in the matrix.

[`DestDataType`](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_matrix_operation_support)

[in] Element type of the destination matrix.

<a id="getlinearalgebramatrixconversiondestinationinfo"></a>

### ID3D12Device17::GetLinearAlgebraMatrixConversionDestinationInfo

#### Declaration

```cpp
void GetLinearAlgebraMatrixConversionDestinationInfo(
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO* pDesc);
```

#### Behavior

The method writes the required destination size in bytes to `DestSize`. If the [linear algebra tier](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_support) is below `D3D12_LINEAR_ALGEBRA_TIER_1_0`, the method writes zero to `DestSize`.

#### Parameters

[`pDesc`](#matrix-dest-info)

[in, out] Pointer to the destination description.

#### Return values

None

<a id="matrix-src-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO

#### Declaration

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO
{
    UINT SrcSize;
    D3D12_LINEAR_ALGEBRA_DATATYPE SrcDataType;
    D3D12_LINEAR_ALGEBRA_MATRIX_LAYOUT SrcLayout;
    UINT SrcStride;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO;
```

#### Members

`SrcSize`

[in] Length of the source data in bytes.

[`SrcDataType`](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_matrix_operation_support)

[in] Element type of the source matrix.

[`SrcLayout`](#matrix-layout)

[in] Layout of the source matrix.

`SrcStride`

[in] Stride in bytes between successive rows for row-major layout or columns for column-major layout.

<a id="matrix-conversion-data"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA

#### Declaration

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA
{
    D3D12_GPU_VIRTUAL_ADDRESS DestVA;
    D3D12_GPU_VIRTUAL_ADDRESS SrcVA;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA;
```

#### Members

`DestVA`

[in, out] GPU virtual address of the destination matrix.

`SrcVA`

[in] GPU virtual address of the source matrix.

<a id="matrix-conversion-info"></a>

### D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO

#### Declaration

```cpp
typedef struct D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO {
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO      DestInfo;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO       SrcInfo;
    D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA           DataDesc;
} D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO;
```

#### Members

[`DestInfo`](#matrix-dest-info)

Destination description and dimensions of both matrices.

[`SrcInfo`](#matrix-src-info)

Source description for those dimensions.

[`DataDesc`](#matrix-conversion-data)

Buffer addresses. The application must keep the referenced storage valid [until GPU use completes](execution.md#lifetime).

<a id="convertlinearalgebramatrix"></a>

### ID3D12GraphicsCommandList13::ConvertLinearAlgebraMatrix

#### Declaration

```cpp
void ConvertLinearAlgebraMatrix(
    const D3D12_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO* pDesc,
    UINT DescCount);
```

#### Behavior

The method records a batch of matrix layout conversions. Each conversion reads a source buffer and writes a destination buffer. See [buffer access and states](synchronization.md#resource-operation-barriers).

Record conversions on a [direct or compute command list](execution.md#list-types-resources) outside a [render pass](output-merger.md#render-pass-operation-surface). The runtime records `E_FAIL` for any other command list type or if a pass is open or suspended. Otherwise, the runtime records `E_INVALIDARG` if the device does not support [linear algebra tier 1.0](devices-and-capabilities.md#d3d12_feature_data_linear_algebra_support) or higher. [Close](execution.md#close) reports the recording error.

#### Parameters

[`pDesc`](#matrix-conversion-info)

[in] Pointer to an array of `DescCount` conversion descriptions.

`DescCount`

[in] Number of descriptions in the array.

#### Return values

None

<a id="driver-contract"></a>

## Driver and hardware contract

<a id="driver-api-associations"></a>

### API associations and recording responsibilities

| Table | Slot | Signature | API operation |
|---|---|---|---|
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnCopyBufferRegion` | `PFND3D12DDI_COPYBUFFERREGION_0003` | [CopyBufferRegion](#copybufferregion) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnAtomicCopyBufferRegion` | `PFND3D12DDI_COPYBUFFERREGION_0003` | [AtomicCopyBufferUINT](#id3d12graphicscommandlist1-atomiccopybufferuint), [AtomicCopyBufferUINT64](#id3d12graphicscommandlist1-atomiccopybufferuint64) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnCopyTextureRegion` | `PFND3D12DDI_COPYTEXTUREREGION_0003` | [CopyTextureRegion](#copytextureregion) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnResourceCopy` | `PFND3D12DDI_RESOURCECOPY` | [CopyResource](#copyresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnCopyTiles` | `PFND3D12DDI_COPYTILES` | [CopyTiles](#copytiles) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnClearRenderTargetView` | `PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003` | [ClearRenderTargetView](#clearrendertargetview) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnClearDepthStencilView` | `PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003` | [ClearDepthStencilView](#cleardepthstencilview) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnClearUnorderedAccessViewUint` | `PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003` | [ClearUnorderedAccessViewUint](#clearunorderedaccessviewuint) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnClearUnorderedAccessViewFloat` | `PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003` | [ClearUnorderedAccessViewFloat](#clearunorderedaccessviewfloat) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnResourceResolveSubresource` | `PFND3D12DDI_RESOURCERESOLVESUBRESOURCE` | [ResolveSubresource](#resolvesubresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnResourceResolveSubresourceRegion` | `PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027` | [ResolveSubresourceRegion](#resolvesubresourceregion) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [DiscardResource](#discardresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0117` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [decode DiscardResource](#id3d12videodecodecommandlist-discardresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0117` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [process DiscardResource](#id3d12videoprocesscommandlist-discardresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0117` | `pfnDiscardResource` | `PFND3D12DDI_DISCARD_RESOURCE_0003` | [encode DiscardResource](#id3d12videoencodecommandlist-discardresource) |
| `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [WriteBufferImmediate](#id3d12graphicscommandlist2-writebufferimmediate) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_DECODE_0117` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [decode WriteBufferImmediate](#id3d12videodecodecommandlist-writebufferimmediate) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_PROCESS_0117` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [process WriteBufferImmediate](#id3d12videoprocesscommandlist-writebufferimmediate) |
| `D3D12DDI_COMMAND_LIST_FUNCS_VIDEO_ENCODE_0117` | `pfnWriteBufferImmediate` | `PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032` | [encode WriteBufferImmediate](#id3d12videoencodecommandlist-writebufferimmediate) |

Before returning, the driver must copy any layouts, boxes, rectangles and value arrays it needs to retain.

The runtime [normalizes the RTV and DSV clear values](#clear-regions) before passing them to the driver.

The driver must not perform significant CPU work proportional to the size of the copied data.

<a id="driver-availability"></a>

### Unrestricted copy alignment driver availability

Driver support for unrestricted copy alignments is reported via `UnrestrictedBufferTextureCopyPitchSupported` in `D3D12DDI_OPTIONS_DATA_0091` when `GetCaps` is called with `D3D12DDICAPS_TYPE_OPTIONS_0091`. This query is available starting with DDI version 0091.

<a id="driver-availability-1"></a>

### Cross-dimension copy driver availability

Support for copying between textures whose dimensionality does not match is required on drivers that report DDI version 0091 or greater.

<a id="driver-copy-types"></a>

### Copy placement and region structures

`D3D12DDIARG_PLACED_RESOURCE.Layout` selects the representation addressed by `pLayout` and must not be `D3D12DDI_RL_UNDEFINED`.

For `D3D12DDI_RL_SELECT_SUBRESOURCE`, placement `Offset` is a subresource index. For pitched buffer layouts it is a byte offset. The physical pitched description supplies block dimensions and row and slice pitches. The virtual pitched form also supplies logical dimensions. For buffer copies, `Dst` and `Src` pair driver buffer handles with byte offsets, and `SrcBytes` gives the byte count.

```cpp
typedef struct D3D12DDIARG_HRESOURCE_PLACEMENT
{
    D3D12DDI_HRESOURCE hResource;
    UINT64             Offset;
} D3D12DDIARG_HRESOURCE_PLACEMENT;
```

```cpp
typedef struct D3D12DDIARG_BUFFER_PLACEMENT
{
    union
    {
        D3D12DDIARG_HRESOURCE_PLACEMENT UMD;
    } BaseAddress;
} D3D12DDIARG_BUFFER_PLACEMENT;
```

```cpp
typedef enum D3D12DDI_RESOURCE_LAYOUT
{
    D3D12DDI_RL_UNDEFINED                           =     0,
    D3D12DDI_RL_PLACED_PHYSICAL_SUBRESOURCE_PITCHED =     1,
    D3D12DDI_RL_PLACED_VIRTUAL_SUBRESOURCE_PITCHED  =     2,

    // D3D11 compatibility:
    D3D12DDI_RL_SELECT_SUBRESOURCE                  =  0x40,
} D3D12DDI_RESOURCE_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_PLACED_RESOURCE
{
    D3D12DDI_RESOURCE_LAYOUT Layout; // Cannot be D3D12DDI_RL_UNDEFINED.
    CONST VOID*              pLayout;
} D3D12DDIARG_PLACED_RESOURCE;
```

```cpp
typedef struct D3D12DDIARG_PHYSICAL_SUBRESOURCE_PITCHED_LAYOUT
{
    DXGI_FORMAT Format;
    UINT        PhysicalWidth;  // Block dimensions
    UINT        PhysicalHeight; // Block dimensions
    UINT        PhysicalDepth;  // Block dimensions
    UINT        Pitch;
    UINT        SlicePitch;
} D3D12DDIARG_PHYSICAL_SUBRESOURCE_PITCHED_LAYOUT;
```

```cpp
typedef struct D3D12DDIARG_VIRTUAL_SUBRESOURCE_PITCHED_LAYOUT
{
    DXGI_FORMAT Format;
    UINT        VirtualWidth;
    UINT        VirtualHeight;
    UINT        VirtualDepth;
    UINT        PhysicalWidth;  // Block dimensions
    UINT        PhysicalHeight; // Block dimensions
    UINT        PhysicalDepth;  // Block dimensions
    UINT        Pitch;
    UINT        SlicePitch;
} D3D12DDIARG_VIRTUAL_SUBRESOURCE_PITCHED_LAYOUT;
```

See [tiled resource driver types](resources.md#tiled-driver-types).

```cpp
typedef enum D3D12DDI_TILE_COPY_FLAGS
{
    D3D12DDI_TILE_COPY_FLAG_NONE = 0x0, // Constant for no flags
    D3D12DDI_TILE_COPY_FLAG_NO_HAZARD = 0x1,
    D3D12DDI_TILE_COPY_FLAG_LINEAR_BUFFER_TO_SWIZZLED_TILED_RESOURCE = 0x2,
    D3D12DDI_TILE_COPY_FLAG_SWIZZLED_TILED_RESOURCE_TO_LINEAR_BUFFER = 0x4,
} D3D12DDI_TILE_COPY_FLAGS;
```

<a id="ddi-async-commands"></a>

### Native asynchronous commands

When the runtime selects the [native implementation](#async-commands), it uses `D3D12DDI_TABLE_TYPE_0114_ASYNC_COMMANDS` (feature version 1, core DDI `0114` or later). The [fallback](#async-runtime-fallback) bypasses these entries. The driver records the operations below using the driver command list handle.

| Driver entry | API operation |
|---|---|
| `pfnCopyBufferRegions` | [CopyBufferRegions](#copybufferregions) |
| `pfnCopyTextureRegions` | [CopyTextureRegions](#copytextureregions) |
| `pfnCopyResources` | [CopyResources](#copyresources) |
| `pfnCopyTilesAsync` | [CopyTilesAsync](#copytilesasync) |
| `pfnResolveSubresourceRegionAsync` | [ResolveSubresourceRegionAsync](#resolvesubresourceregionasync) |
| `pfnResolveQueryDataAsync` | [ResolveQueryDataAsync](counters-queries-and-predication.md#resolvequerydataasync) |
| `pfnClearBoundDepthStencilView` | [ClearBoundDepthStencilView](#clearbounddepthstencilview) |
| `pfnClearBoundRenderTargetViews` | [ClearBoundRenderTargetViews](#clearboundrendertargetviews) |
| `pfnClearTextureSubresources` | [ClearTextureSubresources](#cleartexturesubresources) |
| `pfnFillBuffers` | [FillBuffers](#fillbuffers) |

#### Copy arguments

For buffer copies the runtime pairs `pDests[i]` with `pSources[i]` and supplies the byte count in `pSizes[i]`. For texture copies it expands each API description into source and destination placements and a list of regions. A buffer endpoint uses the placed footprint. A texture endpoint identifies the texture subresource.

```cpp
typedef struct D3D12DDI_TEXTURE_COPY_REGION
{
    UINT DstOffsetX;
    UINT DstOffsetY;
    UINT DstOffsetZ;
    CONST D3D12DDI_BOX* pSrcBox;
} D3D12DDI_TEXTURE_COPY_REGION;

typedef struct D3D12DDI_TEXTURE_COPY_DESC
{
    D3D12DDIARG_BUFFER_PLACEMENT DstBufferPlacement;
    D3D12DDIARG_PLACED_RESOURCE DstPlacedResource;
    D3D12DDIARG_BUFFER_PLACEMENT SrcBufferPlacement;
    D3D12DDIARG_PLACED_RESOURCE SrcPlacedResource;
    UINT NumRegions;
    const D3D12DDI_TEXTURE_COPY_REGION *pRegions;
} D3D12DDI_TEXTURE_COPY_DESC;
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPY_BUFFER_REGIONS )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT NumRegions,
    _In_reads_(NumRegions) CONST D3D12DDIARG_BUFFER_PLACEMENT *pDests,
    _In_reads_(NumRegions) CONST D3D12DDIARG_BUFFER_PLACEMENT *pSources,
    _In_reads_(NumRegions) const UINT64 *pSizes
);

typedef VOID ( APIENTRY* PFND3D12DDI_COPY_TEXTURE_REGIONS )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT NumCopyDescs,
    _In_reads_(NumCopyDescs) const D3D12DDI_TEXTURE_COPY_DESC* pCopyDescs
);

typedef VOID ( APIENTRY* PFND3D12DDI_COPY_RESOURCES )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT NumSourceDestPairs,
    _In_reads_(NumSourceDestPairs) D3D12DDI_HRESOURCE* phDestResources,
    _In_reads_(NumSourceDestPairs) D3D12DDI_HRESOURCE* phSourceResources
);

typedef VOID ( APIENTRY* PFND3D12DDI_COPY_TILES_ASYNC )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HRESOURCE hTiledResource,
    const D3D12DDI_TILED_RESOURCE_COORDINATE* pTileRegionStartCoordinate,
    const D3D12DDI_TILE_REGION_SIZE* pTileRegionSize,
    D3D12DDI_HRESOURCE hBuffer,
    UINT64 BufferOffset,
    D3D12DDI_TILE_COPY_FLAGS Flags
);

typedef VOID ( APIENTRY* PFND3D12DDI_RESOLVE_SUBRESOURCE_REGION_ASYNC )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_HRESOURCE hDestResource,
    UINT DestSubresource,
    UINT DestX,
    UINT DestY,
    D3D12DDI_HRESOURCE hSourceResource,
    UINT SourceSubresource,
    const D3D12DDI_RECT* pSourceRect,
    DXGI_FORMAT Format,
    D3D12DDI_RESOLVE_MODE ResolveMode
);
```

#### Clear and fill arguments

The driver clamps regions of a bound depth/stencil clear to the dimensions of the subresource. `front` and `back` are relative to the view’s first array slice. For bound render targets, the bits of `RenderTargetMask` select the corresponding entries in the clear value and region arrays. For texture clears and buffer fills, the runtime passes the requested `Format` to the driver, including `DXGI_FORMAT_UNKNOWN`.

```cpp
typedef struct D3D12DDI_CLEAR_DATA
{
    union
    {
        FLOAT Floats[4];
        UINT Uints[4];
        INT Sints[4];
        BYTE Bytes[16];
    };
} D3D12DDI_CLEAR_DATA;

typedef enum D3D12DDI_CLEAR_FLAGS
{
    D3D12DDI_CLEAR_FLAG_DEPTH = 0x01,
    D3D12DDI_CLEAR_FLAG_STENCIL = 0x02,
} D3D12DDI_CLEAR_FLAGS;

typedef struct D3D12DDI_CLEAR_TEXTURE_DESC
{
    D3D12DDI_HRESOURCE hTexture;
    UINT SubresourceIndex;
    D3D12DDI_CLEAR_DATA ClearValue;
    DXGI_FORMAT Format;
    const D3D12DDI_BOX *pRegion;
} D3D12DDI_CLEAR_TEXTURE_DESC;

typedef struct D3D12DDI_FILL_BUFFER_DESC
{
    D3D12DDI_HRESOURCE hBuffer;
    UINT64 Offset;
    D3D12DDI_CLEAR_DATA FillValue;
    DXGI_FORMAT Format;
    UINT RawPatternSizeInBytes;
    UINT RepeatCount;
} D3D12DDI_FILL_BUFFER_DESC;
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_BOUND_DEPTH_STENCIL_VIEW )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    D3D12DDI_CLEAR_FLAGS ClearFlags,
    FLOAT Depth,
    UINT8 Stencil,
    UINT NumRegions,
    _In_reads_opt_(NumRegions) const D3D12DDI_BOX* pRegions
);

typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_BOUND_RENDER_TARGET_VIEWS )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT RenderTargetMask,
    _In_reads_(8) const D3D12DDI_CLEAR_DATA *pClearValues,
    _In_reads_opt_(8) const UINT *pNumRegions,
    _In_reads_opt_(8) const D3D12DDI_BOX * const* ppRegions
);

typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_TEXTURE_SUBRESOURCES )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT NumClearDescs,
    _In_reads_(NumClearDescs) const D3D12DDI_CLEAR_TEXTURE_DESC *pClearDescs
);

typedef VOID ( APIENTRY* PFND3D12DDI_FILL_BUFFERS )(
    D3D12DDI_HCOMMANDLIST hDrvCommandList,
    UINT NumFillDescs,
    _In_reads_(NumFillDescs) const D3D12DDI_FILL_BUFFER_DESC *pFillDescs
);
```

#### Asynchronous command table

See [PFND3D12DDI_RESOLVE_QUERY_DATA_ASYNC](counters-queries-and-predication.md#ddi-async-query) for the query resolve entry.

```cpp
typedef struct D3D12DDI_ASYNC_COMMANDS_FUNCS_0114
{
    PFND3D12DDI_COPY_BUFFER_REGIONS pfnCopyBufferRegions;
    PFND3D12DDI_COPY_TEXTURE_REGIONS pfnCopyTextureRegions;
    PFND3D12DDI_COPY_RESOURCES pfnCopyResources;
    PFND3D12DDI_COPY_TILES_ASYNC pfnCopyTilesAsync;
    PFND3D12DDI_RESOLVE_SUBRESOURCE_REGION_ASYNC pfnResolveSubresourceRegionAsync;
    PFND3D12DDI_RESOLVE_QUERY_DATA_ASYNC pfnResolveQueryDataAsync;
    PFND3D12DDI_CLEAR_BOUND_DEPTH_STENCIL_VIEW pfnClearBoundDepthStencilView;
    PFND3D12DDI_CLEAR_BOUND_RENDER_TARGET_VIEWS pfnClearBoundRenderTargetViews;
    PFND3D12DDI_CLEAR_TEXTURE_SUBRESOURCES pfnClearTextureSubresources;
    PFND3D12DDI_FILL_BUFFERS pfnFillBuffers;
} D3D12DDI_ASYNC_COMMANDS_FUNCS_0114;
```

<a id="ddi-matrix-conversion"></a>

### Matrix layout conversion DDIs

The runtime uses `D3D12DDI_TABLE_TYPE_0115_LINEAR_ALGEBRA` for [matrix layout conversion](#matrix-layout-conversion) on devices with tier 1.0 support and an enabled conversion table. Versions 2 through 5 of the feature use the same table on core DDI `0115` or later. The [capability query layouts](devices-and-capabilities.md#ddi-linear-algebra) vary by feature version.

| Driver entry | API operation |
|---|---|
| `pfnGetLinearAlgebraMatrixConversionDestinationInfo` | [GetLinearAlgebraMatrixConversionDestinationInfo](#getlinearalgebramatrixconversiondestinationinfo) |
| `pfnConvertLinearAlgebraMatrix` | [ConvertLinearAlgebraMatrix](#convertlinearalgebramatrix) |

For the destination query, the driver uses the supplied layout, stride, dimensions and data type to write the required byte count to `pDesc->DestSize`. For conversion, `pDesc` points to `DescCount` descriptions. Each `DataDesc` supplies the GPU virtual addresses of the destination and source matrices.

```cpp
typedef struct D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO_0115 {
    UINT DestSize;
    D3D12DDI_LINEAR_ALGEBRA_MATRIX_LAYOUT_0115  DestLayout;
    UINT DestStride;
    UINT NumRows;
    UINT NumColumns;
    D3D12DDI_LINEAR_ALGEBRA_DATATYPE_0115 DestDataType;
} D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO_0115;

typedef struct D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA_0115 {
    D3D12DDI_GPU_VIRTUAL_ADDRESS  DestVA;
    D3D12DDI_GPU_VIRTUAL_ADDRESS  SrcVA;
} D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA_0115;

typedef struct D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO_0115 {
    UINT SrcSize;
    D3D12DDI_LINEAR_ALGEBRA_DATATYPE_0115 SrcDataType;
    D3D12DDI_LINEAR_ALGEBRA_MATRIX_LAYOUT_0115  SrcLayout;
    UINT SrcStride;
} D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO_0115;

typedef struct D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO_0115 {
    D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO_0115 DestInfo;
    D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_SRC_INFO_0115 SrcInfo;
    D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DATA_0115 DataDesc;
} D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO_0115;
```

```cpp
typedef void ( APIENTRY* PFND3D12DDI_GET_LINEAR_ALGEBRA_MATRIX_CONVERSION_DESTINATION_INFO_0115 )( D3D12DDI_HDEVICE, D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_DEST_INFO_0115* pDesc );

typedef void ( APIENTRY* PFND3D12DDI_CONVERT_LINEAR_ALGEBRA_MATRIX_0115 )( D3D12DDI_HCOMMANDLIST, const D3D12DDI_LINEAR_ALGEBRA_MATRIX_CONVERSION_INFO_0115* pDesc, UINT DescCount );
```

```cpp
typedef struct D3D12DDI_LINEAR_ALGEBRA_FUNCS_0115
{
    PFND3D12DDI_GET_LINEAR_ALGEBRA_MATRIX_CONVERSION_DESTINATION_INFO_0115  pfnGetLinearAlgebraMatrixConversionDestinationInfo;
    PFND3D12DDI_CONVERT_LINEAR_ALGEBRA_MATRIX_0115 pfnConvertLinearAlgebraMatrix;
} D3D12DDI_LINEAR_ALGEBRA_FUNCS_0115;
```

<a id="driver-callbacks"></a>

### Ordinary operation DDIs

#### PFND3D12DDI_COPYBUFFERREGION_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYBUFFERREGION_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDIARG_BUFFER_PLACEMENT Dst,
    D3D12DDIARG_BUFFER_PLACEMENT Src,
    UINT64 SrcBytes );
```

<a id="atomic-copy-driver"></a>
<a id="current-driver-atomic-copy-association"></a>

##### Driver atomic copy association

For `pfnAtomicCopyBufferRegion`, the runtime passes resource-relative placements and `SrcBytes` of 4 or 8. Dependency information is supplied through barriers, not additional copy arguments.

On the enhanced barrier path, the runtime issues a [ranged acquire barrier](synchronization.md#enhanced-driver) for each dependency. It then acquires the primary source range with `D3D12DDI_RANGED_BARRIER_FLAG_ATOMIC_COPY_0094`, invokes the atomic copy slot and releases the primary destination range with the same flag. Each primary range uses subresource 0 and the half-open interval `[offset, offset + copied width)`. Dependency ranges retain their selected resource, subresource and bounds.

The atomic copy path also supports legacy barriers.

#### PFND3D12DDI_COPYTEXTUREREGION_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTEXTUREREGION_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    CONST D3D12DDIARG_BUFFER_PLACEMENT* pDst, D3D12DDIARG_PLACED_RESOURCE DstLayout, UINT DstX, UINT DstY, UINT DstZ,
    CONST D3D12DDIARG_BUFFER_PLACEMENT* pSrc, D3D12DDIARG_PLACED_RESOURCE SrcLayout, CONST D3D12DDI_BOX* pSrcBox );
```

#### PFND3D12DDI_RESOURCECOPY

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCECOPY )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRESOURCE DstResource, D3D12DDI_HRESOURCE SrcResource );
```

#### PFND3D12DDI_COPYTILES

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_COPYTILES )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hResource,
    const D3D12DDI_TILED_RESOURCE_COORDINATE* pRegionStartCoord,
    const D3D12DDI_TILE_REGION_SIZE* pRegionSize,
    D3D12DDI_HRESOURCE hBuffer, // buffer
    UINT64 BufferStartOffsetInBytes,
    D3D12DDI_TILE_COPY_FLAGS Flags );
```

<a id="ddi-writebufferimmediate"></a>

#### PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032

```cpp
typedef struct D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032
{
    D3D12DDI_GPU_VIRTUAL_ADDRESS                            Dst;
    UINT32                                                  Value;
} D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032;

typedef enum D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032
{
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_DEFAULT               = 0x0,
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_MARKER_IN             = 0x1,
    D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_MARKER_OUT            = 0x2,
} D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032;

typedef VOID ( APIENTRY* PFND3D12DDI_WRITEBUFFERIMMEDIATE_0032 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    UINT Count,
    _In_reads_(Count) CONST D3D12DDI_WRITEBUFFERIMMEDIATE_PARAMETER_0032 *pParams,
    _In_reads_opt_(Count) CONST D3D12DDI_WRITEBUFFERIMMEDIATE_MODE_0032 *pModes
    );
```

The API `Dest` field is named `Dst` in the driver write record.

The driver consumes the parameter and mode arrays during recording.

Immediate writes are not intended to force cache flushing and are not expected to introduce significant performance losses. Drivers should avoid stalling the GPU pipeline, regardless of write mode.

#### PFND3D12DDI_RESOURCERESOLVESUBRESOURCE

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCERESOLVESUBRESOURCE )(
    D3D12DDI_HCOMMANDLIST hCommandList, D3D12DDI_HRESOURCE DstResource, UINT DstSubresource, D3D12DDI_HRESOURCE SrcResource, UINT SrcSubresource, DXGI_FORMAT Format );
```

#### PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_RESOURCERESOLVESUBRESOURCEREGION_0027 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE DstResource,
    UINT DstSubresource,
    UINT DstX,
    UINT DstY,
    D3D12DDI_HRESOURCE SrcResource,
    UINT SrcSubresource,
    D3D12DDI_RECT* pSrcRect,
    DXGI_FORMAT Format,
    D3D12DDI_RESOLVE_MODE ResolveMode
);
```

#### PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_RENDER_TARGET_VIEW_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    CONST FLOAT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_DEPTH_STENCIL_VIEW_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    UINT ClearFlags, FLOAT Depth, UINT8 Stencil,
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_UINT_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST UINT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_CLEAR_UNORDERED_ACCESS_VIEW_FLOAT_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_GPU_DESCRIPTOR_HANDLE ViewGPUHandleInCurrentHeap,
    D3D12DDI_CPU_DESCRIPTOR_HANDLE ViewCPUHandle,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST FLOAT Values[4],
    UINT NumRects,
    CONST D3D12DDI_RECT* pRects );
```

#### PFND3D12DDI_DISCARD_RESOURCE_0003

```cpp
typedef struct D3D12DDIARG_DISCARD_RESOURCE_0003
{
    UINT NumRects;
    CONST D3D12DDI_RECT *pRects;
    UINT FirstSubresource;
    UINT NumSubresources;
} D3D12DDIARG_DISCARD_RESOURCE_0003;
```

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DISCARD_RESOURCE_0003 )(
    D3D12DDI_HCOMMANDLIST hCommandList,
    D3D12DDI_HRESOURCE hDrvResource,
    CONST D3D12DDIARG_DISCARD_RESOURCE_0003* pRegion );
```
