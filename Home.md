# Background information
**The problem:** over the decades, disparate modding communities for [Infinity Engine games](https://en.wikipedia.org/wiki/Category:Infinity_Engine_games) have produced hundreds of mods. There is currently no easy way to see every mod available for any particular game and what that mod does. Past efforts to collate and organise them were either parts of specific projects or undertaken by individuals for their own runs and are thus quickly outdated due to losing the projects' maintainers or individuals' interest.

**The solution:** a shared list that is not specific to any project or person and may be added to and maintained by anyone due to being hosted on a collaborative platform rather than a single forum. Any and all versions of this list may be rehosted in any way, though ideally only if the main branch stagnates.

# Plans
#### The immediate plan
Input and categorise the most current lists for BG1EE+SoD and BG2EE that contain EET support into the shared list (see projects).

#### The long-term plan
Collate and organise every mod for IE games in existence in a single place using volunteers from different communities.

* **Currently active communities**: [Gibberlings 3](https://www.gibberlings3.net/), [Pocket Plane Group](https://www.pocketplane.net/) , [Spellhold Studios](http://www.spellholdstudios.net/), [Beamdog Forums](https://forums.beamdog.com/categories/general-modding), [Weasel Mods](https://weaselmods.net/), [BGForge](https://bgforge.net/) _contributions welcome_

* **Currently inactive communities**: _contributions welcome_

#### Possible future scope expansion
Provide a simple overview of the install order of mods and conflict resolution between them.

* **Applications to manage automatic installation of multiple mods**:
  * [Project Infinity](https://forums.beamdog.com/discussion/74335/project-infinity-mod-manager-for-baldurs-gate-icewind-dale-planescape-torment-and-eet) Currently active, have to manually organise mods. Starting with version 0.10, older mods may require manually moving the .tp2 file from alongside the mod's setup .exe to inside the mod's folder. As of 0.10, may have to be refreshed multiple times to pick up all the mods (odd refreshes don't work, even ones do).
  * [BWS](https://github.com/BigWorldSetup/BigWorldSetup) Archived automatic installer, contains mod groups in Game.ini files.

* **Reports of successful installs of multiple mods**:
  * [Repository of user-submitted WeiDU logs for Baldurs Gate: Enhanced Edition, Baldur's Gate II: Enhanced Edition, and Enhanced Edition Trilogy (EET) by morpheus562](https://github.com/morpheus562/Baldurs-Gate-Install-Order-List-Repository) Note that a [WeiDU log may also be turned into a Project Infinity sorting order](https://github.com/ALIENQuake/ProjectInfinity/wiki/Converting-weidu.log-file-into-sorting-order-data), not just directly imported.
  * Forum threads: [EET by Cahir](https://www.gibberlings3.net/forums/topic/31281-cahirs-eet-epic-run-mod-order-help-request/), [EET by Caedwyr](https://www.gibberlings3.net/forums/topic/31370-back-for-another-playthrough/), [EET by 4udr4n](https://www.gibberlings3.net/forums/topic/31340-4udr4ns-eet-pi-multi-install/), [BG2EE by subtedoctor](https://www.gibberlings3.net/forums/topic/31345-yet-another-thread-about-a-big-bg2ee-install/) _contributions welcome_

# Methodology
Step-by-step guide yet to be written, but basically just edit the README.md and create a pull request, see example of [Awesome lists](https://github.com/sindresorhus/awesome)

### Adding a new mod
Check that the mod link is alive and match the template below, omitting alternative download locations or forums or sites as needed. Underscores are purely for ease of selection, Title Case is prescriptive. Write a one to two sentence description yourself if the one provided by the mod author is too long. The description should be light on adjectives and heavy on quantifiers. Place the mod in an appropriate game and category (may add to multiple, but try for as few as possible). The category may be carried over from BWS if in doubt.
 
```markdown
* [Mod_Name](main_direct_download_link) [(Short_Name_For_Alternative_Download_Location)](alternative_direct_download link) by **Author_Name** *Description_of_the_mod* [Forum](link_to_the_mod's_forum_page) [Site](link_to_the_discussion_of_the_mod) `technical_information_such_as_EET_compatibility`
```

### The current list of mod categories
* Tools - things that are needed for mod functionality or serve as conveniences for some technical aspect
* Big Mods - contain multitudes, conflict lots
* NPCs - anything that adds a new companion 
* NPC extensions - modifications to existing companions
* Quests
* Kits
* Items
* Spells
* Tactical - combat-focused
* Crossmods - new content that also requires other mods
* Corrections- specifically emendations rather than changes
* Tweaks - anything that modifies existing content, be it from vanilla or other mods 
* Graphics
* Portraits
* Sound
* UI - skins and changes for the user interface
* AI scripts
* Localisation - links to national fansites and/or translated mod lists (mod localisation status may be denoted by TBD symbol in its entry)

# F.A.Q.
**Can I use this list to create my own (e.g., as part of creating an install order) to my own preference?** By all means, though it would be nice if any general information (e.g., current mod links if some turned out to be broken) was also added back into this list.

**Why isn't [EE/EET MOD INSTALL TOOL](https://github.com/EE-Mod-Setup/EE-Mod-Setup) included as an option for multiple mod installation?** It contains specialised versions of mods that are unsupported by their authors.