Below is an example plugin that adds and uses a custom event flag. Make sure to add a reference and some sort of dependency to GeneticsArtifact.
```cs
using BepInEx;
using BepInEx.Logging;
using R2API.Utils;

namespace ExampleGeneticsEvent
{
    [BepInDependency("com.bepis.r2api", BepInDependency.DependencyFlags.HardDependency)]
    //You could use a SoftDep and check during Awake, but I'm using a HardDep since this mod serves no other purpose
    [BepInDependency("com.RicoValdezio.ArtifactOfGenetics", BepInDependency.DependencyFlags.HardDependency)]
    [BepInPlugin(ModGuid, ModName, ModVer)]
    [NetworkCompatibility(CompatibilityLevel.EveryoneMustHaveMod, VersionStrictness.EveryoneNeedSameModVersion)]
    public sealed class ExampleGeneticEventPlugin : BaseUnityPlugin
    {
        private const string ModVer = "0.0.1";
        private const string ModName = "ExampleGeneticEvent";
        private const string ModGuid = "com.RicoValdezio.ExampleGeneticEvent";
        public static ExampleGeneticEventPlugin instance;
        internal static ManualLogSource logSource;
        internal static bool geneticsLoaded;

        private void Awake()
        {
            if (instance == null) instance = this;
            logSource = instance.Logger;

            //This is where you could do the SoftDep check, but since I'm HardDep I can just assume it's true
            geneticsLoaded = true;

            if (geneticsLoaded)
            {
                //First add the event name to the GeneticMasterController and set it to false
                GeneticsArtifact.GeneticMasterController.customEventFlags.Add("pickupItem", false);

                //Then register the hook that will change the event flag
                //If you already have a hook for the event, just add the flag change and update to it
                On.RoR2.Inventory.GiveItem += Inventory_GiveItem;
            }
        }

        private void Inventory_GiveItem(On.RoR2.Inventory.orig_GiveItem orig, RoR2.Inventory self, RoR2.ItemIndex itemIndex, int count)
        {
            orig(self, itemIndex, count);

            //Determine how you want it to trigger, in this case Goat Hoof turns it on and Glasses turn it off
            switch (itemIndex)
            {
                case RoR2.ItemIndex.CritGlasses:
                    GeneticsArtifact.GeneticMasterController.customEventFlags["pickupItem"] = false;
                    break;
                case RoR2.ItemIndex.Hoof:
                    GeneticsArtifact.GeneticMasterController.customEventFlags["pickupItem"] = true;
                    break;
            }

            //Make sure to run the update to trigger mutation
            GeneticsArtifact.GeneticMasterController.UpdateRapidMutation();

            //Log it for your own testing
            logSource.LogInfo("Flipped the Item switch to " + GeneticsArtifact.GeneticMasterController.customEventFlags["pickupItem"].ToString());
        }
    }
}
```
