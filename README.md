# Sim City Redone

**Version 1.3** · SNES · By RetchERezzed

An expansion for SimCity (USA) that widens the build bar from two columns to three and adds eight new tools: new buildings, new power plants, land shaping and a tile query, while keeping the original simulation, scenarios, gifts, disasters, music and saves

<p align="center"><img src="images/01_title.png" width="384"> <img src="images/g_03_bern_new_district.png" width="384"></p>
<p align="center"><img src="images/g_09_new_buildings_closeup.png" width="512"></p>

## Download

Get the patch from the [latest release](../../releases/latest); the ZIP contains the IPS patch and README.txt

## New tools

Third column of the build bar, top to bottom:

- **Bus Depot** ($500, 3x3, $100 a year); a bus terminal; cuts traffic by about 40% within 8 tiles and clears heavy jams near it
- **Forest** ($10 a tile); paint natural woods on bare land; hold B and drag
- **Terraform** ($50 a tile); dig water into land or fill water with land; shorelines are redrawn to match the river
- **Wind Farm** ($250, 1x1); one wind turbine with a turning rotor, 40 power, no pollution; drag to place a row
- **Hospital** ($500, 3x3, $100 a year); raises land value within 8 tiles
- **School** ($300, 3x3, $50 a year); a brown-roof schoolhouse; lowers crime by about 20% within 12 tiles and raises land value a little nearby
- **Gas Power** ($2,000, 3x3); 400 power with light pollution and a flickering blue gas flare
- **Query** (free); click any tile to see its land value, crime and pollution

Also included: **Population & Land Value Increased v1.0**; population counts about 30% higher toward the milestones and land value spreads a little wider, so the 500,000 Megalopolis goal is reachable on most maps

<p align="center"><img src="images/05_query.png" width="384"> <img src="images/g_04_build_bar.png" width="384"></p>

## Stats

```
Tool        Cost        Size  Upkeep a year      Effect                           Range
Bus Depot   $500        3x3   $100 Transit Fund  traffic about -40%               8 tiles
Forest      $10 a tile  1x1   none               natural woods on bare land       -
Terraform   $50 a tile  1x1   none               water to land or land to water   -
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

<p align="center"><img src="images/02_scenario_select.png" width="384"> <img src="images/g_08_metropolis.png" width="384"></p>

## Screenshots

<p align="center"><img src="images/g_05_detroit_civic_block.png" width="384"> <img src="images/g_06_rio_wind_farm.png" width="384"></p>
<p align="center"><img src="images/g_07_tokyo.png" width="384"></p>

## Installation

1. Get your own original ROM: SimCity (USA), headerless, CRC32 `8AEDD3A1` (remove a 512-byte copier header first if it has one)
2. Apply `SimCityRedone_v1.3.ips` with Floating IPS or Rom Patcher JS
3. Check the patched ROM is CRC32 `6E99F17C` (1 MB) and play it in any SNES emulator

## Changes

- **v1.3**; fixed the patch file: Floating IPS and some other patchers made a short 543,690-byte ROM from the v1.0-v1.2 patches; the v1.3 patch gives the full 1,048,576-byte ROM (CRC32 6E99F17C) in every IPS patcher; the game is the same as v1.2
- **v1.2**; new art for the Hospital, School, Bus Depot and Gas Power plant in the game's own style, built on the original Police station (red cross hospital, brown-roof schoolhouse, white-roof bus terminal with buses at the platform, gas plant with storage tanks and a bigger flickering flare); Bus Depot, Hospital and School now have yearly upkeep ($100 Transit, $100 Fire, $50 Police) and follow their fund's funding level; fixed the tool name under the build bar showing garbled text after the year-end budget
- **v1.1**; Cheetah speed about 25% faster (the simulation runs from FastROM; other speeds and controls unchanged); fixed the third column vanishing after the year-end budget; fixed the flashing "no power" bolt on the new buildings; Wind Farms and Gas Power count as power plants on City Overview and for the advisor; the assessed city value includes the new buildings; the Hospital cross no longer pulses
- **v1.0**; first release

## Good to know

- **Saves**; the native two save slots are kept and old cities load fine; a city with new buildings shows broken tiles if loaded in the unpatched game
- **Menus**; the X button still hides the menus and the new column hides with them; the INFORMATION menu is unchanged
- **Testing**; tested in Mesen; not yet tested on real hardware or flash carts
- No ROMs are included

