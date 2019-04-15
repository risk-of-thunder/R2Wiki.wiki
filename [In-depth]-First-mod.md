### Requirements
* -Visual Studio
* -dnSpy
* -RoR2
* -BepInEx
* -.NET SDK 2.0
* -Basic knowledge of C#  OR  a willingness to learn

### Tutorial

## Step 1 : Setting up your file

Using Visual Studio, create a new project.
It will be a Visual C# Class Library (.NET Standard)

## Step 2 : Beginning Code

To begin your mod, copy and paste the below, substituting for your own names where suitable.
***



    namespace MyUserName
    {
      [BepInDependency("com.bepis.r2api")]
      [BepInPlugin("com.MyCompanyName.MyModName", "My Mod's Title", "1.0.0")]
      public class MyModName:BaseUnityPlugin
        {
            public void Awake()
             {
             }
        }
    }


***


## Step 3 : Setting up your project

Now, you will need to add the references for your project!
Note; You must have installed BepInEx and run the game at least once.

Go to Project -> Add Reference
Select "Browse"
Navigate to C:\Program Files (x86)\Steam\steamapps\common\Risk of Rain 2\BepInEx
Go through each of the folders (core, monomod, patchers and plugins/R2API)
In each folder, select every item, then click "Add"

Once you've navigated through each item, Navigate to C:\Program Files (x86)\Steam\steamapps\common\Risk of Rain 2\Risk Of Rain 2_Data\Managed

In here, select 'UnityEngine', 'UnityEngine.Networking', 'UnityEngine.CoreModule' and 'Assembly-CSharp', click "Add"

Finally, click "OK", this will apply your references (May take quite a while, be patient.)

## Step 4 : Using ...

At the very top of your file, before the namespace, add a few empty lines.

In these lines, write `Using BepInEx;` and `Using RoR2;`
This tells the computer what code to pull from elsewhere for us to use, in this case it's the BepInEx ModLoader and Risk of Rain 2.

## Step 5

Open Risk Of Rain 2_Data/Managed and navigate to Assembly-CSharp.dll, open this with dnSpy

Once you've opened dnSpy, there will be a bar on the left, if you click on Assembly-CSharp.dll, then you can find a list of all existing methods in the game. Alternatively you can search for something with the search icon next to "start" in the top center.

For the purposes of this mod, we will be finding `EntityStates.Huntress.ArrowRain.OnEnter()`

## Step 6 : Coding, Functions and Curly Brackets

Now, back in our Visual Studio file, we can begin modding.

`Awake()` is a function that is called when the game begins, this means that all of the code in between the following two curly brackets will run when the game starts.

Test this out:
    Awake()
    {
    Chat.AddMessage("Loaded MyModName!")
    }

## Step 7

Press F7 to 'build' your project, this means compiling your work into a .dll file that the computer can read.
Find the folder that your visual studio project is saved to and search for a 'MyModName.dll', this can be placed in BepInEx/plugins to be run as a mod!

## Step 8 : Hooks

Alright, now you know all the basics, let's start modding.

A "Hook" is basically a piece of code that tells BepInEx where we want our mod to start executing, in this case it's the Huntress's ArrowRain Function (or whatever you found with dnSpy)

A very basic hook goes as follows:

    On.[Function you want to edit] += (orig,self) =>
        {
        [The code you want to run]
        orig(self)
        };

'orig' is the original function in the game, if you don't want to outright replace the function, you need to call orig(self) at the end of your function, or at the start if you want to run after it!

'self' allows you to access member variables, with dnSpy, these are the variables you see at the very bottom of the file, that aren't in any particular function.

So, Our code will be 

        public void Awake()
        {
            Chat.AddMessage("Loaded MyModName!")
            On.EntityStates.Huntress.ArrowRain.OnEnter += (orig, self) =>
            {
            [The code we want to run]
            orig(self);
            };
        }

## Step 9 : Editing Values

Alright, now we know where to put code that we want to run when a huntress uses Arrow Rain, let's change the radius!

Now, in dnSpy you'll see that arrowRainRadius is a 'public static float', public meaning that you can access this from anywhere, 'static' meaning that you can edit this value even if there isn't a huntress , and 'float' meaning that it supports decimals, and needs an f at the end of the number.

The code we want to run will be this: `EntityStates.Huntress.ArrowRain.arrowRainRadius = 512f;`
Note, that if arrowRainRadius was not a 'static' variable, you would instead do self.arrowRainRadius.

You can also add a `Chat.AddMessage("You used Huntress's Arrow Rain!");` to confirm that your mod is working.

Simply replace the above [Code We Want To Run] with whatever it is you want to run.

## Step 10 : The annoying bits

This is a very good case for us, however there are many situations where the 'public' will instead be 'private' or 'protected', or even the object you are editing is a private or internal class, in these cases we need to use more advanced methods to access them called Reflection, which will be covered in another tutorial.
