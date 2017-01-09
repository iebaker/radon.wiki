A Scene is a collection of various elements which are grouped together for rendering and physical calculations.

## Specification
A Radon Scene can be constructed manually using methods from the `Scene` class itself, but it's faster and more reproducible to specify a Scene using XML to be parsed and converted using the Radon `XmlSceneLoader` class. Let's make a simple scene with a player and a red ball. Create a file `my_scene.xml` in `resources`

```xml
<rn:Scene name="My Scene">
  <rn:Node name="root">
    <rn:Node name="player">
      <rn:Camera name="camera" />
    </rn:Node>
    <rn:Node name="floor">
      <rn:Mesh name="floor-fill">
        <rn:QuadGeometry />
        <rn:SolidColorMaterial colorR=0.5 colorG=0.5 colorB=0.5 />
      </rn:Mesh>
    </rn:Node>
    <rn:Node name="ball">
      <rn:Mesh name="ball-fill">
        <rn:PolarSphereGeometry latitudeLines=20 longitudeLines=20 />
        <rn:SolidColorMaterial colorR=1 colorG=0 colorB=0 />
      </rn:Mesh>
      <rn:Mesh name="ball-wireframe">
        <rn:PolarSphereWireframeGeometry latitudeLines=20 longitudeLines=20 />
        <rn:SolidColorMaterial colorR=1 colorG=1 colorB=1 />
      </rn:Mesh>
    </rn:Node>
  </rn:Node>
</rn:Scene>
```
A Scene is composed of Nodes. Nodes can either be single scene elements, like an `rn:Mesh` or `rn:Camera`, in which case they are referred to as _leaf nodes_, or simply _leaves_. Nodes can also contain other nodes, like the default `rn:Node`. Notice that even though the `rn:Mesh` elements contain other XML elements, they are still leaves as they don't contain any other node-type elements (geometries and materials are not parts of a scene).

Nodes group together scene elements so that they can be transformed as a group, or controlled by an Entity. In order to actually load this scene and view it with Radon, you'll need to use an `XmlSceneLoader` object

```java
class MyGameSystem implements GameSystem {
  private Scene myScene;
  private Camera camera;

  @Override
  public void initialize() {
    XmlSceneLoader mySceneLoader = new XmlSceneLoader('my_scene.xml');
    myScene = mySceneLoader.loadScene();
    camera = (Camera) myScene.getNode("root:player:camera");
  }

  @Override
  public void update(float seconds) {
    camera.capture();
  }
}
```

Of course, if you run this, you might notice things don't look quite right. That's because the scene has yet to be _staged_. A Staging is a set of transformations to apply to Nodes within the scene to move them into their proper size and orientation. Let's make the floor bigger (10 x 10), place the ball away from the origin, and move the player back a bit.

Stagings are described using `RNSL`, which is the **R**ado**n** **S**taging **L**anguage. Create a new file `my_staging.rnsl` and save it in `resources`

```css
root:player {
  translate 5 5 5;
}

root:floor:floor-fill {
  scale 10 10 1;
}

root:ball {
  translate -5 -5 5;
}

root:ball:ball-fill {
  scale 0.2;
}

root:ball:ball-outline {
  scale 0.2;
}
```

You can load the Staging and apply it to the Scene using the `RnslStagingLoader` class

```java
StagingLoader myStagingLoader = new RnslStagingLoader('my_staging.rnsl')
Staging myStaging = myStagingLoader.loadStaging();
myScene.stage(myStaging);
```

Now, in order to make the Scene interactive, we need to wrap some of the nodes in Entity objects. An Entity object attaches behavior to a Scene node, such as response to inputs and outputs, and physical simulation. We'll give the player a `Player` entity, and the ball and floor each a `PhysicsObject`. The two Physics Objects will need some additional information so that they can be accurately simulated.

```java
PhysicsObject floorObject = new PhysicsObject(myScene.getNode("root:floor"));
floorObject.setCollisionShape(new StaticPlaneShape(Points.__Z, 0.0f));

PhysicsObject ballObject = new PhysicsObject(myScene.getNode("root:ball"));
ballObject.setMass(2.5f);
ballObject.setCollisionShape(new SphereShape(0.2f));

Player player = new Player(myScene.getNode("root:player"));
```

In order to actually send input events for physical calculations and user input along to these entities, you'll need to add two Radon game systems, a `PhysicsSystem` and a `PlayerControlSystem`. These systems will also register three channels for communication, which you'll have to publish your objects to in order that they be manipulated by these systems.

The full code for the game application class should look like

```java
class MyGameApplication {
  public static void main(String[] args) {
    Game myGame = new Game("My Game", 800, 600, Points.BLACK);
    myGame.addGameSystem(new PhysicsSystem());
    myGame.addGameSystem(new PlayerControlSystem());
    myGame.addGameSystem(new MyGameSystem());
    myGame.run();
  }
}
```

```java
class MyGameSystem implements GameSystem {
  private Scene myScene;
  private Camera camera;

  @Override
  public void initialize() {
    XmlSceneLoader mySceneLoader = new XmlSceneLoader('my_scene.xml');
    myScene = mySceneLoader.loadScene();

    StagingLoader myStagingLoader = new RnslStagingLoader('my_staging.rnsl');
    Staging myStaging = myStagingLoader.loadStaging();
    myScene.stage(myStaging);

    Channel.request(Scene.class, PhysicsSystem.SCENE_CHANNEL).publish(myScene);
    Channel.request(PhysicsObject.class, PhysicsSystem.OBJECTS_CHANNEL).publish(ballObject);
    Channel.request(PhysicsObject.class, PhysicsSystem.OBJECTS_CHANNEL).publish(floorObject);
    Channel.request(Player.class, PlayerControlSystem.PLAYER_CHANNEL).publish(player);

    camera = (Camera) myScene.getNode("root:player:camera");
  }

  @Override
  public void update(float seconds) {
    camera.capture();
  }
}

Channel<Scene> physicsSceneChannel = 
  Channel.request(Scene.class, PhysicsSystem.SCENE_CHANNEL);
Channel<PhysicsObject> physicsObjectChannel = 
  Channel.request(PhysicsObject.class, PhysicsSystem.OBJECTS_CHANNEL);
Channel<Player> playerChannel = 
  Channel.request(Player.class, PlayerControlSystem.PLAYER_CHANNEL);

physicsSceneChannel.publish(myScene);
physicsObjectChannel.publish(ballObject);
physicsObjectChannel.publish(floorObject);
playerChannel.publish(player);
```