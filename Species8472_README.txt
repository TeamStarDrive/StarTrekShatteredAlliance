v55 - FULL REMOVAL OF THE SIX BB+ RACES (with restore)
- Remove_BBplus_Races.py replaces the v53/v54 version. Put it in the mod folder and double-click: type 1 to REMOVE Kulrathi, Opteris, Pollops, Ralyeh, Draylok and Revoran, or 2 to RESTORE them.
- Remove takes out: race files, hulls, mod models and their textures, ship icons, all their ship designs (687), spy-name lists, troop files, home star systems (Rathi, Opteris, Polmar, Kothlar, Drell), portraits/videos/dialogs they alone use, and every research-tree unlock for them (hulls, modules, troops, bonuses - about 180 entries in 31 tech files).
- Nothing is deleted: it all goes into the folder Removed_BBplus_Races (same sub-folders; the tech files are copied there first). Restore puts it all back (it also puts the old Technology files back, so restore before editing the tech tree again).
- At the end it lists any other file that still mentions the races (only text such as dialog lines or a Style tag), which it leaves alone.
- Tested on the Nov 1 copy: remove then restore gives back identical files.

v54 - v52 + REMOVE ORIGINAL BB+ RACES (races AND their ship designs)
- Updated in v54: the same script now also MOVES every ship design that uses one of those races hulls (687 designs: Kulrathi 226, Draylok 148, Ralyeh 134, Opteris 99, Pollops 80) into a new folder ShipDesigns_removed, keeping their sub-folders, as the backup. Nothing is deleted.
- Remove_BBplus_Races.py: put it in the mod folder (next to Races) and double-click it. It MOVES the race files for Kulrathi, Opteris, Pollops, Ralyeh, Draylok and Revoran into a new folder Races_removed (nothing is deleted; move a file back into Races to restore that race). Human, Cordrazine, Vulfen, the Star Trek races, Species 8472 and the story races (Remnant, Corsairs, Draugar, Orion Syndicate, Unknown) stay. Their old home systems stay as ordinary systems. Check in game that no event or quest still expects a removed race; if one does, restore that race file.

v52 - COMBINED UPDATE (v51 + weapon sounds/effects + 25% weapon damage cut)
- Weapon sounds and race weapon pictures/effects (the earlier ST_Weapon_Effects_update) are now included: Audio/ (new race sounds + Audio/AudioConfig.yaml, a FULL file that replaces your old one), Textures/ (torpedo and cannon pictures) and 135 weapon files in Weapons/ that point at them (Species 8472 weapons included). See README_Weapon_Effects.txt for credits (the old SA mod sounds and pictures). Untested in game.
- Weapon damage -25%: after copying the update into the mod, double-click Reduce_Weapon_Damage.py (put it in the mod folder, next to Weapons). It multiplies every weapon's DamageAmount by 0.75, leaves the Secret folder (Remnant weapons) alone so the Remnant stay as strong as before, marks each file so it can never be cut twice, and first saves a backup folder Weapons_backup_before_damage_cut. Run it ONCE after installing this update (it also cuts the new 8472 weapons). It works on your current files, so your own balance edits are kept.

