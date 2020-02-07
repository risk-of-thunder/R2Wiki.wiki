Until someone add detailed explanation and examples, here is a link to an unfinished but already a very good concept on how to make a fully working custom character integrated into the game with a quick overview.

https://github.com/MatarraNA/PlayableSephiroth
The Github project can be split into 3 parts :
- C# Code Solution - BepinEx Plugin where all the logic happens to integrate all the character parts into the game.
- Unity Project with an assetbundle exporter (so that the BepinEx Plugin loads the character into the game) which contains : Character Model / Animations / SFX.
- WWise Project for sounds.

---
---
**Old page :**
This page contains current knowledge on how custom characters can be added to the game, including assets and code.

Page needs to be filled in at some point...!

```cs
using BepInEx;
using R2API;
using RoR2;
using System;
using System.Reflection;
using UnityEngine;

namespace name
{    
    [R2APISubmoduleDependency("SurvivorAPI")]
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin("com.new.skill", "newskill", "1.0.0")]
    public class BanditMod : BaseUnityPlugin
    {
        public GameObject myCharacter;

        public void Awake()
        {
            myCharacter = Resources.Load<GameObject>("Prefabs/CharacterBodies/ScavBody").InstantiateClone("Prefabs/CharacterBodies/ScavPlayerBody");
               //Note; if your character cannot interact with things, play around with the following value after uncommenting them
              //gameObject.transform.localScale *= 0.25f;
              //myCharacter.GetComponent<CharacterBody>().aimOriginTransform.Translate(new Vector3(0, -6, 0));
              //myCharacter.GetComponentInChildren<KinematicCharacterController.KinematicCharacterMotor>().SetCapsuleDimensions(behaviour.Capsule.radius * 0.25f, behaviour.Capsule.height * 0.25f, -3f);

BodyCatalog.getAdditionalEntries += delegate (List<GameObject> list)
                {
                    list.Add(myCharacter);
                };

CharacterBody component = myCharacter.GetComponent<CharacterBody>();
                component.baseDamage = 10f;
                component.baseCrit = 10f;
                component.levelCrit = 0.75f;
                component.baseMaxHealth = 400f;
                component.levelMaxHealth = 40f;
                component.baseArmor = 20f;
                component.baseRegen = 2f;
                component.levelRegen = 0.2f;
                component.baseMoveSpeed = 8f;
                component.levelMoveSpeed = 0.25f;
                component.baseAttackSpeed = 1f;
                component.name = "MyCharacterName";

  myCharacter.GetComponent<CharacterBody>().preferredPodPrefab = Resources.Load<GameObject>("Prefabs/CharacterBodies/toolbotbody").GetComponent<CharacterBody>().preferredPodPrefab;

                SurvivorDef survivorDef = new SurvivorDef
                {
                    bodyPrefab = myCharacter,
                    descriptionToken = "MyDescription",
                    displayPrefab = gameObject,
                    primaryColor = new Color(0.8039216f, 0.482352942f, 0.843137264f),
                    name = "MyCharacterName",
                    unlockableName = "Logs.Stages.limbo"
                };
                SurvivorAPI.AddSurvivor(survivorDef);
        }
    }
}
```