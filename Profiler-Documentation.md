## Overview

LiteEngine contains a lite profiler to help developers stretching the last drop of CPU cycles. 

## Activation

Activation of the profiler is done on application launching using *--profiler* argument.

    ./GameEngine.out --startscene dummy.scene --profiler

## Output

The output for the moment is on output file *Profiler.prof*, assigned on *Profiler.h* header.

The actual output will look like this:
```
Log frame #247
	Event: "Frame" -> Duration: 6.404587 (ms)
		Event: "Update" -> Duration: 0.002829 (ms)
		Event: "Render" -> Duration: 2.863562 (ms)
			Event: "Deferred Pass" -> Duration: 2.837414 (ms)
			Event: "Forward Pass" -> Duration: 0.023374 (ms)
		Event: "Swap Buffers" -> Duration: 3.525446 (ms)
End frame
```

## How to

This profiler will only work to measure the time for a whole function or for a whole block enclosed in brackets.

It requires to include the *Profiler.h* header.

```c++
#include "Debug/Profiler/Profiler.h"
```

Using [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization), next macro will create and register an event that will measure the execution time from the next line after the macro until the end of the bracket which mark the scope.

```c++
#define PROFILER_LOGGER(NAME) ProfilerLogger profilerLoggerTemporalObject(#NAME); 
``` 

Code example:

```c++
void Game::UpdateScene() 
{
	PROFILER_LOGGER("Update")

	SceneManager::Instance ()->Current ()->Update ();

	ComponentManager::Instance ()->Update ();
	PhysicsSystem::Instance ().UpdateScene ();
}
```

   Will measure the execution time of game update using internal defining.

```c++
{
	PROFILER_LOGGER("Swap buffers")

	Window::SwapBuffers ();
}
```

   Will measure the execution time of buffers swapping using external defining.