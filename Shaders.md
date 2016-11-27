## Shaders
A `Shader` is an OpenGL concept, not a **Radon** concept. A `Shader` is a program which turns vertex data into colored pixels on the screen; a process known as _rendering_. The word _shader_ should be thought of in the artistic sense, as in a program which _shades in_ an image. A `Shader` minimally has two parts, which are supported in **Radon**, though the OpenGL API allows for a few more exotic shading options which I won't go over here. The two basic parts of a `Shader` program are the _vertex shader_ and _fragment shader_.

### Vertex Shaders
The job of the vertex shader is to map vertices to positions on the screen, and to send information about the properties of each vertex along to the _fragment shader_. 3D objects renderable by OpenGL can be thought of as series of vertices, each vertex of which has a set of attributes, such as its position and color, which fully define it. The inputs to a _vertex shader_ are thus the properties of the vertex it is currently operating on. The outputs of a _vertex shader_ are passed on to the _fragment shader_.

In the following _vertex shader_, vertices passed in will have both a position and color (both three-vectors). The color attribute is passed through to the _fragment shader_, and the position is used to compute the value of `gl_Position`, an OpenGL internal variable which represents the position of this vertex in Clip Space. Clip Space can largely be thought of as a position on the screen, where the lower left corner is (-1, -1) and upper right (1, 1). Clip Space coordinates are four-vectors. The `x` and `y` coordinates are the position on the screen, the `z` coordinate is the distance from the camera eye (used so that near objects occlude far objects), and the `w` coordinate must be 1 for mathematical reasons.
```
in vec3 rn_VertexPosition;
in vec3 rn_VertexColor;

out vec3 Color;

void main() {
  Color = rn_VertexColor;
  gl_Position = vec4(rn_VertexPosition, 1)
}
```

### Fragment Shaders
The output of a _vertex shader_ is the input to its corresponding _fragment shader_. The job of a _fragment shader_ is to determine based on its inputs what color each _fragment_ of the scene is. A _fragment_ can be thought of as a potential pixel. A _fragment_ will become a pixel if it is not occluded by a _fragment_ with a smaller depth value. After the _vertex shader_ determines where on the screen each vertex of a shape (typically a triangle) is, the OpenGL pipeline finds all the fragments which make up that shape, and runs them through the _fragment shader_. The inputs to the _fragment shader_ are values interpolated trilinearly between those of the vertices which make up the shape. The output of a _fragment shader_ is the color of that fragment. It is an RGBA four-vector. 

In the following _fragment shader_, the interpolated `Color` input is simply used as the output color of the _fragment_.
```
in vec3 Color;

out vec4 rn_FragmentColor;

void main() {
  rn_FragmentColor = vec4(Color, 1);
}
```

### Shader Uniforms
`Shader` programs may take in additional information in the form of _uniform_ variables, or _uniforms_. These values do not vary between vertices (hence, they are "uniform"), and are used to represent global information needed this rendering cycle. These values include things such as the thickness and color of distance fog, matrices representing the optics of a camera, or the position of an object in a scene.

In the following shader, an object is rendered as if filmed through a perspective camera, as opposed to flatly painted onto Clip Space. This is done using three matrices which represent its location in the scene (`rn_Model`), the location of the camera (`rn_View`), and the viewing frustum of the camera (`rn_Projection`). 
```
in vec3 rn_VertexPosition;
in vec3 rn_VertexColor;

uniform mat4 rn_Model;
uniform mat4 rn_View;
uniform mat4 rn_Projection;

out vec3 Color;

void main() {
  Color = rn_VertexColor;
  gl_Position = rn_Projection * rn_View * rn_Model * vec4(rn_VertexPosition, 1)
}
```

## Shaders in Radon
In **Radon**, `Shader` objects are created via an instance of a `ShaderCompiler` from a set of `ShaderComponents` objects. `ShaderComponents` are any of the pieces of an OpenGL `Shader`. These include inputs and oututs to the vertex shader, uniform variables, and blocks of code (typically functions). In addition to manually created `ShaderComponents`, some **Radon** objects (such as `Primitive`, `Camera`, and `FilledStroked`) also provide `ShaderComponents`.

A shader could be entirely written in a separate file and created using a singleton `ShaderComponents` object
```
ShaderComponents myShaderComponents = new ShaderComponents();
myShaderComponents.addVertexShaderBlock(Resource.stringFromFile("my_shader.vert"));
myShaderComponents.addFragmentShaderBlock(Resource.stringFromFile("my_shader.frag"));
Shader myShader = ShaderCompiler.instance().with(myShaderComponents).compile("my shader");
```

This is discouraged, however, in favor of building a `Shader` in a more granular way, only defining functions such as `main()` in their own file, and using shader components built into **Radon** classes.
```
ShaderComponents components = new ShaderComponents();
components.addVertexOut(ShaderVariableType.VEC3, "Color");
components.addVertexShaderBlock(Resource.stringFromFile("basic_vert_main.glsl"));
components.addFragmentShaderBlock(Resource.stringFromFile("basic_frag_main.glsl"));

Shader shader = ShaderCompiler.instance()
    .with(Primitive.provideShaderComponents())
    .with(FilledStroked.provideShaderComponents())
    .with(Camera.provideShaderComponents())
    .with(components)
    .compile("better shader");
```

## Radon Builtin Shader Components, by Class
All **Radon** builtin shader components have identifiers prefixed with `rn_` (from _Rn_, the chemical symbol for Radon) in order to not pollute the shader's namespace. It's recommended you avoid this prefix when naming your variables and functions within a shader.

### Primitive
**Vertex Ins**  
`vec3 rn_VertexPosition` - The position, in Scene coordinates, of this vertex

**Uniforms**  
`mat4 rn_Model` - A matrix representing this primitive's position and orientation in the Scene

### Camera
**Uniforms**  
`mat4 rn_View` - A matrix representing the camera's position and orientation in the Scene  
`mat4 rn_Projection` - A matrix representing this camera's viewing frustum  
`vec3 rn_CameraEye` - The position, in Scene coordinates, of the eye of this camera

### FilledStroked
**Vertex Ins**  
`vec3 rn_VertexColor` - The RGB color of this vertex.
