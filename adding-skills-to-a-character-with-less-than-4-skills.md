To add a skill to a character with less than 4 skills (like Lemurian or Drone) you have to add a new blank GenericSkill to its body prefab, edit it so it actually does something, then assign the skill to a new skill slot

The AI won't use the skill because it doesn't have skill drivers for the slots that would usually be empty. It may be possible to write your own skill driver for this slot.

An example:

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