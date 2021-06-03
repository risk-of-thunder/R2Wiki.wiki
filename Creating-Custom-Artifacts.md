# Creating Custom Artifacts
Artifacts ingame can be useful for giving your RoR2 run a bit of a twist, this guide walks you through creating an Artifact for your mod.

While there are certainly a number of ways to create Artifacts, this guide uses KomradeSpectre's [ItemModCreationBoilerplate](https://github.com/KomradeSpectre/ItemModCreationBoilerplate) as a base for creating the Artifact. more methods for creating custom Artifacts may come in the future...

## Artifact creation using ItemModCreationBoilerplate
In Komrade's ItemModCreationBoilerplate, an artifact is composed of 2 key classes, the [ArtifactBase](https://github.com/KomradeSpectre/ItemModCreationBoilerplate/blob/master/ItemModCreationBoilerplate/Artifact/ArtifactBase.cs) and the [Artifact](https://github.com/KomradeSpectre/ItemModCreationBoilerplate/blob/master/ItemModCreationBoilerplate/Artifact/ExampleArtifact.cs) class itself. We will first walk thru ArtifactBase. Keep in mind that you need to have R2API in your references for this to work properly.

### Artifact Base

    using BepInEx.Configuration;
	using R2API;
	using RoR2;
	using System;
	using System.Collections.Generic;
	using System.Text;
	using UnityEngine;
	namespace YourNamespaceHere
	{
		public abstract class ArtifactBase
		{
			public abstract string ArtifactName { get; }
			public abstract string ArtifactLangTokenName { get; }
			public abstract string ArtifactDescription { get; }
			public abstract Sprite ArtifactEnabledIcon { get; }
			public abstract Sprite ArtifactDisabledIcon { get; }
			public ArtifactDef ArtifactDef;
			public bool ArtifactEnabled => RunArtifactManager.instance.IsArtifactEnabled(ArtifactDef);
			public abstract void Init(ConfigFile config);
			protected void CreateLang()
			{
				LanguageAPI.Add("ARTIFACT_" + ArtifactLangTokenName + "_NAME", ArtifactName);
				LanguageAPI.Add("ARTIFACT_" + ArtifactLangTokenName + "_DESCRIPTION", ArtifactDescription);
			}
			protected void CreateArtifact()
			{
				ArtifactDef = ScriptableObject.CreateInstance<ArtifactDef>();
				ArtifactDef.cachedName = "ARTIFACT_" + ArtifactLangTokenName;
				ArtifactDef.nameToken = "ARTIFACT_" + ArtifactLangTokenName + "_NAME";
				ArtifactDef.descriptionToken = "ARTIFACT_" + ArtifactLangTokenName + "_DESCRIPTION";
				ArtifactDef.smallIconSelectedSprite = ArtifactEnabledIcon;
				ArtifactDef.smallIconDeselectedSprite = ArtifactDisabledIcon;
				ArtifactAPI.Add(ArtifactDef);
			}
			public abstract void Hooks();
		}
	}

Since this class is an **Abstract** class, it only works as a base. as such, just copy and paste this code snippet into an empty class file and create your artifact in another class that inherits from ArtifactBase.
Bellow is a detailed walkthrough on each variable and the methods.

ArtifactName: The name of your Artifact.
ArtifactLangTokenName: The lang token of your Artifact.
ArtifactDescription: The Description of the Artifact when you hover over it.
ArtifactEnabled: the icon of your Artifact when its enabled.
ArtifactDisabled: the icon of your Artifact when its disabled.
ArtifactDef: Your Artifact Def, Basically how the game identifies your Artifact.
ArtifactEnabled: A bool that can be used to check if the run has your artifact enabled. Which is the backbone for making your Artifact do stuff.

CreateLang(): Method that creates the lang tokens of your Artifact
CreateArtifact(): Method that finishes the creation of your Artifact and Registers it to the game using ArtifactAPI.
Hooks(): The hooks your artifact uses.

