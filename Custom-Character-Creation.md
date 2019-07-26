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
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin("com.new.skill", "newskill", "1.0.0")]
    public class BanditMod : BaseUnityPlugin
    {
        public void Awake()
        {
            SurvivorAPI.SurvivorCatalogReady += delegate (object s, EventArgs e)
            {
                SurvivorDef item = new SurvivorDef
                {
                    bodyPrefab = BodyCatalog.FindBodyPrefab("BanditBody"),
                    descriptionToken = "test",
                    displayPrefab = Resources.Load<GameObject>("Prefabs/Characters/BanditDisplay"),
                    primaryColor = new Color(0.8039216f, 0.482352942f, 0.843137264f),
                    unlockableName = "",
                    survivorIndex = SurvivorIndex.Count + 1
                };
                SurvivorAPI.SurvivorDefinitions.Insert(3, item);
            };
        }
    }
}
```