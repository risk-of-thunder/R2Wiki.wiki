IL Instructions and what they do - https://en.wikipedia.org/wiki/List_of_CIL_instructions  
If this is you're first time, I highly suggest reading this [impromptu tutorial](https://discordapp.com/channels/562704639141740588/562704639569428506/569809963845943311) from 0x0ade  

To get started, make sure your project is referencing MonoMod.Utils.dll and Mono.Cecil.dll  
We can view C# translated to IL with dnSpy. Right click on what you want to edit and press `Edit IL Instructions`

### Example code for removing the strange sensitivity while sprinting  
What we want to edit is at line 413 of RoR2.CameraRigController
```
IL.RoR2.CameraRigController.Update += (il) => {
    var c = new ILCursor(il);

    //We use GotoNext to locate the code we want to edit
    //Notice we can specify a block of instructions to match, rather than only a single instruction
    //This is preferable as it is less likely to break something else because of an update

    c.GotoNext(
        x => x.MatchLdloc(4),      // num14 *= 0.5f;
        x => x.MatchLdcR4(0.5f),   // 
        x => x.MatchMul(),         // 
        x => x.MatchStloc(4),      // 
        x => x.MatchLdloc(5),      // num15 *= 0.5f;
        x => x.MatchLdcR4(0.5f),   //
        x => x.MatchMul(),         //
        x => x.MatchStloc(5));     //

    //When we GotoNext, the cursor is before the first instruction we match.
    //So we remove the next 8 instructions
    c.RemoveRange(8);
                
};
```

### Example code snippet from Bepis  
```

        public void Awake()
        {
            IL.RoR2.CombatDirector.AttemptSpawnOnTarget += il =>
            {
                var cursor = new ILCursor(il);

                cursor.GotoNext(x => x.MatchStloc(8));


                //at this point, the CharacterMaster component is already on the stack
                //we need to pass in the current instance onto the stack too, so we call `ldarg 0`, which is `this`

                cursor.Emit(OpCodes.Ldarg_0);

                cursor.EmitDelegate<Func<CharacterMaster, CombatDirector, CharacterMaster>>((component, director) =>
                {
                    CharacterMaster characterMaster = component;
                    StartCoroutine(GiveRandomItems(characterMaster));
                    Chat.AddMessage("Ran EmitDelegate, Component is : " + component.ToString());
                    return characterMaster;
                });
            };

        }  
```

Tips: 
* Use `Debug.Log(il.ToString())` to see what your edit has done.  
* 