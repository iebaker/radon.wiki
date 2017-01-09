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