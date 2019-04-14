## Stage Management
> This is currently a living document being used to organize findings about stage management and isn't yet intended to be a guide on leveraging the system.  As such, information may be added and removed quickly until a more solid understanding of the system is found.  Currently you can view this document as a reference on where to look to further understand the system.

> This page isn't intended for examining how stages are constructed and their requirements to run in Risk of Rain 2, just how to manage their transitions.


### Classes
> The following classes, fields and methods are integral parts for controlling stage management

* Run
  * Fields
    * SceneField[] startingStages: This collection of SceneFields controls what scenes are available for the First stage in a run
    * SceneField nextStageScene
    * RuleBook ruleBook
  * Methods
    * Start()
      * This likely shouldn't need to be changed. 
      * The Run behaviour Start method includes code to pick a scene from startingScenes for the first stage of a run.  
      * startingScenes is passed to PickNextStageScene which is assigned to Run.nextStageScene
      * finally executes NetworkManager.singleton.ServerChangeScene(nextStageScene)
    * PickNextStageScene(SceneField[] choices)
      * Picks a stage from the choices based upon the value of ruleBook.stageOrder
      * the choice made is stored in nextStageScene
    * AdvanceStage(string nextSceneName)
    * PopulateValidStages()
    * OnServerSceneChanged(string sceneName)
    * BeginStage()
    * EndStage()
* RuleBook
* SceneField
* SceneCatalog
* Stage
* SceneExitController