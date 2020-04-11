# Custom Buff Creation
***A detailed tutorial on how to make custom buffs for Risk of Rain 2.***

***NOTE: this is due to change after an R2API update***

## Table of Contents

- Add this later...

## Getting started

This wiki page assumes that you already have basic knowledge of C# and how to make a BepInEx plugin.

In order to create a custom buff you add a reference to R2API to your project. The R2API submodule which you will need to use is the ItemAPI. You must add an attribute to your main BaseUnityPlugin class in order to register dependency on this submodule (in this case the attribute you need is `[R2APISubmoduleDependency(nameof(ItemAPI))]`).

*Note: it is technically possible to create and add your own buffs without using R2API we strongly advise not to do this. If you create your own without using R2API then your mod will be incompatable with any other mod which uses buffs in any way.*

**For more specific information see [R2API Wiki](https://github.com/risk-of-thunder/R2API/wiki)**

#### [ItemAPI](https://github.com/risk-of-thunder/R2API/blob/master/R2API/ItemAPI.cs)
allows for an easy way of adding custom items, equipments, buffs, and elite types to the game. We'll only be looking at buffs in this page.

## What is a buff?

On its own a buff isn't much. It is basically a flag that says that this body has something affecting it. A buff on its own will not do anything. It is only elsewhere in code that you can check if a body has a buff and do something according to whether or not a buff is present (or how many buffs there are if it is stackable).

## Creating a buff

To add an buff to the game you will need to create a new `CustomBuff` and then call `ItemAPI.Add(CustomBuff myCustomBuff)`

These are the classes you will need:

```csharp
public class CustomBuff 
{
	public string Name;
	public BuffDef BuffDef;
}
```

```csharp
public class BuffDef
{
	public string name;  //The name of your buff
	public string iconPath;  //The path to the icon of the buff
	public Color buffColor;  //The colour of your buff icon
	public bool canStack;  //If true you can have multiple of same buff stacked on a character
	public EliteIndex eliteIndex;  // ? not sure if this is used
	public bool isDebuff;  // Set to true if it is a debuff. Is used in some checks.
	public BuffIndex buffIndex { get; set; } // You don't need to set this but this is what you use to retrieve your buff after it is created
	public bool isElite { get; } // You can ignore this property
}
```

`name`, `iconPath` and `buffColor` are compulsary when creating a BuffDef for your buff to work. The rest can be ignored if you do not want to specifically set them.

Once the method is called, an **`BuffIndex`** will be returned by **ItemAPI** for you to use on your elsewhere in your plugin code.

```csharp
MyCustomBuffIndex = ItemAPI.Add(buffIndex);
```

## Using the buff

There are two things you need to use the buff in real game. 1) add the buff to a character, 2) write logic that changes behaviour based on presence of the buff

#### Adding the buff

You need to decide how you want to apply your buff. Triggers could be anything you like: upon leveling up, upon interacting with a teleporter or chest, upon killing an enemy, whatever. So long as you can access the `CharacterBody` of the character you wish to give buff, if you can think of it you can use it as a trigger.

So create a hook in location you wish to trigger your buff and then call one of two methods on the `CharacterBody`

Using the custom buff index we already created above you add the buff using `charBody.AddBuff(MyCustomBuffIndex)`
or if you want your buff to expire `charBody.AddTimedBuff(MyCustomBuffIndex, duration)`

#### Using the buff

Now that your character has the buff you need to make it do something. Similar to adding the buff you need to hook into a location in which you can check whether the character has a buff and then do your logic.

```csharp
if (characterBody.GetBuffCount(MyCustomItemIndex)  >  0)
{
	// This character has the custom buff
	// Do something
}
```

## Creating and using a custom buff icon

- someone who knows how to do this please fill this section in...

## Example Code

This is a sample code taken from ChronobaubleFix which creates a new buff which replaces the Slow60 buff from the base game chronobauble buff.

1) Register the buff and store BuffIndex for later use
```csharp
private BuffIndex CustomChronobaubleBuffIndex; 
private void RegisterCustomBuff()
{
	string name = "ChronobaubleFixBuff";
	CustomBuff customBuff = new CustomBuff(name, new BuffDef
	{
	    buffColor = new Color(0.6784314f, 0.6117647f, 0.4117647f),
	    canStack = true,
	    iconPath = "Textures/BuffIcons/texBuffSlow50Icon",
	    isDebuff = true,
	    name = name
	});

	CustomChronobaubleBuffIndex = ItemAPI.Add(customBuff);
}
```

2) Add the buff to the CharacterBody

The following is an excerpt from a delegate method used in `GlobalEventManager.OnCharacterDeath`

```csharp
(damageInfo, victimGameObject) =>
{  
	if (ModIsActive)
	{
		var attackerBody = damageInfo.attacker.GetComponent<CharacterBody>();
		var victimBody = victimGameObject.GetComponent<CharacterBody>();

		var attackerChronobaubleCount = attackerBody.inventory.GetItemCount(ItemIndex.SlowOnHit);
		var victimCurrentBuffCount = victimBody.GetBuffCount(CustomChronobaubleBuffIndex);
		var maximumBuffCount = DebuffStacksPerItemStack.Value * attackerChronobaubleCount;

		if (victimCurrentBuffCount < maximumBuffCount)
		{                   
			float debuffDuration = DebuffDuration.Value + IncreasedDebuffDurationPerStack.Value * (attackerChronobaubleCount - 1);
			victimBody.AddTimedBuff(CustomChronobaubleBuffIndex, debuffDuration);
		}
		return false;
	}
	else
	{
		return true;
	}                              
});
```

3) Apply the buff logic

In recalculate stats method I change the movement speed of the character by a factor depending on number of buffs they have.

```csharp
if (cb.HasBuff(CustomChronobaubleBuffIndex))
{
	return GetDiminishingReturns(cb.GetBuffCount(CustomChronobaubleBuffIndex));
}
return 1.0f;
```

