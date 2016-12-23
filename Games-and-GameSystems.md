Games and GameSystems are the two fundamental concepts in the **Radon** engine.

# Games
A `Game` object represents, unsurprisingly, a single game. Most games implemented on **Radon** will look pretty much like
```
import xyz.izaak.radon.core.Game;

class FooGameApplication {
    public static void main(String... args) {
        System.setProperty("java.library.path", "path/to/lwjgl/natives");
        Game foo = new Game("Foo", windowWidth, windowHeight, clearColor);

        // Set up some stuff on the foo object

        foo.run();
    }
}
```

# GameSystems
Most of the logic in a `Game` is controlled via a set of `GameSystem` objects. A `GameSystem` receives calls from its parent `Game` once per frame, and also on input events from the keyboard and mouse. 

```
class SimpleGameSystem implements GameSystem {
    @Override
    public void update(float seconds) {
        System.out.format("%f seconds have elapsed since the previous tick%n", seconds);
    }

    @Override
    public void onKeyDown(int key) {
        if (key == GLFW_KEY_A) {
            System.out.println("The 'a' key was pressed.");
        }
    }

    @Override
    public void onMouseMove(Vector2f delta) {
        System.out.println("The mouse was moved!");
    }
}
```
