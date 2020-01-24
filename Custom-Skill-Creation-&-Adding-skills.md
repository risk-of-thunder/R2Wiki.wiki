Creating a custom skill:

```cs
public class Blast : BaseState
public override void OnEnter()
        {
            base.OnEnter();
            base.AddRecoil(-1f * Blast.recoilAmplitude, -2f * Blast.recoilAmplitude, -0.5f * Blast.recoilAmplitude, 0.5f * Blast.recoilAmplitude);
            this.autoFireDuration = Blast.baseMaxDuration / this.attackSpeedStat;
            Ray aimRay = base.GetAimRay();
            base.StartAimMode(aimRay, 2f, false);
            Util.PlaySound(Blast.attackSoundString, base.gameObject);
            base.PlayAnimation("Gesture, Additive", "FireShotgun", "FireShotgun", this.autoFireDuration * 3f);
            base.PlayAnimation("Gesture, Override", "FireShotgun", "FireShotgun", this.autoFireDuration * 3f);
            string muzzleName = "MuzzleShotgun";
            bool flag = Blast.effectPrefab;
            if (flag)
            {
                EffectManager.SimpleMuzzleFlash(Blast.effectPrefab, base.gameObject, muzzleName, false);
            }
            bool isAuthority = base.isAuthority;
            if (isAuthority)
            {
                //Attack code goes in here
            }
            base.characterBody.AddSpreadBloom(Blast.spreadBloomValue);
        }
```

Adding a skill to a character:
```cs
//If you add your own skill: LoadoutAPI.AddSkill(typeof(VTStates.States.Scavenger.ScavFlamethrower));
SkillDef mySkillDef = ScriptableObject.CreateInstance<SkillDef>();
                mySkillDef.activationState = new SerializableEntityStateType(typeof(EntityStates.[find what you want here];
                mySkillDef.activationStateMachineName = "Weapon";
                mySkillDef.baseMaxStock = 1;
                mySkillDef.baseRechargeInterval = 0f;
                mySkillDef.beginSkillCooldownOnSkillEnd = true;
                mySkillDef.canceledFromSprinting = false;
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
                mySkillDef.skillDescriptionToken = "Shoot a powerful shotgun blast for 8 x 100% damage, Accuracy increases with fire rate.";
                mySkillDef.skillName = "VT_SCAVSHOT_PRIMARY";
                mySkillDef.skillNameToken = "Compressed Air Shotgun";

                LoadoutAPI.AddSkillDef(mySkillDef);
GameObject gameObject = myCharacter;
                SkillLocator component = gameObject.GetComponent<SkillLocator>();
                SkillFamily skillFamily = component.primary.skillFamily;

//If this is the first / default skill:
skillFamily.variants[0] = new SkillFamily.Variant
                {
                    skillDef = mySkillDef,
                    unlockableName = "",
                    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)

                };


//If this is an alternate skill:

Array.Resize(ref skillFamily.variants, skillFamily.variants.Length + 1);

skillFamily.variants[skillFamily.variants.Length - 1] = new SkillFamily.Variant
                {
                    skillDef = mySkillDef,
                    unlockableName = "",
                    viewableNode = new ViewablesCatalog.Node(mySkillDef.skillNameToken, false, null)

                };
```