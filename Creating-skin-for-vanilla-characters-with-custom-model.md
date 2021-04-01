This guide will describe a process of creating a mod that will add a skin with a custom model into `RiskOfRain 2`.
I will not go deep into describing everything. So, before reading this you should be familiar with:

* How to create a simple mod ([boilerplate project](https://github.com/risk-of-thunder/R2Wiki/wiki/Baby's-First-Mod) | [manual project creation](https://github.com/risk-of-thunder/R2Wiki/wiki/%5BIn-depth%5D-First-mod))
* How to work in Blender.
* Unity

## WARNING
Before making a skin mod it is recommended to backup your profile. There were some cases where people's logbook was wiped out during the development process.

# Video guide
Now there is a video guide (https://youtu.be/NzrVKDw-vq4) which covers how to create a skin with a package for Unity called `RoRSkinBuilder`. This way you can make a mod without opening the visual studio and writing any code, I recommend you to check it out.

### Video and text guide differences
It's important to know that a video version is different from a text version starting from the Unity section. Video version is recommended to follow if you don't know how (or don't want) to code. Otherwise, I would recommend you to check out both for a better understanding of how it all works.

# Text guide
The code template may be obsolete. If someone wants to update it, you're welcome. Or use Unity package from video guide.

<details>
    <summary>Text guide</summary>

## Ripping assets
First of all, you need to import a character asset from the game to Blender. About how to do that you can read [here](https://github.com/KingEnderBrine/-RoR2-BlenderScripts/wiki)

## Blender
Once you've imported ripped character to Blender, you create/import the model that you want to be a skin.
For this guide, I will add skin for Commando and I will be using [model of lumberjack from TurboSquid.com](https://www.turbosquid.com/3d-models/male-character-3ds/525305).

As you can see, the model I have chosen not fit into Commando's armature

![](https://cdn.discordapp.com/attachments/706089456855154778/742381040806395954/ImportModel.jpg)

I have distorted the model a bit and changed the armature's pose because the model is in T-pose.

![](https://cdn.discordapp.com/attachments/706089456855154778/742381045990817912/MatchMeshWithArmature.jpg)

Once you've matched your model with armature you need to apply weights to mesh.
I've done automatic weights (In `Object` mode select mesh, then armature, press ctrl+p and select `With automatic weights`), because this model is simple and similar to Commando, and automatic weights were good enough for guide purposes.
You should be able to move bones in pose mode and mesh will be distorted as you like

![](https://cdn.discordapp.com/attachments/706089456855154778/742381050600357989/AppliedWeights.jpg)

## Unity
First of all, you need to use the [`2018.4.16f` version of Unity](https://download.unity3d.com/download_unity/e6e9ca02b32a/Windows64EditorInstaller/UnitySetup64-2018.4.16f1.exe), otherwise, the game will not be able to load your Assetundle.

Create a new Unity project, drag the Blender file into assets. Open the imported asset, select mesh, and press ctrl+d it will duplicate mesh into its asset, so you can build AssetBundle without excessive things from the Blender file. You can do the same thing with the material, or create new in Unity.
Should be looking something like this

![](https://cdn.discordapp.com/attachments/706089456855154778/742381037618855937/ImportIntoUnity.jpg)

Now install `AssetBundle Browser` package (In top panel: Window -> Package Manager), and open `AssetBundles` window (In top panel: Window -> AssetBundle Browser).
Select what you need for AssetBundle and drag it to the AssetBundles window, create 1 AssetBundle

![](https://cdn.discordapp.com/attachments/706089456855154778/742381029003886592/DragAndDropAssets.jpg)

Switch to the `Build` tab and press the build button. This will create AssetBundle in `{YourUnityProject}\AssetBundles\StandaloneWindows` folder.

## Visual studio
Create/[use a boilerplate](https://github.com/risk-of-thunder/R2Wiki/wiki/Baby's-First-Mod) visual studio project.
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
    <summary>Bandit (Bandit2Body)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Bandit2AccessoriesMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Bandit2ArmsMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Bandit2BodyMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Bandit2CoatMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>BanditShotgunMesh</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>5</td>
               <td>BladeMesh</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Bandit2HatMesh</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>7</td>
               <td>BanditPistolMesh</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>8</td>
               <td>SwingTrail, Distortion</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>9</td>
               <td>SwingTrail</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Captain (CaptainBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Captain</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>CaptainHat</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CaptainChestArmor</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>3</td>
               <td>CaptainCoat</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>CaptainGunArm</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>5</td>
               <td>CaptainHead</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>6</td>
               <td>CaptainUndercoat</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Commando (CommandoBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>GunMesh.001</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>SwingTrail, Distortion</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>2</td>
               <td>SwingTrail</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>GunMesh</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>SwingTrail, Distortion</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>5</td>
               <td>SwingTrail</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>6</td>
               <td>CommandoMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Acrid (CrocoBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Goo</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Goo</td>
               <td>ParticleSystemRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>CrocoMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>3</td>
               <td>CrocoSpineMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Engineer (EngiBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Distortion</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Jet</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Distortion</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Jet</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>4</td>
               <td>EngiMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>5</td>
               <td>SprintDust</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Heretic (HereticBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Mesh_HereticBandArms</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Mesh_HereticBandTorso</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Mesh_HereticBodyFeathers</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Mesh_HereticBodyNew</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>4</td>
               <td>Mesh_HereticCape</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>5</td>
               <td>Mesh_HereticClothes</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Mesh_HereticEyes</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>7</td>
               <td>Mesh_HereticFeathersLarge</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>8</td>
               <td>Mesh_HereticFeathersSmall</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>9</td>
               <td>Mesh_HereticSash</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>10</td>
               <td>Mesh_HereticTabard</td>
               <td>SkinnedMeshRenderer</td>
               <td>No</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Huntress (HuntressBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>BowString</td>
               <td>LineRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>BowMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Quad 1</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>3</td>
               <td>Quad 2</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>Flash</td>
               <td>ParticleSystemRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>5</td>
               <td>Quad Cluster 1</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Quad Cluster 2</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>7</td>
               <td>Quad Cluster 3</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>8</td>
               <td>Quad Cluster 4</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>9</td>
               <td>Quad Cluster 5</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>10</td>
               <td>HuntressMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>11</td>
               <td>HuntressScarfMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Loader (LoaderBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>LoaderMechMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>PilotFemaleFoldedOverJumpsuit</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>PilotFemaleMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Artificer (MageBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>Jets, Right</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>Jets, Left</td>
               <td>MeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>Fire</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>JetsL</td>
               <td>MeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>4</td>
               <td>JetsR</td>
               <td>MeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>5</td>
               <td>FireRing</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>6</td>
               <td>MageCapeMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>7</td>
               <td>MageMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>Mercenary (MercBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>ContractingEnergy</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>1</td>
               <td>FireEmission</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>2</td>
               <td>BrightRing</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>MercMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>MercSwordMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>MUL-T (ToolbotBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>GenericFootstepDust</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>1</td>
               <td>SparkEmitter</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>2</td>
               <td>GenericFootstepDust</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>3</td>
               <td>SparkEmitter</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>4</td>
               <td>RebarMesh</td>
               <td>MeshRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>5</td>
               <td>ToolbotMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
       </tbody>
   </table>
</details>
<details>
    <summary>REX (TreebotBody)</summary>
    <table>
       <thead>
           <tr>
               <th>Renderer index</th>
               <th>Renderer object name</th>
               <th>Renderer type</th>
               <th>Exists in display model</th>
           </tr>
       </thead>
       <tbody
           <tr>
               <td>0</td>
               <td>TreebotBotMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>1</td>
               <td>TreebotFlowerMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>2</td>
               <td>TreebotLeafletMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>3</td>
               <td>TreebotRootMesh</td>
               <td>SkinnedMeshRenderer</td>
               <td>Yes</td>
           </tr>
           <tr>
               <td>4</td>
               <td>Debris</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>5</td>
               <td>Dust</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
           </tr>
           <tr>
               <td>6</td>
               <td>Roots</td>
               <td>ParticleSystemRenderer</td>
               <td>No</td>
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
<details>
    <summary>Bandit Pre-aniversary (BanditBody)</summary>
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
               <td>BanditPistolMeshHip</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>1</td>
               <td>BanditShotgunMesh</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>2</td>
               <td>BanditPistolMeshHand</td>
               <td>MeshRenderer</td>
           </tr>
           <tr>
               <td>3</td>
               <td>BanditCoatMesh</td>
               <td>SkinnedMeshRenderer</td>
           </tr>
           <tr>
               <td>4</td>
               <td>BanditMesh</td>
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

//Change `SkinTest` to your project name
namespace SkinTest
{
    //Marks mod as client-side
    [NetworkCompatibility(CompatibilityLevel.NoNeedForSync)]
    //Requests `R2API` submodules
    [R2APISubmoduleDependency(nameof(PrefabAPI), nameof(LoadoutAPI), nameof(SurvivorAPI), nameof(ResourcesAPI), nameof(LanguageAPI))]
    //Adds dependency to `R2API`
    [BepInDependency("com.bepis.r2api")]
    //Definition of a mod
    [BepInPlugin(
        //The GUID should be a unique ID for this plugin, which is human readable (as it is used in places like the config). Java package notation is commonly used, which is "com.[your name here].[your plugin name here]"
        "com.MyName.IHerebyGrantPermissionToDeprecateMyModFromThunderstoreBecauseIHaveNotChangedTheName",
        //The name is the name of the plugin that's displayed on load
        "IHerebyGrantPermissionToDeprecateMyModFromThunderstoreBecauseIHaveNotChangedTheName",
        //The version number just specifies what version the plugin is.
        "1.0.0")]

    //Rename `SkinTest` to match your .cs file name
    public class SkinTest : BaseUnityPlugin
    {
        private void Awake()
        {
            //Loading AssetBundle with a model. String value is "{ProjectName}.{AssetBundleFileName}"
            using (var assetStream = Assembly.GetExecutingAssembly().GetManifestResourceStream("SkinTest.lumberjackskin"))
            {
                var MainAssetBundle = AssetBundle.LoadFromStream(assetStream);
                //This string value will be used as a part of resource path. Replace `@SkinTest` with your name prefferably it should be `@{mod name}`
                ResourcesAPI.AddProvider(new AssetBundleResourcesProvider("@SkinTest", MainAssetBundle));
            }

            //Adding our skill after all characters were loaded
            On.RoR2.SurvivorCatalog.Init += (orig) =>
            {
                orig();

                AddLumberJackSkin();
            };

            //Adding language token, so every time game sees `LUMBERJACK_SKIN` it will be replaced with `Lumberjack`
            //You can also use `LanguageAPI.Add("TOKEN", "Value", "Language")` to add localization for specific language
            //For example `LanguageAPI.Add("LUMBERJACK_SKIN", "Дровосек", "RU")`
            LanguageAPI.Add("LUMBERJACK_SKIN", "Lumberjack");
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
                //Icon for your skin in the game, it can be any image, or you can use `LoadoutAPI.CreateSkinIcon` to easily create an icon that looks similar to the icons in the game.
                Icon = LoadoutAPI.CreateSkinIcon(Color.black, Color.white, new Color(0.5F, 0.3F, 0), Color.white),
                //Replace `LumberJackCommando` with your skin name that can be used to access it through the code
                Name = "LumberJackCommando",
                //Replace `LUMBERJACK_SKIN` with your token
                NameToken = "LUMBERJACK_SKIN",
                RootObject = mdl,
                //Defining skins that will be applyed before our.
                //Default skin index - 0, Monsoon skin index - 1
                //Or you can use `BaseSkins = Array.Empty<SkinDef>(),` if you don't want to add base skin
                //Because we will replace only Commando mesh, but not his pistols we have to use base skin.
                BaseSkins = new SkinDef[] { skinController.skins[0] },
                //Name of achievement after which skin will be unlocked
                //Leave that field empty if you want skin to be always available 
                UnlockableName = "",
                //This is used to disable/enable some gameobjects in body prefab.
                GameObjectActivations = new SkinDef.GameObjectActivation[0],
                //This is used to define which material should be used on a specific renderer.
                //Only one material per renderer(mesh) is can be used
                RendererInfos = new CharacterModel.RendererInfo[]
                {
                    //To add another material replacement simply copy past this block right after and add `,` after the first one.
                    new CharacterModel.RendererInfo
                    {
                        //Loading material from AssetBundle replace "@SkinTest:Assets/Resources/matLumberJack.mat" with your value.
                        //It should be in this format `{provider name}:{path to asset in unity}`
                        //To get path to asset you can right click on your asset in Unity and select `Copy path` option
                        defaultMaterial = Resources.Load<Material>("@SkinTest:Assets/Resources/matLumberJack.mat"),
                        //Should mesh cast shadows
                        defaultShadowCastingMode = UnityEngine.Rendering.ShadowCastingMode.On,
                        //Should mesh be ignored by overlays. For example shield outline from `Personal Shield Generator`
                        ignoreOverlays = false,
                        //Which renderer(mesh) to replace.
                        //Index you need can be found here: https://github.com/risk-of-thunder/R2Wiki/wiki/Creating-skin-for-vanilla-characters-with-custom-model#renderers
                        renderer = renderers[2]
                    }
                },
                //This is used to define which mesh should be used on a specific renderer.
                MeshReplacements = new SkinDef.MeshReplacement[]
                {
                    //To add another mesh replacement simply copy past this block right after and add `,` after the first one.
                    new SkinDef.MeshReplacement
                    {
                        //Loading mesh from AssetBundle look at material replacement commentary to learn about how value should be changed.
                        mesh = Resources.Load<Mesh>("@SkinTest:Assets/Resources/LumberJack.mesh"),
                        //Index you need can be found here: https://github.com/risk-of-thunder/R2Wiki/wiki/Creating-skin-for-vanilla-characters-with-custom-model#renderers
                        renderer = renderers[2]
                    }
                },
                //You probably don't need to touch this line
                ProjectileGhostReplacements = new SkinDef.ProjectileGhostReplacement[0],
                //This is used to add skins for minions e.g. EngiTurrets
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
</details>