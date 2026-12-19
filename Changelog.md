# Changelog

All notable changes to Farbound are documented here, newest version first. Always back up your worlds before updating, see [[Installation]].

## 1.7.4 (2026-12-19)

*A small patch with a round of mod updates and GPUTape switched on.*

### 🔧 Under the Hood
- Afterburner ships inside the pack files instead of as a download.
- GPUTape is active now. Before, it was shipped switched off.

### ⚙️ Config Changes
**Server**
- Create Flight Control: the Brass Accumulator has its own submarine hull values (maximum water depth 77).

**New options from updated mods**
- Sophisticated Core: the list of disabled items is empty by default, and the old list of enabled items is gone.

### 📦 Mod Shelf
16 mods were updated.

- **Amendments:** `2.3.6` → `2.3.7`
- **Collective:** `9.2` → `9.3`
- **Create Flight Control:** `0.9.0` → `0.9.1`
- **DH Turbo:** `1.6.6` → `1.6.7`
- **Diegesis:** `1.0.0-beta.27` → `1.0.0-beta.28`
- **Fancy Toasts:** `1.6.0` → `1.6.1`
- **Hands-On Delight:** `1.10.0` → `1.10.1`
- **Lootr:** `1.11.38.127` → `1.11.38.128`
- **Mezz Config:** `0.7.4` → `0.7.5`
- **Modonomicon:** `1.123.3` → `1.123.4`
- **Particle Effects:** `1.7.0` → `2.0.0`
- **Reflex:** `1.2.0` → `1.2.1`
- **Sophisticated Core:** `1.5.49.2524` → `1.5.51.2541`
- **Sophisticated Storage:** `1.6.28.2278` → `1.6.30.2280`
- **SuperMartijn642's Core Lib:** `1.1.28.1` → `1.1.29`
- **Wakes:** `1.4.1` → `1.4.2`

## 1.7.3 (2026-12-18)

*A patch with fresh faces, a big tune-up from Greased Gears and a long list of mod updates.*

### 🎁 New Arrivals
- All The Heads 21.1.2: a large collection of mob heads
- Lazyyyyy 0.16.3: reduces work at game startup, for example by creating entity renderers only when they are first needed
- Clayworks 4.0.4
- Distant Thunders 1.6.2
- GBF 1.1.0
- Veil 4.6.0, WaterMedia 3.0.4 with WaterMedia Binaries, Preloading Tricks 4.0.0, Akilib 0.5.0 and Kotlin for Forge 2.20.2: libraries for other mods

### 🔧 Under the Hood
- Greased Gears 0.14.1 adds many more performance fixes, now grouped per mod in its config. Among others they cover Distant Horizons together with Iris, Accessories, Create balloons and hypertubes, Diegesis, FancyMenu, Sable, Vista and Wakes.
- Fancy World Animations ships inside the pack files instead of as a download.
- Euphoria Patcher 1.11.7: the Farbound shader presets and both Complementary variants were updated with it.
- Woodworks chests can be turned into Sophisticated Chests with a lever, like the Quark chests.
- The script that dropped the contents of backpacks on death was removed.
- The Fresh Animations extensions moved to 1.10.3.

### ⚙️ Config Changes
**Server**
- Starcatcher: the fishing minigame has an on/off option, and the vanilla fishing rod is disabled.
- VS Fluid Link: a new setting for the distance at which a link breaks (10 blocks).
- DH Turbo: it uses 8 threads and does not share world generation.

**Client defaults**
- Vista: the render distance is 32, the resolution scale is 4 and 2 viewed chunks are sent.
- Create: the config buttons in the main menu and the pause menu are off.
- Moonlight: the custom config screen is off, and configs of other mods are no longer converted.

**New options from updated mods**
- Greased Gears: many new options, all on, grouped per mod.
- Foundation: info about the Wine Cooler and the Toy Brick while you look at them (on).
- Flerovium: options for the sound distance cull (off) and for miscellaneous optimizations (on).

**New configs**
- All The Heads, Beach Party, Clayworks, Create Flight Control, Distant Horizons, Distant Thunders, GBF, Hearth & Timber, Iris, Lazyyyyy and WaterMedia.

### 📦 Mod Shelf
58 mods were updated.

- **Advanced Core Info:** `1.6.0` → `1.7.0`
- **Advanced Loot Info:** `2.6.0` → `3.0.0`
- **Ambient Sounds:** `6.3.12` → `6.4.0`
- **Asphodel API:** `1.4.3` → `1.4.5`
- **BCLib:** `21.0.33` → `21.0.35`
- **Better End:** `21.0.43` → `21.0.44`
- **Better Nether:** `21.0.34` → `21.0.35`
- **Blueprint:** `8.2.2` → `8.2.5`
- **Cloth Config:** `15.0.140` → `15.0.166`
- **Collective:** `8.95` → `9.2`
- **Continuity:** `3.0.13` → `3.0.15`
- **Create Aeronautics Toolgun:** `0.3.9` → `0.4.0`
- **Create Better FPS:** `1.1.5` → `1.1.6`
- **Create Flight Control:** `0.8.5` → `0.9.0`
- **CreativeCore:** `2.13.58` → `2.13.59`
- **CWB:** `5.0.0` → `5.0.1`
- **DH Turbo:** `1.6.5` → `1.6.6`
- **Diegesis:** `1.0.0-beta.25` → `1.0.0-beta.27`
- **Drip Sounds:** `0.5.2` → `0.6.4`
- **Entity Texture Features:** `7.2.9` → `7.2.10`
- **Euphoria Patcher:** `1.11.6` → `1.11.7`
- **Fancy World Animations:** `1.3.10-patch.1` → `1.3.16-patch.1`
- **Fast Paintings:** `1.3.1` → `1.3.2`
- **Flerovium:** `1.1.2` → `1.2.1`
- **Friends & Foes:** `5.0.7` → `5.0.8`
- **Fusion:** `1.3.17` → `1.3.18`
- **Greased Gears:** `0.9.2` → `0.14.1`
- **Iceberg:** `1.3.2` → `1.3.3`
- **Immersive Armor HUD:** `1.0.1` → `2.0.0`
- **Immersive Lanterns:** `1.0.6` → `2.0.1`
- **Iron's Lib:** `2.4.0` → `2.5.0`
- **Ixeris:** `4.7.0` → `4.7.1`
- **LDLib2:** `2.2.49` → `2.2.51`
- **Let's Do Alpine Whispers:** `1.0.4` → `1.0.5`
- **Let's Do Beach Party:** `2.1.5` → `2.1.7`
- **Let's Do Foundation:** `1.1.0` → `1.1.1`
- **Let's Do Hearth & Timber:** `1.0.5` → `1.0.7`
- **Let's Do Meadow:** `1.4.11` → `1.4.12`
- **Mezz Config:** `0.7.3` → `0.7.4`
- **Moonlight:** `3.9.5` → `3.9.6`
- **Redirected:** `2.0.0` → `2.0.1`
- **Reese's Sodium Options:** `2.2.6` → `2.2.9`
- **REMI:** `4.9.3` → `4.10.0`
- **Sign Plates:** `1.1.2` → `1.2.1`
- **Sodium:** `0.8.13` → `0.8.15`
- **Sodium Dynamic Lights:** `1.0.10` → `2.0.2`
- **Sodium Extra:** `0.9.5` → `0.9.7`
- **Starcatcher:** `5.0` → `5.4`
- **Starter Kit:** `9.1` → `9.2`
- **SuperMartijn642's Core Lib:** `1.1.27` → `1.1.28.1`
- **Supplementaries:** `4.1.6` → `4.1.7`
- **Trashcans:** `1.1.2` → `1.1.3`
- **txnilib:** `1.0.24` → `2.1.0`
- **Veil Bonk:** `0.3.2` → `0.3.4`
- **Vista:** `6.0.4` → `6.1.0`
- **VS Sable Hose Connectors:** `0.2.2` → `0.2.3`
- **Woodworks:** `4.0.2` → `4.1.1`
- **WorldWeaver:** `21.0.36` → `21.0.37`

## 1.7.2 (2026-12-12)

*A patch that sends the ragdolls home, trims some render work and brings a stack of mods up to date.*

### 🛠️ Fixed
- The update check reported 1.7.0 in version 1.7.1. It shows the correct version again.

### 🔧 Under the Hood
- Greased Gears 0.9.2 skips needless buffer flushes after the render passes of Create: Overpressure, Create: Simulated Coasters and SeeU when nothing was drawn in that frame.
- Starcatcher 5.0 and libtooltips 4.0 are major version updates.

### 👋 Farewells
- Sable Player Ragdoll
- Ragdoll Reactions

### ⚙️ Config Changes
**New options from updated mods**
- Greased Gears: the flush guards for Overpressure, Coasters and SeeU are on, and a debug log for them is off.
- Starcatcher: new client options for the hit timing, the units of fish size and weight, the order of the guide and the position and scale of the minigame and its overlays.
- libtooltips: a hint for holding shift is on, and the default color is now written as hex text.
- Moonlight: the config screen shows a tile for every installed mod with a config screen (on).
- Starter Kit: an option for FTB Team Bases (off) takes the place of the FTB Team Islands one.

### 📦 Mod Shelf
24 mods were updated.

- **BCLib:** `21.0.32` → `21.0.33`
- **Better End:** `21.0.42` → `21.0.43`
- **Better Nether:** `21.0.33` → `21.0.34`
- **Collective:** `8.92` → `8.95`
- **CreativeCore:** `2.13.57` → `2.13.58`
- **DH Turbo:** `1.6.4` → `1.6.5`
- **Diegesis:** `1.0.0-beta.24` → `1.0.0-beta.25`
- **Drippy Loading Screen:** `3.2.0` → `3.2.1`
- **Fast IP Ping:** `1.0.12` → `1.0.13`
- **Fancy World Animations:** `1.3.10` → `1.3.10-patch.1`
- **Greased Gears:** `0.9.0` → `0.9.2`
- **Hands-On Delight:** `1.9.1` → `1.10.0`
- **Hands-On Let's Do:** `1.3.3` → `1.3.4`
- **libtooltips:** `3.0` → `4.0`
- **Moonlight:** `3.9.4` → `3.9.5`
- **Optimized Block Entities:** `1.2.16` → `1.2.16-patch.1`
- **Reflex:** `1.1.6` → `1.2.0`
- **REMI:** `4.9.2` → `4.9.3`
- **Sophisticated Backpacks:** `3.26.26.2281` → `3.26.27.2292`
- **Sophisticated Storage:** `1.6.27.2261` → `1.6.28.2278`
- **Starcatcher:** `4.4` → `5.0`
- **Starter Kit:** `9.0` → `9.1`
- **WorldWeaver:** `21.0.35` → `21.0.36`
- **WunderLib:** `21.0.11` → `21.0.12`

## 1.7.1 (2026-12-11)

*A small patch that makes sure Vista's video tools really arrive with the pack.*

### 🛠️ Fixed
- The ffmpeg tools of Vista that 1.7.0 listed as shipped were missing from the pack files. They are included now, so the Wave Gate has what it needs to work out of the box.

### ⚙️ Config Changes
- No config changes in this version.

### 📦 Mod Shelf
No mods were updated.

## 1.7.0: Fresh Cargo (2026-12-11)

*Hello, Farbounders! Fresh cargo has arrived: the pack sees much further with Distant Horizons 3.4.1 and DH Turbo, a crate of new mods lands on the dock and ten new quests wait in the quest book. 71 mods got an update on top.*

