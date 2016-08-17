Runner system should be IDLE to prevent self-updates.
Runner systems is just should be designed by yourself to fit your own Platform/GameLoop implementation. And to be honest you are going to add some kind of in-game Profiler right in your Runner system. So it was decoupled from `ecx` library.

Here an example of very simple Runner system
```
import nme.events.Event;
import nme.Lib;

class Runner extends ecx.System {

  public function new() {}

  override function initialize() {
    Lib.current.stage.addEventListener(Event.ENTER_FRAME, onEnterFrame);
  }

  function onEnterFrame(_) {
    // Iterating over ACTIVE systems ordered by priority
    for(system in world.systems()) {
      // Call system's update method
      system.update();

      // Update World state (family changes and entities deletion)
      world.invalidate();
    }
  }
}
```