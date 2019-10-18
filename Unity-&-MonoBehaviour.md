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

## StartCoroutine

todo

interesting article about coroutine vs threading: https://gamedev.stackexchange.com/questions/143454/unity-coroutine-vs-threads

helful diagram: https://docs.unity3d.com/uploads/Main/monobehaviour_flowchart.svg

## AddComponent

todo

## GetComponent

todo