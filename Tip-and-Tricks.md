
### Get reference to local player

```C#
PlayerCharacterMasterController.instances[0].master
```

### GodMode for players

```C#
On.RoR2.HealthComponent.TakeDamage += (orig, self, damageInfo) => {
    var charComponent = self.GetComponent<CharacterBody>();
    if (charComponent != null && charComponent.isPlayerControlled)
    {
        return;
    }
    orig(self, damageInfo);
};
```