### ⛵ Setting Sail
- **Distant Horizons 3.4.1 and DH Turbo.** The horizon got an update, and DH Turbo generates distant terrain straight from the world noise.
- **New mods.** Create Avionics, Vista, Create: Overpressure, Woodworks, Sable Player Ragdoll, Ragdoll Reactions and Create Diagram join the pack.
- **10 new quests.** Among them Air Mail, Prime Time, Drive-In and Slide Show, in Supply Chain, Off Duty and Clockwork.

### 🎁 New Arrivals
- DH Turbo 1.6.4: generates distant terrain for Distant Horizons from the world noise
- Create Avionics 0.7.0: ComputerCraft peripherals for Create: Simulated and Create: Aeronautics
- Vista 6.0.4: televisions and cameras to watch another place from afar
- Create: Overpressure 0.1.7.4: pneumatic tubes for items and glide rails
- Sable Player Ragdoll 0.8.1: physics-driven ragdolls for players
- Ragdoll Reactions 0.8.0: ragdolls you when you crash, stop hard or turn sharply at speed
- Create Diagram 0.2.1: a flowchart editor in the game to plan your factories
- Woodworks 4.0.2: a sawmill and more wood variants
- Blueprint 8.2.2 and Asphodel API 1.4.3: libraries for other mods
- Iris Bonk 0.1.5, Veil Bonk 0.3.2, Iris Shader Folder 1.4.5, Sable Fix Mod 1.1.0, Let It Walk Propulsion Fix 0.1.1 and DnD Aero Compat 1.0.0

### 🔧 Under the Hood
- Complementary Reimagined and Complementary Unbound moved to r5.10.1 with Euphoria Patcher 1.11.6. The Farbound shader presets were rebuilt on them.
- Selling Bin 2.0, SSRD 2.1.1 beta, Redirected 2.0 and Player Animation Lib 2.0 are major version updates.
- The REMI stack groups were reworked: there are new shared groups, and Woodworks and several other mods got their own.
- Iron Wire is now sawn directly from an iron ingot. Before, sawing an iron sheet could start a Create engine assembly instead of making wire.
- Recipes with cod, salmon or tropical fish also accept the matching Starcatcher fish.
- Duplicate fluids are hidden in the recipe viewer. Only the display changes.
- The join hints of Overpressure and Veinminer are switched off.
- Refined Torches moved to 2.2.1 and the Fresh Animations extensions to 1.10.2.
- Vista's ffmpeg tools are shipped with the pack.

### 👋 Farewells
- Create Dynamic Light
- Distant Horizons SeedGen is still shipped, but disabled

### ⚙️ Config Changes
**Server**
- Create Propulsion: lava as thruster fuel now has its own entry.
- Loconautics: new limits for how much upward pull lifts a carriage off the rail, and for track ends.
- Cosmonautics: the Magnetic Stabilizer is now the Gyrodyne (strength 100), and the jetpack accelerates more gently.
- Starcatcher: the upper limit of the catch value options is now 10.

**Client defaults**
- Distant Horizons: the top block of far-away cliffs shows the grass texture, and bamboo is no longer excluded from textures.

**New options from updated mods**
- Selling Bin: bins can sell all items once a day (off), and the storage size is set to 1728 items. The client price display got new options.
- Starcatcher: an overlay with the caught fish above the hotbar (on).
- Fetzi's Displays: a maximum item scale of 500.

**New configs**
- Blueprint, Create Avionics, DH Turbo, DnD Aero Compat, Iris Bonk, Iris Shader Folder, Let It Walk Propulsion Fix, Overpressure, Ragdoll Reactions, Sable Fix Mod, Sable Player Ragdoll, SSRD, Vista and Woodworks.
- Epic Structures Villages: placement and toggle options for its structures.

### 📦 Mod Shelf
71 mods were updated.

