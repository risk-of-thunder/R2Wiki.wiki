This page contains all current knowledge about creating new skills for the game.

**Why**
To enable modders of not having to hook existing skills and allow the installation of unlimited amount of Skill mods for new characters Instead of being limited by existing skills not in use.

**How**
***
This walk-through assumes you know how to make a mod and implement it using BepInEx, if not goto [[In depth] First mod](https://github.com/risk-of-thunder/R2Wiki/wiki/%5BIn-depth%5D-First-mod)

### Step 1: Preparation Code
To begin your mod, copy and paste the below, substituting for your own names where suitable.
```cs
using BepInEx;
using R2API;
using RoR2;
using System;
using System.Reflection;
using UnityEngine;

namespace name
{
    [R2APISubmoduleDependency("SkillAPI")]
    [R2APISubmoduleDependency("EntityAPI")]
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin("com.new.skill", "newskill", "1.0.0")]
    public class BanditMod : BaseUnityPlugin
    {

//If you have created your own entitystate, do this:
//SkillAPI.AddSkill(typeof(MYENTITYSTATEHERE));
        public void Awake()
        {
                SkillDef mySkillDef = ScriptableObject.CreateInstance<SkillDef>();
                mySkillDef.activationState = new SerializableEntityStateType(typeof(MYENTITYSTATEHERE));
                mySkillDef.activationStateMachineName = "Weapon";
                mySkillDef.baseMaxStock = 1;
                mySkillDef.baseRechargeInterval = 0f;
                mySkillDef.beginSkillCooldownOnSkillEnd = true;
                mySkillDef.canceledFromSprinting = true;
                mySkillDef.fullRestockOnAssign = true;
                mySkillDef.interruptPriority = InterruptPriority.Any;
                mySkillDef.isBullets = true;
                mySkillDef.isCombatSkill = false;
                mySkillDef.mustKeyPress = false;
                mySkillDef.noSprint = true;
                mySkillDef.rechargeStock = 1;
                mySkillDef.requiredStock = 1;
                mySkillDef.shootDelay = 0.5f;
                mySkillDef.stockToConsume = 1;
                //mySkillDef.icon = Resources.Load<Sprite>()
                mySkillDef.skillDescriptionToken = "My description";
                mySkillDef.skillName = "MYMODNAME_MYSKILLNAME_MYSKILLSLOT";
                mySkillDef.skillNameToken = "";

                SkillAPI.AddSkillDef(mySkillDef);

//Note; if your character does not originally have a skill family for this, use the following:
                //component.special = gameObject.AddComponent<GenericSkill>();
                //SkillFamily newFamily = ScriptableObject.CreateInstance<SkillFamily>();
                //SkillAPI.AddSkillFamily(newFamily);
                //component.special.SetFieldValue("_skillFamily", newFamily);
                //SkillFamily skillFamily = component.special.skillFamily;

                GameObject gameObject = myCharacter;
                SkillLocator component = gameObject.GetComponent<SkillLocator>();
//Note; you can change component.primary to component.secondary , component.utility and component.special
                SkillFamily skillFamily = component.primary.skillFamily;

                Array.Resize(ref skillFamily.variants, skillFamily.variants.Length + 1);

                skillFamily.variants[skillFamily.variants.Length - 1] = new SkillFamily.Variant
                {
                    skillDef = mySkillDef,
                    unlockableName = "",
                    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)

                };

//Note, if you would like to replace the skill, or are adding a brand new skill family, change skillFamily.variants[skillFamily.variants.Length - 1] to
skillFamily.variants[0]


        }
    }
}
```

### Step 2: Creating a new skill
To create a new skill it needs to be inside a `public class` with an base class being `BaseState`, for this it must have `using RoR2`. The namespace of this class **must** begin with `EntityStates.`. As in this walkthrough we are creating a skill for Bandit we name it `EntityStates.Bandit`.

Each skill class **must** contain a `OnEnter()`, `OnExit()`, `FixedUpdate()`, and a `GetMinimumInterruptPriority()` with each being a `public override` and each returning a `void` except `GetMinimumInterruptPriority()` which needs to return a `InterruptPriority`.

`OnEnter()` **needs** to begin with `base.OnEnter()` after that you can add any code you like to the function an example being `Chat.AddMessage("IT'S ALIVE")` which shows "IT'S ALIVE" when it's called.

`OnExit()` **needs** to end with `base.OnExit()` and before that you can add any code you like. In this walkthrough we add `SmallHop(characterMotor, 1f)` which sends the user into the air at a speed of 1 (small jump).

`FixedUpdate()` **needs** to begin with `base.FixedUpdate` and needs to contain a part of the code which checks if the function can end. Almost all function in the game have:
```cs
if (fixedAge >= this.totalDuration && isAuthority)
{
    outer.SetNextStateToMain();
    return;
}
```
This requires a variable in the skill `float totalDuration`. In this example we set it to 10f.

`GetMinimumInterruptPriority()` controls which skills get a priority over others. When a skill is called if it has the same or higher priority it calls `OnExit()` in the canceled skill function and calls its own `OnEnter()`. Skills with lower priority do nothing while the skill is running. `GetMinimumInterruptPriority()` **needs** to contain `return InterruptPriority.yourpriority;`

Our example turns into:
```cs
using RoR2;

namespace EntityStates.Bandit
{
    public class example: BaseState
    {
        public override void OnEnter()
        {
            base.OnEnter();
            Chat.AddMessage("IT'S ALIVE");
        }

        public override void OnExit()
        {
            SmallHop(characterMotor, 1f);
            base.OnExit();
        }
        
        public override void FixedUpdate()
        {
            base.FixedUpdate();
            if (fixedAge >= this.totalDuration && isAuthority)
            {
                outer.SetNextStateToMain();
                return;
            }
        }
        
        public override InterruptPriority GetMinimumInterruptPriority()
        {
            return InterruptPriority.Any;
        }
        
        private float totalDuration = 10f;
    }
}
```

### Step 3: Giving the skill to the character
To give the skill you just made to the character you need to load the BodyPrefab and give his skillslot the activationstate of your new skill. As the game normally only allows vanilla skills to be loaded we need to get use a workaround. All this needs to be placed before the `Insert()` of the survivor in the `Awake()`. The code for all this is:
```cs
int bodyIndex = BodyCatalog.FindBodyIndex("BanditBody");
SkillLocator skillLocator = BodyCatalog.GetBodyPrefab(bodyIndex).GetComponent<SkillLocator>();
RoR2.Skills.SkillFamily skillFamily = skillLocator.utility.skillFamily;
RoR2.Skills.SkillDef defaultSkill = skillFamily.variants[skillFamily.defaultVariantIndex].skillDef;
defaultSkill.activationState = new SerializableEntityStateType(typeof(EntityStates.Bandit.example)); // Giving it our EntityState we made
object box = defaultSkill.activationState;
var field = typeof(SerializableEntityStateType)?.GetField("_typeName",
	BindingFlags.NonPublic | BindingFlags.Instance);
field?.SetValue(box, typeof(EntityStates.Bandit.example)?.AssemblyQualifiedName);
defaultSkill.activationState = (SerializableEntityStateType) box;
```
### Example

Our code ends up as:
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
                int bodyIndex = BodyCatalog.FindBodyIndex("BanditBody");
                SkillLocator skillLocator = BodyCatalog.GetBodyPrefab(bodyIndex).GetComponent<SkillLocator>();
                RoR2.Skills.SkillFamily skillFamily = skillLocator.utility.skillFamily;
                RoR2.Skills.SkillDef defaultSkill = skillFamily.variants[skillFamily.defaultVariantIndex].skillDef;
                defaultSkill.activationState = new SerializableEntityStateType(typeof(EntityStates.Bandit.example)); // Giving it 
                our EntityState we made
                object box = defaultSkill.activationState;
                var field = typeof(SerializableEntityStateType)?.GetField("_typeName",
				BindingFlags.NonPublic | BindingFlags.Instance);
                field?.SetValue(box, typeMageWeapon?.AssemblyQualifiedName);
                defaultSkill.activationState = (SerializableEntityStateType) box;
                SurvivorAPI.SurvivorDefinitions.Insert(3, item);
            };
        }
    }

}

