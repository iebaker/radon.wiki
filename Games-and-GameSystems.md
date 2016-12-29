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

# Channels
GameSystems must be able to communicate with each other, and this is accomplished via Channels. A Channel is identified by a String which is its name, and each Channel can transmit objects of a certain type. A Channel can be published to, or subscribed to by any GameSystem. Channels must be acquired with `Channel.request()`. If a channel does not exist with a requested name, it is created when `request` is called; if a channel already exists with that name, the already existing Channel is returned. A common use case for Channel objects is passing references from one GameSystem to another.

```
class FooCreatorSystem implements GameSystem {
    private Foo foo;
 
    @Override
    public void initialize() {
        foo = new Foo();
        Channel<Foo> fooChannel = Channel.request(Foo.class, "foo");
        fooChannel.publish(foo);
    }
}
```
```
class FooManipulatorSystem implements GameSystem {
    private Foo foo;

    @Override
    public void initialize() {
        Channel.request(Foo.class, "foo").subscribe(foo -> this.foo = foo);
    }
   
    @Override
    public void update(float seconds) {
        foo.frobnicate();
    }
}
```

**NOTE:** There are two modes of Channel communication, flowing and queued. In flowing mode, messages published to a channel are immediately sent on to subscribers. In queued mode, messages are added to a Channel's queue, and are only sent to subscribers once flowing mode has been reactivated. The Channel mode is global, affecting all Channels, and can be switched between by calling `Channel.stopAll()` and `Channel.flowAll()`. The primary usage of this is that just before triggering each GameSystem's `initialize` method, Channels are set to queued communication. After all GameSystems are initialized, Channels are set back to flowing communication. This is to make sure any Channel subscription created during an `initialize` receives any message published during an `initialize`, regardless of the order in which those two events occur.