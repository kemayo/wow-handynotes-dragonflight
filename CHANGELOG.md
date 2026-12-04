# Changelog

## Changed in v83

* Updated for 12.1.7
* Thaldraszus: add Zal'kir the Chosen and Temporal Investi-gator
* Forbidden Reach: add the loot for Loot Specialist...
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Fixed rares with only shared loot vanishing once their achievement was done
    * Fixed rares that drop mounts, toys or pets sometimes showing as less notable
    * Fixed routes for related points being drawn once per point, and minimap routes being drawn in the wrong place
    * Fixed calendar-based requirements reading the wrong month
    * Fixed points not refreshing when an addon restriction lifted
    * Fixed waypoints for related points sometimes sorting wrongly or erroring
    * Update Krowi_WorldMapButtons-1.4 to v11
    * Achievement rewards now show your progress
    * Requirement text shows "or" groups as alternatives
    * Translation support for the map button menu, options, and loot tooltips
    * Performance improvements when refreshing maps
    * Avoid a secret error when checking for vehicle status
    * Don't duplicate some tooltip lines when showing certain types of related point

## Changed in v82

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * When Blizzard's own map pin already shows extra content, the plugin now attaches its tooltip below instead of showing nothing

## Changed in v81

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Timed world-event points show their timing in tooltips, and glow on the map while active or about to start
    * Cosmetic set loot wasn't properly counting as knowable, so points could vanish too early
    * Shared loot now respects the "this character only" setting
    * Try to avoid widget-related taint when inserting on world map pins

## Changed in v80

* Updated for 12.1.0
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v79

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Turning on "Transmog exact items" didn't take effect until you reloaded

## Changed in v78

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures), notably:
    * Points you can't reach yet because of your level or your covenant now show as inaccessible with an explanation, rather than being hidden outright
    * Fixed an error that happened every time you entered a dungeon
    * Points that only appear while you have a particular buff vanished the moment you entered combat
    * Creature names could stay stuck at "Unknown" for the rest of the session
    * Fixed errors when checking points of interest, both across zones and on maps that have none
    * Routes to nearby and related points could corrupt the route of the point they belong to
    * Tooltips no longer list requirements that have nothing useful to say
    * Hovering a treasure could show none of its routes, or draw them to points that aren't shown
    * Treasures could stay visible after you'd collected everything, if one of the items had an appearance the game can't track
    * Shift-left-click to send a link to chat was broken
    * Transmog set rewards only counted as collected if you'd also finished the attached quest
    * Fixed several errors showing faction, calendar event and transmog set names

## Changed in v77

* Updated for 12.0.7
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v76

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)
    * Override reward item tooltip display to not use a MoneyFrame

## Changed in v75

* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)
    * Anchor tooltips to the points by default for consistency with Blizzard
    * Adjust the default color of the tooltip title line for consistency with Blizzard
    * Assorted secret-related fixes

## Changed in v74

* Add the Ancient Stones achievements from 10.1
* Thaldraszus: show the Living Mud Mask pet
* Highest Peaks: improve the label/icon, note the rep reward
* Symbols of Hope: better icon
* The Best at What I Do: hide icons by default
* Revival Catalyst availability is an account-quest
* Remove the level requirement from treasures now this isn't current content
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)
    * Speculative change to make it less likely the comparison tooltip will cause secret errors
    * Improvements to how data is added to Blizzard's world map icons

## Changed in v73

* Framing A New Perspective: remove the quest-completion tracker
* Expedition Scout's Pack: remove a duplicated note in tooltips about renown for Verdant Skitterfly
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)
    * Performance improvement: only start caching points on-load if you're in a relevant zone
    * Fix some adding of information to Blizzard's map pins, with Midnight changes
    * Some changes for transmog appearance checking in Midnight

## Changed in v72

* Add the Amirdrassil portals to their return zones
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)

## Changed in v71

