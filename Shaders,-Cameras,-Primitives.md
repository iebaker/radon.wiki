## Primitives

## Shaders
A `Shader` is an OpenGL concept, not a **Radon** concept. A `Shader` is a program which turns vertex data into colored pixels on the screen; a process known as _rendering_. The word _shader_ should be thought of in the artistic sense, as in a program which _shades in_ an image. A `Shader` minimally has two parts, which are supported in **Radon**, though the OpenGL API allows for a few more exotic shading options which I won't go over here. The two basic parts of a `Shader` program are the _vertex shader_ and _fragment shader_.

### Vertex Shaders
The job of the vertex shader is to map vertices to positions on the screen, and to send information about the properties of each vertex along to the _fragment shader_. As mentioned above, a `Primitive` can be thought of as a series of vertices, each which has a set of attributes, such as its position and color, which fully define it. The inputs to a _vertex shader_ are thus the properties of the vertex it is currently operating on. The outputs of a _vertex shader_ are passed on to the _fragment shader_.

In the following _vertex shader_, vertices passed in will have both a position and color (both three-vectors). The color attribute is passed through to the _fragment shader_, and the position is used to compute the value of `gl_Position`, an OpenGL internal variable which represents the position of this vertex in Clip Space Clip Space can largely be thought of as a position on the screen, where the lower left corner is (-1, -1) and upper right (1, 1). Clip Space coordinates are four-vectors. The `x` and `y` coordinates are the position on the screen, the `z` coordinate is the distance from the camera eye (used so that near objects occlude far objects), and the `w` coordinate must be 1 for mathematical reasons.
```
in vec3 rn_VertexPosition;
in vec3 rn_VertexColor;

out vec3 Color;

void main() {
  Color = rn_VertexColor;
  gl_Position = vec4(rn_VertexPosition, 1)
}
```

## Cameras