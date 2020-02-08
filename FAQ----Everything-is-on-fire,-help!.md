Hi there, and welcome to the faq page. Thank you for taking your time reading this. In here you will hopefully find answers to your questions. If you're still looking for an answer or further details on a specific question, please do not be afraid to ask in the [modding discord server]( https://discord.gg/5MbXZvd) in the channel #tech-support-read-faq.

Before anything, please remember that the team running this Discord server and the mod developers are doing this in their free time and for free. Please be respectful :smile:

If you feel like I missed something, feel free to make changes or request changes

Last updated : 13/07/2019 

### Installation

Q: What do I need to play with mods?
A: Most mods require BepInEx and R2API, both of which can be found in the [Thunderstore](https://thunderstore.io/). Some mods might require other mods or libraries to work. You can see this in the "This mod requires the following mods to function" section.

Q: How do I install BepInEx and R2API?
A: Once you've downloaded both BepInEx and R2API, you need to access your Risk of Rain 2 folder. Once there, open the BepInExPack archive. In there, you will find another folder named BepInExPack that contains 3 files. You will need those 3 files in the Risk of Rain 2 directory. To install R2API, open the archive and drag & drop the two folders (monomod and plugins) in the BepInEx folder.
Alternatively, you can follow the instructions on in this [video]( https://wholesome-and-non-lewd.loli.graphics/IM9BpXdSJC8NroJH.mp4)

You can also use one of the mod managers available on the [Thunderstore](https://thunderstore.io/)

Q: How do I install/update a mod?
A: If the mod's readme contains no instructions, then you need to drag and drop the .dll file into /BepInEx/plugins. Other than that, follow what the readme says. To update just replace the old files with the new ones.

Q: How can I be sure my install works?
A: When you start Risk of Rain 2, a console/command prompt should appear. If there is a red wall of text, then something is wrong and, hopefully, we can solve that once we get to the common errors.

Q: I run Linux , can I still run Bepinex?
A: Yes but there are a few more steps you need to take. Link to how [here](https://github.com/risk-of-thunder/R2Wiki/wiki/Getting-BepInEx-Console-Working-on-Linux).

### Installation part 2

Q: Is there a quick way to disable mods?
A: You want to disable a single mod: Remove the .dll from the plugins folder
     You want to disable all your mods: Rename the winhttp.dll in your Risk Of Rain 2 folder to winhttp.dll.dis. Should you want the mods back, you just rename the file back to winhttp.dll.
     You can set up steam shortcuts to play both vanilla and modded by following this [guide](https://github.com/risk-of-thunder/R2Wiki/wiki/Running-modded-and-unmodded-game-with-shortcuts).

### Common errors

Q: There is a lot of red text in the BepInEx console! What do I do?
A: If the red text is along the lines of "Viewable not defined", you can ignore it.
     If the red text says "Missing dependencies for [NameOfMod] : -com.bepis.r2api", then you're missing R2API. Please install it by following the instructions above.
     If the red text says "FileNotFoundException : Could not load file or assembly 'mmhook ...", then you're missing a piece of R2API. You're probably missing the file in /BepInEx/monomod, which can be found in the R2API archive.
     If this doesn't fix most of your errors, try deleting your managed folder and verifying the game through steam.
     Lastly, if there is still excessive red text you can drop a message in the [modding discord server]( https://discord.gg/5MbXZvd) in the channel #tech-support-read-faq.

Q: I'm locked behind the Steam UI!?
A: Yeah , sadly we don't even know why that happens. Sometimes it goes away by itself and then comes back. You can still invite your friends through the lobby IDs though.

Q: "ModName" is throwing errors!
A: Before taking the pitchforks out, make sure you have all the dependencies and that every file is in the right folder. The mod might also just be outdated due to an update from the base game.
     If you're 100% sure you installed the mod properly, you can tag the mod creator in #tech-support-read-faq and report this error.

Q: Somehow all damage over time effects are way too OP
A: You're probably using SeikoML compat layer, it's quite buggy and to be fair most mods that would require you to have this have bepinex equivalents , switch to those.

### Common errors part 2

Q: Everyone in the party just dies instantly!
A: Most likely an error with a mod that tries to mess with dead players such as turning them into drones or other monsters.

Q: There's no teleporter/chests!
A: You most likely installed a mod that is trying to spawn something or edit something that should spawn but doesn't exist. The game really doesn't like that and stops working at that point.

Q: When I try to play with my friends it says "Version Mismatch"
A: Both of you need the same mod installation , alternatively you can install an ID spoofing mod to trick the game into thinking you are Vanilla and letting your friend connect. If you all use mods in the group , you won't need an ID spoofing mod , remove those or configure them to allow modded clients

Q: How do I unlock every character after installing a survivor mod?
A: This is due to a badly installed R2API , probably missing the monomod part

### General

Q: What do the Risk of Rain 2 devs think about modding? Do they support it?
A: They've made an official statement [here](https://steamcommunity.com/games/632360/announcements/detail/2536008342705603109). Though they haven't popped in to say hello to the modding server nor supported the modding community in any way, yet.

Q: Why can't I play quickplay/Prismatic trials?
A: As eluded to just above , the developers asked that modded users stay out of these two.

Q: Do I risk anything if I find a way to?
A: As of now , not really. Once Prismatic Trials become a real thing with rewards? Probably. But do know that we do not condone this and will not help you in doing so.

Q: Can I still play modded with my friends?
A: Of course , all you need is an ID spoofing mod like this one https://thunderstore.io/package/baekhorangi/SteamBuildID/ if someone doesn't want to install mods for some reason. For the best results everyone in your lobby should also have the same mods as you to remove some lag/desync issues that may occur.

Q: How do I configure my mods?
A: Configs are located in /bepinex/config and can be opened with any text editor.

### Development

Q: How do I start modding this game?
A: You're on the modding wiki right now! Go click around and see some stuff. I'd recommend checking out the [in-depth tutorial](https://github.com/risk-of-thunder/R2Wiki/wiki/%5BIn-depth%5D-First-mod) for starting out coding mods.

Q: Where do I ask my development related questions?
A: In the [modding server]( https://discord.gg/5MbXZvd)'s development channel, #development. Don't forget people might be a little busy but they usually respond quickly.

Q: Can we make custom items/survivors/maps?
A: Sort of? Custom items can be made with [ItemLib](https://github.com/xiaoxiao921/ItemLib/), there is one map mod out so far but it goes around some mechanics of the game and someone managed to import one survivor.
     Aside from [ItemLib](https://github.com/xiaoxiao921/ItemLib/), I don't think adding custom survivors has been documented. As for the map you can check out how [Risk of Ridiculous](https://github.com/x753/Risk-of-Ridiculous) adds a custom map.

Q: Can we edit models? Light colo(u)rs?
A: Yes , see #disunity on the [modding discord server]( https://discord.gg/5MbXZvd), you might also be able to do without it if you're at least 250% smarter than me

Q: Bepinex doesn't load my mod!
A: Make sure you add it as a dependency (Check top of boilerplate) and that you are not using a namespace that another mod uses

Q: My hook doesn't call the original function
A: For an On. hook : Did you correctly call orig(self, args)
     For an IL. hook : It's most likely crashing , ask @paddywan#6762 the [modding discord server]( https://discord.gg/5MbXZvd)'s #development channel, they're the resident IL wizard.

### Thunderstore

Q: The site is blocked and I can't download anything
A: Ah yeah, BackBlaze (our host) has nodes that are sometimes blocked in Russia, sadly as of now all we can say is that you can still access it with a Proxy/VPN

Q:The "install with Mod Manager" button doesn't work
A: You need a mod manager that supports that functionality, there's a few on the [Thunderstore](https://thunderstore.io/).