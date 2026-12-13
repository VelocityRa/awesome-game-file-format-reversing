### P
#### Pac-Man World 2

- [pmw2-utils](https://github.com/Isaac-Lozano/pmw2-utils) - Rust libraries and tools for Pac-Man World 2 files: readers for the game's NXF and SF formats with print tools and converters to COLLADA (`nxf2collada`, `sf2collada`).

#### 画皮世界 (Painted Skin World)

- [HP.EPK.Tool](https://github.com/Ekey/HP.EPK.Tool) - Tool for extracting EPK archives from the mobile game 画皮世界 (Painted Skin World).

#### Pocket Pair (Palworld)

- [pal-mod-toolkit](https://github.com/incognitofelix/pal-mod-toolkit) - Console-driven toolkit of in-game reverse-engineering tools for Palworld modders, built as a UE4SS C++ mod.
- [palschema-hub](https://github.com/Booyaka101/palschema-hub) - Schema/data hub for Palworld save and game data structures.
- [PalForge](https://github.com/dr-mikan/PalForge) - Content framework for Palworld asset modding, reading and writing the game's archives and asset data.
- [Palworld-Pal-Editor](https://github.com/KrisCris/Palworld-Pal-Editor) - Save file editor for Palworld.
- [palworld-save-tools](https://github.com/cheahjs/palworld-save-tools) - Converts Palworld `.sav` save files to and from JSON, parsing the game's Unreal Engine save data structures (characters, pals, guilds, bases, and more); the base library many other Palworld save tools build on.
- [palworld-server-toolkit](https://github.com/magicbear/palworld-server-toolkit) - Toolkit for Palworld dedicated server saves: edits player/pal data and inventories, transfers characters between servers, and repairs corrupted `.sav` files.
- [PalEdit](https://github.com/EternalWraith/PalEdit) - Tool for editing and generating Pals within Palworld save files, including Global Palbox support.
- [Palworld](https://github.com/turtle-insect/Palworld) - Save data editor for Palworld (Steam).
  - Same author's [Craftopia](https://github.com/turtle-insect/Craftopia) save data editor for Craftopia (Steam).
- [pal-registry](https://github.com/Harush13/pal-registry) - Stdlib-only Python save editor for Palworld 1.0 on Xbox Game Pass / Microsoft Store: edits pals (species, level, IVs, souls, passive skills, moves) and pal eggs; reading the DPS and Global Palbox tabs needs the optional `pyooz`.

#### Enterbrain (Panzer Front)

- [PanzerFront-ModTools](https://github.com/derplayer/PanzerFront-ModTools) - Experimental modding tools for Panzer Front (PS1, Dreamcast), covering model and texture formats.
- [PanzerFront-DC-Translation-Source](https://github.com/derplayer/PanzerFront-DC-Translation-Source) - Source files for an English fan translation patch of Panzer Front (Dreamcast).

#### Papers, Please

- [Papers-Please-Save-Decryptor](https://github.com/RealDarkCraft/Papers-Please-Save-Decryptor) - Python script that decrypts Papers, Please `.sav` save files.

#### Paradigm Entertainment

*Pilotwings 64 and Beetle Adventure Racing! share the same N64 engine and its `UV*` format family.*

- [noclip.website (Pilotwings 64)](https://github.com/magcius/noclip.website/tree/main/src/Pilotwings64) - In-browser Pilotwings 64 viewer, parsing the engine's `UV*` resource chunks (UVTR terrain regions, UVCT contours, UVMD models, UVTX textures, UVEN environments) out of the ROM.
- [noclip.website (Beetle Adventure Racing!)](https://github.com/magcius/noclip.website/tree/main/src/BeetleAdventureRacing) - In-browser Beetle Adventure Racing! (N64) track viewer, reading the game's filesystem and the same `UV*` chunk formats as Pilotwings 64 (plus UVTS texture sequences and UVTT track data).
- [pilotwings_64](https://github.com/queueRAM/pilotwings_64) - Tools and notes for hacking Pilotwings 64, including a filesystem dumper for the ROM's `UV*` resource chunks.
- [Pilotwings64Decomp](https://github.com/n64decomp/pw64) - Matching decompilation of Pilotwings 64 (WIP).
- [bar-decomp](https://github.com/synamaxmusic/bar-decomp) - Decompilation of Beetle Adventure Racing!.
- [Pilotwings64Recomp](https://github.com/gcsmith/Pilotwings64Recomp) (taken down; [mirror](https://github.com/justingeeslin/Pilotwings64Recomp), [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https%3A%2F%2Fgithub.com%2Fgcsmith%2FPilotwings64Recomp)) - Static recompilation of Pilotwings 64 into a native port, built on N64Recomp with RT64 for rendering.

#### Paradox Interactive

- [io_pdx_mesh](https://github.com/ross-g/io_pdx_mesh) - Blender addon for importing Paradox Interactive mesh formats.
- [EU4_Savegame_Editor](https://github.com/jakeOmega/EU4_Savegame_Editor) - Save game editor for Europa Universalis IV.
- [Victoria3ModdingToolkit](https://github.com/jakeOmega/Victoria3ModdingToolkit) - Python toolkit for parsing, loading, and diffing Victoria 3's Clausewitz-engine game data files, generating JSON-based patch files for mods.
- [jomini](https://github.com/rakaly/jomini) - Low-level, performance-oriented Rust parser for the Clausewitz-engine save and game files used by EU4, EU5, CK3, HOI4, Vic3, Imperator, and other Paradox titles.
- [Jomini.js](https://github.com/nickbabcock/jomini) - JavaScript/WASM library (unrelated to the Rust `jomini` above, despite the shared name) for reading and writing the plaintext Clausewitz-engine save and game files used by EU4, CK3, HOI4, Stellaris, and other Paradox titles, into plain JS objects.
- [Rakaly CLI](https://github.com/rakaly/cli) - Command-line tool built on the `jomini` parser for melting Paradox Clausewitz-engine binary/Ironman save files to plaintext/JSON; the "Rakaly CLI" referenced by V3SAT and eu5-stats below.
- [pdx_unlimiter](https://github.com/crschnick/pdx_unlimiter) - Savegame manager, editor, and toolbox for Paradox Interactive's Grand Strategy games.
- [Paradox-Language-Support](https://github.com/DragonKnightOfBreeze/Paradox-Language-Support) - IntelliJ IDEA plugin for Paradox Interactive game mod developers, parsing and providing tooling support for the Clausewitz script language.
- [stellarmaps](https://github.com/oatmealproblem/stellarmaps) - Renders stylized, customizable galaxy maps directly from Stellaris save files.
- [pdx-tools](https://github.com/pdx-tools/pdx-tools) - Browser-based save file analyzer/visualizer built on the same author's jomini/rakaly parser stack, rendering maps, timelapses, and charts, plus an EU4 achievement speedrun leaderboard, entirely client-side.
  - Games: EU4, EU5, CK3, HOI4, Victoria 3, Imperator: Rome.
- [tiger](https://github.com/amtep/tiger) - Linter/validator for Paradox Interactive mod files, parsing the Clausewitz script format to catch common scripting mistakes.
  - Games: Crusader Kings III, Victoria 3, Imperator: Rome.
- [Pdoxcl2Sharp](https://github.com/nickbabcock/Pdoxcl2Sharp) - General-purpose C# parser for Paradox Interactive's Clausewitz-engine text file format.
- [stellaris-tech-tree](https://github.com/draconas1/stellaris-tech-tree) - Parses a Stellaris install's game/mod data (via CWTools) into an interactive, filterable tech tree dependency graph.
- [hoi4.py](https://github.com/samirelanduk/hoi4.py) - Python library for parsing Hearts of Iron IV save files (binary or plaintext) and plotting statistics from them.
- [The Cartographer](https://github.com/2kai2kai2/cartographer) - Discord bot and website for multiplayer EU4 communities, parsing save files to generate after-action-report images (borders, army/navy stats, top wars) and manage nation reservations.
- [SkanderKit](https://github.com/SkanderForge/SkanderKit) - Skanderbeg's dev kit: a C++ toolkit including a Clausewitz save/game file parser (to JSON/MsgPack), an Ironman savefile binary decoder, and a province/map `.bmp`-to-vector (SVG/GeoJSON) converter.
- [PDX-Save-Analyzer](https://github.com/cheap5789/PDX-Save-Analyzer) - Live file-watcher and dashboard for Paradox grand strategy saves, tracking country stats, wars, and events over time for AAR writing; EU5 is the first supported game.
- [V3SAT](https://github.com/alcaras/v3sat) - Scripts to convert Victoria 3 save files from Paradox's compressed binary format to JSON (via the Rakaly CLI) and generate reports/visualizations from them.
- [CK3-history-extractor](https://github.com/TCA166/CK3-history-extractor) - Parses a Crusader Kings III save file's full character/title/religion/culture lineage and renders it as a browsable, graph-illustrated "wiki" of the playthrough.
- [eu5-stats](https://github.com/alcaras/eu5-stats) - Analyzes Europa Universalis V multiplayer save files (melted via pdx-tools/Rakaly) and generates per-country comparison reports covering economy, military, technology, and societal values.
- [v3ref](https://github.com/alcaras/v3ref) - Static reference site for Victoria 3, regenerated each patch by parsing the game's own Clausewitz script files (`game/common/**`, localization) via the `jomini` library into JSON, rendered with Astro.
  - Sibling projects by the same author: [ck3ref](https://github.com/alcaras/ck3ref) (Crusader Kings III) and [eu5ref](https://github.com/alcaras/eu5ref) (Europa Universalis V, via the PyHelpersForPDXWikis parser).
- [stellaris-dashboard](https://github.com/eliasdoehne/stellaris-dashboard) - Reads Stellaris save files while you play and renders a historical graph dashboard and event ledger of the playthrough; Ironman-compatible via an in-game companion mod. See also [Stellaru](https://github.com/benreid24/Stellaru), a similar autosave-monitoring dashboard with real-time chart updates.
- [ck3-savetools](https://github.com/amtep/ck3-savetools) - Base savefile-scanning library for extracting data from Crusader Kings III savefiles; does not handle Ironman saves, which require additional undocumented Paradox-specific handling.
- [Babblewitz](https://github.com/pdx-tools/babblewitz) - Test corpus and benchmark harness qualifying the ecosystem of Clausewitz/Jomini parsers (including `jomini` above) for conformance, performance, and ergonomics; by the same author as the `jomini` Rust parser and pdx-tools site.
- [Victoria3-Tools](https://github.com/Lexa-B/Victoria3-Tools) - Python tools and notes for reading and surgically editing Victoria 3 `.v3` saves (byte-exact container, compression and checksum round-trip) and for researching mechanics from the shipped scripts; verified against 1.13.11.

#### Parasite In City

- [parasite_in_city_inspector](https://github.com/coreynguyen/parasite_in_city_inspector) - Viewer for assets embedded in the `data.win` (GameMaker) file of Parasite In City.

#### Related Designs (ParaWorld)

- [Paraworld_gsf_viewer](https://github.com/arceusVen1/Paraworld_gsf_viewer) - Flutter viewer (also hosted on GitHub Pages) for the `.gsf` 3D model files of ParaWorld (2006), based on community-deciphered format research.

#### Grinding Gear Games (Path of Exile)

- [libggpk](https://github.com/nohbdy/libggpk) - Original C++ library and command-line tool for extracting information from the GGPK archive format used by Path of Exile. See also [LibGGPK3](https://github.com/aianlinb/LibGGPK3), an actively maintained rewrite supporting both Path of Exile 1 and 2, and [VisualGGPK2](https://github.com/aianlinb/VisualGGPK2), a GUI application for viewing and editing Path of Exile's Content.ggpk built on that library.
- [ggpk-tools](https://github.com/Inndy/ggpk-tools) - 010 Editor binary template for the GGPK archive format plus a C program (`ggls`) listing its files.

#### Evening Star (Penny's Big Breakaway)

- [PennysBigTools](https://github.com/smb123w64gb/PennysBigTools) - Tools and format notes for Penny's Big Breakaway: MDL model exporters to OBJ and SMD, ImHex patterns for the game's model (`STAR_MDL`), layer (`STAR_LYR`), and palette (`STAR_PAL`) formats, and notes on model section layouts (vertices, UVs, bone weights, skeletons).

#### People Can Fly

##### Painkiller

- [Painkiller 3ds Max Plugins (Upd270522)](https://www.moddb.com/games/painkiller/downloads/painkiller-3ds-max-plugins) - 3ds Max import/export plug-ins for Painkiller assets (Upd270522) by dilettante
- [HavokXML2HKE converter for Ragdoll physics 3ds Max (Painkiller)](https://www.moddb.com/games/painkiller/downloads/havokxml2hke-converter-for-ragdoll-physics) - Converter Havok-XML to *.HKE (Havok Exporter) for ragdoll physics by dilettante. HavokPcXsContentTools_X64_2010-2-0_20101115 for 3dsmax9 x64 is also included.
- [PainFull Extractor v1.3.2 (Painkiller)](https://www.moddb.com/games/painkiller/downloads/painfull-extractor-v132) - Unpacker for Painkiller & NecroVision game resources (.pak files). This program is outdated and should be run in the WindowsXP (SP 2) compatibly mode. Use Dragon UnPACKer or QuickBMS as an alternative.
- [Painkiller converters mpk/dat to ASE and ASE to mpk/dat](https://www.moddb.com/games/painkiller/downloads/painkiller-converters-mpk-to-ase-and-ase-to-mpk) - Console utilities to convert the Painkiller mpk and dat geometry format to and from Ascii Scene (ASE): ase2mpk, mpk2ase, blend, PKBlend, dat2ase, and mpk2dat.

##### Dreamkiller

- [Dreamkiller Mapping Tools for 3ds Max](https://www.moddb.com/games/dreamkiller/downloads/dreamkiller-mapping-tools) - DKStaticMeshImp.dli - 3dsMax static mesh import plugin. UnpackTEXT.exe - texture extractor.

#### Perfect World International

- [pko-tools](https://github.com/Perseus/pko-tools) - Converts Perfect World / TOP (PKO) client character assets to glTF and back, enabling import, editing, and export of game models.
- [PKO-file-viewer](https://github.com/WeaponOwl/PKO-file-viewer) - Viewer/importer/exporter for Pirate King Online (PKO) and Tales of Pirates client resources, reading `Lgo`/`Lmo`/`Lxo`/`Lab` model and animation files along with various game data tables.
- [lab-parser](https://github.com/Perseus/lab-parser) - Converts Tales of Pirates `.lab` animation files (also used by the PKO client) to Collada (`.dae`), for viewing and editing character bone structure and animations in Blender.

#### Petroglyph Games

- [alo/ala max importer exporter (Star Wars: Empire at War)](https://www.moddb.com/groups/starwars-empire-at-war-fan-mod-group/downloads/aloala-max-importer-exporter) - the files needed for 3ds max to make ALO/ALA files.
- [Blender-ALAMAO-Plugin for 4.2LTS (Star Wars: Empire at War: Forces of Corruption)](https://www.moddb.com/games/star-wars-empire-at-war-forces-of-corruption/downloads/blender-alamao-plugin-for-42lts) - A plugin that allow reading and writing of ALAMO-Engine model(.alo) and animation(.ala) files. Specifically designed to work with Empire at War: Forces of Corruption.
- [Grey Goo Official Asset Adding Tools](https://www.moddb.com/games/grey-goo/downloads/grey-goo-asset-adding-tools) - Official Grey Goo SDK and asset tools for importing custom assets. Includes 32-bit 3DS Max plugin and tools for handling .meg files.
- [3DS Max 7 and 8 Plugin for Map Editor (Star Wars: Empire At War)](https://www.moddb.com/games/star-wars-empire-at-war/downloads/3ds-max-7-and-8-plugin-for-map-editor) - 3DS Max 7 and 8 Plugin for Map Editor.
- [Star Wars Empire At War FOC DDS Tool](https://www.moddb.com/games/star-wars-empire-at-war-forces-of-corruption/downloads/star-wars-empire-at-war-foc-dds-tool) - DDS texture tool for Star Wars: Empire at War modding. Part of Dr. Chelli Lona Aphra's modding resource collection. Provides general assistance for modding (may not apply to all situations).
- [Star Wars Empire At War FOC DDS Viewer & Thumbplug _tga1.10](https://www.moddb.com/games/star-wars-empire-at-war-forces-of-corruption/downloads/star-wars-empire-at-war-foc-dds-viewer-thumbplug-tga110) - DDS viewer and TGA thumbnail plugin for Star Wars: Empire at War modding (v1.10). Part of Dr. Chelli Lona Aphra's modding resource collection. Provides general assistance for modding.
- [Star Wars Empire At War FOC Alamo Object Importer 1.2](https://www.moddb.com/games/star-wars-empire-at-war-forces-of-corruption/downloads/alamo-object-importer-12) - Alamo object importer for 3DS Max for Star Wars: Empire at War modding (v1.2). Part of Dr. Chelli Lona Aphra's modding resource collection. Provides general assistance for modding.
- [Star Wars Empire At War FOC Alamo Viewer 1.2](https://www.moddb.com/games/star-wars-empire-at-war-forces-of-corruption/downloads/alamo-viewer-12) - Alamo viewer for Star Wars: Empire at War modding (v1.2). Part of Dr. Chelli Lona Aphra's modding resource collection. Provides general modding assistance.

#### PF Magic

- [catzng](https://github.com/sp00nznet/catzng) - C++17 reimplementation of PF Magic's Catz, Dogz and Oddballz (1995-1996) pet engine that reads the original game data files and renders the ball-and-stick creatures.
  - Formats: LNZ breed definitions, BHD/BDT animation index and frame data, SCP behavior scripts (research), CAT save files, NE resource DLLs, WAV/WVV audio, playscene backgrounds; documented in `docs/TECHNICAL.md`.
- [petz-file-formats](https://github.com/thenickdude/petz-file-formats) - Documentation of the reverse-engineered Petz, Dogz, Catz and Babyz file formats, with live in-browser examples.
- [petz-scp-reader](https://github.com/J-Sanderson/petz-scp-reader) - Node.js reader that translates .scp behavior scripts from the Petz games into human-readable text.
- [petz-petfile-reader](https://github.com/J-Sanderson/petz-petfile-reader) - Node.js parser that dumps Petz 3/4 first-generation `.pet` files into human-readable text, built on Reflet's pet file breakdown.
- [PetzFlmExtractor](https://github.com/mnemoli/PetzFlmExtractor) - C# extractor for Petz .flh files, built on a Kaitai Struct format description.
- [PetzMatrixReader](https://github.com/mnemoli/PetzMatrixReader) - Kotlin reader for the association matrix in Petz .pet files, generated from a Kaitai Struct description.
- [PetzThumbnails](https://github.com/mnemoli/PetzThumbnails) - Windows shell extension that shows thumbnails for Petz 2-4 .pet, .dog, .cat, .clo and .toy files.
- [LnzLive](https://github.com/mnemoli/LnzLive) - Godot web app for editing and previewing Petz LNZ breed files in the browser, with LNZ, BHD and BDT parsers.

#### Phenomic

##### SpellForce

- [spellforce_data_editor](https://github.com/leszekd25/spellforce_data_editor) - Data editor for the SpellForce series, reading and writing the game's Gamedata.cff data file.
- [spellforce_blender_plugins](https://github.com/leszekd25/spellforce_blender_plugins) - Blender plugins for importing/exporting SpellForce's 3D model, animation, and level formats, by the same author as spellforce_data_editor.
- [Spellforce-Spell-Framework](https://github.com/muddykat-tech/Spellforce-Spell-Framework) - Modding framework easing the creation of new spells for SpellForce: Platinum Edition.
- [tirganach](https://github.com/krateng/tirganach) - Python library for easier editing of SpellForce's GameData.cff file, an alternative to spellforce_data_editor.
- [SF2-ImpEx-for-Blender](https://github.com/Maxxxel/SF2-ImpEx-for-Blender) - Blender import/export tool for SpellForce 2 assets.
- [SpellForce-Freegame-Save-Editor](https://github.com/Spellforcawka/SpellForce-Freegame-Save-Editor) - C# editor for SpellForce: The Order of Dawn Free Game mode save files (campaign saves unsupported), with avatar validation and automatic backup.

##### BattleForge

- [SR-ImpEx-for-Blender](https://github.com/Maxxxel/SR-ImpEx-for-Blender) - Blender add-on to import/export BattleForge / Skylords Reborn 3D models, animations, materials, and collisions (DRS, BMG, SKA formats). Same author's earlier [BattleForgeToDDCs](https://github.com/Maxxxel/BattleForgeToDDCs) mass-converts .DRS models to glTF for use in other DCC tools (Maya, Houdini, 3ds Max).

#### Phoenix Games

- [PhoenixFATExtract](https://github.com/xan1242/PhoenixFATExtract) - Extracts the `.FAT`/`.A` file pairs of Phoenix Games' games (the `.A` file must sit next to the `.FAT`).

#### Cocktail Soft (Pia Carrot e Youkoso)

- [Pia-Carrot-e-Youkoso-3.3-Tool](https://github.com/gopicolo/Pia-Carrot-e-Youkoso-3.3-Tool) - Extracts and repacks in-game text from the GBA visual novel Pia Carrot e Youkoso!! 3.3 (Japan).

#### Doki Denki Studio (Piglet's Big Game)

- [pbg (decomp)](https://github.com/tgsm/pbg) - Matching decompilation of Piglet's Big Game (GameCube).

#### Piranha Bytes

- [ZenLib](https://github.com/ataulien/ZenLib) - Loading library for proprietary formats used by the engine in Gothic and Gothic II games.
- [OpenGothic](https://github.com/Try/OpenGothic) - Open-source reimplementation of the Gothic 2: Night of the Raven game client, loading the original game's data files and mods; requires an existing installation of Gothic 2.

##### Gothic 3

- [gothic3sdk](https://github.com/georgeto/gothic3sdk) - Unofficial Gothic 3 SDK documenting the Genome engine's DLLs and their exported functionality, for modders and reverse engineers.
- [G3Archive](https://github.com/gekonnn/G3Archive) - Gothic 3 .pak archive extractor and creator, based on NicoDE's G3Pak file format specification.
- [G3Archive-MassUnpack](https://github.com/gekonnn/G3Archive-MassUnpack) - Mass unpacker for Gothic 3 data files, built on top of G3Archive.
- [G3Randomizer](https://github.com/gekonnn/G3Randomizer) - Gothic 3 data randomizer built on a cropped version of G3Archive, for randomizer-style modding of the game's data files.
- [g3blend](https://github.com/georgeto/g3blend) - Blender addon to import and export Gothic 3 actors (.xact) and animations (.xmot).

##### Elex 2

- [crony-gui](https://github.com/jac3km4/crony-gui) - Small scripting framework for Elex 2.

#### Pivotal Games

- [CE.DAT.Tool](https://github.com/Ekey/CE.DAT.Tool) - Tool for extracting DAT archives from Pivotal Games titles.
  - Games: Conflict: Desert Storm, Conflict: Desert Storm II, Conflict: Vietnam, Conflict: Global Terror, Conflict: Denied Ops, The Great Escape.

#### PlatinumGames

- [platinumgames_stuff](https://github.com/Timo654/platinumgames_stuff) - Collection of Python scripts for PlatinumGames titles including Bayonetta 3 and Metal Gear Rising: Revengeance.
- [Ortus](https://github.com/tge-was-taken/Ortus) - Modding tools and .NET library for Metal Gear Rising: Revengeance (PC).
  - Formats: DAT archives (pack/unpack), WMB4 models (convert via Assimp), WTB textures, BXM binary XML (convert).

##### Bayonetta

- [bayonetta_patch](https://github.com/Kerilk/bayonetta_patch) - Patching system for modifying Bayonetta executable.
- [noesis_bayonetta_pc](https://github.com/Kerilk/noesis_bayonetta_pc) - Noesis plugin for PlatinumGames models/animations.
  - Games: Bayonetta series (1-3, Origins), Nier Automata, Metal Gear Rising Revengeance, MadWorld, The Legend of Korra, TMNT Mutants in Manhattan, Transformers Devastation, Starfox Zero, Astral Chain, The Wonderful 101, Vanquish, Anarchy Reigns, Babylon's Fall.
- [bayonetta_tools](https://github.com/Kerilk/bayonetta_tools) - Ruby toolkit for extracting/converting PlatinumGames assets (models, textures, animations). Supports Bayonetta 1-3, NieR: Automata, Astral Chain.
- [IDDTool](https://github.com/gdkchan/IDDTool) - Editor for Bayonetta *.idd texture files.
- [MESTool](https://github.com/gdkchan/MESTool) - Bayonetta text editing tool.
- [Bayonetta-2-Advanced-Save-Editor](https://github.com/Lakifume/Bayonetta-2-Advanced-Save-Editor) - Python save editor for Bayonetta 2 giving access to unused story-mode features and game checkpoints.
- [bayonetta_tools (delguoqing)](https://github.com/delguoqing/bayonetta_tools) - Early Python scripts for ripping Bayonetta 1 resources: DAT unpacking, WMB model parsing with a Blender importer, and MOT motion parsing, with XML-driven parser code generation.

##### Nier: Automata / Replicant

- [kaine](https://github.com/neptuwunium/kaine) - C# library for working with Nier Replicant 1.22 file formats.
- [replicant_templates](https://github.com/WoefulWolf/replicant_templates) - 010 Editor binary templates for NieR Replicant ver.1.22474487139 file formats including ARC archives, PACK containers, BXON files, and various model/material/texture formats.
- [replicant_toolkit](https://github.com/WoefulWolf/replicant_toolkit) - Toolkit for working with NieR Replicant file formats.
- [Blender2NieR](https://github.com/WoefulWolf/NieR2Blender2NieR) - Blender addon for exporting WMB/WTP/WTA/DAT/DTT formats to NieR games.
- [NieR2Blender](https://github.com/WoefulWolf/NieR2Blender_2_8) - Blender addon for importing NieR Automata and Replicant models.
- [Replicant2Blender](https://github.com/WoefulWolf/Replicant2Blender) - Blender addon for importing NieR Replicant ver.1.22 mesh packs and textures into Blender (alpha).
- [Automata_MCD_Patcher](https://github.com/WoefulWolf/Automata_MCD_Patcher) - Python script that unpacks NieR: Automata .mcd (text/font) files to JSON and repacks edited JSON back into an MCD, using a base MCD for fonts and glyphs.
- [Nier-Automata-editor](https://github.com/CensoredUsername/Nier-Automata-editor) - Save file editor for NieR: Automata.
- [NierEditora](https://github.com/XoQ2988/NierEditora) - Cross-platform save editor for NieR: Automata with CLI and Qt GUI, reading and writing both PC (`SlotData_*.dat`) and PS4 (`GameData`) saves, converting between them, and editing name, play time, money, XP, items, weapons and chips.
- [att](https://github.com/micktu/att) - NieR: Automata Text Tools for disassembling scripts and replacing files already extracted from the game's .cpk archives.
- [NierBlenderato](https://github.com/REDxEYE/NierBlenderato) - Blender addon for importing NieR: Automata assets.
- [NierPDK](https://github.com/REDxEYE/NierPDK) - Python development kit for working with NieR: Automata file formats.
- [rein-kuro](https://github.com/190nm/rein-kuro) - Python tools for NieR Reincarnation that decrypt the game's `octocacheevai` asset cache and encrypted resource files (JP/EN and closed-beta builds) and export cache differences to JSON.
- [NierDocs](https://github.com/ArthurHeitmann/NierDocs) - Collection of tools and documentation for modding Nier: Automata, including CPK and DAT/DTT file contents, map data and links to related tools.
- [AutomataDatExplorer](https://github.com/EM4Volts/AutomataDatExplorer) - Python script (builds to an exe) that opens NieR: Automata `.dat`, `.dtt` and `.eff` containers as folders from Explorer and repacks them; built on DATrepacker and the nier2blender unpacker.
- [Nier-Texture-Manager](https://github.com/Banz99/Nier-Texture-Manager) - C# tool to extract and repack textures of the PS3 and Xbox 360 releases of NieR, rearranging internal pointers.
- [ImHex_NierAutomata](https://github.com/ZeroOne010101/ImHex_NierAutomata) - ImHex pattern file for deciphering NieR:Automata save files.
- [nier2_tools](https://github.com/delguoqing/nier2_tools) - Python tools for NieR: Automata covering DAT unpacking, WMB model parsing (with a Blender submesh dump) and model replacement, WTA texture parsing and rebuilding, BXM parsing and MOT motion parsing.
  - See also [fmt_def](https://github.com/delguoqing/fmt_def), the author's small meta-language for describing binary file formats, with a Qt hex viewer and NieR: Automata definitions.

#### Panic (Playdate)

- [playdate-reverse-engineering](https://github.com/cranksters/playdate-reverse-engineering) - Reverse engineering notes and tools for Playdate handheld console.
- [librif](https://github.com/risolvipro/librif) - Lightweight library to encode and decode RIF, the grayscale image format used by Panic's Playdate handheld.
- [noclip.website (A Short Hike)](https://github.com/magcius/noclip.website/tree/main/src/AShortHike) - In-browser A Short Hike viewer.

#### MDF (Polanie)

- [polanie_sound_extractor](https://github.com/jstasiak/polanie_sound_extractor) - Extracts sound samples from the original sound archive file format of Polanie (1996 Polish RTS).
- [polanie-src](https://github.com/jstasiak/polanie-src) - Original 1996 source code (game and level editor) for Polanie (also known as VICTORY/OSADNICI), a Polish RTS, mirrored/reformatted from the developer's now-defunct site.
- [OpenPol](https://github.com/jstasiak/openpol) - Work-in-progress open source reimplementation of Polanie, loading the original game's proprietary data files.
- [Polanie CD data](https://github.com/jstasiak/polanie-cd-data) - Data ripped from the CD version of Polanie for format research.
- [polanie-resources](https://github.com/jstasiak/polanie-resources) - Curated list of resources on Polanie, including official materials, fan sites, remakes/reimplementations, and reviews.

#### Pole Chudes 2

- [pole-chudes-2](https://github.com/DenisSergeevitch/pole-chudes-2) - Faithful browser port of Pole Chudes 2 (1993 Russian DOS game show), reimplementing the game from its original binary assets and a disassembly-based reconstruction.

#### PopCap Games

- [PopStudio](https://github.com/PopGameTool/PopStudio) - Converter for many file formats used by PopCap Games (Plants vs. Zombies and others).
  - Formats: dz (Android, BlackBerry), rsb (Android, iOS, PS3, PS4, Xbox 360), ptx textures, xml.compiled, pam animations (versions 1-6).
- [Thunderball (decomp)](https://github.com/teampopwork/Thunderball) - WIP decompilation of the Peggle Deluxe 1.01 Windows/Steam executable.
- [PeggleEdit](https://github.com/IntelOrca/PeggleEdit) - WYSIWYG level editor for Peggle Nights, PopCap's standalone Peggle expansion.
- [re-plants-vs-zombies](https://github.com/Patoke/re-plants-vs-zombies) - Decompilation and engine modernization project for Plants vs. Zombies (GOTY), reading the original game's SexyAppFramework data files; replaces the legacy DirectDraw/Direct3D7 renderer with GLFW.
- [Ed1th's PvZ Toolkit](https://github.com/LambdaEd1th/ed1ths-pvz-toolkit) - Cross-platform Rust/Dioxus app for inspecting, editing, converting, and archiving Plants vs. Zombies resources.
  - Formats: RTON, PAM (PopAnim) animations, Compiled Text, WEM (Wwise audio), BNK (Wwise SoundBank), NEWTON manifests, PAK archives, RSB/RSG bundles, RSBPatch, DZip archives, SMF containers, CryptData, particle/trail effects, REANIM.
  - Backed by standalone Rust libraries published separately: [serde-rton](https://github.com/LambdaEd1th/serde-rton), [pam-codec](https://github.com/LambdaEd1th/pam-codec), [wem-audio](https://github.com/LambdaEd1th/wem-audio), [bnk-archive](https://github.com/LambdaEd1th/bnk-archive), [rsb-archive](https://github.com/LambdaEd1th/rsb-archive), [rsb-patch](https://github.com/LambdaEd1th/rsb-patch), [pak-archive](https://github.com/LambdaEd1th/pak-archive), [dzip-archive](https://github.com/LambdaEd1th/dzip-archive), [newton-manifest](https://github.com/LambdaEd1th/newton-manifest), [smf-container](https://github.com/LambdaEd1th/smf-container), [compiled-text](https://github.com/LambdaEd1th/compiled-text), [crypt-data](https://github.com/LambdaEd1th/crypt-data), [particle-codec](https://github.com/LambdaEd1th/particle-codec), [reanim-codec](https://github.com/LambdaEd1th/reanim-codec).
  - Standalone GUI/CLI tools by the same author: [RTON Editor](https://github.com/LambdaEd1th/rton-editor), [PAM Viewer](https://github.com/LambdaEd1th/pam-viewer), [dzip-tools](https://github.com/LambdaEd1th/dzip-tools).
- [TwinStar ToolKit](https://github.com/LambdaEd1th/TwinKleS.ToolKit) - Cross-platform CLI/GUI toolkit (`twins`) for modding PopCap Plants vs. Zombies 1 & 2 resources, with Windows/macOS/Android/iPhone right-click and share-sheet forwarders.
- [CircleShootApp](https://github.com/alula/CircleShootApp) - Decompilation of Zuma Deluxe (1.0.0).
- [XPR2](https://github.com/simontime/XPR2) - Extracts and repacks Xbox 360 XPR2 archives, as used in Zuma and a few other games.
- [pvz](https://github.com/bluisblu/pvz) (taken down; [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https%3A%2F%2Fgithub.com%2Fbluisblu%2Fpvz)) - Work-in-progress matching decompilation of the 0.9.9 beta build of Plants vs. Zombies, distinct from the existing GOTY-based re-plants-vs-zombies engine-modernization project.

#### Potion Craft

- [PotionCraftSaveEditor](https://github.com/foxwhite25/PotionCraftSaveEditor) - Rust command-line tool that decodes Potion Craft saves (JSON wrapped in XOR encryption and base64) into editable `meta.json` and `progress.json` files and re-encodes them.

#### Lobotomy Software (PowerSlave / Duke Nukem 3D Saturn)

- [SlaveDriver-Engine](https://github.com/Lobotomy-Software/SlaveDriver-Engine) - Official GPLv3 source release of Lobotomy Software's SlaveDriver Engine for the Sega Saturn (used for the Saturn ports of Duke Nukem 3D and the studio's other Saturn titles); game data is excluded from the release but the engine's original asset-loading code is included.
- [PowerslaveEX](https://github.com/svkaiser/PowerslaveEX) - Unofficial recreation of Lobotomy Software's PowerSlave/Exhumed FPS, built on original game logic and reading original asset data.

#### Primal Software

##### The I of the Dragon

- [Archive files plugin for Noesis (The I of the Dragon)](https://www.moddb.com/games/the-i-of-the-dragon/downloads/archive-files-plugin-for-noesis-v001) - Basic tools to work with archive resource files (.res).
- [primal-file-formats](https://github.com/AlexKimov/primal-file-formats) - File formats and tools for games by Primal Software.

#### Jordan Mechner (Prince of Persia)

- [Prince-of-Persia-Apple-II](https://github.com/jmechner/Prince-of-Persia-Apple-II) - Official original 1985-89 Apple II source code for Prince of Persia, released by creator Jordan Mechner.
- [pop-beeb](https://github.com/kieranhj/pop-beeb) - Port of the original Apple II version of Prince of Persia to the BBC Master, converting the game's original level and animation data.
- [PR (Princed Resources)](https://github.com/NagyD/PR) - Tool to export and import graphics and other data from and to DAT resource files of Prince of Persia 1 and 2.
- [pop2 (static recompilation)](https://github.com/mac-recomp/pop2) - Static recompilation of the Macintosh build of Prince of Persia 2: The Shadow and the Flame into native C++/WebAssembly; engine and tools only, requiring the original game data.
- [SDLPoP](https://github.com/NagyD/SDLPoP) - Open-source port of Prince of Persia, based on disassembly of the DOS version.

#### SynSophia (PriPara)

- [Prineo_RE](https://github.com/ExIfDev/Prineo_RE) - Reverse engineering of PriPara (SynSophia's arcade rhythm game)'s proprietary model format, documenting the `.BIN` geometry/skeleton container and `_tex.BIN` texture container (including the game's custom FNV-1 and Mersenne Twister crypto variants), plus a Noesis import plugin.

#### Pajamas Soft (Prism Ark)

- [PrismArkTools](https://github.com/Doddler/PrismArkTools) - Toolset for Prism Ark covering everything but standard archive extraction (for which the author recommends [Asmodean's tool](https://github.com/hiroshil/asmodean-tools)): packs standard archives, unpacks/repacks the separate battle-archive format, converts EPA images to/from PNG, and (de)compiles the scenario/text/filename script data.

#### Cyanide Studio (Pro Cycling Manager)

- [pcm-zces-parser](https://github.com/Strandfelt/pcm-zces-parser) - Reads and writes Pro Cycling Manager 26 `.zces` stage files (terrain, roads, objects, sprints) and exports elevation profiles, route maps, GeoJSON/GPX and readable JSON; format documented in `docs/FORMAT.md`.

#### Procedural Arts

##### Façade

- [facade_editor](https://github.com/G4B33/facade_editor) - Randomizer, corruptor, and editor for Façade. Randomizes sounds, textures, cursors, animations, and subtitles; replaces custom sound files with automatic downsampling; decompiles .bin, .map, and .rul files (Jess rule language); enables built-in debug features.
- [Facade (decompiled)](https://github.com/VideoGameSmash12/Facade) - Decompiled back-end source code of Façade, which was written entirely in Java.

#### Project I.G.I.

- [project-igi-studio](https://github.com/NaumanHSA/project-igi-studio) - Mission editor for Project I.G.I.: I'm Going In that reads your own copy of the game, with a map-based designer for guards, patrols, objectives and events, terrain shaping, and its own compiler that reads and writes the game's QVM script format.

#### The Indie Stone (Project Zomboid)

- [pzdataspec](https://github.com/cff29546/pzdataspec) - Parser and Kaitai Struct specifications for Project Zomboid save and game data files, built to support the companion [pzmap2dzi](https://github.com/cff29546/pzmap2dzi) project.

#### Toradora Portable (PSP)

- [Toradora-Portable-Dat-Extractor](https://github.com/frostbone25/Toradora-Portable-Dat-Extractor) - Command-line tool for extracting files from .dat archives used by the Toradora Portable (PSP) game.
- [OBJEditor](https://github.com/marcussacana/OBJEditor) - DLL library for building custom string editors for Toradora! Portable's OBJ files.

#### Double Fine (Psychonauts, Costume Quest)

- [CostumeQuest-Decomp (decomp)](https://github.com/Costume-Quest-Modding/CostumeQuest-Decomp) - Matching decompilation of Costume Quest (PC).
- [noclip.website (Psychonauts)](https://github.com/magcius/noclip.website/tree/main/src/psychonauts) - In-browser Psychonauts viewer.
- [DoubleFine-Explorer](https://github.com/bgbennyboy/DoubleFine-Explorer) - Explorer, viewer, and dumper for Double Fine game archives (Moai, Buddha, Remonkeyed engines). View, extract, and convert text, speech, music, scripts, and images.
  - Games: Broken Age, Brutal Legend, Costume Quest, Costume Quest 2, Day of the Tentacle Remastered, Full Throttle Remastered, Grim Fandango Remastered, Headlander, Iron Brigade, Massive Chalice, Psychonauts (Steam/GOG), Stacking, The Cave, Kinect Party.
- [Psychonauts-Explorer](https://github.com/bgbennyboy/Psychonauts-Explorer) - Tool to extract, view, and convert game resources from Psychonauts, supporting archives, DDS images, audio extraction (WAV/OGG), and PC/Xbox/PS2 versions.
- [BLPT](https://github.com/gdkchan/BLPT) - Package extractor/inserter for Brutal Legend's *.~h and *.~p archive files.
- [PsyShrink](https://github.com/Zvetkov/PsyShrink) - Prototype tool to extract and repack Psychonauts' original archive files.
- [PsychonautsStudio](https://github.com/RayCarrot/PsychonautsStudio) - Collection of file tools for the original Psychonauts.
- [psypkg](https://github.com/panzi/psypkg) - Python script to list, unpack, and mount (read-only, via FUSE) Psychonauts `.pkg` archives; uncompressed version only.
- [Open-Li-Po](https://github.com/Fancy2209/Open-Li-Po) - Reverse-engineering effort for Li-Po, the engine used by Psychonauts.

#### Psygnosis
- [teambuddies-level-editor](https://github.com/mattiadelfranco/teambuddies-level-editor) - Browser-based level editor and modding toolchain for Team Buddies (PSX, 2000), built from a reverse engineering of the game's data formats.
- [colony-wars-extractor](https://github.com/AcidicVoid/colony-wars-extractor) - Asset extractor for Colony Wars (PS1, 1997): exports 3D models as textured GLB, textures as PNG and audio as WAV from the extracted CD1/CD2 files.
- [psygnosis-templates](https://github.com/DASA-KAMOV/psygnosis-templates) - 010 Editor `.bt` templates for Psygnosis game data files (G-Police saves and the PSY_ BMP, FEB, MOT, PAL, RDA/RDI/RDR/RDT/RDX, RIFF, SFXSTR, SKL, TEX and VAG formats); rough and partly incomplete, used to research the formats behind owl and Hangar.

##### Lemmings

- [lemmings_3ds](https://github.com/esoteric-programmer/lemmings_3ds) - Nintendo 3DS homebrew port of Lemmings, reading the original DOS game's data files.
- [Lemmings.ts](https://github.com/tomsoftware/Lemmings.ts) - TypeScript/browser Lemmings remake that reads the original Lemmings, OhNo and Holiday game binaries on the fly (levels, graphics) and plays the original music by interpreting `adlib.dat`.
- [lemmings_music_player](https://github.com/tomsoftware/lemmings_music_player) - DOS player reading Lemmings' original `AdLib.dat` file to play back its music and sounds.
- [modlem](https://github.com/sulix/modlem) - Graphics editor for the MS-DOS versions of Lemmings: compresses and decompresses the `.DAT` format, extracts and recreates VGA graphics sets and menu graphics, and rebuilds `main.dat`.

##### WipeOut

- [wipeout-rewrite](https://github.com/phoboslab/wipeout-rewrite) - Re-implementation of the 1995 PSX game wipEout, reading the original game's data files. See also [jnmartin84's Dreamcast port](https://github.com/jnmartin84/wipeout-dc).
- [WipeOut Phantom Edition](https://github.com/wipeout-phantom-edition/wipeout-phantom-edition) - Enhanced PC source port of the original PlayStation WipeOut with improved graphics, physics, and audio; automatically extracts game data and music from the original PS1 bin/cue disc images.

##### G-Police

- [owl](https://github.com/DASA-KAMOV/owl) - Rust viewer, extractor and editor for Psygnosis game data: G-Police saved games (`.SAV`) and resource data tables (`.RDT`) on PC and PSX, with partial support for G-Police: Weapons of Justice, Tellurian Defense, Overboard!/Shipwreckers and Assault Rigs.

#### Pulmonear 2

- [pulmonear2-savefiles](https://github.com/luisparravicini/pulmonear2-savefiles) - JavaScript save file reader/writer for Pulmonear 2 with getters and setters for numbers, switches, name and future flag, plus a page that loads and re-saves a file.

#### Pump It Up

- [piupsp-tools](https://github.com/Xeeynamo/piupsp-tools) - Go tools for modding the two PlayStation Portable Pump It Up games, Exceed Portable and Zero Portable.
  - `piu-respack` unpacks and repacks the games' RESPACK resource archives.
  - `piu-makestx` converts StepMania SSC charts to the games' STX chart format (experimental; the README lists known issues such as unsupported tempo changes).

#### Punchline

- [Murugo/Misc-Game-Research (Rule of Rose)](https://github.com/Murugo/Misc-Game-Research/tree/main/PS2/Rule%20of%20Rose) - Reverse engineering notes for Rule of Rose (PS2).

#### Evil Dog Games (Punk-O-Matic 2)

- [punkomatic-js](https://github.com/iliazeus/punkomatic-js) - Punk-O-Matic 2 song data parser and player, running in-browser or Node.js; converts the game's proprietary song format to playable/exportable audio.

#### Purple Software

- [CMVS_VideoDecode](https://github.com/pkuislm/CMVS_VideoDecode) - Transcodes Purple Software's proprietary CMV video format used by the CMVS visual novel engine.
  - See also [CMV6Encode](https://github.com/pkuislm/CMV6Encode), the counterpart encoder.
- [PS3Packer](https://github.com/pkuislm/PS3Packer) - Repacks Purple Software's PS3 opcode-based script format after translation.
- [CMVS-Engine](https://github.com/xmoezzz/CMVS-Engine) - Tools for Purple Software's CMVS engine: CPZV6Unpacker (`.cpz` version 6 archives), Pb3Decoder (`.pb3` to BMP), Ps2TextDumper/Ps3TextDumper (dump strings from `.ps2`/`.ps3` scripts) and PurplePS3Packer (repacks `.ps3` scripts for translation).

### Q
#### OnNet (QPang)

- [QPang2OBJ](https://github.com/Gericom/QPang2OBJ) - Converts QPang's proprietary 3D model format to OBJ.

#### Quantic Dream

- [QD.BIG.Tool](https://github.com/Ekey/QD.BIG.Tool) - Extractor for BigFile archives from Quantic Dream games.
  - Games: Beyond: Two Souls, Heavy Rain, Detroit: Become Human.
- [OMK](https://github.com/sosso33/omikron-tns-omk-engine) - From-scratch, dependency-free C++20 reimplementation of the engine behind Omikron: The Nomad Soul (1999), built from original research into the game's data formats.

#### Imagineer (Quest 64)

- [Quest64-Recomp](https://github.com/Rainchus/Quest64-Recomp) - Static recompilation of Quest 64 (N64) into a native executable.
- [Quest64-Decomp](https://github.com/Rainchus/Quest64-Decomp) - Matching decompilation of Quest 64 (N64).

#### Quintet

- [quintet](https://github.com/Gemini-REbirth/quintet) - C++ decompressor (`quintdec`, LZ with bitstream decoding) for the compressed data of Quintet's Super Nintendo games.
- [GaiaLabs](https://github.com/Azarem/GaiaLabs) - Illusion of Gaia (Gaia Gensouki) ROM hacking toolkit in .NET 8: asset extraction and editing, ROM rebuilding, decompressed loading and MSU-1 audio support.
  - [gaia-core](https://github.com/Azarem/gaia-core) - TypeScript (Node and browser) ROM reading, writing and rebuilding library of the GaiaLabs platform, with a step-by-step guide for mapping other SNES ROMs.
  - [gaia-mapper](https://github.com/Azarem/gaia-mapper) - Browser-based SNES tileset and tilemap editor for Illusion of Gaia and other Quintet-engine games.
  - [gaia-spriter](https://github.com/Azarem/gaia-spriter) - Browser-based read-only sprite-set viewer for Illusion of Gaia: bundles, pointer-table sets, frames and parts with their GFX page tiles and palettes.

#### ADvertainment Software (Quiver)

- [quiver_ripper](https://github.com/Yagotzirck/quiver_ripper) - Resource extractor for Quiver (1997, DOS).

### R
#### Semiwork (R.E.P.O.)

- [R.E.P.O-Save-Editor](https://github.com/N0edL/R.E.P.O-Save-Editor) - Python GUI save editor for R.E.P.O, allowing edits to stats, currency, level, and other save variables.
- [R.E.P.O.GameSaveEditor](https://github.com/Aeunal/R.E.P.O.GameSaveEditor) - Python GUI tool to decrypt, edit, and re-encrypt R.E.P.O. save files, with views of inventory, item instances, and player stats.

#### Ruud van Gaal / Dolphinity (Racer)

- [Racer.DOF1Converter](https://github.com/Grille/Racer.DOF1Converter) - Reads Racer (car simulator)'s proprietary `.dof` 3D model format and converts it to Wavefront `.obj`.

#### Racjin

##### Busin 0: Wizardry Alternative Neo

- [Busin0Translation](https://github.com/Fabulu/Busin0Translation) - English fan translation toolchain for Busin 0: Wizardry Alternative Neo (PS2), including the scripts that decode the game's text and graphics (font atlases), the translation data, and the build pipeline that produces a patched, real-hardware-compatible disc image.

#### Radical Entertainment

- [scarface-p3d](https://github.com/aap/scarface-p3d) - Code to deal with P3D files from "Scarface: The World is Yours".
- [map-data-editor](https://github.com/WeaselOnaStick/map-data-editor) - Blender 2.80+ addon for editing SHAR map data like road networks, fences, paths, locators, and level trees in The Simpsons: Hit & Run.
- [BITSS-Batch-Image-To-Shader-Script](https://github.com/WeaselOnaStick/BITSS-Batch-Image-To-Shader-Script) - Windows Forms (C#) tool that batch-converts PNG/JPG images into appendable .p3dxml Pure3D XML files, writing shader and texture parameter chunks for use with Lucas' Pure3D Editor.
- [Pure3D](https://github.com/handsomematt/Pure3D) - .NET library for loading and manipulating the Pure3D file format used in Radical Entertainment games (The Simpsons: Road Rage, The Simpsons: Hit & Run, Crash Tag Team Racing).
- [cttr](https://github.com/bluisblu/cttr) - Work-in-progress matching decompilation of Crash Tag Team Racing (GameCube), also covering the Japanese "Crash Bandicoot: Gatchanko World" release.
- [NetP3DLib](https://github.com/Hampo/NetP3DLib) - Actively maintained .NET library for reading/writing Radical Entertainment Pure3D files (Simpsons Hit & Run; extensible to Hulk, Scarface, Prototype, Crash Tag Team Racing). See also [Pure3D](https://github.com/handsomematt/Pure3D) above.
- [P3DTool](https://github.com/Hampo/P3DTool) - Command-line tool for merging, sorting, deduplicating, and (de)compressing Pure3D file chunks.
- [Pure3DDataViewer](https://github.com/Hampo/Pure3DDataViewer) - GUI tool for viewing and editing Pure3D file data.
- [LuaP3DLib](https://github.com/Hampo/LuaP3DLib) - Lua class system for parsing and dynamically editing Pure3D (P3D) file chunks in Simpsons: Hit & Run mods.
- [SHAR-Save-Game](https://github.com/Hampo/SHAR-Save-Game) - Library and editor for Simpsons: Hit & Run save game files.
- [SHARCarPhysicsObjectGenerator](https://github.com/Hampo/SHARCarPhysicsObjectGenerator) - CLI tool that generates vehicle Physics Object chunks in Simpsons: Hit & Run P3D car files.
- [SHARMipMapGenerator](https://github.com/Hampo/SHARMipMapGenerator) - Generates and inserts MipMap texture chunks into Simpsons: Hit & Run Pure3D files.
- [LuaSPTLib](https://github.com/Hampo/LuaSPTLib) - Lua library for parsing and modifying Simpsons: Hit & Run SPT sound-parameter files.

#### Rage of Mages

- [againrom-engine](https://github.com/againrom/againrom-engine) - Go (Ebitengine) engine for Rage of Mages and Rage of Mages II: Necromancer that reads maps, graphics, sounds, music and movies from the original game files, with a map editor.
- [againrom-knowledge](https://github.com/againrom/againrom-knowledge) - Research documentation of Rage of Mages and selected Rage of Mages II file formats (maps, graphics, texts, saves) and engine behaviour, with a small claim-reading tool; companion to againrom-engine.

#### Gravity (Ragnarok Online)

- [libgrf](https://github.com/cmbasnett/libgrf) - Library for reading GRF archives found in Ragnarok Online.
- [grf-python](https://github.com/cmbasnett/grf-python) - Python wrapper for libgrf.
- [noclip.website (Ragnarok Online)](https://github.com/magcius/noclip.website/tree/main/src/RagnarokOnline) - In-browser Ragnarok Online map viewer.
  - Formats: RSW (world), GND (ground/terrain), RSM (models), GAT (altitude/collision), SPR/ACT (sprites and sprite animation), STR (effects), Granny (`.gr2` models and animation).
  - Features: Water, weather and particle effects, dynamic lights, shadows, warp portals, name tags, pathfinding, era selection, and BGM playback.
- [GrfUnpack](https://github.com/exectails/GrfUnpack) - PAK and GRF archive unpacker for Ragnarok Online (Arcturus/RO).
- [midgarts](https://github.com/drgomesp/midgarts) - Multi-platform Ragnarok Online MMORPG client reimplementation using an ECS architecture, reading original sprites and configuration from `.grf` client files.
- [RagnarokRebuildTcp](https://github.com/Doddler/RagnarokRebuildTcp) - Unity-based Ragnarok Online-like server/client that imports maps, sprites, and music extracted from an original `data.grf` client. Active successor to the archived Doddler/RagnarokRebuild.
- [korangar](https://github.com/vE5li/korangar) - Next-gen Ragnarok Online client written in Rust, reading original client GRF data; adds real-time lighting, a customizable UI, and removes the fixed-aspect-ratio limitation of the official client.
- [unityro](https://github.com/guilhermelhr/unityro) - Unity-based Ragnarok Online client with runtime-threaded loading of original client `.grf` files, connecting to rAthena/Hercules-based servers.
- [GRF](https://github.com/arminherling/GRF) - C# library for loading Ragnarok Online GRF archive files.
- [BrowEdit3](https://github.com/Borf/BrowEdit3) - Editor for Ragnarok Online's RSW (world), GND (ground/terrain), and GAT (altitude/collision) map files. Actively maintained successor to the older [browedit](https://github.com/Borf/browedit).
- [GRFExtractor](https://github.com/Dizzzlectic/GRFExtractor) - Python CLI to inspect, list, extract, verify and repack Ragnarok Online GRF v2/v3 archives, covering stored/zlib entries, legacy DES and supported protected kRO entries.
- [roBrowserLegacy-RemoteClient-Rust](https://github.com/Flux159/roBrowserLegacy-RemoteClient-Rust) - Single-binary Rust remote client for roBrowserLegacy that serves Ragnarok Online assets extracted from GRF archives on demand.

#### Atari, Inc. (Raiders of the Lost Ark)

- [Raiders2600](https://github.com/halkuncode/Raiders2600) - Fully reverse-engineered and commented disassembly source code for the Atari 2600 classic Raiders of the Lost Ark (1982).

##### I, Robot

- [I-Robot-Editor](https://github.com/manfreda-dot-org/I-Robot-Editor) - Work-in-progress level viewer/editor for Atari's 1983 coin-op game I, Robot.

##### Pole Position

- [ppengine](https://github.com/jonathanopalise/ppengine) - 3D remake of Atari's Pole Position coin-op, with game logic reverse-engineered directly from the arcade ROMs.

##### Star Raiders

- [StarRaiders](https://github.com/lwiest/StarRaiders) - Reverse-engineered, complete, and fully documented 6502 assembly language source code for Star Raiders (Atari 8-bit, 1979).

##### RAD Graphics Files (Atari/Tengen)

- [RadViewer](https://github.com/yaz0r/RadViewer) - Viewer for the graphic RAD files used internally at Atari/Tengen during the 80s and 90s, with basic support for pages, cells, animation and sequences. SDL3/OpenGL/Dear ImGui-based.

#### RealSpace3 Engine Games (RaiderZ, GunZ)

- [z3ResEx](https://github.com/x1nixmzeng/z3ResEx) - Extracts the filesystem from RaiderZ and GunZ: The Second Duel clients, with listing and filtering by filename criteria.
- [z3-tools](https://github.com/x1nixmzeng/z3-tools) - Early tools for RealSpace3 games, including launcher .bin to plaintext conversion and a parser for MAIET Patch File update files.
- [gzreplayex](https://github.com/x1nixmzeng/gzreplayex) - GunZ replay examiner parsing the REC (Korean beta) and GZR v1.0 to v11.0 replay formats.

#### Rain World

- [rain-world-save-editor](https://github.com/rostok/rain-world-save-editor) - Python command-line tool that converts a Rain World save file to human-readable text and back, updating the checksum; intended for narrowing down the part of a save that crashes the game.
- [rainworld-simple-mapper](https://github.com/rostok/rainworld-simple-mapper) - Python script rendering Rain World region geometry (solids, platforms, slopes) as SVG maps, with workshop mod overrides taking priority over vanilla files.

#### Cygnus Studios (Raptor: Call of the Shadows)

- [dosraptor](https://github.com/skynettx/dosraptor) - Original DOS source code (v1.2) for Cygnus Studios' Raptor: Call of the Shadows (published by Apogee Software, 1994), including the Apogee Sound System and a free DMX-library replacement (APODMX) in place of the proprietary DMX library.
- [raptor](https://github.com/skynettx/raptor) - Reverse engineering and tooling project for Raptor: Call of the Shadows, working with the game's original data files.

#### Rare

- [sssv (decomp)](https://github.com/mkst/sssv) - Matching decompilation of Space Station Silicon Valley (N64).

##### Battletoads

- [battlemaniacs-restoration](https://github.com/maxim-zhao/battlemaniacs-restoration) - Restoration project for Battletoads in Battlemaniacs (Sega Master System), reverse engineering the ROM to reinstate content cut relative to the SNES original.
- [BattletoadsRaceEditor](https://github.com/spiiin/BattletoadsRaceEditor) - C# hex-table editor for Battletoads race (track) objects (NES, per its README); reads and writes the 114 race-object records (type, X/Y/Z position, blink time, jump power) stored at ROM offset 0x1EDFE.

##### Donkey Kong Country

- [DKC2-disassembly](https://github.com/p4plus2/DKC2-disassembly) - Disassembly of Donkey Kong Country 2: Diddy's Kong Quest (SNES).
- [UnDKC3](https://github.com/gdkchan/UnDKC3) - Text editor for Donkey Kong Country 3: Dixie Kong's Double Trouble!.
- [dkc2-maps](https://github.com/francislr/dkc2-maps) - Level viewer for Donkey Kong Country 2: Diddy's Kong Quest (SNES).

##### Banjo-Kazooie

- [noclip.website (Banjo-Kazooie)](https://github.com/magcius/noclip.website/tree/main/src/BanjoKazooie) - In-browser Banjo-Kazooie viewer.
- [Banjo-Kazooie-Floor-Tool](https://github.com/oohnahleevay/Banjo-Kazooie-Floor-Tool) - Tool to modify floor collision properties in Banjo-Kazooie.
- [Banjo-s-Backpack](https://github.com/RareExports/Banjo-s-Backpack) - Level editor for Banjo-Kazooie (map and object editing).
  - See also [io_scene_obj_rgba](https://github.com/RareExports/io_scene_obj_rgba), a Blender addon adding vertex color support to the OBJ importer for files exported by RareExports's tools above.
- [BKSaveEditor](https://github.com/MaikelChan/BKSaveEditor) - Cross-platform save editor for Banjo-Kazooie covering Nintendo 64 saves and the Banjo Recompiled PC port, with slot copy and delete.
- [Bottles_Glasses](https://github.com/RareExports/Bottles_Glasses) - Model and map renderer for Banjo-Kazooie and Banjo-Tooie.
- [banjo-kazooie (decomp)](https://github.com/n64decomp/banjo-kazooie) - Matching decompilation of Banjo-Kazooie (N64).
- [BanjoRecomp](https://github.com/BanjoRecomp/BanjoRecomp) - Banjo: Recompiled, a native PC port of Banjo-Kazooie (N64) made by statically recompiling the ROM with N64Recomp and rendering with RT64, with mod support.
- [BinjoKazooie](https://github.com/ThatCowGuy/BinjoKazooie) - Parses, exports, and replaces data within Banjo-Kazooie model BIN files.
- [bk_level](https://github.com/minirop/bk_level) - Converts binary level blobs from Banjo-Kazooie to/from `.obj` and `.yaml`.
- [stop-n-swop-toolkit](https://github.com/AdamRVierra/stop-n-swop-toolkit) - Toolkit for swapping Stop 'n' Swop data between Banjo-Kazooie and N64 homebrew carts.

##### Banjo-Tooie

- [noclip.website (Banjo-Tooie)](https://github.com/magcius/noclip.website/tree/main/src/BanjoTooie) - In-browser Banjo-Tooie viewer.
- [WumbasWigwam](https://github.com/RareExports/WumbasWigwam) - Level exporter for Banjo-Tooie (Blender import support).
- [BK2BT](https://github.com/Muzzarino/BK2BT) - Fast3DEX to Fast3DEX2 microcode converter for Banjo-Kazooie model files to Banjo-Tooie format. Includes model previewer and converter.
- [banjo-tooie (decomp)](https://github.com/Mr-Wiseguy/banjo-tooie) - Work-in-progress matching decompilation of Banjo-Tooie (N64).

##### Donkey Kong 64

- [noclip.website (Donkey Kong 64)](https://github.com/magcius/noclip.website/tree/main/src/DonkeyKong64) - In-browser Donkey Kong 64 viewer.
- [DK64MapGenerator](https://github.com/GloriousLiar/DK64MapGenerator) - Tool for generating Donkey Kong 64 map and floor files from 3D meshes.
- [DK64-Viewer](https://github.com/RareExports/DK64-Viewer) - Model and map viewer for Donkey Kong 64.
- [dk64_lib](https://github.com/ThomasJRyan/dk64_lib) - Library for extracting data from Donkey Kong 64 ROMs.
- [Donkey-Kong-64-Recompiled](https://github.com/Rainchus/Donkey-Kong-64-Recompiled) - Static recompilation of Donkey Kong 64 (N64) into a native executable.

##### Diddy Kong Racing

- [noclip.website (Diddy Kong Racing)](https://github.com/magcius/noclip.website/tree/main/src/DiddyKongRacing) - In-browser Diddy Kong Racing viewer.
- [DKR-Decompressor](https://github.com/DavidSM64/DKR-Decompressor) - Command-line tool for compressing and decompressing game assets from Diddy Kong Racing (N64).
- [dkr_model_tool](https://github.com/DavidSM64/dkr_model_tool) - Model conversion tool for Diddy Kong Racing (N64). Converts between 3D model formats and DKR binary format.

##### Perfect Dark


- [diddy-kong-racing (decomp)](https://github.com/davidsm64/diddy-kong-racing) - Matching decompilation of Diddy Kong Racing.
- [perfect_dark (PC port)](https://github.com/perfect-dark-pc-port/perfect_dark) - Decompilation-based PC port of Perfect Dark (N64), built on n64decomp/perfect_dark and reading original game assets.
- [perfect_dark (N64 decomp)](https://github.com/n64decomp/perfect_dark) - Matching decompilation of Perfect Dark (N64) that the PC port above is built on (mirror of the canonical GitLab repo).
- [pd_blendtools](https://github.com/rafccq/pd_blendtools) - Blender addon for editing Perfect Dark (N64) levels and models.
- [PDSaveEditor](https://github.com/MaikelChan/PDSaveEditor) - Cross-platform Perfect Dark save editor for Nintendo 64 and PC saves that edits the whole save file, copies and deletes slots and converts saves between the two formats.

##### GoldenEye 007

- [GoldenRecomp](https://github.com/kholdfuzion/GoldenRecomp) - Decompilation-based PC recompilation of GoldenEye 007 (N64), built on the n64decomp/007 decompilation and reading original game assets.
- [007 (N64 decomp)](https://github.com/n64decomp/007) - Matching decompilation of GoldenEye 007 (N64) that the recompilation above is built on (mirror of the canonical GitLab repo).
- [noclip.website (GoldenEye 007)](https://github.com/magcius/noclip.website/tree/af395a5805f5b6c2f5909faf1d8dc33f0f9e6978/src/GoldenEye007) - In-browser GoldenEye 007 viewer (pinned to last commit before viewer was removed).
- [GoldEditor](https://github.com/carnivoroussociety/GoldEditor) - Setup editor for GoldenEye 007 game configurations.
- [GE64SaveEditorWV](https://github.com/zeroKilo/GE64SaveEditorWV) - Savegame editor for GoldenEye 64 EEPROM saves in the .eep format used by Project64.
- [ge_bgfile_optimizer](https://github.com/AXDOOMER/ge_bgfile_optimizer) - Documents and optimizes GoldenEye 007's background (bg) file format: room data tables, portal/visibility data, and 1172-compressed room mapping/point-table binaries.
- [XBLA-Setup-Editor](https://github.com/murkantor/XBLA-Setup-Editor) - Modding tool for GoldenEye 007 XBLA (Xbox Live Arcade), editing XEX files, setup files, and weapon configurations.
  - Features: STR/ADB string database editor for in-game text/localization, multiplayer weapon set editor, setup file conversion/patching.
- [getools](https://github.com/burnsba/getools) - GoldenEye 007 (N64) tools for extracting and converting the game's original assets.
- [GoldeneyeDoorCalc](https://github.com/burnsba/GoldeneyeDoorCalc) - Calculates door setup values for GoldenEye 007 (N64) level data, companion to the same author's getools.
- [beanRecomp](https://github.com/Fable2Recomp/beanRecomp) - Static recompilation of the GoldenEye 007 Xbox 360 Live Arcade (XBLA) remaster.

##### Conker's Bad Fur Day

- [conker (decomp)](https://github.com/mkst/conker) - Matching decompilation of Conker's Bad Fur Day (N64).
- [clr_unpack](https://github.com/birdytsc/clr_unpack) - Tool for unpacking the .RBM CAFF files of Conker: Live & Reloaded (retail and demo builds), with file listing and individual file dumping.

##### Dinosaur Planet

- [dinosaur-planet](https://github.com/zestydevy/dinosaur-planet) - In-progress matching decompilation of the unreleased Dinosaur Planet (N64), predecessor to Star Fox Adventures.
- [dinosaur-planet-precomp](https://github.com/zestydevy/dinosaur-planet-precomp) - Precompilation tooling for the Dinosaur Planet decompilation above.

##### Banjo-Kazooie (Xbox 360)

- [bk360 (decomp)](https://github.com/banjo360/bk360) - Matching decompilation of Banjo-Kazooie (Xbox 360).

##### Banjo-Kazooie: Nuts & Bolts

- [garage](https://github.com/Torphedo/garage) - PC vehicle editor (Garage Opener) for Banjo-Kazooie: Nuts & Bolts that opens vehicle files from Xenia or the Xbox 360 STFS save container, with a 3D view of parts, part search and overlap/size validity checks.

##### Blast Corps

- [blastcorps (decomp)](https://github.com/retroplastic/blastcorps) - Matching decompilation of Blast Corps (N64).
- [blastimation](https://github.com/retroplastic/blastimation) - Texture and animation viewer for Blast Corps, reading directly from the ROM or from the blastcorps decomp's splat asset YAML.
- [BlastCorpsEditor](https://github.com/queueRAM/BlastCorpsEditor) - Level editor for Blast Corps (N64).
- [Blast-Corps-Save-editor](https://github.com/SunakazeKun/Blast-Corps-Save-editor) - Save editor for Blast Corps (N64) EEPROM512 save files, including the save checksum calculation.

##### Grabbed by the Ghoulies

- [project-grabbed](https://github.com/x1nixmzeng/project-grabbed) - Reverse engineering toolkit to explore and extract files from Grabbed by the Ghoulies and other Rare Xbox/Xbox 360 titles.
  - Games: Grabbed by the Ghoulies (demo & retail), Kameo: Elements of Power, Conker: Live & Reloaded, Perfect Dark Zero, Viva Piñata, Banjo-Kazooie: Nuts & Bolts, 1 vs. 100.
  - Formats: CAFF (multiple versions), localisation files, audio, fonts, textures; includes a reverse hash lookup tool and loose bundle extractor.
- [tooie-save-edit](https://github.com/cxd4/tooie-save-edit) - Nintendo 64 EEPROM save data editor for Banjo-Tooie.

##### Kameo: Elements of Power

- [KameoRePowered](https://github.com/MaxDeadBear/KameoRePowered) - Static recompilation of Kameo: Elements of Power (Xbox 360) into a native executable.

##### Viva Piñata

- [TiP-Recomp](https://github.com/SolarCookies/TiP-Recomp) - Static recompilation of Viva Piñata: Trouble in Paradise (Xbox 360) into a native executable.
- [VivaPinata_010Editor_Templates](https://github.com/SolarCookies/VivaPinata_010Editor_Templates) - 010 Editor binary templates for Viva Piñata's in-house asset formats, currently covering the Piñata requirements files (`aid_reqspinata`), with an auto-run template list.
- [VP-Unpack](https://github.com/CaiaTheFireFly/VP-Unpack) - Work-in-progress unpacker for Viva Pinata .PKG archives, currently extracting the embedded .CAFF, .VREF and .VDAT files; support for Trouble in Paradise, the Xbox edition and Banjo-Kazooie: Nuts & Bolts is planned.

##### Jeopardy!

- [JeopardyNesTextTool](https://github.com/romhack/JeopardyNesTextTool) - Huffman compression tool and text editor for NES Jeopardy! 25th Anniversary Edition and its hacks.

#### Raven Shield

- [Ravenshield-audio-extractor](https://github.com/StenApp/Ravenshield-audio-extractor) - Python tool that extracts all audio from Tom Clancy's Rainbow Six 3: Raven Shield and its expansions, resolving UAX names where possible and decoding SS0 streams through vgmstream-cli.

#### Raven Software

##### Shadowcaster

- [Windowcaster](https://github.com/darkhaven3/windowcaster) - Open-source port of Shadowcaster (1993, Raven Software) to modern Windows, reading the original game's data files.
- [libby](https://github.com/darkhaven3/libby) - Command-line utility to extract or replace the contents of Shadowcaster's .LIB archive files (DOS).

##### Heretic II

- [Quake Model to FlexModel Converter](https://www.moddb.com/games/heretic-ii/downloads/quake-model-to-flexmodel-converter-aka-convert) - Converts Quake models to FlexModel format. Preserves vertex placement only (no skeletal structure), suitable for static models, not animated player models.
- [FlexModel to Wavefront Object Converter (FM2OBJ)](https://www.moddb.com/games/heretic-ii/downloads/flexmodel-to-wavefront-object-converter-aka-fm2obj) - Exports Heretic II animation frames (e.g., conjure11, draw5) as 3D meshes in Alias/Wavefront OBJ format. Can export Corvus or Kiera in specific poses, with option to export each mesh node (head, arm, etc.) as separate meshes.
- [Heretic II Toolkit v1.06](https://www.moddb.com/games/heretic-ii/downloads/heretic-ii-toolkit-v106) - Official Heretic II modding toolkit. Usually included with the Heretic II CD, but available for download here (v1.06).
- [Heretic2R](https://github.com/m-x-d/Heretic2R) - Reverse-engineered/reconstructed source port of Raven Software's Heretic II, reading the original game's data files.

##### Soldier of Fortune

- [Official 3dsmax 3x plugin (Soldier of Fortune)](https://www.moddb.com/games/soldier-of-fortune/downloads/official-3dsmax-3x-plugin) - Official GHOUL exporter for 3DS Max 3.x. Includes Controller for 3D Studio Max (avg_ctrl.dlc), Softimage|3D import plugin, and GHOUL prep program.
- [.m32 to .tga/.adp to .wav file converters (Soldier of Fortune)](https://www.moddb.com/games/soldier-of-fortune/downloads/m32-to-tga-file-converter) - Convert your .m32 (SoF) texture files to manageable .tga texture files with an easy to use GUI. Also includes .adp to .wav for audio conversion. Also includes source code.
- [.m32 tool (Soldier of Fortune)](https://www.moddb.com/games/soldier-of-fortune/downloads/m32-tool) - .m32 tool is a texture conversion utility for Soldier of Fortune. Allows batch conversion of .tga files to .m32.
- [.os script decompiler v2.0 (Soldier of Fortune)](https://www.moddb.com/games/soldier-of-fortune/downloads/os-script-decompiler-v20) - Command line program that tries to convert .os files back into .ds file form.

##### Jedi Knight: Jedi Academy / Jedi Outcast

- [OpenJK](https://github.com/JACoders/OpenJK) - Community-maintained continuation of Raven Software's GPL-released engine source for Star Wars Jedi Knight: Jedi Academy (singleplayer & multiplayer) and Jedi Knight II: Jedi Outcast (singleplayer), forming the base engine for ongoing modding and format work on both titles.
- [OpenJK-Tools](https://github.com/JACoders/OpenJK-Tools) - Community effort to maintain and improve Raven Software's original SDK tools for Star Wars Jedi Academy and Jedi Outcast.
- [Blender-Jedi-Academy-Tools](https://github.com/mrwonko/Blender-Jedi-Academy-Tools) - Blender importer and exporter for Raven Software's Ghoul2 model/animation format (.gla/.glm).
##### Marvel: Ultimate Alliance

- [MUA.BIN.Tool](https://github.com/Ekey/MUA.BIN.Tool) - Tool for extracting BIN archives from Marvel: Ultimate Alliance 1/2 (2016 Zoe Mode re-release; originals developed by Raven Software).
- [igb-blender](https://github.com/KaikoClanworth1/igb-blender) - Blender 4.4 add-on to import/export Alchemy Engine IGB/IGZ files of X-Men Legends 1-2 and Marvel: Ultimate Alliance, with a map maker, actor/skeleton/animation pipeline, conversation editor and texture editor.

#### DreamForge Intertainment (Ravenloft)

- [LoftRES](https://github.com/LaZar00/LoftRES) - Extracts/generates and decrypts/converts RES resource archives and RAW images for Ravenloft: Strahd's Possession and Ravenloft: Stone Prophet.
- [LoftANM](https://github.com/LaZar00/LoftANM) - Extracts/generates ANM animation files for Ravenloft videogames such as Ravenloft: Strahd's Possession.
- [LoftTExt](https://github.com/LaZar00/LoftTExt) - Extracts/generates the in-game text stored in T files for Ravenloft: Strahd's Possession and Ravenloft: Stone Prophet.

#### Experience Inc. (Ray Gigant)

- [RG.BIN.Tool](https://github.com/Ekey/RG.BIN.Tool) - Tool for extracting BIN archives from Ray Gigant.
- [bra_tool](https://github.com/Chenx221/bra_tool) - Unpacker for Spirit Hunter: NG's `.bra` resource archives.

#### Rayark

- [RayarkMUGKit](https://github.com/jack980517/RayarkMUGKit) - Python scripts for Rayark MUG chart/data files for Cytus and Deemo: chart conversion (c2d/d2c), speed changers and cue text tools.

#### Rebel Act

- [3D tools for Severance v2.5](https://www.moddb.com/games/severance-blade-of-darkness/downloads/3d-tools-for-severance-v25) - Tools needed to import / export animations, obsjects and characters into the game. It's recommended to use also the TPTPT Scripts.
- [3D Tools & Scripts v1.2.1](https://www.moddb.com/games/severance-blade-of-darkness/downloads/3d-tools-scripts-v121) - Collection of 3DS Max tools and scripts for Severance: Blade of Darkness. Includes: TPBladeToolsChar for Max 2.5 (v1.2.0 Patch 1.2.1), BladeTools for Max 8 (v1.2.0 Patch 1.2.1), TPBladeCharEditorTools for Max 8 (v1.2.0 Patch 1.2.1), Python 2.4, and Py2exe for Python 2.4 (v1.2.1).
- [Blade of Darkness Mod Tools & Tutorials](https://www.moddb.com/games/severance-blade-of-darkness/downloads/blade-of-darkness-mod-tools-tutorials) - Comprehensive collection of tools, tutorials, demonstration files, textures, and maps for Severance: Blade of Darkness. Includes most resources needed to get started with making maps and characters. Collection organized by bigtruck.
- [Blade Tools English. Severance - SDK](https://www.moddb.com/games/severance-blade-of-darkness/downloads/blade-tools-english-severance-sdk) - SDK and modding tools for Severance: Blade of Darkness (English version).
- [Blade Tools Spanish. Blade SDK](https://www.moddb.com/games/severance-blade-of-darkness/downloads/blade-tools-spanish-blade-sdk) - Herramientas de edición del juego Blade: The Edge of Darkness.
- [BldMystery](https://github.com/smartblade/BldMystery) - Matching decompilation project for Severance: Blade of Darkness (classic v1.01, 2001), reconstructing C++ source from x86 assembly with several DLLs (Bladex.dll, Netblade.dll, netgame.dll, Raster.dll) fully recovered.

#### Double Damage Games (Rebel Galaxy Outlaw)

- [bpy_rebel_galaxy_outlaw](https://github.com/coreynguyen/bpy_rebel_galaxy_outlaw) - Blender addon for importing `.mdl` models from Rebel Galaxy Outlaw.

#### Rebellion Developments

- [AvP Editing Tools](https://www.moddb.com/games/aliens-vs-predator/downloads/avp-editing-tools) - Collection of modding tools for Aliens versus Predator including old modding programs and Rebellion's official Gold tools. Includes: AVPTweak, AVP Launcher, Fastfile Backup, Fastfile Explorer, Leadworks, Level Tweaker, nelev, Patch Editor, Patch Installer, PREtweak, Profile Tweaker, Ripley2, ScreamED, Texture Infector, and more.
- [AVP Gold Tools and Source Code (Aliens versus Predator - Classic)](https://www.moddb.com/games/aliens-vs-predator/downloads/avp-gold-tools-and-source-code) - Official editing tools by Rebellion for Aliens versus Predator Gold Edition, including game source code and complete instructions/guidelines. Essential for editing and creating new content....

##### Judge Dredd: Dredd vs Death

- [JAMC](https://github.com/Source2Spy/JAMC) - JusticeAsura model convertor script for processing and converting binary model files from Judge Dredd vs. Death.

##### Aliens vs. Predator 2

- [AVP2 official tools](https://www.moddb.com/games/aliens-vs-predator-2/downloads/avp2-official-tools) - AVP2's official tools created by Monolith. Mirrored here for archival purposes.

##### Aliens vs. Predator (2010)

- [Asura Engine Extractor (Aliens vs. Predator 2010)](https://www.moddb.com/games/avp2010/downloads/asura-engine-extractor) - A very experimental tool to unpack textures and repack it with live preview. The tool is open Source so anyone has the freedom to modify it. Enjoy!. Build with help of Codex
- [AVP2010MapViewer](https://github.com/Trololp/AVP2010MapViewer) - 3D map viewer for Aliens vs. Predator (2010); renders level geometry, props, and entities from unpacked `.pc` archives (requires QuickBMS + asura.bms script). Supports entity inspection and map mesh export.
- [AVP2010ModelViewer](https://github.com/Trololp/AVP2010ModelViewer) - 3D model and animation viewer for Aliens vs. Predator (2010); fork of AVP2010MapViewer focused on character/object models with skeleton display and GLTF export.
- [NakedAVP](https://github.com/atsb/NakedAVP) - Independent modern port of Aliens versus Predator Classic (2000), reading the original game's data files.

##### Zombie Army 4

- [zombie_army_4_findings](https://github.com/REDxEYE/zombie_army_4_findings) - Reverse engineering findings and Python scripts for Zombie Army 4's archive, model, and texture formats.
  - Scripts: unpack.py (archive extraction), load_model.py / load_inst_model.py (models), load_hmpt.py, load_OCMH.py (level/prop data), fix_textures.py.

#### Recettear: An Item Shop's Tale

- [recettear-repacker](https://github.com/UnrealPowerz/recettear-repacker) - Python scripts to unpack Recettear's `dataxxx.bin` (via `lnkdatas.bin`) and `bmpdata.bin` archives and repack `bmpdata.bin`.
- [OpenRecet](https://github.com/Francesco149/openrecet) - Work-in-progress C reimplementation of the Recettear engine that loads the original game data; `docs/formats` documents `data.bin`, `bmpdata`, SE pack, X model, text data and `recet.ini` formats.

#### Red Storm Entertainment

- [RSE-file-formats](https://github.com/AlexKimov/RSE-file-formats) - File-format templates, specifications, and tools for Red Storm Entertainment's classic games (Rainbow Six, Rogue Spear, and related), covering their texture, model, and map/mission formats.
- [RainbowSixFileConverters](https://github.com/RainbowRedux/RainbowSixFileConverters) - Converts data files from the classic Rainbow Six and Rogue Spear to open formats.
- [RSEFileFormatTemplates](https://github.com/RainbowRedux/RSEFileFormatTemplates) - 010 Editor templates for Red Storm Entertainment's RSE-engine file formats (Rainbow Six, Rogue Spear, Ghost Recon), the actively-maintained continuation of AlexKimov's original RSE-file-formats repository under the RainbowRedux reorganization.
- [RainbowRedux](https://github.com/RainbowRedux/RainbowRedux) - Unreal Engine 4 remake of the original Rainbow Six engine, requiring a legitimate copy of the game and using RainbowSixFileConverters (above) to bring the original data files into UE4.

#### Redmoon Online

- [Novluno](https://github.com/cjschneider2/novluno) - Rust file parsers for Redmoon Online's data formats (LST lists, RLE sprites, RMD data, RMM maps, RMI info files), part of an effort to build a modern client that runs against the original game files.
- [rm-lib](https://github.com/briansteffens/rm-lib) - .NET library for editing Redmoon Online client/server data and config files, aiming to cover all non-executable file formats. Includes sprite color decoding and map file header work contributed by cjschneider2 (author of Novluno, above).

#### Reflections Interactive

##### Driver

- [driver-tools](https://github.com/Fireboyd78/driver-tools) - Modding tools for DRIV3R, Driver: Parallel Lines, and Driver: San Francisco.
- [Zartex2](https://github.com/BuilderDemo7/Zartex2) - Modified version of the Zartex mission editor, allowing more precise Lua-based editing of Driv3r and Driver: Parallel Lines missions.
- [REDRIVER2](https://github.com/OpenDriver2/REDRIVER2) - Driver 2 Playstation game reverse engineering effort.
- [OpenDriver2Tools](https://github.com/OpenDriver2/OpenDriver2Tools) - Driver 1 and Driver 2 (PS1) tools, sibling project to REDRIVER2 above.
- [OpenDriverEngine](https://github.com/OpenDriver2/OpenDriverEngine) - Research project aiming to run Driver 1 and Driver 2 (PS1) on the same reverse-engineered codebase.
- [Driver model tools](https://www.moddb.com/games/driver-you-are-the-wheelman/downloads/driver-model-tools) - Package contains the model extractor/replacement tool, import and export plugins for Milkshape 3D
- [driver-sfx-extractor](https://github.com/TecFox/driver-sfx-extractor) - Tool for extracting SFX and audio from Driver 1 and Driver 2 (PSX) BLK audio files.
  - Companion: [driver-music-extractor](https://github.com/TecFox/driver-music-extractor), which extracts and converts the music modules from the headerless MUSIC.BIN archive of Driver 1 and Driver 2 (PSX).
- [Explor3r](https://github.com/x1nixmzeng/Explor3r) - Experimental resource explorer for Driv3r, researched from the official demo only.

##### Moonstone

- [OpenMoonstone](https://github.com/joetsoi/OpenMoonstone) - Open-source reimplementation of Moonstone: A Hard Day's Knight (Amiga/DOS), reading the original game's data files.
- [moonstone](https://github.com/remileonard/moonstone) - Independent C port of Moonstone: A Hard Day's Knight (Amiga), documenting the original 68000 binary's RNC ProPack and LZSS decompression, and its .cel (sprite), .stile (bitplane RLE tile), and .PIV (proprietary background) file formats.

#### Relic Entertainment
- [CorsixsModStudio](https://github.com/jbelford/CorsixsModStudio) - Corsix's Mod Studio rebuilt as a 64-bit C++20 modding IDE for Dawn of War (and expansions) and Company of Heroes, with a SCAR/Lua editor and compatibility with Relic's file formats.

##### Dawn of War

- [blender_dow](https://github.com/amorgun/blender_dow) - Blender add-on for importing and exporting Dawn of War `.whm` models (meshes, textures, bones, markers, animations), `.sgm` Object Editor models and `.rsh` textures.
- [dow_utils](https://github.com/amorgun/dow_utils) - Scripts and tools for Dawn of War: Definitive Edition: object config converter between `.whe`, `.ebp` and `.json`, `.screen` UI previewer, RTX image container packer/unpacker, and an overview of the game's file extensions.
- [DoWII-Difficulty-Changer](https://github.com/brodrigz/DoWII-Difficulty-Changer) - Script that changes the difficulty stored in Dawn of War II save files (campaign name followed by a 4-byte difficulty and CRC-32) and recalculates the checksum; works with Anniversary Edition but not Retribution.

##### Homeworld

- [Homeworld](https://github.com/GardensOfKadesh/Homeworld) - Actively maintained source port of the original Homeworld (Relic Entertainment, 1999), built from the officially released source code and reading the original game's data files.
- [bigDecrypter](https://github.com/mon/bigDecrypter) - Decrypts Homeworld Remastered's `.big` archive files into a usable format.
- [smbod](https://github.com/smaugmented/smbod) - Converter for Warhammer 40,000: Space Marine's BOD model/animation files to/from XML, with decompression and compression support.

##### Space Marine

- [smupc](https://github.com/smaugmented/smupc) - Decompressor/compressor for Warhammer 40,000: Space Marine's UPC (`.pc`) locale text files, converting them to an editable `.locale` format and back.
- [xml2baf](https://github.com/smaugmented/xml2baf) - Converter between Warhammer 40,000: Space Marine's BAF animation format and XML, companion to smbod/smupc.
- [smhasher](https://github.com/smaugmented/smhasher) - .NET implementation of Warhammer 40,000: Space Marine's 64-bit string hashing algorithm (lower-cased input), used when building BOD files and for type names in OPPC; companion to smbod/smupc/xml2baf.

#### Whirlpool (Relirium - Iseki to Deai to Bouken to)

- [ydg-Converter](https://github.com/Chenx221/ydg-Converter) - Converter for Whirlpool's `.ydg` image format, used in Relirium - Iseki to Deai to Bouken to.

#### Remedy Entertainment

##### Max Payne

- [Game Levels Importing plugin for Maya (Max Payne)](https://www.moddb.com/games/max-payne/downloads/game-levels-importing-plugin-for-maya)
- [MAX-FX Tools (Max Payne)](https://www.moddb.com/games/max-payne/downloads/max-fx-tools) - Official modding package for Max Payne 1. Tools are not included with the Steam version, so they are provided here.
- [Max Payne 1-2 Packer](https://www.moddb.com/games/max-payne-2/downloads/max-payne-1-2-packer) - For guys who don't wanna write bat-file for RasMaker
- [MaxPayne Toolset](https://www.moddb.com/games/max-payne/downloads/maxpayne-toolset) - Max Payne Toolset to pack/extract Mod/RAS Files for Max Payne 1/2. And extracting Textures from LDB Files.
- [Mod Tools (Max Payne 2)](https://www.moddb.com/games/max-payne-2/downloads/mod-tools) - Official toolset for creating mods, levels, and custom content for Max Payne 2.
- [msftool](https://github.com/fgsfdsfgs/msftool) - Command-line tool to pack and unpack Max Payne Mobile's MSF sound archive files.
- [max_vita](https://github.com/fgsfdsfgs/max_vita) - PS Vita port/loader for Max Payne Mobile, patching and running the original Android game binary and asset files (including its MSF sound archives) natively on the Vita. See also [max_nx](https://github.com/fgsfdsfgs/max_nx), the same author's Nintendo Switch port.
- [Max-Payne-KFS-SKD-importer-exporter-for-blender](https://github.com/komandantemerk/Max-Payne-KFS-SKD-importer-exporter-for-blender) - Blender model importer for Remedy's `.kfs`/`.skd`/`.kf2` formats used by the Max Payne games.

##### Alan Wake 2

- [AW2_material.bt](https://github.com/SilverEzredes/AW2_material.bt) - 010 Editor template for Alan Wake 2 materials.
- [fmt_AW2_TEX-Noesis-Plugin](https://github.com/SilverEzredes/fmt_AW2_TEX-Noesis-Plugin) - Noesis plugin for Alan Wake 2 textures.
- [Alan-Wake-2-RMDTOC-Tool](https://github.com/amrshaheen61/Alan-Wake-2-RMDTOC-Tool) - Tool for working with Alan Wake 2 `.rmdtoc` files.
- [AW2-Modding-Documentation](https://github.com/Havens-Night/AW2-Modding-Documentation) - Modding and research documentation for Alan Wake 2 covering file extraction, textures, materials, models, and scripts.

#### RESET

- [RESET-dat-extractor](https://github.com/frostbone25/RESET-dat-extractor) - Command-line tool for extracting and repacking .dat archives from the unreleased indie game RESET's Greenlight demo build.

#### GAMEDUCHY (Resonance Solstice)

- [ResonanceTools](https://github.com/formagGinoo/ResonanceTools) - Parses and extracts the custom archive formats used by Resonance Solstice, GAMEDUCHY's real-time trading RPG published by Ujoy Games.

#### Return to Shironagasu Island

- [ReturnToShironagasuIsland_Tools](https://github.com/IndacoSub/ReturnToShironagasuIsland_Tools) - Python tools for the KiriKiri-based Return to Shironagasu Island: batch extraction and rebuild of `locale_en.xp3` and a GUI editor for translating its `.tjs` files.

#### Amnesty Design (Reunion)

- [reunion-save-editor](https://github.com/francis-chiew/reunion-save-editor) - Save game editor for Reunion (1994, DOS), documenting the byte-offset layout of the 41,670-byte `SPIDYSAV.N` save file format (credits, minerals, invention research status, unit stockpiles).

#### Revenant

- [Revenant Asset Studio](https://github.com/chrisdev1187/Revenant-Asset-Studio) - Asset browser, viewer and exporter for Revenant (1999): `.i2d` sprites, stitched automaps, character sheets, equipment, spells, WAV/MP3/OGG audio and SMK cinematics.
- [Revenant (IgorZyktin)](https://github.com/IgorZyktin/Revenant) - Python scripts that stitch the automap `.bmp` tiles from unpacked `.rvm` modules into full maps and convert `.i2d` images to PNG (single frame) or GIF (animated).
- [RevenantRE](https://github.com/depy/RevenantRE) - Go program that reverse-engineers Revenant's (1998) 2D graphics file formats and displays the game's `.dat` files, using your own copy of the game.

#### BLUEPOCH (Reverse: 1999)

- [Reverse1999-Anarchist](https://github.com/kiraio-moe/Reverse1999-Anarchist) - Encoder/decoder for Reverse: 1999 game assets, handling the game's bundle, BNK/WEM audio, and WinRX-encrypted files.
- [1999decrypt](https://github.com/66hh/1999decrypt) - Decrypts Reverse: 1999 resource files.

#### Enhance Games (Rez)

- [Rezun](https://github.com/XAYRGA/Rezun) - Unpacks .dat and .bnk files in Rez Infinite.

#### CCR (RF Online)

- [RF Online Addon](https://github.com/Cardboard-box-a/cbb-rf-online-addon) - Blender 4.3 importer/exporter for RF Online `.msh`, `.bn`, `.ani`, and `.bsp` formats.
- [RFMapToolSharp](https://github.com/xuevertalex-web/RFMapToolMain) - C# (.NET 8) tool for extracting RF Online map geometry and exporting it to glTF Binary (.glb) format.

#### Rhythm Heaven

- [rhf (decomp)](https://github.com/conhlee/rhf) - Work-in-progress decompilation of Rhythm Heaven Fever (Wii, USA), built with decomp-toolkit and objdiff against `main.dol`, with optional BRSAR sound archive and `cellanim` data.
- [textool](https://github.com/conhlee/textool) - Encodes and decodes the ZSTD-compressed `.tex` Tegra X1 texture files (BPTC/BC7; RGBA8 and RGBA4 pending) of Rhythm Heaven Groove (Switch).
- [cwvtool](https://github.com/conhlee/cwvtool) - Encodes and decodes the `.cwv` sound files (custom ADPCM or PCM16 with loop, volume, pitch and pan data) of Rhythm Heaven Groove.

#### Riot Games

##### League of Legends
- [RitoShark-Crates](https://github.com/RitoShark/RitoShark-Crates) - Rust workspace for reading and writing League of Legends formats with byte-exact round-trips: property `.bin`, WAD archives, `.tex`/`.dds` textures, `.skn`/`.scb` meshes, skeletons, `.anm` animations, `.mapgeo`, string tables, release manifests and `.wpk`/`.bnk` audio.

###### Format Libraries, Hashing & Documentation

- [LeagueToolkit](https://github.com/LeagueToolkit/LeagueToolkit) - Foundational C# library for parsing and editing League of Legends assets (WAD archives, SKN/SKL meshes, ANM animations, MAPGEO maps, property .bin files, textures). Many community tools build on it.
- [CDTB](https://github.com/CommunityDragon/CDTB) - CommunityDragon Toolbox: Python library to extract files from the client, parse manifests (rman), and resolve WAD hashes. See also [cdragon-rs](https://github.com/CommunityDragon/cdragon-rs) with the Rust reimplementation.
- [ritobin](https://github.com/moonshadow565/ritobin) - Converter for Riot property `.bin` files between binary and human-readable text. See also [ritobin-lsp](https://github.com/alanpq/ritobin-lsp) providing a language server for editing them.
- [yordle](https://github.com/neptuwunium/yordle) - League of Legends research project for file formats.
- [poropack](https://github.com/alanpq/poropack) - Monorepo of League of Legends-specific compression/encoding schemes, including brex (encodes/decodes the repetitive file-name strings used in LoL archives).
- [CommunityDragon/Docs](https://github.com/CommunityDragon/Docs) - Documentation of League of Legends client file formats (bin files, WAD hash schemes) and CommunityDragon's data services, complementing CDTB/LeagueToolkit with written format specs.
- [CommunityDragon/Data](https://github.com/CommunityDragon/Data) - Hash tables (WAD paths, bin entries/fields) for reversing hashed strings inside League of Legends game/client archives.
- [lol-meta-wiki](https://github.com/LeagueToolkit/lol-meta-wiki) - Wiki documenting League of Legends Meta (.bin) classes and properties.
- [awesome-league](https://github.com/LeagueToolkit/awesome-league) - Curated list of League of Legends modding and reverse-engineering tools and libraries.
- [trueshot-spec](https://github.com/dacevedo12/trueshot-spec) - Wire protocol specification documenting how a server must communicate with a League of Legends client to connect, load a match, and play, versioned per client build.
- [ROFL-X](https://github.com/Toastaspiring/ROFL-X) - Rust parser for League of Legends `.rofl` replay files with a written packet catalog, extending Mowokuma/ROFL so patch-to-patch format regressions are detectable.
- [rman](https://github.com/moonshadow565/rman) - CLI tools for League of Legends manifest (RMAN) and bundle files: check bundles for errors and extract chunks.
- [lmdb-hashes](https://github.com/RitoShark/lmdb-hashes) - Automated builder packing CommunityDragon's WAD path (xxhash64) and BIN name (FNV1a) hash tables into LMDB databases for League of Legends file path lookups, published as zstd-compressed releases.

###### WAD Archive & Property File Tools

- [Obsidian](https://github.com/Crauzer/Obsidian) - League of Legends WAD archive explorer and editor for viewing and extracting game-specific archive formats.
- [ManifestDownloader](https://github.com/Morilli/ManifestDownloader) - Commandline tool to download Riot manifest files from the CDN, parse them, and download their content.
- [LtMAO](https://github.com/tarngaina/LtMAO) - Modding toolpack handling BNK, DDS, FBX, WAD, and .bin files.
- [Scavenger](https://github.com/Crauzer/Scavenger) - Property `.bin` file editor for League of Legends.
- [ReysTroybinEditor](https://github.com/TheKillerey/ReysTroybinEditor) - WPF editor for League of Legends `.troybin` particle files, editing each particle's enabled state, duration, position, scale, and RGBA color with automatic backups on save.
- [wadtools](https://github.com/LeagueToolkit/wadtools) - High-performance CLI tooling for reading and extracting League of Legends WAD archives.
- [LeagueDownloader](https://github.com/LeagueToolkit/LeagueDownloader) - Downloads any historical League of Legends client version, useful for obtaining game files to reverse engineer.
- [AssetsManager](https://github.com/Neinndall/AssetsManager) - Desktop tool for analyzing, managing, and tracking changes to League of Legends game assets across PBE updates, with archive exploration and 3D model visualization.
- [RiotManifestCore](https://github.com/Neinndall/RiotManifestCore) - CLI engine for parsing Riot's `.rman` manifest format and performing differential asset downloads (Blake3-hashed chunk diffing) for League of Legends and Valorant.
- [cd-dd](https://github.com/Hi-Ray/cd-dd) - CLI tool to recursively download directories of League of Legends assets from CommunityDragon's CDN mirror.
- [RAFTools](https://github.com/vs49688/RAFTools) - Java viewer/extraction toolkit (GUI and CLI) for League of Legends `.raf` archives, with DDS texture viewing/export and preliminary Wwise soundbank extraction [archived]; superseded for current clients by the WAD tools above, see [Obsidian](https://github.com/Crauzer/Obsidian).
- [DawnResourceExtractionTool](https://github.com/liveldy/DawnResourceExtractionTool) (taken down) - .NET GUI and CLI that scans, previews and exports League of Legends WAD resources (models, textures to PNG, audio to MP3), built on LeagueToolkit.

###### Model, Texture, Map & Animation Tools

- [lol2gltf](https://github.com/Crauzer/lol2gltf) - Convert between League of Legends mesh formats (SKN/SKL/ANM) and the glTF runtime format.
- [LeagueConvert](https://github.com/jochem-waque/LeagueConvert) - Convert champion models to glTF with textures and animations [archived].
- [lol_maya](https://github.com/tarngaina/lol_maya) - Maya plugin (updated RiotFileTranslator) for importing/exporting SKN/SKL/ANM assets [archived].
- [lol-blender](https://github.com/alanpq/lol-blender) - Blender plugin for League of Legends asset import/export. Modern successor to the original [lolblender](https://github.com/lispascal/lolblender).
- [LoL-NGRID-converter](https://github.com/FrankTheBoxMonster/LoL-NGRID-converter) - Converter for the NGRID navigation-grid (AIMesh) format.
- [MindCorpViewer](https://github.com/fernpi/MindCorpViewer) - Model viewer for League of Legends SKN/SKL/DDS files [archived].
- [MindCorpViewer-Rust](https://github.com/fernpi/MindCorpViewer-Rust) - Modern Rust rewrite of League of Legends model viewer with improved performance.
- [ReyEngine](https://github.com/TheKillerey/ReyEngine) - Modern map & asset editor for League of Legends mods.
- [MapgeoAddon](https://github.com/TheKillerey/MapgeoAddon) - Blender 5.0+ add-on for importing, editing, and exporting League of Legends `.mapgeo` maps, with `.materials.bin` import, map particle and map object placement import, and a bundled suite for Troybin, WAD, SCO/SCB, SKN/SKL, and property/config BIN files.
- [Avatar](https://github.com/TheKillerey/Avatar) - Alpha-stage League of Legends map editor based on LeagueToolbox that loads OBJ files, detects the layer system by filename prefix, and saves `.mapgeo`; also includes an NVR map-conversion window.
- [KSMapCreator](https://github.com/TheKillerey/KSMapCreator) - Console tool converting OBJ models (with MTL materials) into League of Legends `.mapgeo` files, built on Fantome.Libraries.League.
- [NVR-Converter](https://github.com/TheKillerey/NVR-Converter) - Converts the old League of Legends NVR (SimpleEnvironment) `room.nvr` map format into model files, built on Fantome.Libraries.League.
- [LoL-MAPGEO-Converter](https://github.com/FrankTheBoxMonster/LoL-MAPGEO-Converter) - Converts League of Legends `.MAPGEO` map-geometry files to OBJ/MTL.
- [LeagueFileTranslator](https://github.com/LeagueToolkit/LeagueFileTranslator) - Maya 2019 plugin for importing/exporting League of Legends models and animations.
- [ltk-tex-utils](https://github.com/LeagueToolkit/ltk-tex-utils) - CLI utilities for working with League of Legends TEX textures, built on LeagueToolkit. See also [Uvee](https://github.com/LeagueToolkit/Uvee), which exports model UVs to PNG files.
- [Ripple](https://github.com/LeagueToolkit/Ripple) - Map editor for League of Legends.
- [TexSharp](https://github.com/Neinndall/TexSharp) - .NET library for decoding Riot Games `.tex` and DDS textures (BC1-BC7, BGRA8) directly to PNG, with mipmap support and encrypted-TEX detection.
- [Ritoddstex](https://github.com/Morilli/Ritoddstex) - Converter between DDS and League of Legends `.tex` texture files.
- [Aventurine](https://github.com/RitoShark/Aventurine-League-Tools) - Blender 4.0+ add-on for importing, editing and exporting League of Legends SKN models, SKL skeletons and animations with their textures.
- [RitoShark-Maya](https://github.com/RitoShark/RitoShark-Maya) - Maya plugin importing and exporting League of Legends `.skn`, `.skl`, `.anm`, `.scb`, `.sco` and `.mapgeo` files, built on the RitoShark-Crates Rust library.
- [RitoTex-Photoshop](https://github.com/RitoShark/RitoTex-Photoshop) - Photoshop file-format plug-in (`.8bi`) that opens and saves League of Legends `.tex` and DDS textures directly, with BC1/BC3/BC5/BC7 encoding, mipmap generation and normal-map tools.
- [Gimp-Tex-Plugin](https://github.com/RitoShark/Gimp-Tex-Plugin) - GIMP 2.x/3.x plugin for loading and exporting League of Legends `.tex` textures.
- [Paint.NET-Tex-Plugin](https://github.com/RitoShark/Paint.NET-Tex-Plugin) - Paint.NET file type plugin for loading and saving League of Legends `.tex` textures (DXT1, DXT5, BC5, BC7, BGRA8) with mipmap generation and dithering.

###### Mod Managers & Skin Modding Tools

- [cslol-manager](https://github.com/LeagueToolkit/cslol-manager) - The de-facto mod manager for installing WAD-based skin/asset mods (Fantome/.fantome format), succeeding the original [Fantome](https://github.com/LeagueToolkit/Fantome) installer that defined the format [archived].
- [ltk-manager](https://github.com/LeagueToolkit/ltk-manager) - Next-generation League of Legends mod manager (TypeScript), successor to cslol-manager.
- [hexbelt](https://github.com/alanpq/hexbelt) - Set of tools for League of Legends custom skin creation.
- [league-mod](https://github.com/LeagueToolkit/league-mod) - Toolkit for creating, managing, and distributing League of Legends mods.
- [SentinelAIO](https://github.com/TheKillerey/SentinelAIO) - WPF map-modding tool for League of Legends that creates map mod templates, recolors maps with 3D LUTs, swaps maps and minion/champion skin `.bin` files, fixes DDS compression, and downloads patch files.
  - Includes a UI version of [ReysRitoFixer](https://github.com/TheKillerey/ReysRitoFixer), which extracts `.wad.client` files, converts `.bin` to text, replaces `TextureName` with `TexturePath` to fix white-texture issues in custom skins, then recompiles and repacks the WAD.
- [Flint](https://github.com/RitoShark/Flint) - Tauri/Rust modding IDE for League of Legends: extracts a skin from the game's WADs into a repathed project, browses Riot manifests, previews and edits SKN/SKL/SCB/SCO models, DDS/TEX textures, BNK/WPK/WEM audio, `.bin`/ritobin, troybin, luabin, RST, inibin and cfgbin files, and exports `.fantome`/`.modpkg` mods.
- [Quartz](https://github.com/RitoShark/Quartz) - Tauri/Rust League of Legends VFX modding suite: recolors, randomizes and ports particle emitters between champion `.bin` files, explores WAD archives with 3D model and texture preview, extracts skins, edits BNK/WPK/WEM sound banks and repaths finished mods.
- [Hematite](https://github.com/RitoShark/Hematite) - Rust CLI that repairs outdated League of Legends mods (`.fantome`, `.modpkg`, `.zip`, `.wad.client`, loose `.bin`): fixes changed BIN fields, DDS/TEX textures and old meshes, recovers missing assets from the game install and repaths assets, with a JSON report per repair.
- [troybin2bin](https://github.com/RitoShark/troybin2bin) - Python converter from legacy League of Legends `.troybin` VFX files (versions 1 and 2) to modern property `.bin` in ritobin text form, mapping 900+ properties through an SDBM hash dictionary.
- [Sco-to-Scb-converter](https://github.com/RitoShark/Sco-to-Scb-converter) - Drag-and-drop Python tool converting old `.sco` meshes to `.scb` inside `.fantome` mods, `.wad.client` files and folders, updating `.bin` references and WAD chunk hashes.
- [MipMap-Stripper](https://github.com/RitoShark/MipMap-Stripper) - Drag-and-drop Python tool stripping mipmap chains from `.dds` and `.tex` textures in loose files, `.wad.client` archives and `.fantome`/`.zip` mod packs, working around the 2026 regression where mipmapped textures stop rendering.

##### Valorant

- [Uiana-MapImporter](https://github.com/djhaled/Uiana-MapImporter) - Unreal Engine plugin that imports Valorant maps (meshes, materials, lighting) directly from the game's archives.
- [vrfkit](https://github.com/yakisoba0728/vrfkit) - Rust toolkit that parses VALORANT replay files (`.vrf`, Unreal Engine network replay format) with Oodle decompression, streams records through a Rust API and exports them to Parquet.
- [ValorantReplayParser](https://github.com/michel-giehl/ValorantReplayParser) - C#/.NET parser for VALORANT replay files (`.vrf`) that emits decoded events and replay metadata (VALORANT-specific, not a general Unreal Engine replay parser).
- [vrfparse](https://github.com/Ka1serM/vrfparse) - C++23 library that reads VALORANT `.vrf` replays into match, roster and round timeline data.
- [ValorantPorting](https://github.com/Ka1serM/ValorantPorting) - Tool that reads Valorant assets from the game's archives and ports them to Blender and Unreal Engine, updated for the UE5 version of the game.

##### Legends of Runeterra

- [lor-vo-extractor](https://github.com/AMNatty/lor-vo-extractor) - GUI utility to extract voiceover audio files from Legends of Runeterra, reading the game's Unity assets via AssetStudio.

#### Rise of Nations

- [OpenRiseOfNations](https://github.com/ben-wright-1/OpenRiseOfNations) - Native macOS engine reimplementation of Rise of Nations: Extended Edition that loads art, maps, rules and scripts from an owned copy, with portable readers for the chunk files, `.bh3` models, `.bha` animations, `.tga`, XML data, scenarios and fonts, plus format specs and reference tools in `re/`.

#### Ritual Entertainment

- [realice](https://github.com/FWGS/realice) - Reverse-engineered reimplementation of Ritual Entertainment's FAKK2 engine, reading original BSP map data from Heavy Metal: F.A.K.K.² (version 12) and American McGee's Alice (version 42).

#### Rival Interactive
##### Real War

- [real-war-decomp](https://github.com/Francessco121/real-war-decomp) - Work-in-progress decompilation of Real War (2001).


- [real-war-asset-viewer](https://github.com/Francessco121/real-war-asset-viewer) - Work-in-progress viewer for Real War (2001, PC) asset files, rendering supported formats directly without conversion; currently handles .bse/.s16 models and sprites, .tgc images, and .vag audio.

#### Activ Pub (Rival Realms)

- [Open Rival](https://github.com/Danjb1/open-rival) - Remake of Rival Realms (1998), a little-known RTS game by Activ Pub; all assets are extracted from an installed copy of the original game.

#### Aether Studios (Rivals of Aether)

- [rivals-modding-tool](https://github.com/jam1garner/rivals-modding-tool) - Modding tool for Rivals of Aether (GameMaker-based fighting game).

#### Riverworld

- [rivermod](https://github.com/nullbuilds/rivermod) - Modding tools for the 1998 strategy game Riverworld: save game manager, map, model and sprite/font viewers, and documentation of the game's file structures.

#### Road Rash 64

- [rr64project](https://github.com/shygoo/rr64project) - Hacking notes and tools for Road Rash 64 (N64), including a web-based map/model viewer and a 2D path-data viewer for the game's track and path formats.

#### RoadCraft

- [Game-Save-Editor-Roadcraft](https://github.com/KatahdinOutpost/Game-Save-Editor-Roadcraft) - Standalone browser HTML save editor for RoadCraft `CompleteSave` files that decodes and re-encodes the save to edit cash, XP, company name, difficulty and per-map resources.

#### Roblox

- [RBXGSdecomp (decomp)](https://github.com/RBLXDecomp/RBXGSdecomp) - Decompilation of RBXGS (Roblox Grid Service) version 0.3.634.0, the legacy Roblox game/asset delivery service.
- [Roblox RBXL Extractor](https://github.com/pinkythegawd/Roblox-rbxl-extractor) - Extracts and recovers Lua scripts, assets, and resources from Roblox `.rbxl` place files, using heuristics for script recovery.
- [Roblox-File-Format](https://github.com/MaximumADHD/Roblox-File-Format) - C# library for creating and manipulating files in Roblox's serialized DOM format (RBXL/RBXM, binary and XML).
- [rbx-dom](https://github.com/rojo-rbx/rbx-dom) - Roblox DOM and (de)serialization implementation in Rust, covering the binary and XML RBXL/RBXM formats plus the reflection database describing Instance properties.
- [Roblox-Client-Tracker](https://github.com/MaximumADHD/Roblox-Client-Tracker) - Automated repository tracking each Roblox client release, publishing API dumps, reflection metadata, and version hashes used to keep Roblox format-parsing tools in sync with client changes.
- [Source2Roblox](https://github.com/MaximumADHD/Source2Roblox) - Toolset that automatically ports Source engine levels (VMF/BSP/MDL) into Roblox assets and models.
- [Rbx2Source](https://github.com/MaximumADHD/Rbx2Source) - Utility that assembles Roblox assets into geometry data compiled into the Source engine's MDL format, the inverse of Source2Roblox.
- [rbx_mesh](https://github.com/krakow10/rbx_mesh) - Rust library of deserializers for Roblox's `.mesh` geometry format (versions 1-5), plus the separate MeshData (Union Graphics CSG) and PhysicsData (Union Physics convex hull) binary formats stored on UnionOperation instances. Decodes into structures reflecting each version's on-disk layout rather than a unified representation.

#### RobTop Games

##### Geometry Dash

###### Decompilation & Reverse Engineering

- [GD-Decompiled](https://github.com/JaanDev/GD-Decompiled) - Attempt to recover the source code of Geometry Dash 2.11 through reverse engineering and decompilation.
- [gdp (GD Physics)](https://github.com/camila314/gdp) - Ongoing decompilation of Geometry Dash's physics engine.
- [GD](https://github.com/aloaf812/GD) - Work-in-progress decompilation of Geometry Dash version 1.710.
- [GD-2.205-Decompiled](https://github.com/CallocGD/GD-2.205-Decompiled) - Fork of Wyliemaster/GD-Decompiled updated to target Geometry Dash 2.2/2.205 specifically.
- [GD-2.206-Decompiled](https://github.com/CallocGD/GD-2.206-Decompiled) - Independent decompilation attempt targeting Geometry Dash 2.206/2.2074.
- [open-source-gd-project](https://github.com/StarryDawn72/open-source-gd-project) - Manually-verified reconstructions of individual Geometry Dash functions for modders, cross-referencing and correcting Geode bindings variable names.
- [OpenGD](https://github.com/Open-GD/OpenGD) - Open-source reimplementation of Geometry Dash aiming for 1:1 gameplay, built on axmol (a cocos2d-x 4.0 fork). Unmaintained; superseded by gdrender and gdclone.
- [gddemo](https://github.com/sogful/gddemo) - Deobfuscated, moddable version of the geometrydash.com browser demo.
- [gd.docs](https://github.com/gd-programming/gd.docs) - Community documentation for Geometry Dash internals.
- [gd-docs](https://github.com/gd-docs/gd-docs) - Actively-updated successor to Wylie's Geometry Dash docs (published at boomlings.dev), documenting the game's server endpoints and data formats.
- [Geometry-Dash-1.0](https://github.com/Wyliemaster/Geometry-Dash-1.0) - Reference-only (non-compilable, approximate) decompilation of Geometry Dash 1.0.
- [gd-web-decomp](https://github.com/undefined06855/gd-web-decomp) - Generator that produces decompiled Geometry Dash source from game binaries using IDA Pro and Geode bindings (via BromaIDA); web interface in the companion gd-web-decomp-web repo.
- [CPP-AST](https://github.com/GD-RE/CPP-AST) - Modified C++ AST tool for repairing broken Ghidra-decompiled code and converting it back to valid C++, used to clean up Geometry Dash decompilation output.
- [Geometry-Dash-Miscellaneous-Decomp-Tools](https://github.com/CallocGD/Geometry-Dash-Miscellaneous-Decomp-Tools) - Collection of miscellaneous tools for decompiling Geometry Dash, focused on version 2.2 and later.
- [GD-Decomp-Deploy](https://github.com/CallocGD/GD-Decomp-Deploy) - Portable tool for bootstrapping a Geometry Dash decompilation environment, using Geode SDK bindings and PyBroma.
- [GD-Reverse-Engineering-Scripts](https://github.com/CallocGD/GD-Reverse-Engineering-Scripts) - Ghidra and Python scripts for assisting decompilation of the Geometry Dash Android binary.
- [GD-1.0-Decompiled](https://github.com/CallocGD/GD-1.0-Decompiled) - Decompilation of the very first released version of Geometry Dash.
- [rtsha1](https://github.com/CallocGD/rtsha1) - Decompilation of Geometry Dash's custom SHA1 implementation, used in the game's save/request checksum logic.
- [GD-Android32-Class-Members-Importer](https://github.com/CallocGD/GD-Android32-Class-Members-Importer) - Script for importing cocos2d-x and Geometry Dash class members, with accurate offsets and vtables, into Ghidra and IDA.
- [silene](https://github.com/qimiko/silene) - Early-stage Android emulator that exclusively runs the original Geometry Dash APK (currently the ARMv7 1.6 release), loading the game's actual binary and resources (with a resource-redirection flag for newer split-APK versions) rather than reimplementing it.

###### Geode Modding Framework, Bindings & SDK

- [PyBroma](https://github.com/JaanDev/PyBroma) - Python embed of Broma, the DSL used by Geode's Geometry Dash bindings, for parsing Broma binding definition files and generating code.
- [geode](https://github.com/geode-sdk/geode) - The primary Geometry Dash modding framework, providing the loader/API most GD RE and modding tools (bindings, Broma, PyBroma) build on top of.
- [bindings](https://github.com/geode-sdk/bindings) - Addresses and function signatures for Geometry Dash, defined in the Broma DSL; the canonical binding data consumed by PyBroma and BromaIDA.
- [BromaIDA](https://github.com/Stazzical/BromaIDA) - Actively-improved fork of SpaghettDev/BromaIDA with refactors, processing Broma files from the Geometry Dash Geode bindings for use inside IDA.
- [cocos2d-x-gd](https://github.com/altalk23/cocos2d-x-gd) - Recreation of RobTop's custom changes to cocos2d-x specifically for Geometry Dash, by the Geode SDK founder.
- [Allium](https://github.com/altalk23/Allium) - Geode mod adding an in-editor drawing tool for Geometry Dash that generates lines, curves, freeform paths, polygons, and custom text (via TTF fonts) as native level objects.
- [cocos-headers](https://github.com/CallocGD/cocos-headers) - Actively-maintained fork of HJfod's archived cocos-headers, updated with RobTop's modified cocos2d-x headers and additional external libraries used by Geometry Dash, for RE/modding tooling.
- [broma-sys](https://github.com/CallocGD/broma-sys) - Rust bindings for parsing Geode SDK's Broma binding-definition language, used across Geometry Dash RE/modding tools.
- [Serpent](https://github.com/YellowCat98/Serpent) - Geode mod for Geometry Dash that runs Python scripts as mods via pybind11.
- [PyCreate](https://github.com/camila314/PyCreate) - Automated Python bindings generator for Geode, the Geometry Dash modding SDK.
- [textureldr](https://github.com/geode-sdk/textureldr) - Geode mod for managing and loading Geometry Dash texture packs.

###### Level Format, Editors & Rendering Tools

- [svg-to-gd](https://github.com/JaanDev/svg-to-gd) - Converts SVG vector images into Geometry Dash's level object/trigger format for use as in-game vector art.
- [gd3ds](https://github.com/AleFunky/gd3ds) - Demake of Geometry Dash for the Nintendo 3DS, supporting custom level importing (via SD card) using GD's level data format.
- [GDWeb](https://github.com/FigmentBoy/GDWeb) - Web-based Geometry Dash level viewer using Emscripten and WebGL.
- [SPWN](https://github.com/Spu7Nix/SPWN-language) - Programming language that compiles to Geometry Dash triggers, generating the game's native level object/trigger format.
- [GD-Editor-Leak](https://github.com/KiFilterFiberContext/GD-Editor-Leak) - Reverse-engineered structures and editor code needed to reimplement the level editor from the 2019 Geometry Dash 2.2 leak.
- [GDLiveEditor](https://github.com/adafcaefc/GDLiveEditor) - Loads a Geometry Dash level string directly into the live in-game editor for real-time preview.
- [GDRenderW](https://github.com/iliasHDZ/GDRenderW) - Rendering engine for Geometry Dash online levels, parsing the game's level object/trigger format to render levels outside the game.
- [Geometry-Dash-Structure-Search](https://github.com/Wyliemaster/Geometry-Dash-Structure-Search) - Searches Geometry Dash level files for a given object structure.
- [GDLevel](https://github.com/camila314/GDLevel) - C++ API for parsing and building Geometry Dash level object/trigger data.
- [gdrender](https://github.com/maxnut/gdrender) - Rendering engine for Geometry Dash levels outside the game, parsing the game's level object/trigger format. Referenced as a successor by OpenGD.
- [GDShare](https://github.com/HJfod/GDShare) - Geode mod for sharing Geometry Dash levels as .gmd files, (de)serializing the game's level data format for export/import.
- [GDShare-CLI](https://github.com/HJfod/GDShare-CLI) - Command-line version of GDShare for exporting/importing Geometry Dash levels as .gmd files.
- [gd_mesh_render_tools](https://github.com/Spu7Nix/gd_mesh_render_tools) - Tools for visualizing Geometry Dash 3D objects/meshes using a parallax-based rendering technique.
- [GDRWeb](https://github.com/iliasHDZ/GDRWeb) - WebGL2 Geometry Dash level rendering engine for the browser, parsing the game's texture-sheet plists and level object/trigger format with support for color, alpha, pulse, move, toggle and stop triggers. Successor to the same author's GDRenderW.
- [Geome3Dash](https://github.com/adafcaefc/Geome3Dash) - Geode mod that renders Geometry Dash's 2D level geometry in 3D, reading and reinterpreting the game's original level format.
- [BetterEdit](https://github.com/HJfod/BetterEdit) - Popular Geometry Dash mod overhauling the in-game level editor, working directly with GMD level data.
- [GMD-API](https://github.com/HJfod/GMD-API) - Geode API mod for reading and writing Geometry Dash's GMD level file format.
- [lvlshare](https://github.com/Spu7Nix/lvlshare) - Standalone Rust utility (no Geode dependency) that exports/imports Geometry Dash levels as portable .lvl files, reading the game's save file directly to list available levels.
- [gdlevelconverter](https://github.com/qimiko/gdlevelconverter) - Converts Geometry Dash levels between the 2.0+ and 1.9 level-string formats. See also [gdlevelconverter-web](https://github.com/qimiko/gdlevelconverter-web), a browser-based wrapper for the same converter.
- [Legacy-Level-Converter](https://github.com/Wayveyx/Legacy-Level-Converter) - Node.js converter that downloads Geometry Dash 2.1 levels and rewrites them to the legacy level format for game versions 1.0 to 1.8, with dry-run and file-export options.
- [GDParse](https://github.com/HectLM/GDParse) - JavaScript library for parsing, decoding and encoding Geometry Dash levels and game save files.

###### Save Data, Encryption & Asset Tools

- [SpritePacker](https://github.com/JaanDev/SpritePacker) - Cross-platform CLI tool for packing and unpacking cocos2d-style .plist sprite sheets, as used by Geometry Dash.
- [GDMusic](https://github.com/altalk23/GDMusic) - Extracts music from Geometry Dash's cache with added metadata.
- [Robdantic](https://github.com/CallocGD/Robdantic) - Pydantic BaseModel library for decoding/encoding Geometry Dash's "Robtop String" format used in save data and level/server responses; planned successor to gdpy's encoding utilities.
- [gd.py](https://github.com/nekitdev/gd.py) - Python API wrapper and data-model library for Geometry Dash, decoding the game's Robtop String format for levels, songs, and user data. Archived; see also CallocGD's [Robdantic](https://github.com/CallocGD/Robdantic) and [gdpy2](https://github.com/CallocGD/gdpy2) as spiritual successors.
- [GeometryDash-Game-Assets-2.206](https://github.com/CallocGD/GeometryDash-Game-Assets-2.206) - Reference sheet documenting Geometry Dash's level object IDs and frame strings, extracted from the game's asset plists, for RE and modding use.
- [PyCCGameManager](https://github.com/camila314/PyCCGameManager) - Editor for Geometry Dash's CCLocalLevels/CCGameManager save files.
- [GDCrypto](https://github.com/camila314/GDCrypto) - Library implementing Geometry Dash's save/level data encoding scheme (zlib compression, Base64, and XOR/SHA1 checksums).
- [GD-Save-Decryptor](https://github.com/Wyliemaster/GD-Save-Decryptor) - Python script that decrypts Geometry Dash save files (e.g. `CCGameManager.dat`) on Windows, Mac, iOS and Android, handling the XOR/Base64/zlib and AES layers.
- [BetterSave](https://github.com/HJfod/BetterSave) - Geode mod that saves Geometry Dash levels individually instead of dumping everything into a single CCLocalLevels save file.

###### Private Servers & Bots

- [GDPY2](https://github.com/CallocGD/gdpy2) - Client/server library for Geometry Dash private servers (GDPS), improving on the original gdpy for handling GD 2.2's Robtop-encoded data formats.
- [GMDprivateServer](https://github.com/Cvolton/GMDprivateServer) - Geometry Dash private server implementation, handling the game's level upload/download and save-data protocol formats.
- [robtop-bot](https://github.com/qimiko/robtop-bot) - Small DLL for demonstrating RobTop's internal Geometry Dash bot/replay functionality via game hooking.

#### Climax Studios (Rocket Knight)

- [RK.ARC.Tool](https://github.com/Ekey/RK.ARC.Tool) - Tool for extracting ARC archives from Rocket Knight (2010).
##### Sudeki

- [Sudeki_Extractor](https://github.com/Helco/Sudeki_Extractor) - Experimental extractor and 010 Editor templates for Sudeki's BAF archive format, resolving filenames via the game's checksum scheme, plus SOL data file parsing.
##### SpongeBob SquarePants: SuperSponge

- [SBSPSS](https://github.com/hellfire3d/SBSPSS) - Recovered source code repository (converted from VSS history) for SpongeBob SquarePants: SuperSponge (PS1, 2001), developed by Climax Studios.

#### Psyonix (Rocket League)

- [boxcars](https://github.com/nickbabcock/boxcars) - Rust library for parsing Rocket League replay files into structured data. See also [rrrocket](https://github.com/nickbabcock/rrrocket), a CLI built on it that converts replays to JSON, and [boxcars-py](https://github.com/SaltieRL/boxcars-py), Python bindings.
- [carball](https://github.com/SaltieRL/carball) - Python library for decompiling Rocket League `.replay` files and analyzing the resulting game data (player stats, positions, boost, and more).
- [WebReplayViewer](https://github.com/SaltieRL/WebReplayViewer) - Browser-based Rocket League replay viewer built in React, rendering matches decoded by carball above.
- [RocketLeagueReplayParser](https://github.com/jjbott/RocketLeagueReplayParser) - C# library and CLI for parsing Rocket League `.replay` files to JSON; the first parser able to fully decode replays, and long the reference implementation other parsers were built against.
- [CPPRP](https://github.com/Bakkes/CPPRP) - C++ Rocket League replay parser.
- [RocketRP](https://github.com/Drogebot/RocketRP) - C# Rocket League replay parser and generator; also converts custom training pack files to/from JSON.
- [rattletrap](https://github.com/tfausak/rattletrap) - Original Haskell Rocket League replay parser/generator (archived, but historically the reference implementation several other parsers followed).
- [octane](https://github.com/tfausak/octane) - Haskell Rocket League replay parser with a command-line interface that outputs JSON (no longer actively developed; superseded by rattletrap).
- [rl_replay_parser](https://github.com/markhildreth/rl_replay_parser) - Python parser for Rocket League replay files (abandoned; pyrope is recommended instead).

#### Rockstar Games

*General Grand Theft Auto series tools not specific to a single Rockstar studio. See also [Angel Studios / Rockstar San Diego](games-0-9-a.md#angel-studios--rockstar-san-diego) above for that studio's own titles.*

- [gta5-nativedb-data](https://github.com/alloc8or/gta5-nativedb-data) - Native function database for Grand Theft Auto V.
- [snapmatic-image-converter](https://github.com/JJKamilPL-Gaming/snapmatic-image-converter) - Python tool for converting GTA V's Snapmatic snapshot files to JPEG format.
- [SnapmaticStudio](https://github.com/RaduMC/SnapmaticStudio) - GUI application to preview, rename, and export GTA V's Snapmatic in-game photo files to standard image formats.
- [Sollumz](https://github.com/Sollumz/Sollumz) - Blender plugin to import CodeWalker converter XML files from GTA V. GTA V modding suite for Blender (RAGE engine formats). [Documentation here](https://docs.sollumz.org). Its import/export layer is published as [szio](https://github.com/Sollumz/szio), a Python library for importing and exporting RAGE assets (drawables, fragments, bounds, cloths, maps, textures, and CodeWalker XML).
- [gta-model-viewer](https://github.com/rpatty-dev/gta-model-viewer) - Rust viewer and FiveM optimiser for GTA V `.ydr`, `.yft`, `.ydd` and `.ytd` resources (RSC7, legacy and FiveM), on Windows, macOS and Linux.
- [pyrpfiv](https://github.com/gmroder/pyrpfiv) - Python library for parsing and manipulating GTA IV's RPF (Resource Package Format) archives. Supports file extraction, modification, and encrypted TOC handling.
- [noclip.website (Grand Theft Auto III)](https://github.com/magcius/noclip.website/tree/main/src/GrandTheftAuto3) - In-browser Grand Theft Auto III viewer.
- [openrw](https://github.com/rwengine/openrw) - Open source recreation of the classic Grand Theft Auto III game executable (Open ReWrite).
- [OpenLiberty](https://github.com/openfw-game/OpenLiberty) - GTA III reimplementation in Godot that converts the original RenderWare map, collision, model and texture files at runtime and streams them in; ships no game files.
- [noclip.website (Grand Theft Auto: Vice City)](https://github.com/magcius/noclip.website/tree/main/src/GrandTheftAuto3) - In-browser Grand Theft Auto: Vice City viewer.
- [noclip.website (Grand Theft Auto: San Andreas)](https://github.com/magcius/noclip.website/tree/main/src/GrandTheftAuto3) - In-browser Grand Theft Auto: San Andreas viewer.
- [RGLExtractor](https://github.com/Disquse/RGLExtractor) - Tool for extracting content from Rockstar Games Launcher RAGE packfiles (currently just Launcher.rpf). Uses RPF7 format with different AES encryption key.
- [CLEO library v2.0.0.5 by Seemann (Grand Theft Auto III)](https://www.moddb.com/games/grand-theft-auto-3/downloads/cleo-library-by-seemann-for-gta-iii) - Welcome to the CLEO library (or simply CLEO) - a hugely popular extensible plugin for the Grand Theft Auto games series by Rockstar Games, allowing the use of thousands of unique mods which change or expand the gameplay. There are different versions of CLEO made for GTA III, GTA Vice City and GTA...
- [CLEO library v2.0.0.5 by Seemann (Grand Theft Auto: Vice City)](https://www.moddb.com/games/grand-theft-auto-vice-city/downloads/cleo-library-v2005-by-seemann-for-gta-vc) - Welcome to the CLEO library (or simply CLEO) - a hugely popular extensible plugin for the Grand Theft Auto games series by Rockstar Games, allowing the use of thousands of unique mods which change or expand the gameplay. There are different versions of CLEO made for GTA III, GTA Vice City and GTA...
- [CLEO library v4.3.22 by Seemann (Grand Theft Auto: San Andreas)](https://www.moddb.com/games/grand-theft-auto-san-andreas/downloads/cleo-library-v4322-by-seemann-for-gta-sa) - Welcome to the CLEO library (or simply CLEO) - a hugely popular extensible plugin for the Grand Theft Auto games series by Rockstar Games, allowing the use of thousands of unique mods which change or expand the gameplay. There are different versions of CLEO made for GTA III, GTA Vice City and GTA...
- [Epic GTA2 Script Decompiler Source Code (Grand Theft Auto 2)](https://www.moddb.com/games/grand-theft-auto-2/downloads/epic-gta2-script-decompiler-source-code) - Source code for the Epic GTA2 Script Decompiler included with Epic's level editor. Created by T.M.
- [GMP/STY file format descriptions (Grand Theft Auto 2)](https://www.moddb.com/games/grand-theft-auto-2/downloads/gmpsty-file-format-descriptions) - Official file format documentation for GMP and STY files in Grand Theft Auto 2. Created by DMA Design.
- [GTA Font compiler (Grand Theft Auto)](https://www.moddb.com/games/grand-theft-auto/downloads/gta-font-compiler) - Tool for viewing, creating, and editing Grand Theft Auto 1 font files. Can also view other hidden game content.
- [GTA V Suspend Resume tool (Grand Theft Auto V)](https://www.moddb.com/games/grand-theft-auto-v/downloads/gta-v-suspend-resume-tool)
- [IMG Tool v1.3 (Grand Theft Auto III)](https://www.moddb.com/games/grand-theft-auto-3/downloads/iii-img-tool-v13)
- [IMG Tool 2.0 (Grand Theft Auto: San Andreas)](https://www.moddb.com/games/grand-theft-auto-san-andreas/downloads/img-tool-20) - Tool for working with GTA3.img archive files from Grand Theft Auto 3, Vice City, and San Andreas. Required for installing modifications such as cars, skins, weapons, and other game assets (v2.0).
- [carnage3d](https://github.com/codenamecpp/carnage3d) - Reimplementation of the original Grand Theft Auto (GTA1) engine, loading the original game data.
- [OpenGTA](https://github.com/madebr/OpenGTA) - C++ viewer and tools for Grand Theft Auto 1 data (`.CMP`, `.GMP`, `.STY`/`.GRY` styles, `.FXT` text, `.FON` fonts) with sprite and format notes in `doc/`.
- [g3GXT](https://github.com/guard3/g3GXT) - GXT (text table) compiler for GTA III and GTA Vice City, also usable for GTA: Liberty City Stories and Vice City Stories.
- [gta-reversed](https://github.com/gta-reversed/gta-reversed) - Community reimplementation/reverse-engineering project for GTA: San Andreas (1.0 US), rewriting and documenting the game's functions.
- [GTAViewer](https://github.com/GitExl/GTAViewer) - Engine/viewer for the top-down (2D) Grand Theft Auto games, reading original level and asset data.
- [BlenDR](https://github.com/spicybung/BlenDR) - Work-in-progress Blender add-on for working with Rockstar Advanced Game Engine (RAGE) file formats and OpenIV openFormats.
- [BLeeds](https://github.com/spicybung/BLeeds) - Work-in-progress Blender add-on for Rockstar Leeds Engine formats (GTA: Liberty City Stories/Vice City Stories, Chinatown Wars, Manhunt 2); imports MDL models, CHK/XTX/TEX textures, COL2 collision, WRLD/WBL/BSP maps, and ANIM animations, with experimental export for models, collision, and maps.
- [Storyland](https://github.com/spicybung/Storyland) - Analyzer, editor, and viewer for GTA Stories (Liberty City Stories/Vice City Stories) file formats, intended to also support Chinatown Wars: MDL/WBL models, CHK/XTX/TEX textures, COL2 collision, WRLD maps, LVZ/DTZ zlib files, IMG archives, and ANIM animations (all but IMG still experimental).
- [stories_py_conv](https://github.com/gta191977649/stories_py_conv) - Python CLI that extracts GTA Vice City Stories (PS2) static map assets and streamed textures into GTA RenderWare-compatible outputs (Leeds Engine).
- [gta3-webgl](https://github.com/samwaters/gta3-webgl) - Browser-based GTA III viewer whose Python extractors convert the original RenderWare `.dff`/`.txd`/`.col` files, IPL placements and mission-script bytecode into glTF, PNG and JSON.
- [IMG Factory 1.6](https://github.com/X-Seti/Img-Factory-1.6) - PyQt6 GTA modding toolkit for IMG archives, DAT browsing and TXD, COL, model, map, terrain and ped workshops.
  - See also [Txd-Workshop](https://github.com/X-Seti/Txd-Workshop), a standalone TXD texture dictionary editor for GTA III, Vice City, San Andreas and other RenderWare games.
- [lcs-save-editor](https://github.com/whampson/lcs-save-editor) - Save editor for Grand Theft Auto: Liberty City Stories covering PS2, PSP, Android and iOS saves: player attributes, garage vehicles, stats, global variables and collectible tracking.
- [unIMG-2](https://github.com/spicybung/unIMG-2) - Reimplementation of unimg for GTA: Liberty City Stories and Vice City Stories; rebuilds WRLD/tex files and recovers exact resource payloads from LVZ files and their companion IMG archives, with automatic or forced LCS/VCS layout detection.
- [MDL_importer](https://github.com/spicybung/MDL_importer) - 3ds Max MaxScript importer for GTA Stories MDL models (originally by Alex/AK73 per the repo description); includes a Blender branch.
- [Allens-MH2-Scripts](https://github.com/spicybung/Allens-MH2-Scripts) - 3ds Max import/export scripts for Manhunt 2 and Manhunt: MDL (PC) and DFF (PSP/PS2/Wii) models, IFP and BIN animations, and COL collision, with a helper that extracts Manhunt TXD/TEX textures.
- [WDR-Analyzer](https://github.com/spicybung/WDR-Analyzer) - Java analyzer for GTA IV WDR (drawable model) files, based on decompiled source of an older tool by Shadow-Link; reads the RAGE resource header and LZX/Deflate-compressed data, then parses geometry, shader, and skeleton data.
- [GTA4Unity](https://github.com/Infinity-Loops/GTA4Unity) - Unity 6 ECS loader that reads GTA IV's original files directly (IMG archives, WDR/WFT models, WTD textures, WPL/IPL placements, IDE definitions) via RageLib and renders the world.
- [mtasa-blue](https://github.com/multitheftauto/mtasa-blue) - Multi Theft Auto: San Andreas, a large-scale multiplayer modification platform for GTA: San Andreas, reading and extending the original game's IMG/DFF/TXD/COL/IPL/IDE formats.
- [GTAModTools](https://github.com/ParadoxEpoch/GTAModTools) - Collection of tools for building mods and extracting game data from GTA Trilogy: Definitive Edition.
- [gta3sc](https://github.com/thelink2012/gta3sc) - Native compiler/decompiler for GTA3script, the language used for the mission scripts of the 3D Universe GTA games, also usable as a framework for working with SCM data.
- [gta-map-converters](https://github.com/bssth/gta-map-converters) - Converts SAMP, MTA, and GTA:SA IPL and CSV map formats between each other.
- [re3](https://github.com/hottabxp/re3) - Reverse-engineered source code for GTA III and GTA Vice City, documenting the original game's engine and file formats.
- [IMGEditor](https://github.com/user-grinch/IMGEditor) - IMG archive editor for GTA III, Vice City, San Andreas, and Bully: Scholarship Edition.
- [saamt-rs](https://github.com/YouKnow-sys/saamt-rs) - Rust command-line toolkit for GTA: San Andreas audio archives on PC and PS2: export and create SFX archives, edit bank slot, lookup table and PAK name configs, and convert VAG and WAV audio. Early-stage; stream management is not yet implemented.
- [gta-radio](https://github.com/Timic3/gta-radio) - Parser and exporter for GTA: San Andreas radio station audio streams (`audio/streams`, Ogg), with station track metadata annotations.
- [SilentPatch](https://github.com/CookiePLMonster/SilentPatch) - Reverse-engineered compatibility and bug-fix patch for the PC releases of GTA III, Vice City, and San Andreas, correcting original engine issues without altering game logic.
- [GTA2-SaveEdit (Grand Theft Auto 2)](https://github.com/JulianOzelRose/GTA2-SaveEdit) - Savegame editor for Grand Theft Auto 2: edit weapons, ammo, cash, health, armor, lives, and enable power-ups.
- [VC-Save-Toolkit](https://github.com/Dteyn/VC-Save-Toolkit) - Desktop save editor for Grand Theft Auto: Vice City covering retail PC, Steam, reVC and Vice City VR (Windows 64-bit and Quest ARM64) save layouts: edits player, world, weapons, pickups, vehicles, gangs and stats, converts between supported formats, and repairs persistent effects of two pedestrian cheats; unrecognized layouts open read-only.
- [SC-CL](https://github.com/NativeFunction/SC-CL) - Clang-based compiler targeting the RAGE engine scripting formats: SCO (GTA IV, RDR), XSC/CSC (RDR, GTA V), and YSC (GTA V, RDR2). See also [Foxxyyy's fork](https://github.com/Foxxyyy/SC-CL) adapted for RDR's Nintendo Switch scripts.
- [RASM](https://github.com/NativeFunction/RASM) - Assembler and disassembler for RAGE engine scripting formats: SCO (GTA IV, RDR), XSC/CSC (RDR, GTA V, RDR2), and YSC (GTA V, RDR2).
- [gtaivtools](https://github.com/RoadTrain/gtaivtools) - Classic GTA IV/Episodes from Liberty City modding toolkit bundle (originally by Aru/Arushan, mirrored from its Google Code export), built around a shared RageLib for RAGE engine resource formats.
  - Tools: SparkIV (GUI browser/exporter for RPF archives, models, and textures), Resoursaur (RAGE resource file decompressor), Scruff (RAGE SCO script decompiler/disassembler with multiple output formats).
- [RageForge](https://github.com/zsy-miao/RageForge) - GUI and CLI toolkit for Grand Theft Auto VI RAGE engine files (RPF9 archives, TTPF textures).
  - Features: archive browser, 3D viewer with glTF export, texture decoding (RDNA2 detiling, BC1-BC7), AWC/Opus audio, Bink 2 video, RDNA2 shader disassembly.
- [UniversalIMG](https://github.com/ndenissov/UniversalIMG) - Python library and Kivy GUI for opening, extracting and editing `.img` archives of GTA III, Vice City and San Andreas.
- [HikariHopper](https://github.com/Hancapo/HikariHopper) - Avalonia modding toolkit that browses game folders and RPF archives for GTA V and Red Dead Redemption 2: 3D viewer for models, vehicles, collisions and navmeshes, texture dictionary extraction to DDS, text editing and world fly-through.
- [fivefury](https://github.com/Hancapo/fivefury) - Python library for reading, writing and packaging GTA V resources: drawables, collisions, map metadata, animations, navigation data, texture dictionaries, text tables, audio containers, cutscenes, DLC metadata and RPF archives.
- [INU_Core_GTA](https://github.com/INU-ez/INU_Core_GTA) - Pure-Python library for GTA III, Vice City and San Andreas formats (DFF, COL, TXD, IFP, IMG, IDE, IPL, FXP, CST and `data/` text files), with writers audited against what `gta_sa.exe` reads; the format core of [INU_Tools-GTA-Blender](https://github.com/INU-ez/INU_Tools-GTA-Blender) and [INU_Tools-GTA-3DsMax](https://github.com/INU-ez/INU_Tools-GTA-3DsMax), which cover the modeling-to-IMG pipeline in Blender and 3ds Max.
- [gta6-explorer](https://github.com/HolyRoses/gta6-explorer) - Read-only dependency-free Python toolkit for GTA VI packages that exports textures (DDS/PNG), audio, video and shaders and builds a searchable asset browser.
- [OpenSix](https://github.com/cyberpulse2077/OpenSix) - Windows browser for GTA VI RPF9 archives (including nested ones) that previews models, textures, audio and video and exports FBX, GLB or DDS.
- [TTPF Studio](https://github.com/woreksami/ttpf-studio) - Windows viewer for Grand Theft Auto VI data: browses 3D models and `.ttpf` texture packs (export PNG/DDS, replace textures), recovers files from RPF9 archives such as `levels.rpf`, and exports the map as glTF/OBJ.
- [rpfpeek](https://github.com/olxver2025/rpfpeek) - Pure-Python CLI for RPF7 archives (GTA V and other RAGE games): list, search, extract, add, replace, delete, rename, create, defragment, decrypt and change encryption mode, with JSON output.
- [gtav-enhanced-rpf](https://github.com/wjy000/gtav-enhanced-rpf) - Dependency-light Python CLI for reading GTA V Enhanced (Gen9) RPF7 archives on macOS/Linux, parsing headers, encryption and entries.
- [AWC_from_RPF9_Extractor](https://github.com/Albotterin/AWC_from_RPF9_Extractor) - Java tools for RAGE-engine `audio.rpf` (RPF9) archives: an AWC audio extractor that finds, plays and extracts every music stream, and an AWC Radio player (Windows and Android) for the game's radio stations, with AWC/RPF9 format notes in `extractor/docs/FORMAT.md`.
- [ragekit](https://github.com/RatPrez/ragekit) - C++20 library for reading and writing Grand Theft Auto V (RAGE, Legacy and Enhanced) files: models, textures, collision, map files, meta/PSO data, audio data and RPF archives.
- [vice-lens](https://github.com/Librett0/vice-lens) - Desktop explorer (Linux and Windows) for the Xbox Series data (1.0.2.1) of Grand Theft Auto VI, reading your own copy in place: map placements, 3D models, vehicles, animated people, textures, movies, audio, archives and game text.
- [rpf9-explorer](https://github.com/breadbbbb/rpf9-explorer) - Cross-platform desktop explorer for RPF9 archives (GTA VI), browsing nested archives with model, texture, audio and video previews, asset export and replacement projects; format findings in its docs.
- [SixNG](https://github.com/holdmysocks/SixNG) - Rust asset extractor (CLI and desktop app) for your own GTA VI Xbox Series install: browses and searches RPF9 archives, previews items, and exports models to glTF, textures and map data.
- [forge9](https://github.com/nineforge0/forge9) - Rust CLI and library for RPF9 archives: decrypt, inspect, extract, search and repack with hash-guarded patches and full TOC re-encryption, plus an RPF9 format reference, GLB model and texture preview, and texture mip-budget estimates.
- [OpenRPF9](https://github.com/shrewbrewsh/OpenRPF9) - Lightweight Windows tool that carves deflate streams out of RPF9 archives despite the encrypted TOC, with hex and text preview, TTPF texture viewing and per-stream export.
- [PercyStar](https://github.com/rpatty-dev/PercyStar) - Rust explorer for RAGE 9 RPF9 (`9FPR`) and TTPF archives with a 3D model viewer, RDNA2 texture decoder, shader disassembler, Bink2 player and ADAT Opus audio decoder.
- [rpfx](https://github.com/R1y3n/gta5rpf) - Standalone Python browser and exporter for GTA V RPF archives with an interactive shell (nested `.rpf` as folders), AES key extraction from `gta5.exe` and GLB/OBJ export of models such as `.ydr`.
- [bcpack-rs](https://github.com/Ahmet-Dedeler/bcpack-rs) - Rust decoder (with a Python reference decoder and written spec) for BCPack, the rANS codec of the Xbox Series Media Decompression Unit used for block-compressed textures: decodes BC1, BC3, BC4, BC5 and BC7, and exports GTA VI `.ttpf` textures to DDS/PNG.
- [vicerpf](https://github.com/0x000NULL/vicerpf) - Rust CLI, desktop app, crate and Python module for the RPF9 archives of GTA VI (Xbox Series 1.0.2.1): decrypts tables and data with the keys of your own `game_scarlett_master.exe`, names entries from their hashes, extracts, mounts the package as a read-only WebDAV folder, converts PSIN to XML, text tables to JSON, texture dictionaries to PNG, AWC audio to Ogg Opus and models to glTF, and writes changed copies of archives. [Format write-up](https://projects.ethanaldrich.net/vicerpf/FORMAT.txt.html).
- [gta6-save-editor](https://github.com/0x000NULL/gta6-save-editor) - In-browser save editor for GTA VI story saves (build 1.0.2.1) as the VIctory and larp compatibility layers write them: decrypts the white-box AES-256-CTR layer, decompresses LZ4, edits the JSAV/JSON document with every field typed from the game's own save schema, and rebuilds every size, checksum and the 32-byte tag. [Format write-up](https://projects.ethanaldrich.net/gta6-save-editor/FORMAT.txt.html).
- [wazz-android-editor-gxt](https://github.com/shawawah12-alt/wazz-android-editor-gxt) (taken down) - Editor for GXT text format files used in the Android ports of the GTA series.
- [mh-replayed](https://github.com/66rival/mh-replayed) (taken down) - Static recompilation/decompilation effort for Manhunt (RenderWare engine), running the original game data natively.
- [GXT-Extractor](https://github.com/CookiePLMonster/GXT-Extractor) - Extracts the `.gxt` text tables of GTA 2, GTA III, Vice City (UTF-16) and San Andreas (ASCII and UTF-16).
- [GXT-compiler](https://github.com/Sergeanur/GXT-compiler) - C++ tool that compiles TXT source files into GTA `.gxt` text containers and decompiles them back using the original TXT syntax.
- [obb_lcs](https://github.com/Sergeanur/obb_lcs) - Tools to unpack and repack the OBB archives of the Android version of GTA: Liberty City Stories.
- [SfxUnpakSA](https://github.com/Sergeanur/SfxUnpakSA) - Three tools that unpack the audio data (SFX banks and streams) of the PC version of GTA: San Andreas, with naming of banks and files from a list.
- [txd_studio](https://github.com/Mid2q/txd_studio) - Editor for RenderWare TXD texture archives of GTA III, Vice City and San Andreas, with archive browsing, per-texture editing and quick image tools.
- [GTA-TXD-Merger](https://github.com/MadGamerHD/GTA-TXD-Merger) - Python/Tkinter tool that parses, merges, deduplicates and exports textures from RenderWare `.txd` files across PC/PS2/Xbox/GameCube variants (GTA III/VC/SA, Manhunt, Bully, Sonic GameCube).
- [GTA-SA-Audio-Editor](https://github.com/MadGamerHD/GTA-SA-Audio-Editor) - Python tool to decrypt and parse GTA San Andreas stream files and SFX packs, export or replace OGG/WAV audio and rebuild the files with automatic re-encryption.
- [GTA-SA-Binary-IPL-Inspector](https://github.com/MadGamerHD/GTA-SA-Binary-IPL-Inspector) - GUI tool for inspecting, editing as text and rebuilding binary (`bnry`) `.ipl` files, with their `INST` and `CARS` sections.
  - See also [GTAScenesync](https://github.com/MadGamerHD/GTAScenesync), a Blender add-on that exports GTA San Andreas IDE and ASCII IPL files from a scene.
- [GTA DAT Toolkit](https://github.com/MadGamerHD/-GTA-DAT-Toolkit-Inspector-Chase-Nodes-Converter) - GUI and CLI utility for inspecting GTA San Andreas `nodes.dat` and `chase.dat` files and converting `chase.dat` (20- and 28-byte variants) into `nodes.dat`.
  - See also [GTA-SA-Path-Nodes-Editor](https://github.com/MadGamerHD/GTA-SA-Path-Nodes-Editor), a Blender add-on that imports, edits and exports the `nodes.dat` path node files.
- [Water-IO-SA_Import-Export](https://github.com/MadGamerHD/Water-IO-SA_Import-Export) - Blender add-on that imports and exports GTA San Andreas `water.dat` zones with per-vertex parameters.
  - See also [Water-IO-III-VC-Import-Export](https://github.com/MadGamerHD/Water-IO-III-VC-Import-Export) for the binary `waterpro.dat` of GTA III and Vice City, and [ZON-Importer-Export-GTASA](https://github.com/MadGamerHD/ZON-Importer-Export-GTASA) for San Andreas `.zon` zone files.
- [COL-File-Reorganizer](https://github.com/MadGamerHD/COL-File-Reorganizer) - GUI tool that parses `.col` collision files of GTA III, Vice City and San Andreas and re-sorts their model blocks by size.
- [Open-Format-OBJ-Convert-GTA-4](https://github.com/MadGamerHD/Open-Format-OBJ-Convert-GTA-4) - Python converter from GTA IV `.odr` models (maps and weapons) to Wavefront `.obj` with `.mtl` materials.
- [2DFX-Tool](https://github.com/MadGamerHD/2DFX-Tool) - Tool by DK22PAC that generates 2DFX effect data (lights, particles, ped attractors, enter/exit markers, road signs, slot machine wheels, cover points and more, with flags) for GTA San Andreas DFF models.
- [gta-flow](https://github.com/Dryxio/gta-flow) - Blender-based authoring tool that creates, imports and edits GTA San Andreas traffic route networks (`nodes` files) and exports them with validation.
- [INU_Check-GTA](https://github.com/INU-ez/INU_Check-GTA) - Offline checker for GTA SA/VC/III folders that walks gta.dat, IMG archives and model/map data in game load order to find problems before launch, with a 3D world editor and model lighting tools.

#### Cellar Door Games (Rogue Legacy)

- [Rogue-Legacy-Save-Editor](https://github.com/Tormak9970/Rogue-Legacy-Save-Editor) - Tauri/Svelte save editor for Rogue Legacy 1 and 2 that decodes save files to editable JSON, encodes JSON back into valid saves, and keeps backups; also has a CLI.

#### Yeti (Root Double: Before Crime * After Days)

- [yetireg_tools](https://github.com/mchubby/yetireg_tools) - Scripts to decompress `sn.bin` script archives and extract `.opcodescript` text resources from the PSP and Xbox 360 versions of Root Double: Before Crime * After Days, co-developed by Yeti and Regista.

#### Rosenkreuzstilette

- [erkaes-translation-tool](https://github.com/AcidicVoid/erkaes-translation-tool) - Python script (dxarc-pack.py) that repacks edited Rosenkreuzstilette files into a DxLib archive the game can read, aimed at fan translations.

#### Rovio Entertainment

##### Bad Piggies

- [Bad Piggies Editor](https://github.com/LambdaEd1th/badpiggies-editor) - Cross-platform Rust/Dioxus level and save editor for Bad Piggies; edits `.bytes`/`.yaml`/`.yml`/`.toml` level data and decrypts/re-encrypts `Progress.dat`, `*.contraption`, and `Achievements.xml` saves (its CLI mode supersedes the same author's standalone [badpiggies-cryptor-cli](https://github.com/LambdaEd1th/badpiggies-cryptor-cli)).
- [Bad-Piggies-Original](https://github.com/BP-Innovation/Bad-Piggies-Original) - Reverse-engineered, buildable Unity project restored from the Bad Piggies Android APK (v2.3.6), enabling a Windows/Android port with ads removed and legacy bugs fixed.

##### Angry Birds Fusion

- [Angry Birds Fusion Toolkit](https://github.com/LambdaEd1th/angrybirds-fusion-toolkit) - Decrypts and encrypts Angry Birds Fusion-engine data files (levels, save progress, high scores, DLC, and registry blobs) using the game's AES-256-CBC scheme with automatic key/game detection, plus Lua bytecode decompilation via unluac.

##### Angry Birds (Classic PC Ports)

- [Angry_Birds_Decompilation](https://github.com/jooapa/Angry_Birds_Decompilation) - Decompilation-based tool for modding the classic PC ports of Angry Birds, Angry Birds Rio, Angry Birds Seasons, Angry Birds Space, Angry Birds Star Wars, and Angry Birds Star Wars II.

##### Bounce Tales

- [BounceTales](https://github.com/HelloOO7/BounceTales) - Decompilation of Rovio's Bounce Tales (2008), a J2ME game shipped on many Nokia S40 devices; reconstructs the game's classes and original resource data.

#### Rozen Maiden

- [RozenMaidenExt](https://github.com/Manicsteiner/RozenMaidenExt) - Extraction tool for the PS3 game Rozen Maiden: Wechseln Sie Welt ab (BLJM61120), unpacking `Graph.dat` character/CG images; view the archive's `.mfs` sound files with vgmstream.

#### 49Games (RTL Ski Alpin Racing 2007)

- [sar2007-android](https://github.com/Matswm86/sar2007-android) - Python extraction toolkit and format notes for RTL Ski Alpin Racing 2007: PACK v2 archive unpacker, chunk walker and texture export, as groundwork for an Android remake.

#### RTL Ski Jumping 2002

- [RTL_Ski_Jumping_2002_Tool](https://github.com/Thief1987/RTL_Ski_Jumping_2002_Tool) - Go tool that extracts the game's archives, reading each table-of-contents entry (offset, compressed and uncompressed size, file name) and writing the files out to a folder named after the archive.

#### Run8 Train Simulator

- [Run8-V3-reverse-engineering](https://github.com/Puyodead1/Run8-V3-reverse-engineering) - Reverse-engineered documentation of Run8 V3 file formats (`.r8` databases and more) with a C# parsing library and Blender 3.x import/export scripts.

#### Neverland (Rune Factory Frontier)

- [Rune-Factory-Frontier-Tools](https://github.com/master801/Rune-Factory-Frontier-Tools) - Python tools using Kaitai Struct definitions for extracting and repacking Rune Factory Frontier's data files.

#### Runecraft

- [esa (decomp)](https://github.com/mkst/esa) - Matching decompilation of Evo's Space Adventures (PS1).

#### Runic Games

##### Torchlight

- [Nimet - Ogre3D Mesh Viewer (Torchlight)](https://www.moddb.com/games/torchlight/downloads/nimet-ogre3d-mesh-viewer) - Nimet is an advanced 3D model viewer for Ogre3D engine.
- [Cliffside tile set build 1.0.00 (Torchlight)](https://www.moddb.com/games/torchlight/downloads/cliffside-tile-set-build-1000) - Mod adding a new tile set and prop set called CliffSide for Torchlight. Outdoor set for creating areas based around mountains, forests, and water (v1.0.00).

##### Torchlight II

- [Modified PAK Extractor Tool](https://www.moddb.com/games/torchlight-ii/downloads/modified-pak-extractor-tool-by-jarcho) - Tool for extracting data files from Torchlight 2's DATA.PAK file. Developed by Jarcho, modified by timebomb. Enables modding by extracting game assets.
- [GUTS Tools and Assets](https://www.moddb.com/games/torchlight-ii/downloads/guts-tools-and-assets) - This .ZIP includes raw media, assets, and tools which will be useful to you when creating mods for Torchlight II. Below is a brief description of the resources you will find in this package.
- [libtorchlight2](https://github.com/nohbdy/libtorchlight2) - C++ library and tools for extracting data from Torchlight 2's PAK archive files.