Once you finish copying and Parting ArtifactBase, all thats left to do is create the class where you will fill in the information and the logic behind your Artifact. for this, we will take a look at ItemModCreationBoilerplate's [ExampleArtifact](https://github.com/KomradeSpectre/ItemModCreationBoilerplate/blob/master/ItemModCreationBoilerplate/Artifact/ExampleArtifact.cs)

### ExampleArtifact

    using BepInEx.Configuration;
	using System;
	using System.Collections.Generic;
	using System.Text;
	using UnityEngine;
	using UnityEngine.Networking;
	using RoR2;
	using static YourNameSpaceHere.BaseUnityPluginInheritedClass;
	namespace YourNameSpaceHere
	{
		class ExampleArtifact : ArtifactBase
		{
			public static ConfigEntry<int> TimesToPrintMessageOnStart;
			public override string ArtifactName => "Artifact of Example";
			public override string ArtifactLangTokenName => "ARTIFACT_OF_EXAMPLE";
			public override string ArtifactDescription => "When enabled, print a message to the chat at the start of the run.";
			public override Sprite ArtifactEnabledIcon => MainAssets.LoadAsset<Sprite>("ExampleArtifactEnabledIcon.png");
			public override Sprite ArtifactDisabledIcon => MainAssets.LoadAsset<Sprite>("ExampleArtifactDisabledIcon.png");
			public override void Init(ConfigFile config)
			{
				CreateConfig(config);
				CreateLang();
				CreateArtifact();
				Hooks();
			}
			private void CreateConfig(ConfigFile config)
			{
				TimesToPrintMessageOnStart = config.Bind<int>("Artifact: " + ArtifactName, "Times to Print Message in Chat", 5, "How many times should a message be printed to the chat on run start?");
			}
			public override void Hooks()
			{
				Run.onRunStartGlobal += PrintMessageToChat;
			}
			private void PrintMessageToChat(Run run)
			{
				if(NetworkServer.active && ArtifactEnabled)
				{
					for(int i = 0; i < TimesToPrintMessageOnStart.Value; i++)
					{
						Chat.AddMessage("Example Artifact has been Enabled.");
					}
				}
			}
		}
	}

Copy and paste the code snippet above and replace the values with that your Artifact needs.
Keep in mind that for your ArtifactEnabled and Disabled icons you'll need to create an assetbundle for it, Assetbundles are outside of this tutorial's scope, but there is a wiki entry for them [here](https://github.com/KomradeSpectre/AetheriumMod/blob/rewrite-master/Tutorials/Item%20Mod%20Creation.md#creating-an-asset-bundle)

The final step of the process is Initializing your artifact, for this, ItemModCreationBoilerplate has its own code that we can use for initializing the Artifact. the code can be found [here](https://github.com/KomradeSpectre/ItemModCreationBoilerplate/blob/master/ItemModCreationBoilerplate/Main.cs)

### Artifact Initialization.

You need to add this List to your main class first.

    public  List<ArtifactBase> Artifacts  =  new  List<ArtifactBase>();

The following snippet code goes in your Awake method in your BaseUnityPlugin inherited class.

    var ArtifactTypes = Assembly.GetExecutingAssembly().GetTypes().Where(type => !type.IsAbstract && type.IsSubclassOf(typeof(ArtifactBase)));
	foreach (var artifactType in ArtifactTypes)
	{
		ArtifactBase artifact = (ArtifactBase)Activator.CreateInstance(artifactType);
		if (ValidateArtifact(artifact, Artifacts))
		{
			artifact.Init(Config);
		}
	}

The following method helps initializing the Artifact. this goes outside of your Awake method but still inside your BaseUnityPlugin inherited class.

    public bool ValidateArtifact(ArtifactBase artifact, List<ArtifactBase> artifactList)
	{
		var enabled = Config.Bind<bool>("Artifact: " + artifact.ArtifactName, "Enable Artifact?", true, "Should this artifact appear for selection?").Value;
		if (enabled)
		{
			artifactList.Add(artifact);
		}
		return enabled;
	}

## Artifact Creation using Thunderkit
Coming Soon...