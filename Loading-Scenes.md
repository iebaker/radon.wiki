Scenes can be created manually using the API exposed by scene element classes
```java
public class SimpleSceneBuilderSystem extends GameSystem {
    @Override
    public void initialize() {
        Scene myScene = Scene.builder().build();
        Node entities = new Node("entities");
        myScene.getNode("root").addChild("entities");

        Geometry polarSphereGeometry = new PolarSphereGeometry(20, 20);
        Material solidColorMaterial = new SolidColorMaterial(Points.BLUE);
        Mesh sphere = new Mesh("sphere", polarSphereGeometry, solidColorMaterial);
        myScene.getNode("root:entities").addChild(sphere); 

        // Do something with the scene nodes like bind them into entities...
    }
}
```