Plugin Example:

```
class MyPlugin extends WorldConfig {

	// you could use constructor for passing 
        // some extra context data to other systems

	public function new() {
		super();

		require(new OtherPlugin1());
		require(new OtherPlugin2());
		require(new OtherPlugin3());

		var pBegin:Int = -1000000;
		var pBefore:Int = -10;
		var pAfter:Int = 10;
		var pLater:Int = 100;
		var pRender:Int = 1000;
		var pEnd:Int = 1000000;

		add(new SystemRunner(SystemRunner.ENABLE_PROFILING));
		add(new Platform(null));
		add(new AudioSystem());
		add(new TouchSystem());
		add(new TimeSystem(), pBegin);
		add(new MovieClipSystem(), pBefore);
		add(new TextFieldSystem(), pAfter);
		add(new TransformSystem(), pLater);
		add(new ColorTransformSystem(),pLater);
		add(new Render(), pRender);
		add(new RenderPresent(), pRender + 1);
	}
}

```

