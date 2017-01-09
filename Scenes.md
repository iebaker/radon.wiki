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
      <rn:Mesh name="floorFill">
        <rn:QuadGeometry />
        <rn:SolidColorMaterial colorR=0.5 colorG=0.5 colorB=0.5 />
      </rn:Mesh>
    </rn:Node>
    <rn:Node name="ball">
      <rn:Mesh name="ballFill">
        <rn:PolarSphereGeometry latitudeLines=20 longitudeLines=20 />
        <rn:SolidColorMaterial colorR=1 colorG=0 colorB=0 />
      </rn:Mesh>
      <rn:Mesh name="ballWireframe">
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