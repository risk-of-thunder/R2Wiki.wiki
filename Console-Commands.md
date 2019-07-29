## Getting started

The console is a hidden in-game window in which you can view game logs and you can type developer commands. In this tutorial we will learn how to write our own commands.

The key combination to open the console is different depending on your keyboard layout. Generally the combination is `Ctrl + Alt` plus the button that is underneath the `Esc` key. In the case of a US/UK keyboard that is the grave key.

Shortcut (please add shortcuts for your region if necessary):  
UK/US = Ctrl + Alt + \`

Many mods use console commands. Notably mods like [RoR2Cheats](https://thunderstore.io/package/Morris1927/RoR2Cheats/) are almost entirely console commands.

To enter a command first you must open the console, then type in the text box at the bottom of the window. The console has intellisense so as you start typing a command the console will make suggestions as to which command you want to type. You can start typing then use the up/down arrow keys to select the command you want from the list.

Sometimes commands require [arguements](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/passing-parameters). If a command requires arguments you can add them after the command separated by a space.

So command follows thhis general format:

`mycommandname args[0] args[1] args[2] ... args[n]`

e.g. if we have a command called `give_item` which takes 3 arguements in order args[0]=ItemIndex, args[1]=count, args[2]=playerIndex (this is a real example from RoR2 cheats, simplified for sake of tutorial)

`give_item 2 10 0` will give 10 of brilliant behemoth (ItemIndex 2) to player at index 0 (this is usually host).

## CommandHelper

One thing that will make your life much easier is the CommandHelper. This short bit of code was written by [Wildbook](https://github.com/wildbook/R2Mods/blob/develop/Utilities/CommandHelper.cs) and it basically does all the command registering for you.

For the sake of this tutorial we will assume that you are using the CommandHelper. You will need to copy this into every project that you use that uses console commands.

```csharp
 /*
 This code belongs to Wildbook. 
 https://github.com/wildbook/R2Mods/blob/develop/Utilities/CommandHelper.cs
 Credit goes to Wildbook.         
	 */

public class CommandHelper
{
	public static void RegisterCommands(RoR2.Console self)
	{
		var types = typeof(CommandHelper).Assembly.GetTypes();
		var catalog = self.GetFieldValue<IDictionary>("concommandCatalog");

		foreach (var methodInfo in types.SelectMany(x => x.GetMethods(BindingFlags.Static | BindingFlags.Public | BindingFlags.NonPublic)))
		{
			var customAttributes = methodInfo.GetCustomAttributes(false);
			foreach (var attribute in customAttributes.OfType<ConCommandAttribute>())
			{
				var conCommand = Reflection.GetNestedType<RoR2.Console>("ConCommand").Instantiate();

				conCommand.SetFieldValue("flags", attribute.flags);
				conCommand.SetFieldValue("helpText", attribute.helpText);
				conCommand.SetFieldValue("action", (RoR2.Console.ConCommandDelegate)Delegate.CreateDelegate(typeof(RoR2.Console.ConCommandDelegate), methodInfo));

				catalog[attribute.commandName.ToLower()] = conCommand;
			}
		}
	}
}
```

Don't worry if you don't understand fully what this does. You don't ever need to change this. You just need this to make it easier for you to register your commands.

## Register your commands

Logically, it would make more sense to put this at the end of the tutorial after writing the commands but this is just a small bit that we can cover very quickly but it is also important not to miss.

In order for your commands to work they need to be registered. If we are using the CommandHelper as outlined above then this is easy. In your main mod `public void Awake()` method you just need to add this little snippet:

```csharp
On.RoR2.Console.Awake += (orig, self) =>
{
	CommandHelper.RegisterCommands(self);
	orig(self);
};			
```

Done. Now we can forget about this and write as many commands as we like.

## Writing your first command

To make out command we need to make a private static method with a ConCommand attribute. The method also has to take ConCommandArgs as an arguement. See below:

```csharp
[ConCommand(commandName = "MyCommandName", flags = ConVarFlags.ExecuteOnServer, helpText = "Help text goes here")]
private static void MyCommandName(ConCommandArgs args)
{
}
```

Simple enough so far. Just replace the name of the method, the commandName and the helpText and you are ready to write your code.

Every command take `ConCommandArgs` as an arguement. You can simply think of this as an array of strings you will receive from the console command (just like in the example above).

Although every command needs to have this `ConCommandArgs`, not every command needs to use it.

###Example 1: no arguement command

Some commands don't need an arguement. Imagine a command which you just want to see a list of all player names, just type `listallplayers` into the console with no arguements.

```csharp
[ConCommand(commandName = "listallplayers", flags = ConVarFlags.ExecuteOnServer, helpText = "Lists all players in game")]
private static void ListAllPlayers(ConCommandArgs args)
{
	var userNames = NetworkUser.readOnlyInstancesList.Select(u => u.userName);
	foreach(var user in userNames)
	{
		Debug.Log(user);
	}
}
```

Notice how this command never uses args. This command will read the list of users, select the username and then write their username to the console window.

For more information on logging see the logging page of wiki.

###Example 2: using arguements

Now imagine a command in which we need to set a value of something. Lets just say for example we want to set the jump height of survivors to a certain int value.

```csharp
[ConCommand(commandName = "jump_set", flags = ConVarFlags.ExecuteOnServer, helpText = "Set jump height of survivor. args\[0\]=(int)value")]
private static void JumpSet(ConCommandArgs args)
{
	int jumpHeight = Int32.Parse(args[0]);
	SetSurvivorJumpHeight(jumpHeight);     //Imagine some other method somewhere else in your mod does this.
}

