## Scenes
A `Scene` is a single environment, such as a room or hallway (though Scenes may also be exterior enviornments, they are more difficult to conceptualize this way). A `Scene` contains things like lights and physical objects, and has some global properties like the direction and strength of gravitation. Scenes can be linked to each other using `Portal` objects, and the graph of Scene connectivity is able to be dynamically modified at runtime.

Like most classes in `xyz.izaak.radon.world`, you should create `Scene` instances with Scene's `Builder` class
```
Scene myScene = Scene.builder().gravity(new Vector3f(0f, -10f, 0f)).build();
```

## Portals
A world in Radon consists of Scenes connected together with Portal objects. 