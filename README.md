WGSL hello world

<details>
<summary>Thinking</summary>

WGSL hello world

We need to provide WGSL hello world. Probably simple WGSL shader. Could be compute shader? Or fragment shader? Hello world in WGSL.

Probably minimal example. Could be for WebGPU.

Provide code snippet. Maybe full HTML.

User just says "WGSL hello world". Could give basic example: compute shader printing? Or render red triangle? Hello world typically means output something.

WGSL doesn't have console print. So maybe render a solid color.

Provide simple WGSL shader: vertex and fragment.

Or compute shader that writes to buffer.

Provide hello world: fragment shader output color.

Maybe provide example with HTML + JS.

User just asked WGSL hello world. Probably give code.

Could respond with simple compute shader that does nothing.

Better provide both.

Let's give minimal shader and full webgpu example.

Provide explanation.

Make concise.

Probably want hello world text? Can't render text easily.

Maybe show how to output "Hello World" to a buffer.

WGSL has no I/O.

Maybe simplest: fragment shader returns color.

Provide:

```wgsl
@vertex fn vs_main(@builtin(vertex_index) vi: u32) -> @builtin(position) vec4<f32> { ... }

@fragment fn fs_main() -> @location(0) vec4<f32> { return vec4<f32>(1,0,0,1); }
```

Also provide full HTML example.

Could ask clarification? No.

Provide hello world.

Probably provide:

```wgsl
// hello.wgsl
@compute @workgroup_size(1)
fn main() {}
```

No.

I'll give classic triangle with red.

Provide HTML boilerplate.

Let's give minimal WGSL code plus usage.

Make sure syntax correct.

WGSL version?

Provide:

```wgsl
struct VertexOutput {
  @builtin(position) position: vec4<f32>,
};

@vertex
fn vs_main(@builtin(vertex_index) idx: u32) -> VertexOutput {
  var out: VertexOutput;
  let x = f32((i32(idx) << 1) & 2 - 1);
  let y = f32((i32(idx) & 2) - 1);
  out.position = vec4<f32>(x, y, 0.0, 1.0);
  return out;
}

@fragment
fn fs_main() -> @location(0) vec4<f32> {
  return vec4<f32>(0.0, 0.8, 1.0, 1.0);
}
```

That's hello world.

Could also show compute hello:

```wgsl
@group(0) @binding(0) var<storage, read_write> data: array<u32>;

@compute @workgroup_size(64)
fn cs_main(@builtin(global_invocation_id) gid: vec3<u32>) {
  data[gid.x] = 42u;
}
```

Provide explanation.

Maybe output "Hello, World!" to buffer as bytes.

Could do a more literal hello world: store ASCII bytes.

Simplify.

Probably user just wants example.

I'll give full minimal HTML+JS using WebGPU.

Provide steps.

Make answer clear.

Use markdown code blocks.

Possibly add note about WGSL hello world not printing.

Provide final answer.

Let's produce concise but complete.

Ensure code is correct.

Maybe add shader module.

Ok.

Probably deliver:

WGSL Hello World (red triangle)

Provide code.

Add optional.

Output in proper format.

Let's respond.

Use friendly tone.

Possibly provide just WGSL.

I'll give both minimal WGSL and full example.

Let's do that.

Final answer: provide snippet.

Let's output.

</details>

WGSL doesn't have a `print` statement, so the classic "Hello World" is a trivial shader that renders something. The simplest is a triangle with no vertex buffer.

**hello.wgsl**

```wgsl
struct VertexOutput {
  @builtin(position) position : vec4<f32>,
};

@vertex
fn vs_main(@builtin(vertex_index) idx : u32) -> VertexOutput {
  var out : VertexOutput;

  // 3 vertices for a triangle
  let x = f32((i32(idx) << 1) & 2 - 1);
  let y = f32((i32(idx) & 2) - 1);

  out.position = vec4<f32>(x, y, 0.0, 1.0);
  return out;
}

@fragment
fn fs_main() -> @location(0) vec4<f32> {
  // Hello World = solid cyan
  return vec4<f32>(0.0, 0.8, 1.0, 1.0);
}
```

Use it in WebGPU:

```js
const shaderCode = `...`; // the WGSL above

const shaderModule = device.createShaderModule({
  code: shaderCode,
});

const pipeline = device.createRenderPipeline({
  layout: 'auto',

  vertex: {
    module: shaderModule,
    entryPoint: 'vs_main',
  },

  fragment: {
    module: shaderModule,
    entryPoint: 'fs_main',
    targets: [{ format: canvasFormat }],
  },

  primitive: {
    topology: 'triangle-list',
  },
});
```

No vertex buffers are needed; `vertex_index` generates the triangle on the GPU.

For a compute-only "hello world":

```wgsl
@group(0) @binding(0)
var<storage, read_write> out : array<u32>;

@compute @workgroup_size(64)
fn main(@builtin(global_invocation_id) gid : vec3<u32>) {
  out[gid.x] = 42u; // hello
}
```

That is roughly the WGSL equivalent of a minimal program.
