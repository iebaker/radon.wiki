The **Radon** rendering system is built on top of OpenGL, a fairly standard open-source graphics library. OpenGL bindings for Java used by **Radon** are provided by LWJGL. OpenGL has a pretty low-level API that **Radon** wraps in utility classes for a more friendly programming experience. Basic prior knowledge of OpenGL and the vertex-fragment shading pipeline is assumed.

# Cameras
`Camera` objects draw `Renderable` objects to the screen. The `DefaultCamera` is the standard implementation.

# Renderables
`Renderable` objects comprise a set of vertices with `VertexAttributes`, and a `Shader` which a `Camera` should use to render it.

# Shaders
`Shader` objects represent GLSL shaders which are compiled by a `ShaderCompiler` from some `ShaderVariables` objects as well as source code for a vertex shader, and a fragment shader