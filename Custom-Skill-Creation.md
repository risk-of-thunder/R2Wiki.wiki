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