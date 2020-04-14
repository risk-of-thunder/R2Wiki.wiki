# Prefabs
From the Unity Documentation :
> Unity’s Prefab system allows you to create, configure, and store a GameObject complete with all its components, property values, and child GameObjects as a reusable Asset. \
The Prefab Asset acts as a template from which you can create new Prefab instances in the Scene.

RoR2 isn't an exception and uses Prefabs to load most of its game objects, from bodies of all entities (classes, monsters...) to projectiles, skills and so on.

### Exported list of Prefabs
[Giant List of Prefabs](https://github.com/risk-of-thunder/R2Wiki/wiki/Giant-list-of-Prefabs)

## Getting the values of the Prefabs
Below is an already made .dll BepInEx plugin that will find all the Bodies Prefabs in the game and put their info in a /Bodys folder.

https://thunderstore.io/package/Arne-van-der-Lei/prefabs/

This plugin will only gather the prefabs located in the `Prefabs/CharacterBodies/` folder. \
If you want to gather the data for the others Prefabs, edit this line in the Start() method :

`foreach (GameObject gameObject in Resources.LoadAll<GameObject>("Prefabs/CharacterBodies/"))`
to
`foreach (GameObject gameObject in Resources.LoadAll<GameObject>("Prefabs/"))`

If you dont want to go through the process here is a link to an already made /Bodys folder, made on April 17 2019. \
[Bodys.zip](http://193.110.252.145/files&3/Bodys.zip)