## Stage Management
> This is currently a living document being used to organize findings about stage management and isn't yet intended to be a guide on leveraging the system.  As such, information may currently be added and removed quickly until a more solid understanding of the system is found.  Currently you can view this document as a reference on where to look to further understand the system.

> This page isn't intended for examining how stages are constructed and their requirements to run in Risk of Rain 2, just how to manage their transitions.


### Classes
> The following classes, fields and methods are integral parts for controlling stage management

* Run
  * Fields
    * startingStages: This collection of SceneFields controls what scenes are available for the First stage in a run
  * Methods
    * Start()
    * PopulateValidStages()
    * PickNextStageScene(SceneField[] choices)
    * OnServerSceneChanged(string sceneName)
    * BeginStage()
    * EndStage()
* SceneField
* SceneCatalog
* Stage
* SceneExitController