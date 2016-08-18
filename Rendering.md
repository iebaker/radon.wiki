# Camera
`Camera` objects draw `Renderable` objects to the screen. The `DefaultCamera` is the standard implementation.

# Renderable
`Renderable` objects comprise a set of vertices with `VertexAttributes`, and a `Shader` which a `Camera` should use to render it.

# Shader
`Shader` objects represent GLSL shaders which are compiled by a `ShaderCompiler` from some `ShaderVariables` objects as well as source code for a vertex shader, and a fragment shader