v51 - COMBINED UPDATE (v48 + v49 + v50)
- Species 8472 race package and all 15 final ship models (see the v48 notes below).
- StarFleet (Federation) economy boost: Races/StarFleet.xml gains Mercantile (+2), Meticulous (+1) and Fertile (+2); trait total 10 to 15. If you edited that file since Nov 1, merge instead of overwriting.
- Home systems: SolarSystems/*.xml (15 files) - every home system now has two Earth-type planets (picture number 24) named Alpha and Beta, placed after the home planet. Vater already had one (Vater VII) so it only got Alpha. Home planets are unchanged; Revoran has no system file. If you edited these files since Nov 1, merge instead of overwriting.

v48 - RACE PACKAGE (portrait, diplomacy, video, troops, traits, module abilities) + all final ship models
- Race portrait: Textures/Races/Species8472.png (the 8472 close-up picture supplied by the mod owner, 240x278).
- Diplomacy dialog: DiplomacyDialogs/English/Species8472.xml, all 149 dialog lines rewritten in the 8472 voice (cold, patient, "the impure must be cleansed"). The race file now points at it (DiplomacyDialogPath = Species8472).
- Diplomacy video: Video/Species8472.wmv + Species8472.xnb (22 seconds, 640x480, fluidic-space background, the fleet passing, the portrait at the end, ambient drone). The race file now points at it (VideoPath = Species8472). Video is encoded as Windows Media Video 8 (the older Dominion/Klingon files are version 9); NOT TESTED in game yet.
- Troop pictures: Textures/Troops/S8472_idle0000-0003, S8472_attack0000-0009 (14 frames) and the troop icon Species8472.png. Troops/Species8472.xml now uses them.
- Trait set (15 points): Savage 2, Reflexes 2, Eagle Eyed 2, Skilled Engineers 2, Smart 3, Naval Tradition 2, Militaristic 2, Efficient Metabolism 2, Oceanic Homeworld 1, Prototype Flagship 2, minus Repulsive -2 and Less Fertile -3.
- Module racial abilities (all 8472 modules): ARMOUR heals itself slowly (new Regenerate value = 0.2% of its health per second) and is easy to repair (repair difficulty 0.5). SHIELDS recharge 15% faster and heal their own body the same way. WEAPONS (beams, cannons, torpedoes) draw 15% less power. Descriptions in the XML and GameText yaml say so (re-paste the yaml entries).
- Ships: Scourge front section, Annihilator arms and fins, Ascendant leaf fins, Ravager grey ring, three redesigned stations (size ladder Small / Medium / Large, star ring, spires), DXT1 textures. Hulls and designs regenerated for all changed models (Dreadnought, HeavyCruiser, SmallBase, MediumPlatform, LargeStarbase grids changed).
- NOT TESTED: Regenerate is read as a module value by the game code; if armour does not heal in game, tell me and I will use another method. Video format and troop sprite offsets need a look in game.

V6: sharper textures (panel lines, glowing veins, 2x to 4x the texture detail); more detail (about 5x the polygons, armour ribs and ridges); all 11 ship models redrawn (symmetrical, squared corners, a different shape per class, darker bronze, mirrored glow maps). Hulls and designs regenerated to fit them.
FIX v5: text ids moved to 64000-64097 (the old ones clashed with ids your game already uses). v4 fixes: model footers, 2048 textures, no overlapping designs.
SPECIES 8472 RACE UPDATE (first pass)

Put the folders from this zip into the mod folder (same names as the mod: Races, Hulls, ShipDesigns, Technology, ShipModules, Weapons, Troops, Textures, "mod Model").
Paste the entries from GameText_additions_species8472.yaml into GameText.yaml (module names use ids 64000 to 64097).

WHAT IS IN IT
- Races/Species8472.xml: the race (traits, AI personalities, starting ships, colours).
- 11 hulls (Hulls/Species8472) with slot grids made from each ship's real outline, plus 11 starter designs (ShipDesigns/Species8472).
- Troops/Species8472.xml and the troop unlock in Technology/Colonization/Colonization.xml.
- 49 modules of their own (armour, shields, beams, cannons, torpedoes) in ShipModules/**/Species8472 and Weapons/**/Species8472, unlocked in the same research nodes the Cardassians use.
- Hulls unlock through the normal ship-construction techs (Corvettes ... Titans).
- Models and textures: own symmetrical designs, dark bronze with amber glow (2048 px maps).

THESE EXISTING FILES ARE REPLACED (49 tech files, each with only the Species 8472 lines added): everything under Technology/. If you have changed any of them since the last push, merge instead of overwriting.

