### G
#### G.rev

##### SteamBot Chronicles

- [SBCFATTool](https://github.com/HunterStanton/SBCFATTool) - Unpacks FAT files from SteamBot Chronicles (PS2), supporting both the release version and prerelease builds.

#### G5 Entertainment

##### Secret Society: Hidden Mystery

- [Secret-Society-Mystery-Modding-Suite](https://github.com/qwerfd2/Secret-Society-Mystery-Modding-Suite) - `.pak` file extractor/converter and save decryptor for Secret Society: Hidden Mystery.

##### Hidden City: Hidden Object Adventure

- [Hidden-City-Modding-Suite](https://github.com/qwerfd2/Hidden-City-Modding-Suite) - `.v_sf` file extractor and save decryptor for Hidden City: Hidden Object Adventure.

#### ГЭГ (GAG)

- [FreeGAG](https://github.com/superg/freegag) - Open-source engine reimplementation of the point-and-click adventures ГЭГ: Отвязное приключение (GAG: The Impotent Mystery) and ГЭГ+: Гарри в отпуске (GAG+: Harry on Vacation), built by reverse engineering the original engine and played with your own game data. Includes `xtet_resource_extractor`, which extracts the `XTETDLL.SFS` asset archive from the original `XTETDLL.DLL`.

#### Fishlabs (Galaxy on Fire)

- [AEMesh](https://github.com/BaalNetbek/AEMesh) - Noesis plugin and format documentation for Fishlabs' Abyss Engine mesh (.aem) format, covering the multiple versioned mesh layouts (V2-V5) used across the Galaxy on Fire series.
- [AemConvertor](https://github.com/Pb-207/AemConvertor) - Python script that converts Abyss Engine `.aem` meshes to Wavefront `.obj` (vertices, UVs, normals, faces) and back, splitting large OBJs into fragments to get past the 65535-vertex limit.
- [DeepOpen](https://github.com/BaalNetbek/DeepOpen) - Decompiled, deobfuscated recreation of the J2ME Galaxy on Fire 2 (v1.0.4) client and the common Abyss Engine it's built on.
- [gof2-vita](https://github.com/v-atamanenko/gof2-vita) - Native PS Vita loader/port of Galaxy on Fire 2 that runs against an installed copy's original game data.
- [gof2hd-decomp](https://github.com/fionera/gof2hd-decomp) - Work-in-progress byte-matching decompilation of the Abyss Engine + Galaxy on Fire 2 (Fishlabs, ~2012), recovered from the Android `libgof2hdaa.so` and validated function-by-function against it.
- [gof2edit](https://github.com/Ravernstal/gof2edit) - CLI tool to unpack/repack Galaxy on Fire 2's BIN files and save files, and to patch binaries.
- [gof2-bin-info](https://github.com/Ravernstal/gof2-bin-info) - Documentation of Galaxy on Fire 2's data file structures: agents.bin, items.bin, ships.bin, stations.bin, systems.bin, wanted.bin, ticker.bin, names_*.bin, weapons*.bin, `.lang` strings and save game previews.
- [GOF2-Item-Editor](https://github.com/Trimatix/GOF2-Item-Editor) - Tkinter wrapper around SkaterFromHell's items.bin parser/editor for Galaxy on Fire 2, for editing item configuration without Python installed.
- [Gof2-Inventory-Editor](https://github.com/Manni1000/Gof2-Inventory-Editor) - Python GUI save editor for Galaxy on Fire 2 inventories (item IDs, counts, costs, money), with item icons read from an installed copy; PC layout, adaptable to mobile.
- [AEPi](https://github.com/Trimatix/AEPi) - Python library for reading and writing Abyss Engine Image (.aei) files, for Galaxy on Fire 2. See also [AEI-Viewer](https://github.com/BaalNetbek/AEI-Viewer), a Qt-based AEI file browser built on AEPi.
- [Abyss-Engine-Tools](https://github.com/BaalNetbek/Abyss-Engine-Tools) - Collection of Abyss Engine modding tools: AEZtractor (unpacks/repacks the .aez archives found in GoF's Symbian version) and an AEM Blender import/export plugin.
- [FMOD-GOF2-Recreated](https://github.com/KroeteTroete/FMOD-GOF2-Recreated) - Recreated replica of Galaxy on Fire 2's FMOD Designer project file, enabling more complex sound and event modding.
- [Ae4Extractor](https://github.com/xyx0826/Ae4Extractor) - Asset extractor for Galaxy on Fire 3: Manticore.
- [AbyssEngineTools](https://github.com/xyx0826/AbyssEngineTools) - Tools for working with Abyss Engine file formats (in development).
- [AEIporter](https://github.com/BaalNetbek/AEIporter) - Converts between Abyss Engine Image (.aei) files and PNG.
- [gofdetect](https://github.com/KroeteTroete/gofdetect) - Extracts strings from Galaxy on Fire 2's .bin and .lang files.
- [binmodder](https://github.com/KroeteTroete/binmodder) - Replaces strings in Galaxy on Fire 2's .bin files, for translation/modding.
- [weapbin](https://github.com/KroeteTroete/weapbin) - Script for modifying Galaxy On Fire 2's weapons.bin file.

#### Polygon Magic (Galerians)

- [GalTTT](https://github.com/gdkchan/GalTTT) - TIM (de)compressor for Galerians.
- [galsdk](https://github.com/descawed/galsdk) - Python editor and utilities for the PS1 game Galerians (1999).
- [GaleriansTools](https://github.com/marco-calautti/GaleriansTools) - C# toolset for (dis)assembling and (de)compressing the archive files of Galerians for the PlayStation.

#### Game Freak

*Pokémon games across various generations.*
*See also [Sappy (GBA Audio)](middleware.md#sappy-gba-audio) for GBA-era Pokémon audio tools.*

- [PKHeX](https://github.com/kwsch/PKHeX) - Universal save file editor for Pokémon games. Supports all generations from Gen I to the latest Switch titles. Includes tools for legitimacy checking, PID/IV generation, and more.
- [OpenHome](https://github.com/andrewbenington/OpenHome) - Application for importing and transferring Pokémon between save files across generations, reading and writing each game's native Pokémon data structures.
- [universal-pokemon-randomizer-zx](https://github.com/Ajarmar/universal-pokemon-randomizer-zx) - Actively maintained fork of the archived Universal Pokemon Randomizer, randomizing original ROM/save data across Pokémon Generations I-VIII.


- [PokemonCreatorBlazor](https://github.com/berichan/PokemonCreatorBlazor) - Pokemon file and species editor built with .NET Blazor, using PKHeX and PKHeX-Plugins as a base for a generic file/entity editor.
- [PKMDS-Blazor](https://github.com/codemonkey85/PKMDS-Blazor) - Offline-capable Pokémon save editor for the web built with Blazor WebAssembly on PKHeX.Core, editing party, boxes, and trainer data across the save formats PKHeX supports (saves only, no ROM hacks).
- [spindafy](https://github.com/Ovidios/spindafy) - Genetic-algorithm search tool that finds a Pokémon personality value (PID) whose derived Spinda spot pattern matches a target image, built on the documented PID-to-spot-pattern generation algorithm.

##### Gen I & II

- [map-editor](https://github.com/KernelEquinox/map-editor) - Map editor for Generation I/II Pokémon games.
- [polished-map](https://github.com/Rangi42/polished-map) - Polished map editor for Gen II.
- [ClassicMap](https://github.com/suloku/ClassicMap) - Map editor for Pokémon Red/Blue (Game Boy) ROMs, loading and saving maps, tilesets, sprites, warp/sign/person events, town maps, and wild Pokémon data (original author unknown).
- [puzzleleague64 (decomp)](https://github.com/angheloalf/puzzleleague64) - Matching decompilation of Pokémon Puzzle League.
- [xd-decomp (decomp)](https://github.com/TeamOrre/xd-decomp) - Matching decompilation of Pokémon XD: Gale of Darkness (GameCube).
- [pokeheartgold (decomp)](https://github.com/pret/pokeheartgold) - Matching decompilation of Pokémon HeartGold (100%).
- [hg-engine](https://github.com/BluRosie/hg-engine) - Complete hacking engine built on top of the pokeheartgold decompilation for creating Pokémon HeartGold/SoulSilver ROM hacks.
- [pokefirered (decomp)](https://github.com/pret/pokefirered) - Matching decompilation of Pokémon FireRed (100%).
- [Complete-Fire-Red-Upgrade](https://github.com/Skeli789/Complete-Fire-Red-Upgrade) - Complete upgrade/hacking engine built on top of the pokefirered decompilation, including a reworked battle engine, for creating Pokémon FireRed ROM hacks.
- [pokecrystal (decomp)](https://github.com/pret/pokecrystal) - Matching decompilation of Pokémon Crystal (100%).
- [pokegold (decomp)](https://github.com/pret/pokegold) - Matching decompilation of Pokémon Gold (100%).
- [pokegold-spaceworld (decomp)](https://github.com/pret/pokegold-spaceworld) - Matching decompilation of Pokémon Gold (SpaceWorld Demo) (100%).
- [pokeyellow (decomp)](https://github.com/pret/pokeyellow) - Matching decompilation of Pokémon Yellow (100%).
- [pokered (decomp)](https://github.com/pret/pokered) - Matching decompilation of Pokémon Red (100%).
- [pokered-docs-ja](https://github.com/akatsuki105/pokered-docs-ja) - Japanese-language annotated analysis/documentation of the pokered decompilation, covering the internal workings of the international (English) release of Pokémon Red.
- [pokemon-gameboy-extractor-tool](https://github.com/brynnb/pokemon-gameboy-extractor-tool) - Extractor tool for pulling assets from assembly code on Pokémon Red/Blue GameBoy cartridges into SQLite/JSON.
- [capture-quest](https://github.com/brynnb/capture-quest) - Multiplayer reimplementation of the original 1996 Game Boy Pokémon world, built on custom extractor tooling that reverse engineers cartridge data into a living Phaser-powered MMO.
- [PMGB_SE](https://github.com/MottZilla/PMGB_SE) - Save data editor for the original Game Boy Pokémon (Red/Blue/Yellow), supporting item bag editing (add, delete, change type, change quantity).
- [pokered-save-editor](https://github.com/1fairyfox/pokered-save-editor) - Save data editor for Pokémon Red and Blue.
- [pokered-save-editor-2](https://github.com/1fairyfox/pokered-save-editor-2) - Second version of the Pokémon Red and Blue (Gen 1) save editor, editing every part of the save file with an in-game-style keyboard for names; tested for byte-for-byte save fidelity.
- [Rhydon](https://github.com/SciresM/Rhydon) - Save file editor for Pokémon Red/Blue/Yellow.
- [PKX-Extraction](https://github.com/PokeJL/PKX-Extraction) - Extracts Pokémon data from a Generation I/II RAM dump and converts it to the PKX format, including support for the Pokémon Gold/Silver Space World 1997 demo's beta data structures.
- [crystal-tracker](https://github.com/dannye/crystal-tracker) - Song and sound editor for pokecrystal-based Game Boy sound engines, editing the game's native music data format.
- [pokemid](https://github.com/mtolly/pokemid) - Imports and exports Pokémon Red/Blue's native music data as standard MIDI files.
- [Midi2ASM-Converter](https://github.com/TriteHexagon/Midi2ASM-Converter) - Converts MIDI files into pokecrystal-format `.asm` music data.
- [muse2pokecrystal](https://github.com/nephitejnf/muse2pokecrystal) - Converts MusicXML (from MuseScore/Finale) into pokecrystal's native music assembly code.
- [metatiled](https://github.com/j4n7/metatiled) - Converts a PNG image into a map compatible with the pokecrystal/Polished Crystal map format.
- [crowdmap](https://github.com/yenatch/crowdmap) - Map editor for the pokecrystal decompilation, predecessor to polished-map above.
- [G15Map](https://github.com/xdanieldzd/G15Map) - Map viewer for the Pokémon Gold/Silver Spaceworld 1997 demo/prototype ROM. See also [Elfs2World](https://github.com/2Tie/Elfs2World), a sibling map viewer for the same prototype dumps.
- [suiCune](https://github.com/froggestspirit/suiCune) - Work-in-progress PC recompilation of Pokémon Crystal, incrementally converting the pokecrystal decompilation's assembly into C against a base ROM.

##### Gen III

*See also [Sappy (GBA Audio)](middleware.md#sappy-gba-audio) for audio tools used in these games.*

- [SaveStadium](https://github.com/Ploaj/SaveStadium) - Save file editor for Pokémon Stadium games.
- [PMStadium_Viewer](https://github.com/suloku/PMStadium_Viewer) - Viewer for the teams, trainers, and Pokémon data in Pocket Monsters Stadium (N64, Japan), loaded from a `.z64` ROM, with export of individual Pokémon as PKHeX `jpk1` files.
- [Wargrave-Pokemon-Gen2-Editors](https://github.com/sandbPublic/Wargrave-Pokemon-Gen2-Editors) - Editors for Pokémon Gen 2 games.
- [Pokemon-Shuffle-Unpacker](https://github.com/SciresM/Pokemon-Shuffle-Unpacker) - Unpacker for Pokémon Shuffle archive files.
- [JPoke-Export](https://github.com/vgmoose/JPoke-Export) - Pokémon save file exporter.
- [blue-spider](https://github.com/cosarara/blue-spider) - Map editor for Pokémon Ruby/Sapphire/Emerald.
- [porymap](https://github.com/huderlem/porymap) - Modern map editor for Gen III Pokémon games.
- [pyagb](https://github.com/dfuchsgruber/pyagb) - Python-based map editor for 3rd generation Pokémon GBA games.
- [MEH](https://github.com/shinyquagsire23/MEH) - Map editor for Gen III. Ported to the D language as [BEH](https://github.com/shinyquagsire23/BEH), covering Fire Red, Ruby, and Emerald.
- [pokeemerald-jp (decomp)](https://github.com/pret/pokeemerald-jp) - Matching decompilation of Pokémon Emerald (JP) (100%).
- [pokeemerald (decomp)](https://github.com/pret/pokeemerald) - Matching decompilation of Pokémon Emerald (100%).
- [pokeemerald-expansion](https://github.com/rh-hideout/pokeemerald-expansion) - Actively maintained fork of the pokeemerald decompilation adding modern battle mechanics and Gen IV-IX content/data support; targeted by MIDI2ROM above for custom music authoring.
- [auroraticket (decomp)](https://github.com/jiangzhengwenjz/auroraticket) - Work-in-progress decompilation of the Pokémon Aurora Ticket Distribution (USA) program.
- [AwesomeMapEditor](https://github.com/Sierraffinity/AwesomeMapEditor) - Alternative map editor for Gen III.
- [pokeruby (decomp)](https://github.com/pret/pokeruby) - Matching decompilation of Pokémon Ruby (100%).
- [gomons](https://github.com/huderlem/gomons) - Go library that can read and modify Pokémon Emerald save files.
- [PikaSav](https://github.com/xJakub/PikaSav) - Python/Tkinter save editor for older-generation Pokémon games, with separate save classes for Red/Blue, Gold/Silver, Crystal and Ruby/Sapphire.
- [Bulbapedia (Gen I)](https://bulbapedia.bulbagarden.net/wiki/Save_data_structure_(Generation_I)) - Save data structure documentation for Generation I.
- [Bulbapedia (Gen II)](https://bulbapedia.bulbagarden.net/wiki/Save_data_structure_(Generation_II)) - Save data structure documentation for Generation II.
- [Bulbapedia (Gen III)](https://bulbapedia.bulbagarden.net/wiki/Save_data_structure_(Generation_III)) - Save data structure documentation for Generation III.
- [Porytiles](https://github.com/grunt-lucas/porytiles) - Overworld tileset compiler for Pokémon Generation III decompilation projects.
  - Games: Pokémon Ruby (pokeruby), Pokémon FireRed (pokefirered), Pokémon Emerald (pokeemerald).
- [porypal](https://github.com/Loxed/porypal) - Specialized tool for converting sprites into Gen 3-compatible 16-color tilesheets, designed for Pokémon ROM hacking and decompilation.
- [GBA_RTCRead](https://github.com/megaboyexe/GBA_RTCRead) - Tool to read/write data in the real-time clock (RTC) chip found inside carts of some GBA games, including Pokémon Ruby/Sapphire/Emerald and Boktai.
- [pkmn_gba_batteryless_patcher](https://github.com/DanOl98/pkmn_gba_batteryless_patcher) - Automated ROM patcher/repacker for Pokémon Ruby/Sapphire and FireRed/LeafGreen, reverse engineered from bootleg AliExpress cartridges' batteryless SRAM save patch.
  - Features: relocates/repoints compressed (LZ) ROM blocks to free space, applies the reversed SRAM patch blob without external tools like GBATA, and can inject existing save data.
- [Porymap-Animation](https://github.com/GriffinRichards/Porymap-Animation) - JavaScript plug-in that adds animated map tiles to porymap.
- [poryscript](https://github.com/huderlem/poryscript) - Higher-level scripting language and compiler that compiles to the native Gen III Pokémon decompilation script bytecode format.
- [PoryMoves](https://github.com/AsparagusEduardo/PoryMoves) - Move-learnset data generator for Gen III Pokémon decompilation projects.
- [porydaw](https://github.com/huderlem/porydaw) - Music editor for the Pokémon Generation 3 decompilation projects that edits the game's native music data format.
- [poryaaaa](https://github.com/huderlem/poryaaaa) - Audio synthesizer emulating the GBA's native m4a (Sappy) sound engine, used to author music compatible with the Gen III decompilation projects.
- [gba2pmd](https://github.com/Xhyzi/gba2pmd) - Converts GBA audio into PRET Music Data (PMD) format, used by the Gen III Pokémon decompilation projects.
- [Cry-Editor](https://github.com/erandis-vol/Cry-Editor) - Cry (Pokémon sound effect) editor for 3rd generation Pokémon games.
- [Pokemon-Editor](https://github.com/erandis-vol/Pokemon-Editor) - Editor for 3rd generation Pokémon game data (e.g. sprites).
- [psfrag](https://github.com/jkbenaim/psfrag) - Utility for scanning, extracting, and building a database of code fragments in the Pokémon Stadium games.
- [rgen3](https://github.com/crumblingstatue/rgen3) - Suite of Rust libraries and utilities to manipulate Generation 3 Pokémon games (Ruby, Sapphire, Emerald, FireRed, LeafGreen), covering ROM and save data.
- [PSSE](https://github.com/SciresM/PSSE) - Pokémon Shuffle save file editor, allowing editing of owned Pokémon, high scores, and stage completion in exported savedata.bin files.
- [Rumble-World-Save-Tool](https://github.com/SciresM/Rumble-World-Save-Tool) - Tool for editing and decompressing Pokémon Rumble World (Nintendo 3DS) save files.
- [RecoverSaveGen3](https://github.com/projectpokemon/RecoverSaveGen3) - Console app to recover a corrupted Generation III Pokémon save file.
- [Poke_Transporter_GB](https://github.com/Striaton-Lab-Team/Poke_Transporter_GB) - Pokémon Generation I/II to Generation III transfer tool, reverse engineering the cable-transfer protocol and cross-generation data conversion to move Pokémon from Red/Blue/Yellow/Gold/Silver/Crystal into Ruby/Sapphire/Emerald/FireRed/LeafGreen without official hardware.
- [pokemon-gen3-mysterygift-tool](https://github.com/comradesean/pokemon-gen3-mysterygift-tool) - Mystery Gift Wonder Card injector for Pokémon Gen III save files (FireRed, LeafGreen, Emerald).
- [Gen3-WCTool](https://github.com/projectpokemon/Gen3-WCTool) - Suloku's Wondercard editor for Generation III Pokémon event files.
- [MIDI2ROM](https://github.com/vlzq/MIDI2ROM) - Desktop tool for designing, inspecting, publishing, and testing music for the GBA m4a (Sappy) sound engine, targeting pokeemerald-expansion; connects MIDI exported from a DAW to voicegroups, keysplits, drumkits, DirectSound samples, poryaaaa, ROM compilation, and mGBA.
- [PokemonGameEditor](https://github.com/Gamer2020/PokemonGameEditor) - Early all-in-one ROM editor for Generation III Game Boy Advance Pokémon games, now superseded by decompilation-based hacking.

##### Gen VI

- [pokediamond (decomp)](https://github.com/pret/pokediamond) - Matching decompilation of Pokémon Diamond (100%).
- [pokeplatinum (decomp)](https://github.com/pret/pokeplatinum) - Matching decompilation of Pokémon Platinum (100%).
- [Personal-Editor](https://github.com/SciresM/Personal-Editor) - Editor for Generation 6 Pokémon games (Pokémon X/Y and Pokémon OR/AS). Use on extracted files from Personal.GARC.
- [pk3DS](https://github.com/kwsch/pk3DS) - ROM editor and randomizer for Generation 6 Pokémon games (X/Y, Omega Ruby/Alpha Sapphire).
- [pkBV](https://github.com/kwsch/pkBV) - Battle Video data parser for Pokémon X/Y and Omega Ruby/Alpha Sapphire. See also [KeyBV](https://github.com/kwsch/KeyBV), a Battle Video data viewer for X/Y.
- [pokemon-x-y-icons](https://github.com/CatTrinket/pokemon-x-y-icons) - Extracts Pokémon icon sprites (party/box/mini icons) from Pokémon X.
- [wc-beacon](https://github.com/eiskasten/wc-beacon) - Distribution and decryption utility for Generation IV Pokémon Wondercards.
- [PCDWC4Converter](https://github.com/projectpokemon/PCDWC4Converter) - Converts Generation IV Pokémon Wondercards between PCD and WC4 formats.
- [DS-Pokemon-Rom-Editor](https://github.com/AdAstra-LD/DS-Pokemon-Rom-Editor) - ROM editor for Generation IV Pokémon DS games (Diamond/Pearl/Platinum, HeartGold/SoulSilver), covering maps, scripts, encounters, overworld sprites, and NARC/NSBMD/NSBTX asset formats. Actively maintained overhaul of Nømura's original DS Pokemon ROM Editor.
- [PokEditor](https://github.com/turtleisaac/PokEditor) - Java (OS-agnostic) editor for Pokémon Gen IV game data; v3 edits everything inside the tool, loading a project straight into editable sheets. Backed by [PokEditor-Core](https://github.com/turtleisaac/PokEditor-Core), a library for reading and writing Gen 4 game data built on [Nds4j](https://github.com/turtleisaac/Nds4j).
- [PPRE](https://github.com/projectpokemon/PPRE) - Project Pokemon ROM Editor, a long-running multi-purpose ROM editor for Generation IV/V Pokémon DS games (Diamond/Pearl/Platinum, HeartGold/SoulSilver, Black/White, Black 2/White 2), built on [RawDB](https://github.com/projectpokemon/rawdb), a binary reader/parser for NDS data structures.
- [PPSE-DS](https://github.com/projectpokemon/PPSE-DS) - Native NDS homebrew save editor for Generation IV/V Pokémon DS games, built on PokeLib and a modified libulx graphics library, editing saves directly on real/emulated hardware.
- [Pokemon-Level-Script-Editor](https://github.com/AdAstra-LD/Pokemon-Level-Script-Editor) - Java tool for creating and editing Level Script binary files for Pokémon HeartGold/SoulSilver.
- [dex-editor](https://github.com/ravenDS/dex-editor) - Edits regional Pokédex order, area data, names, and descriptions for Generation IV-V games.
- [DS-Shiny-Editor](https://github.com/XLuma/DS-Shiny-Editor) - CLI tool for editing shiny Pokémon odds in Platinum/HeartGold/SoulSilver save data.

##### Gen V

- [SwissArmyKnife](https://github.com/PlatinumMaster/SwissArmyKnife) - Cross-platform ROM editor for Generation V Pokémon games (Black, White, Black 2, White 2). Supports editing map containers, text, events, zone headers, entities, and encounters.
- [BW_tool](https://github.com/suloku/BW_tool) - Tool to modify Pokémon Generation V (Black/White, Black 2/White 2) savegames.
- [pypokescript](https://github.com/vgmoose/pypokescript) - Python tool and library converting Pokémon Black 2/White 2 script binaries (extracted from the `a/0/5/6` NARC) to a human-readable high-level scripting language and back.
- [CheapScript](https://github.com/PlatinumMaster/CheapScript) - Easier scripting for Pokémon Black 2/White 2, with a compiler and a decompiler for existing script containers (archived; the README notes it is incomplete).
- [pdrpse](https://github.com/suloku/pdrpse) - Save editor for Pokémon Dream Radar on the 3DS, editing current and total Dream Orbs and the reward orb counter; runs as 3DS homebrew.
- [pbr-dtk (decomp)](https://github.com/pbr-ret/pbr-decomp) - Matching decompilation of Pokémon Battle Revolution.
- [pokestadium (decomp)](https://github.com/pret/pokestadium) - Matching decompilation of Pokémon Stadium (100%).
- [pokestadiumgs (decomp)](https://github.com/pret/pokestadiumgs) - Matching decompilation of Pokémon Stadium 2 (100%).
- [pmd-red (decomp)](https://github.com/pret/pmd-red) - Matching decompilation of Pokémon Mystery Dungeon: Red Rescue Team (100%).
- [pmd-sky (decomp)](https://github.com/pret/pmd-sky) - Matching decompilation of Pokémon Mystery Dungeon: Explorers of Sky (100%).
- [pokepinballrs (decomp)](https://github.com/pret/pokepinballrs) - Matching decompilation of Pokémon Pinball: Ruby & Sapphire (100%).
- [pokepinball (decomp)](https://github.com/pret/pokepinball) - Matching decompilation of Pokémon Pinball (100%).
- [poketcg (decomp)](https://github.com/pret/poketcg) - Matching decompilation of Pokémon TCG (100%).
- [poketcg2 (decomp)](https://github.com/pret/poketcg2) - Matching decompilation of Pokémon TCG 2 (100%).
- [pokeblack (decomp)](https://github.com/squiddonaut/pokeblack) - Matching decompilation of Pokémon Black.
- [PMDe](https://github.com/SunakazeKun/PMDe) - Editor for Pokémon Mystery Dungeon: Red Rescue Team (GBA), covering ROM offsets, tilesets, and other game data. (Archived.)
- [ppmdu](https://github.com/PsyCommando/ppmdu) - Combined toolset for exporting/importing graphics, audio, and script data to and from Pokémon Mystery Dungeon: Explorers of Time/Darkness/Sky (NDS). Actively maintained continuation: [ppmdu_2](https://github.com/PsyCommando/ppmdu_2), rebuilt on CMake.
- [SkyTemple](https://github.com/SkyTemple/skytemple) - GUI ROM editor for Pokémon Mystery Dungeon: Explorers of Sky (NDS), built on top of the pmd-sky decompilation and skytemple-files.
- [pmdsky-debug](https://github.com/UsernameFodder/pmdsky-debug) - Reverse-engineered debug/symbol information for Pokémon Mystery Dungeon: Explorers of Sky (NDS), used by pmd-sky and SkyTemple.
- [pmd_2_doc](https://github.com/PsyCommando/pmd_2_doc) - Reverse-engineering notes and file format documentation for the Pokémon Mystery Dungeon: Explorers series, covering common file formats, script engine internals, DSE audio (SMD) parsing, and character resources, plus 010 Editor hex templates.
- [SkyEditor.SaveEditor](https://github.com/evandixon/SkyEditor.SaveEditor) - Library and plugin-based editor for Pokémon Mystery Dungeon savegames.
- [pmd-gen](https://github.com/Karthik99999/pmd-gen) - Password/friend-code generator for Pokémon Mystery Dungeon: Rescue Team DX, implementing the reverse-engineered password algorithm documented by zaksabeast and mid-kid.
- [pkmn-classic-framework](https://github.com/mm201/pkmn-classic-framework) - Class library and server implementations for Pokémon Generation IV and V game logic, including reverse-engineered GTS and Wi-Fi Connection network protocols and save/PKM data structures.
- [FrostsGen5Editor](https://github.com/FrostFalcon/FrostsGen5Editor) - General-purpose ROM hacking editor for Pokémon Black/White/Black 2/White 2.
- [AnimaEngine](https://github.com/KillDaWill/AnimaEngine) - C99 sprite extraction/preview toolchain for Pokémon Black/White/Black 2/White 2 (NDS).
- [kaomado](https://github.com/CatTrinket/kaomado) - Extracts Pokémon Mystery Dungeon face-portrait (Kaomado) sprites, reverse-engineering their custom compression algorithm.
- [plbEdit](https://github.com/EddyK28/plbEdit) - Experimental placement-data (PLB) editor for Pokémon Mystery Dungeon: Gates to Infinity and Super Mystery Dungeon (3DS).
- [GfxCrunch Animation Viewer](https://github.com/evandixon/GfxCrunch-Animation-Viewer) - Displays animations exported by psy_commando's GfxCrunch tool, complementing ppmdu above for Pokémon Mystery Dungeon sprite data.
- [SkyEditor.RomEditor.Rtdx](https://github.com/evandixon/SkyEditor.RomEditor.Rtdx) - Work-in-progress ROM editor for Pokémon Mystery Dungeon: Rescue Team DX (Switch). (Archived.)

##### Switch (Gen VIII+)

- [pkNX](https://github.com/kwsch/pkNX) - All-in-one ROM editor and randomizer for Switch Pokémon games (Let's Go, Sword/Shield, Brilliant Diamond/Shining Pearl, Legends: Arceus, Scarlet/Violet).
- [swshtools](https://github.com/SunakazeKun/swshtools) - Python command-line tools that convert Pokémon Sword and Shield binary files to and from JSON: `personal_total.bin` (Pokémon parameters), `wazaoboe.bin` (learnsets), and `pokecaplist.bin` (icons). (Archived.)
- [GFBMDL_Plugin](https://github.com/Reisyukaku/GFBMDL_Plugin) - Blender plugin for importing models and animations from Switch Pokémon games.
- [Pokemon-Switch-Model-Importer-Blender](https://github.com/ChicoEevee/Pokemon-Switch-Model-Importer-Blender) - Blender Python script for importing and exporting models from Switch Pokémon games.
- [gftool](https://github.com/pkZukan/gftool) - Tool for working with Trinity-format files (TRMDL, TRMSH, TRMBF, TRMTR, TRSCN, and more) used by Pokémon Scarlet/Violet and Legends: Arceus.
- [PokeModding-PLA-SV-Blender](https://github.com/ChicoEevee/PokeModding-PLA-SV-Blender) - Blender import/export scripts for Pokémon Legends: Arceus and Scarlet/Violet model formats (TRMSH/TRMBF).
- [SV-Script-RE](https://github.com/Martmists-GH/SV-Script-RE) - Cleaned-up Lua script dumps reverse engineered from Pokémon Scarlet/Violet.
- [SVScripts](https://github.com/Reisyukaku/SVScripts) - Reverse-engineered rewrite of Pokémon Scarlet/Violet's internal `dll_util` game logic scripts. See also the same author's [ZAScripts](https://github.com/Reisyukaku/ZAScripts), an early-stage rewrite applying the same approach to Pokémon Legends: Z-A.
- [SV-Randomizer](https://github.com/XLuma/SV-Randomizer) - Python randomizer for Pokémon Scarlet/Violet that edits the game's flatbuffer data (wild and static encounters, trainers, personal data abilities and movesets, starters and gifted Pokémon) and outputs a romfs folder plus a Trinity Mod Loader modpack zip.
- [poke-client](https://github.com/Reisyukaku/poke-client) - Debugging and reverse engineering tool for Switch Pokémon games, built on exlaunch. Runs on real hardware with a hex editor and a Lua VM for executing scripts from an SD card.
- [PIDFinder](https://github.com/ca1e/PIDFinder) - Assistant tool for abusing Pokémon PID/IV pseudo-random number generation.
- [EtumrepMMO](https://github.com/kwsch/EtumrepMMO) - Reverses captured entities in Pokémon Legends: Arceus back to their origin (group) RNG seed.
- [PKHeX-Plugins](https://github.com/architdate/PKHeX-Plugins) - Collection of plugins for PKHeX.
- [PKHeX_Raid_Plugin](https://github.com/Leanny/PKHeX_Raid_Plugin) - PKHeX plugin to display raid data and additional Pokémon info.
- [SeedSearcher](https://github.com/Leanny/SeedSearcher) - Seed finder for Pokémon Sword and Shield RNG manipulation.
- [PKHeX-Auto-Legality-Mod](https://github.com/architdate/PKHeX-Auto-Legality-Mod) - Modded Showdown import function for PKHeX enabling automatic Pokémon legality fixing.
- [PokeFilename](https://github.com/architdate/PokeFilename) - PKHeX plugin to customize PKM output filenames.
- [HOME-Live-Plugin](https://github.com/Manu098vm/HOME-Live-Plugin) - PKHeX plugin to view and dump Pokémon from the Pokémon HOME application.
- [RaidCrawler](https://github.com/LegoFigure11/RaidCrawler) - Raid viewer for Pokémon Scarlet and Violet.
- [PKHeXRNG](https://github.com/kwsch/PKHeXRNG) - PKHeX plugin for Citra RNG manipulation via RPC game-data fetching.
- [PKHeX.Mobile](https://github.com/kwsch/PKHeX.Mobile) - Pokémon save editor for Android and iOS, mobile companion to PKHeX.
- [PCHex](https://github.com/Strackeror/PCHex) - 3DS homebrew Pokémon save editor.
- [pokenamehex](https://github.com/vaz/pokenamehex) - Utility for hex-editing Pokémon name strings, working with the games' internal character encoding table.
- [NewSnap](https://github.com/kwsch/NewSnap) - Code for working with New Pokémon Snap's file formats.
- [ReMasters](https://github.com/kwsch/ReMasters) - Reverse engineering resources for Pokémon Masters.
- [PokemonMasters](https://github.com/Turk645/PokemonMasters) - Blender 2.8 import script for LMD model files from Pokémon Masters.
- [UntieUnite](https://github.com/kwsch/UntieUnite) - Reverse engineering of Pokémon UNITE, decrypting, decompressing, and dumping the game's DLC asset bundles.
- [FlatCrawler](https://github.com/kwsch/FlatCrawler) - Data crawling tool and library for reverse engineering undocumented FlatBuffer binary schemas, with a worked example for Pokémon Sword/Shield's FlatBuffer data.
- [FlatbufferToolkit](https://github.com/Reisyukaku/FlatbufferToolkit) - Toolkit for rapid FlatBuffer reverse engineering, with an MCP server for LLM-assisted schema analysis.
- [PkmnFbs](https://github.com/Reisyukaku/PkmnFbs) - FlatBuffer schema collection for Switch Pokémon games (Let's Go Pikachu/Eevee, Legends: Arceus, Sword/Shield), reverse engineered using FlatbufferToolkit.
- [UnityDPtools](https://github.com/kwsch/UnityDPtools) - Parser for ripping data from Pokémon Brilliant Diamond & Shining Pearl's ROM data.
- [BDSP_rombase](https://github.com/Martmists-GH/BDSP_rombase) - Free, public ExeFS ROM base for building Pokémon Brilliant Diamond & Shining Pearl mods.
- [PermuteMMO](https://github.com/kwsch/PermuteMMO) - Permutes possible player actions to find shiny Pokémon outcomes in Pokémon Legends: Arceus, companion tool to EtumrepMMO.
- [PokeRomXtractor](https://github.com/AngelCen14/PokeRomXtractor) - Extracts data (Pokemon, items, abilities, and more) from Pokemon Emerald and FireRed ROMs.
- [PokeTunes](https://github.com/akatsuki105/PokeTunes) - Web-based save editor for Pokemon games up to Generation III.
- [PqSave](https://github.com/Thealexbarney/PqSave) - Save reader and writer for Pokémon Quest.
- [PKHeXPluginPile](https://github.com/foohyfooh/PKHeXPluginPile) - Collection of PKHeX plugins covering various save-editing utilities.
- [FlagsEditorEXPlugin](https://github.com/fattard/FlagsEditorEXPlugin) - PKHeX plugin for dumping and editing internal save-data flags.
- [PKHeXFeebasLocatorPlugin](https://github.com/Bl4ckSh4rk/PKHeXFeebasLocatorPlugin) - PKHeX plugin to find and edit Feebas fishing spots in Pokémon Emerald save data.
- [PKHeXWC3Plugin](https://github.com/Bl4ckSh4rk/PKHeXWC3Plugin) - PKHeX plugin to import and export Generation III event (WC3) files.
- [PKHeXWaldaPlugin](https://github.com/Bl4ckSh4rk/PKHeXWaldaPlugin) - PKHeX plugin to view and design Walda Wallpapers in Pokémon Emerald save data.
- [MissingEventFlagsCheckerPlugin](https://github.com/fattard/MissingEventFlagsCheckerPlugin) - PKHeX plugin that checks event flag states for missed field items, hidden items, and trainers.
- [PokeDocs](https://github.com/pkZukan/PokeDocs) - Archive of FlatBuffer schemas, hashes, and other metadata for Switch Pokémon games, used as reference data for gftool and the Zukan toolset.
- [poke-dot](https://github.com/pkZukan/poke-dot) - Godot GDExtension for importing Pokémon Trinity-format model, animation, and scene FlatBuffer data (TRMDL, TRMSH, TRSCN, TRSKL, and more) from Switch Pokémon games.
- [LMD_Animation_Loader](https://github.com/Romulion/LMD_Animation_Loader) - Blender animation loader script for LMD animation files from Pokémon Masters, companion to the PokemonMasters model importer above. See also [PMLMDSpecs](https://github.com/Romulion/PMLMDSpecs), a specification document for the Pokémon Masters LMD animation format, and [GameEngine](https://github.com/Romulion/GameEngine), a standalone .NET/OpenGL viewer supporting LMD models/bone animations alongside MMD PMX models.

##### Pokémon Ranger

- [AlmiaE](https://github.com/SunakazeKun/AlmiaE) - Editing suite for Pokémon Ranger: Shadows of Almia, editing Pokémon base stats/parameters and map data (Pokémon, NPCs, targets). Includes LZ10/LZ11 decompression and compression for the game's NDS filesystem.
- [rangercrypt](https://github.com/Bl4ckSh4rk/rangercrypt) - Decrypts/encrypts Pokémon Ranger save files, fixing checksums on encryption.
- [Pokemon-Ranger-Mission-Inserter](https://github.com/Chris-G-Bowles/Pokemon-Ranger-Mission-Inserter) - Inserts downloadable missions into a Pokémon Ranger 2/3 save file.
- [TychoGfx](https://github.com/SunakazeKun/TychoGfx) - Graphics viewer/exporter for Pokémon Ranger, by the same author as AlmiaE above. (Archived.)
- [PokemonRangerNetMissionDistributionTool](https://github.com/Wokann/PokemonRangerNetMissionDistributionTool) - Encodes/injects Wi-Fi mission data and generates/edits save files for Pokémon Ranger 1/2/3 (JP and overseas), including Manaphy egg-mission reset.

##### Pokémon Mini

- [mindis2](https://github.com/pokemon-mini/mindis2) - Pokémon Mini ROM disassembler.
- [PokeMini](https://github.com/pokemon-mini/pokemini) - Homebrew-focused Pokémon Mini emulator (continuation of the original PokeMini project), reading .min ROM files and supporting real or FreeBIOS boot images, multicart flash images, and save states.
- [c88-pokemini](https://github.com/pokemon-mini/c88-pokemini) - Multi-platform toolchain for Pokémon Mini homebrew development in C, wrapping the EPSON/TASKING S1C88 compiler and producing .min ROM output.

##### Pokémon Conquest

- [RanseiLink](https://github.com/Deijin27/RanseiLink) - ROM editor for Pokémon Conquest (Nintendo DS). See also [RL-Animate](https://github.com/Deijin27/RL-Animate) by the same author, a companion previewer for sprite animations exported by RanseiLink.
- [conquest-data](https://github.com/CatTrinket/conquest-data) - Collection of one-off scripts for ripping data from Pokémon Conquest, documenting information not otherwise available.
- [conquest-hexpat](https://github.com/Deijin27/conquest-hexpat) - ImHex patterns for the file formats of Pokémon Conquest.

##### Pokémon e-Reader

- [pokecarde](https://github.com/hatschky/pokecarde) - Disassembly of the English Pokémon Battle-e trading card series and the Eon Ticket e-Reader card, released alongside Pokémon Ruby/Sapphire.

#### Tiger Electronics (Game.com)

- [gcimagetool](https://github.com/simontime/gcimagetool) - Encodes and decodes Game.com image data, supporting dithering and RLE compression for use with the console's `Fi_graph2` syscall; decodes to PNG and encodes from common image formats.

#### Gameloft

- [GameloftEngineLoader](https://github.com/REDxEYE/GameloftEngineLoader) - UniLoader addon for importing Gameloft engine PIG files. Supports meshes, textures, transforms, nodes, and compression (LZ4, ZSTD).
- [DRVM](https://github.com/VuqarAhadli/DRVM) - Custom Java Virtual Machine implementation for reverse engineering the J2ME game Diamond Rush, including asset extraction.
- [Greenier-Farm-3-Decomp (decomp)](https://github.com/SmithGoll/Greenier-Farm-3-Decomp) - Matching decompilation of Green Farm 3.
- [dia_data](https://github.com/SmithGoll/dia_data) - Research repository for the Nokia/J2ME game Diamond Rush: Gameloft BSprite (.bsprite, v1/v2/v3/v5) format notes, C parsers and tools for sprite and demo data, and extracted images, sprites, sounds, and maps. See also [DRVM](https://github.com/VuqarAhadli/DRVM) above.
- [SF.GLA.Tool](https://github.com/Ekey/SF.GLA.Tool) - Tool for extracting GLA archives from Sniper Fury.
- [Minion-Rush-Modding-Tools](https://github.com/marethyu/Minion-Rush-Modding-Tools) - Scripts for modding Minion Rush. Contains an editor for BLIBCLARA files.
- [Game-Engines-Filetypes-Reverse-Engineering](https://github.com/lOlbas/Game-Engines-Filetypes-Reverse-Engineering) - Work-in-progress collection of 010 Editor templates, reading scripts, and file examples for various filetypes used across Gameloft games.
- [Gameloft-Games-Tools](https://github.com/Dhamp1r/Gameloft-Games-Tools) - Tools for unpacking and packing game resources from older Gameloft titles.
- [PIG2FBX](https://github.com/RaduMC/PIG2FBX) - Command-line 3D model converter for Gameloft PIG files.
- [Gameloft-J2ME-Tools](https://github.com/palaceswitcher/Gameloft-J2ME-Tools) - Tools and documentation for modding Gameloft's J2ME (Java feature-phone) games.

#### Gangsters: Organized Crime

- [GOCSaveEditor](https://github.com/xnm3YQNfEx/GOCSaveEditor) - Rust save and scenario editor for the 1998 game Gangsters: Organized Crime, built on a reversed save format; development has stopped.

#### GarageGames

##### Marble Blast

- [Marble Blast Web](https://github.com/Vanilagy/MarbleBlast) - Web port of Marble Blast Gold, Platinum, and Ultra with asset importing from original Torque 3D Engine files (.dif, .dts, .mis).
- [marbleextractor](https://github.com/command-tab/marbleextractor) - Python script to extract the `marble.bza` archive of Marble Blast Ultra (Xbox Live Arcade).

#### Garfield

- [pakman](https://github.com/therathatter/pakman) - PAK packer/unpacker for Garfield (PC/PS2, 2004).

#### Digitalmindsoft (Gates of Hell)

- [GOHSaveEditor](https://github.com/badyast/GOHSaveEditor) - Unofficial save game editor for Gates of Hell: Ostfront; loads, edits, and saves campaign save files.

#### Gearbox Software

- [Gibbed.Borderlands3.Datamining](https://github.com/gibbed/Gibbed.Borderlands3.Datamining) - Datamining tools for Borderlands 3.
- [Borderlands 2 Texture Modding Tool for PC](https://www.moddb.com/games/borderlands-2/downloads/borderlands-2-texture-modding-tool-for-pc) - PC-only guide and tool (TexMod) for extracting, editing, and using textures in Borderlands 2. TexMod is a popular texture tool also used for Arkham City, Tomb Raider, and other games.

##### MechWarrior 4

- [MW4 Sound Extractor (MechWarrior 4: Mercenaries)](https://www.moddb.com/games/mechwarrior-4-mercenaries/downloads/mw4-sound-extractor) - Sound extractor for MechWarrior 4: Mercenaries. Created by mektek, one of the first tools created for the game.
- [Gibbed.Borderlands2](https://github.com/gibbed/Gibbed.Borderlands2) - Save editor and modding tools for Borderlands 2, including a save game editor and Spark TMS pack/unpack utilities.

##### Borderlands

- [Gibbed.BorderlandsEnhanced.Datamining](https://github.com/gibbed/Gibbed.BorderlandsEnhanced.Datamining) - Datamining tools for Borderlands Enhanced game format extraction.
- [Gibbed.BorderlandsOz](https://github.com/gibbed/Gibbed.BorderlandsOz) - Tools for Borderlands: The Pre-Sequel game format parsing and editing.
- [Gibbed.BorderlandsOz.Datamining](https://github.com/gibbed/Gibbed.BorderlandsOz.Datamining) - Datamining tools that dump game data from running instances of Borderlands: The Pre-Sequel.
- [Gibbed's Borderlands Save Editor](https://github.com/gibbed/Gibbed.Borderlands) - Tools and code for parsing and editing Borderlands game save files and binary formats.
- [Gibbed's Borderlands 2 Datamining Tools](https://github.com/gibbed/Gibbed.Borderlands2.Datamining) - Datamining tools for extracting game data (items, missions, balance, currencies, customizations, perks) from running Borderlands 2 instances.
- [Gibbed's Borderlands 3 Tools](https://github.com/gibbed/Gibbed.Borderlands3) - Tools and code for working with Borderlands 3 game files and formats.
- [ft-explorer](https://github.com/apocalyptech/ft-explorer) - GUI browser for Borderlands resource data used by BLCMM modding tool, browsing Unreal Engine structures from Borderlands 2, TPS, and Tales from the Borderlands.
- [borderlands2](https://github.com/apocalyptech/borderlands2) - Command-line save editor for Borderlands 2 and Borderlands: The Pre-Sequel that decodes the protobuf-based savegame format to JSON/text for editing character stats, inventory, currencies, and challenges, then re-encodes it back to a console/PC-playable save.
- [borderlands3-save-editor](https://github.com/sandsmark/borderlands3-save-editor) - GUI save file editor for Borderlands 3. Unmaintained since 2021; the author recommends the actively developed bl3-cli-saveedit as an alternative.
- [bl3-cli-saveedit](https://github.com/apocalyptech/bl3-cli-saveedit) - Actively maintained command-line Borderlands 3 savegame/profile editor, recommended above as the successor to the unmaintained borderlands3-save-editor.
- [BL3SaveEditor](https://github.com/FromDarkHell/BL3SaveEditor) - Desktop save and profile editor for Borderlands 3.
- [borderlands-4-save-utility](https://github.com/glacierpiece/borderlands-4-save-utility) - Save file editing utility for Borderlands 4.
- [Borderlands2PS3ProfileEditor](https://github.com/asp22/Borderlands2PS3ProfileEditor) - Python tool to modify Borderlands 2 profile data on PS3.

#### Avalanche Studios (Generation Zero)

- [ApexPredator](https://github.com/REDxEYE/ApexPredator) - Tool/library for reading Apex Engine assets. Currently supports Generation Zero. Written in C++.
- [Gibbed.JustCause4](https://github.com/gibbed/Gibbed.JustCause4) - File unpacking and asset extraction tool for Just Cause 4.
- [AE.ARC.Tool](https://github.com/Ekey/AE.ARC.Tool) - Tool for extracting ARC archives from games built on Avalanche Studios' Apex Engine.
- [JC.ARC.Tool](https://github.com/Ekey/JC.ARC.Tool) - Tool for extracting ARC archives from the Just Cause series.
- [RBM-Importer](https://github.com/Brooen/RBM-Importer) - Blender importer for Just Cause 3 `.rbm` models (many material types) and for `.mdic` static environment models and `.blo` prop/light/decal files, with textures from `.ddsc`; needs py_atl.
  - Related: [RBM-Exporter](https://github.com/Brooen/RBM-Exporter) (Blender tool that exports models to JC3's RBM format), [DDS-to-DDSC-Converter](https://github.com/Brooen/DDS-to-DDSC-Converter) (PowerShell script converting DDS to JC3's DDSC).
- [GenZ-Save-File-Editor](https://github.com/GrimChan/GenZ-Save-File-Editor) - Save file editor for Generation Zero, reading and writing the game's original save data format.
- [deca](https://github.com/kk49/deca) - Python tool for exploring, extracting and modding Avalanche APEX engine files, mainly Generation Zero and theHunter: Call of the Wild.
- [apex-resource-index](https://github.com/EonZeNx/apex-resource-index) - Resource index for Avalanche Studio Group games and Apex Engine files: tools, formats and information.
- [apex-tools-launcher](https://github.com/EonZeNx/apex-tools-launcher) - C# CLI and GUI (.NET 9) for extracting and repacking Avalanche Studios Apex Engine files, with a per-format status table: inline containers, RTPC (v1, v3), AAF, SARC (v2, v3), TOC, ADF v4 and TAB/ARC archives.
  - Earlier version: [apex-tools](https://github.com/EonZeNx/apex-tools), the C# library for extracting and repacking Avalanche Studios game files that the launcher grew out of.
- [jc-model-renderer](https://github.com/aaronkirkham/jc-model-renderer) - C++ application for modding Avalanche Engine games (Just Cause series, Generation Zero, Mad Max): views models and supports the common Avalanche file formats from 2015 on, with in-app editing and repacking.
- [ava-format-lib](https://github.com/aaronkirkham/ava-format-lib) - C++ library that parses Avalanche Studios' proprietary data formats from raw buffers; Just Cause 3 and 4 are the best tested.
- [ApexToolset](https://github.com/PredatorCZ/ApexToolset) - C++ tools for Apex Engine games: ddscConvert converts between AVTX textures (Just Cause 3/4, Generation Zero, theHunter) and DDS, and R2SmallArchive extracts RAGE 2 `.bl`/`.ee`/`.nl`/`.fl` archives.
- [ApexMax](https://github.com/PredatorCZ/ApexMax) - Apex Engine model importer plugin for 3ds Max (2012-2020).
- [Gibbed.JustCause3](https://github.com/gibbed/Gibbed.JustCause3) - Rick Gibbed's Just Cause 3 tools: archive Unpack/SmallPack/SmallUnpack/Uncompress, plus converters for ADF, property, texture, item, task and upgrade data.
- [rust-jc2-tools](https://github.com/ferrobrew/rust-jc2-tools) - Rust workspace for Just Cause 2 content: `jc2_file_formats` and `jc2_hashing` crates, a stream archive tool, glTF converter, property container and terrain tools, plus Bevy and Godot integration crates.

##### Mad Max

- [MadMax_Savegame_Editor_Project](https://github.com/Rick-Thompson/MadMax_Savegame_Editor_Project) - Reverse-engineering and save editor project for Mad Max (2015), documenting the save container format (XOR keying, header layout, integrity checksums) and the game's economy/roster tables.
- [rust-mm-tools](https://github.com/ferrobrew/rust-mm-tools) - Rust tools for Mad Max (2015) content: a file format crate with Kaitai descriptions, hashing, and ADF, effect and XLS converters.

#### Genius Sonority

*Pokémon Colosseum, Pokémon XD: Gale of Darkness.*

- [pokemon_fsys_tool](https://github.com/gamemasterplc/pokemon_fsys_tool) - Tool for FSYS archive format used in Pokémon Colosseum/XD.
- [PokemonFSYSConverter](https://github.com/vgmoose/PokemonFSYSConverter) - Program to extract .obm and textures out of .fsys files found in some GameCube/Wii titles.
- [PkmGCTools](https://github.com/TuxSH/PkmGCTools) - LibPkmGC backend library and PkmGCSaveEditor, a save file editor, for Pokémon Colosseum and Pokémon XD.
- [tdmextractor](https://github.com/NerduMiner/tdmextractor) - Archive extractor and repacker for "The Denpa Men" series (TDM1/TDM2/TDM3/TDMF archives). Can replace the usage of the existing quickbms script for The Denpa Men 3.
- [Blender HAL DAT Model Addon](https://github.com/StarsMmd/Blender-Addon-Gamecube-Models) - Blender addon for importing and exporting HAL Laboratory's GameCube .dat model format, primarily for Pokemon Colosseum and XD: Gale of Darkness, with compatibility for Super Smash Bros. Melee, Kirby Air Ride, Chibi-Robo!, and Killer7.
- [CipherSnagemEditor](https://github.com/AdamWentworth/CipherSnagemEditor) - Cross-platform .NET/Avalonia remake of the legacy Colosseum Tool and GoD Tool editors for Pokemon Colosseum and Pokemon XD: Gale of Darkness.
- [Pokemon-Colosseum-Model-Viewer](https://github.com/KaikoClanworth1/Pokemon-Colosseum-Model-Viewer) - Windows C++ viewer for Pokémon Colosseum (GameCube): browses `.fsys` archives, renders battle, NPC and map models with textures and animations, and exports them to binary FBX with skeleton and animations.

#### Genki

*Jade Cocoon: Story of the Tamamayu, Jade Cocoon 2.*

- [Jade-Cocoon-Unpacker-Repacker](https://github.com/Meos4/Jade-Cocoon-Unpacker-Repacker) - Tool to unpack and repack DATA.001 archive files from Jade Cocoon (PS1).
- [Jade-Cocoon-2-Unpacker-Repacker](https://github.com/Meos4/Jade-Cocoon-2-Unpacker-Repacker) - Tool to unpack and repack archive files from Jade Cocoon 2 (PS2).
- [Tamamayu-Monogatari-Dennou-Bijutsukan-Unpacker](https://github.com/Meos4/Tamamayu-Monogatari-Dennou-Bijutsukan-Unpacker) - Unpacker for DATA.001 archives from Tamamayu Monogatari Dennou Bijutsukan demo (PS1).
- [GUTArchiveTools](https://github.com/igorciz777/GUTArchiveTools) - Archive tools for GUT (Genki Utility) archive format used in Genki's PS2 racing games (Tokyo Xtreme Racer series, Kaido Racer, Shutokou Battle, etc.).
- [KengoPS2Tools](https://github.com/igorciz777/KengoPS2Tools) - Tools for unpacking, rebuilding, and inserting files into the FID.BIN archive format used in Genki's Kengo series (PS2).
- [GNKSoundTools](https://github.com/igorciz777/GNKSoundTools) - Sound modding tools for PS2 Genki games.
- [TXR3-Text-Editor](https://github.com/igorciz777/TXR3-Text-Editor) - Text editor for Tokyo Xtreme Racer 3.
- [jade_cocoon_reversing](https://github.com/mouzedrift/jade_cocoon_reversing) - Decompilation project for Jade Cocoon (PS1).
- [MMDL-Blender](https://github.com/tofuman0/MMDL-Blender) - Blender add-on to import Shutokou Battle Online `.mmdl` models, `.mia` textures, PRTS object-slot mappings and car-part metadata (export not implemented yet).

#### Sunborn (Girls' Frontline)

- [GFLMotionConverter](https://github.com/SuomiKP31/GFLMotionConverter) - Converts Girls' Frontline Live2D motion/physics data (extracted from Unity asset bundles via UABE) into standard Live2D Cubism motion3/physics3 files.
- [GFLFC-decryption-toolkit](https://github.com/LeonNagant/GFLFC-decryption-toolkit) - Scripts and format notes for Girls' Frontline: Fire Control: unpacks the split APKs, decrypts XOR-obfuscated UnityFS AssetBundles, parses the `SubpackageBundleInfo.fb` FlatBuffers manifest, downloads CDN subpackages and exports meshes, textures, materials and animations with UnityPy.
- [gfl-stc](https://github.com/awaken1ng/gfl-stc) - Rust parser that converts the `.stc` data tables of Girls' Frontline (mobile) to CSV, documenting the binary layout (typed column rows with a jump table) and the `stc_data.dat` update archive.

##### Girls' Frontline 2: Exilium

- [GF2AssetBundleDecryption](https://github.com/nijinekoyo/GF2AssetBundleDecryption) - Decryption/unpacking tool for Girls' Frontline 2: Exilium's Unity asset bundles.
- [GF2Decrypter](https://github.com/66hh/GF2Decrypter) - Asset decryption toolkit for Girls' Frontline 2: Exilium.
  - Tools: C# and Python Unity asset-bundle decryptors, a Lua script decryptor, a text extractor, and an audio decryptor.
- [exilium-tools](https://github.com/0x795E69D8/exilium-tools) - Tool collection for Girls' Frontline 2: Exilium: asset bundle decryption, splitting and renaming (C++), audio track and loop-metadata extraction from ACB/AWB files, subtitle extraction from USM videos, and a game update tracker that generates HTML reports.

#### Chronic Logic (Gish)

- [freegish](https://github.com/freegish/freegish) - Official open-source release of Gish (Chronic Logic, 2004), a physics-based puzzle-platformer.

#### Glu Mobile

- [glu-mobile-obb-extractor](https://github.com/ComoEstaisAmigos/glu-mobile-obb-extractor) - Extractor and format documentation for the FGIB/CBigFile_v2 container format used inside Glu Mobile's Android `.obb` expansion files, shared across many of the publisher's mobile games.

#### Goblin Dungeons

- [Goblin-Dungeons-Save-Editor](https://github.com/7e7z/Goblin-Dungeons-Save-Editor) - Python CLI that decrypts, edits and re-encrypts Goblin Dungeons' `ProgressData.save` using the game's AES-CBC keys; edits resources, equipment levels, spells and map progress.

#### God of Thunder

- [god-of-thunder](https://github.com/SheridanR/god-of-thunder) - Community-maintained port of the public-domain source release of God of Thunder (1993, DOS action-adventure by Ron Davis); requires the original game's data files, as the assets were not included in the source release.
- [god_of_thunder_save](https://github.com/synthead/god_of_thunder_save) - Ruby library for loading, editing and writing God of Thunder saved game files (`SAVEGAM1.GOT`), exposing name, health, magic, jewels, keys, score and item flags.

#### God Summoner

- [bpy_god_summoner_mobile](https://github.com/coreynguyen/bpy_god_summoner_mobile) - Blender import script for models from the Android game God Summoner.

#### Shift Up (Goddess of Victory: NIKKE)

- [NikkeViewerEX](https://github.com/bungaku-moe/NikkeViewerEX) - Interactive Spine viewer for Goddess of Victory: NIKKE character assets.
- [NikkeTools](https://github.com/svatyvabin/NikkeTools) - Encryption/decryption tool for Goddess of Victory: NIKKE's asset bundles, for extracting and re-packing modded graphical assets. See also [Nikke-NKAB-Decrypter](https://github.com/iceynano/Nikke-NKAB-Decrypter), a decrypt-only tool specifically for NKAB-signature asset bundles.
- [NikkeTools (Hiro420)](https://github.com/Hiro420/NikkeTools) - Unrelated to the asset-bundle tool above; a collection of 5 separate tools for Goddess of Victory: NIKKE.
  - Tools: Catalog (asset catalog parser), MetadataDumper, Protobuf (message dumper), StaticData (data table parser), UnLuac (Lua decompiler).
- [EpinelPS](https://github.com/EpinelPS/EpinelPS) - Private/local server for Goddess of Victory: NIKKE, reverse engineering the game's client-server protocol; resolves localized names by parsing the game's Unity asset directories.

#### Pipeworks Software (Godzilla)

- [GZ-Model-Editor](https://github.com/Digitzaki/GZ-Model-Editor) - Godzilla Blender Converter: exports Pipeworks Godzilla models (Wii/PS2 `*_Shapes.BDG`, GameCube `.CMG`) to FBX, imports edited FBX back into copied BDG/CMG files and extracts textures.
- [GZBuildr](https://github.com/Digitzaki/GZBuildr) - Python GUI bundle manager that views, extracts and rebuilds Pipeworks bundle files (handling file sizes for you).
  - Formats: `.BDG` (GameCube/Wii), `.CMG`, `.CMP`/`.CLP`/`.BDP` (PS2), `.CLF`/`.BDL` (Xbox), `.BSF`, `.CCG`.
  - Games: Godzilla: Destroy All Monsters Melee, Godzilla Unleashed (Wii/PS2), Save the Earth.
- [GZ-Sound-Manager](https://github.com/Digitzaki/GZ-Sound-Manager) - Python tool that extracts and manages Nintendo DSP audio inside `.uber`/`.sdir` containers and their `.samp` files from Godzilla Unleashed (Wii).

#### RNGeusEX Games (Goodbye Eternity)

- [EXTRActor](https://github.com/Nyarstot/EXTRActor) - Extractor for the YVANetusEX `.extra` archive format used by the visual novel Goodbye Eternity.

#### Graffiti Kingdom

- [rakugaki2](https://github.com/Nisto/rakugaki2) - Python extraction tools for Rakugaki Oukoku 2 (Graffiti Kingdom): an ARC archive extractor and a VFS extractor.

#### IMC Games (Granado Espada)

- [IESparser](https://github.com/Lectem/IESparser) - C++ parser for Granado Espada `.ies` table files, working on a single file or a folder.

#### Cygames (Granblue Fantasy Relink)

- [GBFRDataTools](https://github.com/Nenkai/GBFRDataTools) - Tools and libraries for working with Granblue Fantasy: Relink's data formats.
- [GBFRBlenderTools](https://github.com/WistfulHopes/GBFRBlenderTools) - Blender addon for importing Granblue Fantasy Relink mesh models.
- [GBFR2Blender2GBFR](https://github.com/WistfulHopes/GBFR2Blender2GBFR) - Tools for importing/exporting animations and collision data for Granblue Fantasy Relink.

##### Dragalia Lost

- [dl-model](https://github.com/dgk3593/dl-model) - Model viewer for Dragalia Lost.
- [DragaliaModTools](https://github.com/SapiensAnatis/DragaliaModTools) - Build tools for Dragalia Lost assets.
- [DLStories](https://github.com/sh0wer1ee/DLStories) - Archive and viewer for Dragalia Lost's story/dialogue text.
  - Features: Custom asset parser exporting story data to JSON, voice audio playback.
  - Languages: English, Japanese (with furigana), Simplified Chinese, Traditional Chinese.
- [DLScripts](https://github.com/sh0wer1ee/DLScripts) - Scripts for downloading, decrypting, and parsing Dragalia Lost's asset manifests, including dumping `master.a` Mono data and story assets to readable, labeled content.
- [SerializableDictionaryPlugin](https://github.com/SapiensAnatis/SerializableDictionaryPlugin) - UABEA plugin for importing and exporting the serializable-dictionary MonoBehaviour format used by Dragalia Lost and other Unity games, by the same author as DragaliaModTools above.

##### Princess Connect Re:Dive

- [priconner-bgm](https://github.com/micktu/priconner-bgm) - Extracts music/BGM from the PC version of Princess Connect Re:Dive.
- [priconne-asset-extractor](https://github.com/lskyset/priconne-asset-extractor) - Downloads, extracts, and converts assets from Princess Connect Re:Dive.
- [Priconne-Extraction-Tools-Portable](https://github.com/IZH318/Priconne-Extraction-Tools-Portable) - Portable Python GUI toolkit for Princess Connect! Re:Dive client files: restores manifest file names from `manifest.db` hashes, converts `.unity3d` bundles (textures, sprites, meshes to OBJ/MTL, audio, shaders, fonts, animations, MonoBehaviour/TextAsset story data) with an asset browser, converts `.usm` to `.mp4` and `.awb` to `.wav`, and views story data.
- [Priconne_cysp_To_skel](https://github.com/IZH318/Priconne_cysp_To_skel) - Python tools for converting Princess Connect! Re:Dive `.cysp` animation files to Spine `.skel`, with a CSV header finder for character/boss IDs.
  - See also [Sprite_Atlas_Extractor](https://github.com/IZH318/Sprite_Atlas_Extractor) for splitting a sprite atlas (PNG + JSON metadata) into individual sprites.
- [redive_master_db_diff](https://github.com/esterTion/redive_master_db_diff) - Tracks and diffs Princess Connect Re:Dive's master database and asset manifests between TruthVersion updates.
- [pcr-hash-table-rename](https://github.com/peterli110/pcr-hash-table-rename) - Go tool that renames Princess Connect Re:Dive's hashed master database table names back to their original readable names, using an older human-readable database as reference.

##### Uma Musume Pretty Derby

- [umamusume-localify](https://github.com/GEEKiDoS/umamusume-localify) - Localization plugin for Uma Musume Pretty Derby's DMM client (archived, but the base for several derivative tools below).
- [umamusume-voice-text-extractor](https://github.com/chinosk6/umamusume-voice-text-extractor) - Extracts Uma Musume Pretty Derby's voice audio files together with their corresponding text.
- [umamusume-story-patcher](https://github.com/lskyset/umamusume-story-patcher) - Extracts Uma Musume Pretty Derby's story/dialogue AssetBundles to CSV via UnityPy, and repacks translated CSV files back into the game's assets.
- [UmamusumeResponseAnalyzer](https://github.com/UmamusumeResponseAnalyzer/UmamusumeResponseAnalyzer) - Terminal.Gui-based TUI host that receives Uma Musume Pretty Derby's request/response MessagePack payloads (via a companion sender such as CarrotJuicer) and routes them to installed plugins by Gallop endpoint.
- [CarrotJuicer](https://github.com/CNA-Bld/CarrotJuicer) - Hooks the decryption function in Uma Musume Pretty Derby's `libnative.dll` (Windows DMM client) to inspect the game's MessagePack network packets.
  - See also [Riru-CarrotJuicer](https://github.com/CNA-Bld/Riru-CarrotJuicer), the same author's Android (Riru module) port hooking `libnative.so`, and [cjedb](https://github.com/CNA-Bld/cjedb), a companion data generator that reads the game's `master.mdb` database to supply additional per-event data for CarrotJuicer captures.
- [UmaEnhance](https://github.com/middlered/UmaEnhance) - `version.dll` proxy plugin for Uma Musume Pretty Derby adding gameplay customization options, built on code from CarrotJuicer and umamusume-localify above.
- [UmaViewer](https://github.com/katboi01/UmaViewer) - Unity application for viewing assets from Uma Musume: Pretty Derby.
- [UmamusumeExplorer](https://github.com/MarshmallowAndroid/UmamusumeExplorer) - GUI utility for viewing assets from Uma Musume: Pretty Derby (DMM Games or Steam install), with a file browser with search and export, an audio player with export and a live music player with export.

#### KOG (Grand Chase)

- [P3M-Importer-Exporter](https://github.com/Raitou/P3M-Importer-Exporter) - Blender importer/exporter plugin for Perfect 3D Model (`.P3M`) files used by Grand Chase.

#### Grandia: Digital Museum

- [new-parm-archives-tools](https://github.com/AngelouCurator/new-parm-archives-tools) - Python build pipeline and format research for the Grandia: Digital Museum English fan patch (archive and text/glyph codecs); ships no disc image, script text or translations.

#### Gray Design Associates

- [OpenNitemare3D](https://github.com/BBQGiraffe/OpenNitemare3D) - Reimplementation of Nitemare 3D (1994), reading the original game's data files.
- [Nitemare3D DAT Extractor](https://github.com/BBQGiraffe/Nitemare-3D-DAT-Extractor) - Extracts menu art and audio from Nitemare 3D (1994) and the Hugo's House Of Horrors series' SND.DAT/UIF.DAT archives, producing PCX images and MIDI/VOC/PCM sound files.
- [LibHugo](https://github.com/BBQGiraffe/LibHugo) - C++ library for reading image and sound data from Hugo's House Of Horrors and Nitemare 3D.
- [Hugo's House Of Horrors Midi Rip](https://github.com/BBQGiraffe/Hugos-House-Of-Horrors-Midi-Rip) - Ripped MIDI music files extracted from Hugo's House Of Horrors using the DAT Extractor above.

#### Gremlin Interactive

##### Actua Soccer

- [ActuaSoccer](https://github.com/amroibrahim/ActuaSoccer) - Code analysis notes on Gremlin Interactive's officially released Actua Soccer/Euro 96 DOS source code, covering the Watcom C++/DOS4GW toolchain needed to rebuild it and reverse-engineering findings about the game's internals.
- [acuta-soccer-mocap-viewer](https://github.com/JimMarshall35/acuta-soccer-mocap-viewer) - Viewer for Actua Soccer's proprietary motion-capture data files.

##### Hogs of War

- [OpenHoW](https://github.com/hogsy/OpenHoW) - Open-source reimplementation of Gremlin Interactive's Hogs of War (PC/PSX) that reads and renders the original game's data files.
- [Pigs of Worldwar](https://github.com/senyaak/pigs-of-worldwar) - Fan-made remake engine for Hogs of War, built with Electron, TypeScript, and Three.js; reads the original game's assets (does not distribute them).

##### Realms of the Haunting

- [roth_ripper](https://github.com/Yagotzirck/roth_ripper) - Resource extractor for Realms of the Haunting (1996, DOS).

##### Strike Series (Desert Strike, Jungle Strike, Urban Strike)

- [StrikeLZSS](https://github.com/infval/StrikeLZSS) - LZSS compressor/decompressor for Desert Strike, Jungle Strike, and Urban Strike (Sega Mega Drive/Genesis).
- [Jungle Strike (SNES) Static Recomp](https://github.com/Junior-Jones/Jungle-Strike-SNES-Static-Recomp) - Static recompilation of the SNES port of Jungle Strike into a native Windows executable; no ROM included.

##### Zool

- [zool2](https://github.com/hitchhikr/zool2) - Complete disassembly of the Amiga CD32 game Zool 2 by Gremlin Graphics, decoded well enough to be reassembled into a fully working game; includes Windows tools, batch scripts, and all original game assets.

##### Whiplash / Fatal Racing

- [ROLLER](https://github.com/FatalDecomp/ROLLER) - Reverse engineering and reimplementation of Gremlin Interactive's Whiplash/Fatal Racing (1995), building and running the original DOS game (using assets from a retail CD image) on modern PCs with SDL; a matching-instruction decompilation is developed in the companion [ROLLER-matching](https://github.com/FatalDecomp/ROLLER-matching) repo.
- [Whiptools](https://github.com/FatalDecomp/Whiptools) - Tools for decoding, encoding, and viewing Whiplash/Fatal Racing game files.
  - Formats: .BM/.DRH (textures), .PAL (palettes), .RAW/.RBP/.RFR/.RGE/.RSS (audio), .HMP (MIDI), .KC (cheat audio), .TRK, FATAL.INI/PASSWORD.INI.
  - Features: Unmangling/mangling, bitmap and palette extraction/conversion, audio conversion to WAV, HMP MIDI repair, image-to-texture conversion.
- [TrackEditor](https://github.com/FatalDecomp/TrackEditor) - Whiplash/Fatal Racing track editor and OBJ/glTF resource converter, built on the ROLLER engine core; edits track geometry, surfaces, signs, audio triggers, and moving stunts.

##### Top Gear

- [Top Gear (SNES) Static Recomp](https://github.com/Junior-Jones/Top-Gear-SNES-Static-Recomp) - Static recompilation of Top Gear (SNES) into a native Windows executable; no ROM included.

##### Monty on the Run

- [monty-on-the-run](https://github.com/Dave-Agent/monty-on-the-run) - Fully commented KickAssembler reconstruction of Monty on the Run (C64, 1985); assembled output is byte-identical to the original tape release.

#### Grezzo

*Ocarina of Time 3D, Majora's Mask 3D, Luigi's Mansion remake, Ever Oasis.*

- [io_scene_cmb](https://github.com/M-1-RLG/io_scene_cmb) - Blender add-on for Grezzo's "Ctr Model Binary" (CMB) format.
- [noclip.website (OoT3D)](https://github.com/magcius/noclip.website/tree/main/src/OcarinaOfTime3D) - In-browser Ocarina of Time 3D viewer.
- [noclip.website (Luigi's Mansion 3D)](https://github.com/magcius/noclip.website/tree/main/src/OcarinaOfTime3D) - In-browser Luigi's Mansion 3D viewer, sharing Grezzo's CMB/ZAR/ZSI loader with the OoT3D and Majora's Mask 3D viewers.
- [MeltyTool (Grezzo)](https://github.com/MeltyPlayer/MeltyTool/tree/main/FinModelUtility/Libraries/Grezzo) - Grezzo format viewer/exporter.
- [N3DSCmbViewer](https://github.com/xdanieldzd/N3DSCmbViewer) - Viewer for 3DS CMB models.
- [Scarlet](https://github.com/xdanieldzd/Scarlet) - General purpose 3DS/Vita game tool.
- [Gar/Zar UnPacker](https://gbatemp.net/threads/release-gar-zar-unpacker-v0-1.385264/) - Archive unpacker for Ocarina of Time 3D and Majora's Mask 3D.
- [Switch-Toolbox](https://github.com/KillzXGaming/Switch-Toolbox/tree/master/File_Format_Library/FileFormats/Grezzo) - A tool to edit many video game file formats
- [GARTool](https://github.com/efimandreev0/GARTool) - Tool tested with Ever Oasis and Luigi's Mansion.
- [irarc_unpacker](https://github.com/efimandreev0/irarc_unpacker) - Unpacker for IRARC archive format from Blaster Master Zero and Azure Striker Gunvolt (3DS).
- [luigi_gmsg](https://github.com/rozenmad/luigi_gmsg) - Unpacker/repacker for `gmsg` message/text files from Luigi's Mansion (3DS remake). See also [ever_oasis_gmsg](https://github.com/rozenmad/ever_oasis_gmsg), the same author's equivalent tool for Ever Oasis's `gmsg` files.

#### Golden Era Games (Grimoire: Heralds of the Winged Exemplar)

- [GrimoireDigiMusicDLL](https://github.com/Solanacean/GrimoireDigiMusicDLL) - Wrapper DLL for Grimoire: Heralds of the Winged Exemplar that adds support for MP3-encoded music.

#### Growtopia

- [Growtopia-Things](https://github.com/badewen/Growtopia-Things) - C++ deserializers for Growtopia world data and the `items.dat` item database.
- [py-deltaparser](https://github.com/cernodile/py-deltaparser) - Python tool for extracting Growtopia's item database (`items.dat`) format. (Archived.)
- [gtworld-r](https://github.com/CLOEI/gtworld-r) - Rust library for parsing and serialising Growtopia world tile data, using the items.dat parser (`gtitem-r`).

#### GSC Game World

##### S.T.A.L.K.E.R

- [Geometry Decompiler plugin for 3dsmax](https://www.moddb.com/games/stalker/downloads/geometry-decompiler-plugin-for-3dsmax) - This plugin is designed to import into 3ds Max (works with versions 7-8, not tested on version 9) map geometry files of the game STALKER"
- [STALKER game archives unpacker](https://www.moddb.com/mods/old-good-stalker-evolution/downloads/stalker-game-archives-unpacker) - Needed for unpacking game archives - if you want to try to install russian version of mod - you'll need this.
- [STALKER Extractor](https://www.moddb.com/games/stalker/downloads/stalker-extractor) - STALKER database extractor. Compatible with all game versions. Allows choosing files to extract.
- [LtxParser](https://github.com/JKAnderson/LtxParser) - C# library for loading .ltx trees from the STALKER series.
- [S.T.A.L.K.E.R Mod Tool](https://www.moddb.com/games/stalker/downloads/stalker-mod-tool) - NOT MY ADDON! The S.T.A.L.K.E.R mod tool used to extract the files from the .db files. Place all gamedata files into a folder called old once you have extracted every .db to a folder called gamedata in stalkers main directory like. G:\program files\THQ\S.T.A.L.K.E.R. - Shadow of Chernobyl\gamedat...
- [Unpack Pack xr files Stalker (S.T.A.L.K.E.R.: Call of Pripyat)](https://www.moddb.com/games/stalker-call-of-pripyat/downloads/unpack-pack-xr-files-stalker) - Gathered most of the pearl scripts into a heap and adapted them to a single library. The archives are all taken from the AMK website, and re-uploaded here because they were on a Yandex disk
- [XRay Exporter v2.03 (S.T.A.L.K.E.R. Shadow of Chernobyl)](https://www.moddb.com/games/stalker/downloads/xray-exporter-v203) - Official SDK 0.4 export plugins for 3ds Max 7, 8, 9, 2008, 2009, 2010, 2011, LightWave 3D 7.5 and 8.0, and Maya 7, 8, 8.5, 2008, 2009, 2010. In addition, missing libraries have been added.
- [XRay Exporter v2.03 (S.T.A.L.K.E.R.: Call of Pripyat)](https://www.moddb.com/games/stalker-call-of-pripyat/downloads/xray-exporter-v2031) - Official export plugins for SDK 0.5, 0.6, 0.7 for 3ds Max 8, 9, 2008, 2009, 2010, 2011, LightWave 3D 8.0 and Maya 7, 8, 8.5, 2008, 2009, 2010. Also added missing libraries.
- [X-ray game asset tools pack FINAL](https://www.moddb.com/games/stalker/downloads/x-ray-game-asset-tools-pack-final) - Complete toolset for editing all aspects of S.T.A.L.K.E.R. games. Includes: AI Wrapper 2.2 (compiling AI levels), converter (geometry and models), ACDC pack (editing all.spawn), and Milkshape/Maya plugins....
- [Clear Sky: Game Database Unpacker](https://www.moddb.com/games/stalker/downloads/clear-sky-game-database-unpacker) - This utility allows you to unpack all the game files.
- [STALKER utilities pack](https://www.moddb.com/games/stalker/downloads/stalker-utilities-pack) - Tool for editing LTX configuration files in S.T.A.L.K.E.R. games.
- [Updated Milkshape plugin](https://www.moddb.com/games/stalker/downloads/updated-milkshape-plugin) - Updated Milkshape plugin for S.T.A.L.K.E.R. (dated 01/08/2016).
- [Database converter (S.T.A.L.K.E.R.: Call of Pripyat)](https://www.moddb.com/mods/call-of-chernobyl/downloads/cop-coc-db-converter) - COP/COC converter, which unpacks db files to gamedata files.
- [Extractor de archivos para S.T.A.L.K.E.R.: Shadow of Chernobyl](https://www.moddb.com/games/stalker/downloads/extractor-de-archivos-para-stalker-shadow-of-chernobyl) - Lightweight program for extracting all files from S.T.A.L.K.E.R.: Shadow of Chernobyl for modding purposes.
- [General X Ray SDK CS-CoP Tools (S.T.A.L.K.E.R.: Call of Pripyat)](https://www.moddb.com/games/stalker-call-of-pripyat/downloads/general-x-ray-sdk-tools) - General X Ray SDK Tools. This archive contains dds2tgaLE X-Ray game asset converter 02 june 2011 rev10192 Fake flatness CS&CoP; Compilers 2010 v3.0
- [blender-xray](https://github.com/PavelBlend/blender-xray) - Blender import/export addon for S.T.A.L.K.E.R. X-Ray Engine formats (OGF, OMF, ANM, SKL, SKLS), enabling extraction and manipulation of STALKER game assets.
- [OpenXRay](https://github.com/OpenXRay/xray-16) - Community-maintained, improved version of GSC Game World's X-Ray Engine (S.T.A.L.K.E.R.: Shadow of Chernobyl / Clear Sky / Call of Pripyat) that loads and renders the original games' assets and archives.
- [deepshadows-file-formats](https://github.com/AlexKimov/deepshadows-file-formats) - File formats, plugins, and tools for games by Deep Shadows (pre-merger with GSC Game World).
- [bumpx](https://github.com/iOrange/bumpx) - Generates bump/bump# textures from normal, gloss, and height maps for S.T.A.L.K.E.R and Metro 2033 build 375.
- [OGSR-Engine](https://github.com/OGSR/OGSR-Engine) - Actively maintained fork/continuation of the X-Ray Engine (S.T.A.L.K.E.R.) with extensive bugfixes and feature additions, reading original S.T.A.L.K.E.R. game data.
- [ixray-1.6-stcop](https://github.com/ixray-team/ixray-1.6-stcop) - Actively maintained, modernized continuation of the X-Ray engine (S.T.A.L.K.E.R.), reading the series' original game data files. See also [ixray-1.5-stcs](https://github.com/ixray-team/ixray-1.5-stcs), the same team's stable X-Ray 1.5 branch.
- [XRF Tools](https://github.com/xray-forge/xrf-tools) - Modern open-source desktop application and CLI toolkit for reading, validating, editing, packing, and converting assets for S.T.A.L.K.E.R.: Call of Pripyat-style X-Ray games.
  - Formats: X-Ray archive volumes, LTX configs (dialog trees, quests, info portions, character profiles), OGF models/OMF motions (with 3D preview), spawn files, icon sprite sheets, DDS/THM textures, particle libraries, translations.
  - Features: Windows desktop app plus cross-platform `xrf-cli` for scripted/CI workflows, with JSON reports for automation.

#### ArenaNet (Guild Wars)

- [GuildWarsMapBrowser](https://github.com/Jonathan-Greve/GuildWarsMapBrowser) - Browser and explorer for Guild Wars' `.dat` file, with search and filtering of the internal file formats it contains.
- [dat_files_searcher](https://github.com/Jonathan-Greve/dat_files_searcher) - Searches decompressed Guild Wars `.dat` files for specific byte sequences; companion tool to GuildWarsMapBrowser, which can export the files in decompressed form.
- [GuildWarsFVF_and_filenames](https://github.com/Jonathan-Greve/GuildWarsFVF_and_filenames) - Code for converting the `.dat` file's internal FVF (flexible vertex format) to the actual DirectX 9 FVF, plus routines for decoding and encoding Guild Wars' internal filename hashes.
- [GWSM](https://github.com/Jonathan-Greve/GWSM) - Shared-memory library that streams live Guild Wars client data (via FlatBuffers) into other processes for interop. See also [GWSMController](https://github.com/Jonathan-Greve/GWSMController), which combines GWSM with GuildWarsMapBrowser's map data to render in-game actors/agents on 3D maps in real time.
- [GWDatBrowser](https://github.com/kytulendu/GWDatBrowser) - Browses the contents of Guild Wars' `.dat` file. Originally by Irina, mirrored from the Xentax forum.

##### Guild Wars 2

- [Gw2Browser](https://github.com/rhoot/Gw2Browser) - Browser and extractor for Guild Wars 2's `.dat` file, viewing and exporting the proprietary formats it contains.
- [gw2_reverse](https://github.com/ahom/gw2_reverse) - Collection of tools for reverse engineering and extracting Guild Wars 2 `.dat` files.
- [gw2formats](https://github.com/rhoot/gw2formats) - Type-safe C++ library for reading Guild Wars 2's internal file formats.
- [gw2re](https://github.com/daegalus/gw2re) - Community collection of tools and research reverse engineering the Guild Wars 2 DAT file and the custom formats contained within.
- [gixxcel](https://github.com/thatshaman/gixxcel) - Decodes and archives Guild Wars 2 STRS (string table) files extracted from DAT archives.
- [gw2dattools](https://github.com/kytulendu/gw2dattools) - Collection of tools for building programs that work with the Guild Wars 2 dat file.
- [gw2rustbrowser](https://github.com/webfussel/gw2rustbrowser) - Rust reimplementation of Gw2Browser for browsing the contents of `Gw2.dat`.

#### Aurogon (Gujian)

- [GuJian3Manager](https://github.com/Kaplas80/GuJian3Manager) - Extracts, repacks, and decrypts Gujian 3 (古剑奇谭三) data files (Oodle-compressed, XXTEA-encrypted .xxx files).

#### Gunparade March

- [gpm-tool](https://github.com/Davermouse/gpm-tool) - Browser-based tool for Gunparade March (PS1) `.BIN` images: view and edit story event scripts, browse the game's compressed textures, and save a modified `.BIN`.

### H

#### Sulake (Habbo Hotel)

- [Chroma](https://github.com/Quackster/Chroma) - Furniture renderer for Habbo's SWF client assets; loads a `hof_furni` SWF and renders it through a web front-end. See also [Chroma4j](https://github.com/Quackster/Chroma4j), a Java rewrite with a TeaVM/WebAssembly browser deployment that renders furni SWFs entirely client-side.
- [FurnidataParser](https://github.com/Quackster/FurnidataParser) - .NET library (with a Java port) for downloading and parsing Habbo furnidata, covering both the classic XML furnidata format and the non-standard chunked JSON-like format used by newer clients.
- [UnityExtractor](https://github.com/Quackster/UnityExtractor) - Extracts Habbo's Unity-client furniture assets using AssetStudio.
- [Avatara](https://github.com/Quackster/Avatara) - Habbo figure avatar imager, rendering avatar images from figure codes, figuredata.xml, and clothing SWFs across 2007-2013 era assets. See also [Avatara4j](https://github.com/Quackster/Avatara4j), a Java port.
- [Badger](https://github.com/Quackster/Badger) - Habbo badge imager library, rendering badge images from badge codes for both Shockwave-era and modern/guild badge resource formats.
- [HabboGifTransparencyFixer](https://github.com/Quackster/HabboGifTransparencyFixer) - Rewrites a `.gif`'s color-table bytes so transparency renders correctly in Habbo's Shockwave client, working around a client quirk not exposed by standard image-editing APIs.
- [habbo-shockwave-client-sources](https://github.com/branw/habbo-shockwave-client-sources) - Collection of decompiled Habbo Hotel Shockwave client releases (Lingo decompiled via ProjectorRays), presented as commits in a git repository for easy cross-version diffing; inspired by and building on [Quackster's habbo_src](https://github.com/Quackster/habbo_src).

#### Hacknet

- [Hacknet_Save_Editor](https://github.com/TesterNaN/Hacknet_Save_Editor) - Python/Tkinter save editor for Hacknet XML saves: edit node IPs, names, passwords, ports and trace/proxy times, browse and edit each node's file system, create custom nodes with daemons, and encrypt/decrypt `.dec` files.

#### Supergiant Games (Hades, Pyre, Transistor)

- [deppth](https://github.com/quaerus/deppth) - Python CLI and library to decompress, extract, and pack the package files of Transistor, Pyre, and Hades, including sprite sheets (LZF for Transistor/Pyre, LZ4 for Hades).
- [CG3H](https://github.com/Enderclem0/CG3H) - Extracts, edits and repacks Hades II 3D models and textures (mesh edits, new meshes, bone weights in Blender, textures, animation curves) into non-destructive Hell2Modding packages.
- [BastionMod](https://github.com/Lyrositor/BastionMod) - Python/C++ tool for Supergiant Games' Bastion (Linux/Mac `Content` folder layout, not the Windows one) that extracts audio (music and narration) and graphics (tilesets, character animations) from the game data, with a compile mode for inserting edits back.

#### Haggard Games

- [gh-file-formats](https://github.com/AlexKimov/gh-file-formats) - File formats and hex-editor templates for Haggard Games titles.

#### HAL Laboratory

*Kirby, Super Smash Bros series.*

- [FDGH-Converter](https://github.com/RoadrunnerWMC/FDGH-Converter) - Converter for FDGH files from HAL Laboratory games.

##### Kirby

- [KirbyAirRideTools](https://github.com/LuigiBlood/KirbyAirRideTools) - Tools for Kirby Air Ride file formats.
- [k64cs-project](https://github.com/shygoo/k64cs-project) - Hacking tools and notes for Kirby 64: The Crystal Shards. Includes web-based model viewer, Collada DAE to Kirby64 geometry converter, ROM/RAM structure notes, and debugger scripts.
- [noclip.website (Kirby Air Ride)](https://github.com/magcius/noclip.website/tree/main/src/KirbyAirRide) - In-browser Kirby Air Ride viewer.
- [noclip.website (Kirby's Return to Dream Land)](https://github.com/magcius/noclip.website/tree/main/src/rres) - In-browser Kirby's Return to Dream Land viewer.
- [RDLMINT](https://github.com/firubii/RDLMINT) - Disassembler and assembler for Kirby's Return to Dream Land's MINT bytecode. Can unpack and disassemble MINT Archives, and recompile and repack MINT XBIN scripts.
- [kirbydreamland (decomp)](https://github.com/huderlem/kirbydreamland) - Matching disassembly of Kirby's Dream Land (Game Boy).
- [kirby64 (decomp)](https://github.com/Kirby64Ret/kirby64) - Work-in-progress decompilation of Kirby 64: The Crystal Shards (N64).
- [mint-explorer](https://github.com/FireyFly/mint-explorer) - Tool for exploring archive/package files for the Mint scripting engine found in various games, notably the Kirby series. Parses packages, files, classes, and methods. Complements RDLMINT above for MINT bytecode work.
- [tristar](https://github.com/devinacker/tristar) - Map viewer for Kirby: Triple Deluxe and Kirby's Return to Dream Land, reading a Wii disc image or decrypted RomFS dump.
- [kale](https://github.com/devinacker/kale) - Kirby's Adventure Level Editor (KALE), a C++/Qt tool for editing Kirby's Adventure (NES) level data.
- [kdceditor](https://github.com/devinacker/kdceditor) - Kirby's Dream Course / Kirby Bowl level editor (C++/Qt), reading and writing the game's level data format.
- [MApRX](https://github.com/wwylele/MApRX) - Qt map editor for Kirby Super Star Ultra (Nintendo DS), editing maps, tilesets and scripts with a make-ROM dialog; early-stage.
- [SqueakSquash](https://github.com/wwylele/SqueakSquash) - Windows map editor for Kirby: Squeak Squad (Nintendo DS) with ROM info and ROM rebuilding dialogs; the repo contains Chinese-language UI text.
- [kar (decomp)](https://github.com/doldecomp/kar) - Decompilation of Kirby Air Ride.
- [katam (decomp)](https://github.com/jiangzhengwenjz/katam) - Work-in-progress matching decompilation of Kirby & The Amazing Mirror (Game Boy Advance, USA).
- [kirby-color](https://github.com/aquova/kirby-color) - Web-based palette editor for recoloring Kirby across several Kirby-series ROMs, with presets based on *Kirby and the Amazing Mirror*'s alternate colors.
- [KA-Rando](https://github.com/aquova/KA-Rando) - Randomizer for Kirby's Adventure (NES), randomizing level order, enemy abilities, and Kirby's color via a web interface; complements [kale](https://github.com/devinacker/kale) above for editing the game's level data format.
- [KNDL-Rando](https://github.com/aquova/KNDL-Rando) - Enemy-ability randomizer for Kirby: Nightmare in Dream Land (GBA).
- [Kirby-and-the-Forgotten-Land-Filter.bin-Tool](https://github.com/Dhamp1r/Kirby-and-the-Forgotten-Land-Filter.bin-Tool) - Unpacker/packer for Kirby and the Forgotten Land's `Filter.bin` file, used to add custom font characters.
- [key (decomp)](https://github.com/Swiftshine/key) - Work-in-progress matching decompilation of Kirby's Epic Yarn (Wii).
- [Quilt](https://github.com/Swiftshine/Quilt) - Kirby's Epic Yarn (Wii) modding tool with a level editor (collisions, gimmicks, enemies), a `.bgst3` level graphics editor and `.gfa` archive extraction; pairs with the [key-objectdb](https://github.com/Swiftshine/key-objectdb) object database.
- [mneb-tool](https://github.com/Swiftshine/mneb-tool) - Rust CLI that animates or converts Kirby's Epic Yarn MNEB files to JSON.
- [kirbyLzRle](https://github.com/romhack/kirbyLzRle) - Mixed LZ-RLE compression tool for HAL Laboratory games.

##### Super Smash Bros.

- [slippi-ssbm-asm](https://github.com/project-slippi/slippi-ssbm-asm) - Assembly tools for Super Smash Bros. Melee Slippi format.
- [rdb_tool](https://github.com/Raytwo/rdb_tool) - Tool for patching RDB files in Super Smash Bros. Ultimate. Allows patching files into RDB archives using file hash-based syntax.
- [ARCropolis](https://github.com/Raytwo/ARCropolis) - Modding framework for loading and managing community-made mods and plugins for Super Smash Bros. Ultimate. Powered by Skyline for Switch homebrew.
- [skyline](https://github.com/skyline-dev/skyline) - Environment for runtime hooking and code patching within Super Smash Bros. Ultimate. Provides linking, runtime hooking, and code patching capabilities for Switch homebrew modding.
  - See also [cargo-skyline](https://github.com/jam1garner/cargo-skyline), a cargo subcommand for building Skyline plugins, and [orbits](https://github.com/blu-dev/orbits), a general-purpose LayeredFS crate used by Skyline plugins for physical/patch/virtual file layering.
- [StudioSB](https://github.com/Ploaj/StudioSB) - Model application for Super Smash Bros. Ultimate. Work-in-progress tool for viewing and working with SSBU model files.
- [smash-ultimate-blender](https://github.com/ssbucarlos/smash-ultimate-blender) - Blender plugin for importing and exporting Super Smash Bros. Ultimate models, materials, textures, animations and swing files (`.numdlb`, `.numshb`, `.nusktb`, `.numatb`, `.nutexb`, `.nuanmb`, `swing.prc` and others).
- [Sm4shExplorer](https://github.com/jam1garner/Sm4shExplorer) - Tool for managing the file-system of Super Smash Bros. for Wii U.
- [smash-arc](https://github.com/jam1garner/smash-arc) - Library for working with Super Smash Bros. Ultimate's ARC format.
- [prc-rs](https://github.com/ultimate-research/prc-rs) - Rust crate for reading/writing `.prc` param files in Super Smash Bros. Ultimate.
- [archive-hashes](https://github.com/ultimate-research/archive-hashes) - Database of cracked filesystem hashes for Super Smash Bros. Ultimate's data.arc, used to recover original file paths inside the archive.
- [param-labels](https://github.com/ultimate-research/param-labels) - Community-maintained hash label lists for Super Smash Bros. Ultimate's parameter (`.prc`) files, plus labels for motion_list, bgm_property, commonsoundtable, soundlabelinfo, `.sqb` and article data, with a script that tests the hashes.
- [xmb_lib](https://github.com/ultimate-research/xmb_lib) - Rust library and `xmb` command-line tool for converting Super Smash Bros. Ultimate (and some Smash 4) `.xmb` files to and from XML.
- [eff_lib](https://github.com/ultimate-research/eff_lib) - Rust libraries and command-line tools for converting Super Smash Bros. Ultimate `.eff` effect files to and from JSON (`eff_lib_json`, `eff_data_json`).
- [motion_lib](https://github.com/ultimate-research/motion_lib) - Rust library for Super Smash Bros. Ultimate `motion_list.bin` files, with the `yamlist` tool to convert them to YAML and back.
- [file-format-docs](https://github.com/ultimate-research/file-format-docs) - 010 Editor-style binary templates documenting Super Smash Bros. Ultimate formats: ARC (`arc300`, decompressed table), `lopus`, `nus3audio`, `param` and `shpcanim`.
- [UltimateModManager](https://github.com/ultimate-research/UltimateModManager) - Nintendo Switch homebrew for Super Smash Bros. Ultimate that dumps `data.arc`, installs mod files into it with backups of the originals, and transfers mods over FTP.
- [ssbu-arc-extract](https://github.com/FIX94/ssbu-arc-extract) - Extracts and injects files from Super Smash Bros. Ultimate's data.arc.
- [BrawlLib](https://github.com/libertyernie/brawltools) - Library for reading/writing file formats from Super Smash Bros. Brawl and other Wii games.
- [BrawlCrate](https://github.com/soopercool101/BrawlCrate) - BrawlBox fork (BrawlCrateLib) aiming to ease modding of Super Smash Bros. Brawl; the README credits BrawlBox and BrawlLib to Kryal, BlackJax96, and libertyernie.
  - Plugins: [BrawlCratePlugins](https://github.com/markymawk/BrawlCratePlugins) (BrawlAPI scripts for BRRES/PAC work such as battle portrait and stock icon export, MenuRule CLR0 copying and texture sorting) and the older [BrawlInstallerPlugins](https://github.com/squidgy617/BrawlInstallerPlugins) (installs and extracts BrawlEX characters, costumes, stages and music; superseded by BrawlInstaller).
- [BrawlBuilder](https://github.com/mogzol/BrawlBuilder) - GUI tool for building modded Super Smash Bros. Brawl ISOs, with support for custom SFX .sawnd files and alternate stages.
- [Smash-Forge](https://github.com/jam1garner/Smash-Forge) - Open source editor for Super Smash Bros. 4 file formats.
- [smash3ds-tools](https://github.com/yellows8/smash3ds-tools) - `smash3ds_replaytool.c`, a tool for Super Smash Bros. for 3DS replays stored in extdata, mainly for updating their checksum.
- [Sm4sh-Tools](https://github.com/Sammi-Husky/Sm4sh-Tools) - Suite of tools for Super Smash Bros. 4 files.
  - Tools: DTLS (3DS/Wii U DT archive extractor/patcher), PACKManager (.pac archive packer/unpacker for .omo animations), PARAM (param file editor), FITX (ACMD script (de)compiler), SM4SHCommand (moveset editor with model/animation/hitbox preview).
- [sm4sh_lib](https://github.com/ScanMountGoat/sm4sh_lib) - Rust libraries for Super Smash Bros. 4 (Wii U) file formats and rendering, with a companion [Blender addon](https://github.com/ScanMountGoat/sm4sh_blender) for importing/exporting models and animations, and [sm4sh_model_py](https://github.com/ScanMountGoat/sm4sh_model_py) Python bindings.
- [Smash-4-3DS-Doc](https://github.com/smb123w64gb/Smash-4-3DS-Doc) - Documentation and scripts for Super Smash Bros. for Nintendo 3DS modding and formats: 010 Editor templates for BCH and MBN models and an ImHex pattern for `lst`, MBN/MBM to OBJ and SMD converters (and SMD/OBJ-to-MBN builders), a SARC script, and an ARM assembly patch for the stage ID table.
- [smash-fnv](https://github.com/jam1garner/smash-fnv) - Rust library for reading and writing sound_volume_fighter_num_table.fnv files from Super Smash Bros. for Nintendo 3DS and Wii U and Super Smash Bros. Ultimate.
- [smash-sli](https://github.com/jam1garner/smash-sli) - Rust library for reading and writing soundlabelinfo.sli files from Super Smash Bros. Ultimate.
- [smash-csb](https://github.com/jam1garner/smash-csb) - Rust library for reading and writing commonsoundtable.csb files from Super Smash Bros. Ultimate.
- [BrawlStageManager](https://github.com/libertyernie/BrawlStageManager) - Stage (.pac/.rel) and song (.brstm) managers for Brawl mods.
- [smash-bgm-property](https://github.com/jam1garner/smash-bgm-property) - Rust library for reading and writing bgm_property.bin files from Super Smash Bros. Ultimate.
- [ArcExplorer](https://github.com/ScanMountGoat/ArcExplorer) - File browser and extractor for Super Smash Bros. Ultimate's data.arc file. Supports Windows, macOS, and Linux with network connection support.
- [ssbh_data_py](https://github.com/ScanMountGoat/ssbh_data_py) - Python bindings to the ssbh_data Rust library for reading/writing Super Smash Bros. Ultimate's SSBH model, skeleton, animation, and material formats.
- [ssbh_editor](https://github.com/ScanMountGoat/ssbh_editor) - Application for viewing, editing, and validating Super Smash Bros. Ultimate models, built on the ssbh_wgpu rendering library.
- [ssbh_wgpu](https://github.com/ScanMountGoat/ssbh_wgpu) - Rust WGPU renderer for Super Smash Bros. Ultimate models, animations and Nutexb textures (`ssbh_wgpu`, `nutexb_wgpu`, plus viewer apps), the rendering library behind ssbh_editor.
- [wifisafe_anim_splicer](https://github.com/ssbucarlos/wifisafe_anim_splicer) - Rust CLI that splices a modified Super Smash Bros. Ultimate `.nuanmb` animation with the vanilla one so hitbox-bone transform data stays byte-identical ("wifi-safe"), with batch mode.
- [ultimate_tex](https://github.com/ScanMountGoat/ultimate_tex) - Texture conversion tool for Super Smash Bros. Ultimate's Nutexb texture format.
- [Smush-Material-Research](https://github.com/ScanMountGoat/Smush-Material-Research) - Research and documentation of Super Smash Bros. Ultimate's material and rendering data (MATL/shader parameters).
- [Smush-LUT](https://github.com/ScanMountGoat/Smush-LUT) - Tool for creating color-grading 3D LUTs compatible with Super Smash Bros. Ultimate's post-processing format.
- [ArcCross](https://github.com/Ploaj/ArcCross) - File extractor for Super Smash Bros. Ultimate's ARC file. Replaced by ArcExplorer but useful for data.arc files prior to game version 5.0.
- [arc-fuse](https://github.com/jam1garner/arc-fuse) - FUSE wrapper for Super Smash Bros. Ultimate's ARC filetype.
- [HSDLib](https://github.com/Ploaj/HSDLib) - Library for HAL's HSD format (used in Super Smash Bros Melee).
- [MeleeMedia](https://github.com/Ploaj/MeleeMedia) - Media extractor for Super Smash Bros Melee.
- [noclip.website (Melee)](https://github.com/magcius/noclip.website/tree/main/src/SuperSmashBrosMelee) - In-browser Melee stage viewer.
- [noclip.website (Super Smash Bros Brawl)](https://github.com/magcius/noclip.website/tree/main/src/rres) - In-browser Super Smash Bros Brawl viewer.
- [noclip.website (SYSDOLPHIN)](https://github.com/magcius/noclip.website/tree/main/src/SYSDOLPHIN) - In-browser SYSDOLPHIN format viewer.
- [MeltyTool (Sysdolphin)](https://github.com/MeltyPlayer/MeltyTool/tree/main/FinModelUtility/Libraries/Sysdolphin) - Sysdolphin format viewer/exporter.
- [Melee DAT format](https://smashboards.com/threads/melee-dat-format.292603/) - Documentation for Melee's DAT format.
- [DATReaderC](https://github.com/EstevanBR/DATReaderC) - A C program that reads a .dat file (Super Smash Bros. Melee)
- [ssb-decomp-re (decomp)](https://github.com/vetritheretri/ssb-decomp-re) - Matching decompilation of Super Smash Bros. (N64).
- [BattleShip](https://github.com/JRickey/BattleShip) - Native PC/Mac/Linux port of Super Smash Bros. (N64), built on ssb-decomp-re's decompilation.
- [smash64r](https://github.com/zestydevy/smash64r) - Static recompilation of Super Smash Bros. (N64) into a native executable for Windows/Linux, built on the Zelda64Recomp toolchain.
- [ssbfile](https://github.com/tehzz/ssbfile) - Rust command-line utility to export data files by file ID from a Super Smash Bros. 64 ROM, as raw data, decompressed data, or decompressed and relocated data (with optional relocation listing).
  - Also by the same author: [halld](https://github.com/tehzz/halld), a linker for HAL's "relocatable data" format in Super Smash Bros. 64 that links binary files and relocatable ELF objects (optionally compressing them) from a JSON script.
- [ssb64-image-file-util](https://github.com/tehzz/ssb64-image-file-util) - Browser-based tool to view, add, and edit images in Super Smash Bros. 64's vpk image files and sprite banks.
- [melee (decomp)](https://github.com/doldecomp/melee) - Matching decompilation of Super Smash Bros. Melee.
- [melee-pc](https://github.com/999sian/melee-pc) - Native PC/Linux/macOS/Android/iOS port of Super Smash Bros. Melee (NTSC-U 1.02), built on doldecomp/melee's decompilation and the aurora GX/OS/PAD/DVD/CARD/THP compatibility layer; requires the user's own disc image.
- [brawl (decomp)](https://github.com/doldecomp/brawl) - Matching decompilation of Super Smash Bros. Brawl.
- [Smash 4 CSS Database Editor](https://github.com/Cuyler36/Smash-4-CSS-Database-Editor) - Editor for Super Smash Bros. 4 character database file (ui_character_db.bin).
- [SSB4-File-Format-Documentation](https://github.com/jam1garner/SSB4-File-Format-Documentation) - Documentation of Super Smash Bros. 4 (Wii U) file formats, including GTX image files.
- [brawllib_rs](https://github.com/rukai/brawllib_rs) - Rust library and reimplementation of BrawlLib for reading Super Smash Bros. Brawl file formats.
- [brawl_to_pf_sandbox](https://github.com/rukai/brawl_to_pf_sandbox) - Uses brawllib_rs to export Super Smash Bros. Brawl fighter data (extracted from a disc dump) into a package for the PF Sandbox platform fighter.
- [arc-network](https://github.com/jam1garner/arc-network) - Skyline plugin providing network access to Super Smash Bros. Ultimate's data.arc file, for use with ARC browsing/extraction tools.
- [minecraft-stdat-viewer](https://github.com/jam1garner/minecraft-stdat-viewer) - Viewer for Super Smash Bros. Ultimate's Minecraft stage breakable-block (stdat) format.
- [smash-svt](https://github.com/jam1garner/smash-svt) - Rust library for reading and writing sound_volume_table.svt files from Super Smash Bros. for 3DS/Wii U and Ultimate.
- [smush-file](https://github.com/jam1garner/smush-file) - Library and CLI for identifying/describing files from Super Smash Bros. Ultimate's smush container format.
- [smash-minecraft-skins](https://github.com/jam1garner/smash-minecraft-skins) - Mod for downloading and converting a Minecraft username's skin into Super Smash Bros. Ultimate's in-game skin format.
- [BrawlView](https://github.com/libertyernie/BrawlView) - Views MDL0 model nodes in any file BrawlLib can read.
- [brawllib-wit](https://github.com/libertyernie/brawllib-wit) - CLI tools built on BrawlLib to pack, unpack, extract, and replace files in Wii U8 archives.
- [smash-stuff](https://github.com/comex/smash-stuff) - Small collection of scripts for parsing Super Smash Bros. 4 data, covering DTLS archive extraction, SARC parsing, XTAL param deserialization, and CRO0 export table dumping.
- [opensa3](https://github.com/dantarion/opensa3) - Project SA (Project Smash Attacks), a moveset editor for Super Smash Bros. Brawl covering file types BrawlBox doesn't handle well; includes OpenSA3Lib (C# library) and the Tabuu editor application.
- [pybrawlmodule](https://github.com/dantarion/pybrawlmodule) - Python REL decompiler/recompiler for modifying Super Smash Bros. Brawl relocatable module files.
- [slippi-js](https://github.com/project-slippi/slippi-js) - JavaScript/TypeScript library for parsing Slippi `.slp` replay files and computing game stats from Super Smash Bros. Melee.
- [slippi-wiki](https://github.com/project-slippi/slippi-wiki) - Documentation of the Slippi ecosystem including the `.slp` replay file specification (UBJSON-based) and the Dolphin comm file spec for Super Smash Bros. Melee.
- [Smush-Research](https://github.com/KillzXGaming/Smush-Research) - Format documentation for Super Smash Bros. Ultimate's Nutexb texture format (smush container).
- [EffectLibrary](https://github.com/KillzXGaming/EffectLibrary) - Library for loading and saving Super Smash Bros. Ultimate's `.eff` particle-effect files, based on research from ultimate-research's eff_lib.
- [Ultimate-Smasher](https://github.com/Ret-HZ/Ultimate-Smasher) - Save editor for Super Smash Bros. Ultimate, written in Python.
- [tlst-conv](https://github.com/Sammi-Husky/tlst-conv) - Converts Super Smash Bros. Brawl Track List (`.tlst`) files to and from JSON.
- [reltools](https://github.com/Sammi-Husky/reltools) - Disassembles and re-assembles Nintendo Relocatable Module (`.rel`) files as used by Super Smash Bros. Brawl, built on BrawlLib.
- [PSAextractor](https://github.com/djpvstv/PSAextractor) - C++ command-line tool that reads Super Smash Bros. Brawl fighter `.pac` files and lists and decodes PSA subactions, events, subroutines and sound-effect usage as human-readable text; injection is planned.

##### BoxBoy!

- [BoxBoyLevelEditor](https://github.com/monkeyman192/BoxBoyLevelEditor) - Level editor for HAL Laboratory's BoxBoy! (Nintendo 3DS), reading and writing the game's level data format.

#### Chasing Carrots (Halls of Torment)

- [game-save-android-halls-of-torment](https://github.com/VdustR/game-save-android-halls-of-torment) - Guide to decrypting, modifying, and re-encrypting Halls of Torment: Premium (Android) save files, covering the Godot 4.6 GDEC format with AES-256-CFB encryption.
- [TormentSaveEditor](https://github.com/SushruthRao/TormentSaveEditor) - Desktop save file editor (Godot) for Halls of Torment, reading and writing the game's Steam Cloud save data.

#### Pax Softnica (Hamtaro: Ham-Hams Unite!)

- [hamtaro-in-pieces](https://github.com/obskyr/hamtaro-in-pieces) - Disassembly of the Game Boy Color game Hamtaro: Ham-Hams Unite!, with an extraction toolchain for pulling and rebuilding the game's original ROM data.

#### Hamumu Software

- [HamSandwich](https://github.com/SpaceManiac/HamSandwich) - Source-based reconstruction and modding toolkit for Hamumu Software's Dr. Lunatic/Loonyland series, including jspedit (level/script editor) and vanilla_extract (asset-pack extractor).

#### WoGa (Hana Awase)

- [hana-awase-tools](https://github.com/Anonym271/hana-awase-tools) - Package tool for the visual novel Hana Awase.

#### Harmonix

*Rock Band, Guitar Hero, Amplitude, Dance Dance Revolution Universe, Dance Central, Frequency, Karaoke Revolution.*

- [rb3 (decomp)](https://github.com/DarkRTA/rb3) - Matching decompilation of Rock Band 3 (Wii). See also [rb3-xenon](https://github.com/rjkiv/rb3-xenon), an independent decompilation of Rock Band 3 + TU5 for the Xbox 360.
- [dc3-decomp](https://github.com/rjkiv/dc3-decomp) - Decompilation of Dance Central 3 (Xbox 360).
- [milo-native-engine](https://github.com/freeqaz/milo-native-engine) - Shared, cross-platform C++ runtime for native ports of Milo-engine games, used as the deliverable engine linked by the rb3-xenon and dc3-decomp decompilation projects above.
- [re-gh2](https://github.com/ihatecompvir/re-gh2) - Proof-of-concept static recompilation of Guitar Hero II (Xbox 360) using the ReXGlue SDK.
- [LibForge](https://github.com/maxton/LibForge) - Library for reading, writing, and converting Forge engine formats (Rock Band 4, Rock Band VR, FUSER). See also [PikminGuts92's fork](https://github.com/PikminGuts92/LibForge) with v2 RB MIDI support, MAGMA v1 milos support, and AMP/RBVR .mid_* file support.
  - Formats: MIDI, PNG/BMP (textures), FBX/OBJ (models), DTA/DTB, RBmid, RBsong, lipsync, CON/GP4/PKG (packages).
- [io_scene_forge](https://github.com/TheDodylectableX/io_scene_forge) - Barebones Blender 3.x/4.x+ add-on for importing Harmonix Forge Engine models (`.forgemesh`) from Rock Band VR (PC) and Rock Band 4 (PS4); the model format is not fully reversed.
- [davesave](https://github.com/InvoxiPlayGames/davesave) - Save file information viewer, decryptor, and encryptor for Harmonix's "Forge" engine games (Rock Band 4, Amplitude 2016, FUSER, Rock Band VR, Dance Central Spotlight).
- [forgecsv](https://github.com/InvoxiPlayGames/forgecsv) - Converts between regular CSV files and the binary CSV format used in Harmonix Forge engine games (Rock Band 4, Rock Band VR, etc).
- [Mackiloha](https://github.com/PikminGuts92/Mackiloha) - Suite of modding software for Milo engine based Harmonix games; predecessor to pikaxe below.
- [pikaxe](https://github.com/PikminGuts92/pikaxe) - Milo engine modding tool for Harmonix games. Supports Guitar Hero 1-2, Guitar Hero Encore: Rocks the 80s, Rock Band series, Dance Central, and other Milo engine titles. Handles DTA, GLTF, and ARK formats across Xbox, Wii, and PS3. Evolution of Mackiloha above.
- [MiloEditor](https://github.com/ihatecompvir/MiloEditor) - Cross-platform editor for Milo engine scenes, with varying support levels across Milo games (Rock Band 3 and Dance Central 1 most complete). Includes MiloLib, the .NET Standard library powering the editor, and MiloUtil, a cross-platform CLI utility built on it. See also [rjkiv's fork](https://github.com/rjkiv/MiloEditor).
- [glTFMilo](https://github.com/ihatecompvir/glTFMilo) - Converts glTF/glB scenes to Milo scene format, primarily targeting Rock Band 3.
- [milo_blender](https://github.com/ihatecompvir/milo_blender) - Experimental Blender plugin for exporting character models to Rock Band 3-versioned Milo scenes.
- [DtxCS](https://github.com/maxton/DtxCS) - C# library for parsing and interpreting DTA/DTB scripting format used in Rock Band and Guitar Hero games.
- [CON-Tools](https://github.com/PikminGuts92/CON-Tools) - Create, modify, and combine Rock Band CON files. Convert to Phase Shift, Wii, and PS3 formats.
- [Onyx](https://github.com/mtolly/onyx) - Music game toolkit for converting and building songs between Rock Band, Guitar Hero, Clone Hero, and other similar rhythm games, with conversions and transformations of their chart and audio formats.
- [PyMilo](https://github.com/PikminGuts92/PyMilo) - Python library for managing milo files from Harmonix games. Includes GUI and archive extraction utilities.
- [RBMobileUnpacker](https://github.com/ihatecompvir/RBMobileUnpacker) - Unpacker/repacker for mobile Rock Band titles' "Glob.bin" archives (Rock Band 3 DS, LEGO Rock Band DS), which store all files without a name table alongside an internal "GlobFile.txt" listing.
- [BFForever](https://github.com/PikminGuts92/BFForever) - Library for managing and creating game files for BandFuse (PS3, Xbox 360). Handles RIFF files, CELT audio encoding/decoding.
- [Beatles Rock Band Blender plugin](https://www.moddb.com/games/rock-band/downloads/beatles-rock-band-blender-plugin) - Blender plugin for The Beatles: Rock Band. Created by Turk645.
- [amplitools](https://github.com/PikminGuts92/amplitools) - Tools for Amplitude '03.
- [offbeat](https://github.com/PikminGuts92/offbeat) - Rust library for Dance Dance Revolution Universe. Includes DDM to glTF converter.
- [praise-mod](https://github.com/PikminGuts92/praise-mod) - Toolkit for creating Guitar Praise custom content. Converts Clone Hero songs to GP format. Supports ogg vorbis audio.
- [WorshipTools](https://github.com/PikminGuts92/WorshipTools) - Converts Jam Band songs to Clone Hero format.
- [ghlcrypt](https://github.com/maxton/ghlcrypt) - C# tool for Guitar Hero Live.
- [re-notes](https://github.com/PikminGuts92/re-notes) - Reverse engineering notes and templates for Harmonix games (Dance Dance Revolution Universe, DJ Hero, Karaoke Revolution) and other titles. Includes 010 Editor templates, Python scripts, and data dumps for BlitzTech, Forge, and Milo engines.
- [Nautilus](https://github.com/NemosNautilus/Nautilus) - All-in-one modding toolkit for Rock Band 3, handling CON/RBA package extraction/repacking, MIDI/DTA editing, milo scene conversion, and album art (WAD) processing.
- [RB3DXBuildPkgPS3](https://github.com/InvoxiPlayGames/RB3DXBuildPkgPS3) - PS3 PKG builder utility for the Rock Band 3 Deluxe mod.
- [themethod3](https://github.com/DarkRTA/themethod3) - Tool for decrypting MOGG audio files used by the Rock Band series.
- [GuitarGame_ChartFormats](https://github.com/TheNathannator/GuitarGame_ChartFormats) - Documentation for the community chart-file ecosystem descended from Guitar Hero and Rock Band, covering .chart, .mid, and song.ini formats used by Clone Hero, Phase Shift, and FoFiX, plus programs like Moonscraper and FeedBack Editor and adjacent formats such as DJ Hero customs.
- [Magma: Rok On Edition](https://github.com/NemosNautilus/magma-rok-on) - Community-maintained continuation of Harmonix's original Magma authoring tool, compiling MIDI/DTA/audio content into Rock Band 3 custom song packages.
- [MagmaCLIHook](https://github.com/ihatecompvir/MagmaCLIHook) - DLL hook adding a script CLI to RBN2's original MagmaCompiler, exposing DTA script commands like `{load_objects}` and `{do}` for automation.
- [SongDTAInjector](https://github.com/ihatecompvir/SongDTAInjector) - Injects autorun DTA scripts into decompressed Rock Band 3 Milo scenes (`.milo_xbox`/`_ps3`/`_wii`), enabling custom in-game behavior beyond what Magma normally allows.
- [cPlayer](https://github.com/NemosNautilus/cPlayer-Bright) - Standalone player for Rock Band song files across Xbox 360 (CON/LIVE) and PS3 (.pkg) formats; parses MIDI content, extracts/decrypts audio, and renders lyrics.
- [rb2-money-editor](https://github.com/NemosNautilus/rb2-money-editor) - Editor for the money value stored in Rock Band 2 save game files, reverse engineered from the game's DTB-based save format.
- [GoCentral](https://github.com/ihatecompvir/GoCentral) - Rock Band 3 "Rock Central" master server re-implementation (Go, MongoDB), reverse engineered from the game's Quazal Rendez-vous-based network protocol; supported on PS3, Wii, and Xbox 360 (via RB3Enhanced).
  - See also [TicketVerifier](https://github.com/ihatecompvir/TicketVerifier), a companion microservice verifying signed Wii, PS3 (NPTicket/RPCN), and Xbox 360 ("XboxUserData") authentication tickets for GoCentral.
- [my-ImHex-patterns](https://github.com/InvoxiPlayGames/my-ImHex-patterns) - ImHex patterns from original reverse engineering, including decrypted savegames of Rock Band 4 and Amplitude (2016, PS3/PS4) alongside a few non-game formats.

#### Haroohie Translation Club

##### Suzumiya Haruhi no Chokuretsu

- [SerialLoops](https://github.com/haroohie-club/SerialLoops) - Cross-platform GUI editor (scripts, maps, BGM/sound loops) for Suzumiya Haruhi no Chokuretsu (NDS), built on [ChokuretsuTranslationUtility](https://github.com/haroohie-club/ChokuretsuTranslationUtility) (library/CLI for reading and writing the game's files) and [ChokuretsuTranslationBuild](https://github.com/haroohie-club/ChokuretsuTranslationBuild) (patch-build/assembly-hack scripts).

##### Suzumiya Haruhi no Heiretsu

- [HeiretsuTranslationUtility](https://github.com/haroohie-club/HeiretsuTranslationUtility) - Editor/library for reading and writing Suzumiya Haruhi no Heiretsu (Wii) game files. See also [HeiretsuTranslationBuild](https://github.com/haroohie-club/HeiretsuTranslationBuild), companion patch-build scripts for the Heiretsu translation.

#### Natsume (Harvest Moon)

- [hm64-decomp (decomp)](https://github.com/harvestwhisperer/hm64-decomp) - Matching decompilation of Harvest Moon 64 (N64).
- [hmawl (decomp)](https://github.com/ChrisNonyminus/hmawl) - Matching decompilation of Harvest Moon: A Wonderful Life (GameCube).
- [hm3](https://github.com/Sanqui/hm3) - Partial disassembly of Harvest Moon 3 (Game Boy Color).
- [HDATextTool](https://github.com/gdkchan/HDATextTool) - HDA (un)packer and text editing tool for Harvest Moon: Save the Homeland.
- [hmfomt](https://github.com/not-alons/hmfomt) - Disassembly/decompilation of Harvest Moon: Friends of Mineral Town (Game Boy Advance). See also [StanHash's fork](https://github.com/StanHash/fomt), a parallel decompilation effort for the same game, and [mary](https://github.com/StanHash/mary), an event script compiler for Harvest Moon: (More) Friends of Mineral Town.
- [HDA-Archiver](https://github.com/DarthKrayt333/HDA-Archiver) - Windows GUI to open, create, modify and repack `.HDA` archives of Harvest Moon: Save the Homeland (PS2), with the game's Smart LZO compression and file type detection.
- [HMSTHModdingApp](https://github.com/DarthKrayt333/HMSTHModdingApp) - C# Windows GUI suite for Harvest Moon: Save the Homeland (PS2) that opens, edits and rebuilds the game archives, replaces textures and 3D models, converts VAG audio to PSF2 `.BD`/`.HD`/`.SQ` soundbanks, edits dialogue text and repairs or patches PS2 ISOs; based on gdkchan's HDATextTool research.
- [HMSTHModdingTool](https://github.com/DarthKrayt333/HMSTHModdingTool) - Updated and expanded continuation of HDATextTool: HDA (un)packer for Harvest Moon: Save the Homeland with RDTB/GDTB/SRDB handling, OBJ to GLB conversion and read-only `verify` validation of the formats.
- [lzsd](https://github.com/Nisto/lzsd) - C LZS decompressors for various Natsume games: Gundam Battle Assault 2 and Gear Fighter Dendoh (PS1), Gintama (Wii), Kaizoku Sentai Gokaiger and Kamen Rider Battle (DS) and Omega Five (XBLA).

##### Telefang

- [telefang](https://github.com/telefang/telefang) - Partial disassembly and English fan translation of Keitai Denjuu Telefang (Game Boy Color), an RPG/creature-collection game developed by Natsume.

#### Haydee

- [HaydeeTools](https://github.com/johnzero7/HaydeeTools) - Blender addon to import/export Haydee game models, animations, and poses.

#### Headfirst Productions

##### Call of Cthulhu: Dark Corners of the Earth

- [COC_DCoTE_export](https://github.com/Trololp/COC_DCoTE_export) - Export tools for Call of Cthulhu: Dark Corners of the Earth (Headfirst Productions, 2005).

#### Almanic Corporation (Heart of The Alien)

- [hota-redux](https://github.com/carstene1ns/hota-redux) - Portable rewrite of Heart of The Alien (Sega CD, 1994) that reads the original game's disc image and audio tracks (from a copy prefixed "Heart Of The Alien (U)") to reproduce the original game.

##### E.V.O.: The Search for Eden

- [46bys_eden](https://github.com/nleseul/46bys_eden) - English translation patch for 46 Okunen Monogatari: Harukanaru Eden e (E.V.O.: The Search for Eden), the 1992 Super Famicom evolution-action game.

#### Heartbound

- [Heartbound-Save-Editor](https://github.com/tbpaolini/Heartbound-Save-Editor) - Save editor for Heartbound (C; Windows and Linux builds) that edits nearly all save data, such as location and story progress; tracks game version 1.0.9.58.

#### Heavy Gear

- [heavygear-file-formats](https://github.com/AlexKimov/heavygear-file-formats) - File formats for Heavy Gear 1 and 2.

#### Heavy Iron Studios

- [bfbb (decomp)](https://github.com/bfbbdecomp/bfbb) - Matching decompilation of SpongeBob SquarePants: Battle for Bikini Bottom.
- [SBMI-Decomp (decomp)](https://github.com/Juanen100/SBMI-Decomp) - Matching decompilation of SpongeBob Moves In! (Android).
- [BFBBJSPTool](https://github.com/igorseabra4/BFBBJSPTool) - JSP tool for SpongeBob SquarePants: Battle for Bikini Bottom.
- [jspgen](https://github.com/seilc/jspgen) - Generates a Heavy Iron Studios JSP collision/rendering mesh (e.g. for SpongeBob SquarePants: Battle for Bikini Bottom) from a RenderWare DFF model, complementing BFBBJSPTool's JSP extraction above.
- [rwfile](https://github.com/seilc/rwfile) / [rws-dev](https://github.com/seilc/rws-dev) - C++ libraries for reading RenderWare binary stream (`.dff`/`.rws`) files used by Heavy Iron Studios games, the latter a work-in-progress rewrite.
- [Slick-dev](https://github.com/seilc/Slick-dev) - Work-in-progress level editor for Heavy Iron Studios' RenderWare-era games.
- [SpyroETDChunkTool](https://github.com/igorseabra4/SpyroETDChunkTool) - Chunk tool for Spyro: Enter the Dragonfly.
- [HeavyModManager](https://github.com/igorseabra4/HeavyModManager) - Mod manager for GameCube and Wii games (Scooby-Doo, Spongebob, Incredibles).
- [HiHoTool](https://github.com/igorseabra4/HiHoTool) - Tool and library for working with `.HO` archive files in Heavy Iron Studios games (Ratatouille, WALL-E, Up, SpongeBob's Truth or Square, Family Guy).
- [HipHopTool](https://github.com/igorseabra4/HipHopTool) - Tool and library for working with `HIP/HOP` archive files in Heavy Iron Studios games (Scooby-Doo, SpongeBob BB, Incredibles).
- [Unhipper](https://github.com/Jellonator/Unhipper) - Rust command-line tool for extracting and packing Heavy Iron `HIP/HOP` archives (SpongeBob SquarePants: Battle for Bikini Bottom).
- [IndustrialParkHans](https://github.com/igorseabra4/IndustrialParkHans) - Save file editor for Heavy Iron Studios games (Scooby-Doo, SpongeBob BB, Incredibles) on GameCube, PS2, and Xbox.
- [IndustrialPark](https://github.com/igorseabra4/IndustrialPark) - Viewer and editor for SpongeBob SquarePants: Battle for Bikini Bottom and Scooby-Doo games.
- [io_scene_bfbb_anm](https://github.com/Psycrow101/io_scene_bfbb_anm) - Blender add-on for importing and exporting SpongeBob SquarePants: Battle for Bikini Bottom (and other Heavy Iron Studios games) animation (.anm) files.
- [BFBBAnimTools](https://github.com/seilc/BFBBAnimTools) - 3ds Max MAXScript for importing and exporting SpongeBob SquarePants: Battle for Bikini Bottom's `.anm` animation files.
- [noclip.website (SpongeBob Battle for Bikini Bottom)](https://github.com/magcius/noclip.website/tree/main/src/HeavyIron) - In-browser SpongeBob BFBB viewer.
- [noclip.website (SpongeBob The Movie)](https://github.com/magcius/noclip.website/tree/main/src/HeavyIron) - In-browser SpongeBob The Movie viewer.
- [noclip.website (SpongeBob Revenge of the Flying Dutchman)](https://github.com/magcius/noclip.website/tree/main/src/SpongebobRevengeOfTheFlyingDutchman) - In-browser SpongeBob ROTFD viewer.
- [bfbbpc](https://github.com/seilc/bfbbpc) - PC port and decompilation of SpongeBob SquarePants: Battle for Bikini Bottom, based on the GameCube version with features from the Xbox version.
- [tssm (decomp)](https://github.com/bfbbdecomp/tssm) - Matching decompilation of The SpongeBob SquarePants Movie Game.
- [TOS-Decomp](https://github.com/LivewireCB/TOS-Decomp) - Matching decompilation of SpongeBob's Truth or Square.
- [bfbb-ps2](https://github.com/LivewireCB/bfbb-ps2) - Matching decompilation of the PlayStation 2 version of SpongeBob SquarePants: Battle for Bikini Bottom.
- [BFBB Rehydrated Funnel Fix](https://github.com/lorenfa99/bfbb-rehydrated-funnel-fix) - Backup-first CLI tool that repairs the glitched Funnel Machines Golden Spatula bug in SpongeBob SquarePants: Battle for Bikini Bottom - Rehydrated, by parsing and patching the game's Unreal Engine GVAS save file structure.
- [incredibles](https://github.com/seilc/incredibles) - Decompilation project for The Incredibles (GameCube).
- [sb2tools](https://github.com/seilc/sb2tools) - Converts the XOR-encrypted dialogue/script files (`.sb2`, `.sb3`, `.sbt`) of SpongeBob SquarePants: Employee of the Month, Battle for Bikini Bottom, and The Movie to and from plain text.
- [HIP2Json](https://github.com/AidenFliss/HIP2Json) - C# library and CLI that extracts `.HIP`/`.HOP` archives to JSON files, lets you edit them and reimports/repacks the changes.
- [HoExtractor](https://github.com/barncastle/HoExtractor) - GUI archive browser/extractor (with `HoLib` library) for Heavy Iron `.HO` archives.
  - Games: Family Guy: Back to the Multiverse, Up, SpongeBob's Truth or Square, WALL-E, Ratatouille.

#### Arrowhead Game Studios (Helldivers 2)

- [helldivers2-rs](https://github.com/nblockbuster/helldivers2-rs) - Work-in-progress tool to extract files from Helldivers 2.
- [filediver](https://github.com/xypwn/filediver) - Extractor for Helldivers 2. Supports extracting models, audio, video, and textures.
  - See also [hd2-hash-cracker](https://github.com/xypwn/hd2-hash-cracker), a GPU-based hash cracker for Helldivers 2 optimized for file paths, with a pattern language for describing candidates.
- [Hellextractor](https://github.com/Xaymar/Hellextractor) - Another Helldivers 2 extractor (archived, recommended to use [filediver](https://github.com/xypwn/filediver) instead).
- [hd2-name-db](https://github.com/dtzxporter/hd2-name-db) - Community database documenting extracted game assets from Helldivers 2, helping identify and organize game content.
- [HD2SDK-CommunityEdition](https://github.com/Boxofbiscuits97/HD2SDK-CommunityEdition) - Community-maintained Blender addon for modding Helldivers 2 textures, meshes, and materials; actively developed successor to [io_scene_helldivers2](https://github.com/kboykboy2/io_scene_helldivers2), which its original author deprecated in favor of this fork.
- [hd2_porting_assistant](https://github.com/Kelthic/hd2_porting_assistant) - Blender addon that safely synchronizes structural data (weights, pivots, vertex groups) between original and modded mesh objects for Helldivers 2 export pipelines via HD2SDK.
- [HD2-LUT-Editor](https://github.com/Boxofbiscuits97/HD2-LUT-Editor) - Blender addon to assist in editing LUT (color grading lookup table) textures used by Helldivers 2.
- [hd2-lut-editor](https://github.com/ryanjsims/hd2-lut-editor) - Standalone bare-bones DDS/OpenEXR image editor purpose-built for directly editing Helldivers 2 material look-up table textures, distinct from the Blender addon above.
- [hd2-mod-crates](https://github.com/eigeen/hd2-mod-crates) - Migrates cosmetic armor/helmet mod patches between equipment pieces without needing the original assets. Reads `.patch_0` mod patches, `bundles.*.nxa` resource archives, `archivehashes.json`, and binary mesh templates to re-key a mod for other equipment slots.
- [HelldiversWwiseHandler](https://github.com/CosmicDreamsOfCode/HelldiversWwiseHandler) - Tool for extracting and handling Wwise audio streams from Helldivers 2.
- [hd2-audio-modder](https://github.com/RaidingForPants/hd2-audio-modder) - Audio and text modder for Helldivers 2 that edits Wwise audio and text data in the game's archives, with vgmstream preview.
- [HD2_PM_ParticleModder](https://github.com/USKUMMEL/HD2_PM_ParticleModder) - Windows editor for Helldivers 2 `.particle` files and Slim archive resources: edits colour, opacity and intensity data, inspects linked textures and writes mod patches.
- [helldivers](https://github.com/Zekfad/helldivers) - ImHex patterns for the Bitsquid (Stingray) package, exploded-package and save formats of Helldivers, with package utilities.
- [hd2-particle-modder](https://github.com/RaidingForPants/hd2-particle-modder) - Python tool for changing Helldivers 2 particle effects/systems, with an ImHex pattern for the particle format.

#### Flagship Studios (Hellgate: London)

- [GateToHell](https://github.com/IceReaper/GateToHell) - SDK for Hellgate: London aiming to parse and convert every file format to modern open standards. Includes LibHellgate (core file-format library covering the game's DAT/IDX containers, with their compression and encryption) and ContainerTool, a drag-and-drop CLI packer/unpacker for those containers.

#### Hellpoint

- [Hellpoint-Save-Editor](https://github.com/Synthlight/Hellpoint-Save-Editor) - Save editor for Hellpoint covering inventory (items, proficiencies, quantities), player stats, world stats and equipment.

#### Hellsinker

- [Hellsinker.Unpacker](https://github.com/vihithr/Hellsinker.Unpacker) - .NET 8 Windows GUI (HsUnpack) that unpacks and repacks the game's `.pak` resources and decrypts/encrypts `.ctx` text files such as `messages.ctx`.

#### Unfrozen (Heroes of Might and Magic: Olden Era)

- [OldenEraExplorer](https://github.com/laszlo-gilanyi/OldenEraExplorer) - Interactive data viewer and 3D model explorer for Heroes of Might and Magic: Olden Era, browsing units, heroes, spells, artifacts, and other data extracted from the game's files.
- [OEEModLoader](https://github.com/laszlo-gilanyi/OEEModLoader) - BepInEx plugin for Heroes of Might and Magic: Olden Era that swaps unit meshes and textures at runtime from `.glb` files; companion to OldenEraExplorer above, which extracts the vanilla models as GLBs.
- [homm-olden](https://github.com/alcaras/homm-olden) - Datamine of Heroes of Might and Magic: Olden Era's hero classes, subclasses, and starting loadouts, extracted from the game's JSON data files into a SQLite catalog and a static reference site.

#### HeroForge (HeroForge)

- [HeroForge_parser](https://github.com/REDxEYE/HeroForge_parser) - Library for parsing CKB files from HeroForge character creation platform.
- [HeroBuilder](https://github.com/REDxEYE/HeroBuilder) - Blender addon for loading HeroForge characters into Blender. Works with CKB files exported from HeroForge.

#### High Voltage Software

##### The Grim Adventures of Billy & Mandy

- [JAM-Unpacker](https://github.com/HunterStanton/JAM-Unpacker) - Unpacks JAM archive files from The Grim Adventures of Billy and Mandy (GameCube, PS2, Wii).

#### 07th Expansion (Higurashi)

- [higurashi-gba-hacktools](https://github.com/karmic64/higurashi-gba-hacktools) - Protection removal tool and technical information for the Inside-cap GBA ports of the Higurashi visual novels.
- [shin](https://github.com/DCNick3/shin) - Unofficial reimplementation of the visual novel engine used by Entergram's console ports of 07th Expansion's Higurashi/Umineko releases (Switch, PS4, PS Vita) and some other Entergram titles, reverse-engineering the engine's proprietary script and asset formats.
- [ShinDataUtil](https://github.com/DCNick3/ShinDataUtil) - Utility for working with the shin engine's game files, used by Higurashi no Naku Koro ni and Kono Subarashii Sekai ni Shukufuku wo! Kibou no Meikyuu (Konosuba) on Nintendo Switch.
- [shin-translation-tools](https://github.com/DCNick3/shin-translation-tools) - Translation-focused tools for the shin visual novel engine.
- [about-shin](https://github.com/lzhhzl/about-shin) - Collects tools and projects for the shin engine used by some visual novels released by Entergram.
- [enter_extractor](https://github.com/07th-mod/enter_extractor) - Extractor/converter for Entergram engine assets, decoding `.pic`/`.bup`/`.txa` images to PNG and unpacking `.rom` archives; used across Higurashi Sui (PS3), Higurashi Hou/Umineko Saku (Switch), and other Entergram titles.
- [higu-switch-patches](https://github.com/DCNick3/higu-switch-patches) - Debug patches for the Nintendo Switch release of Higurashi no Naku Koro ni.
- [HigurashiENX](https://github.com/masagrator/HigurashiENX) - English translation mod for the Nintendo Switch release of Higurashi no Naku Koro ni, built on top of ShinDataUtil.
- [umineko-catbox-english](https://github.com/andOlga/umineko-catbox-english) - English translation patch for the console release of Umineko: When They Cry, using shin/SNR-format extraction tools.
- [umineko-question](https://github.com/07th-mod/umineko-question) - PS3-content restoration patch for the PC release (Steam/MangaGamer) of Umineko no Naku Koro ni's Question Arcs, replacing the PC release's voice/sprite/background/CG assets with their PS3 equivalents; edits the game's `.utf` script format directly and includes a file-access hook to play back the PS3 version's `.at3` audio, which the PC engine can't natively read. See also [umineko-answer](https://github.com/07th-mod/umineko-answer), the equivalent restoration patch for the Answer Arcs.
- [saku-voicedump](https://github.com/07th-mod/saku-voicedump) - Scripts for dumping voiced lines from Umineko Saku's `main.snr` script format and generating a matching voice patch from a ponscripter `.utf` script.
- [ScenarioParser](https://github.com/NeilPalmere/ScenarioParser) - Parser for the .snr scenario script files inside the Nintendo Switch release of Kono Subarashii Sekai ni Shukufuku wo! Kibou no Meikyuu to Tsudoishi Boukenshatachi (Konosuba Labyrinth Plus).
- [higurashi-assembly](https://github.com/07th-mod/higurashi-assembly) - Decompiled `Assembly-CSharp.dll` for every Higurashi Unity chapter, with vanilla MangaGamer/Steam and modded branches per arc for comparison.
- [ui-editing-scripts](https://github.com/07th-mod/ui-editing-scripts) - Scripts for editing Unity `sharedassets` UI files in the MangaGamer/Steam release of Higurashi, regenerating `.emip` files and repacking the edited assets into a distributable archive.
- [HiguSaveJsonifier](https://github.com/07th-mod/HiguSaveJsonifier) - Converts Unity Higurashi save files (`global.dat` and regular save files) to JSON.
- [script-syntax-highlighters](https://github.com/07th-mod/script-syntax-highlighters) - VS Code and Notepad++ syntax highlighting definitions for ONScripter `.utf`/`.u` scripts and MangaGamer's Higurashi script format.
- [SxamTools](https://github.com/TellowKrinkle/SxamTools) - File format documentation and extractor for Higurashi Mei, a mobile RPG spin-off, covering the encrypted `list.bin` archive index (with its FNV-hash keying scheme) and the `Sx1.05` image atlas format (ARGB32/PVRTC/ETC/DXT1/DXT5 encodings with a custom LZ-style compression scheme).

#### Avalanche Software (Hogwarts Legacy)

- [Hogwarts-Legacy-Save-Editor](https://github.com/ekaomk/Hogwarts-Legacy-Save-Editor) - Web-based (Next.js) save editor for Hogwarts Legacy, with a drag-and-drop interface for uploading and exporting save files.
- [HogwartsLegacyLocalizationTool](https://github.com/rm-NoobInCoding/HogwartsLegacyLocalizationTool) - Localization tool for exporting and importing text from Hogwarts Legacy's `*.bin` files (found under `Phoenix\Content\Localization\WIN64`).

#### Anvil Game Studios (Holdfast: Nations At War)

- [HoldfastAssetExtractor](https://github.com/overlap101-ai/HoldfastAssetExtractor) - GUI/CLI extractor for Holdfast: Nations At War that exports roughly 6,850 prefabs as OBJ with textures and renders them to PNG/WebP; bakes each prefab's Transform hierarchy into the vertices so assets come out assembled. Built for the game where AssetStudio and AssetRipper fail.

#### Team Cherry (Hollow Knight: Silksong)

- [SilksongDecryptor](https://github.com/rm-NoobInCoding/SilksongDecryptor) - Decryptor/encryptor for Hollow Knight: Silksong's localization JSON files.

##### Hollow Knight

- [Hollow-Knight-SaveManager](https://github.com/KayDeeTee/Hollow-Knight-SaveManager) - Java save manager and editor for Hollow Knight (the original game), supporting the Windows/Linux/Mac/Switch releases; edits inventory (health, soul, geo, items) and charm equip/notch-cost data in save files.
- [Hollow-Knight-Save-Crypto](https://github.com/nakami/Hollow-Knight-Save-Crypto) - Python CLI that decrypts Hollow Knight save files to JSON text and re-encrypts them, with a bundled Windows executable.
- [Hollow Knight Modding API](https://github.com/hk-modding/api) - Modding API exposing hooks into Hollow Knight's game code, removing the need to hand-edit decompiled/reassembled game code for each new game version.

#### Holy Potatoes! A Weapon Shop!

- [HolyPotatoEditor](https://github.com/NomadWithoutAHome/HolyPotatoEditor) - Python command-line tool for Holy Potatoes! A Weapon Shop! save files and game data; its `TechDocs.md` documents WSREFData, WSDir.txt, the save files and their Rijndael/AES and string-substitution encryption.

#### Honey Parade / Marvelous Entertainment

- [blenderBUM](https://github.com/Al-Hydra/blenderBUM) - Blender addon for importing models, animations, and textures from Honey Parade/Marvelous games (.bum, .lzs, .lza formats).

#### Hot Wheels: Velocity X

- [HWVX-X-FILE-EDITOR](https://github.com/Alaxend0l/HWVX-X-FILE-EDITOR) - Rust CLI that unpacks and rebuilds the `.xpc` (PC), `.xgc` (GameCube) and `.xps` (PS2, including prototype layouts) data archives of Hot Wheels: Velocity X, with automatic platform detection.

#### Firestarter (Hover Ace)

- [fsex](https://github.com/iOrange/fsex) - Command-line archive extractor for Firestarter/Hover Ace's .tntFolder game pak archives.

#### HoYoverse

- [AnimeWwise](https://github.com/Escartem/AnimeWwise) - Extracts audio from HoYoverse games with original filenames and paths restored, built on Wwise's `.pck`/`.wem` audio bank formats.
- [MeiBrowser](https://github.com/Escartem/MeiBrowser) - All-in-one tool for browsing and downloading HoYoverse game data packages. See also [MeiBrowser-rs](https://github.com/Yoshk4e/MeiBrowser-rs), a Rust rewrite.
- [SophonDownloader](https://github.com/Escartem/SophonDownloader) - Downloads HoYoverse game assets using their Sophon chunked-download protocol. See also [Kitsune-Sophon-Downloader](https://github.com/GesthosNetwork/Kitsune-Sophon-Downloader), an independent, actively maintained C# reimplementation, and [Hi3Helper.Sophon](https://github.com/CollapseLauncher/Hi3Helper.Sophon), a reusable .NET library (also on NuGet) for parsing Sophon manifest and chunk streams.
- [HoyoDL](https://github.com/Escartem/HoyoDL) - Python library to fetch game files at any version for any HoYoverse title.
- [Kitsune-HDiff-Patcher](https://github.com/GesthosNetwork/Kitsune-HDiff-Patcher) - Applies official HDiff-based update patches across HoYoverse titles (Honkai: Star Rail, Zenless Zone Zero), detecting the installed game and running the matching patcher/game executable.
- [pbzig-to-proto-restorer](https://github.com/GesthosNetwork/pbzig-to-proto-restorer) - Restores Protocol Buffers (`.proto`) definitions from the Zig-generated `.pb.zig` files found in newer HoYoverse clients, parsing Zig `struct`/`enum` definitions (including `cmd_id` network command constants) back into `.proto` format.
- [ACL_1.1.0](https://github.com/Razmoth/ACL_1.1.0) / [ACL_DB](https://github.com/Razmoth/ACL_DB) / [ACL_SR](https://github.com/Razmoth/ACL_SR) / [ACL_ZZZ](https://github.com/Razmoth/ACL_ZZZ) / [ACL_TCT_CLIPS](https://github.com/Razmoth/ACL_TCT_CLIPS) / [ACL_TCT_TRACKS](https://github.com/Razmoth/ACL_TCT_TRACKS) - Forks of Nicholas Frechette's [Animation Compression Library](https://github.com/nfrechette/acl) modified to decompress the animation-clip format used by, respectively, Genshin Impact (two client generations), Honkai: Star Rail, Zenless Zone Zero, and League of Legends: Wild Rift / Teamfight Tactics (China client).

##### Genshin Impact

- [GIMI (Genshin Impact Model Importer)](https://github.com/SilentNightSound/GI-Model-Importer) - 3DMigoto-based toolkit for importing and hot-loading custom 3D character models into Genshin Impact, used with the XXMI Launcher (see [Script Collections](general-tools.md#-script-collections--multi-game-tools)). See also [GI-Model-Importer-Assets](https://github.com/SilentNightSound/GI-Model-Importer-Assets), companion asset/template files for use with GIMI.
- [GI-cutscenes](https://github.com/ToaHartor/GI-cutscenes) - Command-line tool for extracting and decrypting Genshin Impact's USM cutscene video files.
  - See also [GICutscenesUI](https://github.com/SuperZombi/GICutscenesUI), a graphical front-end for it, and [GI-VideoVersions](https://github.com/Asayu233/GI-VideoVersions), a tool for dumping the per-version USM decryption keys these cutscene extractors need.
- [GenshinPCKunpacker](https://github.com/Surihix/GenshinPCKunpacker) - Unpacks the Wwise audio banks and .wem streams stored in Genshin Impact's .pck files; the results can be converted or played with vgmstream.
- [genshin-audio-exporter](https://github.com/dvingerh/genshin-audio-exporter) - GUI tool that exports audio from Genshin Impact's `.pck` data files to `.wav`, `.mp3`, `.ogg` or `.flac`.
- [YSAssetIdx](https://github.com/paimooon/YSAssetIdx) - Parses Genshin Impact's binary asset-index format.
- [Genshin-Impact-UGC-File-Converter](https://github.com/Nyagamon/Genshin-Impact-UGC-File-Converter) - Converts Genshin Impact's user-generated-content files (`.gil`, `.gia`, `.mihoyobin`) to and from JSON.
- [Translate_Genshin_Blk_Files](https://github.com/DNLINYJ/Translate_Genshin_Blk_Files) - Converts Genshin Impact's `.blk` bundle files into normal Unity3D AssetBundle files.
- [genshinblkstuff](https://github.com/qwertroot123456/genshinblkstuff) - Decrypts and extracts Genshin Impact's `.blk` bundle files and their embedded `mhy0`-prefixed Unity AssetBundle payloads, without needing to hook into the running game.
- [khang06's Genshin Impact scripts](https://github.com/khang06/misc/tree/master/reversing/genshin) - IDAPython/miasm scripts for reverse engineering Genshin Impact's native code: control-flow deobfuscation helpers for cleaning up obfuscated switch/jump branches (`genshinjumpfixer2`/`genshinjumpfixer3`), and a string decryptor (`genshinstringdecryptor`).
- [genshin-luadec](https://github.com/gucooing/genshin-luadec) - Fork of viruscamp/luadec modified for decompiling Genshin Impact's Lua 5.3 script files.
- [DataParser](https://github.com/WeedwackerPS/DataParser) - Kaitai Struct definitions for Genshin Impact's `BinOutput` and `Excel` data types, for parsing assets extracted with AssetStudio; type mapping cross-referenced against [gi-asset-indexes](https://github.com/radioegor146/gi-asset-indexes). See also [KLB_Unpacker_Script](https://github.com/RedDango/KLB_Unpacker_Script), an AssetStudioCLI-based helper script for the initial asset extraction step.
- [GI_TextMap](https://github.com/Hiro420/GI_TextMap) - Parses dumped raw TextMap binary files into JSON.
- [Blender-miHoYo-Shaders](https://github.com/festivities/Blender-miHoYo-Shaders) - Blender shader suite replicating Genshin Impact's in-game character shading, for datamined assets rather than custom-made or MMD-converted models.
  - See also [PrimoToon](https://github.com/festivities/PrimoToon), a Unity (Built-in Render Pipeline) port of the same shaders.
- [PaimonParticles](https://github.com/DenchiSoft/PaimonParticles) - Recreates a particle system used by Genshin Impact, for use with datamined character assets.
- [Grasscutter](https://github.com/Grasscutters/Grasscutter) - Server software reimplementation for Genshin Impact, built by reverse engineering the client's network protocol and game data (Excel/BinOutput configs).
- [GI-Live-Hotfix-Downloader](https://github.com/GesthosNetwork/GI-Live-Hotfix-Downloader) - Downloads Genshin Impact's live hotfix/patch bundles directly from HoYoverse's CDN.
- [HK4E-Hdiff-Builder](https://github.com/GesthosNetwork/HK4E-Hdiff-Builder) - Generates HDiff update files between two Genshin Impact (codename HK4E) versions, replicating miHoYo's official `.hdiff` patch structure 1:1 while using 7z/hdiffz with higher compression settings than the official ZIP-based pipeline. See also [Custom-Hdiff-Builder](https://github.com/GesthosNetwork/Custom-Hdiff-Builder), a more generic version of the same diff/patch pipeline not tied to a specific game.
- [GenshinData-scripts](https://github.com/theBowja/GenshinData-scripts) - Node scripts that extract Genshin Impact data from datamined `ExcelBinOutput`, `TextMap` and `Readable` files, plus a `.wem` voiceover extractor (partially translated from Razmoth/Audio) that resolves hashed names via a `vo.txt` path list; feeds the genshin-db package.

##### Honkai Impact 3rd

- [HIMI (Honkai Impact Model Importer)](https://github.com/SilentNightSound/HI-Model-Importer) - 3DMigoto-based toolkit for importing and hot-loading custom 3D character models into Honkai Impact 3rd, used with the XXMI Launcher. See also [HI-Model-Importer-Assets](https://github.com/SilentNightSound/HI-Model-Importer-Assets), companion asset/template files for use with HIMI.
- [bh3tool](https://github.com/wzy96/bh3tool) - Toolkit for Honkai Impact 3rd.
  - Features: HTTPS interception/modification proxy, AES/XOR file decryptor for `DataVersion.unity3d`, `Excel_output.unity3d` and `Setting.unity3d`, and a NetPacketV1 protobuf packet analyzer (maps `cmd_id`s from an Il2CppDumper `dump.cs` and converts Wireshark tcp-stream hex dumps to JSON).

##### Honkai: Star Rail

- [LunarCore](https://github.com/Melledy/LunarCore) - Server software reimplementation for Honkai: Star Rail, built by reverse engineering the client's network protocol and game data configs.
- [reliquary-archiver](https://github.com/IceDynamix/reliquary-archiver) - Parses Honkai: Star Rail's network packets to export relic (artifact) data for use with optimizer tools such as fribbels hsr-optimizer. Built on [reliquary](https://github.com/IceDynamix/reliquary), the author's library for parsing the game's network protocol.
- [HSR-Scanner](https://github.com/kel-z/HSR-Scanner) - Scanner for exporting light cone, relic, and character data from Honkai: Star Rail to JSON format.
- [SRMI (Star Rail Model Importer)](https://github.com/SilentNightSound/SR-Model-Importer) - 3DMigoto-based toolkit for importing and hot-loading custom 3D character models into Honkai: Star Rail, used with the XXMI Launcher. See also [SR-Model-Importer-Assets](https://github.com/SilentNightSound/SR-Model-Importer-Assets), companion asset/template files for use with SRMI.
- [HoyoToon](https://github.com/Hoyotoon/HoyoToon) - Unity (Built-in Rendering Pipeline) shader suite replicating the in-game shading of datamined miHoYo/HoYoverse character assets (Genshin Impact, Honkai: Star Rail, and other titles); not intended for custom-made or MMD-converted models.
- [Hoyo2VRC](https://github.com/Hoyotoon/Hoyo2VRC) - Blender addon to convert datamined HoYoverse character models (Genshin Impact, Honkai: Star Rail, and other titles) into VRChat-ready avatars, a companion tool to HoyoToon above.
- [Blender-StellarToon](https://github.com/festivities/Blender-StellarToon) - Shader replicating Honkai: Star Rail's in-game character shading, for datamined assets rather than custom-made or MMD-converted models; built for [Goo Engine](https://github.com/dillongoostudios/goo-engine), a Blender fork with extra NPR (non-photorealistic rendering) features.
- [honkai-dumper](https://github.com/lanylow/honkai-dumper) - Dumps classes, fields, and methods from Honkai: Star Rail.
- [PyCriUsm](https://github.com/BUnipendix/PyCriUsm) - Python script to decrypt and demux Honkai: Star Rail's CRI USM cutscene videos. See also [H-SR-cutscene-extractor](https://github.com/moux23333/H-SR-cutscene-extractor), a companion CLI/GUI tool built on PyCriUsm for extracting USM cutscenes and CG images.
- [HSRGlobalMetadata](https://github.com/im-remi/HSRGlobalMetadata) - Static metadata extractor for Honkai: Star Rail.
- [hsr-metadata](https://github.com/Failzuma/hsr-metadata) - `global-metadata.dat` rebuilder for Honkai: Star Rail, reconstructing the standard IL2CPP layout from data split across `global-metadata.dat`, `startup-metadata.dat`, and `GameAssembly.dll`, each table encoded with its own XOR/addition/subtraction scheme.
- [TextMap_SR](https://github.com/Hiro420/TextMap_SR) - Parses dumped `Textmap_en.bytes` files into JSON.
- [BinaryVersionReconstructor](https://github.com/Hiro420/BinaryVersionReconstructor) - Parses Honkai: Star Rail's `BinaryVersion.bytes` to JSON and reconstructs it from an edited JSON file.

##### Zenless Zone Zero

- [ZZMI (Zenless Zone Zero Model Importer)](https://github.com/leotorrez/ZZ-Model-Importer) - 3DMigoto fork adapted for Zenless Zone Zero, used with the XXMI Launcher to install and hot-load custom 3D character models as mods.
- [ZZZ_TextMap](https://github.com/Hiro420/ZZZ_TextMap) - Parses dumped raw TextMap binary files into JSON.
- [ZenlessLUT](https://github.com/festivities/ZenlessLUT) - Emulates a color-grading LUT/filter used by Zenless Zone Zero.

#### HROT

- [hrotex](https://github.com/iOrange/hrotex) - Command-line archive extractor for HROT's game .pak archives.
- [hrot-cli-tools](https://github.com/joshuaskelly/hrot-cli-tools) - Command-line pak/unpak tools for HROT PAK files, complementing [hrotex](https://github.com/iOrange/hrotex) above with archive creation support.

#### Hudson Soft

*Mario Party series (Nintendo 64).*

- [bm642romtool](https://github.com/gamemasterplc/bm642romtool) - Bomberman 64 The Second Attack ROM compression tool.
- [BM64_LevelCreator](https://github.com/ThatCowGuy/BM64_LevelCreator) - C# level-map editor for Bomberman 64, built on Coockie1173's ROM-parsing toolchain: extracts and edits maps in 3D, layered 2D, and sector views, saves back to the ROM, and exports to OBJ.
- [bm64 (decomp)](https://github.com/Bomberhackers/bm64) - Matching decompilation of Bomberman 64 (N64).
- [BM64Recomp](https://github.com/RevoSucks/BM64Recomp) - Static recompilation of Bomberman 64 (N64) into a native executable, built on the bm64 decompilation, with a companion [BM64Syms](https://github.com/RevoSucks/BM64Syms) repo of reverse-engineered function/data symbol maps.
- [bm64tsa (decomp)](https://github.com/Bomberhackers/bm64tsa) - Matching decompilation of Bomberman 64: The Second Attack (N64).
- [BM64TSARecomp](https://github.com/RevoSucks/BM64TSARecomp) - Static recompilation of Bomberman 64: The Second Attack (N64) into a native executable, built on the bm64tsa decompilation, with a companion [BM64TSASyms](https://github.com/RevoSucks/BM64TSASyms) repo of reverse-engineered function/data symbol maps.
- [bmhero (decomp)](https://github.com/Bomberhackers/bmhero) - Matching decompilation of Bomberman Hero (N64).
- [BMHeroRecomp](https://github.com/RevoSucks/BMHeroRecomp) - Static recompilation of Bomberman Hero (N64) into a native executable, built on the bmhero decompilation, with a companion [BMHeroSyms](https://github.com/RevoSucks/BMHeroSyms) repo of reverse-engineered function/data symbol maps.
- [bland2digtool](https://github.com/gamemasterplc/bland2digtool) - Bomberman Land 2 (GameCube) DIG file extractor and rebuilder.
- [PartyPlanner64](https://github.com/PartyPlanner64/PartyPlanner64) - Full-featured board editor and modding tool for Mario Party (N64) games.
- [symbols](https://github.com/PartyPlanner64/symbols) - Debug symbol maps for reverse engineering Mario Party games.
- [mpdsarchivetool](https://github.com/gamemasterplc/mpdsarchivetool) - Mario Party DS archive (.bin) extraction tool.
- [mpromtool](https://github.com/gamemasterplc/mpromtool) - Mario Party 1-3 (N64) ROM extractor and rebuilder tool.
- [hsfview](https://github.com/Muzzarino/hsfview) - Model viewer for Mario Party (Wii).
- [marioparty8](https://github.com/gamemasterplc/marioparty8) - GameCube/Wii decompilation of Mario Party 8 using decomp-toolkit with reconstructed binaries and formats.
- [marioparty7](https://github.com/mariopartyrd/marioparty7) - Work-in-progress decompilation of Mario Party 7 with reconstructed game binary and file formats.
- [marioparty6](https://github.com/gamemasterplc/marioparty6) - GameCube/Wii decompilation of Mario Party 6 using decomp-toolkit with reconstructed binaries and formats.
- [marioparty5](https://github.com/gamemasterplc/marioparty5) - Work-in-progress decompilation of Mario Party 5 with reconstructed game binary and file formats.
- [mpn64sprtool](https://github.com/gamemasterplc/mpn64sprtool) - Tool for dumping and rebuilding sprite graphics from Mario Party N64 games (1-3).
- [MarioParty3-Recomp](https://github.com/Rainchus/MarioParty3-Recomp) - Static recompilation of Mario Party 3 (N64) into a native executable.
- [Mp3-Combination](https://github.com/Rainchus/Mp3-Combination) - Patcher that combines Mario Party 1, 2, and (optionally) 3 US ROMs into a single combined ROM for console flashcarts or emulators.

##### Adventure Island

- [Adventure Island II (NES) Static Recomp](https://github.com/Junior-Jones/Adventure-Island-II-NES-Static-Recomp) - Static recompilation of Adventure Island II (NES) into a native Windows executable; no ROM included.

##### Bomberman (NES)

- [bomberman-nes](https://github.com/picosonic/bomberman-nes) - Decompilation of the original NES Bomberman (USA release), more elaborate than and transferred back into [emu-russia's version](https://github.com/emu-russia/bomberman-nes) of the same project.
  - See also [bbm](https://github.com/picosonic/bbm) ("Beeb Bomber Man"), the same author's BBC Micro port built on this decompilation.

##### Faxanadu

- [faxedit](https://github.com/kaimitai/faxedit) - Echoes of Eolis: Faxanadu (NES) editing suite.
- [faxanadu (disassembly)](https://github.com/chipx86/faxanadu) - Disassembly of Faxanadu for the NES.
- [faxanatools](https://github.com/chipx86/faxanatools) - Tools to explore the inner workings of and craft new adventures for Faxanadu (NES).
- [retro-tinkertoys](https://github.com/chipx86/retro-tinkertoys) - Ghidra scripts for retro disassembly work, developed alongside the Faxanadu (NES) disassembly.
- [superbomberman](https://github.com/LIJI32/superbomberman) - Disassembly and remade build system for Super Bomberman (SNES).
- [FaxanaduRecomp](https://github.com/mstan/FaxanaduRecomp) - Static recompilation of Faxanadu (NES) into native code.

#### ITE Media (Hugo)

- [hugo-re](https://github.com/gzalo/hugo-re) - Reverse-engineering/reimplementation project for the 1990s 'Hugo' TV/PC game series, loading the original game's resource archives and asset formats.
- [HugoResourceViewer](https://github.com/supinrus/HugoResourceViewer) - Viewer/extractor for Hugo 3/4/5 (MS-DOS) and Windows ITERES/BIGFILE archives, supporting cgf, lzp, raw, blk, pic, til, cbr, pbr, and brs graphics formats.
- [ite-hugo-utils](https://github.com/supinrus/ite-hugo-utils) - Free Pascal unpack utilities for Hugo games: archive unpackers for Hugo 3/4/5 DOS, ITERES, BIGFILE, Hugo XL, Hugo Magick Oak and Skaermtrolden DAT files, graphics converters (cgf, lzp, brs, cbr, pbr, til to BMP), and speech-cloud and oos text converters.

#### Hulabee Entertainment

- [hulabee](https://github.com/cyxx/hulabee) - Tools and a VM for Hulabee Entertainment's proprietary engine, used across its adventure games for kids (Moop and Dreadly in the Treasure on Bing Bong Island, Ollo in the Sunny Valley Fair, Mike's Monstrous Adventure).

#### Human Entertainment

##### Tadaima Yuusha Boshuuchuu Okawari

- [TYBOTools](https://github.com/gdkchan/TYBOTools) - Translation toolkit for Tadaima Yuusha Boshuuchuu Okawari (SNES).

##### Clock Tower

- [ctpsx](https://github.com/Gemini-REbirth/ctpsx) - Decompilation project for Clock Tower: The First Fear, reverse engineering the PC version's virtual machine, map/entity data, and sprite handling while using PlayStation assets for higher fidelity.
- [clock_tower_vm](https://github.com/lab313ru/clock_tower_vm) - Disassembler/decompiler for Clock Tower's virtual machine (ADC Object File scripts) for Ghidra and IDA Pro, with a Python parser and PC and PlayStation listings.

#### Human Head Studios

- [Gwynhala's Model Exporter (Rune)](https://www.moddb.com/games/rune/downloads/gwynhalas-model-exporter) - Rune SuperCoolModel Exporter for Milkshape 3D by Gwynhala
- [io_scene_scm](https://github.com/cmbasnett/io_scene_scm) - Blender add-on for importing and exporting SuperCoolModel (SCM) files from Rune (2001).

##### Prey

- [Prey2006](https://github.com/FriskTheFallenHuman/Prey2006) - Source port/engine project for Prey (2006, Human Head Studios), built on id Tech 4 and reading the original game's data files.
- [Prey-2017-Level-Extractor](https://github.com/Scurbs/Prey-2017-Level-Extractor) - Python scripts to extract Prey (2017) levels and assets from `.pak` files (via PreyConvert), convert CryEngine `.cgf` models to `.usda` and rebuild the levels in Blender.

#### Hummer Team

##### Super Mario World (Unlicensed Famicom Port)

- [SMW-NES-Disassembly](https://github.com/palaceswitcher/SMW-NES-Disassembly) - Work-in-progress disassembly of Hummer Team's unlicensed Famicom/NES port of Super Mario World, with a companion Python script that extracts the game's assets from the ROM.

#### Humongous Entertainment

- [openyaga](https://github.com/HerbFargus/openyaga) - Tools and a reimplementation of the Yaga engine behind Humongous Entertainment's last adventure games (Pajama Sam 4, Putt-Putt: Pep's Birthday Surprise, Backyard Sports 2004). Extracts every sprite to PNG sheets/animations plus audio, XML and video, with an engine API reference.
- [heerip](https://github.com/suppertails66/heerip) - C++ extractor for graphics and sound data from Humongous Entertainment games, tested on the common releases of nearly every title they made.

#### Hungry Ghosts

- [hgtools](https://github.com/HungryGhostsFanTranslation/hgtools) - Python command-line utilities for the 2003 PS2 game Hungry Ghosts: extract ISOs, pack and unpack `pack.dat`, decompile and compile hgscript, and dump and patch graphics.

#### Hydravision Entertainment

##### ObsCure

- [obscure1-map-parser](https://github.com/ran-j/obscure1-map-parser) - Desktop application for parsing and visualizing binary `.map` files from ObsCure (2004); decodes entity types (blocks, characters, dialog, environment, items, objectives) and presents them as JSON with a map visualization view.
- [HydraVision-Obscure-010-Editor-Templates](https://github.com/Al-Hydra/HydraVision-Obscure-010-Editor-Templates) - 010 Editor binary templates for Obscure (2004) and Obscure II (2007).
- [obscure-hvp](https://github.com/YouKnow-sys/obscure-hvp) - CLI tool to extract and rebuild HVP archives from Obscure, Obscure II, and Final Exam, covering the PC, PS2, PSP, Xbox, and Wii versions.
- [ObsCureRandomizer](https://github.com/ELPiTiFOR/ObsCureRandomizer) - Randomizer for ObsCure that edits the game's unpacked room, item, and monster data files directly.
- [ObsCureSaveGameManager](https://github.com/ELPiTiFOR/ObsCureSaveGameManager) - Windows tool to export and import ObsCure savegame files, working around the game's fixed 10-slot save limit.
- [zwoBlender](https://github.com/Al-Hydra/zwoBlender) - Blender 4.2+ add-on to import and export ObsCure and ObsCure II's `.zwo` map, character, and weapon model format.
- [ObsCureLngEditor](https://github.com/AzaamAlghamdi/ObsCureLngEditor) - Editor for ObsCure's `.lng` localized bitmap-font text files.
- [ObsCure-Texture-Editor](https://github.com/HeitorSpectre/ObsCure-Texture-Editor) - Editor for ObsCure's `.dic`/`.dip`/`.hvi`/`.hvt`/`.xbr` texture formats, covering ObsCure, ObsCure II: The Aftermath, and Final Exam across PC, PS2, PSP, PS3, Wii, and Xbox.
- [ObsCureFileParser](https://github.com/ELPiTiFOR/ObsCureFileParser) - Parses, modifies, and serializes ObsCure's `.it` item files. See also the [C++ rewrite](https://github.com/ELPiTiFOR/ObsCureFileParserCPP).
- [ObsCureInfo](https://github.com/ELPiTiFOR/ObsCureInfo) - Library of constants (paths, rooms, items, and other identifiers) for the first ObsCure game, intended for use by other ObsCure format tools.
- [ObsCureDocs](https://github.com/ELPiTiFOR/ObsCureDocs) - MkDocs-based documentation of ObsCure's file formats, covering binaries, constants, events, items, and the HoeLang script format.

#### Bob Hays (Hypercycles)

- [hypercycles-sdl](https://github.com/Herschel/hypercycles-sdl) - Modern SDL port of the 1995 DOS game Hypercycles, built from its released original source. Loads the original game's PCX/RAW/MDI graphics and audio assets and .DAT/.DEF level and object data files directly.

#### Compile Heart (Hyperdimension Neptunia)

- [karakurism-unscrambler](https://github.com/ElementW/karakurism-unscrambler) - Asset unscrambler for Hyperdimension Neptunia: The App, a mobile spin-off title.
- [MegaNepEditor](https://github.com/marcussacana/MegaNepEditor) - Unpacks and repacks .cat files from MegaTagmension Blanc + Neptune VS Zombies.
- [CoroHeartToolkit](https://github.com/SeleDreams/CoroHeartToolkit) - Modding tool for games built on Compile Heart's Orochi 4 Engine.
- [brapack](https://github.com/RikuKH3/brapack) - Unpacker/repacker for the `*.bra` archive format used in Compile Heart games.
- [neptools](https://github.com/u3shit/neptools) - Modding toolkit for Hyperdimension Neptunia Re;Birth 1-3 and Megadimension Neptunia VII, with rudimentary support for Hyperdevotion Noire: Goddess Black Heart. Includes a `.cl3`/`.gstr`/`.gbin`/`.bin` text/data extractor and importer, plus a runtime loader that applies edited files without repacking the game's `.pac` archives.
- [fff-adf-datamining](https://github.com/wareya/fff-adf-datamining) - Incomplete datamining tools for Fairy Fencer F Advent Dark Force (partially compatible with other Compile Heart games): `ism2.cpp` converts `col_ground.ism2` map collision, entities and treasure locations to a Wavefront `.obj`, and `gbin.cpp` dumps `dbDungeon`/`dbTreasure`/`dbItems` `.gbin` tables to TSV.
- [DeathEndReQuest2_Tools](https://github.com/IndacoSub/DeathEndReQuest2_Tools) - Python scripts for Death end re;Quest 2 that extract `.dat` archives, export the text of `.CL3` files to JSON for editing or translation, and rebuild the `.CL3` and `.dat` files, driving neptools' stcm-editor and the extract/replace `.dat` tools.

#### Hypergryph

##### Arknights

- [Ark-Unpacker](https://github.com/isHarryh/Ark-Unpacker) - Batch unpacker for Arknights' AssetBundle (AB) game resources.
- [AK-Buddy](https://github.com/bungaku-moe/AK-Buddy) - Desktop companion app rendering Arknights operator character assets extracted from the game.
- [Ark-Pets](https://github.com/isHarryh/Ark-Pets) - Desktop pet app rendering Arknights operator character models (base/dorm skins, dynamic portraits) extracted from the game.
- [UniLoom](https://github.com/isHarryh/UniLoom) - Integrated asset management studio for browsing, extracting, and converting Arknights game resources.

##### Arknights: Endfield

- [FkArkEnd](https://github.com/shiikwi/FkArkEnd) - Archive/asset tool for Arknights: Endfield.
  - Formats: Beyond.VFS `.blc` (decrypt to JSON), `.chk` unpacking, `.pck` audio unpacking, `TableCfg` `.bytes` (convert to JSON), `.lua` decryption, `manifest.hgmmap`/`StringPathHash.bin` (convert to JSON).
- [EFMI-Tools](https://github.com/SpectrumQT/EFMI-Tools) - Alpha-stage Blender addon for the Endfield Model Importer (EFMI): extracts objects and LOD meshes from Arknights: Endfield frame dumps, imports them as editable meshes with merged skeletons and shapekeys, and exports EFMI-compatible mods. See also [XXMI Launcher](https://github.com/SpectrumQT/XXMI-Launcher).
- [IL2CPP-Dumper (DeftSolutions-dev)](https://github.com/DeftSolutions-dev/IL2CPP-Dumper) - Static and live runtime metadata extractor for Unity IL2CPP games, dumping classes/fields/methods to C# and LLM-friendly text; created for Arknights: Endfield but works on any modern IL2CPP build.
- [Endfield-MetadataDumper](https://github.com/Failzuma/Endfield-MetadataDumper) - Runtime metadata dumper for Arknights: Endfield, which reconstructs IL2CPP metadata via a custom runtime-reconstruction pipeline rather than loading it from a standard `global-metadata.dat`.
- [EndfieldUnpacker](https://github.com/RainStar7981/EndfieldUnpacker) - Python scripts to decrypt and extract Arknights: Endfield assets.
  - Formats: VFS (ChaCha20), BLC index, XXTEA Lua, SparkBuffer binary JSON, AKPK/Wwise audio (WEM to WAV via vgmstream), AssetBundles.
- [Endfield-Il2cpp-Dynamic-Dumper](https://github.com/endGuaGua/Endfield-Il2cpp-Dynamic-Dumper) (taken down) - Dynamic IL2CPP metadata dumper for Arknights: Endfield, with RVA output and IDA import support.

#### Hypixel Studios (Hytale)

- [Hydex](https://github.com/Kazyyk/Hydex) - Reverse-engineered API documentation for Hytale modders.
- [hytale-internals](https://github.com/Br3nnabee/hytale-internals) - Decompilation of Hytale's client, aimed at building a future modding API.
- [hytale-unpack](https://github.com/patodois/hytale-unpack) - Rust reader for Hytale's `Assets.zip` from your own install: `.blockymodel` models, `.blockyanim` animations and prefabs to glTF, plus the JSON entity, item and block definitions that link them.
