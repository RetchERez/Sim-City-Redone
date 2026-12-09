# Sim City Expanded

Formerly Sim City Redone (v1.0 to v1.2)

**Version 1.3** · SNES · By RetchERezzed

An expansion for SimCity (USA) that widens the build bar from two columns to three and adds eight new tools: new buildings, new power plants, land shaping and a tile query, while keeping the original simulation, scenarios, gifts, disasters, music and saves

<p align="center"><img src="images/01_title.png" width="384"> <img src="images/03_new_district.png" width="384"></p>
<p align="center"><img src="images/sim_city_expanded.gif" width="512"></p>
<p align="center"><img src="images/12_new_buildings_closeup.png" width="448"></p>

## Download

Get the patch from the [latest release](../../releases/latest); the ZIP contains the IPS patch and README.txt

## New tools

Third column of the build bar, top to bottom:

- **Bus Depot** ($500, 3x3, $100 a year); a bus terminal; cuts traffic by about 40% within 8 tiles and clears heavy jams near it
- **Forest** ($10 a tile); paint natural woods on bare land; hold B and drag
- **Terraform** ($50 a tile); press B on water, land or trees to pick it, then drag to paint it ($10 a tile for trees); shorelines are redrawn
- **Wind Farm** ($250, 1x1); one wind turbine with a turning rotor, 40 power, no pollution; drag to place a row
- **Hospital** ($500, 3x3, $100 a year); raises land value within 8 tiles
- **School** ($300, 3x3, $50 a year); a brown-roof schoolhouse; lowers crime by about 20% within 12 tiles and raises land value a little nearby
- **Gas Power** ($2,000, 3x3); 400 power with light pollution and a flickering blue gas flare
- **Query** (free); click any tile to see its land value, crime and pollution

Also included: **Population & Land Value Increased v1.0**; population counts about 30% higher toward the milestones and land value spreads a little wider, so the 500,000 Megalopolis goal is reachable on most maps

<p align="center"><img src="images/05_query.png" width="384"> <img src="images/04_build_bar_hospital.png" width="384"></p>

## Stats

```
Tool        Cost        Size  Upkeep a year      Effect                           Range
Bus Depot   $500        3x3   $100 Transit Fund  traffic about -40%               8 tiles
Forest      $10 a tile  1x1   none               natural woods on bare land       -
Terraform   $50 a tile  1x1   none               paints water, land or trees      -
Wind Farm   $250        1x1   none               40 power, no pollution           -
Hospital    $500        3x3   $100 Fire Fund     land value +8                    8 tiles
School      $300        3x3   $50 Police Fund    crime about -20%; land value +4  12 / 6 tiles
Gas Power   $2,000      3x3   none               400 power, light pollution       4 tiles
Query       free        -     -                  shows LV, CR and PO of a tile    -
```
For comparison, Police and Fire stations cost $500 and $100 a year each; like them, the Bus Depot, Hospital and School follow their fund's funding level: full effect at 100%, half strength under 50%, no effect at 0%

## Balance

```
Plant       Cost     Power   Per unit   Pollution
Nuclear    $5,000    2,000    $2.50     none (meltdown risk)
Coal       $3,000      700    $4.29     heavy
Gas Power  $2,000      400    $5.00     light
Wind Farm    $250       40    $6.25     none
```
The cleaner the power, the more it costs per unit; Bus Depot and Hospital cost the same as a Police or Fire station, upkeep included, and School is cheaper and weaker than Police

<p align="center"><img src="images/02_scenario_select.png" width="384"> <img src="images/10_scenario_intro.png" width="384"></p>

## Screenshots

<p align="center"><img src="images/06_terraform_brush.png" width="384"> <img src="images/07_wind_farm.png" width="384"></p>
<p align="center"><img src="images/08_forest.png" width="384"> <img src="images/09_save_completed.png" width="384"></p>
<p align="center"><img src="images/11_tokyo_menus_hidden.png" width="384"></p>

## Installation

1. Get your own original ROM: SimCity (USA), headerless, CRC32 `8AEDD3A1` (remove a 512-byte copier header first if it has one)
2. Apply `SimCityExpanded_v1.3.ips` with Floating IPS or Rom Patcher JS
3. Check the patched ROM is CRC32 `07F51473` (1 MB) and play it in any SNES emulator

## Changes

- **v1.3**; Terraform works like a brush (press B on water, land or trees, then drag to paint it); the Hospital is now the game's own hospital building and the only hospitals are the ones you build (residential zones no longer turn into hospitals; zone hospitals already on a map turn back into housing); new buildings land exactly inside the placement brackets like the native ones (they were one tile up and left); the new buildings follow the native auto-bulldoze rule (trees, rubble and shoreline cleared for $1 a tile); the hand cursor shows over the whole third column; the side panel really widens to fit, with the native shadow edge and a full bottom-right corner; fixed garbled graphics on the Practice welcome screen, scenario intros and scenario select (since v1.0); the patch now gives the full 1,048,576-byte ROM in Floating IPS and every other IPS patcher
- **v1.2**; new art for the Hospital, School, Bus Depot and Gas Power plant in the game's own style, built on the original Police station (red cross hospital, brown-roof schoolhouse, white-roof bus terminal with buses at the platform, gas plant with storage tanks and a bigger flickering flare); Bus Depot, Hospital and School now have yearly upkeep ($100 Transit, $100 Fire, $50 Police) and follow their fund's funding level; fixed the tool name under the build bar showing garbled text after the year-end budget
- **v1.1**; Cheetah speed about 25% faster (the simulation runs from FastROM; other speeds and controls unchanged); fixed the third column vanishing after the year-end budget; fixed the flashing "no power" bolt on the new buildings; Wind Farms and Gas Power count as power plants on City Overview and for the advisor; the assessed city value includes the new buildings; the Hospital cross no longer pulses
- **v1.0**; first release

## Good to know

- **Saves**; the native two save slots are kept and old cities load fine; a city with new buildings shows broken tiles if loaded in the unpatched game
- **Menus**; the X button still hides the menus and the new column hides with them; the INFORMATION menu is unchanged
- **Testing**; tested in Mesen; not yet tested on real hardware or flash carts
- No ROMs are included