NOT DONE / CHECK
- Nothing here has been opened in the editor or the game yet.
- Designs use the standard early modules and are rough: check power and weapons in the ship designer.
- Utility ships (colony, transport, constructor, salvage, mining, research) borrow the human designs until 8472 ones are made.
- Troop sprites are the human marine frames. Weapon visuals are copies of the Cardassian ones (only beams are recoloured yellow-green).
- Module stats are copies of the Cardassian ones (clean slate), and module icons reuse the Cardassian icons.
- Flag index 8 and the race portrait are placeholders.
- Station hulls and designs are included (Spore Nest, Brood Platform, Nexus); orbital/station modules of their own are not.
- The v6 models are built from scratch, so no Babylon 5 credit is needed for them.

v6 update - ship models
- All 11 classes, Ravager and the 3 stations have new models: floating hull plates, curved arms and fins, smooth grey bow, glow tips and bands.
- New surface detail on every ship: raised plates, vents, hatches, grime, faint seam glow, shinier copper (specular maps).
- Titan and Dreadnought have extra rear arms; Titan has 3 large flat arms.
- One auto design per hull (15 in total).
- Models are low-poly (about 1k triangles for the Fighter up to ~13k for the Titan) so many can be on screen at once.

v7 (engines, engine plates, fatter big-ship bodies) - auto designs: engines now include sub-light 'Engine' modules and manoeuvring thrusters (the old 1x1 warp engine gave warp only, so sub-light speed was 0). Every design has a bridge/cockpit, reactors, and all spare slots filled with armour/structure.



v8 - about double the polygons on all ships (smoother, less blocky). Fighter ~1.4k, Frigate ~3.4k, Cruiser ~5k, Battleship ~4.4k, Dreadnought ~11k, Titan ~19k triangles.

v9 - Titan (Ascendant) rolled 90 degrees onto its side (hull grid follows the new silhouette).

v10 - Tendril (Frigate) has its black core back; Ravager engines moved in to sit on the hull instead of floating beside it.

v11 - subtle yellow-gold mottling on all ships, heavier on the strongly curved areas and hull plates.

v12 - black core with green mottling on every ship that has a core (Frigate, Cruiser, Carrier, Battlecruiser, Battleship, Dreadnought, Titan, Ravager). Dreadnought and Titan cores were not showing before; fixed.

v13 - hull plates widened to cover most of the black core (green shows only in the gaps); green mottling now blotchy, not banded. Titan gets extra side plates because it is rolled.

v14 - arm/tip glows toned back about 40%; very faint new glows around the engine exits and along panel edges on the curved bands.

v15 - Titan: the black core no longer covers the top of the hull (it was a huge black slab in game); the core now only shows on the narrow strip along the sides.

v16 - stronger gold mottling and body glows (panel seams, vents, curved-band edges, engine rings); tip glows unchanged.

v17 - Tendril core visible again (its plates were covering all of it); Titan has no black core any more (it kept showing as a black slab in game).

v18 - hull plates over the core made narrower on all ships so the black/green core shows between them again (Tendril, Harvester, Carrier, Battlecruiser, Battleship, Dreadnought, Ravager).

v19 - shine (specular) map softened: dark and grey areas can no longer act like mirrors, which showed as black slabs in game (Titan).

v20 - cores no longer pure black (a black core against dark space looked like a see-through hole): charcoal base with stronger, glowing green mottling.

v21 - top/bottom hull plates narrowed (about 20-25% narrower than before) so the glowing green core is clearly visible between them on Cruiser, Carrier, Battlecruiser, Battleship, Dreadnought and Ravager.

v22 - Titan: roll undone and extra side plates removed (black slab test). Titan body keeps the fatter shape.

v23 - all ship textures lifted about 10% brighter.