* Ready for Midnight
* Bring in systems improvements from [my Midnight plugin](https://www.curseforge.com/wow/addons/handynotes-midnight-treasures)
* Add Amirdrassil's treasures, and the new decor quartermasters

## Changed in v70

* Updated for 11.2.7

## Changed in v69

* Nice.
* Updated for 11.2.0
* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * Fix creating waypoints for all related points from the right-click menu. Thanks to Taurenkey for this!

## Changed in v68

* Updated for 11.1.7

## Changed in v67

* Updated for 11.1.5
* Don't interfere with ContinentalRacing if it's loaded

## Changed in v66

* Updated for 11.1.0
* Switch to use the new menu system

## Changed in v65

* Updated for 11.0.5

## Changed in v64

* Fixes an error while hovering over the Blizzard map vignettes for the Forbidden Hoard in Forbidden Reach.
* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * Don't error when drawing an impossibly short route segment on the minimap
    * Show uncompleted quest status in tooltips

## Changed in v63

* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * You can click on points to highlight them and their related points and routes
    * Better pre-caching of data so that the first time you open the map it's less likely to be missing transmog information
    * Lootless NPCs will no longer show with the only-transmog-available color
    * Tightened up the wording of the right-click menu
    * Fixed a bug when mousing over some of the Blizzard provided world map vignettes that I'm adding loot to

## Changed in v62

* Bring in systems improvements from [my War Within plugin](https://www.curseforge.com/wow/addons/handynotes-war-within), notably:
    * Redesign of the settings and menus
    * Filters for rares and treasure so you can choose to show only "notable" ones, which you can configure
    * Color the rare icons to show whether they've got any of those notable things on them -- purple for unknown transmog, blue for more exclusive things
    * Setting for whether to track transmog by shared appearance, or from the specific item (the previous behavior)
    * Support for MapPinEnhanced when setting waypoints

## Changed in v61

* Flag cosmetic loot in tooltips
* Fix tooltip label for multi-criteria points

## Changed in v60

* Add the broken waygate in Waking Shores
* Add loot to the forgotten jewel box
* Add the missing Visage of Aurostor to Aurostor in Emerald Dream
* Label cosmetic loot in tooltips
* Clean up some deprecated WoW API calls for the future (and for running on beta)

## Changed in v59

* Updated Krowi_WorldMapButtons-1.4 to v7, which should fix an issue with the button on the world map sometimes overlapping the new legend button
* Changed the name of the Dragon Glyphs group to just Glyphs

## Changed in v58

* Fix a usage of GetFactionInfoByID when it was removed in 11.0

## Changed in v57

* Updated for 11.0.0
* Added some minor missing locations and questids
* Updated Krowi_WorldMapButtons-1.4 to v6

## Changed in v56

* Updated for 10.2.6
* Added the locations for the Pepes added in 10.2.5
* Added some minor missing locations and questids

## Changed in v55

* Updated for 10.2.5
* Added loot for Aurostor in Emerald Dream
* Added questids for the individual Triflesnatchers in Emerald Dream

## Changed in v54

* Locations for a few remaining Adventurer rares in Ohn'Ahran Plains
* Put Smelly Trash Piles into the junk group Zaralek Caverns
* Explain the Curious Top Hat in Zaralek Caverns
* Better icon for the Emerald Dream portal in Valdrakken

## Changed in v53

* Note where the winterpelt furbolg camp is after you've unlocked it
* Assorted minor data updates

## Changed in v52

* Show the portal to the Emerald Dream in Valdrakken
* Added much loot to rares in Emerald Dream
* Improved the explanations for the wild god statue treasures
* Zenet Avis finally has a questid added in Ohn'ahran Plains
* Primal Scythid Queen's location fixed in Waking Shores

## Changed in v51

* Updated for 10.2.0
* Adds Treasures of the Emerald Dream
* Adds Adventurer of the Emerald Dream, and miscellaneous other rares in the zone
    * A few questids are still missing, so some rares won't show completion properly yet
* Adds new Dragon Glyphs in Emerald Dream

## Changed in v50

* Updated for 10.1.7 (and also 10.1.5)
* Better fallback for unknown quest names
* Make the revival catalyst more visible

## Changed in v49

* Profession treasure questids added to Zaralek Cavern (thanks to chris-merritt!)
* Skornak's Lava Ball wasn't available off the PTR

## Changed in v48

* Even more Zaralek Cavern data

## Changed in v47

* More Zaralek Cavern data

## Changed in v46

* Updated for 10.1.0 and Zaralek Cavern
* Zaralek Cavern has: rares, dragon glyphs, and loot; is still missing a few points
* Forbidden Reach's Forbidden Hoard now has loot
* Update the embedded Krowi_WorldMapButtons-1.4
* Minor data updates to earlier zones

## Changed in v45

* Updated for 10.0.7 and the Forbidden Reach
* Forbidden Reach has: rares, dragon glyphs, high peaks, dragon races, librarian books
* Add the missing Overseer Stonetongue from 10.0.5
* Show the Revival Catalyst in Thaldraszus
* Add Titan Chests in Thaldraszus

## Changed in v44

* Do better at hiding some of the recipes if you know them
* Cracked hourglass loot+vignette added
* Add assorted dirt and packs
* Fix: routes weren't obeying their display setting on the minimap

## Changed in v43

* Change the quest used for Lizi's Reins completion
* Note about Mucka the Raker's bugged adds
* Add the cosmetic loot in the Tuskarr chests / Decay Covered chests
* Assorted quests and notes

## Changed in v42

* New rares for 10.0.5
* Improve the Boomthyr rocket engineering treasure a bit; questid thanks to InvisiBilldotnet!
* Adjust my item comparison tooltips to avoid an error caused by incompletely-updated-for-Dragonflight tooltip addons
* Fix Emerald Garden Explorer's Notes / Ruby Gem Cluster Map mixup in some tooltips

## Changed in v41

* Quest ID for Liskanoth
* Assorted dirt and packs

## Changed in v40

* Assorted rare locations and quests

## Changed in v39

* Show Initiate Radiya's new location on day 5 of the Lizi's Reins quest chain
* More dirt locations
* Fix so that loot shows more reliably on some map POIs

## Changed in v38

* Add Magic-Bound Chests (with Dragonscale Expedition rep 16)
* Honor Our Ancestors: Teerakai Ancestor got hotfixed to want a Fire-Blessed Greatsword instead
* Show all the treasure-maps in dirt/packs/chests
* Some minor adjustments to points in Ohn'ahran Plains

## Changed in v37

* Add the Otto mount
* Add the remainder of the profession knowledge questids, thanks to Shifted

## Changed in v36

* More loot data obtained
* Some position fixes for rares in Thaldraszus

## Changed in v35

* Add some recipes that are findable in the open world
* Assorted data improvements, mostly around Dragonbane Keep and in the Azure Span

## Changed in v34

* Add loot data for the world bosses now they're present
* Assorted random data-gathering

## Changed in v33

* Major loot and locations update from wowhead data
* Show the locations for the Magmashell mount in Waking Shores
* Profession Knowledge: How To Train Your Whelpling is finally unbugged, and I've got the questid for it

## Changed in v32

* Add the various chests for Sacred Tuskarr Totems in Azure Span, hidden by default
* Explain what to do with the gleamfish for Shellkhan a bit better
* Fix the requirement for Lizi's Reins day 4, thanks to stevietv!
* Fix the "debug mode" being on in cases when it shouldn't be, which would have made you see a largely pointless "coord" line in the map tooltips
* More rare data, disturbed dirt, packs, etc

## Changed in v31

* Starting on adding Disturbed Dirt locations; like the Explorer's Scout Packs these are hidden by default, so turn them on in the menu if you want to see them
* Waking Shores: fix Slurpo's position, explain the spawn requirements, and show the required item in Azure Span
* Explain Ingot's position for A Dragon's Day Off if you need it
* Highest Peaks: fix the renown level requirement, it only needs 6 now
* Assorted rare quests and loot

## Changed in v30

* Add the S.E.L.F.I.E. achievements: Framing a New Perspective, and That's Pretty Neat!
* Explain the Ancient Protector's summoning method
* Profession knowledge: Engineering and Leatherworking, thanks to InvisiBill!
* Note where to find the book to continue Veritistrasz's story
* Waking Shores: A Dragon's Day Off hidden quest
* A few more rare quests and loot
* Actually embed Krowi_WorldMapButtons-1.4 since it's spreading (this means I'll play better with Rarescanner's icon, since it loaded after me)

## Changed in v29

* Give the known ["super rares"](https://www.wowhead.com/news/defeat-super-rares-each-day-for-up-to-385-item-level-gear-330298) a distinctive icon and a note explaining the concept
* Some improvements to the grand hunt bosses
* Show Khadin on the map after doing his quests, since you can return to trade shards for knowledge
* Add the generic-daily for Lizi's Reins so we can hide the point after you're done for the day

## Changed in v28

* Profession Knowledge: Blacksmithing thanks to tfmonk
* Waking Shores: correct location for Enkine the Voracious and explain how to summon it
* Ohn'ahran Plains: better display for Honor Our Ancestors; clarify Lizi's Reins requirements
* Azure Span: Breezebiter's spawn location has been found; add loot and a rotation explanation to the Brackenhide Hollow rares

## Changed in v27

* Changed the group-hiding behavior: hiding a group from the top-level menu will now apply to all zones, and if you want to hide one in only a specific zone you'll have to go into the "zones" submenu
* Add the War Supply Chests, hidden by default because they're only relevant if you're in war mode
* Add the Best Spell Ever quest for Mages in Azure Span, for Polymorph: Duck
* Profession Knowledge: Flashfrozen Scroll questid, thanks to tfmonk
* Honor Our Ancestors: show that Muqur will accept *any* quality of boot enchant, thanks to Mr-nUUb
* Add assorted rares and loot, mostly in Ohn'ahran Plains

## Changed in v26

* Questids and some added loot for all the ["super rares"](https://www.wowhead.com/news/defeat-super-rares-each-day-for-up-to-385-item-level-gear-330298), thanks to Znuff
* More profession knowledge questids (Tailoring), thanks again to tfmonk
* Note renown requirements for some more things
* Add Fragments of History achievement

## Changed in v25

* Major addition of new rares and loot
* More profession knowledge thanks to tfmonk; Enchanting and Tailoring are now filled out

## Changed in v24

* Profession knowledge: fixed some locations, added some questids thanks to tfmonk
* More quest and loot contributions from Marthammor
* Improved the Bakar locations
* Don't show dragon race locations until you know dragonriding
* Show more information about requirements in tooltips
* Make the label for a unit level requirement prettier

## Changed in v23

* Added the one-time profession masters to the progression knowledge group. (*Also* mostly missing questids, for the same reason.)
* Improved the check for profession levels - it previously required that the trade skill UI had been opened in that login session before it was reliable; now it'll *mostly* work
* Added questids for profession knowledge in Inscription, Jewelcrafting, Mining, and Herbalism (thanks again to Marthammor!)
* Added two missing profession knowledge treasures
* Added the Temperamental Skyclaw mount in Azure Span
* Adding some rares and loot across zones

## Changed in v22

* [Profession knowledge treasures](https://www.wowhead.com/guide/professions/knowledge-point-treasure-locations-dragon-isles) have been added, thanks to Marthammor!
	* They mostly still need questids added, so they won't disappear when you collect them... but expect that in another few days. Getting a character through with every single crafting profession is a pain, who knew?
* Added missing loot to some achievement treasures that wasn't implemented in beta
* Dragon race tooltips now show your best times and general loot-rewards from the achievements
* If you add waypoints for all related points the arrow should now wind up pointing to the closest one
* The Highest Peaks points now have questids associated, and so will properly disappear once you find them
* Some additional rares and loot

## Changed in v21

* Add dragon race locations
* Fix the label for groups in the tooltip showing in unreadable black text

## Changed in v20

* Made some points with routes always show on the minimap
* Adding of various rares and treasures across all zones

## Changed in v19

* Adding of various rares and treasures across all zones

## Changed in v18

* Minor data improvements in Waking Shores
* Clean up minimap route lines better when refreshing data
* Hide the route lines to related points if the connected point is hidden

## Changed in v17

* Fill out more Adventurer rares; Waking Shores is complete
* Note that Azure Span treasures require level 63 and Thaldraszus treasures require level 64
* Some other assorted loot and packs

## Changed in v16

* Make the Dragon Glyph icons bigger, since they're so high-priority right at the start
* Put a few more achievement-icons behind having dragonriding unlocked, to avoid initial clutter
* Minor amounts of new loot and packs

## Changed in v15

* Add the Honor Our Ancestors achievement to Ohn'ahran Plains
* Don't show highlight-only routes on the minimap

## Changed in v14

* Fix an error in non-Dragonflight zones (thanks PatrM!)
* Show the Gleamfish crate for the Great Shellkhan on the minimap

## Changed in v13

* Show route paths on the minimap
* Explain the Spellwrought Snowman in Azure Span
* Minor tweaks to rare positions and loots and explorer packs, before the release tomorrow

## Changed in v12

* Show the Great Swog on the map if you've got coins for it
* Assorted rare updates and packs

## Changed in v11

* "Treasure Of" treasures finally complete
* More rares and packs

## Changed in v10

* Add Sleeping on the Job achievement
* New item in the right-click menu if you have TomTom: add waypoint for all related points
* Assorted new rares and packs

## Changed in v9

* Ley Line in the Span on the minimap as well
* Fill out the "Treasures of" achievement-treasures -- still missing the Misty Chest in Waking Shores, loot that's still not implemented in beta builds in Thaldraszus, and loot for some Azure Span ones that require drops from packs to unlock
* Assorted new rares and packs

## Changed in v8

* Show all the "Treasures of" items on the minimap by default
* Make the Dragon Glyphs display a bit bigger on the map
* Assorted new rares and loot and packs

## Changed in v7

* Add a missing treasure to the Dracthyr starting experience
* Add various non-achievement rares
* More (hidden-by-default) expedition scout pack locations

## Changed in v6

* Use Blizzard waypoints if they're available and TomTom isn't present
* Cleaned up some Dragon Glyph data (had two swapped in Waking Shores... and their achievement-criteria assetids aren't questids, since they're account-wide)

## Changed in v5

* Added the Ley Line in the Span achievement
* Avoid a possible error in the world map dropdown

## Changed in v4

* Added Dragon Glyphs to all zones
* Added Lizi's Reins mount
* ...show the Bakar for Who's a Good Bakar? on the minimap, too
* Account for Evokers properly with class-specific loot
* Avoid possible errors with achievement-criteria checking

## Changed in v3

* Filled in some missing Dracthyr starting zone treasures and rares I missed the first time through

## Changed in v2

* TOC for 10.0.2
* Add the Dracthyr starting experience treasures and rares
* More loot in Waking Shores

## Changed in v1

* Initial release, incomplete before the launch of Dragonflight

## Changed before v1

...everything