- **Ambient Sounds:** `6.3.11` → `6.3.12`
- **Amendments:** `2.3.4` → `2.3.6`
- **Balm:** `21.0.67` → `21.0.68`
- **Bandwidth Optimizer:** `5.10.33.161` → `5.10.35.170`
- **BCLib:** `21.0.31` → `21.0.32`
- **Better End:** `21.0.40` → `21.0.42`
- **Better Nether:** `21.0.31` → `21.0.33`
- **Client Tweaks:** `21.1.15` → `21.1.16`
- **Collective:** `8.88` → `8.92`
- **Colorwheel:** `1.3.2` → `1.3.3`
- **Continuity:** `3.0.12` → `3.0.13`
- **Cosmonautics:** `26.08.307` → `26.12.310`
- **Create Advanced Optimization:** `1.6` → `1.7`
- **Create Lazy Tick:** `2.7.35` → `2.7.36`
- **Critters and Companions:** `2.7.0` → `2.7.1`
- **Curios:** `9.5.1` → `9.6.1`
- **Diegesis:** `1.0.0-beta.21` → `1.0.0-beta.24`
- **Distant Horizons:** `3.3.3` → `3.4.1`
- **Drippy Loading Screen:** `3.1.5` → `3.2.0`
- **Entity Culling:** `1.12.2` → `1.12.3`
- **Entity Model Features:** `3.3.15` → `3.3.16`
- **Entity Texture Features:** `7.2.8` → `7.2.9`
- **Epic Structures Dungeons:** `1.2.5` → `1.2.9`
- **Euphoria Patcher:** `1.11.2` → `1.11.6`
- **Extreme Sound Muffler:** `3.57` → `4.07`
- **FancyMenu:** `3.11.0` → `3.11.2`
- **Fetzi's Displays:** `1.1.1` → `1.2.0`
- **Flerovium:** `1.2.0` → `1.1.2`
- **Flowery Mooblooms:** `3.0.3` → `3.0.4`
- **Friends & Foes:** `5.0.6` → `5.0.7`
- **Fusion:** `1.3.16` → `1.3.17`
- **Greased Gears:** `0.8.1` → `0.9.0`
- **Hands-On Delight:** `1.8.0` → `1.9.1`
- **Hands-On Let's Do:** `1.3.2` → `1.3.3`
- **HAPI:** `1.2.0` → `1.2.1`
- **Hybrid Aquatic:** `1.7.4` → `1.7.5`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.5` → `0.6.6`
- **Immersive Melodies:** `0.8.5` → `0.8.6`
- **Immersive Overlays:** `1.8.7` → `1.8.9`
- **Iris Search:** `1.8.4` → `1.9.0`
- **Ixeris:** `4.6.11` → `4.7.0`
- **JEI Optimizer:** `1.2.2` → `1.2.3`
- **LDLib2:** `2.2.48` → `2.2.49`
- **Let's Do Blooming Nature:** `1.1.13` → `1.1.15`
- **Let's Do Brewery:** `2.1.14` → `2.1.15`
- **Let's Do Candlelight:** `2.1.16` → `2.1.17`
- **Let's Do Farm & Charm:** `1.1.30` → `1.1.31`
- **Lightspeed:** `2.0.14` → `2.0.16`
- **Loconautics:** `0.1.3BETA` → `0.1.4BETA`
- **Mezz Config:** `0.7.1` → `0.7.3`
- **Modonomicon:** `1.123.2` → `1.123.3`
- **Moonlight:** `3.9.2` → `3.9.4`
- **NERB:** `0.6.2` → `0.6.2.1`
- **Player Animation Lib:** `1.1.6` → `2.0.4`
- **Punchy:** `3.2b` → `3.2c`
- **Punchy Moves:** `1.0.9b` → `1.1`
- **Redirected:** `1.0.0` → `2.0.0`
- **REMI:** `4.9.0` → `4.9.2`
- **Selling Bin:** `1.6` → `2.0`
- **Skin Layers 3D:** `1.11.4` → `1.12.0`
- **Sophisticated Backpacks:** `3.26.23.2263` → `3.26.26.2281`
- **Sophisticated Core:** `1.5.44.2506` → `1.5.49.2524`
- **Sophisticated Inventory Interactions:** `0.1.16.239` → `0.1.17.241`
- **Sophisticated Storage:** `1.6.24.2256` → `1.6.27.2261`
- **Sophisticated Storage In Motion:** `0.10.39.401` → `0.10.40.413`
- **Sound Physics Remastered:** `1.5.2` → `1.5.5`
- **SSRD:** `1.8.8` → `2.1.1-beta`
- **Starcatcher Delight:** `3.2` → `4.0`
- **SuperMartijn642's Core Lib:** `1.1.26b` → `1.1.27`
- **Supplementaries:** `4.1.4` → `4.1.6`
- **WorldWeaver:** `21.0.34` → `21.0.35`

*Fresh cargo, far horizons. See you out there!*
*Tim*

## 1.6.4 (2026-12-03)

*A quick patch that puts the default settings back where they belong.*

### 🛠️ Fixed
- The folder of default settings that was removed in 1.6.3 was removed by mistake. It is back: default options, server list, Distant Horizons and Iris defaults and the copies of the shader presets.

### ⚙️ Config Changes
- No config changes in this version.

### 📦 Mod Shelf
No mods were updated.

## 1.6.3 (2026-12-03)

*A tidy-up patch that clears out leftovers and puts the resource pack order straight.*

### 🔧 Under the Hood
- The extra folder of default settings (default options, server list, Distant Horizons and Iris defaults and a second copy of the shader presets) is no longer shipped.
- Leftover config backup files (.bak) are no longer shipped.
- The small placeholder text files of the shader presets are removed.

### ⚙️ Config Changes
**Changed configs**
- Paxi: the resource pack load order now lists the Fresh Animations packs (including the extensions and FreshCompats) and the Drodi and Bray packs, and Refined Buckets points to 3.0.

### 📦 Mod Shelf
No mods were updated.

## 1.6.2 (2026-12-03)

*A patch with a few new helpers, a fresh Starcatcher and a bundle of mod updates.*

### 🎁 New Arrivals
- libtooltips 3.0: a library mod that other mods use for tooltips.
- Selling Bin 1.6: a new mod for selling items.
- SSRD 1.8.8: an add-on for Distant Horizons that handles physics contraptions.
- Fancy Tab Sections 6.2.1: a dependency of Starcatcher.

### 🔧 Under the Hood
- Complementary Reimagined and Complementary Unbound r5.10 are back as downloads, so the Farbound shader presets work again.
- The resource packs Fresh Animations and its extensions, FreshCompats, and the packs by Drodi and Bray now ship inside the pack files instead of as downloads.

### ⚙️ Config Changes
**New configs**
- Distant Horizons: now a default config of the pack, with logging turned off.

### 📦 Mod Shelf
10 mods were updated.

- **Amendments:** `2.3.2` → `2.3.4`
- **Copper Overthrow:** `1.1.0` → `1.1.1`
- **Create Lazy Tick:** `2.7.34` → `2.7.35`
- **Create Propulsion:** `2.0` → `2.1`
- **CreativeCore:** `2.13.56` → `2.13.57`
- **Diegesis:** `1.0.0-beta.19.4` → `1.0.0-beta.21`
- **Epic Structures Villages:** `2.0.0` → `2.0.1`
- **Hybrid Aquatic Starcatcher Compat:** `0.6.3` → `0.6.5`
- **Moonlight:** `3.9.0` → `3.9.2`
- **Starcatcher:** `3.3.10` → `4.4`

## 1.6.1 (2026-12-01)

*A small patch that opens the view to the horizon and tidies up a few packs and tabs.*

### 🎁 New Arrivals
- Distant Horizons 3.3.3: draws far-away terrain at reduced detail, so you can see much further than the normal render distance.
- Distant Horizons SeedGen 0.9.1: an add-on for Distant Horizons that works with the world seed.
- EMI Recipe Sharing 1.0.4: an EMI add-on that lets you share recipes in chat.

### 🔧 Under the Hood
- Complementary Reimagined and Complementary Unbound r5.10 are no longer shipped as separate downloads.
- The stack groups of REMI were reworked.
- The copper lanterns of Copper Overthrow are removed, because they duplicated existing ones.
- Tab Tailor got tabs for Trade Works and Fetzi's Displays.
- The default config of Iris is no longer shipped.

### ⚙️ Config Changes
**New options from updated mods**
- Punchy Moves: new face options.
- Fetzi's Displays: new option for a chat message.

**New configs**
- Distant Horizons: a render radius of 256 chunks, medium quality and rendering off by default.

### 📦 Mod Shelf
3 mods were updated.

- **Bandwidth Optimizer:** `5.10.33.160` → `5.10.33.161`
- **GeckoLib:** `4.9.5` → `4.9.6`
- **Moonlight:** `3.8.5` → `3.9.0`

## 1.6.0: Thrust & Throttle (2026-11-30)

> ⚠️ **Important:** The lightning rods of Friends & Foes are removed in this update, because Vanilla Backport already brings its own. They will disappear from existing worlds and inventories. Please back up your worlds before updating.

*Ahoy, Farbounders! Fire up the thrusters, pick the shaders that fit your machine and read the world off a display. The quest book grew again, and the pack now runs on NeoForge 21.1.268.*

### ⛵ Setting Sail
- **Create Propulsion 2.0.** Thrusters got a big rework: the plume can be drawn as particles, with a shader or as a blocky voxel plume, thrust was retuned, and the new tablet apps can show camera feeds.
- **Farbound shader presets.** Three ready-made looks, Low, Medium and High, built on Complementary Reimagined and Euphoria Patches. Medium is the new default.
- **New mods.** Fetzi's Displays, Trade Works, Better Beacons, Hands-On Let's Do and Bandwidth Optimizer join the pack.
- **15 new quests.** Among them Bogie Nights, Let There Be Light, Laser Focus and Power Up, spread over several chapters. Grand Designs, Overland, Skyward, Supply Chain, Through the Flames and Where It Begins got a polish.

### 🎁 New Arrivals
- Farbound shader presets: Low, Medium and High
- Fetzi's Displays 1.1.1
- Trade Works 1.0.8
- Better Beacons 2.1.1
- Hands-On Let's Do 1.3.2
- Bandwidth Optimizer 5.10.33.160
- Cerbon's API 1.3.0: a library for other mods
- Friends & Foes 5.0.6 brings the Barnacle

### 🔧 Under the Hood
- The pack now needs NeoForge 21.1.268 (was 21.1.266).
- Create's saw no longer works as a stonecutter.
- The Farm & Charm flour, onion and tomato bags now need string.
- Several cast mould recipes of Create Big Cannons and its autocannon add-on were reworked.
- Recipe tweaks for furniture, paths and a few other mods.
- Greased Gears 0.8.1: Sodium's chunk builder threads use the dynamic light index too, so rebuilding chunks with moving lights is faster.
- Leftover caches and generated data are no longer shipped inside the pack.

### 👋 Farewells
- Wither Spawn Animation
- The lightning rods of Friends & Foes, Vanilla Backport keeps its own

### ⚙️ Config Changes
**Server**
- Create: the saw does not work as a stonecutter (off).
- Friends & Foes: lightning rod oxidation is off, the Barnacle spawns with weight 4.
- Create Propulsion: thruster and fuel values retuned for version 2.0.

**Client defaults**
- Iris: the default shader is Farbound Medium Preset.
- Create Propulsion: thruster plumes are drawn as particles by default.
- REMI: categorized tag pages are off.
- Copper Overthrow: the goggles overlay is on.
- Greased Gears: the chunk builder uses the dynamic light index (on).

**New options from updated mods**
- Create Railways Navigator: option to use the computer's clipboard (off) and an experimental path cost fix (off).
- Amendments: new options for the jukebox disc spin and the selection animation.

**New configs**
- Bandwidth Optimizer, Better Beacons, Fetzi's Displays and Hands-On Let's Do.

### 📦 Mod Shelf
36 mods were updated.

- **Amendments:** `2.3.0` → `2.3.2`
- **BadOptimizations:** `2.4.1` → `3.0.1`
- **BCLib:** `21.0.30` → `21.0.31`
- **Controlling:** `19.0.5` → `19.0.7`
- **Copper Overthrow:** `1.0.2` → `1.1.0`
- **Create Connected:** `1.3.3` → `1.3.4`
- **Create Lazy Tick:** `2.7.33` → `2.7.34`
- **Create Propulsion:** `1.1.5` → `2.0`
- **Create Railways Navigator:** `0.10.0` → `0.10.1`
- **Create Ratatouille:** `1.4.0` → `1.4.1`
- **Entity Model Features:** `3.3.12` → `3.3.15`
- **Entity Texture Features:** `7.2.7` → `7.2.8`
- **Fancy Toasts:** `1.5.1` → `1.6.0`
- **Friends & Foes:** `5.0.5` → `5.0.6`
- **GeckoLib:** `4.9.4` → `4.9.5`
- **Greased Gears:** `0.8.0` → `0.8.1`
- **Hands-On Delight:** `1.7.2` → `1.8.0`
- **Immersive Melodies:** `0.8.4` → `0.8.5`
- **Just Enough Items:** `19.76.1.481` → `19.76.1.484`
- **LDLib2:** `2.2.47` → `2.2.48`
- **Lightspeed:** `2.0.7hotfix3` → `2.0.14`
- **ModernFix:** `5.27.27` → `5.28.0`
- **Modonomicon:** `1.123.1` → `1.123.2`
- **Oh The Biomes We've Gone:** `2.6.3` → `2.6.4`
- **Optimized Block Entities:** `1.2.15` → `1.2.16`
- **Petrol's Parts:** `1.3.7` → `1.3.8`
- **Petrolpark:** `1.5.12` → `1.5.14`
- **Random Optimization:** `1.7.7` → `1.8.0`
- **Smart Bounds:** `1.0.0` → `1.1.0`
- **Sophisticated Core:** `1.5.43.2504` → `1.5.44.2506`
- **Sophisticated Storage:** `1.6.22.2244` → `1.6.24.2256`
- **Sophisticated Storage Create Integration:** `0.1.24.252` → `0.1.25.260`
- **Sophisticated Storage In Motion:** `0.10.38.395` → `0.10.39.401`
- **Take a Seat:** `1.0.4` → `1.0.5`
- **VB Compat:** `2.3` → `2.4`
- **WorldWeaver:** `21.0.32` → `21.0.34`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.5.4 (2026-11-26)

*A small patch for a rainy window and a version number that finally tells the truth.*

### 🛠️ Fixed
- The update check reported 1.5.0 in every version from 1.5.1 to 1.5.3. It shows the correct version again.

### 🎁 New Arrivals
- Weather Glass 0.6.2: rain runs down your windows, frost and snowflakes settle on the glass when it is cold, and sand collects after dust storms in dry biomes.

### 🔧 Under the Hood
- Greased Gears 0.8.0 speeds up dynamic lights: Sodium Dynamic Lights now sorts light sources by chunk section and remembers the light of a block position for the rest of the frame, so a lookup only checks nearby sources.
- Greased Gears also makes Sophisticated Backpacks read a backpack's render data once per change instead of twice per frame.
- Weather Glass ships inside the pack files instead of as a download.

### ⚙️ Config Changes
**New options from updated mods**
- Greased Gears: spatial index and frame cache for dynamic lights and the backpack render cache are on, the dynamic light check mode is off.

**New configs**
- Weather Glass: breath fogs cold glass, dust storms are on a medium level and other mods' glass is found automatically.

### 📦 Mod Shelf
4 mods were updated.

- **Diegesis:** `1.0.0-beta.19.3` → `1.0.0-beta.19.4`
- **Greased Gears:** `0.7.0` → `0.8.0`
- **Hexalia:** `1.3.8.2` → `1.3.8.3`
- **Lightspeed:** `2.0.7hotfix` → `2.0.7hotfix3`

## 1.5.3 (2026-11-25)

*A tiny patch to tidy up an export slip and bring two info mods up to date.*

### 🛠️ Fixed
- Extra Quests slipped into 1.5.2 by mistake. It is removed again.

### ⚙️ Config Changes
- No config changes in this version.

### 📦 Mod Shelf
2 mods were updated.

- **Advanced Core Info:** `1.5.0` → `1.6.0`
- **Advanced Loot Info:** `2.5.0` → `2.6.0`

## 1.5.2 (2026-11-25)

*A small patch for smoother defaults on the client.*

### ⚙️ Config Changes
**Client defaults**
- SeeU: maximum render distance 2033 blocks (was 4272) and animation distance 651 (was 2032).
- Sodium: chunk building is deferred always (was zero frames).
- Gnetum: the config is shipped, the HUD update spreading stays on.

## 1.5.1 (2026-11-25)

*A small patch that brings the shader defaults back and tunes a few quest rewards.*

### 🔧 Under the Hood
- Several quest reward tables were adjusted.

### ⚙️ Config Changes
**Client defaults**
- Iris: new default config, shaders are on with Complementary Reimagined + Euphoria Patches and the shadow distance is 32.

## 1.5.0: Tow & Tether (2026-11-25)

> ⚠️ **Important:** Create Food is removed in this update. Its remaining food, ingredients and blocks will disappear from existing worlds and inventories. Please back up your worlds before updating.

*Ahoy, Farbounders! Hitch up, tie on and take the whole herd along. Trains got real weight, veins fall in one swing and the world is a little easier to find your way around.*

### ⛵ Setting Sail
- **Create: Towed.** Tether animals and mobs to your vehicles with physics ropes and take them for a ride. Two ropes per creature by default.
- **Loconautics.** Trains with real weight. They ride the tracks as physical vehicles, driven by a Bearing Axle that draws on your stress network, and Stations assemble regular Create trains too. Still in beta, so expect rough edges.
- **Biome Blends and Terralith Biome Saplings.** More life at the edges of the world. Biome Blends is an early beta, so a backup before you update is doubly wise.
- **Veinminer.** Sneak and mine a whole vein in one swing, up to 64 blocks by default. Enchanted Veinminer brings it as an enchantment.
- **A lighter load.** Create Food, Tree Physics and Particle Rain leave the pack. See the note above before you update.

### 🎁 New Arrivals
- Create: Towed 1.3.0
- Loconautics 0.1.3 BETA
- Biome Blends and Terralith Biome Saplings
- Biome Spy: much faster /locate and Nature Compass searches
- Veinminer and Enchanted Veinminer
- Let's Do Foundation: the shared library of the Let's Do mods

### 🔧 Under the Hood
- A new quest chapter, Hall of Fame, plus tweaks across most of the other chapters.
- Food recipes were adjusted so everything stays craftable without Create Food: Farm & Charm, Cutting Board and wheat dough recipes, plus a script that unifies shared ingredients.
- Deco Storage barrels, crates and trays can be filled with copper nuggets and emptied again.
- The Small Airplane Engine and Radar Warning Receiver recipes were adjusted.
- Several quest reward tables were reworked.
- You can also read this changelog in game.

### 👋 Farewells
- Create Food
- Tree Physics
- Particle Rain
- Fresh Compats resource pack
- Supplemental Patches shader add-on

### ⚙️ Config Changes
**Server**
- Create: Towed: new config, a creature can carry up to 2 ropes.
- Loconautics: Stations assemble both physics trains and regular Create trains (both on).

**Client defaults**
- REMI: the creative tab position is remembered.
- Punchy: the Music Disc Maker boombox is excluded.
- Foundation: short step-by-step tips appear at the top of the screen, each only once.
- TRMT: the mipmap fix option is off.

**New options from updated mods**
- TRMT: new options for snow, free roaming and a path speed buff (on).

**New configs**
- Veinminer: at most 64 blocks per vein, sneaking required.
- Create: Towed, Loconautics and Biome Blends.

### 📦 Mod Shelf
51 mods were updated.

- **Amendments:** `2.2.7` → `2.3.0`
- **BCLib:** `21.0.29` → `21.0.30`
- **Better End:** `21.0.39` → `21.0.40`
- **Better Nether:** `21.0.30` → `21.0.31`
- **Climbable Ropes:** `2.2.2` → `2.2.3`
- **Collective:** `8.87` → `8.88`
- **Corn Expansion:** `1.3.0` → `1.3.1`
- **Create Aeronautics: Throwable Rope Connector:** `0.5.0` → `0.5.1`
- **Create Diesel Generators:** `1.3.15` → `1.3.16`
- **Create Nuclear:** `2.0.1` → `2.0.2`
- **Create Radar:** `5.1.1` → `5.1.3`
- **CreativeCore:** `2.13.54` → `2.13.56`
- **Diegesis:** `1.0.0-beta.14` → `1.0.0-beta.19.3`
- **Entity Culling:** `1.12.1` → `1.12.2`
- **Fancy World Animations:** `1.3.7-patch.2` → `1.3.10`
- **FancyMenu:** `3.10.0` → `3.11.0`
- **Fruits Delight:** `1.2.14` → `1.2.14+2`
- **GeckoLib:** `4.9.3` → `4.9.4`
- **Hands-On Delight:** `1.6.1` → `1.7.2`
- **HAPI:** `1.1.3` → `1.2.0`
- **Hybrid Birds:** `1.3.3` → `1.3.4`
- **Just Enough Items:** `19.71.0.470` → `19.76.1.481`
- **LDLib2:** `2.2.46.a` → `2.2.47`
- **Let's Do Bakery:** `2.1.11` → `2.1.12`
- **Let's Do Blooming Nature:** `1.1.12` → `1.1.13`
- **Let's Do Brewery:** `2.1.13` → `2.1.14`
- **Let's Do Candlelight:** `2.1.15` → `2.1.16`
- **Let's Do Farm & Charm:** `1.1.29` → `1.1.30`
- **Let's Do Furniture:** `1.1.10` → `1.1.11`
- **Let's Do Meadow:** `1.4.10` → `1.4.11`
- **Let's Do Wilder Nature:** `1.1.8` → `1.1.9`
- **Lightspeed:** `2.0.6hotfix` → `2.0.7hotfix`
- **Moonlight Lib:** `3.8.3` → `3.8.5`
- **OctoLib:** `0.6.3.2` → `0.6.3.3`
- **Offgrid:** `1.0.6` → `1.0.7`
- **Optimized Block Entities:** `1.2.13` → `1.2.15`
- **Particle Effects:** `1.6.0` → `1.7.0`
- **Punchy Moves:** `1.0.9` → `1.0.9b`
- **Quick Pack:** `1.5.1` → `1.5.2`
- **Reese's Sodium Options:** `2.2.4` → `2.2.6`
- **Right Click Harvest:** `4.7.1` → `4.7.2`
- **Scholar:** `1.2.10` → `1.2.11`
- **Sophisticated Backpacks:** `3.26.22.2257` → `3.26.23.2263`
- **Sophisticated Core:** `1.5.39.2489` → `1.5.43.2504`
- **Sophisticated Storage:** `1.6.20.2239` → `1.6.22.2244`
- **Sophisticated Storage Create Integration:** `0.1.23.246` → `0.1.24.252`
- **Supplementaries:** `4.1.3` → `4.1.4`
- **TRMT:** `0.5.1` → `0.6`
- **WorldWeaver:** `21.0.31` → `21.0.32`
- **Youkai's Feasts:** `1.1.2` → `1.1.3`
- **Zeta:** `1.1-40` → `1.1-41`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.4.0: Bait & Barrel (2026-11-20)

> ⚠️ **Important:** About 80 duplicate items were removed in this update, mostly food and ingredients that several mods added at once (for example from Farm & Charm, Create Food, More Delight, Wilder Nature and Ratatouille), plus the Slippery Copycat and the Sim Copycats Normal Copycat blocks. They will disappear from existing worlds and inventories. Recipes were adjusted so everything that remains stays craftable. Please back up your worlds before updating.

*Ahoy, Farbounders! Cast a line, ferment a barrel, cook with your own hands and fuel the ship at a proper pump. The galley got busier, the quest book got longer and the kitchen shelves got tidier.*

### ⛵ Setting Sail
- **Fishing with Starcatcher.** A whole fishing system with fish to collect, plus Starcatcher's Delight for the cooking and a bridge to the Hybrid Aquatic fish.
- **Cook with your hands.** Hands-On Delight turns the Farmer's Delight kitchen into stations you work at in the world, and Brewin' And Chewin' adds fermenting.
- **Youkai's Feasts.** Touhou-style food and cooking utensils for the pantry.
- **Iron's Arms 'n Artifice.** Historical-fantasy firearm builds for the Artificer in you.
- **Create: Western Pump.** A proper fuel pump. Hang the hose on a tank or vehicle and the hose even stays attached to Aeronautics aircraft as they move.
- **More than 40 new quests.** Mostly in Anchors Aweigh, Happy Hour and Broadside, and every chapter has a new logo.
- **One item per dish.** Duplicate food and ingredients from different mods are gone, so the kitchen has one winner for each. See the note above before you update.

### 🎁 New Arrivals
- Starcatcher, Starcatcher's Delight and Hybrid Aquatic Starcatcher Compatibility
- Hands-On Delight with its library Diegesis
- Brewin' And Chewin'
- Youkai's Feasts
- Iron's Arms 'n Artifice with its library Iron's Lib
- Create: Western Pump
- Stabilized: more gyroscopic and stabilization blocks for Create Simulated
- Gnetum: spreads HUD updates over several frames for smoother performance
- More Culling is back
- Create: Framed Brass, Copper and Zinc Windows are available again

### 🔧 Under the Hood
- Create Aeronautics 1.3.3 can dye hot air envelopes by itself, so Farbound's own dyeing recipe was dropped.
- Create Radar 5.1.1: Sable cannon targeting can now avoid unbreakable blocks.
- Create Hypertube 0.6.1 has an option for its in-world tube effects.
- When several mods add the same item, one winner stays: Farmer's Delight first, then Youkai's Feasts, the Let's Do mods, Starcatcher's Delight, Hybrid Delights, End's and Nether Delight, Create Food and More Delight last.
- Youkai's Feasts: its own Deer, Tuna and Crab no longer spawn. Their special drops now come from the deer of Wilder Nature, the tuna and crabs of Hybrid Aquatic and the crab of Friends & Foes, and venison comes from Youkai's Feasts.
- Wilder Nature's turkey is gone, Hybrid Birds provides the turkey.
- Cutting Board recipes were adjusted to the remaining items.
- The REMI stack groups were reworked for the new mods and the removed duplicates.
- Music Disc Maker and TT20 now ship inside the pack files instead of as downloads.
- Complementary Reimagined and Unbound are updated to r5.10 together with Euphoria Patches 1.11.2.

### 👋 Farewells
- Async
- Duplicate food and ingredients: 12 items from Farm & Charm, 24 copies from Create Food and further items from More Delight, Ratatouille, Create Factory, Herbal Brews, Bakery, Rustic Delight, Vinery, Brewery, Fruits Delight, Farmer's Delight and Hybrid Delights
- Wilder Nature's turkey and venison as well as its Blunderbuss and ammunition
- Slippery Copycat from Linear Bearing and the Normal Copycat with slab and stairs from Sim Copycats

### ⚙️ Config Changes
**Server**
- ServerCore: dynamic performance checks are off.
- Wilder Nature: the turkey spawn weight is 0.
- Create Radar: new option, Sable cannon targeting avoids unbreakable blocks (on).

**Client defaults**
- Shaders: the custom settings are shipped again for Complementary Reimagined and Unbound (TAA and vignette off, cloud altitude 348) and Supplemental Patches (no rain above clouds, rain atmosphere on). The Iris config from 1.3.5 is no longer shipped, so your own shader choice stays.
- Particle Rain: particle amount 750 (was 1500), storm density 1.2 (was 1.5) and quieter rain.
- Particle Core: maximum particles per sheet 8192 (was 16384).
- Subtle Effects: fewer mushroom spores, pollen and ambient particles.
- SeeU: maximum render distance 4272 blocks (was 8192), animation distance 2032 and name tags off.
- Antique Atlas: chunk tick limit 20 (was 100).
- Lightspeed: the startup time is shown and startup recommendations are off.

**New options from updated mods**
- TT20: acceleration for the warden, shrieker, invulnerability frames and item cooldowns, all on.
- Create Hypertube: tube visual effects (on).
- Create Aeronautics: hot air rendering inside balloons (on).
- Immersive Melodies: opening the menu no longer requires sneaking.

**New configs**
- Starcatcher, Brewin' And Chewin', Hands-On Delight, Iron's Arms 'n Artifice, Youkai's Feasts, Create: Western Pump and More Culling.

### 📦 Mod Shelf
39 mods were updated.

- **Architectury:** `13.0.11` → `13.0.12`
- **CC: Tweaked:** `1.121.0` → `1.122.0`
- **Cinematic Respawn:** `1.4.3` → `1.5.0`
- **Collective:** `8.86` → `8.87`
- **Complementary Reimagined:** `r5.9.3` → `r5.10`
- **Complementary Unbound:** `r5.9.3` → `r5.10`
- **Continuity:** `3.0.11` → `3.0.12`
- **Create Aeronautics:** `1.3.2` → `1.3.3`
- **Create Aeronautics: Encased Fluid Pipes:** `1.0.7` → `1.0.8`
- **Create Aeronautics: Throwable Rope Connector:** `0.4.3` → `0.5.0`
- **Create Encased:** `1.10.1` → `1.10.1-fix1`
- **Create Flight Control:** `0.8.3` → `0.8.5`
- **Create Hypertube:** `0.6.0` → `0.6.1`
- **Create Radar:** `5.0.3` → `5.1.1`
- **Create: Coasters Simulated:** `0.1.5` → `0.1.6`
- **Euphoria Patcher:** `1.10.5` → `1.11.2`
- **Fancy World Animations:** `1.3.7` → `1.3.7-patch.2`
- **Friends & Foes:** `5.0.4` → `5.0.5`
- **Immersive Melodies:** `0.8.2` → `0.8.4`
- **Just Enough Items:** `19.70.0.469` → `19.71.0.470`
- **Kerria:** `1.3.2` → `1.4.0`
- **Kotlin for Forge:** `5.12.0` → `5.13.0`
- **Lightspeed:** `2.0.5+hotfix` → `2.0.6hotfix`
- **Modonomicon:** `1.123.0` → `1.123.1`
- **Optimized Block Entities:** `1.2.1-patch.1` → `1.2.13`
- **Particle Rain:** `4.0.3` → `4.0.4`
- **Raise Sound Limit Simplified:** `1.1.17` → `1.1.18`
- **REMI:** `4.8.4` → `4.9.0`
- **Right Click Harvest:** `4.7.0` → `4.7.1`
- **Sophisticated Backpacks:** `3.26.21.2249` → `3.26.22.2257`
- **Sophisticated Core:** `1.5.35.2473` → `1.5.39.2489`
- **Sophisticated Inventory Interactions:** `0.1.15.233` → `0.1.16.239`
- **Sophisticated Storage:** `1.6.18.2229` → `1.6.20.2239`
- **Spelunkery:** `0.4.4` → `0.4.5`
- **Structure Layout Optimizer:** `1.0.12` → `1.0.13`
- **Subtle Effects:** `1.15.2` → `1.15.3`
- **SuperMartijn642's Core Lib:** `1.1.26a` → `1.1.26b`
- **Supplementaries:** `4.1.1` → `4.1.3`
- **TT20:** `0.8.5` → `0.9.2`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.3.5 (2026-11-14)

> ⚠️ **Important:** Every Compat is removed in this update, together with Stone Zone, Gems Realm, Better Fishing, Enchanted Fishing Line and Polytone. Blocks and items added by these mods will disappear from existing worlds. Please back up your worlds before updating.

*A patch that takes Every Compat out again after it caused serious problems, and brings a few helpful newcomers.*

### 🛠️ Fixed
- Several Cutting Board recipes were fighting over the same ingredient (potato, beef, bread, chorus fruit, tropical fish, mushrooms and paprika). Create Food's versions now need an axe, More Delight's diced potatoes need a shovel, and the knife stays with the other mods' recipes.

### 🎁 New Arrivals
- Afterburner: rendering, lighting and memory optimizations
- Async: entity multi-threading
- Tooltips Improved: long tooltips wrap and scroll, with exact durability and equipment comparison
- 0Pack2Reload: skips resource pack reloads when nothing really changed
- Fancy World Animations 1.3.7 is back

### 🔧 Under the Hood
- Every Compat caused serious problems, so it is gone again, along with its sibling mods Stone Zone and Gems Realm.
- The REMI stack groups and the configs of mods that are no longer in the pack were cleaned out.
- The download is much smaller: about 49 MB instead of 121 MB, because leftover caches and data are no longer included.
- Async is still an alpha release. If mobs behave oddly, please let us know.

### 👋 Farewells
- Every Compat, Stone Zone and Gems Realm
- Better Fishing and Enchanted Fishing Line
- Polytone
- GPUTape

### ⚙️ Config Changes
**Client defaults**
- Iris: new default config, shaders are on with Complementary Reimagined + Euphoria Patches and the shadow distance is 32.
- Complementary Reimagined and Supplemental Patches: the custom settings from 1.3.4 (TAA and vignette off, cloud altitude 348, rain tweaks) are no longer shipped.
- NeoForge: the early loading window control is off.
- Resource pack load order: Just 3D Potions 1.2 is included, and the Drigo 3D Lantern's x Punchy entry matches its file name again.

**New configs**
- Afterburner: all optimizations are on.
- Tooltips Improved: tooltips wrap at the cursor, durability shows when an item is damaged and equipment comparison is always on.

**New options from updated mods**
- Subtle Effects: bubbles on decorated pots are on, shrieker rotation can be switched off.
- Supplementaries: new options for 2D flags, the redstone lantern and the new enchantments Whimsy and Carousel, plus a mud ball effect for Environmental.

### 📦 Mod Shelf
3 mods were updated.

- **REMI:** `4.8.2` → `4.8.4`
- **Subtle Effects:** `1.15.1` → `1.15.2`
- **Supplementaries:** `4.0.2` → `4.1.1`

## 1.3.4 (2026-11-13)

*A small patch for the version number and a few shader defaults.*

### 🛠️ Fixed
- The update check reported 1.3.1 in 1.3.2 and 1.3.3. It shows the correct version again.
- Extra Quests slipped into 1.3.3 by mistake. It is removed again.

### ⚙️ Config Changes
**Client defaults**
- Create JEI Compat: new setting, the page arrows on multi-page assembly recipes are off.
- Complementary Reimagined: TAA and vignette are off, cloud altitude is 348.
- Supplemental Patches: no rain above clouds, rain atmosphere is on.

## 1.3.3 (2026-11-13)

*A small patch with a few updates and one familiar face.*

### 🎁 New Arrivals
- Extra Quests 2.0.1

### ⚙️ Config Changes
- No config changes in this version.

### 📦 Mod Shelf
3 mods were updated.

- **Continuity:** `3.0.10` → `3.0.11`
- **Entity Culling:** `1.12.0` → `1.12.1`
- **Just Enough Items:** `19.64.0.455` → `19.70.0.469`

## 1.3.2 (2026-11-13)

*A quick patch that brings the recipe viewer back.*

### 🎁 New Arrivals
- Create JEI Compat

### 🔧 Under the Hood
- Just Enough Items 19.64.0.455 and JEI Optimizer 1.2.2 are back. EMI stays.
- TooManyRecipeViewers, added in 1.3.0, is gone again.

### 👋 Farewells
- TooManyRecipeViewers

### ⚙️ Config Changes
- No config changes in this version.

## 1.3.1 (2026-11-13)

*A tiny patch to tidy up an export slip.*

### 🛠️ Fixed
- More Quest Types slipped into 1.3.0 by mistake. It is removed again.

### ⚙️ Config Changes
- No config changes in this version.

## 1.3.0: Grain & Grit (2026-11-13)

> ⚠️ **Important:** Pipes n Physics was removed in this update, along with several other mods. Pipes built with it and the blocks and items of the other removed mods will disappear from existing worlds. Please back up your worlds before updating. FTB Quests, FTB Teams, FTB Library, FTB XMod Compat, Certain Questing Additions and Extra Quests must be updated to their latest versions: FTB Quests 2101.1.38, FTB Teams 2101.1.12, FTB Library 2101.1.39, FTB XMod Compat 21.1.14 and Certain Questing Additions 1.2.0.5. If you manage your own mods or run a server, update all of them together.

*Ahoy, Farbounders! Every kind of wood and stone now fits together, the recipe viewer got a new engine and a few old companions waved goodbye. Pack your bags and bring home something to build with.*

### ⛵ Setting Sail
- **Every Compat, Stone Zone and Gems Realm.** Wood, stone and gem blocks from your mods now come in matching variants, so more of what you find fits into your builds.
- **Pipes n Physics is gone.** The mod left the pack. See the note above before you update.
- **A new recipe viewer engine.** Just Enough Items and JEI Optimizer are out. TooManyRecipeViewers brings JEI plugin support to EMI.
- **Smarter key bindings.** The key binding script was rebuilt, one file per mod, so a change only touches the mods it concerns instead of resetting everything. Create's rotate menu is now on R.
- **Fishing and homemaking.** Better Fishing, Enchanted Fishing Line, Chopper's Delight, Sooty Chimneys and Music Disc Maker join the pack.
- **Safer backpacks.** Other players can no longer open your backpack by default.
- **Create Aeronautics updates.** Physics Gantry 1.2.1 and Toolgun 0.3.9, plus Punchy 3.2 and Punchy Moves 1.0.9.

### 🎁 New Arrivals
- Every Compat, Stone Zone and Gems Realm
- Better Fishing, Enchanted Fishing Line, Chopper's Delight, Sooty Chimneys and Music Disc Maker
- TooManyRecipeViewers
- New resource pack: Just 3D Potions 1.2

### 🔧 Under the Hood
- The key binding script now has one file per mod and its own version number per mod. Only mods whose version was raised are re-applied to players, and your own changes are left alone otherwise.
- Duplicate items were cleaned up further: steel, bronze and platinum parts, copper nuggets, coal dust and some copycat blocks now have a single winner.
- Brick bridges from Stone Zone for Better End, Better Nether, Biomes We've Gone and Vanilla Backport are blocked because they render without textures.
- Petrolpark, Sophisticated Core and Sophisticated Backpacks Create Integration no longer require JEI.
- The quest mods need to be on their latest versions: FTB Quests 2101.1.38, FTB Teams 2101.1.12, FTB Library 2101.1.39, FTB XMod Compat 21.1.14, Certain Questing Additions 1.2.0.5 and Extra Quests.

### 👋 Farewells
- Pipes n Physics, Ballast and The Lead Age
- Just Enough Items, JEI Optimizer, AeroPropBlur, Fancy World Animations, More Culling and OptiCore

### ⚙️ Config Changes
**Server**
- Sophisticated Backpacks: opening other players' backpacks is off.
- Sophisticated Storage: new Wood Tank settings with a capacity of 8000 and one upgrade slot.
- Toolgun: new survival magnetic gun force settings and optional block limits for capturing containers.
- FTB Teams: new party size setting, set to 0.
- Item Obliterator: more duplicate metals, nuggets and parts are blocked, as listed above.

**Client defaults**
- Bad Optimizations: particle manager optimization and entity renderer caching are off.
- Flerovium: entity back face culling and terrain particle reduction are off.
- Async Particles: new sky light simplification and particle storm options.
- Create: Extra Casing: the startup message is off.
- Create keybind: rotate menu on R.

**Resource packs**
- Added: Just 3D Potions 1.2.

### 📦 Mod Shelf
45 mods were updated.

- **Apple Wood Rebarked:** `1.2.2` → `1.2.3`
- **BCLib:** `21.0.28` → `21.0.29`
- **Battle Music:** `1.2.2` → `1.2.3`
- **Climbable Ropes:** `2.2.0` → `2.2.2`
- **Collective:** `8.81` → `8.86`
- **Continuity:** `3.0.9` → `3.0.10`
- **Copycats:** `3.0.9` → `3.0.11`
- **Create Aeronautics Physics Gantry:** `1.1.1` → `1.2.1`
- **Create Aeronautics: Toolgun:** `0.3.8` → `0.3.9`
- **Create Encased:** `1.10.0-fix1` → `1.10.1`
- **Create Nuclear:** `2.0.0` → `2.0.1`
- **CreativeCore:** `2.13.52` → `2.13.54`
- **EMF Compat: Core:** `2.3.2` → `2.4.0`
- **EMF Compat: Create:** `2.1.0` → `2.1.1`
- **EMF Compat: Exposure:** `1.0.0` → `1.0.1`
- **EMF Compat: Gliders:** `2.0.0` → `2.0.1`
- **EMF Compat: Supplementaries:** `1.1.1` → `1.1.2`
- **EMF Compat: WATUT:** `1.0.0` → `1.1.0`
- **Enhanced Boss Bars:** `1.1.2` → `1.1.3`
- **Enhanced Celestials 2: Core:** `2.0.3.3` → `2.0.3.4`
- **Enhanced Celestials 2: Default Lunar Events:** `2.0.1.3` → `2.0.1.4`
- **Enhanced Celestials 2: Shaders:** `2.0.0.3` → `2.0.0.4`
- **Entity Culling:** `1.11.3` → `1.12.0`
- **Envelope:** `0.8.1` → `0.8.2`
- **Exposure:** `1.9.19` → `1.9.21`
- **FancyMenu:** `3.9.14` → `3.10.0`
- **Immersive Overlays:** `1.8.6` → `1.8.7`
- **LDLib2:** `2.2.45` → `2.2.46.a`
- **Mezz Config:** `0.6.9` → `0.7.1`
- **Moonlight Lib:** `3.8.1` → `3.8.3`
- **Not Enough Recipe Book:** `0.4.3` → `0.6.2`
- **Oh The Trees You'll Grow:** `5.3.5` → `5.3.6`
- **OctoLib:** `0.6.2` → `0.6.3.2`
- **Offgrid:** `1.0.4` → `1.0.6`
- **Polytone:** `5.3.4` → `5.3.8`
- **Punchy:** `3.1b` → `3.2b`
- **Punchy Moves:** `1.0.7` → `1.0.9`
- **REMI:** `4.8.1` → `4.8.2`
- **Random Optimization:** `1.7.6` → `1.7.7`
- **Right Click Harvest:** `4.6.1` → `4.7.0`
- **SeeU:** `0.9.5` → `0.9.6`
- **Sophisticated Backpacks:** `3.26.20` → `3.26.21`
- **Sophisticated Core:** `1.5.28` → `1.5.35`
- **Sophisticated Storage:** `1.6.16` → `1.6.18`
- **WorldWeaver:** `21.0.30` → `21.0.31`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.2.5 (2026-11-06)

*A tidy-up patch after two export slips. Sorry for the mix-up.*

### 🛠️ Fixed
- The KubeJS scripts were missing from 1.2.4. They are back, so recipes, key bindings and the other Farbound scripts work again.

### 🔧 Under the Hood
- More Quest Types, added in 1.2.3, is gone again.
- The Punchy Moves key bindings from 1.2.3 stay: camera settings on Arrow Up, emote wheel on Arrow Down, own camera on Arrow Right and orbit camera on Arrow Left.

### 👋 Farewells
- More Quest Types

### ⚙️ Config Changes
- KubeJS scripts are shipped with the pack again.
- Iris, Punchy and Punchy Moves stay as defaults, as in 1.2.4.

## 1.2.4 (2026-11-06)

*A quiet patch that gives your own settings back to you.*

### 🔧 Under the Hood
- The Iris, Punchy and Punchy Moves settings are shipped as defaults again. They are only copied on a fresh install and no longer overwrite what you set yourself.
- No mod changes in this version.

### ⚙️ Config Changes
- Iris, Punchy and Punchy Moves: moved back from pack files to defaults.

## 1.2.3 (2026-11-06)

*A small patch with camera keys and a few updates.*

### 🎁 New Arrivals
- More Quest Types

### 🔧 Under the Hood
- Punchy Moves has default key bindings now: camera settings on Arrow Up, emote wheel on Arrow Down, own camera on Arrow Right and orbit camera on Arrow Left. Its other keys stay unbound. Your key bindings are set to the Farbound defaults once more after updating.

### ⚙️ Config Changes
- Iris: the preset with Complementary Reimagined and Euphoria Patches is shipped as a pack file. It can reset your shader choice once.
- Key bindings: the one-time apply marker was raised so everyone gets the new Punchy Moves keys.

### 📦 Mod Shelf
2 mods were updated.

- **Punchy Moves:** `1.0.6-hotfix` → `1.0.7`
- **Reflex AntiLag:** `1.1.5` → `1.1.6`

## 1.2.2 (2026-11-05)

*A small patch for Punchy and a tidier menu.*

### 🛠️ Fixed
- The Punchy and Punchy Moves settings are now shipped as pack files, so existing installs receive them too.

### ⚙️ Config Changes
- Punchy: new key binding "Map Look" on G, plus the shipped Punchy and Punchy Moves settings.
- FancyMenu: the customization overlay is hidden.
- No mod changes in this version.

## 1.2.1 (2026-11-05)

*A quick patch to get the scripts back on board, again.*

### 🛠️ Fixed
- The KubeJS scripts were missing from 1.2.0, so custom recipes and key bindings did not load. They are back.

### 🔧 Under the Hood
- Added recipes for recycling copycats and compacting honeycomb.
- Updated the glider upgrade recipes.
- No mod changes in this version.

### ⚙️ Config Changes
- KubeJS scripts are shipped with the pack again.

## 1.2.0: Hearth & Hull (2026-11-05)

> ⚠️ **Important:** Several mods were removed in this update, among them Construction Wand and Scribble. Their items will disappear from existing worlds. Please back up your worlds before updating.

*Ahoy, Farbounders! Thirty-three new quests, more Create in the kitchen and the workshop, and a download that is half the size. Time to set sail and come home with a story or two.*

### ⛵ Setting Sail
- **33 new quests.** New stops for your journey, from the kitchen to the shipyard. Seven quests of the retired organ questline are gone.
- **Ratatouille.** More Create-style cooking for the home kitchen.
- **Create: Extra Casing and Simulated Copycats.** More blocks to build vessels and bases with.
- **Create Aeronautics updates.** Toolgun 0.3.8, Transmission & Linkage 0.2.9 and Physics Gantry 1.1.1.
- **Punchy 3.1 and Punchy Moves.** New camera options for ladders, fences, elytra and bows, off by default.
- **Trash Cans and Copper Overthrow.** Two new additions for your base.
- **Half the download.** The pack shrank from about 82 MB to 41 MB.
- **Longer days.** A day now lasts 30 minutes.

### 🎁 New Arrivals
- Ratatouille, Create: Extra Casing, Aeronautics: Simulated Copycats, Create More: Parallel Pipes and Create: Advanced Optimization
- Punchy Moves, Trash Cans, Copper Overthrow, Scholar and Offgrid
- Bobber Detector, OptiCore, Flerovium, ThreatenGL and fuck Sable

### 🔧 Under the Hood
- Sophisticated Storage jumped from 1.6.10 to 1.6.16 and Sophisticated Core from 1.5.19 to 1.5.28.
- Reworked quest chapters: Anchors Aweigh, Clockwork, Grand Designs, Kitchen Confidential, More Chests Moooore, Off Duty, Skyward, Survival Kit and Where It Begins.
- Slimmed down the default files, which cut most of the download size.
- Removed the FancyMenu changelog text.

### 👋 Farewells
- Async, Animated Hearts, Construction Wand and Scribble
- Not Enough Animations with its EMF compat, Effect Descriptions and Sophisticated GUI

### ⚙️ Config Changes
**Server**
- Better Days: day length is set in minutes now, 30 per day (was a 20 minute ratio).
- Collective: commands from Serilum mods ask for confirmation first.
- Amendments: held containers can be picked up with the offhand, with a pickup sound and extra particles.
- Item Obliterator: the Energy and Ultimate Trash Cans are blocked.
- Submarine hull: added Copper Overthrow lanterns.

**Client defaults**
- Flywheel: light smoothness is Tri-Linear (was Smooth).
- Sodium Dynamic Lights: block entities no longer glow.
- Pipes n Physics: fluid surface resolution is 16 (was 64) and the Flywheel tank visual is off.
- Subtle Effects: some effects only appear in matching habitat biomes.
- Dungeon Config: the title screen button is off.
- Particle Rain: new config layout, density settings were renamed.

**Resource packs**
- Added: Fluid & Foolish 1.0.1 and HyperPunchy 2.8.
- Removed: Bray's Zombie Overhaul, Drodi's Blazes, Drodi's Illagers and the Fresh Animations player pack.

### 📦 Mod Shelf
32 mods were updated.

- **Almanac:** `1.26.10.3` → `1.26.11.1`
- **Amendments:** `2.2.4` → `2.2.7`
- **Balm:** `21.0.66` → `21.0.67`
- **CC: Tweaked:** `1.120.2` → `1.121.0`
- **Collective:** `8.68` → `8.81`
- **Colorwheel:** `1.3.0` → `1.3.2`
- **Create Aeronautics Physics Gantry:** `1.1.0` → `1.1.1`
- **Create Aeronautics: Toolgun:** `0.3.6` → `0.3.8`
- **Create Aeronautics: Transmission & Linkage:** `0.2.8` → `0.2.9`
- **CreativeCore:** `2.13.51` → `2.13.52`
- **Data Anchor:** `2.0.0.17` → `2.0.0.18`
- **Entity Texture Features:** `7.2.6` → `7.2.7`
- **Fancy World Animations:** `1.2.31` → `1.3.4`
- **Icy's Better Horses:** `2.1.7` → `2.1.8`
- **Immersive Melodies:** `0.8.0` → `0.8.2`
- **IrisSearch:** `1.8.3` → `1.8.4`
- **Ixeris:** `4.6.10` → `4.6.11`
- **KubeJS:** `2101.7.2-build.377` → `2101.7.2-build.381`
- **LetMeDespawn:** `1.26.10.2` → `1.26.11.1`
- **LowDragLib2:** `2.2.44` → `2.2.45`
- **Modonomicon:** `1.121.0` → `1.123.0`
- **Moonlight Lib:** `3.7.2` → `3.8.1`
- **More Culling:** `1.0.10` → `1.0.11`
- **Optimized Block Entities:** `1.2.0` → `1.2.1-patch.1`
- **Particle Rain:** `4.0.2` → `4.0.3`
- **Punchy:** `3.0` → `3.1b`
- **Reflex AntiLag:** `1.1.3` → `1.1.5`
- **Sophisticated Backpacks:** `3.26.17` → `3.26.20`
- **Sophisticated Core:** `1.5.19` → `1.5.28`
- **Sophisticated Storage:** `1.6.10` → `1.6.16`
- **Sophisticated Storage In Motion:** `0.10.36` → `0.10.38`
- **SuperMartijn642's Core Lib:** `1.1.26` → `1.1.26a`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.1.1fix4 (2026-10-30)

*A quick patch to bring the scripts back on board.*

### 🛠️ Fixed
- The KubeJS scripts were missing from 1.1.1fix3. They are included again, so recipes, key bindings and the other Farbound scripts work as intended.
- Shaders start switched on again for new installs, as they did before 1.1.1fix3.

### ⚙️ Config Changes
- KubeJS scripts are shipped with the pack again.
- Iris: the preset with Complementary Reimagined and Euphoria Patches is shipped again.

## 1.1.1fix3 (2026-10-29)

*A small patch for a lighter first start.*

### 🔧 Under the Hood
- Shaders no longer start switched on for new installs. You can still turn on Complementary Reimagined with Euphoria Patches in the video settings.
- No mod changes in this version.

### ⚙️ Config Changes
- Iris: the preset that enabled shaders by default is no longer shipped.
- Distant Horizons: the shipped config is gone again, so it falls back to its own defaults.

## 1.1.1fix2 (2026-10-29)

*Another small step to keep things steady.*

### 🛠️ Fixed
- Rolled back Player Animation Library to 1.1.6.
- Removed an obsolete glider script left over from older installs. Glider slot tags are now handled in one place.

### ⚙️ Config Changes
- No config changes in this version.

### 📦 Mod Shelf
**Downgraded**
- **Player Animation Library:** `2.0.4` → `1.1.6`

## 1.1.1fix (2026-10-29)

*A quick patch to get your key bindings and Distant Horizons settings in order.*

### 🛠️ Fixed
- Old key binding scripts from earlier versions could fight with the new defaults. They are cleared now, and the Farbound key bindings apply once more after this update.
- The Distant Horizons config was missing from 1.1.1. It is back.

### ⚙️ Config Changes
- Distant Horizons: generator plan is Surface Then Chunks (was disabled) and the low memory warning on startup is off.
- Key bindings: the one-time apply marker was raised so everyone gets the latest defaults.

## 1.1.1: Eyes on the Horizon (2026-10-29)

> ⚠️ **Important:** Several content mods were removed in this update. Their items and blocks will disappear from existing worlds. Please back up your worlds before updating. Your key bindings are also set to the new Farbound defaults once after updating.

*Ahoy, Farbounders! Radar sees further, the pack carries fewer extras, and your update notes now show up in game. Time to scan the skies and head out.*

### ⛵ Setting Sail
- **Create: Radar 5.0.** A big step up: Sable ships show up as silhouettes on the radar, there is a new targeting computer for cannon auto-fire, chaff, and volume sliders for the radar sounds.
- **Update notes in game.** Modpack Update Checker tells you when a new version is out and shows what changed.
- **One home for key bindings.** Vehicles, horses, voice chat, pings and more now follow a single set of Farbound defaults.
- **Leaner pack.** Sixteen mods are gone, among them Async Particles, Chunky, BBE and Create: Copper and Zinc.
- **Smoother servers.** ServerCore is now switched on with a lower monster cap.
- **Fresh looks for mobs.** New resource packs for zombies, illagers and blazes.
- **Icy's Better Horses 2.1.7.** Horses can plough, take a "wander" dismount command and show ability banners.

### 🎁 New Arrivals
- Just Enough Items with JEI Optimizer and IrisSearch
- Modpack Update Checker, Raise Sound Limit Simplified, Cubes Without Borders, Nowheel and Reflex AntiLag
- Battle Music, Animated Hearts, Corn Expansion, Create Furnace Lava Adapter and Simply Create Model
- Optimized Block Entities is back
- New resource packs: Bray's Zombie Overhaul 1.5, Drodi's Blazes 1.4.1, Drodi's Illagers 5.3.2 and Fresh Weapons and Tools Compat

### 🔧 Under the Hood
- Enhanced Celestials 2 now runs on its Core module instead of Default Lunar Events.
- Reworked the REMI stack groups, about 100 files fewer than before.
- Five quests that belonged to removed mods are gone, six chapters were adjusted and Corner Cafe is now Cafe Corner.
- Update notes now come from Modpack Update Checker instead of the FancyMenu screen.

### 👋 Farewells
- Async Particles, BBE, Chunky, Dynamic Sound Culling, Particle Interactions, Chunk Activity Tracker, Does It Tick and SSRD
- Create: Copper and Zinc (its Asurine and Veridium recipes stay), Molten Metals, Pipe Organs, Visual Workbench, Peaceful Moon 2, In Control and Supplemental Patches
- Sable Photomancy

### ⚙️ Config Changes
**Server**
- ServerCore is now active: villager lobotomizing and dynamic performance checks are on, the monster cap is 50 (was 70), and Friends & Foes Glares and Rascals have their own caps. This also clears the config warning about Glares.

**Client defaults**
- Sodium Extra: cloud height override is on at 319, system and tutorial toasts are off.
- VanillaBackport: falling leaves and the sheep wool undercoat are off.
- Soft Imprints: imprint model contact is off.
- Punchy: new camera animations option, on by default.
- Distant Horizons: the config file was dropped in this version and returns in 1.1.1fix.

**New options from updated mods**
- Create Radar: targeting computer, chaff, Sable silhouette and radar sound settings.
- Amendments: pets follow teleports, bubble columns pass through grates.
- Icy's Better Horses: ploughing, dismount command, radial style and ability banners.
- Foundation: attribute icons. Sophisticated Inventory Interactions: sort button offset for the decoration table.
- Collective: the mob drop loop setting is gone.

**Resource packs**
- Added: Bray's Zombie Overhaul 1.5, Drodi's Blazes, Drodi's Illagers 5.3.2, Fresh Weapons and Tools Compat.
- Removed: Fresh Animations with its extensions and compat packs, Beautiful Enchanted Books, the Create Simple Storage packs, Vocal Villagers and the Fresh Flower Pots packs.

### 📦 Mod Shelf
37 mods were updated.

- **Amendments:** `2.2.0` → `2.2.4`
- **Better End:** `21.0.38` → `21.0.39`
- **Better Nether:** `21.0.29` → `21.0.30`
- **C2ME:** `0.4.0-alpha.0.123` → `0.4.0-alpha.0.124`
- **Cinematic Respawn:** `1.4.1` → `1.4.3`
- **Collective:** `8.62` → `8.68`
- **Create Encased:** `1.10.0` → `1.10.0-fix1`
- **Create Flight Control:** `0.7.7` → `0.8.3`
- **Create Lazy Tick:** `2.7.31-6.0.10` → `2.7.33-6.0.10`
- **Create Radar:** `0.4.9.4` → `5.0.3`
- **Enhanced Celestials 2:** Default Lunar Events `2.0.1.3` → Core `2.0.3.3`
- **Envelope:** `0.8.0` → `0.8.1`
- **ExtraLib:** `3.2.2` → `3.3.1`
- **Friends & Foes:** `5.0.3` → `5.0.4`
- **Fzzy Config:** `0.7.7` → `0.7.7+fix1`
- **Hexalia:** `1.3.8.1` → `1.3.8.2`
- **Icy's Better Horses:** `2.1.4` → `2.1.7`
- **LDLib2:** `2.2.42` → `2.2.44`
- **ModernFix:** `5.27.26` → `5.27.27`
- **Modonomicon:** `1.120.7` → `1.121.0`
- **Nature's Spirit:** `2.3.1` → `2.3.2`
- **Platform:** `1.4` → `1.4.2`
- **Player Animation Library:** `1.1.6` → `2.0.4`
- **Polytone:** `5.2.0` → `5.3.4`
- **Punchy:** `2.8g` → `3.0`
- **Puzzles Lib:** `21.1.65` → `21.1.66`
- **Random Optimization:** `1.7.5` → `1.7.6`
- **REMI:** `4.7.12` → `4.8.1`
- **Sodium Extra:** `0.9.4` → `0.9.5`
- **Sophisticated Backpacks:** `3.26.14` → `3.26.17`
- **Sophisticated Core:** `1.5.17` → `1.5.19`
- **Sophisticated Inventory Interactions:** `0.1.14` → `0.1.15`
- **Sophisticated Storage:** `1.6.8` → `1.6.10`
- **SuperMartijn642's Core Lib:** `1.1.25` → `1.1.26`
- **The Lead Age:** `1.2.0` → `1.2.1`
- **VanillaBackport:** `1.2` → `1.2.2`
- **WorldWeaver:** `21.0.29` → `21.0.30`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.1.0fix (2026-10-22)

*A quick patch to keep your airships where you parked them.*

### 🛠️ Fixed
- Rolled back Create Deep Seas to 3.3.0. The newer 3.4.4 made airships take off and fly away on their own.

### 📦 Mod Shelf
**Downgraded**
- **Create Deep Seas:** `3.4.4` → `3.3.0`

## 1.1.0: Tracks & Tides (2026-10-22)

> ⚠️ **Important:** Several content mods were removed in this update. Their items and blocks will disappear from existing worlds. Please back up your worlds before updating.

*Ahoy, Farbounders! Rails now run through the world, the quests have a fresh start, and the pack wakes up 10 to 30 seconds faster. Time to head out and come back with a few stories.*

### ⛵ Setting Sail
- **Quests, rebuilt from the ground up.** Every questline got a fresh start.
- **Changelogs in game.** Read what changed without leaving the game.
- **Create: Steam 'n' Rails.** Trains and railways are now part of the pack.
- **Vanilla Backport update.** More of modern Minecraft, including features from the Copper Age and Mounts of Mayhem drops and a few from Wilderness Bound.
- **Tom's Simple Storage.** Connect your chests and reach everything from one place.
- **Renewable Copper and Zinc.** Create: Copper and Zinc can be produced again and again, so you never run dry.
- **Hybrid Birds.** Birds now take to the air and fly around the world.
- **Faster loading.** Startup is 10 to 30 seconds shorter, depending on your system.
- **Leaner pack.** The Kaleidoscope mods and SimpleHats are gone.
- **Distant Horizons is optional.** Enable it in the options (restart required). Loading screens can take up to 60 seconds longer with it.
- **New resource packs.** Create Ultra, Metals Ultra and Stained Glass Ultra.

### 🎁 New Arrivals
- Create: Steam 'n' Rails, Create: Copper and Zinc, Create Contraption Terminals and Create Aeronautics Physics Gantry
- Tom's Simple Storage, Hybrid Birds, Hybrid Delights, Magic Vibe Decorations, Let's Do Smoker and Better Than Mending
- Apple Wood Rebarked is back
- Performance mods: Async, BBE, Faster Iris Shadow Mapper, Ixeris, Random Optimization and Dynamic Sound Culling

### 🔧 Under the Hood
- Completely reworked the quest system.
- Added the in-game changelog viewer.
- Reduced startup time by 10 to 30 seconds.
- Updated NeoForge to 21.1.264.

### 👋 Farewells
- Kaleidoscope Cookery, Tavern, Nether and End
- Create: Gears and Tavern, Ender's Delight, Spud's Shops, Better Beds, SimpleHats, Grind Enchantments and Field Guide
- Constant Music, Reactive Music, Entity Sound Features, Fancy Entity Renderer, Optimized Block Entities, Smooth Boot, CIT Resewn and Extra Mod Integrations

### 📦 Mod Shelf
50 mods were updated.

- **3d-Skin-Layers:** `1.11.3` → `1.11.4`
- **Accessories:** `1.1.0-beta.53` → `1.1.0-beta.54`
- **Accessories Compatibility Layer:** `0.1.12` → `0.1.13`
- **AdvancedCoreInfo:** `1.4.0` → `1.5.0`
- **AdvancedLootInfo:** `2.4.0` → `2.5.0`
- **Almanac:** `1.5.2` → `1.26.10.3`
- **AmbientSounds:** `6.3.10` → `6.3.11`
- **Amendments:** `2.1.11` → `2.2.0`
- **AsyncParticles:** `21.1.4.7` → `21.1.4.10`
- **BCLib:** `21.0.27` → `21.0.28`
- **Better End:** `21.0.37` → `21.0.38`
- **Better Mods Button:** `21.1.0` → `21.1.1`
- **Better Nether:** `21.0.28` → `21.0.29`
- **Cinematic Respawn:** `1.4.0` → `1.4.1`
- **Climbable Ropes for Create Aeronautics:** `2.1.4` → `2.2.0`
- **Collective:** `8.54` → `8.62`
- **Continuity: NeoForged:** `3.0.0` → `3.0.9`
- **Create Encased:** `1.9.0-ht3` → `1.10.0`
- **Create: Compatible Storage:** `2.13.0` → `2.14.0`
- **Enhanced Boss Bars:** `1.1.1` → `1.1.2`
- **Envelope:** `0.7.5` → `0.8.0`
- **Fallingleaves:** `2.5.1` → `2.6.0`
- **Forgified Fabric API:** `0.116.15+2.3.5` → `0.116.15+2.3.6`
- **Friends & Foes:** `5.0.2` → `5.0.3`
- **Icy's Better Horses:** `2.1.3` → `2.1.4`
- **Immersive Overlays:** `1.8.5` → `1.8.6`
- **Let's Do Bakery:** `2.1.10` → `2.1.11`
- **Let's Do Meadow:** `1.4.9` → `1.4.10`
- **LetMeDespawn:** `1.5.0` → `1.26.10.2`
- **Lightspeed:** `2.0.5` → `2.0.5+hotfix`
- **Nature's Spirit:** `2.2.6` → `2.3.1`
- **oωo:** `0.12.15.5-beta.1` → `0.12.15.6-beta.1`
- **Petrolpark's Library:** `1.5.10` → `1.5.12`
- **Pipe Organs:** `0.8.2` → `0.9.2.1`
- **Platform:** `1.3.3` → `1.4`
- **Polytone:** `5.1.2` → `5.2.0`
- **Punchy:** `2.8f` → `2.8g`
- **Puzzles Lib:** `21.1.64` → `21.1.65`
- **Separate Sable Render Distance:** `1.8.6` → `1.8.7`
- **Sophisticated Backpacks:** `3.26.12` → `3.26.14`
- **Sophisticated Core:** `1.5.13` → `1.5.17`
- **Sophisticated Storage:** `1.6.7` → `1.6.8`
- **Sound Physics Remastered:** `1.5.1` → `1.5.2`
- **Starter Kit:** `8.3` → `9.0`
- **Supplementaries:** `4.0.1` → `4.0.2`
- **The Lead Age:** `1.1.2` → `1.2.0`
- **Vanilla Backport Compat:** `2.2` → `2.3`
- **VanillaBackport:** `1.1.7.10` → `1.2`
- **WaveyCapes:** `1.11.2` → `1.11.3`
- **WorldWeaver:** `21.0.27` → `21.0.29`

*Fair winds and soft landings. See you in the skies!*
*Tim*

## 1.0.4fix3 (2026-10-18)

### Removed
- Removed Carry On and its EMF Compat addon, because it caused severe client lag.

## 1.0.4fix2 (2026-10-17)

### Fixed
- Adjusted the seat config to fix severe lag when sitting on a slab or stair while in a vehicle.

## 1.0.4fix (2026-10-16)

### Added
- Added Create: Ballast, a ballast block that makes balancing Create Aeronautics contraptions easier.
- Enabled Presence Footsteps and Presence Footsteps x Sable for more natural footstep sounds, including on Sable contraptions.

### Removed
- Removed MoreJS.
- Removed Carry On and its EMF Compat addon.
- Removed EMI Loot and EMI Ores.

### Fixed
- Fixed a crash when opening a villager's trade screen on a server. It was caused by a client and server mismatch.
- Fixed a joining error caused by mismatched mod versions.

### 📦 Mod Shelf
15 mods were updated.

- **Collective:** `8.53` → `8.54`
- **EMF Compat: Core:** `2.3.0` → `2.3.2`
- **EMF Compat: Immersive Melodies:** `1.2.0` → `1.2.1`
- **EMF Compat: Supplementaries:** `1.1.0` → `1.1.1`
- **EMF Compat: Take a Seat:** `2.0.0` → `2.0.1`
- **Enhanced Boss Bars:** `1.0.0` → `1.1.1`
- **Field Guide:** `1.21.4` → `1.21.5`
- **Icy's Better Horses:** `2.1.2` → `2.1.3`
- **Let's Do Farm & Charm:** `1.1.28` → `1.1.29`
- **Let's Do Furniture:** `1.1.9` → `1.1.10`
- **Let's Do Vinery:** `1.5.5` → `1.5.6`
- **Lightspeed:** `2.0.3` → `2.0.5`
- **SeeU:** `0.9.1.1` → `0.9.5`
- **Sophisticated Core:** `1.5.12.2400` → `1.5.13.2404`
- **Sophisticated Storage:** `1.6.6.2181` → `1.6.7.2184`

## 1.0.4 (2026-10-15)

### 📦 Mod Shelf
9 mods were updated.

- **AsyncLogger:** `2.2.2` → `2.2.3`
- **Collective:** `8.52` → `8.53`
- **Create Aeronautics: Automated Logistics:** `0.6.2` → `0.7.0`
- **Create Lazy Tick:** `2.7.30-6.0.10` → `2.7.31-6.0.10`
- **Entity Model Features:** `3.3.11` → `3.3.12`
- **Entity Texture Features:** `7.2.5` → `7.2.6`
- **Let's Do Wilder Nature:** `1.1.7` → `1.1.8`
- **Nature's Delight:** `1.13.1` → `1.13.2`
- **Nature's Spirit:** `2.2.5` → `2.2.6`

## 1.0.3 (2026-10-14)

### Added
- New accessory slots for spyglasses, gliders and lanterns.

### Changed
- Goggles and glasses now go into the dedicated glasses and goggles slots.
- Resource pack adjustments: new textures for buttons, sliders and other menu elements, new food and air bubble icons, and a new hotbar.
- The Farbound logo was updated.
- The Create questlines were reordered so the progression follows a logical order.

### 📦 Mod Shelf
49 mods were updated.

- **Amendments:** `2.1.10` → `2.1.11`
- **AsyncParticles:** `21.1.4.6` → `21.1.4.7`
- **BCLib:** `21.0.26` → `21.0.27`
- **Better End:** `21.0.35` → `21.0.37`
- **Better Nether:** `21.0.27` → `21.0.28`
- **C2ME:** `0.4.0-alpha.0.122` → `0.4.0-alpha.0.123`
- **Collective:** `8.42` → `8.52`
- **CorgiLib:** `5.0.0.9` → `5.0.0.10`
- **Create: Gears and Tavern:** `1.1.8` → `1.1.9`
- **CreativeCore:** `2.13.50` → `2.13.51`
- **DragonLib:** `3.0.28` → `3.0.29`
- **Field Guide:** `1.21.2` → `1.21.4`
- **Friends & Foes:** `5.0.1` → `5.0.2`
- **Icy's Better Horses:** `2.1.1` → `2.1.2`
- **ImmediatelyFast:** `1.6.14` → `1.6.15`
- **Kaleidoscope Compat:** `2.9.7-Patch` → `2.9.7-Patch.2`
- **Kaleidoscope Cookery:** `1.5.1` → `1.6.0`
- **Let's Do Alpine Whispers:** `1.0.3` → `1.0.4`
- **Let's Do Bakery:** `2.1.8` → `2.1.10`
- **Let's Do Brewery:** `2.1.12` → `2.1.13`
- **Let's Do Candlelight:** `2.1.14` → `2.1.15`
- **Let's Do Farm & Charm:** `1.1.27` → `1.1.28`
- **Let's Do Furniture:** `1.1.6` → `1.1.9`
- **Let's Do Hearth & Timber:** `1.0.4` → `1.0.5`
- **Let's Do Wilder Nature:** `1.1.6` → `1.1.7`
- **Lightspeed:** `2.0.2` → `2.0.3`
- **Lithostitched:** `1.8.0` → `1.8.1`
- **Moonlight Lib:** `3.7.1` → `3.7.2`
- **Oh The Biomes We've Gone:** `2.6.2` → `2.6.3`
- **Oh The Trees You'll Grow:** `5.3.4` → `5.3.5`
- **Optimized Block Entities:** `1.1.45` → `1.1.52`
- **Particle Rain:** `4.0.1` → `4.0.2`
- **Placebo:** `9.9.3` → `9.9.4`
- **Polytone:** `4.5.3` → `5.1.2`
- **Punchy:** `2.8e` → `2.8f`
- **Puzzles Lib:** `21.1.62` → `21.1.64`
- **Reliable EMI:** `4.7.9` → `4.7.12`
- **Sophisticated Backpacks:** `3.26.9.2195` → `3.26.12.2208`
- **Sophisticated Backpacks Create Integration:** `0.2.2.188` → `0.2.3.194`
- **Sophisticated Core:** `1.5.7.2381` → `1.5.12.2400`
- **Sophisticated Storage:** `1.6.2.2159` → `1.6.6.2181`
- **Sophisticated Storage Create Integration:** `0.1.22.238` → `0.1.23.246`
- **Sophisticated Storage In Motion:** `0.10.35.372` → `0.10.36.381`
- **Subtle Effects:** `1.15.0` → `1.15.1`
- **Supplementaries:** `3.9.9` → `4.0.1`
- **Take a Seat:** `1.0.3` → `1.0.4`
- **VS Sable Hose Connectors:** `0.1.8` → `0.2.2`
- **WorldWeaver:** `21.0.26` → `21.0.27`
- **WunderLib:** `21.0.10` → `21.0.11`

## 1.0.2fix (2026-10-10)

> ⚠️ **Your `options.txt` will be overwritten again by this update.** Back it up first if you want to keep your video settings and other client options.

### Changed
- The default `options.txt` was adjusted again.

## 1.0.2 (2026-10-10)

> ⚠️ **Your `options.txt` will be overwritten again by this update.** Back it up first if you want to keep your video settings and other client options. This time the default keybinds in the file are correct.

### Added
- [Scribble](https://modrinth.com/project/yXAvIk0x)

## 1.0.1 (2026-10-10)

> ⚠️ **Your `options.txt` will be overwritten by this update.** Back it up before updating if you want to keep your video settings, keybinds and other client options, and re-apply them afterwards.

### Added
- [Peaceful Moon 2](https://modrinth.com/project/tasFtZEL)
- [Critters and Companions](https://modrinth.com/project/Yd4wb5wZ)
- [Constant Music](https://modrinth.com/project/tvuSEM6E)
- [Reactive Music](https://modrinth.com/project/Bqnfeesx)
- [Lighty](https://modrinth.com/mod/lighty)

### Changed
- Four quest-related mods were moved out of the main pack into a separate download, because keeping them inside prevented the launcher from applying updates:
  - certain_questing_additions
  - ExtraQuests
  - FTBQuestsOptimizer
  - more_quest_types

### Fixed
- The configs of Advancement Disable Mod were adjusted, so **Keep Some Inventory works again**.

## 1.0.0fix

### Fixed
- Shader packs were only partially included in 1.0.0. The shader pack selection is now complete.

## 1.0.0 (2026-10-09)

First official release of Farbound for Minecraft 1.21.1 on NeoForge.

### Highlights
- **Vehicles of every kind:** walkable airships with Create: Aeronautics, steamships and submarines, trains and land vehicles, and late in the pack, rockets.
- **A world worth crossing:** vast continents, hand-crafted structures in every dimension and living oceans. Structure loot is instanced per player.
- **Engineering without a wall:** a large, curated collection of Create addons covering logistics, diesel, radar, cannons, electronics and nuclear power.
- **A home worth returning to:** cooking, baking, brewing, a tavern, a cheese cellar, furniture, photography and instruments, all automatable with Create.
- **Quests as a travel journal:** a large quest book that guides without gating. Vanilla advancements are replaced by quests that fit the pack.
- **Built to run:** a full optimization stack. Heavy extras like Distant Horizons are optional and ship disabled.

### Pack details
- Create, Create: Aeronautics and Sable as the technical core.
- Custom item stack groups for REMI, built by hand.
- Custom main menu with version check and RAM notice.
- Client and server support.
- Recommended: 8 GB RAM (12 GB with Distant Horizons).

### Known issues
- Shaders (Iris) can cause rendering problems on moving airships. See [[Troubleshooting]].