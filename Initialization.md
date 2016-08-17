Regular initialisation scenario

```
// Create your world-config data class
var config = new WorldConfig();

// You able to require some plugin
config.require(new MyPlugin());

// Create systems and give them priority
config.add(new GameLoop());
config.add(new Input(), -1000);
config.add(new Stats());
config.add(new GameContext());
config.add(new LayoutSystem());
config.add(new Physics(), 400);
config.add(new CollisionSystem(), 500);
config.add(new Render(), 1000);
config.add(new GoogleServices());

// Initialise Engine, and create World for maximum 1000 entities.
_world = Engine.initialize().createWorld(config, 1000);

// Actually, world will round his capacity to the next of power-of-two
trace(_world.capacity); // 1024
```