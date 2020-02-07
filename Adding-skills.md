This page contains all current knowledge about creating new skills for the game.

**Why**
To enable modders to not have to hook existing skills and allow the addition of an unlimited amount of skills for new characters.

**How**
***
This walk-through assumes you know how to make a mod and implement it using BepInEx, if not go to [[In depth] First mod](https://github.com/risk-of-thunder/R2Wiki/wiki/%5BIn-depth%5D-First-mod)

### Step 1: Preparation Code
To begin your mod, copy and paste the below, substituting for your own names where suitable.
```cs
using BepInEx;
using EntityStates;
using R2API;
using R2API.Utils;
using RoR2;
using RoR2.Skills;
using UnityEngine;

namespace MyNameSpace
{
    [R2APISubmoduleDependency(new string[]
    {
        "LoadoutAPI",
    })]
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin("com.MyName.MyModName", "MyModName", "1.0.0")]
    public class BanditMod : BaseUnityPlugin
    {
        public void Awake()
        {
            GameObject gameObject = myCharacter;
            //myCharacter should either be Resources.Load<GameObject>("prefabs/characterbodies/BanditBody"); or BodyCatalog.FindBodyIndex("BanditBody");
            //Example: GameObject gameObject = Resources.Load<GameObject>("prefabs/characterbodies/BanditBody");
            SurvivorDef item = new SurvivorDef
            {
                //We're finding the body prefab here,
                bodyPrefab = gameObject,
                //Description
                descriptionToken = "im bandit",
                //Display 
                displayPrefab = Resources.Load<GameObject>("Prefabs/Characters/BanditDisplay"),
                //Color on select screen
                primaryColor = new Color(0.8039216f, 0.482352942f, 0.843137264f),
                //Unlockable name
                unlockableName = "",
            };
            SurvivorAPI.AddSurvivor(item);

            //If you're confused about the language tokens, they're the proper way to add skill names and descriptions.
            R2API.AssetPlus.Languages.AddToken("CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME", "The name of this skill");
            R2API.AssetPlus.Languages.AddToken("CHARACTERNAME_SKILLSLOT_SKILLNAME_DESCRIPTION", "The description of this skill.");

            SkillDef mySkillDef = ScriptableObject.CreateInstance<SkillDef>();
            mySkillDef.activationState = new SerializableEntityStateType(typeof(EntityStates.Example));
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
            mySkillDef.icon = Resources.Load<Sprite>("NotAnActualPath");
            mySkillDef.skillDescriptionToken = "CHARACTERNAME_SKILLSLOT_SKILLNAME_DESCRIPTION";
            mySkillDef.skillName = "CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME";
            mySkillDef.skillNameToken = "CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME";

            LoadoutAPI.AddSkillDef(mySkillDef);
            //This adds our skilldef. If you don't do this, the skill will not work.

            //Note; if your character does not originally have a skill family for this, use the following:
            //component.special = gameObject.AddComponent<GenericSkill>();
            //SkillFamily newFamily = ScriptableObject.CreateInstance<SkillFamily>();
            //SkillAPI.AddSkillFamily(newFamily);
            //component.special.SetFieldValue("_skillFamily", newFamily);
            //SkillFamily skillFamily = component.special.skillFamily;


            SkillLocator component = gameObject.GetComponent<SkillLocator>();
            //Note; you can change component.primary to component.secondary , component.utility and component.special
            SkillFamily skillFamily = component.primary.skillFamily;

            //If this is an alternate skill, copy this code and remove the //.
            //Array.Resize(ref skillFamily.variants, skillFamily.variants.Length + 1);
            //skillFamily.variants[skillFamily.variants.Length - 1] = new SkillFamily.Variant
            //{
            //    skillDef = mySkillDef,
            //    unlockableName = "",
            //    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)
            //
            //};

            //If this is the default/first skill, copy this code and remove the //,
            //skillFamily.variants[0] = new SkillFamily.Variant
            //{
            //    skillDef = mySkillDef,
            //    unlockableName = "",
            //    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)
            //};
        }
    }
}
```

### Step 2: Creating a new skill
To create a new skill it needs to be inside a `public class` with an base class being `BaseState`, for this it must have `using RoR2`. The namespace of this class shouldn't be in EntityStates.`. As in this walkthrough we are creating a skill for Bandit we name it `Example`.

Each skill class **must** contain a `OnEnter()`, `OnExit()`, `FixedUpdate()`, and a `GetMinimumInterruptPriority()` with each being a `public override` and each returning a `void` except `GetMinimumInterruptPriority()` which needs to return a `InterruptPriority`.

`OnEnter()` **needs** to begin with `base.OnEnter()` after that you can add any code you like to the function an example being `Chat.AddMessage("IT'S ALIVE")` which shows "IT'S ALIVE" when it's called.

`OnExit()` **needs** to end with `base.OnExit()` and before that you can add any code you like.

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
using EntityStates;
using RoR2;
using UnityEngine;

namespace MyNameSpace.EntityStates
{
    public class Example : BaseState
    {
        public float baseDuration = 0.5f;
        private float duration;
        public GameObject effectPrefab = Resources.Load<GameObject>("prefabs/effects/impacteffects/Hitspark");
        public GameObject hitEffectPrefab = Resources.Load<GameObject>("prefabs/effects/impacteffects/critspark");
        public GameObject tracerEffectPrefab = Resources.Load<GameObject>("prefabs/effects/tracers/tracerbanditshotgun");
        public override void OnEnter()
        {
            base.OnEnter();
            this.duration = this.baseDuration / base.attackSpeedStat;
            Ray aimRay = base.GetAimRay();
            base.StartAimMode(aimRay, 2f, false);
            //Plays an animation
            base.PlayAnimation("Gesture, Override", "FireShotgun", "FireShotgun.playbackRate", this.duration * 1.1f);
            if (base.isAuthority)
            {
                new BulletAttack
                {
                    owner = base.gameObject,
                    weapon = base.gameObject,
                    origin = aimRay.origin,
                    aimVector = aimRay.direction,
                    minSpread = 0f,
                    maxSpread = base.characterBody.spreadBloomAngle,
                    bulletCount = 1U,
                    procCoefficient = 1f,
                    damage = 2.5f, //250%
                    force = 3,
                    falloffModel = BulletAttack.FalloffModel.DefaultBullet,
                    tracerEffectPrefab = this.tracerEffectPrefab,
                    hitEffectPrefab = this.hitEffectPrefab,
                    isCrit = base.RollCrit(),
                    HitEffectNormal = false,
                    stopperMask = LayerIndex.world.mask,
                    smartCollision = true,
                    maxDistance = 300f
                }.Fire();
            }
        }
        public override void OnExit()
        {
            base.OnExit();
        }
        public override void FixedUpdate()
        {
            base.FixedUpdate();
            if (base.fixedAge >= this.duration && base.isAuthority)
            {
                this.outer.SetNextStateToMain();
                return;
            }
        }

        public override InterruptPriority GetMinimumInterruptPriority()
        {
            return InterruptPriority.Skill;
        }
    }
}
```

### Example

Our code ends up as:
```cs
using BepInEx;
using EntityStates;
using R2API;
using R2API.Utils;
using RoR2;
using RoR2.Skills;
using UnityEngine;

namespace MyNameSpace
{
    [R2APISubmoduleDependency(new string[]
    {
        "LoadoutAPI",
    })]
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin("com.MyName.MyModName", "MyModName", "1.0.0")]
    public class BanditMod : BaseUnityPlugin
    {
        public void Awake()
        {
            GameObject gameObject = myCharacter;
            //myCharacter should either be Resources.Load<GameObject>("prefabs/characterbodies/BanditBody"); or BodyCatalog.FindBodyIndex("BanditBody");
            //Example: GameObject gameObject = Resources.Load<GameObject>("prefabs/characterbodies/BanditBody");
            SurvivorDef item = new SurvivorDef
            {
                //We're finding the body prefab here,
                bodyPrefab = gameObject     ,
                //Description
                descriptionToken = "im bandit",
                //Display 
                displayPrefab = Resources.Load<GameObject>("Prefabs/Characters/BanditDisplay"),
                //Color on select screen
                primaryColor = new Color(0.8039216f, 0.482352942f, 0.843137264f),
                //Unlockable name
                unlockableName = "",
            };
            SurvivorAPI.AddSurvivor(item);

            //If you're confused about the language tokens, they're the proper way to add skill names and descriptions.
            R2API.AssetPlus.Languages.AddToken("CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME", "The name of this skill");
            R2API.AssetPlus.Languages.AddToken("CHARACTERNAME_SKILLSLOT_SKILLNAME_DESCRIPTION", "The description of this skill.");

            SkillDef mySkillDef = ScriptableObject.CreateInstance<SkillDef>();
            mySkillDef.activationState = new SerializableEntityStateType(typeof(EntityStates.Example));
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
            mySkillDef.icon = Resources.Load<Sprite>("NotAnActualPath");
            mySkillDef.skillDescriptionToken = "CHARACTERNAME_SKILLSLOT_SKILLNAME_DESCRIPTION";
            mySkillDef.skillName = "CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME";
            mySkillDef.skillNameToken = "CHARACTERNAME_SKILLSLOT_SKILLNAME_NAME";

            LoadoutAPI.AddSkillDef(mySkillDef);
            //This adds our skilldef. If you don't do this, the skill will not work.

            //Note; if your character does not originally have a skill family for this, use the following:
            //component.special = gameObject.AddComponent<GenericSkill>();
            //SkillFamily newFamily = ScriptableObject.CreateInstance<SkillFamily>();
            //SkillAPI.AddSkillFamily(newFamily);
            //component.special.SetFieldValue("_skillFamily", newFamily);
            //SkillFamily skillFamily = component.special.skillFamily;

          
            SkillLocator component = gameObject.GetComponent<SkillLocator>();
            //Note; you can change component.primary to component.secondary , component.utility and component.special
            SkillFamily skillFamily = component.primary.skillFamily;

            //If this is an alternate skill, copy this code and remove the //.
            //Array.Resize(ref skillFamily.variants, skillFamily.variants.Length + 1);
            //skillFamily.variants[skillFamily.variants.Length - 1] = new SkillFamily.Variant
            //{
            //    skillDef = mySkillDef,
            //    unlockableName = "",
            //    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)
            //
            //};

            //If this is the default/first skill, copy this code and remove the //,
            //skillFamily.variants[0] = new SkillFamily.Variant
            //{
            //    skillDef = mySkillDef,
            //    unlockableName = "",
            //    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)
            //};
        }
    }
}

