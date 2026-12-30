# State objects

<a id="object-model"></a>

## Compilation and object model

A state object represents a variable amount of configuration state,
including shaders, that an application manages as a single unit and
which is given to a driver atomically to process (e.g. compile/optimize)
however it sees fit. A state object is created via
[CreateStateObject()](#createstateobject) on a D3D12 device.

State objects are built out of subobjects. A subobject has a
[type](#d3d12_state_subobject_type) and corresponding data. A couple of
examples of subobject types:
`D3D12_STATE_SUBOBJECT_TYPE_DXIL_LIBRARY` and
`D3D12_STATE_SUBOBJECT_TYPE_LOCAL_ROOT_SIGNATURE`.

Another notable subobject type is
`D3D12_STATE_SUBOBJECT_TYPE_SUBOBJECT_TO_EXPORTS_ASSOCIATION`,
whose role is to associate another subobject with a list of DXIL
exports. This enables, for example, multiple local root signatures to be
present in a state object simultaneously, each associated with different
shader exports. See [Subobject association behavior](#subobject-association-behavior), [D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_subobject_to_exports_association), and [D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_dxil_subobject_to_exports_association).

`ID3D12StateObject` derives from `ID3D12Pageable`. A state object also exposes `ID3D12StateObjectProperties`, which derives from `IUnknown`, and `ID3D12StateObjectProperties1`, which provides [GetProgramIdentifier](#getprogramidentifier). `ID3D12StateObjectProperties2` extends `ID3D12StateObjectProperties1` with [global root signature retrieval](#global-root-signature-retrieval) for programs and shader exports.

The application must keep the state object alive until recorded and in-flight work finishes using it. See [execution lifetime](execution.md#lifetime). The runtime manages state object storage. The application manages [residency](resources.md#residency) of the resources referenced by GPU addresses.

Applications must control when and where (on which threads) shader
compilation occurs given the high CPU cost, particularly with large
asset bases.

First there is the initial shader compile to DXIL binary, which can be
done offline by an application (before any hardware driver sees it). The
HLSL compiler supports DXIL libraries, allowing applications to easily
store large compiled codebases in single files if desired.

Given shaders in one or more DXIL libraries, they must be submitted to
drivers to compile on any given system where the shaders will run.
Applications must be able to choose which subset of any given DXIL
library a driver should compile at any given time; applications have the
freedom to choose how to distribute driver shader compilation across
threads, regardless of how groups of shaders happen to be packaged into
DXIL libraries.

<a id="state-object-types"></a>

### State object types

D3D12 defines three [state object types](#d3d12_state_object_type). A [collection](#collection-state-object) provides reusable state for other state objects. A [raytracing pipeline state object](#raytracing-pipeline-state-object) defines a single raytracing pipeline. An [executable state object](#program) defines one or more programs.

<a id="collection-state-object"></a>

### Collections

A collection (`D3D12_STATE_OBJECT_TYPE_COLLECTION`) can contain subobjects without defining a complete executable program. For example, it can contain a subset of the shaders needed to raytrace a scene, node shaders for a work graph, or partial graphics programs.

The purpose of a collection is to allow an application to pass an
arbitrarily large or small collection of state to drivers to compile at
once (e.g. on a given thread).

An application can include an [existing collection](#d3d12_existing_collection_desc) in a raytracing pipeline state object or an executable state object, but not in another collection.

<a id="raytracing-pipeline-state-object"></a>

### Raytracing pipeline state objects

One of the state object [types](#d3d12_state_object_type) is
`D3D12_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE`, or
raytracing pipeline state object - RTPSO for short. An RTPSO
represents a full set of shaders that could be reachable by a
[DispatchRays](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) call, with all configuration options resolved,
such as local root signatures and other state.

An RTPSO is bound to a command list with [SetPipelineState1()](#setpipelinestate1).

<a id="program"></a>

<a id="programs"></a>

### Executable state objects and programs

A program groups shaders and associated state for execution as a unit. D3D12 supports two [program types](#d3d12_program_type) in executable state objects:

- A [generic program](#generic-programs) defines a graphics or compute pipeline. Examples include a vertex shader and pixel shader with associated rasterizer state, or a standalone compute shader. To define a graphics pipeline, the application can combine [partial graphics programs](#partial-graphics-programs) with the remaining pipeline state, or can specify everything at once. Each partial graphics program supplies a reusable subset of the shaders and state.
- A [work graph](work-graphs.md#work-graph-construction) defines a graph of shader nodes.

An executable state object can contain multiple programs of the same type, such as several combinations of vertex and pixel shaders. The application selects a program with [`SetProgram`](#setprogram). A raytracing pipeline requires its own [state object](#d3d12_state_object_type).

Graphics and compute pipelines can also be created as [pipeline state objects](pipeline-state.md).

The term "program" is used rather than "pipeline" to step away from the connotation in a "pipeline" that there is a sequence of operations.  "Program" intends to convey a grouping of shaders and/or fixed function operations that are launched as logical grouping on the GPU.  In many cases this grouping is a sequence, like a pipeline.  But it can be a graph too, as in a work graph.

### Subobjects in DXIL libraries

DXIL libraries, compiled offline before state object creation, can also
define many of the same kinds of subobjects that can be directly defined
in state objects. The DXIL/HLSL versions of subobjects are defined
[in DXIL subobject definitions](#subobject-definitions).

The reason that subobjects can be defined either in DXIL libraries or in
state objects is to give the application the choice about how much state
authoring to do offline (DXIL libraries) vs at runtime (state objects).

To include shaders from a DXIL library in a state object, the application adds a [DXIL library subobject](#d3d12_dxil_library_desc) and selects the entry points to export. For [generic programs](#generic-programs), the same subobject type holds a single shader compiled for a target such as `vs_6_0` or `ps_6_0` instead of `lib_*`. Its only export is the shader's entry point.

<a id="availability"></a>

## Availability

If the device reports `D3D12_RAYTRACING_TIER_NOT_SUPPORTED`, the application cannot create raytracing objects. Calling raytracing command list methods on that device has undefined behavior. See [Raytracing tiers](devices-and-capabilities.md#raytracing-tiers).

Generic programs are available to any device that supports SM6.8. Support for [partial graphics programs](#partial-graphics-programs) is reported separately by [`D3D12_FEATURE_DATA_PARTIAL_GRAPHICS_PROGRAMS`](#d3d12_feature_data_partial_graphics_programs).

Work graph support is reported by `D3D12_FEATURE_DATA_D3D12_OPTIONS21::WorkGraphsTier`. Node shaders use [shader target](work-graphs.md#shader-target) `lib_6_8` or `lib_6_9`.

<a id="d3d12_work_graphs_tier"></a>

### D3D12_WORK_GRAPHS_TIER

```cpp
typedef enum D3D12_WORK_GRAPHS_TIER {
    D3D12_WORK_GRAPHS_TIER_NOT_SUPPORTED = 0,
    D3D12_WORK_GRAPHS_TIER_1_0 = 10,
} D3D12_WORK_GRAPHS_TIER;
```

Level of work graphs support on the device. Queried via
[CheckFeatureSupport()](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

Value                               | Definition
-----                               | ----------
`D3D12_WORK_GRAPHS_TIER_NOT_SUPPORTED` | No support for work graphs on the device. Attempts to create any work graphs related object will fail and using work graphs related APIs on command lists results in undefined behavior.
`D3D12_WORK_GRAPHS_TIER_1_0` | The device supports work graphs tier 1.0.

<a id="d3d12_feature_data_partial_graphics_programs"></a>

### D3D12_FEATURE_DATA_PARTIAL_GRAPHICS_PROGRAMS

Query: `D3D12_FEATURE_PARTIAL_GRAPHICS_PROGRAMS` with [`ID3D12Device::CheckFeatureSupport`](devices-and-capabilities.md#id3d12device-checkfeaturesupport).

```cpp
typedef enum D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER
{
    D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER_NOT_SUPPORTED = 0,
    D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER_1_0 = 10,
} D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER;

typedef struct D3D12_FEATURE_DATA_PARTIAL_GRAPHICS_PROGRAMS
{
    D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER PartialGraphicsProgramsTier;
} D3D12_FEATURE_DATA_PARTIAL_GRAPHICS_PROGRAMS;
```

#### Members

`PartialGraphicsProgramsTier`

[out] `D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER_NOT_SUPPORTED` indicates no support for partial graphics programs on the device. Attempts to create any state objects using partial graphics program subobjects will fail. `D3D12_PARTIAL_GRAPHICS_PROGRAMS_TIER_1_0` indicates support for partial graphics programs.

## State object descriptions

<a id="d3d12_state_object_desc"></a>

### D3D12_STATE_OBJECT_DESC

```cpp
typedef struct D3D12_STATE_OBJECT_DESC
{
    D3D12_STATE_OBJECT_TYPE Type;
    UINT NumSubobjects;
    const D3D12_STATE_SUBOBJECT* pSubobjects;
} D3D12_STATE_OBJECT_DESC;
```

Member                               | Definition
------                               | ----------
`Type` | See [D3D12_STATE_OBJECT_TYPE](#d3d12_state_object_type).
`NumSubobjects` | Size of `pSubobjects` array.
`pSubobjects` | [in] Array of subobject definitions. See [D3D12_STATE_SUBOBJECT](#d3d12_state_subobject).

<a id="d3d12_state_object_type"></a>

### D3D12_STATE_OBJECT_TYPE

```cpp
typedef enum D3D12_STATE_OBJECT_TYPE
{
    D3D12_STATE_OBJECT_TYPE_COLLECTION = 0,
    D3D12_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE = 3,
    D3D12_STATE_OBJECT_TYPE_EXECUTABLE = 4
} D3D12_STATE_OBJECT_TYPE;
```

Value                               | Definition
---------                           | ----------
`D3D12_STATE_OBJECT_TYPE_COLLECTION` | Collection state object.  This can hold individual shaders and [partial graphics programs](#partial-graphics-programs) but not generic program or work graph definitions.
`D3D12_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE` | Standalone raytracing pipeline. Raytracing pipelines can only be defined here, and not in `EXECUTABLE` state objects.
`D3D12_STATE_OBJECT_TYPE_EXECUTABLE` | State object that holds one or more [programs](#program).  These can be work graphs, generic programs, or a combination of both. Raytracing pipelines are not supported here (though using `RayQuery` in non-raytracing shader stages is fine).

<a id="d3d12_state_subobject"></a>

### D3D12_STATE_SUBOBJECT

```cpp
typedef struct D3D12_STATE_SUBOBJECT
{
    D3D12_STATE_SUBOBJECT_TYPE Type;
    const void* pDesc;
} D3D12_STATE_SUBOBJECT;
```

Subobject within a state object description.

Member                           | Definition
---------                           | ----------
`Type` | See [D3D12_STATE_SUBOBJECT_TYPE](#d3d12_state_subobject_type).
`pDesc` | Pointer to the subobject description selected by `Type`.

<a id="d3d12_state_subobject_type"></a>

### D3D12_STATE_SUBOBJECT_TYPE

```cpp
typedef enum D3D12_STATE_SUBOBJECT_TYPE
{
    D3D12_STATE_SUBOBJECT_TYPE_STATE_OBJECT_CONFIG = 0, // D3D12_STATE_OBJECT_CONFIG
    D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_ROOT_SIGNATURE = 1, // D3D12_GLOBAL_ROOT_SIGNATURE
    D3D12_STATE_SUBOBJECT_TYPE_LOCAL_ROOT_SIGNATURE = 2, // D3D12_LOCAL_ROOT_SIGNATURE
    D3D12_STATE_SUBOBJECT_TYPE_NODE_MASK = 3, // D3D12_NODE_MASK
    // 4 unused
    D3D12_STATE_SUBOBJECT_TYPE_DXIL_LIBRARY = 5, // D3D12_DXIL_LIBRARY_DESC
    D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION = 6, // D3D12_EXISTING_COLLECTION_DESC
    D3D12_STATE_SUBOBJECT_TYPE_SUBOBJECT_TO_EXPORTS_ASSOCIATION = 7, // D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION
    D3D12_STATE_SUBOBJECT_TYPE_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION = 8, // D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION
    D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_SHADER_CONFIG = 9, // D3D12_RAYTRACING_SHADER_CONFIG
    D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_PIPELINE_CONFIG = 10,  // D3D12_RAYTRACING_PIPELINE_CONFIG
    D3D12_STATE_SUBOBJECT_TYPE_HIT_GROUP = 11,  // D3D12_HIT_GROUP_DESC
    D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_PIPELINE_CONFIG1 = 12,  // D3D12_RAYTRACING_PIPELINE_CONFIG1
    D3D12_STATE_SUBOBJECT_TYPE_WORK_GRAPH = 13, // D3D12_WORK_GRAPH_DESC
    D3D12_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT = 14,  // D3D12_STREAM_OUTPUT_DESC
    D3D12_STATE_SUBOBJECT_TYPE_BLEND = 15,  // D3D12_BLEND_DESC
    D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_MASK = 16,  // UINT
    D3D12_STATE_SUBOBJECT_TYPE_RASTERIZER = 17,  // D3D12_RASTERIZER_DESC2
    D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL = 18,  // D3D12_DEPTH_STENCIL_DESC
    D3D12_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT = 19,  // D3D12_INPUT_LAYOUT_DESC
    D3D12_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE = 20,  // D3D12_INDEX_BUFFER_STRIP_CUT_VALUE
    D3D12_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY = 21,  // D3D12_PRIMITIVE_TOPOLOGY_TYPE
    D3D12_STATE_SUBOBJECT_TYPE_RENDER_TARGET_FORMATS = 22,  // D3D12_RT_FORMAT_ARRAY
    D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL_FORMAT = 23,  // DXGI_FORMAT
    D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_DESC = 24,  // DXGI_SAMPLE_DESC
    // 25 is unused
    D3D12_STATE_SUBOBJECT_TYPE_FLAGS = 26,  // D3D12_PIPELINE_STATE_FLAGS
    D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL1 = 27, // D3D12_DEPTH_STENCIL_DESC1
    D3D12_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING = 28, // D3D12_VIEW_INSTANCING_DESC
    D3D12_STATE_SUBOBJECT_TYPE_GENERIC_PROGRAM = 29, // D3D12_GENERIC_PROGRAM_DESC
    D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL2 = 30, // D3D12_DEPTH_STENCIL_DESC2
    D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE = 31, // D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE
    D3D12_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE = 32, // D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE
    D3D12_STATE_SUBOBJECT_TYPE_COMPILER_EXISTING_COLLECTION = 33, // D3D12_COMPILER_EXISTING_COLLECTION_DESC
    D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY = 36, // D3D12_EXISTING_COLLECTION_BY_KEY_DESC
    D3D12_STATE_SUBOBJECT_TYPE_PARTIAL_GRAPHICS_PROGRAM = 37, // D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC
    D3D12_STATE_SUBOBJECT_TYPE_OUTPUT_LINKAGE_SIGNATURE = 38, // D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC
    D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE = 39, // D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC
    D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS = 40, // D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC
    D3D12_STATE_SUBOBJECT_TYPE_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS = 41, // D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC
    D3D12_STATE_SUBOBJECT_TYPE_PSDB = 43, // D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC
} D3D12_STATE_SUBOBJECT_TYPE;
```

Value                           | Subobject payload
---------                       | ----------
`D3D12_STATE_SUBOBJECT_TYPE_STATE_OBJECT_CONFIG` | State object config subobject. See [D3D12_STATE_OBJECT_CONFIG](#d3d12_state_object_config).
`D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_ROOT_SIGNATURE` | [D3D12_GLOBAL_ROOT_SIGNATURE](#d3d12_global_root_signature).
`D3D12_STATE_SUBOBJECT_TYPE_LOCAL_ROOT_SIGNATURE` | [D3D12_LOCAL_ROOT_SIGNATURE](#d3d12_local_root_signature).
`D3D12_STATE_SUBOBJECT_TYPE_NODE_MASK` | [D3D12_NODE_MASK](#d3d12_node_mask).
`D3D12_STATE_SUBOBJECT_TYPE_DXIL_LIBRARY` | [D3D12_DXIL_LIBRARY_DESC](#d3d12_dxil_library_desc).
`D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION` | [D3D12_EXISTING_COLLECTION_DESC](#d3d12_existing_collection_desc).
`D3D12_STATE_SUBOBJECT_TYPE_SUBOBJECT_TO_EXPORTS_ASSOCIATION` | [D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_subobject_to_exports_association).
`D3D12_STATE_SUBOBJECT_TYPE_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION` | [D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_dxil_subobject_to_exports_association).
`D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_SHADER_CONFIG` | [D3D12_RAYTRACING_SHADER_CONFIG](#d3d12_raytracing_shader_config).
`D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_PIPELINE_CONFIG` | [D3D12_RAYTRACING_PIPELINE_CONFIG](#d3d12_raytracing_pipeline_config).
`D3D12_STATE_SUBOBJECT_TYPE_HIT_GROUP` | [D3D12_HIT_GROUP_DESC](#d3d12_hit_group_desc).
`D3D12_STATE_SUBOBJECT_TYPE_RAYTRACING_PIPELINE_CONFIG1` | [D3D12_RAYTRACING_PIPELINE_CONFIG1](#d3d12_raytracing_pipeline_config1).
`D3D12_STATE_SUBOBJECT_TYPE_WORK_GRAPH` | Work graph definition subobject. See [D3D12_WORK_GRAPH_DESC](work-graphs.md#d3d12_work_graph_desc).
`D3D12_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT` | [D3D12_STREAM_OUTPUT_DESC](geometry-shaders-and-stream-output.md#stream-output-desc).
`D3D12_STATE_SUBOBJECT_TYPE_BLEND` | [D3D12_BLEND_DESC](pipeline-state.md#d3d12-blend-desc).
`D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_MASK` | `UINT`.
`D3D12_STATE_SUBOBJECT_TYPE_RASTERIZER` | [D3D12_RASTERIZER_DESC2](pipeline-state.md#d3d12_rasterizer_desc2).
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL` | [D3D12_DEPTH_STENCIL_DESC](pipeline-state.md#d3d12-depth-stencil-desc).
`D3D12_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT` | [D3D12_INPUT_LAYOUT_DESC](pipeline-state.md#d3d12-input-layout-desc).
`D3D12_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE` | [D3D12_INDEX_BUFFER_STRIP_CUT_VALUE](vertex-processing.md#d3d12-index-buffer-strip-cut-value).
`D3D12_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY` | [D3D12_PRIMITIVE_TOPOLOGY_TYPE](pipeline-state.md#d3d12-primitive-topology-type).
`D3D12_STATE_SUBOBJECT_TYPE_RENDER_TARGET_FORMATS` | [D3D12_RT_FORMAT_ARRAY](pipeline-state.md#d3d12_rt_format_array).
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL_FORMAT` | [DXGI_FORMAT](formats.md#dxgi-format).
`D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_DESC` | [DXGI_SAMPLE_DESC](formats.md#dxgi-sample-desc).
`D3D12_STATE_SUBOBJECT_TYPE_FLAGS` | [D3D12_PIPELINE_STATE_FLAGS](pipeline-state.md#d3d12-pipeline-state-flags).
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL1` | [D3D12_DEPTH_STENCIL_DESC1](pipeline-state.md#d3d12_depth_stencil_desc1).
`D3D12_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING` | [D3D12_VIEW_INSTANCING_DESC](pipeline-state.md#d3d12_view_instancing_desc).
`D3D12_STATE_SUBOBJECT_TYPE_GENERIC_PROGRAM` | Generic program definition subobject. See [D3D12_GENERIC_PROGRAM_DESC](#d3d12_generic_program_desc).
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL2` | [D3D12_DEPTH_STENCIL_DESC2](pipeline-state.md#d3d12_depth_stencil_desc2).
`D3D12_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE` | [D3D12_GLOBAL_SERIALIZED_ROOT_SIGNATURE](state-object-databases-and-identity.md#d3d12_global_serialized_root_signature). Used for [offline compilation](offline-compilation.md#input-ownership) and [database storage](state-object-databases-and-identity.md#storage-only-forms).
`D3D12_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE` | [D3D12_LOCAL_SERIALIZED_ROOT_SIGNATURE](state-object-databases-and-identity.md#d3d12_local_serialized_root_signature). Used for [offline compilation](offline-compilation.md#input-ownership) and [database storage](state-object-databases-and-identity.md#storage-only-forms).
`D3D12_STATE_SUBOBJECT_TYPE_COMPILER_EXISTING_COLLECTION` | [D3D12_COMPILER_EXISTING_COLLECTION_DESC](offline-compilation.md#d3d12_compiler_existing_collection_desc). Used only for offline compilation. A compiler collection is not valid input to device state object creation.
`D3D12_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION_BY_KEY` | [D3D12_EXISTING_COLLECTION_BY_KEY_DESC](state-object-databases-and-identity.md#d3d12_existing_collection_by_key_desc). Used only for [database storage](state-object-databases-and-identity.md#storage-only-forms). It is not valid input to device `CreateStateObject`.
`D3D12_STATE_SUBOBJECT_TYPE_PARTIAL_GRAPHICS_PROGRAM` | [D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC](#d3d12_partial_graphics_program_desc).
`D3D12_STATE_SUBOBJECT_TYPE_OUTPUT_LINKAGE_SIGNATURE` | [D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC](#d3d12_output_linkage_signature_desc).
`D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE` | [D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC](#d3d12_prerasterization_output_linkage_signature_desc).
`D3D12_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS` | [D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC](#d3d12_prerasterization_shaders_partial_program_fields_desc).
`D3D12_STATE_SUBOBJECT_TYPE_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS` | [D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC](#d3d12_pixel_shader_partial_program_fields_desc).
`D3D12_STATE_SUBOBJECT_TYPE_PSDB` | [D3D12_SHADER_CACHE_SESSION_SUBOBJECT_DESC](shader-delivery-and-caching.md#psdb-subobject).

<a id="collection-compilation"></a>

## Collection compilation

By default, all dependencies of the collection’s exports must be resolved locally or collection creation fails. A collection can defer compilation by setting [`D3D12_STATE_OBJECT_FLAG_ALLOW_LOCAL_DEPENDENCIES_ON_EXTERNAL_DEFINITIONS`](#d3d12_state_object_flags).

A collection must meet the following requirements, as applicable to its contents, for the driver to be able to compile it immediately:
- library functions called by shaders must have code definitions
- resource bindings referenced by shaders must have local and/or global root signature subobjects defining the bindings
- raytracing shaders must have a [D3D12_RAYTRACING_SHADER_CONFIG](#d3d12_raytracing_shader_config) and either [D3D12_RAYTRACING_PIPELINE_CONFIG](#d3d12_raytracing_pipeline_config) or, where supported, [D3D12_RAYTRACING_PIPELINE_CONFIG1](#d3d12_raytracing_pipeline_config1)

The parts of the above list that involve subobject associations are discussed further at [subobject association requirements](#subobject-association-requirements).

When a [partial graphics program](#partial-graphics-programs) is added as a part of a collection it is expected to be compiled as part of the collection state object creation. The compiled partial program is not always optimal; it depends on what is included in the partial program. App developers can give hints to the driver on how to handle the linking and potential recompilation when combining a partial program with other state subobjects or partial programs by using [state object compilation flags](#d3d12_state_object_flags).

### Collections vs libraries

A collection is a bit like a library, but a different name is used to
distinguish it from DXIL Libraries.

DXIL Libraries are hardware agnostic. In contrast, a collection's
contents are given to a driver to process and can include a part of a
DXIL Library (by listing a subset of exports to use), multiple DXIL
Libraries, as well as other types of subobjects like root signatures.

For example, a raytracing application can choose to have many tiny DXIL
libraries each with a single compilable raytracing shader. It can choose to create a separate
collection for each one across different threads on a CPU. Or it could
make one collection per thread, distributing the set of shaders evenly
across them. In either case, an RTPSO can then be constructed out of the
set of collections.

Alternatively, if CPU time compiling shaders in the driver before use
isn't a concern, an application can skip making collections and pass all
of its DXIL Libraries directly into the creation of an RTPSO. An extreme
case of this would be an application baking all of its shader assets
(and other necessary subobjects like root signatures) in a single DXIL
Library (e.g. one binary file), loading this into memory and passing it
directly into the creation of an RTPSO. The application submits all the shaders in one call.

Similarly, an application can distribute compilation of node shaders or partial graphics programs across collections before creating an executable state object.

<a id="dxil-libraries-and-state-objects-example"></a>

### DXIL libraries and state objects example

![librariesAndCollections](../images/raytracing/librariesAndCollections.png)

<a id="libraries"></a>

## Libraries, exports and imports

<a id="d3d12_dxil_library_desc"></a>

### D3D12_DXIL_LIBRARY_DESC

```cpp
typedef struct D3D12_DXIL_LIBRARY_DESC
{
    D3D12_SHADER_BYTECODE  DXILLibrary;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    const D3D12_EXPORT_DESC* pExports;
} D3D12_DXIL_LIBRARY_DESC;
```

Member                              | Definition
---------                           | ----------
`DXILLibrary` | Shader to include in the state object. Non-library shaders such as `vs_*` and `ps_*` must be compiled with target 6.0 or higher. Library shaders must have been compiled with library target 6.3 or higher. It is fine to specify the same shader multiple times either in the same state object / collection or across multiple, as long as the names exported each time don't conflict in a given state object.
`NumExports` | Size of `pExports` array. If 0, everything gets exported from the Shader. For non-library shaders the shader entrypoint is the only thing that can be exported.
`pExports` | [in] Optional exports array. See [D3D12_EXPORT_DESC](#d3d12_export_desc).

<a id="d3d12_export_desc"></a>

### D3D12_EXPORT_DESC

```cpp
typedef struct D3D12_EXPORT_DESC
{
    LPCWSTR Name;
    LPCWSTR ExportToRename;
    D3D12_EXPORT_FLAGS Flags;
} D3D12_EXPORT_DESC;
```

Member                              | Definition
---------                           | ----------
`Name` | Name to be exported. If the name refers to a function that is overloaded, a mangled version of the name (function parameter information encoded in name string) can be provided to disambiguate which overload to use. The mangled name for a function can be retrieved from HLSL compiler reflection. If `ExportToRename` field is non-null, `Name` refers to the new name to use for it when exported. In this case `Name` must be an unmangled name, whereas `ExportToRename` can be either a mangled or unmangled name. A given internal name may be exported multiple times with different renames (and/or not renamed). Shader entrypoints (as opposed to non-entry library functions) always use unmangled names. Thus for generic programs only unmangled names apply. For [generic programs](#generic-programs): As a convenience, when there is only one export available in the library, `Name` can be set to "\*" to refer to that one export without having to know its name. If the lib has multiple exports, specifying "\*" for `Name` is invalid. If doing a rename, this "\*" option applies to the `ExportToRename` field instead, as the Name field becomes the new name. For non-lib shaders compiled with older compilers (older than version 1.8), the shader name isn't visible to the runtime, so a rename must be done with the "*" option. Doing so would then work fine with both old and new compilers equivalently.
`ExportToRename` | [in, optional] If non-null, this is the name of an export to use but then rename when exported. Described further above.
`Flags` | Flags to apply to the export.

<a id="d3d12_export_flags"></a>

### D3D12_EXPORT_FLAGS

```cpp
typedef enum D3D12_EXPORT_FLAGS
{
    D3D12_EXPORT_FLAG_NONE = 0x0,
} D3D12_EXPORT_FLAGS;
```

No export flags are currently defined.

<a id="d3d12_existing_collection_desc"></a>

### D3D12_EXISTING_COLLECTION_DESC

```cpp
typedef struct D3D12_EXISTING_COLLECTION_DESC
{
    ID3D12StateObject* pExistingCollection;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    const D3D12_EXPORT_DESC* pExports;
} D3D12_EXISTING_COLLECTION_DESC;
```

Member                              | Definition
---------                           | ----------
`pExistingCollection` | [Collection](#collection-state-object) to include in state object. Enclosing state object holds a reference on the existing collection.
`NumExports` | Size of `pExports` array. If 0, all of the collection's exports get exported.
`pExports` | [in] Optional exports array. See [D3D12_EXPORT_DESC](#d3d12_export_desc).

When importing a [partial graphics program](#partial-graphics-programs) from a collection through an explicit `D3D12_EXISTING_COLLECTION_DESC::pExports` list (`NumExports > 0`), shaders used to create that partial program but omitted from the list are not implicitly imported as shader exports into the destination state object. The partial program remains usable without separately importing those shaders.

<a id="configuration"></a>

## Configuration

<a id="d3d12_state_object_config"></a>

### D3D12_STATE_OBJECT_CONFIG

```cpp
typedef struct D3D12_STATE_OBJECT_CONFIG
{
    D3D12_STATE_OBJECT_FLAGS Flags;
} D3D12_STATE_OBJECT_CONFIG;
```

This [subobject](#subobject-association-requirements) defines general properties of a state object. The
presence of this subobject in a state object is **optional**. If
present, all exports defined by that state object description must be associated with the
same subobject (or one with a matching definition). This consistency
requirement does not apply across existing collections that are included
in a larger state object, with the exception of the presence of the `D3D12_STATE_OBJECT_FLAG_ALLOW_STATE_OBJECT_ADDITIONS` flag, detailed below.

Member                              | Definition
---------                           | ----------
`Flags` | See [D3D12_STATE_OBJECT_FLAGS](#d3d12_state_object_flags).

<a id="d3d12_state_object_flags"></a>

### D3D12_STATE_OBJECT_FLAGS

```cpp
typedef enum D3D12_STATE_OBJECT_FLAGS
{
    D3D12_STATE_OBJECT_FLAG_NONE = 0x0,
    D3D12_STATE_OBJECT_FLAG_ALLOW_LOCAL_DEPENDENCIES_ON_EXTERNAL_DEFINITIONS = 0x1,
    D3D12_STATE_OBJECT_FLAG_ALLOW_EXTERNAL_DEPENDENCIES_ON_LOCAL_DEFINITIONS = 0x2,
    D3D12_STATE_OBJECT_FLAG_ALLOW_STATE_OBJECT_ADDITIONS = 0x4,
    D3D12_STATE_OBJECT_FLAG_FULL_SPECIALIZATION = 0x8,
    D3D12_STATE_OBJECT_FLAG_DEBUG_BREAK_ALWAYS_BREAK = 0x80,
    D3D12_STATE_OBJECT_FLAG_DEBUG_BREAK_FORCE_NOP = 0x100,
    D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK = 0x200,
    D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK_BACKGROUND_SPECIALIZE = 0x400,
    D3D12_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS = 0x800,
} D3D12_STATE_OBJECT_FLAGS;
```

Value                               | Definition
---------                           | ----------
`D3D12_STATE_OBJECT_FLAG_NONE` | No flags.
`D3D12_STATE_OBJECT_FLAG_ALLOW_LOCAL_DEPENDENCIES_ON_EXTERNAL_DEFINITIONS` | This applies to state objects of type collection only, ignored otherwise.<br><br>The exports from this collection are allowed to have unresolved references (dependencies) that would have to be resolved (defined) when the collection is included in a containing state object (e.g. RTPSO). This includes depending on externally defined subobject associations to associate an external subobject (e.g. root signature) to a local export.<br><br>In the absence of this flag (**default**), all exports in this collection must have their dependencies fully locally resolved, including any necessary subobject associations being defined locally. Advanced implementations/drivers will have enough information to compile the code in the collection and not need to keep around any uncompiled code (unless the `D3D12_STATE_OBJECT_FLAG_ALLOW_EXTERNAL_DEPENDENCIES_ON_LOCAL_DEFINITIONS` flag is set). As a result, when the collection is used in a containing state object (e.g. RTPSO), the driver needs to do minimal work, ideally a "cheap" link at most.
`D3D12_STATE_OBJECT_FLAG_ALLOW_EXTERNAL_DEPENDENCIES_ON_LOCAL_DEFINITIONS` | This applies to state objects of type collection only, ignored otherwise.<br><br>If a collection is included in another state object (e.g. RTPSO), allow shaders / functions in the rest of the containing state object to depend on (e.g. call) exports from this collection.<br><br> In the absence of this flag (default), exports from this collection cannot be directly referenced by other parts of containing state objects (e.g. RTPSO). This can reduce memory footprint for the collection slightly since drivers don't need to keep uncompiled code in the collection on the off chance that it may get called by some external function that would then compile all the code together. That said, if not all necessary subobject associations have been locally defined for code in this collection, the driver may not be able to compile shader code yet and may still need to keep uncompiled code around.<br><br>A subobject association defined externally that associates an external subobject to a local export does not count as an external dependency on a local definition, so the presence or absence of this flag does not affect whether the association is allowed or not. On the other hand if the current collection defines a subobject association for a locally defined subobject to an external export (e.g. shader), that counts as an external dependency on a local definition, so this flag must be set.<br><br>Also, regardless of the presence or absence of this flag, shader entrypoints (such as hit groups or miss shaders) in the collection are visible as entrypoints to a containing state object (e.g. RTPSO) if exported by it. In the case of an RTPSO, the exported entrypoints can be used in shader tables for raytracing.
`D3D12_STATE_OBJECT_FLAG_ALLOW_STATE_OBJECT_ADDITIONS` |  The presence of this flag in an executable state object, e.g. raytracing pipeline, allows the state object to be passed into [AddToStateObject()](#addtostateobject) calls, either as the original state object, or the portion being added.<br><br>The presence of this flag in a collection state object means the collection can be imported by executable state objects (e.g. raytracing pipelines) regardless of whether they have also set this flag.  The absence of this flag in a collection state object means the collection can only be imported by executable state objects that also do not set this flag.
`D3D12_STATE_OBJECT_FLAG_FULL_SPECIALIZATION` | Asks the driver compiler to provide a more optimal compilation. This is expected to take longer than when specifying prefer minimal link. This can be different from the default behavior or can match it, this is up to the driver, the intention is to allow the app to request the most optimized version if possible. This is ideal for offline compilation since the driver is expected to take longer to provide a result. This is also valid for online compilation.
`D3D12_STATE_OBJECT_FLAG_DEBUG_BREAK_ALWAYS_BREAK` | Requests a break at `DebugBreak` even without an attached debugger.
`D3D12_STATE_OBJECT_FLAG_DEBUG_BREAK_FORCE_NOP` | Makes `DebugBreak` a no-op even when debugging is enabled.
`D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK` | Asks the driver compiler to reuse existing compilation if possible and avoid recompilation, an example can be importing shaders from collections and linking them into pipelines minimally. This should provide a quick result. Applies to executable and raytracing state objects.
`D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK_BACKGROUND_SPECIALIZE` | Asks the driver compiler to generate a quick compilation for the state object by reusing existing compilation and in the background compile a fully specialized version then automatically swap to it when it is ready for the same state object handle. Applies to executable and raytracing state objects.
`D3D12_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS` | [RayQuery objects declared in pre-6.9 shaders](ray-traversal.md#pre-sm69-rayquery-flags) in this state object behave as if [RAYQUERY_FLAG_ALLOW_OPACITY_MICROMAPS](ray-traversal.md#rayquery-flags) had been specified.

#### Compilation flags

`D3D12_STATE_OBJECT_FLAG_FULL_SPECIALIZATION`, `D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK`, and `D3D12_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK_BACKGROUND_SPECIALIZE` are mutually exclusive. Only one should be set on a given state object. When none of these flags is set, compilation behavior is driver-defined. These flags apply at the state object level, not per partial program. If a collection is created with one flag and an executable state object that references it uses a different flag, the executable's flag governs the final linking behavior. The collection's flag only affects how shaders were initially compiled within the collection.

#### Shader debug break flags

The [shader debug break policy](diagnostics.md#shader-debug-breaks) in `D3D12_STATE_OBJECT_CONFIG` must agree across exports defined by the same state object description. Existing collections may use different policies. An addition may also use a different policy from the existing state object. Generic programs and partial graphics programs can [override the policy with pipeline state flags](#program-pipeline-flags).

The application may specify a debug break flag in `D3D12_STATE_OBJECT_CONFIG` or a [`D3D12_PIPELINE_STATE_FLAGS`](pipeline-state.md#d3d12-pipeline-state-flags) subobject only if the device supports Shader Model 6.10 or later and reports at least one [debug break capability](diagnostics.md#d3d12_feature_data_debug_break). The application must not set both debug break flags in the same subobject. `CreateStateObject` and `AddToStateObject` return `E_INVALIDARG` for either violation.

<a id="state-object-omm-flag"></a>

#### Opacity micromap flag

Within one state object description, [`D3D12_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS`](#program-pipeline-flags) must match for all exports. A collection whose shaders are fully resolved within it keeps the flags it was compiled with, and an executable or raytracing pipeline containing it does not have to declare the same ones.

The flag also does not need to match across [AddToStateObject()](#addtostateobject) calls. Each addition's flags apply to the shaders it adds. Existing shaders retain the behavior they were compiled with.

An older runtime that does not recognize this flag rejects it when it arrives in a DXIL library. When the application specifies the same flag through the API, the runtime drops it and creation succeeds.

<a id="subobject-association-behavior"></a>

## Subobject associations

A [subobject association](#association-descriptors) specifies which shader exports use a given subobject. A DXIL library can refer to subobjects or exports that are not yet defined. A collection may defer resolution only as permitted by its [dependency flags](#d3d12_state_object_flags). Executable state objects must resolve all references.

### Default associations

Default associations serve as a convenience for the common case where a
given subobject (like a root signature) will be used with many shaders.

#### Terminology

For the subsequent discussion consider the following **scopes** of
visibility where a set of shaders can be found:

- a given DXIL library

- a collection state object, which may get shaders from one or more
  DXIL libraries

- an executable state object (e.g. RTPSO), which may get shaders from
  one or more collections and/or DXIL libraries

A given scope can **contain** other inner scopes, or outer scopes can
**enclose** it.

#### Declaring a default association

There are two ways to declare a default association for a subobject to a
set of shaders:

1. Declare a subobject in a given scope with no explicit associations
   in that scope that reference it, subject to the
   [default-candidate resolution](#default-resolution) rules.  If this subobject is involved in
   an association defined in any *other* scope including enclosing or
   contained scopes, it doesn't affect that locally this subobject is a candidate
   for a default association.

2. Define an association with an empty export list. The subobject specified may or may not be in the current scope.

#### Behavior of a default association

In a default association a subobject is associated with all candidate
exports in the current and contained scopes, but not to enclosing
scopes.  Candidates to be associated are exports for which the
association would make sense, and that don't have an explicit
association with another subobject of the same type already.  There is
one exception, where default association can **override** an existing
association on an export, described later.

### Explicit associations

Explicit associations associate a given subobject to a specific nonempty
list of exports.

The subobject being associated (e.g. root signature) and/or the listed
exports can be in any scope in the object.

### Multiple associations of a subobject

A given subobject can be referenced in multiple association definitions,
explicit and/or default. This way any given association definition
doesn't need to be all-knowing (does not need to be aware of all
shaders a subobject may be relevant to).

Multiple association declarations also enable, for instance, broadcasting a default association for a given subobject into multiple scopes. In this case, each association declaration (in a different scope) uses an empty export list (making it a default association) but references the same subobject.

### Conflicting subobject associations

If there are multiple explicit associations of the same subobject type (with different
subobject definitions) that map to a given shader export, this is a
conflict. If a conflict is discovered during DXIL library creation,
library creation will fail. Otherwise if a conflict is discovered during
state object creation, that fails.

The determination of conflicts doesn't care what scope(s) hold the
associations, subobjects being associated or shader export within a
given state object (or single scope DXIL library). This is because by
definition, explicit associations can reach anywhere in a state object
(or DXIL library).

There is one exception where a conflict doesn't cause a failure and
instead there is a precedence order that causes an override:

#### Exception: overriding DXIL library associations

Subobject associations (default or explicit) declared directly in state
objects that target an export in a directly included DXIL library cause
any other association of the same subobject type to that export that was defined in any DXIL
library (same or other library) to no longer apply to that export. And
as a result, the subobject association declared directly in the state
object "wins" and overrides the DXIL based association. This includes
associations defined at state object scope via either
[D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_subobject_to_exports_association) (association at state object
scope for a subobject also defined at state object scope) or
[D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION](#d3d12_dxil_subobject_to_exports_association) (association at state
object scope for a subobject defined in a DXIL library).

Associations declared in state objects do not override any existing
associations in contained collections (including DXIL libraries the
contained collections may have).

> The reason overriding is only defined for DXIL libraries directly passed into a given state object's creation is the following. Drivers never have to worry about compiling code that came from a DXIL library during state object creation only to have to recompile later because multiple subobject overrides happened. e.g. creating a collection that overrides associations in a DXIL library then creating an RTPSO that includes the collection and tries to override an association again is invalid (the second association becomes conflicting and state object creation fails).
>
> The value in supporting overriding of subobject associations is to give programmatic code (i.e. performing state object creation) one chance to override what is in a static DXIL library, without having to patch the DXIL library itself.

<a id="default-resolution"></a>

### Default-candidate and library resolution

For each associatable subobject type in a scope, an explicitly declared default (an association with an empty export list) takes precedence over implicit default candidates. Otherwise, an implicit default exists only when the unassociated candidates have one unique definition. Identical duplicate definitions count as one. Multiple distinct candidate definitions supply no implicit default. Multiple distinct candidates do not by themselves cause creation to fail. A required association that is missing can cause creation to fail.

First apply the state object associations and the override rules for directly included DXIL libraries. For each remaining unassociated export and type, use the explicit library associations targeting that export. Conflicting definitions cause creation to fail. If none applies, use the default from the library that defines the export. An association in a contained collection cannot be overridden.

### Subobject associations for hit groups

[Hit groups](raytracing-pipelines.md#hit-groups) reference a set of component shaders, such as
a closest hit shader, any hit shader, and/or intersection shader.
Subobject associations (like associating a local root signature to a
shader) can be made directly to the individual component shaders used by
a hit group and/or directly to the hit group. Making the association to
the hit group can be convenient, as it applies to all the component
shaders (so they don't need individual associations). If both a hit
group has an association and its component shaders have associations,
they must match. If a hit group doesn't have a particular subobject
association, the associations for all component shaders must match. So
different component shaders can't use different local root signatures,
for instance.

<a id="subobject-association-requirements"></a>

### Subobject association requirements

This table describes requirements for each subobject type that supports
being associated with shader exports.

The "Match rule" column describes whether a subobject association is
required or optional for any given shader and whether the definition of
the subobject must match that of other shaders.

The "Match scope" column describes what set of shader code the matching
requirement applies to.

The raytracing shader config and raytracing pipeline config rows apply to raytracing state objects. For work graph node shaders and generic program shaders, the applicable root signature, node mask and state object config rows apply. A [collection](#collection-state-object) that allows unresolved dependencies may defer the required raytracing associations until it is included in an executable state object.

| Subobject type                                                  | Match rule                                   | Match scope                                                                                                                                                          |
| --------------------------------------------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Raytracing shader config](#d3d12_raytracing_shader_config)     | Required & matching for all exports          | Full state object. |
| [Raytracing pipeline config](#d3d12_raytracing_pipeline_config) or [config1](#d3d12_raytracing_pipeline_config1) | Required & matching for all exports          | Full state object. |
| [Global root signature](#d3d12_global_root_signature)           | Optional, if present must match shader entry | Call graph reachable from shader entry. |
| [Local root signature](#d3d12_local_root_signature)            | Optional, if present must match shader entry | Call graph reachable from shader entry (not including calls through shader tables). |
| [Node mask](#d3d12_node_mask)                                  | Optional, if present match for all exports   | Full state object. |
| [State object config](#d3d12_state_object_config)               | Optional, if present match for all exports   | Local state object only. An executable that allows [state object additions](#d3d12_state_object_flags) can import only collections that also allow additions. |

<a id="association-descriptors"></a>

## Association descriptions

<a id="d3d12_subobject_to_exports_association"></a>

### D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION

```cpp
typedef struct D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION
{
    const D3D12_STATE_SUBOBJECT* pSubobjectToAssociate;
    UINT NumExports;
    LPCWSTR* pExports;
} D3D12_SUBOBJECT_TO_EXPORTS_ASSOCIATION;
```

Associates a subobject defined directly in a state object with shader
exports. Depending on the choice of flags in the optional
[D3D12_STATE_OBJECT_CONFIG](#d3d12_state_object_config) subobject for
opting in to cross linkage, the exports being associated don't
necessarily have to be present in the current state object (or one that
has been seen yet) -- to be resolved later, e.g. on RTPSO creation. See
[Subobject association behavior](#subobject-association-behavior) for detail.

Member                              | Definition
---------                           | ----------
`pSubobjectToAssociate` | Pointer to subobject in current state object to define an association to.
`NumExports` | Size of export array. If 0, this is being explicitly defined as a default association. Without an explicit default, the unassociated candidates of that type in the same scope must have one unique definition to supply an [implicit default](#default-resolution).
`pExports` | [in] Exports to associate subobject with.

<a id="d3d12_dxil_subobject_to_exports_association"></a>

### D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION

```cpp
typedef struct D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION
{
    LPCWSTR SubobjectToAssociate;
    UINT NumExports;
    LPCWSTR* pExports;
} D3D12_DXIL_SUBOBJECT_TO_EXPORTS_ASSOCIATION;
```

Associates a subobject defined in a DXIL library (not necessarily one
that has been seen yet) with shader exports. See [Subobject association behavior](#subobject-association-behavior).

Member                              | Definition
---------                           | ----------
`SubobjectToAssociate` | Name of subobject defined in a DXIL library.
`NumExports` | Size of export array. If 0, this is being explicitly defined as a default association. Without an explicit default, the unassociated candidates of that type in the same scope must have one unique definition to supply an [implicit default](#default-resolution).
`pExports` | [in] Exports to associate subobject with.

<a id="configuration-and-root-signature-relationships"></a>

## Root signatures and node masks

<a id="root-binding"></a>
<a id="d3d12_global_root_signature"></a>

### D3D12_GLOBAL_ROOT_SIGNATURE

```cpp
typedef struct D3D12_GLOBAL_ROOT_SIGNATURE
{
    ID3D12RootSignature* pGlobalRootSignature;
} D3D12_GLOBAL_ROOT_SIGNATURE;
```

This [subobject](#subobject-association-requirements) defines a global root signature that will be used with
associated shaders. The presence of this subobject in a state object is
**optional**. The combination of global and/or local root signatures
associated with any given shader function must define all resource
bindings declared by the shader. See [root signature representation and compatibility requirements](binding.md#local-signatures).

If any given function in a call graph is associated with a particular
global root signature, any other functions in the graph must either be
associated with the same global root signature or none, and the shader
entry (the root of the call graph) must be associated with the global
root signature.

Different shaders can use different global root signatures (or none)
within a state object, however any shaders referenced during a
particular [DispatchRays()](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) operation from a
CommandList must have specified the same global root signature as what
has been set on the CommandList as the compute root signature. So it is
valid to define a single large state object with multiple global root
signatures associated with different subsets of the shaders -- apps are
not forced to split their state object just because some shaders use
different global root signatures.

Member                              | Definition
---------                           | ----------
`pGlobalRootSignature` | Root signature that will function as a global root signature. State object holds a reference.

<a id="d3d12_local_root_signature"></a>

### D3D12_LOCAL_ROOT_SIGNATURE

```cpp
typedef struct D3D12_LOCAL_ROOT_SIGNATURE
{
    ID3D12RootSignature* pLocalRootSignature;
} D3D12_LOCAL_ROOT_SIGNATURE;
```

This [subobject](#subobject-association-requirements) defines a local root signature that will be used with
associated shaders. The presence of this subobject in a state object is
**optional**. The combination of global and/or local root signatures
associated with any given shader function must define all resource
bindings declared by the shader. See [root signature representation and compatibility requirements](binding.md#local-signatures).

If any given function in a call graph (not counting calls across shader
tables) is associated with a particular local root signature, any other
functions in the graph must either be associated with the same local
root signature or none, and the shader entry (the root of the call
graph) must be associated with the local root signature.

This corresponds to the fact that the set of code reachable from a given
shader entry gets invoked from a shader identifier in a [shader record](raytracing-pipelines.md#shader-record), where a single set of local root arguments apply. Of course different shaders can use
different local root signatures (or none), as their shader identifiers
will be in different shader records.

Member                              | Definition
---------                           | ----------
`pLocalRootSignature` | Root signature that will function as a local root signature. State object holds a reference.

<a id="d3d12_node_mask"></a>

### D3D12_NODE_MASK

```cpp
typedef struct D3D12_NODE_MASK
{
    UINT NodeMask;
} D3D12_NODE_MASK;
```

The [node mask subobject](#subobject-association-requirements) identifies which GPU nodes the state object
applies to. It is optional; in its absence the state object applies to
all available nodes. If a node mask subobject has been associated with
any part of a state object, a node mask association must be made to all
exports in a state object (including imported collections) and all node
mask subobjects that are referenced must have matching content.

<a id="raytracing-payloads"></a>

## Raytracing object payloads

<a id="d3d12_hit_group_desc"></a>

### D3D12_HIT_GROUP_DESC

```cpp
typedef struct D3D12_HIT_GROUP_DESC
{
    LPCWSTR HitGroupExport;
    D3D12_HIT_GROUP_TYPE Type;
    LPCWSTR AnyHitShaderImport;
    LPCWSTR ClosestHitShaderImport;
    LPCWSTR IntersectionShaderImport;
} D3D12_HIT_GROUP_DESC;
```

Member                              | Definition
---------                           | ----------
`HitGroupExport` | Name to give to hit group.
`Type` | See [D3D12_HIT_GROUP_TYPE](#d3d12_hit_group_type).
`AnyHitShaderImport` | [in] Optional name of anyhit shader. Can be used with all hit group types.
`ClosestHitShaderImport` | [in] Optional name of closesthit shader. Can be used with all hit group types.
`IntersectionShaderImport` | [in, optional] Name of the intersection shader. Required for procedural primitives and forbidden for triangles.

<a id="d3d12_hit_group_type"></a>

### D3D12_HIT_GROUP_TYPE

```cpp
typedef enum D3D12_HIT_GROUP_TYPE
{
    D3D12_HIT_GROUP_TYPE_TRIANGLES = 0x0,
    D3D12_HIT_GROUP_TYPE_PROCEDURAL_PRIMITIVE = 0x1,
} D3D12_HIT_GROUP_TYPE;
```

Specify the type of hit group. For triangles, the hit group can't
contain an intersection shader. For procedural primitives, the hit group
must contain an intersection shader.

<a id="d3d12_raytracing_shader_config"></a>

### D3D12_RAYTRACING_SHADER_CONFIG

```cpp
typedef struct D3D12_RAYTRACING_SHADER_CONFIG
{
    UINT    MaxPayloadSizeInBytes;
    UINT    MaxAttributeSizeInBytes;
} D3D12_RAYTRACING_SHADER_CONFIG;
```

A raytracing pipeline needs one [raytracing shader configuration](#subobject-association-requirements). If
multiple shader configurations are present (such as one in each
[collection](#collection-state-object) to enable independent driver compilation for each one) they
must all match when combined into a raytracing pipeline.

Member                              | Definition
---------                           | ----------
`MaxPayloadSizeInBytes` | The maximum storage for scalars (counted as 4 bytes each) in ray payloads in raytracing pipelines that contain this program.  Callable shader payloads are not part of this limit.  For Shader Model 6.7 or later, drivers ignore this field when [payload access qualifiers](raytracing-pipelines.md#payload-size) are enabled. For Shader Model 6.6, the application must set this field even when using payload access qualifiers.
`MaxAttributeSizeInBytes` | The maximum storage in bytes for scalars (counted as 4 bytes each) that can be used for attributes in pipelines that contain this shader. The value cannot exceed [D3D12_RAYTRACING_MAX_ATTRIBUTE_SIZE_IN_BYTES](raytracing-pipelines.md#constants).

<a id="d3d12_raytracing_pipeline_config"></a>

### D3D12_RAYTRACING_PIPELINE_CONFIG

```cpp
typedef struct D3D12_RAYTRACING_PIPELINE_CONFIG
{
    UINT    MaxTraceRecursionDepth;
} D3D12_RAYTRACING_PIPELINE_CONFIG;
```

A raytracing pipeline needs one [raytracing pipeline configuration](#subobject-association-requirements). If
multiple pipeline configurations are present (such as one in each
[collection](#collection-state-object) to enable independent driver compilation for each one) they
must all match when combined into a raytracing pipeline.

Member                              | Definition
---------                           | ----------
`MaxTraceRecursionDepth` | Limit on ray recursion for the raytracing pipeline. See [Ray recursion limit](raytracing-pipelines.md#ray-recursion-limit).

<a id="d3d12_raytracing_pipeline_config1"></a>

### D3D12_RAYTRACING_PIPELINE_CONFIG1

```cpp
typedef struct D3D12_RAYTRACING_PIPELINE_CONFIG1
{
    UINT                            MaxTraceRecursionDepth;
    D3D12_RAYTRACING_PIPELINE_FLAGS Flags;
} D3D12_RAYTRACING_PIPELINE_CONFIG1;
```

This configuration specifies the recursion limit and pipeline flags. `D3D12_RAYTRACING_PIPELINE_CONFIG1` requires [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) raytracing support.

A raytracing pipeline needs one [raytracing pipeline configuration](#subobject-association-requirements). If
multiple pipeline configurations are present (such as one in each
[collection](#collection-state-object) to enable independent driver compilation for each one) they
must all match when combined into a raytracing pipeline.

Member                              | Definition
---------                           | ----------
`MaxTraceRecursionDepth` | Limit on ray recursion for the raytracing pipeline. See [Ray recursion limit](raytracing-pipelines.md#ray-recursion-limit).
`Flags` | See [D3D12_RAYTRACING_PIPELINE_FLAGS](#d3d12_raytracing_pipeline_flags).

<a id="d3d12_raytracing_pipeline_flags"></a>

### D3D12_RAYTRACING_PIPELINE_FLAGS

```cpp
typedef enum D3D12_RAYTRACING_PIPELINE_FLAGS
{
    D3D12_RAYTRACING_PIPELINE_FLAG_NONE = 0x0,
    D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES = 0x100,
    D3D12_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES = 0x200,
    D3D12_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS = 0x400,
} D3D12_RAYTRACING_PIPELINE_FLAGS;
```

Flags member of [D3D12_RAYTRACING_PIPELINE_CONFIG1](#d3d12_raytracing_pipeline_config1).

See [Pipeline flag traversal behavior](ray-traversal.md#pipeline-flag-traversal-behavior).

<a id="configuration-bounds"></a>

### Configuration bounds

Raytracing pipeline state objects must [declare](#d3d12_raytracing_pipeline_config) a maximum ray recursion
depth (in the range [\[0..31\]](raytracing-pipelines.md#constants)).

```cpp
const UINT D3D12_RAYTRACING_MAX_ATTRIBUTE_SIZE_IN_BYTES = 32;
```

```cpp
const UINT D3D12_RAYTRACING_MAX_DECLARABLE_TRACE_RECURSION_DEPTH = 31;
```

<a id="subobject-definitions"></a>

## DXIL subobject definitions

<a id="dxil-hit-group"></a>

### Hit group

A `TriangleHitGroup` is a hit group with zero or one anyhit shaders and
zero or one closesthit shaders listed in this order by name (string).

Use an empty string to omit a shader type.

Example:

```hlsl
TriangleHitGroup my_group_name =
{
  "anyhit_main",
  "" // no closesthit
};
```

A `ProceduralPrimitiveHitGroup` is a hit group with zero or one
anyhit, zero or one closesthit and one intersection shader,
listed in this order by name (string).

Use an empty string to omit a shader type.

Example:

```hlsl
ProceduralPrimitiveHitGroup my_procedural_group_name =
{
  "anyhit_main",
  "closesthit_main",
  "intersection_main",
};
```

<a id="dxil-root-signature"></a>

### Root signature

A named root signature that can be used globally in a raytracing pipeline
or associated with shaders by name. The root signature is global for all
shaders in a [DispatchRays](raytracing-pipelines.md#id3d12graphicscommandlist4dispatchrays) call.

```hlsl
GlobalRootSignature my_rs_name =
{
    "root signature definition"
};
```

<a id="dxil-local-root-signature"></a>

### Local root signature

A named local root signature that can be associated with shaders. A
local root signature defines the structure of additional root arguments
read from the shader record in the shader table.

```hlsl
LocalRootSignature my_local_rs_name =
{
    "local root signature definition"
};
```

<a id="dxil-subobject-to-entrypoint-association"></a>

### Subobject to entrypoint association

An association between one subobject, such as a local root signature and
a list of shader entry points. The subobject is referenced by name in a
string, and the list of entry points is supplied as a
semicolon-separated list of function names in a string.

```hlsl
SubobjectToEntrypointAssociation my_association_name =
{
    "subobject_name",
    "function1;function2;function3"
};
```

<a id="dxil-raytracing-shader-config"></a>

### Raytracing shader config

Defines the maximum sizes in bytes for the [ray payload](raytracing-pipelines.md#ray-payload-structure) and [intersection attributes](raytracing-pipelines.md#intersection-attributes-structure).
See the API equivalent: [D3D12_RAYTRACING_SHADER_CONFIG](#d3d12_raytracing_shader_config).

```hlsl
RaytracingShaderConfig shader_config_name =
{
    maxPayloadSizeInBytes,
    maxAttributeSizeInBytes
};
```

<a id="dxil-raytracing-pipeline-config"></a>

### Raytracing pipeline config

Defines the maximum [TraceRay()](raytracing-pipelines.md#traceray) recursion depth. See the API
equivalent: [D3D12_RAYTRACING_PIPELINE_CONFIG](#d3d12_raytracing_pipeline_config).

```hlsl
RaytracingPipelineConfig config_name =
{
    maxTraceRecursionDepth
};
```

<a id="dxil-raytracing-pipeline-config1"></a>

### Raytracing pipeline config1

Defines the maximum [TraceRay()](raytracing-pipelines.md#traceray) recursion depth as well as raytracing pipeline flags. See the API
equivalent: [D3D12_RAYTRACING_PIPELINE_CONFIG1](#d3d12_raytracing_pipeline_config1).

```hlsl
RaytracingPipelineConfig1 config_name =
{
    maxTraceRecursionDepth,
    RAYTRACING_PIPELINE_FLAG_NONE
};
```

The HLSL constants use the prefix `RAYTRACING_PIPELINE_FLAG_`. See [pipeline flag traversal behavior](ray-traversal.md#pipeline-flag-traversal-behavior).

This subobject is only available on devices with [Tier 1.1](devices-and-capabilities.md#raytracing-tiers) raytracing support.

<a id="generic-programs"></a>

## Generic programs

Generic programs combine shaders with pipeline state, including graphics subobjects such as rasterizer and blend settings.

An app can define a set of shaders to be active together by defining a program of type `GENERIC_PROGRAM` in a state object. This is constructed using the same state object infrastructure used for raytracing and work graph state objects, via the [CreateStateObject](#createstateobject) API.

### Supported shader targets
Exports specified in generic programs support non-library Shader Model 6.0+ targets such as `vs_*` and `ps_*`, but not `lib_*`. Shaders can be added to a state object using a [DXIL library subobject](#d3d12_dxil_library_desc).

Shaders compiled with DXC version 1.8 or newer via these targets will appear as if they have a single export whose name is the entrypoint's name in HLSL as expected. Shaders compiled with older DXC work similarly, except the runtime can't find the shader's entrypoint name. To handle the missing entrypoint name the app must rename it and the name of the shader entrypoint in HLSL is ignored. The shader entrypoint name can be renamed when included in a DXIL library subobject, via [export desc](#d3d12_export_desc).

### Resource binding

If a shader in a generic program specifies a root signature, the runtime creates a root signature subobject and associates it with the shader entry point. The embedded root signature must match the global root signature or any root signature associated with a shader in the program.

A DXIL library in the same state object can also define a [subobject association](#subobject-association-behavior) that names a generic program's shader entry point. Only root signature associations from a DXIL library apply to non-library shader entry points.

<a id="d3d12_generic_program_desc"></a>

### D3D12_GENERIC_PROGRAM_DESC

```cpp
typedef struct D3D12_GENERIC_PROGRAM_DESC
{
    LPCWSTR ProgramName;
    UINT NumExports;
    LPCWSTR* pExports;
    UINT    NumSubobjects;
    const D3D12_STATE_SUBOBJECT* const* ppSubobjects;
} D3D12_GENERIC_PROGRAM_DESC;
```

Member                           | Definition
---------                           | ----------
`ProgramName` | Name of the generic program in the state object. This can be used in [GetProgramIdentifier()](#getprogramidentifier).
`NumExports` | Size of the `pExports` array.  If 0, that array is ignored and can be null.
`pExports` | [in] Array of shader entrypoints or [partial graphics program](#partial-graphics-programs) names to use in the program. A partial graphics program is only allowed to be referenced by name. It cannot be added as a subobject when specifying a generic program.  Collectively they must make sense to be used together.  A graphics program must contain either a vertex shader or a mesh shader, as well as any other desired shaders that can go with them. A compute program contains a compute shader.
`NumSubobjects` | Size of the `ppSubobjects` array.  If 0, that array is ignored and can be null.
`ppSubobjects` | [in, optional] Array of pointers to subobjects to include in the program.  This can be any of the [subobjects that can be listed in a generic program](#subobjects-that-can-be-listed-in-a-generic-program) that are needed.  For example `INPUT_LAYOUT`, `BLEND` etc.

See [Graphics pipeline compatibility](pipeline-state.md#compatibility).

Use [subobject associations](#subobject-association-behavior) for subobjects that apply directly to shaders, such as root signatures. If a subobject of a given type is associated with multiple shaders in a generic program, its definitions must match for those shaders.

<a id="subobjects-that-can-be-listed-in-a-generic-program"></a>

#### Subobjects that can be listed in a generic program

To use any of the subobjects below, directly list them in a [generic program description](#d3d12_generic_program_desc), as opposed to using subobject associations. When linking [partial graphics programs](#partial-graphics-programs), the generic program supplies the remaining state. It cannot override state fixed by a partial program, including defaults selected when late linking was disabled.

Subobject | Payload | Default if missing
--- | --- | ---
`D3D12_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT` | `D3D12_STREAM_OUTPUT_DESC` | [Stream output](#missing-stream_output)
`D3D12_STATE_SUBOBJECT_TYPE_BLEND` | `D3D12_BLEND_DESC` | [Blend](#missing-blend)
`D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_MASK` | `UINT` | [Sample mask](#missing-sample_mask)
`D3D12_STATE_SUBOBJECT_TYPE_RASTERIZER` | `D3D12_RASTERIZER_DESC2` | [Rasterizer](#missing-rasterizer)
`D3D12_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT` | `D3D12_INPUT_LAYOUT_DESC` | [Input layout](#missing-input_layout)
`D3D12_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE` | `D3D12_INDEX_BUFFER_STRIP_CUT_VALUE` | [Index buffer strip cut value](#missing-ib_strip_cut_value)
`D3D12_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY` | `D3D12_PRIMITIVE_TOPOLOGY_TYPE` | [Primitive topology](#missing-primitive_topology)
`D3D12_STATE_SUBOBJECT_TYPE_RENDER_TARGET_FORMATS` | `D3D12_RT_FORMAT_ARRAY` | [Render target formats](#missing-render_target_formats)
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL_FORMAT` | `DXGI_FORMAT` | [Depth stencil format](#missing-depth_stencil_format)
`D3D12_STATE_SUBOBJECT_TYPE_SAMPLE_DESC` | `DXGI_SAMPLE_DESC` | [Sample description](#missing-sample_desc)
`D3D12_STATE_SUBOBJECT_TYPE_FLAGS` | [`D3D12_PIPELINE_STATE_FLAGS`](#program-pipeline-flags) | [Flags](#missing-flags)
`D3D12_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING` | `D3D12_VIEW_INSTANCING_DESC` | [View instancing](#missing-view_instancing)
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL` | `D3D12_DEPTH_STENCIL_DESC` | [Depth stencil](#missing-depth_stencil-or-depth_stencil1-or-depth_stencil2)
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL1` | `D3D12_DEPTH_STENCIL_DESC1` | [Depth stencil](#missing-depth_stencil-or-depth_stencil1-or-depth_stencil2)
`D3D12_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL2` | `D3D12_DEPTH_STENCIL_DESC2` | [Depth stencil](#missing-depth_stencil-or-depth_stencil1-or-depth_stencil2)

<a id="program-pipeline-flags"></a>

#### Pipeline state flags in programs

A generic program or [partial graphics program](#partial-graphics-programs) can specify a [shader debug break policy](diagnostics.md#shader-debug-breaks) in `D3D12_STATE_SUBOBJECT_TYPE_FLAGS`. An explicit debug break flag overrides the [state object configuration](#d3d12_state_object_config) for that program. For example, a program can specify `D3D12_PIPELINE_STATE_FLAG_DEBUG_BREAK_FORCE_NOP` even when the state object specifies `D3D12_STATE_OBJECT_FLAG_DEBUG_BREAK_ALWAYS_BREAK`. If the program omits the `FLAGS` subobject, it uses the state object policy.

The [pre-6.9 RayQuery opacity micromap opt-in](ray-traversal.md#pre-sm69-rayquery-flags) must be known when the shader is compiled, which can happen before the program is defined. Specify `D3D12_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS` in the [state object configuration](#state-object-omm-flag). `CreateStateObject` and `AddToStateObject` return `E_INVALIDARG` if a `FLAGS` subobject specifies `D3D12_PIPELINE_STATE_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS`.

<a id="defaults-for-subobjects-missing-from-a-generic-program"></a>

### Defaults for subobjects missing from a generic program

#### Missing STREAM_OUTPUT

When stream output is not present in a generic program it is disabled as if the following values:

```cpp
    pSODeclaration = nullptr;
    NumEntries = 0;
    pBufferStrides = nullptr;
    NumStrides = 0;
    RasterizedStream = 0;
```

#### Missing BLEND

BLEND default parameter values:

```cpp
    AlphaToCoverageEnable =	FALSE;
    IndependentBlendEnable = FALSE;
    RenderTarget[0].BlendEnable = FALSE;
    RenderTarget[0].LogicOpEnable =	FALSE;
    RenderTarget[0].SrcBlend = D3D12_BLEND_ONE;
    RenderTarget[0].DestBlend = D3D12_BLEND_ZERO;
    RenderTarget[0].BlendOp = D3D12_BLEND_OP_ADD;
    RenderTarget[0].SrcBlendAlpha = D3D12_BLEND_ONE;
    RenderTarget[0].DestBlendAlpha = D3D12_BLEND_ZERO;
    RenderTarget[0].BlendOpAlpha = D3D12_BLEND_OP_ADD;
    RenderTarget[0].LogicOp = D3D12_LOGIC_OP_NOOP;
    RenderTarget[0].RenderTargetWriteMask = D3D12_COLOR_WRITE_ENABLE_ALL;
```

#### Missing SAMPLE_MASK

The default value is `UINT_MAX`.

#### Missing RASTERIZER

Default parameter values:

```cpp
    FillMode = D3D12_FILL_MODE_SOLID;
    CullMode = D3D12_CULL_MODE_BACK;
    FrontCounterClockwise = FALSE;
    DepthBias = D3D12_DEFAULT_DEPTH_BIAS;
    DepthBiasClamp = D3D12_DEFAULT_DEPTH_BIAS_CLAMP;
    SlopeScaledDepthBias = D3D12_DEFAULT_SLOPE_SCALED_DEPTH_BIAS;
    DepthClipEnable = TRUE;
    LineRasterizationMode = D3D12_LINE_RASTERIZATION_MODE_ALIASED;
    ForcedSampleCount = 0;
    ConservativeRaster = D3D12_CONSERVATIVE_RASTERIZATION_MODE_OFF;
```

#### Missing INPUT_LAYOUT

The default is no input buffers, which might be used for:

- a pipeline without the Input Assembler
- a pipeline with the Input Assembler, and the shader uses ID system values to identify vertices and manually fetch data.

```cpp
    pInputElementDescs = nullptr;
    NumElements = 0;
```

<a id="missing-index_buffer_strip_cut_value"></a>

#### Missing IB_STRIP_CUT_VALUE

The default value is `D3D12_INDEX_BUFFER_STRIP_CUT_VALUE_DISABLED`.

#### Missing PRIMITIVE_TOPOLOGY

For programs with a vertex shader, the default value is `D3D12_PRIMITIVE_TOPOLOGY_TYPE_UNDEFINED`. An unspecified primitive topology will fail state object creation.

For programs with a mesh shader, the mesh shader itself declares an output topology, so a primitive topology subobject isn't needed.  If a primitive topology subobject happens to be present, the runtime enforces that it matches what the mesh shader declared.

#### Missing RENDER_TARGET_FORMATS

The default value used is no render target.

```cpp
    NumRenderTargets = 0;
```

#### Missing DEPTH_STENCIL_FORMAT

The default value is no depth stencil target.

#### Missing SAMPLE_DESC

SAMPLE_DESC default parameter values:

```cpp
    Count = 1;
    Quality = 0;
```

#### Missing VIEW_INSTANCING

 VIEW_INSTANCING default parameter values:

```cpp
    ViewInstanceCount = 0;
    pViewInstanceLocations = nullptr;
    Flags = D3D12_VIEW_INSTANCING_FLAG_NONE;
```

#### Missing FLAGS

 The default is `D3D12_PIPELINE_STATE_FLAG_NONE`.

#### Missing DEPTH_STENCIL or DEPTH_STENCIL1 or DEPTH_STENCIL2

DEPTH_STENCIL_DESC2 default parameter values:

```cpp
    DepthEnable = TRUE;
    DepthWriteMask = D3D12_DEPTH_WRITE_MASK_ALL;
    DepthFunc = D3D12_COMPARISON_FUNC_LESS;
    StencilEnable = FALSE;
    const D3D12_DEPTH_STENCILOP_DESC1 defaultStencilOp =
    { D3D12_STENCIL_OP_KEEP, D3D12_STENCIL_OP_KEEP, D3D12_STENCIL_OP_KEEP, D3D12_COMPARISON_FUNC_ALWAYS,
      D3D12_DEFAULT_STENCIL_READ_MASK, D3D12_DEFAULT_STENCIL_WRITE_MASK };
    FrontFace = defaultStencilOp;
    BackFace = defaultStencilOp;
    DepthBoundsTestEnable = FALSE;
```

> If there is no DEPTH_STENCIL_DESC*, DEPTH_STENCIL_DESC2 is used as the default. If DESC or DESC1 is specified, the runtime upconverts to DESC2 for the driver, with missing entries filled with their individual defaults.

<a id="partial-graphics-programs"></a>

### Partial graphics programs

A partial graphics program groups shaders with the pipeline state needed to compile them. The application can reuse that compilation in several [generic programs](#d3d12_generic_program_desc) by supplying the remaining state when it links each program.

Partial programs can be defined in [collections](#collection-compilation) or in executable state objects.

Partial programs can be defined as:

- A [pre-rasterization shaders partial program](#pre-rasterization-shaders-partial-program).
- A [pixel shader partial program](#pixel-shader-partial-program).

Input layout and blend can be defined external to the partial programs, or they can be added to the pre-rasterization and pixel shader partial programs respectively.

Stream output is not valid for use in partial programs. Other [generic program subobjects](#subobjects-that-can-be-listed-in-a-generic-program) not listed in the partial program tables can be included in the full program. Root signatures are specified directly in shaders or associated directly with them rather than listed in program definitions.

<a id="d3d12_partial_graphics_program_desc"></a>

#### D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC

```cpp
typedef enum D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE
{
    D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_NONE = 0,
    D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_PRERASTERIZATION_SHADER = 1,
    D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_PIXEL_SHADER = 2,
} D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE;

typedef struct D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC
{
    LPCWSTR ProgramName;
    UINT NumExports;
    LPCWSTR* pExports;
    UINT NumSubobjects;
    const D3D12_STATE_SUBOBJECT* const* ppSubobjects;
    D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE ProgramType;
} D3D12_PARTIAL_GRAPHICS_PROGRAM_DESC;
```

##### Members

`ProgramName`

Name of the partial graphics program in the state object. Partial graphics program names must be unique in the joined set of partial graphics program names and shader export names added in the same state object.

`NumExports`

Size of the `pExports` array. If zero, that array is ignored and can be null.

`pExports`

[in] Array of shader entrypoints to use in the partial graphics program.

`NumSubobjects`

Size of the `ppSubobjects` array. If zero, that array is ignored and can be null.

`ppSubobjects`

[in, optional] Array of pointers to subobjects to include in the partial graphics program.

`ProgramType`

`D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_PRERASTERIZATION_SHADER` selects the [pre-rasterization shaders partial program](#pre-rasterization-shaders-partial-program). `D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_PIXEL_SHADER` selects the [pixel shader partial program](#pixel-shader-partial-program). `D3D12_PARTIAL_GRAPHICS_PROGRAM_TYPE_NONE` is invalid.

<a id="pre-rasterization-shaders-partial-program"></a>

#### Pre-rasterization shaders partial program

Subobject type | Is it required? | Notes
--------- | ---------- | ----------
Primitive topology | Yes, excluding MS | If specified for a mesh shader then it must match the topology specified in the shader code.
Shader(s) | Yes | A vertex shader or a mesh shader with an optional amplification shader. Hull, domain and geometry shaders are not supported. These shaders can be present in the state object directly or indirectly using an existing collection.
View instancing | Optional | If not present [default value](#missing-view_instancing) is used for this subobject. If not set here it can't be overridden later in the full program.
Output linkage signature | Optional | The [D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC](#d3d12_output_linkage_signature_desc) subobject describes the PS-consumed subset of the pre-rasterization stage outputs. It is populated from the PS input signature -- only the pre-rasterization outputs that the PS actually reads should be listed. This enables the driver to eliminate unused pre-rasterization outputs during shader compilation (dead-code elimination). The listed elements include both user-defined and system-value attributes. The non-system-value elements must match the corresponding elements in the pre-rasterization output signature.
Root signature | Yes, indirectly specified | This can't be added explicitly in the partial program but needs to be defined in the shader or deduced for e.g. from an association to the pre-rasterization shaders.
Pre-rasterization shaders partial program fields | Optional | The [D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC](#d3d12_prerasterization_shaders_partial_program_fields_desc) subobject provides a way to indicate `ExcludePS` and `LateLinkInputLayoutSubobject`.
Input layout | Optional | This can be specified in the pre-rasterization partial program or included in the full graphics program specification. To indicate that the input layout subobject is late linked when specifying the full program, `LateLinkInputLayoutSubobject` needs to be set to true in the pre-rasterization shaders partial program fields subobject. If the `LateLinkInputLayoutSubobject` is set to false and there is no input layout subobject specified then the driver assumes [default value](#missing-input_layout) and can't be overridden later in the full program.
Index buffer strip cut value | Optional | This can be specified in the pre-rasterization partial program or included in the full graphics program specification. If not present in either the driver assumes [default value](#missing-index_buffer_strip_cut_value)

<a id="pixel-shader-partial-program"></a>

#### Pixel shader partial program

Subobject type | Is it required? | Notes
--------- | ---------- | ----------
Shader | Yes | This is used to define the pixel shader. The shader can be present in the state object directly or indirectly using an existing collection.
PS partial program fields | Optional | The [D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC](#d3d12_pixel_shader_partial_program_fields_desc) subobject includes fields from the rasterizer and blend subobjects. These field values are baked into the PS partial program, they can't be overridden by specifying a blend/rasterizer subobject when using the PS partial program. If this subobject is not present, and a blend/rasterizer subobject is, then the values for the fields are taken from the larger object. If neither subobject is present, then the values are set to [default](#defaults-for-subobjects-missing-from-a-generic-program). If both subobjects are present, the values must match - this may be the case if (e.g.) a non-default value is needed for LineRasterizationMode.
Rasterizer desc | Optional | The `LineRasterizationMode` and `ForcedSampleCount` fields in the rasterizer desc have an impact on the PS partial program compilation. These two fields, if they have non-default values, can be specified using a PS partial program fields subobject or the full subobject. If the subobject is not present, and a PS partial program fields subobject is, then the values for the fields are taken from there. The rasterizer desc subobject can be included in the PS partial program or it can be specified when the PS partial program is combined with other state. To indicate that the rasterizer desc subobject is late linked when specifying the full program, `LateLinkRasterizerSubobject` needs to be set to true in the PS partial program. If `LateLinkRasterizerSubobject` is set to false and there is no rasterizer subobject specified then the driver assumes [default value](#missing-rasterizer).
Blend | Optional | The `AlphaToCoverageEnable` field in blend desc has an impact on the PS partial program compilation. This field, if it has a non-default value, can be specified using a PS partial program fields subobject or the full subobject. If this subobject is not present, and the PS partial program fields subobject is, then the value is taken from there. The blend subobject can be included in the PS partial program or it can be specified when the PS partial program is combined with other state. To indicate that the blend subobject is late linked when specifying the full program, `LateLinkBlendSubobject` needs to be set to true in the PS partial program. If `LateLinkBlendSubobject` is set to false and there is no blend subobject specified then the driver assumes [default value](#missing-blend) and can't be overridden later in the full program.
Root signature | Yes, indirectly specified | This can't be added explicitly in the partial program but needs to be defined in the shader or deduced for e.g. from an association to the pixel shader.
Primitive topology | Optional | MS output topology, or else the IA primitive topology -- in that priority order. This is added using the `D3D12_PRIMITIVE_TOPOLOGY_TYPE`, with these valid types: point, line, and triangle. If this subobject is not present in the PS partial program, the topology defaults to triangle regardless of which pre-rasterization stages are used. If the PS partial program topology needs to have a non-default value then a primitive topology subobject needs to be included.
Pre-rasterization output linkage | Conditional | The [D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC](#d3d12_prerasterization_output_linkage_signature_desc) subobject describes the PS-consumed subset of the pre-rasterization stage outputs. This is required for PS partial programs that are combined with a pre-rasterization partial program (excluding MS ones) using view instancing. The listed elements include both user-defined and system-value attributes. The non-system-value elements must exactly match the PS input signature, since this subobject is on the PS partial. When the PS partial program is paired with a pre-rasterization partial program, the non-system-value elements in this subobject and in the pre-rasterization partial program's output linkage signature must be an exact match.
Representative MS | Conditional | A representative [mesh shader](amplification-and-mesh-shaders.md#signature-linkage) is required for PS partial programs that are combined with a pre-rasterization partial program using MS. This is required to be an exact match of the mesh shader output declaration for the pre-rasterization partial program mesh shader. The values that are consumed by a PS must have the same DXC-produced register and component mappings as any other mesh shader that is used with this pixel shader partial program. This is not to be compiled as a MS and is only used for linking MS output with PS inputs.
Sample mask | Optional | This can be specified if the subobject needs a non-default value. If this subobject is not present because it is late linked when specifying the full program, the PS partial program fields subobject field `LateLinkSampleMaskSubobject` needs to be set to true in the PS partial program. If `LateLinkSampleMaskSubobject` is set to false and there is no sample mask subobject specified then the driver assumes [default value](#missing-sample_mask) and can't be overridden later in the full program.
Sample desc | Optional | This can be specified if the subobject needs a non-default value. If this subobject is not present because it is late linked when specifying the full program, the PS partial program fields subobject field `LateLinkSampleDescSubobject` needs to be set to true in the PS partial program. If `LateLinkSampleDescSubobject` is set to false and there is no sample desc subobject specified then the driver assumes [default value](#missing-sample_desc) and can't be overridden later in the full program.
Depth stencil format | Optional | This can be specified if the subobject needs a non-default value. If this subobject is not present because it is late linked when specifying the full program, the PS partial program fields subobject field `LateLinkDepthStencilFormatSubobject` needs to be set to true in the PS partial program. If `LateLinkDepthStencilFormatSubobject` is set to false and there is no depth stencil format subobject specified then the driver assumes [default value](#missing-depth_stencil_format) and can't be overridden later in the full program.
Render target format | Optional | This can be specified if the subobject needs a non-default value. If this subobject is not present because it is late linked when specifying the full program, the PS partial program fields subobject field `LateLinkRenderTargetFormatSubobject` needs to be set to true in the PS partial program. If `LateLinkRenderTargetFormatSubobject` is set to false and there is no render target format subobject specified then the driver assumes [default value](#missing-render_target_formats) and can't be overridden later in the full program.
Depth stencil | Optional | This can be specified if the subobject needs a non-default value. If this subobject is not present because it is late linked when specifying the full program, the PS partial program fields subobject field `LateLinkDepthStencilSubobject` needs to be set to true in the PS partial program. If `LateLinkDepthStencilSubobject` is set to false and there is no depth stencil subobject specified then the driver assumes [default value](#missing-depth_stencil-or-depth_stencil1-or-depth_stencil2)

<a id="d3d12_output_linkage_signature_desc"></a>

#### D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC

```cpp
typedef struct D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC
{
    const D3D12_OUTPUT_LINKAGE_ELEMENT_DESC *pOutputLinkageElementDescs;
    UINT NumElements;
} D3D12_OUTPUT_LINKAGE_SIGNATURE_DESC;
```

##### Members

Member | Description
--- | ---
[`pOutputLinkageElementDescs`](#d3d12_output_linkage_element_desc) | [in] Description of output linkage elements
`NumElements` | Number of elements

<a id="d3d12_output_linkage_element_desc"></a>

#### D3D12_OUTPUT_LINKAGE_ELEMENT_DESC

```cpp
typedef struct D3D12_OUTPUT_LINKAGE_ELEMENT_DESC
{
    LPCSTR SemanticName;
    UINT SemanticIndex;
    BYTE StartComponent;
    BYTE ComponentCount;
} D3D12_OUTPUT_LINKAGE_ELEMENT_DESC;
```

##### Members

Member | Description
--- | ---
`SemanticName` | The system or user semantic associated with this element.
`SemanticIndex` | The zero-based semantic index of the element.
`StartComponent` | The component of the entry to begin writing out to.
`ComponentCount` | The number of components of the entry to write out to.

<a id="d3d12_prerasterization_output_linkage_signature_desc"></a>

#### D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC

```cpp
typedef struct D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC
{
    const D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC *pOutputLinkageElementDescs;
    UINT NumElements;
} D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC;
```

##### Members

Member | Description
--- | ---
[`pOutputLinkageElementDescs`](#d3d12_prerasterization_output_linkage_element_desc) | [in] Description of output linkage elements
`NumElements` | Number of elements

<a id="d3d12_prerasterization_output_linkage_element_desc"></a>

#### D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC

```cpp
typedef struct D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC
{
    LPCSTR SemanticName;
    UINT SemanticIndex;
    BYTE StartComponent;
    BYTE ComponentCount;
} D3D12_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC;
```

##### Members

Member | Description
--- | ---
`SemanticName` | The system or user semantic associated with this element.
`SemanticIndex` | The zero-based semantic index of the element.
`StartComponent` | The component of the entry to begin writing out to.
`ComponentCount` | The number of components of the entry to write out to.

<a id="d3d12_prerasterization_shaders_partial_program_fields_desc"></a>

#### D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC

```cpp
typedef struct D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC
{
    BOOL ExcludePS;
    BOOL LateLinkInputLayoutSubobject;
} D3D12_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_DESC;
```

##### Members

Member | Description
--- | ---
`ExcludePS` | Specifies whether the pre-rasterization shaders partial program is linked with a pixel shader or not. A partial program with `ExcludePS` can only be used in a generic program that doesn't include a pixel shader.
`LateLinkInputLayoutSubobject` | Specifies whether the pre-rasterization shaders partial program input layout subobject is late linked. When it is set to false that means that when the subobject is not available in the pre-rasterization partial program, the driver uses [default values](#missing-input_layout).

<a id="d3d12_pixel_shader_partial_program_fields_desc"></a>

#### D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC

```cpp
typedef struct D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC
{
    D3D12_LINE_RASTERIZATION_MODE LineRasterizationMode;
    UINT ForcedSampleCount;
    BOOL AlphaToCoverageEnable;
    BOOL DualSourceBlendEnable;
    BOOL LateLinkRasterizerSubobject;
    BOOL LateLinkBlendSubobject;
    BOOL LateLinkSampleMaskSubobject;
    BOOL LateLinkSampleDescSubobject;
    BOOL LateLinkDepthStencilFormatSubobject;
    BOOL LateLinkRenderTargetFormatSubobject;
    BOOL LateLinkDepthStencilSubobject;
} D3D12_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_DESC;
```

##### Members

Member | Description
--- | ---
`LineRasterizationMode` | Specifies the rasterization mode type.
`ForcedSampleCount` | Specifies the rasterizer forced sample count.
`AlphaToCoverageEnable` | Specifies whether to use alpha-to-coverage as a multisampling technique when setting a pixel to a render target.
`DualSourceBlendEnable` | Specifies whether dual source blending is enabled or not.
`LateLinkRasterizerSubobject` | Specifies whether the pixel shader partial program rasterizer subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-rasterizer).
`LateLinkBlendSubobject` | Specifies whether the pixel shader partial program blend subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-blend).
`LateLinkSampleMaskSubobject` | Specifies whether the pixel shader partial program sample mask subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-sample_mask).
`LateLinkSampleDescSubobject` | Specifies whether the pixel shader partial program sample desc subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-sample_desc).
`LateLinkDepthStencilFormatSubobject` | Specifies whether the pixel shader partial program depth stencil format subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-depth_stencil_format).
`LateLinkRenderTargetFormatSubobject` | Specifies whether the pixel shader partial program render target format subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-render_target_formats).
`LateLinkDepthStencilSubobject` | Specifies whether the pixel shader partial program depth stencil subobject is late linked. When it is set to false that means that when the subobject is not available in the pixel shader partial program then, the driver uses [default values](#missing-depth_stencil-or-depth_stencil1-or-depth_stencil2).

<a id="creation"></a>

## Creation and incremental addition

[CreateStateObject](#createstateobject) creates a state object from a description. [AddToStateObject](#addtostateobject) creates a new state object from an existing one and a description of the additions. Applications can call these device methods from multiple threads simultaneously.

<a id="createstateobject"></a>

### ID3D12Device5::CreateStateObject

#### Declaration

```cpp
HRESULT CreateStateObject(
    const D3D12_STATE_OBJECT_DESC* pDesc,
    REFIID riid,
    void** ppStateObject
);
```

#### Behavior

Creates a [state object](#object-model) from `pDesc` and writes the requested interface to `ppStateObject` on success.

#### Parameters

`pDesc`

[in] Description of state object to create. See [D3D12_STATE_OBJECT_DESC](#d3d12_state_object_desc). To help generate this see the `CD3D12_STATE_OBJECT_DESC` helper class in d3dx12.h.

`riid`

[in] The IID of the state object interface ([`ID3D12StateObject`](#object-model)).

`ppStateObject`

[out] Returned state object.

#### Return values

`S_OK` for success. `E_INVALIDARG`, `E_OUTOFMEMORY` on failure. The debug layer provides detailed status information.

<a id="addtostateobject"></a>

### ID3D12Device7::AddToStateObject

#### Declaration

```cpp
HRESULT AddToStateObject(
    const D3D12_STATE_OBJECT_DESC* pAddition,
    ID3D12StateObject* pStateObjectToGrowFrom,
    REFIID riid,
    void** ppNewStateObject
);
```

#### Behavior

Creates a new state object that combines `pStateObjectToGrowFrom` with `pAddition` and writes the requested interface to `ppNewStateObject` on success.

`AddToStateObject` requires `D3D12_RAYTRACING_TIER_1_1` or higher for every call, including additions to generic program and work graph executable state objects. Calls below that tier fail with `E_INVALIDARG`.

The original state object and the portion being added must both opt in to being used with `AddToStateObject()`.  This is accomplished by specifying the flag [`D3D12_STATE_OBJECT_FLAG_ALLOW_STATE_OBJECT_ADDITIONS`](#d3d12_state_object_flags) as part of the `Flags` member of a [D3D12_STATE_OBJECT_CONFIG](#d3d12_state_object_config) subobject.

Incremental deletion is not supported. To remove contents, the application must create a smaller state object from scratch.

The application can release each version independently when it is no longer needed by recorded or in-flight work.

##### Raytracing pipeline additions

It is valid to create a branching lineage of state objects via `AddToStateObject`, even though the common case is likely only a single line of inheritance.  A given state object only exposes exports that it added plus what its parent exposed, and not what any siblings do.  Shader identifiers from a parent remain valid for its children, so do not need to be re-retrieved.

The runtime doesn't have to re-validate the correctness of the existing state object.  It only needs to check that what is being added is valid and doesn't conflict with what is already in the state object:

- The addition must be self-contained and valid as a separate [CreateStateObject](#createstateobject) description. Neither [collection dependency flag](#d3d12_state_object_flags) makes code visible across the two descriptions.

- Global subobject definitions, such as [D3D12_RAYTRACING_PIPELINE_CONFIG](#d3d12_raytracing_pipeline_config), must be consistent with how they are defined in the existing state object (e.g. same MaxTraceRecursionDepth).

- Any exported shader entrypoints (i.e. that support [shader identifiers](raytracing-pipelines.md#shader-identifier)) must have unique names that do not conflict with exports from the existing state object.

- Non shader entrypoints, such as library functions, are allowed to be defined over again (reusing a name with same or different code definition) relative to what is already in the state object - necessary if they need to be visible locally.  The same is true for any of the various [subobjects](#object-model) that are defined.

The runtime uses a shared mutex across all state objects within a family to enforce thread safety: The `AddToStateObject` API takes a writer lock on state objects within a family.  And APIs that retrieve shader export based information, [GetShaderIdentifier()](#getshaderidentifier) and [GetShaderStackSize()](raytracing-pipelines.md#id3d12stateobjectpropertiesgetshaderstacksize), take a shared reader lock on state objects in a family.

The new state object starts off with the same [pipeline stack size](raytracing-pipelines.md#id3d12stateobjectpropertiesgetpipelinestacksize) setting as the previous. (The runtime doesn't try to enforce thread safety against the app calling [SetPipelineStackSize()](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize) to change stack size on the existing state object while it is being used in an `AddToStateObject()` call.)  After `AddToStateObject()` returns a new state object, the app can call [GetShaderStackSize()](raytracing-pipelines.md#id3d12stateobjectpropertiesgetshaderstacksize) on newly added shaders to decide if the pipeline stack size for the new state object needs to be updated via [SetPipelineStackSize()](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize).

Behavior is undefined if shader identifiers are retrieved for new shaders from this call and they are accessed via shader tables by any already existing or in flight command list that references some older state object.  Use of the new shaders added to the state object can only occur from commands (such as DispatchRays or ExecuteIndirect calls) recorded in a command list **after** the call to `AddToStateObject`.

<a id="executable-additions"></a>

##### Executable state object additions

Additions to `D3D12_STATE_OBJECT_TYPE_EXECUTABLE` must form a linear sequence. Only the most recent version can serve as the base. The new version contains the addition and all preceding contents.

Valid additions to state objects of type `D3D12_STATE_OBJECT_TYPE_EXECUTABLE`:

- New shaders, [partial graphics programs](#partial-graphics-programs), [generic programs](#generic-programs), work graphs, subobjects like root signatures that shaders may need or building blocks of generic programs like blend state.
- New nodes of any [node type](work-graphs.md#d3d12_node_type) added to a [new or existing work graph](work-graphs.md#graph-additions) in the state object.

New generic programs and work graph nodes can reference new or existing shader exports by name. A generic program must list only subobjects specified in the addition itself.

A new generic program can reference a partial graphics program from the existing state object by name in `pExports`.

#### Parameters

`pAddition`

[in] Description of state object contents to add to existing state object. See [D3D12_STATE_OBJECT_DESC](#d3d12_state_object_desc). To help generate this see the `CD3D12_STATE_OBJECT_DESC` helper class in d3dx12.h.

`pStateObjectToGrowFrom`

[in] Existing state object, which can be in use (e.g. active raytracing) during this operation.

The existing state object must **not** be of type [Collection](#collection-state-object).

`riid`

[in] The IID of the state object interface ([`ID3D12StateObject`](#object-model)).

`ppNewStateObject`

[out] Returned state object.

#### Return values

`S_OK` for success. `E_INVALIDARG`, `E_OUTOFMEMORY` on failure. The debug layer provides detailed status information.

<a id="properties"></a>

## Properties and program identity

<a id="getshaderidentifier"></a>

### ID3D12StateObjectProperties::GetShaderIdentifier

#### Declaration

```cpp
void* GetShaderIdentifier(LPCWSTR pExportName);
```

#### Behavior

Retrieve the unique identifier for a shader that can be used in
[Shader records](raytracing-pipelines.md#shader-record). This is only valid for [Ray generation shaders](raytracing-pipelines.md#ray-generation-shaders),
[Hit groups](raytracing-pipelines.md#hit-groups), [Miss shaders](raytracing-pipelines.md#miss-shaders) and [Callable shaders](raytracing-pipelines.md#callable-shaders). The state object
can be a collection or raytracing pipeline state object, and the shader
must not have any unresolved references or missing associations
to required subobjects (in other words, be fully compilable by a driver).

Hit group component shaders are represented by the hit group identifier rather than separate shader record entry identifiers.

#### Parameters

`pExportName`

[in] Entrypoint in the state object for which to retrieve an identifier.

#### Return values

Returns a pointer to the shader identifier. If the shader isn't fully resolved in the state object, the return value is `nullptr`.

The pointer and data pointed to are valid as long as the state object it came from is valid. The size of the data returned is [D3D12_SHADER_IDENTIFIER_SIZE_IN_BYTES](raytracing-pipelines.md#constants). Applications should retain this result to avoid the cost of searching for it in the state object if it will need to be retrieved many times. The place the identifier actually gets used is in shader records within shader tables in GPU memory, which it is up to the app to populate.

```cpp
const UINT D3D12_SHADER_IDENTIFIER_SIZE_IN_BYTES = 32;
```

<a id="raytracing-stack-properties"></a>

### Raytracing stack properties

- [Pipeline stack](raytracing-pipelines.md#pipeline-stack)
- [GetShaderStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiesgetshaderstacksize)
- [GetPipelineStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiesgetpipelinestacksize)
- [SetPipelineStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize)

<a id="getprogramidentifier"></a>

### ID3D12StateObjectProperties1::GetProgramIdentifier

#### Declaration

```cpp
D3D12_PROGRAM_IDENTIFIER GetProgramIdentifier(LPCWSTR pProgramName);
```

#### Behavior

Identifies a [program](#program) for the purpose of setting it on a command list.  This allows for a given state object to contain multiple programs (including work graphs) - distinguished by their program name.  It also means that programs such as work graphs can be identified on the GPU, if need be, without trying to make, say, `ID3D12StateObject*` containers have meaning on a GPU.

#### Parameters

`pProgramName`

[in] Identifies a program in an executable state object.

#### Return values

The returned identifier is valid only as long as the underlying state object is alive.

If `pProgramName` does not identify a usable program, including a work graph with no nodes, the returned identifier is zeroed. A zeroed identifier must not be used with [SetProgram](#setprogram).

<a id="d3d12_program_identifier"></a>

### D3D12_PROGRAM_IDENTIFIER

```cpp
typedef struct D3D12_PROGRAM_IDENTIFIER
{
    UINT64 OpaqueData[4];
} D3D12_PROGRAM_IDENTIFIER;
```

<a id="global-root-signature-retrieval"></a>

## Retrieving global root signature associations

<a id="api-id3d12stateobjectproperties2-getglobalrootsignatureforprogram"></a>

### ID3D12StateObjectProperties2::GetGlobalRootSignatureForProgram

#### Declaration

```cpp
HRESULT GetGlobalRootSignatureForProgram(
    LPCWSTR pProgramName,
    REFIID riid,
    void** ppvRootSignature);
```

#### Behavior

Retrieves the global root signature resolved for the program in the queried state object.

#### Parameters

`pProgramName`

[in] Required.

`riid`

[in] Selects the root signature interface.

`ppvRootSignature`

[out] Required storage.

#### Return values

The method returns `E_INVALIDARG` for invalid input, including an invalid name. If no global root signature is associated, it sets `*ppvRootSignature` to null and returns `S_FALSE`. Otherwise, it queries the root signature for `riid` and returns the resulting `HRESULT`. The caller owns the returned interface reference.

<a id="api-id3d12stateobjectproperties2-getglobalrootsignatureforshader"></a>

### ID3D12StateObjectProperties2::GetGlobalRootSignatureForShader

#### Declaration

```cpp
HRESULT GetGlobalRootSignatureForShader(
    LPCWSTR pExportName,
    REFIID riid,
    void** ppvRootSignature);
```

#### Behavior

Retrieves the shader export's resolved global root signature association, including an export inherited through incremental addition. The name must resolve uniquely. Use a mangled name to disambiguate when needed.

#### Parameters

`pExportName`

[in] Required.

`riid`

[in] Selects the root signature interface.

`ppvRootSignature`

[out] Required storage.

#### Return values

The method returns `E_INVALIDARG` for invalid input, including an invalid name. If no global root signature is associated, it sets `*ppvRootSignature` to null and returns `S_FALSE`. Otherwise, it queries the root signature for `riid` and returns the resulting `HRESULT`. The caller owns the returned interface reference.

<a id="selection"></a>

## Program selection

<a id="setpipelinestate1"></a>

### ID3D12GraphicsCommandList4::SetPipelineState1

#### Declaration

```cpp
void SetPipelineState1(
    ID3D12StateObject* pStateObject);
```

#### Behavior

Set a state object on the command list. See [Pipeline selection](command-list-state.md#pipeline-selection).

This is an alternative to `SetPipelineState(ID3D12PipelineState*)`
which is only defined for graphics and compute shaders. `SetPipelineState1` is only for setting raytracing pipeline state.

#### Parameters

`pStateObject`

[in] State object. This can only be of [type](#d3d12_state_object_type): `D3D12_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE`.

#### Recording constraints

`SetPipelineState1` must not be recorded in an [open render pass](output-merger.md#render-pass-operation-surface).

An active predicate does not skip `SetPipelineState1`. See [predication operation matrix](counters-queries-and-predication.md#predication-operation-matrix). See [command list recording errors](execution.md#close).

<a id="setprogram"></a>

### ID3D12GraphicsCommandList10::SetProgram

#### Declaration

```cpp
void SetProgram(const D3D12_SET_PROGRAM_DESC* pDesc);
```

#### Behavior

Method for setting a [program](#program) on a command list.

At command list recording the runtime makes a
deep copy of the parameters (not including data in GPU memory pointed to
via GPU virtual addresses). So the application's CPU memory for the
parameters is no longer referenced when the call returns. When the
commands actually execute on the GPU timeline any GPU memory identified
by GPU virtual addresses gets accessed, giving freedom for the
application to change that memory independent of command list recording
time.

#### Parameters

`pDesc`

[in] See [D3D12_SET_PROGRAM_DESC](#d3d12_set_program_desc).

#### Recording constraints

Work graphs can only be set within command lists of type `DIRECT` or `COMPUTE`.  `BUNDLE` is not supported. See [backing memory synchronization](synchronization.md#work-graphs).

The application can select generic graphics and compute programs on `DIRECT`, `COMPUTE` and `BUNDLE` command lists. Subsequent commands must be valid for both the selected program and the command list type. See [Pipeline selection](command-list-state.md#pipeline-selection).

[Work graph backing memory initialization](#d3d12_set_work_graph_flags) is GPU work. The application must not request it [during a render pass](output-merger.md#pass-work-graphs) or [between a suspending pass and its resuming pass](output-merger.md#suspend-and-resume).

`SetProgram`, including optional backing memory initialization, is [unpredicated](counters-queries-and-predication.md#predication-operation-matrix). See [command list recording errors](execution.md#close).

<a id="d3d12_set_program_desc"></a>

### D3D12_SET_PROGRAM_DESC

```cpp
typedef struct D3D12_SET_PROGRAM_DESC
{
    D3D12_PROGRAM_TYPE Type;
    union
    {
        D3D12_SET_GENERIC_PIPELINE_DESC     GenericPipeline;
        D3D12_SET_WORK_GRAPH_DESC           WorkGraph;
    };
} D3D12_SET_PROGRAM_DESC;
```

Member                           | Definition
---------                           | ----------
`Type` | Selects which program type to set, and thus which entry in the union to use. See [D3D12_PROGRAM_TYPE](#d3d12_program_type).
`GenericPipeline` | See [D3D12_SET_GENERIC_PIPELINE_DESC](#d3d12_set_generic_pipeline_desc).
`WorkGraph` | See [D3D12_SET_WORK_GRAPH_DESC](#d3d12_set_work_graph_desc).

<a id="d3d12_program_type"></a>

### D3D12_PROGRAM_TYPE

```cpp
typedef enum D3D12_PROGRAM_TYPE
{
    D3D12_PROGRAM_TYPE_GENERIC_PIPELINE = 1,
    D3D12_PROGRAM_TYPE_WORK_GRAPH = 5,
} D3D12_PROGRAM_TYPE;
```

Referenced by [D3D12_SET_PROGRAM_DESC](#d3d12_set_program_desc).

<a id="d3d12_set_generic_pipeline_desc"></a>

### D3D12_SET_GENERIC_PIPELINE_DESC

```cpp
typedef struct D3D12_SET_GENERIC_PIPELINE_DESC
{
    D3D12_PROGRAM_IDENTIFIER ProgramIdentifier;
} D3D12_SET_GENERIC_PIPELINE_DESC;
```

Member                           | Definition
---------                           | ----------
`ProgramIdentifier` | Which generic program to set.  See [D3D12_PROGRAM_IDENTIFIER](#d3d12_program_identifier) and [GetProgramIdentifier](#getprogramidentifier).

<a id="d3d12_set_work_graph_desc"></a>

### D3D12_SET_WORK_GRAPH_DESC

```cpp
typedef struct D3D12_SET_WORK_GRAPH_DESC
{
    D3D12_PROGRAM_IDENTIFIER ProgramIdentifier;
    D3D12_SET_WORK_GRAPH_FLAGS Flags;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE BackingMemory;
    D3D12_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE NodeLocalRootArgumentsTable;
} D3D12_SET_WORK_GRAPH_DESC;
```

Member                           | Definition
---------                           | ----------
`ProgramIdentifier` | Which work graph to set.  See [D3D12_PROGRAM_IDENTIFIER](#d3d12_program_identifier) and [GetProgramIdentifier](#getprogramidentifier).
`Flags` | See [D3D12_SET_WORK_GRAPH_FLAGS](#d3d12_set_work_graph_flags).
`BackingMemory` | See [Backing memory](work-graphs.md#backing-memory) and [GetWorkGraphMemoryRequirements()](work-graphs.md#getworkgraphmemoryrequirements).  The memory must be accessible as a UAV (`D3D12_BARRIER_ACCESS_COMMON` or `D3D12_BARRIER_ACCESS_UNORDERED_ACCESS`, or with legacy resource state `D3D12_RESOURCE_STATE_COMMON` or `D3D12_RESOURCE_STATE_UNORDERED_ACCESS`).  The address must be `8` byte aligned.  Can be null if the driver reports zero as a valid size.
`NodeLocalRootArgumentsTable` | Local root argument table location.  See [GetNodeLocalRootArgumentsTableIndex](work-graphs.md#getnodelocalrootargumentstableindex) and the `[NodeLocalRootArgumentsTableIndex()]` [shader function attribute](work-graphs.md#shader-function-attributes). `NodeLocalRootArgumentsTable`, if non-null, the memory must be accessible as a shader resource (`D3D12_BARRIER_ACCESS_COMMON` or `D3D12_BARRIER_ACCESS_SHADER_RESOURCE`, or with legacy resource state `D3D12_RESOURCE_STATE_COMMON` or `D3D12_RESOURCE_STATE_NON_PIXEL_SHADER_RESOURCE`).  Nodes that use different local root signatures can't point to the same location in the table, otherwise behavior is undefined.  As such, stride can be `0` only if the work graph uses a single local root signature.  If the stride is nonzero, it must be at least as large as the largest local root signature argument footprint. So there is some unused memory between shader records when they are smaller than the stride.  The address and stride must both be aligned to the size of the largest member of any local root signature in the work graph, e.g. `8` bytes if there are any root descriptors.  Constants only impose 32bit alignment (even if they are vectors).

<a id="d3d12_set_work_graph_flags"></a>

### D3D12_SET_WORK_GRAPH_FLAGS

```cpp
typedef enum D3D12_SET_WORK_GRAPH_FLAGS
{
    D3D12_SET_WORK_GRAPH_FLAG_NONE       = 0x0,
    D3D12_SET_WORK_GRAPH_FLAG_INITIALIZE = 0x1,
} D3D12_SET_WORK_GRAPH_FLAGS;
```

Flag                           | Definition
---------                           | ----------
`D3D12_SET_WORK_GRAPH_FLAG_INITIALIZE` |Ask system to prepare [backing memory](work-graphs.md#backing-memory) for initial dispatch. When this flag is used, the app first needs to manually ensure any previous references to the backing memory are finished execution, via appropriate preceding Barrier() call if necessary, treating the backing memory initialization as if it is a compute shader doing UAV writes.<br><br>The first time a work graph is used with a particular backing memory allocation, the flag `D3D12_SET_WORK_GRAPH_FLAG_INITIALIZE` must be set so the system can prepare the opaque contents for use by graph execution.  This includes situations like reusing backing memory that is in an unknown state for whatever reason, such as if it was last used with a different work graph or for some other purpose.  This isn't needed if independent memory changes, like changes to the local root argument table or the contents of global root arguments.<br><br>If the app knows that the last time the backing memory was used was with the same work graph, it doesn't need to specify `D3D12_SET_WORK_GRAPH_FLAG_INITIALIZE` when setting the memory on the command list.  A command list barrier also isn't needed between subsequent graph invocations ([work from each can overlap](synchronization.md#work-graphs)), unless the application specifically wants one graph invocation to finish before the next.

<a id="driver-contracts"></a>

## Driver contracts

The runtime passes down any subobjects that have been defined directly in
DXIL libraries as plain subobjects in the DDI (the driver won't find the
subobjects in the DXIL library that it gets).

<a id="runtime-resolves-associations-for-driver"></a>

During state object creation, the runtime resolves defaults and overrides and passes the driver explicit lists of [associated subobjects](#export-summaries).

For both creation and incremental addition, the runtime counts only the input layout elements that match the generic program's vertex shader input signature. If none match, the runtime omits the input layout subobject and its association with the program. It likewise omits a stream output subobject with zero entries and its association. The subobject and association counts passed to the driver reflect these omissions.

<a id="d3d12ddi_state_subobject_0054"></a>

### D3D12DDI_STATE_SUBOBJECT_0054

```cpp
typedef struct D3D12DDI_STATE_SUBOBJECT_0054
{
    D3D12DDI_STATE_SUBOBJECT_TYPE Type;
    const void* pDesc;
} D3D12DDI_STATE_SUBOBJECT_0054;
```

Member                           | Definition
---------                           | ----------
`Type` | Type of subobject. See [D3D12DDI_STATE_SUBOBJECT_TYPE](#d3d12ddi_state_subobject_type).
`pDesc` | Points to the subobject description selected by `Type`. The application need not retain its creation data after `CreateStateObject` returns. See [driver access to subobject data](#driver-current-state-object-services).

<a id="published-ddi"></a>

### Published driver declarations

<a id="d3d12ddi_state_subobject_type"></a>

#### D3D12DDI_STATE_SUBOBJECT_TYPE

```cpp
typedef enum D3D12DDI_STATE_SUBOBJECT_TYPE
{
    D3D12DDI_STATE_SUBOBJECT_TYPE_STATE_OBJECT_CONFIG = 0, // D3D12DDI_STATE_OBJECT_CONFIG_0054
    D3D12DDI_STATE_SUBOBJECT_TYPE_GLOBAL_ROOT_SIGNATURE = 1, // D3D12DDI_GLOBAL_ROOT_SIGNATURE_0054
    D3D12DDI_STATE_SUBOBJECT_TYPE_LOCAL_ROOT_SIGNATURE = 2, // D3D12DDI_LOCAL_ROOT_SIGNATURE_0054
    D3D12DDI_STATE_SUBOBJECT_TYPE_NODE_MASK = 3, // D3D12DDI_NODE_MASK_0054
    // 4 unused
    D3D12DDI_STATE_SUBOBJECT_TYPE_DXIL_LIBRARY = 5, // D3D12DDI_DXIL_LIBRARY_DESC_0054
    D3D12DDI_STATE_SUBOBJECT_TYPE_EXISTING_COLLECTION = 6, // D3D12DDI_EXISTING_COLLECTION_DESC_0054
    // skip value from API not needed in DDI
    // skip value from API not needed in DDI
    D3D12DDI_STATE_SUBOBJECT_TYPE_RAYTRACING_SHADER_CONFIG = 9, // D3D12DDI_RAYTRACING_SHADER_CONFIG_0054
    D3D12DDI_STATE_SUBOBJECT_TYPE_RAYTRACING_PIPELINE_CONFIG = 10,  // D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0054 for old drivers,
                                                                    // D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0075 for new drivers
    D3D12DDI_STATE_SUBOBJECT_TYPE_HIT_GROUP = 11,  // D3D12DDI_HIT_GROUP_DESC_0054
    // skip RAYTRACING_PIPELINE_CONFIG1 from API not needed in DDI; see RAYTRACING_PIPELINE_CONFIG above for information about DDI struct revs
    D3D12DDI_STATE_SUBOBJECT_TYPE_WORK_GRAPH = 13, // D3D12DDI_WORK_GRAPH_DESC_0108
    D3D12DDI_STATE_SUBOBJECT_TYPE_STREAM_OUTPUT = 14, // D3D12DDI_STREAM_OUTPUT_DESC_0108
    D3D12DDI_STATE_SUBOBJECT_TYPE_BLEND = 15, // D3D12DDI_BLEND_DESC
    D3D12DDI_STATE_SUBOBJECT_TYPE_SAMPLE_MASK = 16, // D3D12DDI_SAMPLE_MASK_0084
    D3D12DDI_STATE_SUBOBJECT_TYPE_RASTERIZER = 17, // D3D12DDI_RASTERIZER_DESC_0102
    D3D12DDI_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL = 18, // D3D12DDI_DEPTH_STENCIL_DESC_0095
    D3D12DDI_STATE_SUBOBJECT_TYPE_INPUT_LAYOUT = 19, // D3D12DDIARG_CREATEELEMENTLAYOUT
    D3D12DDI_STATE_SUBOBJECT_TYPE_IB_STRIP_CUT_VALUE = 20, // D3D12DDI_INDEX_BUFFER_STRIP_CUT_VALUE
    D3D12DDI_STATE_SUBOBJECT_TYPE_PRIMITIVE_TOPOLOGY = 21, // D3D12DDI_PRIMITIVE_TOPOLOGY_TYPE
    D3D12DDI_STATE_SUBOBJECT_TYPE_RENDER_TARGET_FORMATS = 22, // D3D12DDI_RT_FORMAT_ARRAY
    D3D12DDI_STATE_SUBOBJECT_TYPE_DEPTH_STENCIL_FORMAT = 23, // D3D12DDI_DEPTH_STENCIL_FORMAT_0084
    D3D12DDI_STATE_SUBOBJECT_TYPE_SAMPLE_DESC = 24, // DXGI_SAMPLE_DESC
    //25 is unused
    D3D12DDI_STATE_SUBOBJECT_TYPE_FLAGS = 26, // D3D12DDI_PIPELINE_STATE_FLAGS
    // 27 is unused
    D3D12DDI_STATE_SUBOBJECT_TYPE_VIEW_INSTANCING = 28, // D3D12DDI_VIEW_INSTANCING_DESC
    D3D12DDI_STATE_SUBOBJECT_TYPE_GENERIC_PROGRAM = 29, // D3D12DDI_GENERIC_PROGRAM_DESC_0108
    D3D12DDI_STATE_SUBOBJECT_TYPE_GLOBAL_SERIALIZED_ROOT_SIGNATURE = 30, // Offline compiler only
    D3D12DDI_STATE_SUBOBJECT_TYPE_LOCAL_SERIALIZED_ROOT_SIGNATURE = 31, // Offline compiler only
    D3D12DDI_STATE_SUBOBJECT_TYPE_PARTIAL_GRAPHICS_PROGRAM = 37,
    D3D12DDI_STATE_SUBOBJECT_TYPE_OUTPUT_LINKAGE_SIGNATURE = 38,
    D3D12DDI_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE = 39,
    D3D12DDI_STATE_SUBOBJECT_TYPE_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS = 40,
    D3D12DDI_STATE_SUBOBJECT_TYPE_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS = 41,

    // DDI only objects
    D3D12DDI_STATE_SUBOBJECT_TYPE_SHADER_EXPORT_SUMMARY = 0x100000, // D3D12DDI_FUNCTION_SUMMARY_0054
} D3D12DDI_STATE_SUBOBJECT_TYPE;
```

<a id="d3d12ddi_work_graph_desc_0108"></a>
<a id="d3d12ddi_work_graph_flags_0108"></a>

For `D3D12DDI_STATE_SUBOBJECT_TYPE_WORK_GRAPH`, the runtime supplies the [resolved graph](work-graphs.md#d3d12ddi_work_graph_desc_0108). Its [flags](work-graphs.md#d3d12ddi_work_graph_flags_0108) distinguish additions to an existing graph.

<a id="d3d12ddi_node_list_entry_0108"></a>
<a id="d3d12ddi_node_0108"></a>
<a id="d3d12ddi_node_type_0108"></a>
<a id="d3d12ddi_shader_node_0108"></a>

<a id="launch-properties"></a>
<a id="resolved-launch-properties"></a>
<a id="d3d12ddi_node_properties_type_0108"></a>
<a id="d3d12ddi_broadcasting_launch_node_properties_0108"></a>
<a id="d3d12ddi_coalescing_launch_node_properties_0108"></a>
<a id="d3d12ddi_thread_launch_node_properties_0108"></a>

<a id="d3d12ddi_node_output_0108"></a>
<a id="d3d12ddi_node_id_0108"></a>
<a id="d3d12ddi_node_io_kind_0108"></a>
<a id="d3d12ddi_node_io_flags_0108"></a>
<a id="d3d12ddi_record_dispatch_grid_0108"></a>

The driver receives separate [lists](work-graphs.md#d3d12ddi_node_list_entry_0108) for the nodes and entrypoints. Each shader node carries its [resolved launch properties](work-graphs.md#launch-properties).

<a id="d3d12ddi_state_object_flags"></a>

#### D3D12DDI_STATE_OBJECT_FLAGS

```cpp
typedef enum D3D12DDI_STATE_OBJECT_FLAGS
{
    D3D12DDI_STATE_OBJECT_FLAG_NONE = 0x0,
    D3D12DDI_STATE_OBJECT_FLAG_ALLOW_LOCAL_DEPENDENCIES_ON_EXTERNAL_DEFINITIONS = 0x1,
    D3D12DDI_STATE_OBJECT_FLAG_ALLOW_EXTERNAL_DEPENDENCIES_ON_LOCAL_DEFINITIONS = 0x2,
    D3D12DDI_STATE_OBJECT_FLAG_ALLOW_STATE_OBJECT_ADDITIONS = 0x4,
    D3D12DDI_STATE_OBJECT_FLAG_FULL_SPECIALIZATION = 0x8,
    D3D12DDI_STATE_OBJECT_FLAG_DEBUG_BREAK_ALWAYS_BREAK = 0x80,
    D3D12DDI_STATE_OBJECT_FLAG_DEBUG_BREAK_FORCE_NOP = 0x100,
    D3D12DDI_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK = 0x200,
    D3D12DDI_STATE_OBJECT_FLAG_PREFER_MINIMAL_LINK_BACKGROUND_SPECIALIZE = 0x400,
    D3D12DDI_STATE_OBJECT_FLAG_RAYQUERY_ALLOW_OPACITY_MICROMAPS_ON_PRE_SM69_SHADERS_0127  = 0x800,
} D3D12DDI_STATE_OBJECT_FLAGS;
```

<a id="d3d12ddi_state_object_config_0054"></a>

#### D3D12DDI_STATE_OBJECT_CONFIG_0054

The [state object flags](#d3d12_state_object_flags) apply to `D3D12DDI_STATE_OBJECT_CONFIG_0054`. The runtime omits the pre-6.9 RayQuery opacity micromap flag for drivers that predate support for that opt-in.

```cpp
typedef struct D3D12DDI_STATE_OBJECT_CONFIG_0054
{
    D3D12DDI_STATE_OBJECT_FLAGS Flags;
} D3D12DDI_STATE_OBJECT_CONFIG_0054;
```

<a id="d3d12ddi_export_flags"></a>

#### D3D12DDI_EXPORT_FLAGS

```cpp
typedef enum D3D12DDI_EXPORT_FLAGS
{
    D3D12DDI_EXPORT_FLAG_NONE = 0x0,
} D3D12DDI_EXPORT_FLAGS;
```

<a id="d3d12ddi_global_root_signature_0054"></a>

#### D3D12DDI_GLOBAL_ROOT_SIGNATURE_0054

```cpp
typedef struct D3D12DDI_GLOBAL_ROOT_SIGNATURE_0054
{
    D3D12DDI_HROOTSIGNATURE hGlobalRootSignature;
} D3D12DDI_GLOBAL_ROOT_SIGNATURE_0054;
```

<a id="d3d12ddi_local_root_signature_0054"></a>

#### D3D12DDI_LOCAL_ROOT_SIGNATURE_0054

```cpp
typedef struct D3D12DDI_LOCAL_ROOT_SIGNATURE_0054
{
    D3D12DDI_HROOTSIGNATURE hLocalRootSignature;
} D3D12DDI_LOCAL_ROOT_SIGNATURE_0054;
```

<a id="d3d12ddi_node_mask_0054"></a>

#### D3D12DDI_NODE_MASK_0054

```cpp
typedef struct D3D12DDI_NODE_MASK_0054
{
    UINT NodeMask;
} D3D12DDI_NODE_MASK_0054;
```

<a id="d3d12ddi_export_desc_0054"></a>

#### D3D12DDI_EXPORT_DESC_0054

```cpp
typedef struct D3D12DDI_EXPORT_DESC_0054
{
    LPCWSTR Name;
    LPCWSTR ExportToRename;
    D3D12DDI_EXPORT_FLAGS Flags;
} D3D12DDI_EXPORT_DESC_0054;
```

In the DDI version of this struct, drivers are always given a non-null `Name`. In particular when it is non-lib shader bytecode, which by definition only has one entrypoint in it, the driver must always use the `Name` specified at the DDI to refer to the entrypoint, regardless of what the name in the bytecode is, and `ExportToRename` can be ignored.

<a id="d3d12ddi_dxil_library_desc_0054"></a>

#### D3D12DDI_DXIL_LIBRARY_DESC_0054

```cpp
typedef struct D3D12DDI_DXIL_LIBRARY_DESC_0054
{
    CONST UINT*  pDXILLibrary;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    D3D12DDI_EXPORT_DESC_0054* pExports;
} D3D12DDI_DXIL_LIBRARY_DESC_0054;
```

<a id="d3d12ddi_existing_collection_desc_0054"></a>

#### D3D12DDI_EXISTING_COLLECTION_DESC_0054

```cpp
typedef struct D3D12DDI_EXISTING_COLLECTION_DESC_0054
{
    D3D12DDI_HSTATEOBJECT_0054 hExistingCollection;
    UINT NumExports; // Optional, if 0 all exports in the library/collection will be surfaced
    D3D12DDI_EXPORT_DESC_0054* pExports;
} D3D12DDI_EXISTING_COLLECTION_DESC_0054;
```

<a id="d3d12ddi_hit_group_type"></a>

#### D3D12DDI_HIT_GROUP_TYPE

```cpp
typedef enum D3D12DDI_HIT_GROUP_TYPE
{
    D3D12DDI_HIT_GROUP_TYPE_TRIANGLES = 0x0,
    D3D12DDI_HIT_GROUP_TYPE_PROCEDURAL_PRIMITIVE = 0x1,
} D3D12DDI_HIT_GROUP_TYPE;
```

<a id="d3d12ddi_hit_group_desc_0054"></a>

#### D3D12DDI_HIT_GROUP_DESC_0054

```cpp
typedef struct D3D12DDI_HIT_GROUP_DESC_0054
{
    LPCWSTR HitGroupExport;
    D3D12DDI_HIT_GROUP_TYPE Type;
    LPCWSTR AnyHitShaderImport;
    LPCWSTR ClosestHitShaderImport;
    LPCWSTR IntersectionShaderImport;
    D3D12DDI_EXPORT_SUMMARY_FLAGS SummaryFlags;
} D3D12DDI_HIT_GROUP_DESC_0054;
```

<a id="d3d12ddi_raytracing_shader_config_0054"></a>

#### D3D12DDI_RAYTRACING_SHADER_CONFIG_0054

```cpp
typedef struct D3D12DDI_RAYTRACING_SHADER_CONFIG_0054
{
    UINT    MaxPayloadSizeInBytes;
    UINT    MaxAttributeSizeInBytes;
} D3D12DDI_RAYTRACING_SHADER_CONFIG_0054;
```

<a id="d3d12ddi_raytracing_pipeline_config_0054"></a>

#### D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0054

```cpp
typedef struct D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0054
{
    UINT    MaxTraceRecursionDepth;
} D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0054;
```

<a id="d3d12ddi_raytracing_pipeline_flags"></a>

#### D3D12DDI_RAYTRACING_PIPELINE_FLAGS

```cpp
typedef enum D3D12DDI_RAYTRACING_PIPELINE_FLAGS
{
    D3D12DDI_RAYTRACING_PIPELINE_FLAG_NONE                          = 0x0,
    D3D12DDI_RAYTRACING_PIPELINE_FLAG_SKIP_TRIANGLES                = 0x100,
    D3D12DDI_RAYTRACING_PIPELINE_FLAG_SKIP_PROCEDURAL_PRIMITIVES    = 0x200,
    D3D12DDI_RAYTRACING_PIPELINE_FLAG_ALLOW_OPACITY_MICROMAPS_0110  = 0x400,
} D3D12DDI_RAYTRACING_PIPELINE_FLAGS;
```

<a id="d3d12ddi_raytracing_pipeline_config_0075"></a>

#### D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0075

```cpp
typedef struct D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0075
{
    UINT                                MaxTraceRecursionDepth;
    D3D12DDI_RAYTRACING_PIPELINE_FLAGS  Flags;
} D3D12DDI_RAYTRACING_PIPELINE_CONFIG_0075;
```

<a id="d3d12ddi_generic_program_desc_0108"></a>

#### D3D12DDI_GENERIC_PROGRAM_DESC_0108

```cpp
typedef struct D3D12DDI_GENERIC_PROGRAM_DESC_0108
{
    LPCWSTR ProgramName;
    UINT NumExports;
    LPCWSTR* pExports;
    UINT    NumSubobjects;
    const D3D12DDI_STATE_SUBOBJECT_0054* const* pSubobjects;
} D3D12DDI_GENERIC_PROGRAM_DESC_0108;
```

<a id="ddi-partial-programs"></a>

### Partial graphics programs in the driver

Starting with core DDI `0122`, the runtime queries `D3D12DDICAPS_TYPE_PARTIAL_GRAPHICS_PROGRAMS` for the [partial graphics program tier](#d3d12_feature_data_partial_graphics_programs). If the query fails, the runtime reports no support.

```cpp
typedef enum D3D12DDI_PARTIAL_GRAPHICS_PROGRAMS_TIER
{
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAMS_TIER_NOT_SUPPORTED = 0,
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAMS_TIER_1_0 = 10,
} D3D12DDI_PARTIAL_GRAPHICS_PROGRAMS_TIER;

typedef struct D3D12DDI_OPTIONS_DATA_PARTIAL_GRAPHICS_PROGRAMS
{
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAMS_TIER PartialGraphicsProgramsTier;
} D3D12DDI_OPTIONS_DATA_PARTIAL_GRAPHICS_PROGRAMS;
```

#### Partial program description

The driver receives the [partial graphics program](#d3d12_partial_graphics_program_desc) with the shader export names in `pExports` and the resolved driver subobjects in `pSubobjects`. `ProgramType` selects the pre-rasterization or pixel shader portion.

```cpp
typedef enum D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE
{
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE_NONE,
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE_PRERASTERIZATION_SHADER,
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE_PIXEL_SHADER,
} D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE;

typedef struct D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_DESC_0121
{
    LPCWSTR ProgramName;
    UINT NumExports;
    LPCWSTR* pExports;
    UINT NumSubobjects;
    const D3D12DDI_STATE_SUBOBJECT_0054* const* pSubobjects;
    D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_TYPE ProgramType;
} D3D12DDI_PARTIAL_GRAPHICS_PROGRAM_DESC_0121;
```

#### Linkage signatures

For the [pre-rasterization partial program](#pre-rasterization-shaders-partial-program), the runtime orders the output linkage elements by the last pre-rasterization shader’s output signature. Each element identifies a semantic and the range of components consumed by the pixel shader.

```cpp
typedef struct D3D12DDI_OUTPUT_LINKAGE_ELEMENT_DESC_0121
{
    LPCSTR SemanticName;
    UINT SemanticIndex;
    BYTE StartComponent;
    BYTE ComponentCount;
} D3D12DDI_OUTPUT_LINKAGE_ELEMENT_DESC_0121;

typedef struct D3D12DDI_OUTPUT_LINKAGE_SIGNATURE_DESC_0121
{
    const D3D12DDI_OUTPUT_LINKAGE_ELEMENT_DESC_0121* pOutputLinkageElementDescs;
    UINT NumElements;
} D3D12DDI_OUTPUT_LINKAGE_SIGNATURE_DESC_0121;
```

For the [pixel shader partial program](#pixel-shader-partial-program), the runtime translates each semantic name and index to a register in the pixel shader input signature. `RegisterMask` selects `ComponentCount` consecutive components starting at `StartComponent` relative to the first component of that signature element.

```cpp
typedef struct D3D12DDI_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC_0121
{
    UINT RegisterIndex;
    BYTE RegisterMask;
} D3D12DDI_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC_0121;

typedef struct D3D12DDI_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC_0121
{
    const D3D12DDI_PRERASTERIZATION_OUTPUT_LINKAGE_ELEMENT_DESC_0121* pOutputLinkageElementDescs;
    UINT NumElements;
} D3D12DDI_PRERASTERIZATION_OUTPUT_LINKAGE_SIGNATURE_DESC_0121;
```

#### State fixed at compilation and supplied at link time

See [pre-rasterization shader fields](#d3d12_prerasterization_shaders_partial_program_fields_desc) and [pixel shader fields](#d3d12_pixel_shader_partial_program_fields_desc).

```cpp
typedef struct D3D12DDI_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_0121
{
    BOOL ExcludePS;
    BOOL LateLinkInputLayoutSubobject;
} D3D12DDI_PRERASTERIZATION_SHADERS_PARTIAL_PROGRAM_FIELDS_0121;

typedef struct D3D12DDI_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_0121
{
    D3D12DDI_LINE_RASTERIZATION_MODE LineRasterizationMode;
    UINT ForcedSampleCount;
    BOOL AlphaToCoverageEnable;
    BOOL DualSourceBlendEnable;
    BOOL LateLinkRasterizerSubobject;
    BOOL LateLinkBlendSubobject;
    BOOL LateLinkSampleMaskSubobject;
    BOOL LateLinkSampleDescSubobject;
    BOOL LateLinkDepthStencilFormatSubobject;
    BOOL LateLinkRenderTargetFormatSubobject;
    BOOL LateLinkDepthStencilSubobject;
} D3D12DDI_PIXEL_SHADER_PARTIAL_PROGRAM_FIELDS_0121;
```

<a id="export-summaries"></a>

### Resolved export summaries and link validation

<a id="d3d12ddi_state_subobject_type_shader_export_summary"></a>

#### D3D12DDI_STATE_SUBOBJECT_TYPE_SHADER_EXPORT_SUMMARY

D3D12DDI_STATE_SUBOBJECT_TYPE_SHADER_EXPORT_SUMMARY is a DDI
subobject generated by the runtime during its state object validation
and creation process. This provides any information the runtime
determined, such as which subobjects have been associated with any given
export, including resolving any defaults.

See [Subobject association behavior](#subobject-association-behavior). At
the DDI, the driver simply sees the results of the association rules.

<a id="d3d12ddi_function_summary_0054"></a>

#### D3D12DDI_FUNCTION_SUMMARY_0054

```cpp
typedef struct D3D12DDI_FUNCTION_SUMMARY_0054
{
    UINT NumExportedFunctions;
    const D3D12DDI_FUNCTION_SUMMARY_NODE_0054* pSummaries;
    D3D12DDI_EXPORT_SUMMARY_FLAGS OverallFlags;
} D3D12DDI_FUNCTION_SUMMARY_0054;
```

Member                           | Definition
---------                           | ----------
`NumExportedFunctions` | Number of entries in `pSummaries`.
`pSummaries` | [in] Array of [D3D12DDI_FUNCTION_SUMMARY_NODE_0054](#d3d12ddi_function_summary_node_0054). The runtime supplies a summary for each shader export.
`OverallFlags` | Properties of the state object overall. See [D3D12DDI_EXPORT_SUMMARY_FLAGS](#d3d12ddi_export_summary_flags). This is the aggregate of the flags for each individual export.  See Flags in [D3D12DDI_FUNCTION_SUMMARY_NODE_0054](#d3d12ddi_function_summary_node_0054).

<a id="d3d12ddi_function_summary_node_0054"></a>

#### D3D12DDI_FUNCTION_SUMMARY_NODE_0054

```cpp
typedef struct D3D12DDI_FUNCTION_SUMMARY_NODE_0054
{
    LPCWSTR ExportNameUnmangled;
    LPCWSTR ExportNameMangled;
    UINT NumAssociatedSubobjects;
    const D3D12DDI_STATE_SUBOBJECT_0054*const* ppAssociatedSubobjects;
    D3D12DDI_EXPORT_SUMMARY_FLAGS Flags;
} D3D12DDI_FUNCTION_SUMMARY_NODE_0054;
```

Each summary identifies the associated subobjects and the status of an export. A collection may still have unresolved bindings.

Member                           | Definition
---------                           | ----------
`ExportNameUnmangled` | Unmangled name of the export.
`ExportNameMangled` | Mangled name of the export.
`NumAssociatedSubobjects` | Number of subobjects associated with the export. Size of `ppAssociatedSubobjects` array.
`ppAssociatedSubobjects` | [in] Array of pointers to subobjects, [D3D12DDI_STATE_SUBOBJECT_0054](#d3d12ddi_state_subobject_0054), that are associated with the current export.
`Flags` | Status of the current export. See [D3D12DDI_EXPORT_SUMMARY_FLAGS](#d3d12ddi_export_summary_flags).

<a id="d3d12ddi_export_summary_flags"></a>

#### D3D12DDI_EXPORT_SUMMARY_FLAGS

```cpp
typedef enum D3D12DDI_EXPORT_SUMMARY_FLAGS
{
    D3D12DDI_EXPORT_SUMMARY_FLAG_NONE = 0,
    D3D12DDI_EXPORT_SUMMARY_FLAG_UNRESOLVED_RESOURCE_BINDINGS = 0x1,
    D3D12DDI_EXPORT_SUMMARY_FLAG_UNRESOLVED_FUNCTIONS = 0x2,
    D3D12DDI_EXPORT_SUMMARY_FLAG_UNRESOLVED_ASSOCIATIONS = 0x4,
} D3D12DDI_EXPORT_SUMMARY_FLAGS;
```

Flags indicating properties the runtime has determined about a given
shader export (including the graph of functions it may call). Unresolved
resource bindings or unresolved functions can only appear for collection
state objects, since for executable state objects (e.g. RTPSOs), the
runtime ensures all dependencies are resolved.

Regardless of flags settings, it remains possible for the driver to find
code incompatibility while linking code across DXIL libraries that the
runtime missed, since the runtime isn't doing full linking. This is
likely to be rare. For instance, a shader in one DXIL library might call
a function where a parameter is a user defined type that has been
defined locally. The function being called may appear in a different
DXIL library with the same function signature but having the user
defined type defined differently there. Without doing full linking, the
runtime will miss this, in which case the driver would have to fail
state object creation.

<a id="driver-lifetime"></a>

### Driver lifetime

#### Collection lifetimes

Consider a state object (call it `S`) that references another state object such as an existing [collection](#collection-state-object) (call it `E`).

In the runtime, `S` holds a reference on `E` so that even if the app destroys `E`, the driver won't see `E` destroyed until `S` gets destroyed.  This also means the DDI structures describing `E` when it was originally created stay alive as long as `E` is kept alive.  So in the driver both `E` and `S` can freely keep references into the data structures describing the contents of `E` without having to copy them.

#### AddToStateObject parent lifetimes

Consider a state object (call it `C`) that is a child of a parent state object (call it `P`), as a result of incremental addition via [AddToStateObject()](#addtostateobject).

In the runtime, `C` holds a reference on `P`'s creation description DDI structures only.  So in the driver both `C` and `P` can freely keep references to the data structures describing the contents of `P` without having to copy them.

However, in the runtime `C` does not hold a reference on the DDI object/handle for `P`.  So if the app destroys `P`, the driver is told to destroy `P`, even if `C` is still alive.  This means if the driver needs to keep any driver internal data related to `P` alive because `C` depends on it, it needs to do the appropriate reference tracking manually.  By letting the driver see the destroy of `P` even while its descendant `C` is alive, the driver has a chance to destroy any dependency-free data it might have related to `P`.

<a id="state-object-caching"></a>

### Caching

Drivers are responsible for implementing caching of state objects using
existing services in D3D12 to improve performance when state objects (or
components in them) are reused across runs of an application.

<a id="ddi-tables"></a>

<a id="callback-table-membership"></a>

### Device DDI table membership


`D3D12DDI_DEVICE_FUNCS_CORE_0121` contains the following entries:

| Member | Signature | Contract |
| --- | --- | --- |
| `pfnCalcPrivateStateObjectSize` | `PFND3D12DDI_CALC_PRIVATE_STATE_OBJECT_SIZE_0054` | [Private storage](#driver-current-state-object-services) |
| `pfnCreateStateObject` | `PFND3D12DDI_CREATE_STATE_OBJECT_0054` | [CreateStateObject](#createstateobject) |
| `pfnDestroyStateObject` | `PFND3D12DDI_DESTROY_STATE_OBJECT_0054` | [Destruction](#driver-current-state-object-services) |
| `pfnGetShaderIdentifier` | `PFND3D12DDI_GET_SHADER_IDENTIFIER_0054` | [GetShaderIdentifier](#getshaderidentifier) |
| `pfnGetShaderStackSize` | `PFND3D12DDI_GET_SHADER_STACK_SIZE_0054` | [GetShaderStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiesgetshaderstacksize) |
| `pfnGetPipelineStackSize` | `PFND3D12DDI_GET_PIPELINE_STACK_SIZE_0054` | [GetPipelineStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiesgetpipelinestacksize) |
| `pfnSetPipelineStackSize` | `PFND3D12DDI_SET_PIPELINE_STACK_SIZE_0054` | [SetPipelineStackSize](raytracing-pipelines.md#id3d12stateobjectpropertiessetpipelinestacksize) |
| `pfnCalcPrivateAddToStateObjectSize` | `PFND3D12DDI_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE_0072` | [Private storage](#driver-current-state-object-services) |
| `pfnAddToStateObject` | `PFND3D12DDI_ADD_TO_STATE_OBJECT_0072` | [AddToStateObject](#addtostateobject) |
| `pfnGetProgramIdentifier` | `PFND3D12DDI_GET_PROGRAM_IDENTIFIER_0108` | [GetProgramIdentifier](#getprogramidentifier) |
| `pfnGetWorkGraphMemoryRequirements` | `PFND3D12DDI_GET_WORK_GRAPH_MEMORY_REQUIREMENTS_0108` | [GetWorkGraphMemoryRequirements](work-graphs.md#getworkgraphmemoryrequirements) |


<a id="driver-current-state-object-services"></a>

### State object creation, incremental addition, and destruction

For creation and incremental addition, the driver’s private size query returns the number of bytes the driver needs for the new state object. The driver creates the state object in runtime-provided storage. If creation or addition fails, the driver must release any state it acquired. After a successful call, the runtime calls the destruction DDI even if subsequent runtime initialization fails. The driver releases its own state and leaves the private storage for the runtime to free.

The driver can reference the outer creation or addition argument only for the duration of the call. The runtime retains the [resolved subobject graph](#driver-contracts) for the state object's lifetime. Starting with DDI version 0119, [shader bytecode is an exception](pipeline-state.md#shader-bytecode-lifetime).

<a id="d3d12ddi_state_object_type"></a>

#### D3D12DDI_STATE_OBJECT_TYPE

```cpp
typedef enum D3D12DDI_STATE_OBJECT_TYPE
{
    D3D12DDI_STATE_OBJECT_TYPE_COLLECTION = 0,
    D3D12DDI_STATE_OBJECT_TYPE_RAYTRACING_PIPELINE = 3,
    D3D12DDI_STATE_OBJECT_TYPE_EXECUTABLE = 4
} D3D12DDI_STATE_OBJECT_TYPE;
```

<a id="d3d12ddiarg_create_state_object_0054"></a>

#### D3D12DDIARG_CREATE_STATE_OBJECT_0054

```cpp
typedef struct D3D12DDIARG_CREATE_STATE_OBJECT_0054
{
    D3D12DDI_STATE_OBJECT_TYPE Type;
    UINT NumSubobjects;
    const D3D12DDI_STATE_SUBOBJECT_0054* pSubobjects;
} D3D12DDIARG_CREATE_STATE_OBJECT_0054;
```

<a id="pfnd3d12ddi_calc_private_state_object_size_0054"></a>

#### PFND3D12DDI_CALC_PRIVATE_STATE_OBJECT_SIZE_0054

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_STATE_OBJECT_SIZE_0054 )( D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_CREATE_STATE_OBJECT_0054* pArgs );
```

<a id="pfnd3d12ddi_create_state_object_0054"></a>

#### PFND3D12DDI_CREATE_STATE_OBJECT_0054

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_CREATE_STATE_OBJECT_0054 ) ( D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_CREATE_STATE_OBJECT_0054* pArgs, D3D12DDI_HSTATEOBJECT_0054 hStateObject, D3D12DDI_HRTSTATEOBJECT_0054 hRTStateObject );
```

<a id="d3d12ddiarg_add_to_state_object_0072"></a>

#### D3D12DDIARG_ADD_TO_STATE_OBJECT_0072

```cpp
typedef struct D3D12DDIARG_ADD_TO_STATE_OBJECT_0072
{
    D3D12DDI_STATE_OBJECT_TYPE Type;
    UINT NumSubobjects;
    const D3D12DDI_STATE_SUBOBJECT_0054* pSubobjects;
    D3D12DDI_HSTATEOBJECT_0054 StateObjectToGrowFrom;
} D3D12DDIARG_ADD_TO_STATE_OBJECT_0072;
```

<a id="pfnd3d12ddi_calc_private_add_to_state_object_size_0072"></a>

#### PFND3D12DDI_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE_0072

```cpp
typedef SIZE_T ( APIENTRY* PFND3D12DDI_CALC_PRIVATE_ADD_TO_STATE_OBJECT_SIZE_0072 )( D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_ADD_TO_STATE_OBJECT_0072* pArgs );
```

<a id="pfnd3d12ddi_add_to_state_object_0072"></a>

#### PFND3D12DDI_ADD_TO_STATE_OBJECT_0072

```cpp
typedef HRESULT ( APIENTRY* PFND3D12DDI_ADD_TO_STATE_OBJECT_0072 ) ( D3D12DDI_HDEVICE hDevice, CONST D3D12DDIARG_ADD_TO_STATE_OBJECT_0072* pArgs, D3D12DDI_HSTATEOBJECT_0054 hStateObject, D3D12DDI_HRTSTATEOBJECT_0054 hRTStateObject );
```

<a id="pfnd3d12ddi_destroy_state_object_0054"></a>

#### PFND3D12DDI_DESTROY_STATE_OBJECT_0054

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_DESTROY_STATE_OBJECT_0054 ) ( D3D12DDI_HDEVICE hDevice, D3D12DDI_HSTATEOBJECT_0054 hStateObject );
```

### State object properties

<a id="pfnd3d12ddi_get_shader_identifier_0054"></a>

#### PFND3D12DDI_GET_SHADER_IDENTIFIER_0054

```cpp
typedef void* ( APIENTRY* PFND3D12DDI_GET_SHADER_IDENTIFIER_0054 )(
    D3D12DDI_HSTATEOBJECT_0054 hStateObject,
    LPCWSTR pExportName);
```

<a id="pfnd3d12ddi_get_shader_stack_size_0054"></a>

#### PFND3D12DDI_GET_SHADER_STACK_SIZE_0054

```cpp
typedef UINT ( APIENTRY* PFND3D12DDI_GET_SHADER_STACK_SIZE_0054 )(
    D3D12DDI_HSTATEOBJECT_0054 hStateObject,
    LPCWSTR pExportName);
```

Stack size DDIs use `UINT`, while the API uses `UINT64`. The invalid shader stack result `0xffffffff` is widened while preserving the sentinel. Before calling the stack setter, the runtime rejects values at or above `0xffffffff`.

<a id="pfnd3d12ddi_get_pipeline_stack_size_0054"></a>

#### PFND3D12DDI_GET_PIPELINE_STACK_SIZE_0054

```cpp
typedef UINT ( APIENTRY* PFND3D12DDI_GET_PIPELINE_STACK_SIZE_0054 )(
    D3D12DDI_HSTATEOBJECT_0054 hStateObject);
```

<a id="pfnd3d12ddi_set_pipeline_stack_size_0054"></a>

#### PFND3D12DDI_SET_PIPELINE_STACK_SIZE_0054

```cpp
typedef void ( APIENTRY* PFND3D12DDI_SET_PIPELINE_STACK_SIZE_0054 )(
    D3D12DDI_HSTATEOBJECT_0054 hStateObject,
    UINT StackSize);
```

<a id="d3d12ddi_program_identifier_0108"></a>

#### D3D12DDI_PROGRAM_IDENTIFIER_0108

```cpp
typedef struct D3D12DDI_PROGRAM_IDENTIFIER_0108
{
    UINT64 OpaqueData[4];
} D3D12DDI_PROGRAM_IDENTIFIER_0108;
```

Member                              | Definition
---------                           | ----------
`OpaqueData`                        | Device specific program identifier, global in process.

Referenced in methods such as [PFND3D12DDI_GET_PROGRAM_IDENTIFIER_0108](#pfnd3d12ddi_get_program_identifier_0108) and [PFND3D12DDI_SET_PROGRAM_0114](#pfnd3d12ddi_set_program_0114).

At API see [D3D12_PROGRAM_IDENTIFIER](#d3d12_program_identifier).

<a id="pfnd3d12ddi_get_program_identifier_0108"></a>

#### PFND3D12DDI_GET_PROGRAM_IDENTIFIER_0108

```cpp
typedef D3D12DDI_PROGRAM_IDENTIFIER_0108 ( APIENTRY* PFND3D12DDI_GET_PROGRAM_IDENTIFIER_0108 )( D3D12DDI_HSTATEOBJECT_0054 hStateObject, LPCWSTR pProgramName );
```

<a id="d3d12ddi_work_graph_memory_requirements_0108"></a>

#### D3D12DDI_WORK_GRAPH_MEMORY_REQUIREMENTS_0108

```cpp
typedef struct D3D12DDI_WORK_GRAPH_MEMORY_REQUIREMENTS_0108
{
    UINT64 MinSizeInBytes;
    UINT64 MaxSizeInBytes;
    UINT SizeGranularityInBytes;
} D3D12DDI_WORK_GRAPH_MEMORY_REQUIREMENTS_0108;
```

Referenced by [PFND3D12DDI_GET_WORK_GRAPH_MEMORY_REQUIREMENTS_0108](#pfnd3d12ddi_get_work_graph_memory_requirements_0108).

At API see [D3D12_WORK_GRAPH_MEMORY_REQUIREMENTS](work-graphs.md#d3d12_work_graph_memory_requirements).

<a id="pfnd3d12ddi_get_work_graph_memory_requirements_0108"></a>

#### PFND3D12DDI_GET_WORK_GRAPH_MEMORY_REQUIREMENTS_0108

```cpp
typedef void ( APIENTRY* PFND3D12DDI_GET_WORK_GRAPH_MEMORY_REQUIREMENTS_0108 )( D3D12DDI_HSTATEOBJECT_0054 hStateObject, LPCWSTR pProgramName,
                                                                             D3D12DDI_WORK_GRAPH_MEMORY_REQUIREMENTS_0108* pRequirements );
```

The runtime resolves the API work graph index and passes the program name to [PFND3D12DDI_GET_WORK_GRAPH_MEMORY_REQUIREMENTS_0108](#pfnd3d12ddi_get_work_graph_memory_requirements_0108).

##### Parameters

[`pRequirements`](#d3d12ddi_work_graph_memory_requirements_0108)

[out] Receives the work graph's backing memory requirements.

<a id="driver-program-selection"></a>

### Raytracing and program selection

The following `D3D12DDI_COMMAND_LIST_FUNCS_3D_0124` entries participate in [runtime bypass](execution.md#work-command-handles).


| Member | Signature | API contract |
| --- | --- | --- |
| `pfnSetPipelineState1` | `PFND3D12DDI_SET_PIPELINE_STATE1_0114` | [SetPipelineState1](#setpipelinestate1) |
| `pfnSetProgram` | `PFND3D12DDI_SET_PROGRAM_0114` | [SetProgram](#setprogram) |


```cpp
D3D10DDI_H( D3D12DDI_API_HSTATEOBJECT )

inline D3D12DDI_HSTATEOBJECT_0054 GetDriverStateObjectHandle(D3D12DDI_API_HSTATEOBJECT ApiHandle)
{
    D3D12DDI_RUNTIME_BYPASS_HEADER* pBypassHeader = (D3D12DDI_RUNTIME_BYPASS_HEADER*)ApiHandle.pDrvPrivate;
    D3D12DDI_HSTATEOBJECT_0054 hStateObject;

    hStateObject.pDrvPrivate = pBypassHeader->pDriverObject;
    return hStateObject;
}
```

<a id="pfnd3d12ddi_set_pipeline_state1_0114"></a>

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_PIPELINE_STATE1_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, D3D12DDI_API_HSTATEOBJECT hApiStateObject );
```

`GetDriverStateObjectHandle` converts the API state object header to the ordinary driver object. The helper requires a non-null handle.

<a id="pfnd3d12ddi_set_program_0114"></a>

#### PFND3D12DDI_SET_PROGRAM_0114

```cpp
typedef VOID ( APIENTRY* PFND3D12DDI_SET_PROGRAM_0114 )(D3D12DDI_API_HCOMMANDLIST hApiCommandList, _In_ const D3D12DDI_SET_PROGRAM_DESC_0108* pDesc );
```

The program identifier is passed as an opaque four-word value, not an object header handle.

The driver copies the description values it needs during `SetProgram`. The GPU reads the backing memory and local root arguments during execution.

##### Parameters

`pDesc`

[in] Program selection and initialization description.

<a id="d3d12ddi_program_type_0108"></a>

#### D3D12DDI_PROGRAM_TYPE_0108

```cpp
typedef enum D3D12DDI_PROGRAM_TYPE_0108
{
    D3D12DDI_PROGRAM_TYPE_GENERIC_PIPELINE_0108 = 1,
    D3D12DDI_PROGRAM_TYPE_WORK_GRAPH_0108 = 5
} D3D12DDI_PROGRAM_TYPE_0108;
```

Referenced by [D3D12DDI_SET_PROGRAM_DESC_0108](#d3d12ddi_set_program_desc_0108).

At API see [D3D12_PROGRAM_TYPE](#d3d12_program_type).

<a id="d3d12ddi_set_program_desc_0108"></a>

#### D3D12DDI_SET_PROGRAM_DESC_0108

```cpp
typedef struct D3D12DDI_SET_PROGRAM_DESC_0108
{
    D3D12DDI_PROGRAM_TYPE_0108 Type;
    union
    {
        D3D12DDI_SET_GENERIC_PIPELINE_DESC_0108 GenericPipeline;
        D3D12DDI_SET_WORK_GRAPH_DESC_0108 WorkGraph;
    };
} D3D12DDI_SET_PROGRAM_DESC_0108;
```

Member                              | Definition
---------                           | ----------
`Type` | Type of program to set, and thus which union entry to use.  See [D3D12DDI_PROGRAM_TYPE_0108](#d3d12ddi_program_type_0108).
`GenericPipeline` | See [D3D12DDI_SET_GENERIC_PIPELINE_DESC_0108](#d3d12ddi_set_generic_pipeline_desc_0108).
`WorkGraph` | See [D3D12DDI_SET_WORK_GRAPH_DESC_0108](#d3d12ddi_set_work_graph_desc_0108).

Referenced by [PFND3D12DDI_SET_PROGRAM_0114](#pfnd3d12ddi_set_program_0114).

At API see [D3D12_SET_PROGRAM_DESC](#d3d12_set_program_desc).

<a id="d3d12ddi_set_generic_pipeline_desc_0108"></a>

#### D3D12DDI_SET_GENERIC_PIPELINE_DESC_0108

```cpp
typedef struct D3D12DDI_SET_GENERIC_PIPELINE_DESC_0108
{
    D3D12DDI_PROGRAM_IDENTIFIER_0108 ProgramIdentifier;
} D3D12DDI_SET_GENERIC_PIPELINE_DESC_0108;
```

<a id="d3d12ddi_set_work_graph_flags_0108"></a>

#### D3D12DDI_SET_WORK_GRAPH_FLAGS_0108

```cpp
typedef enum D3D12DDI_SET_WORK_GRAPH_FLAGS_0108
{
    D3D12DDI_SET_WORK_GRAPH_FLAG_NONE_0108       = 0x0,
    D3D12DDI_SET_WORK_GRAPH_FLAG_INITIALIZE_0108 = 0x1,
} D3D12DDI_SET_WORK_GRAPH_FLAGS_0108;
```

Referenced by [D3D12DDI_SET_WORK_GRAPH_DESC_0108](#d3d12ddi_set_work_graph_desc_0108).

At API see [D3D12_SET_WORK_GRAPH_FLAGS](#d3d12_set_work_graph_flags).

<a id="d3d12ddi_set_work_graph_desc_0108"></a>

#### D3D12DDI_SET_WORK_GRAPH_DESC_0108

```cpp
typedef struct D3D12DDI_SET_WORK_GRAPH_DESC_0108
{
    D3D12DDI_PROGRAM_IDENTIFIER_0108 ProgramIdentifier;
    D3D12DDI_SET_WORK_GRAPH_FLAGS_0108 Flags;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE BackingMemory;
    D3D12DDI_GPU_VIRTUAL_ADDRESS_RANGE_AND_STRIDE NodeLocalRootArgumentsTable;
} D3D12DDI_SET_WORK_GRAPH_DESC_0108;
```

Member                              | Definition
---------                           | ----------
`ProgramIdentifier`       | See [D3D12DDI_PROGRAM_IDENTIFIER_0108](#d3d12ddi_program_identifier_0108).
`Flags` | See [D3D12DDI_SET_WORK_GRAPH_FLAGS_0108](#d3d12ddi_set_work_graph_flags_0108).
`BackingMemory` | See [Backing memory](work-graphs.md#backing-memory).  The address must be `8` byte aligned.
`NodeLocalRootArgumentsTable` | Location of the local root arguments table. See `pLocalRootArgumentsTableIndex` in the [resolved launch properties](work-graphs.md#launch-properties).

At API see [D3D12_SET_WORK_GRAPH_DESC](#d3d12_set_work_graph_desc).
