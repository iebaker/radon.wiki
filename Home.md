# Radon
Welcome to the Radon Docs! Radon is a game engine. It's still very much in development. 

# Games
A `Game` object represents, unsurprisingly, a single game. Most games implemented on Radon will look pretty much like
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
Most of the logic in a `Game` is controlled via a set of `GameSystem` objects. A `GameSystem` receives calls from its parent `Game` once per frame, and also on input events from the keyboard and mouse. `GameSystem` by itself is an interface and, while you could implement every input method, Radon comes with a `DefaultGameSystem` implementation in which all methods are no-ops. This way only those methods necessary for a specific `GameSystem` need to be implemented by classes which extend `DefaultGameSystem`
```
class SimpleGameSystem extends DefaultGameSystem {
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
}
```
