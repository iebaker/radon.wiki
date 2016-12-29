## Scenes
A `Scene` is a single environment, such as a room or hallway (though Scenes may also be exterior enviornments, they are more difficult to conceptualize this way). A `Scene` contains things like lights and physical objects, and has some global properties like the direction and strength of gravitation. Scenes can be linked to each other using `Portal` objects, and the graph of Scene connectivity is able to be dynamically modified at runtime.

Like most classes in `xyz.izaak.radon.world`, you should create `Scene` instances with Scene's `Builder` class
```
Scene myScene = Scene.builder().gravity(new Vector3f(0f, -10f, 0f)).build();
```

## Entities
An `Entity` is a representation of anything which inhabits the world of a `Game`. An `Entity` is something like the player, an enemy, a bullet, or a wall. An `Entity` needs to support being viewed in three different ways

1. As something which can be drawn to the screen
2. As something which can move and be collided with for physics calculations
3. As something which tracks game logic, like taking or dealing damage

These views are often related, but with varying levels of detail. An `Entity` may be rendered as a complex shape, but collided with as a simpler one, and contain multiple logical connections/respnses related to things such as keyboard input, or a set of hitboxes being triggered.

Entities are also created with their `Builder` class. In this example, we create a blank entity with some physical properties.
```
Entity myEntity = Entity.builder().mass(2.5f).restitution(0.8f).build();
```

### View 1: Drawing 
Entities can contain `Mesh` objects, which allow an Entity to be drawn to the screen. A `Mesh` comprises a `Geometry`, which describes its shape, as well as a `Material` which describes the manner in which the Mesh will be shaded (drawn) onto the screen. Radon implements a variety of Geometries in `xyz.izaak.radon.mesh.geometry`, and a variety of Materials in `xyz.izaak.radon.mesh.material`. 

This entity will be rendered as a red sphere with a white wireframe.
```
Geometry sphereGeometry = new PolarSphereGeometry(15, 15);
Material redMaterial = new SolidColorMaterial(Points.RED);
Mesh sphereMesh = new Mesh(sphereGeometry, redMaterial);

Geometry wireframeGeometry = new PolarSphereOutlineGeometry(15, 15);
Material whiteMaterial = new SolidColorMaterial(Points.WHITE);
Mesh wireframeMesh = new Mesh(wireframeGeometry, whiteMaterial);
myEntity.addMeshes(sphereMesh, wireframeMesh);
```