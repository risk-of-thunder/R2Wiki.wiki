` 

        ArtifactDef Transmutation = ScriptableObject.CreateInstance<ArtifactDef>();

        public void Awake()
        {
                    Transmutation.nameToken = "Artifact of Transmutation";
            Transmutation.descriptionToken = "Get a randomized loadout every level";
            Transmutation.smallIconDeselectedSprite = LoadoutAPI.CreateSkinIcon(Color.white, Color.white, Color.white, Color.white);
            Transmutation.smallIconSelectedSprite = LoadoutAPI.CreateSkinIcon(Color.gray, Color.white, Color.white, Color.white);
            artifactStructs.Add(new artifactStruct() { regDef = Transmutation, InitFunc = TransmutationInit });

            ArtifactCatalog.getAdditionalEntries += (list) =>
            {
            list.Add(Transmutation);
            }


            On.RoR2.CharacterMaster.Respawn += (orig, self, footPosition, rotation, tryToGroundSafely) =>
            {
                
                    if (RunArtifactManager.instance.IsArtifactEnabled(Transmutation.artifactIndex))
                    {
                     Debug.Log("Something respawned whilst the transmutation artifact was enabled!");
                    }
                

                return orig(self, footPosition, rotation, tryToGroundSafely);;
            };
        }

`