v47 - closer to the previews: removed the extra self-light that had been added as a workaround (it made the copper too bright and glowy), and gave the hull a little metallic shine back. The real cause of the black patches (upside-down texture sheet) is fixed, so the workarounds are no longer needed.
v46 - all ship textures (colour, glow, normal, specular) saved as DXT1 instead of DXT5, as advised by the BB+ team: DXT1 stays compressed on the graphics card (DXT5 gets expanded to full colour), so it uses far less video memory. Looks identical, no transparency was used.
v45 - two-sided copies of the plates removed again (they made the ships grey and black in game). Everything else as v43: texture sheet the right way up (core green/black, plates/arms/fins copper).
v43 - texture sheet was being read upside down by the game (core showed the 'top' paint, plates showed the core paint, fins showed the side paint). Flipped to match, so the core is green/black and the plates, arms and fins are copper. Texture blur-limit from v42 removed again (it was not the cause).
v42 - texture blur fix: the game was blurring each ship's texture sheet when drawing it small, which smeared the green core colour into the neighbouring plates and washed the small ships out to cream. The texture files now only keep their 3 sharpest sizes, so the colours stay where they are painted. All ships use the two-sided build.
v41 - A/B TEST BUILD: Dart, Stinger and everything else are built three different ways on purpose (Dart: original surface direction, Stinger: reversed, all others: reversed + two-sided copies) to find which one the game draws correctly.
v40 - plates fixed: the thin hull plates were only drawn from one side (so most of them were invisible in game and the green core showed through). Every plate and body surface now exists for both sides, each lit the right way round.
v38 - STAGE 2: everything is back (hull plates, fins, engines, glows, details) around the new black core with green mottling from v37.
v37 - STAGE 1 OF A REDRAW: the ships are now ONLY the black core with green mottling (no plates, fins or details yet), so the core can be checked in game first. Plates and details come back in the next stages.
v36 - green core limited to a narrow strip along the very top of the body (about 36 degrees each side of the top line) and its glow reduced, so from an angled view you see mostly copper hull with green only showing between the plates.
v35 - the green core is now only on the top part of the body (about the upper 75 degrees each side); the sides and underside of the hull are copper again, so from the side the ships look like the previews.
v34 - hull plates widened again so they cover most of the core (they had been pulled back while the core was not showing); green mottling changed from streaks to blotches and made patchier, so the core is mostly dark with green showing through.
v33 - the surface-direction fix from v32 worked (ships are solid, cores show); core green toned down from neon to a dark core with green mottling, and the overall self-light lowered so plates are not washed out.
v32 - every surface turned inside-out on purpose (test): in game the ships looked hollow, as if the game was drawing the insides of the hull instead of the outsides.
v31 - green core fix: the core part of the texture is now much taller and sampled from its middle, because at normal zoom the game blurred its edges into the copper next to it, washing the green out.
v30 - double-sided plate copies removed again (they showed up as black patches in game); keeps the strong self-light from v29.
v29 - strong self-light on every ship (about half of the colour is now emitted by the ship itself) so the sides and undersides facing away from the sun are no longer black. (v28 was a colour-map test only.)
v27 - fix for ships going dark in game: the back-face copies of plates sat exactly on top of the front faces and fought with them; the copies now sit just inside the surface.
v26 - mirror shine on all ships cut to almost nothing (large smooth surfaces such as the Battlecruiser/Titan bodies were reflecting black space and showing black in game).
v25 - the green core is now bright and easy to see (brighter green, black only in the gaps); every ship has a little self-glow so the undersides of the plates are never black; all plates and arms now draw from both sides so they do not vanish or go black from some angles.
v24 - green cores on every ship that has a core (now also Heavy Cruiser, Ravager and Titan); top/bottom hull plates pulled back to narrow strips so the core is the main thing you see from above; more green coverage on the cores.

=== v56 - crash fix ===
Crash ~1 min after loading: an exploration-event popup tried to show an artifact whose icon
picture did not exist (Textures/Artifact Icons/<artifact name>). Added the 10 missing icons.
Also still needed (not a crash): paste GameText_additions_species8472.yaml into GameText.yaml.

=== v57 ===
- Klingon troop fix: events asked for "klingon" but the troop file is Klingon.xml (names are case-sensitive).
  Fixed in Exploration Events: The Grain Treaty, Gorkons Legacy, Tribble Infestation, Warriors Camp, Praxis Wreckage.
- Add_GameText.py: put it in your mod folder (next to GameText.yaml) and double-click. Adds the Species 8472
  module names/descriptions (ids 64000-64097). Backs up first, safe to run twice.