namespace EntityStates.Bandit
{
    public class example: BaseState
    {
        public override void OnEnter()
        {
            base.OnEnter();
            Chat.AddMessage("IT'S ALIVE");
        }

        public override void OnExit()
        {
            SmallHop(characterMotor, 100f);
            base.OnExit();
        }
        
        public override void FixedUpdate()
        {
            base.FixedUpdate();
            if (fixedAge >= this.totalDuration && isAuthority)
            {
                outer.SetNextStateToMain();
                return;
            }
        }
        
        public override InterruptPriority GetMinimumInterruptPriority()
        {
            return InterruptPriority.Any;
        }
        
        private float totalDuration = 10f;
    }
}
```
### Result

If everything went as it should you should now have a Bandit ingame with an utility that says "IT'S ALIVE" and after 10 seconds OR another skill usage the character should make a small hop.

## Adding skills to Characters

To add a skill to a character with less than 4 skills (like Lemurian or Drone) you have to add a new blank GenericSkill to its body prefab, edit it so it actually does something, then assign the skill to a new skill slot

The AI won't use the skill because it doesn't have skill drivers for the slots that would usually be empty. It may be possible to write your own skill driver for this slot.

**An example:**

```chsarp
var lemurianBody = BodyCatalog.FindBodyPrefab("LemurianBody");
var lemurianSkillLocator = lemurianBody.GetComponent<SkillLocator>();
var newSkill = lemurianBody.AddComponent<GenericSkill>();

newSkill.skillName = "Dash";
newSkill.baseRechargeInterval = 5f;
newSkill.baseMaxStock = 1;
newSkill.rechargeStock = 1;
newSkill.isBullets = false;
newSkill.shootDelay = 0.3f;
newSkill.beginSkillCooldownOnSkillEnd = false;
newSkill.stateMachine = lemurianSkillLocator.primary.stateMachine;
newSkill.activationState = new SerializableEntityStateType(typeof(EntityStates.Commando.DodgeState));
newSkill.interruptPriority = InterruptPriority.Skill;
newSkill.isCombatSkill = true;
newSkill.noSprint = false;
newSkill.canceledFromSprinting = false;
newSkill.mustKeyPress = false;
newSkill.requiredStock = 1;
newSkill.stockToConsume = 1;
newSkill.hasExecutedSuccessfully = false;
 
lemurianSkillLocator.utility = newSkill;
```

