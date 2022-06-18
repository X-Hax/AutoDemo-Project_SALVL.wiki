Windy Valley is the biggest change between the AutoDemo and the final game. The AutoDemo included the original level prior to its major overhaul within a couple of months of the final's release.

Below is a list of all the files included for modifying the level for use with the [AutoDemo Windy Valley mod](https://github.com/ItsEasyActually/AutoDemo_WindyValley).

## Level Data
Located in the Project's Levels folder: 
> Levels/Windy Valley

You can find all of the sa1lvl for each act of the level. Please note these are not original to the AutoDemo. These were dumped from our compiled DLL for our mod. This had to be done as several adjustments to the levels UVs were done in code. 

##### Note: Unfortunately, there is a bug affecting some models in Act 3 to have corrupted UVs. It's unclear what is causing this issue, but it is something with the SA Tools.

## Level Textures
Most of the levels PVM files require an additional *_AD at the end of the filename. This was done to alleviate potential issues with other mods being loaded at the same time. Make sure, if you are modifying the files, to add *_AD when testing with the mod in-game. 

##### Example: WINDY01.PVM in the system folder should be renamed WINDY01_AD.PVM in your mod.

File | Description
------------ | -------------
WINDY01.PVM | Act 1 Textures
WINDY02.PVM | Act 2 Textures
WINDY03.PVM | Act 3 Textures
WINDY_BACK.PVM | Act 1 Skybox
WINDY_BACK2.PVM | Act 2 Skybox (Tornado)
WINDY_BACK3.PVM | Act 3 Skybox
OBJ_WINDY.PVM | Windy Valley Object textures
Tornado.pvm | Used for the tornado in Act 1
Debris.pvm | Used for the big bridge in Act 1 and debris in Act 2

##### Note: Tornado.pvm and Debris.pvm are unique to this mod, and they do not require an additional *_AD in their filename

## Object & Camera Layouts
All of the object & camera layouts have an additional *_AD in their filename like the textures do. This is for the same reason as stated above. 
##### Example: SET0200S.BIN is SET0200S_AD.BIN _or_ CAM0200S.BIN is CAM0200S_AD.BIN

File | Description
------------ | -------------
SET0200*.BIN | Act 1 Object Layout
SET0201*.BIN | Act 2 Object Layout
SET0202*.BIN | Act 3 Object Layout
CAM0200*.BIN | Act 1 Camera Layout
CAM0201*.BIN | Act 2 Camera Layout
CAM0202*.BIN | Act 3 Camera Layout

The cameras were made about as usable as we could get them. The camera system in Sonic Adventure is still not well understood, and porting the cameras directly did not work due to the level's build being prior to actual build date of the game's main executable (1ST_READ.BIN).

##### There is an additional bunch of set files with *_Orig in their filename. These are the original object layouts from the AutoDemo itself. The only modifications to them are to correct for the changes in how we coded the objects.

## Lighting Files
These are palette lighting files to offer that little bit of spice to the level and make it feel right at home with the rest of the Dreamcast levels. It's unclear if the level ever had palette light files made prior to it being scrapped, but the files were missing in the AutoDemo. We opted for creating our own instead of using the ones found in the final Dreamcast build to fit better with the level's look.
##### To use Palette lights and get that Dreamcast look back, the [Lantern Engine mod by SonicFreak94](https://github.com/michael-fadely/sadx-dc-lighting) is required. 

File | Description
------------ | -------------
PL20B.BIN | Act 1 Palette Light File.
PL21B.BIN | Act 2 Palette Light File.
PL22B.BIN | Act 3 Palette Light File.
SL20B.BIN | Act 1 Stage Light File.
SL21B.BIN | Act 1 Stage Light File.
SL22B.BIN | Act 1 Stage Light File.

If you want to edit the Palette Light files, a tool created by PkR (PiKeyAr) can be downloaded [here](https://dcmods.unreliable.network/owncloud/data/PiKeyAr/files/PLTool/PLTool.exe). Documentation on how to use it can be found [here](https://dcmods.unreliable.network/owncloud/data/PiKeyAr/files/PLTool/Documentation/).


## Object List
Below is the object list as it is found in the mod and this project repository. For more in-depth information on each object, check out the [Windy Valley Objects](Objects-in-Windy-Valley) page. Alternatively, you can click on the object name below to be taken directly to its entry on the Objects page.

The sa1mdl files for these objects can be found in: 
> Objects/Levels/Windy Valley/ 

Most of the sa1mdl files are directly from the AutoDemo, but a handful are from the compiled DLL. This is due to them being custom created (BRPOLE, WGEAR, WBOLT, etc) or because they had in-code fixes to their models (DOME assets).

Index | Object | Common Name | Notes
------------ | ------------- | ------------- | -------------
00 | RING | Ring
01 | SPRING | Ground Spring
02 | SPRINGB | Air Spring
03 | O AXLPNL | Dash Panel
04 | O IRONB | Swinging Spike Ball
05 | O FeBJG | Falling Spike Ball
06 | O TOGE | Spikes
07 | O EME P | Emerald Shard
08 | O RELEASE | Capsule
09 | O SWITCH | Switch
0A | CMN KUSA | Weed
0B | CMN_DRING | Dash Hoop
0C | O BALOON | Balloon
0D | O ITEMBOX | Item Box
0E | Rocket H | Rocket Platform
0F | Rocket HS | Rocket Platform Closed
10 | Rocket V | Rocket Platform Vertical
11 | Rocket VS | Rocket Platform Vertical Closed
12 | O JPanel | Jump Panel
13 | O Save Point | Checkpoint
14 | WALL | Wall that pushes you
##### The following are all Windy Valley specific objects excluding E SAITO, E HEVY, E LEON, O KAOSE, O ItemBoxAir, C SPHERE, C CYLINDER, C CUBE, and O TIKAL
Index | Object | Common Name | Notes
------------ | ------------- | ------------- | -------------
15 | [TRAMPOL] | Tampoline
16 | B LEAF  
17 | WC WIND
18 | PU WIND | Player-Up Wind
19 | [PROPE1](Objects-in-Windy-Valley#prope1--single-horizontal-propeller-on-wall) | Single Horizontal Propeller on Wall
1A | [PROPE2](Objects-in-Windy-Valley#prope2--single-vertical-propeller-on-wall) | Single Vertical Propeller on Wall
1B | [PROPE3](Objects-in-Windy-Valley#prope3--bar-w-three-blades-on-wall) | Bar w/ Three Blades on Wall
1C | [FLOWER0](Objects-in-Windy-Valley#flower0--white-flowers) | White Flowers
1D | [FLOWER1](Objects-in-Windy-Valley#flower1--yellow-flowers0) | Yellow Flowers
1E | [GREEN0](Objects-in-Windy-Valley#green0--standing-grass) | Standing Gras
1F | [W KI1](Objects-in-Windy-Valley#w-ki1--blowing-tree-sideways) | Blowing Tree (Sideways)
20 | [W KI2](Objects-in-Windy-Valley#w-ki2--blowing-tree-standing) | Blowing Tree (Standing)
21 | [W KUSA1](Objects-in-Windy-Valley#w-kusa1--windy-weed) | Windy Weed
22 | [GRASS1](Objects-in-Windy-Valley#grass1--short-blowing-grass) | Short Blowing Grass
23 | [GRASS2](Objects-in-Windy-Valley#grass2--long-blowing-grass) | Long Blowing Grass
24 | [GRASS3](Objects-in-Windy-Valley#grass3--large-hanging-leaves) | Large Hanging Leaves
25 | [GRASS4](Objects-in-Windy-Valley#grass4--small-hanging-leaves) | Small Hanging Leaves
26 | [LROCK1](Objects-in-Windy-Valley#lrock--large-rock) | Large Rock
27 | [RAFT](Objects-in-Windy-Valley#raft--swappable-floating-platform) | Swappable Floating Platform
28 | [RAFT 2](Objects-in-Windy-Valley#raft-2--smaller-floating-platform) | Smaller Floating Platform
29 | [RAFT 3](Objects-in-Windy-Valley#raft-3--larger-floating-platform) | Larger Floating Platform
2A | [T_RAFT1](Objects-in-Windy-Valley#t_raft1--tiny-floating-platform-tornado) | Tiny Floating Platform (Tornado)
2B | [T_RAFT2](Objects-in-Windy-Valley#t_raft2--large-u-shaped-floating-platform-tornado) | Large U Shaped Floating Platform (Tornado)
2C | [SIRUSI1](Objects-in-Windy-Valley#sirusi1--swinging-arrow-sign) | Swinging Arrow Sign
2D | [SIRSUI2](Objects-in-Windy-Valley#sirusi2--quadruple-blue-arrow-rock-sign) | Quadruple Blue Arrow Rock Sign
2E | [SIRSUI3](Objects-in-Windy-Valley#sirusi3--double-blue-arrow-rock-sign) | Double Blue Arrow Rock Sign
2F | [SIRSUI4](Objects-in-Windy-Valley#sirusi4--single-blue-arrow-rock-sign) | Single Blue Arrow Rock Sign
30 | [SIRSUI5](Objects-in-Windy-Valley#sirusi5--short-up-arrow-sign) | Short Up Arrow Sign
31 | [SIRSUI6](Objects-in-Windy-Valley#sirusi6--tall-up-arrow-sign) | Tall Up Arrow Sign
32 | [SIRUSI7](Objects-in-Windy-Valley#sirusi7--pillar-up-arrow-sign) | Pillar Up Arrow Sign
33 | [SIRSUI8](Objects-in-Windy-Valley#sirusi8--small-sign-bumper) | Small Sign Bumper
34 | [SIRSUI9](Objects-in-Windy-Valley#sirusi9--circle-floor-sign) | Circle Floor Sign
35 | [SIRU 11](Objects-in-Windy-Valley#siru-11--triple-yellow-arrow-sign) | Triple Yellow Arrow Sign
36 | [SIRU 12](Objects-in-Windy-Valley#siru-12--single-yellow-arrow-sign) | Single Yellow Arrow Sign
37 | [SIRU 13](Objects-in-Windy-Valley#siru-13--small-rock-bumper) | Small Rock Bumper
38 | [YAJI 01](Objects-in-Windy-Valley#yaji-01--wooden-arrow-sign) | Wooden Arrow Sign
39 | [POLE 1](Objects-in-Windy-Valley#pole-1--double-broken-checkered-pillars) | Double Broken Checkered Pillars
3A | [POLE 2](Objects-in-Windy-Valley#pole-2--single-broken-checkered-pillar) | Single Broken Checkered Pillar
3B | [W GATE](Objects-in-Windy-Valley#w-gate--w-gate-2--windy-gate--windy-gate-2) | Windy Gate
3C | [W GATE2](Objects-in-Windy-Valley#w-gate--w-gate-2--windy-gate--windy-gate-2) | Windy Gate 2 | (Same as Windy Gate)
3D | [POT01](Objects-in-Windy-Valley#pot01--three-bladed-spinning-fan) | Three Bladed Spinning Fan
3E | [POT02](Objects-in-Windy-Valley#pot02--four-bladed-standing-fan) | Five Bladed Standing Fan
3F | [ROCK 1](Objects-in-Windy-Valley#rock-1--little-rock-oval) | Little Rock (Oval)
40 | [ROCK 2](Objects-in-Windy-Valley#rock-2--small-grey-rock) | Small Grey Rock
41 | [ROCK 3](Objects-in-Windy-Valley#rock-3--small-blue-rock) | Small Blue Rock
42 | [ROCK 5](Objects-in-Windy-Valley#rock-5--smaller-grey-rock) | Smaller Grey Rock
43 | [I DAI 1](Objects-in-Windy-Valley#i-dai-1--small-rock-stand-l-shaped) | Small Rock Stand (L Shaped)
44 | [I DAI 2](Objects-in-Windy-Valley#i-dai-2--medium-rock-stand-l-shaped) | Medium Rock Stand (L Shaped)
45 | [I DAI 3](Objects-in-Windy-Valley#i-dai-3--large-rock-stand-l-shaped) | Large Rock Stand (L Shaped)
46 | [I DAI 4](Objects-in-Windy-Valley#i-dai-4--flat-rock-stand-1-square-shaped) | Flat Rock Stand 1 (Square Shaped)
47 | [I DAI 5](Objects-in-Windy-Valley#i-dai-5--flat-rock-stand-2-square-shaped) | Flat Rock Stand 2 (Square Shaped)
48 | [I DAI 6](Objects-in-Windy-Valley#i-dai-6--angled-rock-stand-1-square-shaped) | Angled Rock Stand 1 (Square Shaped)
49 | [I DAI 7](Objects-in-Windy-Valley#i-dai-7--angled-rock-stand-2-square-shaped) | Angled Rock Stand 2 (Square Shaped)
4A | [I DAI 8](Objects-in-Windy-Valley#i-dai-8--flat-rock-stand-3-square-shaped) | Flat Rock Stand 3 (Square Shaped)
4B | [I DAI 9](Objects-in-Windy-Valley#i-dai-9--angled-rock-stand-3-square-shaped) | Angled Rock Stand 3 (Square Shaped)
4C | [I HAS14](Objects-in-Windy-Valley#i-has14--large-pillar-wplatform) | Large Pillar w/Platform
4D | [I HAS15](Objects-in-Windy-Valley#i-has15--broken-pillar-in-rock) | Broken Pillar in Rock
4E | [I HAS16](Objects-in-Windy-Valley#i-has16--broken-pillar) | Broken Pillar
4F | [I HAS17](Objects-in-Windy-Valley#i-has17--pillar-top-1) | Pillar Top 1
50 | [I HAS18](Objects-in-Windy-Valley#i-has18--pillar-top-2) | Pillar Top 2
51 | [BANEIWA](Objects-in-Windy-Valley#baneiwa--floating-rock-spring) | Floating Rock Spring
52 | [TANPOPO](Objects-in-Windy-Valley#tanpopo--dandelion) | Dandelion
53 | [TAKO W](Objects-in-Windy-Valley#tako-w--woven-platform) | Woven Platform (Not Solid)
54 | [DOME 1](Objects-in-Windy-Valley#dome-1--single-fan-dome) | Single Fan Dome
55 | [DOME 2](Objects-in-Windy-Valley#dome-2--double-fan-dome) | Double Fan Dome
56 | [DOME 3](Objects-in-Windy-Valley#dome-3--triple-fan-dome) | Triple Fan Dome
57 | [PROP 1](Objects-in-Windy-Valley#prop-1--double-bladed-island-on-wall) | Double Bladed Island on Wall
58 | [PROPE A](Objects-in-Windy-Valley#prope-a--single-vertical-fan) | Single Vertical Fan
59 | [PROPE B](Objects-in-Windy-Valley#prope-b--two-horizontal-bars-w-four-fans) | Two Horizontal Bars w/ Four Fans
5A | [PROPE C](Objects-in-Windy-Valley#prope-c--single-horizontal-bar-wfour-fans) | Single Horizontal Bar w/Four Fans
5B | [IWA B](Objects-in-Windy-Valley#iwa-b--small-square-rock) | Small Square Rock
5C | [PINK F](Objects-in-Windy-Valley#pink-f--pink-flowers) | Pink Flowers
5D | [I BOU01](Objects-in-Windy-Valley#i-bou01--rock-pole-standing) | Rock Pole (Standing)
5E | [I BOU02](Objects-in-Windy-Valley#i-bou02--rock-pole-sideways) | Rock Pole (Sideways)
5F | [I HAH01](Objects-in-Windy-Valley#i-hah01--large-broken-ruin) | Large Broken Ruin
60 | [I HAH02](Objects-in-Windy-Valley#i-hah02--medium-broken-ruin) | Medium Broken Ruin
61 | [I HAH03](Objects-in-Windy-Valley#i-hah03--small-broken-ruin) | Small Broken Ruin
62 | [IOIWA01](Objects-in-Windy-Valley#ioiwa01--hilly-rock) | Hilly Rock
63 | [IOIWA02](Objects-in-Windy-Valley#ioiwa02--hilly-rock-flattened) | Hilly Rock (Flattened)
64 | [IOIWA03](Objects-in-Windy-Valley#ioiwa03--hilly-rock-small) | Hilly Rock (Small)
65 | [SARA B1](Objects-in-Windy-Valley#sara-b1--big-rock-plate-1) | Big Rock Plate 1
66 | [SARA B2](Objects-in-Windy-Valley#sara-b2--big-rock-plate-2) | Big Rock Plate 2
67 | [SARA M1](Objects-in-Windy-Valley#sara-m1--medium-rock-plate-1) | Medium Rock Plate 1
68 | [SARA M2](Objects-in-Windy-Valley#sara-m2--medium-rock-plate-2) | Medium Rock Plate 2
69 | [SARA S1](Objects-in-Windy-Valley#sara-s1--small-rock-plate-1) | Small Rock Plate 1
6A | [SARA S2](Objects-in-Windy-Valley#sara-s2--small-rock-plate-2) | Small Rock Plate 2
6B | [TSPRING](Objects-in-Windy-Valley#tspring--spring-on-platform) | Spring on Platform | While this is from the original layout, the model was missing. We created our own.
6C | [LAUCHIN](Objects-in-Windy-Valley#lauchin--flat-spring) | Flat Spring
6D | [S BRIDG](Objects-in-Windy-Valley#s-bridg--bridge) | Bridge
6E | [WELE](Objects-in-Windy-Valley#wele--windy-elevator) | Windy Elevator | This object was originally unused due to being broken. Ours functions correctly.
6F | E SAITO | Rhinotank
70 | E HEVY | Boa-Boa
71 | E LEON | Leon
72 | E E-103 | Enemy E-103
##### This is the end of the original object list. All of the following objects were added by us.
Index | Object | Common Name | Notes
------------ | ------------- | ------------- | -------------
73 | O KAOSE | Chaos Emerald
74 | [I DAI10](Objects-in-Windy-Valley#i-dai10--flat-rock-stand-4-square-shaped) | Flat Rock Stand 4 (Square Shaped) | This was an unused model found in the level.
75 | [I BOU03](Objects-in-Windy-Valley#i-bou03--rock-pole-base) | Rock Pole (Base) | This was an unused model found in the level.
76 | [I HAS19](Objects-in-Windy-Valley#i-has19--pillar-top-3) | Pillar Top 3 | This was an unused model found in the level.
77 | [I HAH04](Objects-in-Windy-Valley#i-hah04--large-hanging-ruins-1) | Large Hanging Ruins 1 | This was an unused model found in the level.
78 | [I HAH05](Objects-in-Windy-Valley#i-hah05--large-hanging-ruins-2) | Large Hanging Ruins 2 | This was an unused model found in the level.
79 | [I HAH06](Objects-in-Windy-Valley#i-hah06--large-hanging-ruins-3) | Large Hanging Ruins 3 | This was an unused model found in the level.
7A | O ItemBoxAir | 
7B | [BRPOLE](Objects-in-Windy-Valley#brpole--bridge-pole) | Bridge Pole | This is a 100% custom object as the level had no usable objects to act as bridge poles.
7C | [WGEAR](Objects-in-Windy-Valley#wgear--windy-gear) | Windy Gear | This is a 100% custom object, unused in our layouts. It is based on the gears seen in Amy's flashback.
7D | [WBOLT](Objects-in-Windy-Valley#wbolt--windy-bolt) | Windy Bolt | This is a 100% custom object, unused in our layouts. It is based on the gears seen in Amy's flashback.
7E | C SPHERE | Solid Sphere
7F | C CYLINDER | Solid Cylinder
80 | C CUBE | Solid Cube
81 | O TIKAL | Tikal Hint