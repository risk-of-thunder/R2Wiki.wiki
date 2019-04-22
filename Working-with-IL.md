IL Instructions and what they do - https://en.wikipedia.org/wiki/List_of_CIL_instructions

Example code snippet from Bepis  
`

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
`  
Conversation with 0x0ade explaining how to use IL instructions https://discordapp.com/channels/562704639141740588/562704639569428506/569809963845943311