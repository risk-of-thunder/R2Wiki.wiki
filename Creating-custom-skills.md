```
public class ScavengerLeap : BaseState
        {
            public override void OnEnter()
            {
                base.OnEnter();
                Vector3 direction = base.GetAimRay().direction;
                if (base.isAuthority)
                {
                    base.characterMotor.Motor.ForceUnground();
                    base.characterMotor.velocity = (base.GetAimRay().direction + Vector3.up) * 20f;
                }
                base.characterBody.bodyFlags |= CharacterBody.BodyFlags.IgnoreFallDamage;
                base.GetModelTransform().GetComponent<AimAnimator>().enabled = true;
                base.PlayCrossfade("Gesture, Override", "Leap", 0.1f);
                base.PlayCrossfade("Gesture, AdditiveHigh", "Leap", 0.1f);
                base.PlayCrossfade("Gesture, Override", "Leap", 0.1f);

                base.OnExit();
            }
        }
```