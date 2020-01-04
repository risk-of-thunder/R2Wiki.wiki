Process flow: https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg

## Constructor

https://ilkinulas.github.io/development/unity/2016/05/30/monobehaviour-constructor.html

## Awake
Awake on your main plugin class occurs prior to all catalog init, so it should be used for any hooks or catalog events.
more stuff todo

## Start
Start occurs after all catalog init, so is best for making edits to prefabs after they are loaded into the game.

todo

## Update
Update runs once per rendering frame and should generally only be used for display related things like a targeting indicator. In most cases you want to be using FixedUpdate for things related to the logic of the game.
todo

## FixedUpdate
FixedUpdate runs once per engine frame (sometimes called a tick). In RoR2, the engine ticks 60 times per second, regardless of your framerate. This only will slow down when the game is overburdened with logic. This is where any recurring behaviour should be done.
todo

## LateUpdate
NO. This occurs after both Update and FixedUpdate, but in my own experience using this causes massive slowdown to the game. Generally this is not needed.

## Destroy

destroy() destroys after all Update(), use DestroyImediately if required.

todo

## Invoke

Calls a function after a specified amount of time

## InvokeRepeating

Calls a function after a specified amount of time and then continues to call that function with a given time interval between calls.

## StartCoroutine

Starts an asynchronous process similar to a thread. Use this to repeat a function a specific number of times or Lerp a value without slowdown.



interesting article about coroutine vs threading: https://gamedev.stackexchange.com/questions/143454/unity-coroutine-vs-threads

helful diagram: https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg

## Components

Unity uses a component system to create objects. Components in unity are essentially the same as scripts and can be treated as such in this context.

## AddComponent

Adds a component to an object. This can be used to add extra functionality to a prefab by making it run a script that it does not currently run.

## GetComponent

Get component returns a script / component that is attached to an object. This will throw an error if it is trying to access a component that an object does not have. Can be used to get other scripts on an object and access their variables and functions.