## Description
This guide will describe a process of creating a mod that will add a skin with a custom model into `RiskOfRain 2`.
I will not go deep into describing everything. So, before reading this you should be familiar with:

* [How to create simple mod](https://github.com/risk-of-thunder/R2Wiki/wiki/Baby's-First-Mod)
* How to work in Blender.
* Unity

## Ripping assets
First of all, you need to import a character asset from the game to Blender. About how to do that you can read [here](https://github.com/KingEnderBrine/-RoR2-BlenderScripts/wiki)

## Blender
Once you've imported ripped character to Blender, you create/import the model that you want to be a skin.
For this guide, I will add skin for Commando and I will be using [model of lumberjack from TurboSquid.com](https://www.turbosquid.com/3d-models/male-character-3ds/525305).

As you can see, the model I have chosen not fit into Commando's armature

![](https://cdn.discordapp.com/attachments/706089456855154778/742381040806395954/ImportModel.jpg)

I have distorted the model a bit and changed armature's pose because the model is in T-pose.

![](https://cdn.discordapp.com/attachments/706089456855154778/742381045990817912/MatchMeshWithArmature.jpg)

Once you've matched your model with armature you need to apply weights to mesh.
I've done automatic weights (In `Object` mode select mesh, then armature, press ctrl+p and select `With automatic weights`), because this model is simple and similar to Commando, and automatic weights were good enough for guide purposes.
You should be able to move bones in pose mode and mesh will be distorted as you like

![](https://cdn.discordapp.com/attachments/706089456855154778/742381050600357989/AppliedWeights.jpg)

## Unity
Create a new Unity project, drag Blender file into assets. Open imported asset, select mesh, and press ctrl+d it will duplicate mesh into its own asset, so you can build AssetBundle without excessive things from blender file. You can do the same thing with the material, or create new in Unity.
Should be looking something like this

![](https://cdn.discordapp.com/attachments/706089456855154778/742381037618855937/ImportIntoUnity.jpg)

Now enable `AssetBundle Browser` package, and open `AssetBundles` window (In top panel: Window -> AssetBundle Browser).
Select what you need for AssetBundle and drag it to AssetBundles window, create 1 AssetBundle

![](https://cdn.discordapp.com/attachments/706089456855154778/742381029003886592/DragAndDropAssets.jpg)

Switch to the `Build` tab and press the build button. This will create AssetBundle in `{YourUnityProject}\AssetBundles\StandaloneWindows` folder.

## Visual studio
Create/use a boilerplate project.
Drag and drop your AssetBundle file into the project.

![](https://cdn.discordapp.com/attachments/706089456855154778/742381035773231184/ImportAssetBundle.jpg)

Then select this file and set `Build Action` property to `Embedded resource`

![](https://cdn.discordapp.com/attachments/706089456855154778/742381030589071420/EmbeddedResource.jpg)

I will provide the code snippet for how to add the skin with some commentaries.

# Renderers
In the example code, there is an array of renderers. Here are the tables for vanilla survivors with mesh names and renderer indices.
<details>
    <summary>Survivor tables</summary>
<details>
    <summary>Commando</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>GunMesh.001</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>GunMesh</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CommandoMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Engi</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Distortion</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Jet</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Distortion</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Jet</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>EngiMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>SprintDust</td>
               <td>ParticleSystemRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Huntress</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>BowString</td>
               <td>LineRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>BowMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Quad 1</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Quad 2</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>Flash</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>Quad Cluster 1</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Quad Cluster 2</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>7</td>
               <td>Quad Cluster 3</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>8</td>
               <td>Quad Cluster 4</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>9</td>
               <td>Quad Cluster 5</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>10</td>
               <td>HuntressMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>11</td>
               <td>HuntressScarfMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Mage</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Jets, Right</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Jets, Left</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Fire</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>JetsL</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>JetsR</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>FireRing</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>6</td>
               <td>MageCapeMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>7</td>
               <td>MageMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Merc</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>ContractingEnergy</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>FireEmission</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>BrightRing</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>MercMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>MercSwordMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Toolbot</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>GenericFootstepDust</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>SparkEmitter</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>GenericFootstepDust</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>SparkEmitter</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>RebarMesh</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>ToolbotMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Treebot</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>TreebotBotMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>TreebotFlowerMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>TreebotLeafletMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>TreebotRootMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>Debris</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>Dust</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Roots</td>
               <td>ParticleSystemRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Loader</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>LoaderMechMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>PilotFemaleFoldedOverJumpsuit</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>PilotFemaleMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Croco</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Goo</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Goo</td>
               <td>ParticleSystemRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CrocoMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>CrocoSpineMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Captain</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Captain</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>CaptainHat</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CaptainChestArmor</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>CaptainCoat</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>CaptainGunArm</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>5</td>
               <td>CaptainHead</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>6</td>
               <td>CaptainUndercoat</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>CommandoCopy</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>GunMesh.001</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>GunMesh</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CommandoMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>EngiTurret (both variants)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>EngiTurretMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
       </tbody>
   </table>
</details>
</details>

# Example code

```
using BepInEx;
using R2API;
using R2API.Utils;
using RoR2;
using System;
using System.Reflection;
using UnityEngine;

namespace SkinTest
{
    [R2APISubmoduleDependency(nameof(PrefabAPI), nameof(LoadoutAPI), nameof(SurvivorAPI), nameof(ResourcesAPI))]
    [BepInDependency("com.bepis.r2api")]
    [BepInPlugin(
        //The GUID should be a unique ID for this plugin, which is human readable (as it is used in places like the config). Java package notation is commonly used, which is "com.[your name here].[your plugin name here]"
        "com.MyName.IHerebyGrantPermissionToDeprecateMyModFromThunderstoreBecauseIHaveNotChangedTheName",
        //The name is the name of the plugin that's displayed on load
        "IHerebyGrantPermissionToDeprecateMyModFromThunderstoreBecauseIHaveNotChangedTheName",
        //The version number just specifies what version the plugin is.
        "1.0.0")]

    public class SkinTest : BaseUnityPlugin
    {
        private void Awake()
        {
            //Loading AssetBundle with a model. String value is "{ProjectName}.{AssetBundleFileName}"
            using (var assetStream = Assembly.GetExecutingAssembly().GetManifestResourceStream("SkinTest.lumberjackskin"))
            {
                var MainAssetBundle = AssetBundle.LoadFromStream(assetStream);
                //This string value will be used as a part of resource path. Prefferably it shoudl be mod name
                ResourcesAPI.AddProvider(new AssetBundleResourcesProvider("@SkinTest", MainAssetBundle));
            }

            //Adding our skill after all characters were loaded
            On.RoR2.SurvivorCatalog.Init += (orig) =>
            {
                orig();

                AddLumberJackSkin();
            };
        }

        private void AddLumberJackSkin()
        {
            //Getting character's prefab
            var survivorDef = SurvivorCatalog.GetSurvivorDef(SurvivorIndex.Commando);
            var bodyPrefab = survivorDef.bodyPrefab;

            //Getting necessary components
            var renderers = bodyPrefab.GetComponentsInChildren<Renderer>(true);            
            var skinController = bodyPrefab.GetComponentInChildren<ModelSkinController>();
            var mdl = skinController.gameObject;

            var skin = new LoadoutAPI.SkinDefInfo
            {
                Icon = LoadoutAPI.CreateSkinIcon(Color.black, Color.white, new Color(0.5F, 0.3F, 0), Color.white),
                Name = "LumberJackCommando",
                NameToken = "LUMBERJACK_SKIN",
                RootObject = mdl,
                //Defining skins that will be applyed before our.
                //Because we will replace only Commando mesh, but not his pistols we have to use base skin.
                BaseSkins = new SkinDef[] { skinController.skins[0] },
                UnlockableName = "",
                GameObjectActivations = new SkinDef.GameObjectActivation[0],
                //Here we define that Commando mesh will use our material, also other materials can be replaced.
                RendererInfos = new CharacterModel.RendererInfo[]
                {
                    new CharacterModel.RendererInfo
                    {
                        defaultMaterial = Resources.Load<Material>("@SkinTest:Assets/Resources/matLumberJack.mat"),
                        defaultShadowCastingMode = UnityEngine.Rendering.ShadowCastingMode.On,
                        ignoreOverlays = false,
                        renderer = renderers[2]
                    }
                },
                //Here we define that Commando mesh will be replaced by our mesh, also other meshes can be replaced.
                MeshReplacements = new SkinDef.MeshReplacement[]
                {
                    new SkinDef.MeshReplacement
                    {
                        mesh = Resources.Load<Mesh>("@SkinTest:Assets/Resources/LumberJack.mesh"),
                        renderer = renderers[2]
                    }
                },
                ProjectileGhostReplacements = new SkinDef.ProjectileGhostReplacement[0],
                MinionSkinReplacements = new SkinDef.MinionSkinReplacement[0]
            };

            //Adding new skin to a character's skin controller
            Array.Resize(ref skinController.skins, skinController.skins.Length + 1);
            skinController.skins[skinController.skins.Length - 1] = LoadoutAPI.CreateNewSkinDef(skin);

            //Adding new skin into BodyCatalog
            var skinsField = Reflection.GetFieldValue<SkinDef[][]>(typeof(BodyCatalog), "skins");
            skinsField[BodyCatalog.FindBodyIndex(bodyPrefab)] = skinController.skins;
            Reflection.SetFieldValue(typeof(BodyCatalog), "skins", skinsField);
        }
    }
}
```

## Result

![](https://cdn.discordapp.com/attachments/706089456855154778/742381034691231775/EndResult.jpg)

You can check out how it looks in motion: https://youtu.be/N5WPOxIErI0
