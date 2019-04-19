to add a skill to a character with less than 4 skills(like lemurian or drone) you have to add a new blank GenericSkill to its body prefab, edit it so it actually does something, then assign the skill to a new skill slot

the ai won't use the skill because it doesn't have skill drivers for the slots that would usually be empty

example

    BodyCatalog.FindBodyPrefab("LemurianBody").AddComponent<GenericSkill>();
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].skillName = "Dash";
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].baseRechargeInterval = 5f;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].baseMaxStock = 1;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].rechargeStock = 1;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].isBullets = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].shootDelay = 0.3f;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].beginSkillCooldownOnSkillEnd = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].stateMachine = BodyCatalog.FindBodyPrefab("LemurianBody").GetComponent<SkillLocator>().primary.stateMachine;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].activationState = new SerializableEntityStateType(typeof(EntityStates.Commando.DodgeState));
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].interruptPriority = InterruptPriority.Skill;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].isCombatSkill = true;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].noSprint = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].canceledFromSprinting = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].mustKeyPress = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].requiredStock = 1;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].stockToConsume = 1;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2].hasExecutedSuccessfully = false;
    BodyCatalog.FindBodyPrefab("LemurianBody").GetComponent<SkillLocator>().utility = BodyCatalog.FindBodyPrefab("LemurianBody").GetComponents<GenericSkill>()[2];