=== v58 ===
- Weapons in this zip already have the 25% damage cut applied (Remnant excluded).
- Apply_Everything.py: double-click it once in your mod folder. It adds the 8472 text to GameText.yaml,
  cuts any weapons not yet cut, and removes the six BB+ races (backup in Removed_BBplus_Races; restore with
  Remove_BBplus_Races.py option 2). Each step backs up first and is safe to run twice.

=== v59 ===
- Old BB+ races still showed because Globals.yaml had UseVanillaRaces: true (loads the base-game races).
  Apply_Everything.py now sets it to false (backup made). To bring the races back: set it back to true.
- Borg race picture re-saved as a 240x240 RGBA PNG like the other race pictures.

=== v60 ===
- Build_Race_Banners.py: double-click it in your mod folder. Builds BB+ style race-select banners (picture + name +
  biggest ship icon from Textures/ShipIcons). Originals saved in Race_Banners_backup; safe to run again.

=== v61 ===
- Race-select banners are already built into Textures/Races (picture + name + biggest ship icon), incl. new Vulcan and Dominion pictures.
- Race_Banner_Pictures/ holds the Vulcan and Dominion pictures; Build_Race_Banners.py uses them when you rebuild.

=== v62 - race videos checked and fixed ===
Found: Dominion, Romulan and Vulcan videos were only 0.13 seconds long (they replayed non-stop = flicker); the Klingon
video's info file (.xnb) said 0.13 seconds for a 26 second video (flicker); Cardassia's info file said 18.6 s for a
29.9 s video; StarFleet and FreeBorg were copies of the Cardassia video.
Fixed: new Dominion + Vulcan videos from your pictures (20 s, slow zoom, quiet hum, 1280x720, 30 fps); Romulan and
StarFleet get a plain "picture frame" video until you have a better still for them; Klingon and Cardassia info files corrected.
Borg already worked (FreeBorg race uses Borg_Leader). Videos are WMV8 (wmv2); if one does not play in game, tell me.

=== v63 - made for the editor's Mod updates > Mod update > Open update button ===
Same as v62 but without the Weapons folder (so it cannot overwrite weapon edits you made since) and without the .py scripts.
The 25% damage cut is done with Reduce_Weapon_Damage.py (sent separately; it works on your current weapon files).
The 8472 text (GameText_additions_species8472.yaml) is merged by the update button itself.
Removing the six BB+ races: use Races > Remove or restore race in the editor (it also sets UseVanillaRaces to false).

=== v64 ===
- Borg race picture: the Borg race's VideoPath is Borg_Leader, and the race list looks for Textures/Races/<VideoPath>.png,
  so it needs Borg_Leader.png (it was looking for a file that did not exist = red X). Added.

=== v65 ===
- Human, Cordrazine and Vulfen race-list pictures re-made in the same style as the Star Trek ones
  (picture without the baked-in name, name strip, ship icon). Files: Textures/Races/Human.png, Cordrazine.png, Vulfen.png.

=== v66 ===
- Federation (StarFleet.xml) restored to your trait set WITH Federation Charter (v55 had accidentally replaced it with an older file;
  that also reset the AI personality weights and the salvage ship name). My earlier "economy boost" set is gone.
- Federation Charter now also gives +10% tax income (RacialTraits.xml, TaxMod 0.1). Run Update_Charter_Text.py once so the trait text says so.
- Human, Cordrazine and Vulfen trait sets now include the new traits (still exactly 15 points):
  Human + Warrior Culture, Skilled Engineers | Cordrazine + Research Collaborators, Collective Adaptation |
  Vulfen + Warrior Culture, Salvagers, Manifest Destiny.

=== v68 - main menu (ships nearer the camera) ===
UI/MMenu.StarTrek.scene.yaml: the main menu scene now shows 5 ships at a time (2 cruisers, 1 battleship, 1 frigate, 1 capital,
mixed Star Trek races) crossing left to right, plus one station drifting slowly left to right. The still shipyard and the
right-to-left freighter crowd were removed. Backup of your old file is made by the Update button.
v68: the five ships are now twice as near the camera (same place on screen, same screen speed, so they just look bigger and closer);
the station is 30% nearer.