namespace MyNameSpace.EntityStates
{
    public class Example : BaseState
    {
        public float baseDuration = 0.5f;
        private float duration;
        public GameObject effectPrefab = Resources.Load<GameObject>("prefabs/effects/impacteffects/Hitspark");
        public GameObject hitEffectPrefab = Resources.Load<GameObject>("prefabs/effects/impacteffects/critspark");
        public GameObject tracerEffectPrefab = Resources.Load<GameObject>("prefabs/effects/tracers/tracerbanditshotgun");
        public override void OnEnter()
        {
            base.OnEnter();
            this.duration = this.baseDuration / base.attackSpeedStat;
            Ray aimRay = base.GetAimRay();
            base.StartAimMode(aimRay, 2f, false);
            base.PlayAnimation("Gesture, Override", "FireShotgun", "FireShotgun.playbackRate", this.duration * 1.1f);
            if (base.isAuthority)
            {
                new BulletAttack
                {
                    owner = base.gameObject,
                    weapon = base.gameObject,
                    origin = aimRay.origin,
                    aimVector = aimRay.direction,
                    minSpread = 0f,
                    maxSpread = base.characterBody.spreadBloomAngle,
                    bulletCount = 1U,
                    procCoefficient = 1f,
                    damage = 2.5f, //250%
                    force = 3,
                    falloffModel = BulletAttack.FalloffModel.DefaultBullet,
                    tracerEffectPrefab = this.tracerEffectPrefab,
                    hitEffectPrefab = this.hitEffectPrefab,
                    isCrit = base.RollCrit(),
                    HitEffectNormal = false,
                    stopperMask = LayerIndex.world.mask,
                    smartCollision = true,
                    maxDistance = 300f
                }.Fire();
            }
        }
        public override void OnExit()
        {
            base.OnExit();
        }
        public override void FixedUpdate()
        {
            base.FixedUpdate();
            if (base.fixedAge >= this.duration && base.isAuthority)
            {
                this.outer.SetNextStateToMain();
                return;
            }
        }

        public override InterruptPriority GetMinimumInterruptPriority()
        {
            return InterruptPriority.Skill;
        }
    }
}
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