```

In this case we use an arguement which can be accessed from args. If we type `jump_set 10` for example then `args[0] = 10`. We will convert this value to an int and pass it to a method which will set the value for us.

Do note at this point that this is fine when we are typing in expected values but what happens if someone types in the wrong arguements? This is where error catchment is a good practice.

## Error catchment

There are reams of information on what to do with error catchment. I won't talk about that too much, just some basics on what I think is a good idea to do within a console command.

For more information a good place to start is [here](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/exceptions/)

If we look at the above example 2 what happens when someone types in a wrong arguement? E.g. `jump_set horse`. We get an error. This isn't a problem as it will be handled by the game logics but wouldn't it be nicer if we could handle it ourself and give a meaninful message to the user?

There are many ways to go about this but the easiest and quickest thing to do here is surround your command code in a `try{}catch{}` block. If you haven't written your command you can create this block by using a build in VS snippet by typing `try` then pressing `Tab` twice. Alternatively if you have already written your code you can highlight the code you want to surround then press `Ctrl + K + S` then type `try` and press `Enter` when you have try selected. (For more useful shortcuts see [here](https://docs.microsoft.com/en-us/visualstudio/ide/default-keyboard-shortcuts-in-visual-studio?view=vs-2019))

e.g.

```csharp
[ConCommand(commandName = "jump_set", flags = ConVarFlags.ExecuteOnServer, helpText = "Set jump height of survivor. args\[0\]=(int)value")]
private static void JumpSet(ConCommandArgs args)
{
	try
	{
		int jumpHeight = Int32.Parse(args[0]);
		SetSurvivorJumpHeight(jumpHeight);     //Imagine some other method somewhere else in your mod does this.
	}
	catch(Exception ex)
	{
		Debug.LogError(ex);
	}
}
```

Now when there is an error instead of throwing an error up it will be caught and it will instead run the code within the catch block. In the example above I am getting it to write the Exception to the console but instead of doing this you could write your own message here. Note if you do write your own message you miss out on making custom exceptions but you might not care about this!

Also, now that you have your code surrounded in a trycatch block you can add your own checks which throw exceptions. Don't worry about this too much but just as an example if you know your command takes exactly 2 arguements and it will always be 2 you can add a little check at the start of your command:

```csharp
[ConCommand(commandName = "jump_set", flags = ConVarFlags.ExecuteOnServer, helpText = "Set jump height of survivor. args\[0\]=(int)value")]
private static void JumpSet(ConCommandArgs args)
{
	try
	{
		if(args.Count != 1)
		{
			throw new Exception("Arguements length must be equal to 1");
		}
		
		int jumpHeight = Int32.Parse(args[0]);
		SetSurvivorJumpHeight(jumpHeight);     //Imagine some other method somewhere else in your mod does this.
	}
	catch(Exception ex)
	{
		Debug.LogError(ex);
	}
}
```

In this above case if we type `jump_set 55 10 20` then `args.Count = 3` and it will throw the exeption that we specified and show that message in the console.

## Making arguements user-friendly

As a general rule: users are sloppy and lazy! Don't take offense at that, it is just a good rule to work with.

This is particularly true when working with string arguments. I will use an example from TheMightyBoop to exemplify this issue.

There is a command named `boop_set` which takes 2 arguements. args[0]=(string)configName, args[1]=(float)value.

This args[0] requires the user to type the name of the configuration they want to change. These configurations are `airknockbackdistance`, `groundknockbackdistance`, `liftvelocity` and `maxdistance`

Now these are long and I wouldn't expect a user to get these right so I provide the user with a choice of input by way of a switch statement.

e.g. for `airknockbackdistance` I will also accept `air` or `a`.

Also these commands should not be case sensitive wherever possible! When comparing strings always use `.ToLower()` method to eliminate any case issues.

Here is a real example from TheMightyBoop:

```csharp 
[ConCommand(commandName = "boop_set", flags = ConVarFlags.ExecuteOnServer, helpText = "args[0]=(string)configName, args[1]=(float)value")]
private static void BoopSet(ConCommandArgs args)
{
	try
	{
		if(args.Count != 2)
		{
			throw new Exception("Arguements length must be equal to 2.");
		}

		var wrapperName = args[0];
		var value = float.Parse(args[1]);
		if(value > BoopConstants.MaximumBoop)
		{
			value = BoopConstants.MaximumBoop;
		}                

		switch (wrapperName.ToLower())
		{
			default:
				throw new Exception("Config wrapper not found.");

			case "airknockbackdistance":
			case "air":
			case "a":
				AirKnockBackDistance.Value = value;
				Debug.Log($"{nameof(AirKnockBackDistance)}={value}");
				return;

			case "groundknockbackdistance":
			case "ground":
			case "g":
				GroundKnockBackDistance.Value = value;
				Debug.Log($"{nameof(GroundKnockBackDistance)}={value}");
				return;

			case "liftvelocity":
			case "lift":
			case "l":
				LiftVelocity.Value = value;
				Debug.Log($"{nameof(LiftVelocity)}={value}");
				return;

			case "maxdistance":
			case "distance":
			case "d":
				MaxDistance.Value = value;
				Debug.Log($"{nameof(MaxDistance)}={value}");
				return;
		}
	}
	catch (Exception ex)
	{
		Debug.LogError(ex);
	}
}
```

This, of course, doesn't cover everything about making arguements user-friendly but hopefully this gives you a good idea on where to start.

## Naming convention

As far as I am aware there is no agreed upon naming convention for console commands within the RoR2 modding community. The name of your command must be unique and make sense within the context of what the command is doing.

A convention that I, personally, have been using is starting the command with what mod is using it and then underscore to what it is doing.  

e.g. in TheMightyBoop all commands start with `boop_` or in MeteorPunishment all commands start with `Meteor_` meaning we have `boop_set` `boop_get` `meteor_set` `meteor_get` etc etc

This is just my personal convention which you do not have to use but do think about   
	1) is this going to conflict with any other existing commands from other mods  
	2) does this name make sense to the user and is it user-friendly  