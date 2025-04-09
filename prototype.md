# Umbral Empires - Prototype Planning

## 1. Project Overview

* **Project Name:** Umbral Empires
* **Goal:** Create a single-player reimagining of the Astro Empires space strategy game.
* **Initial Frontend:** Console.Gui

## 2. Development Philosophy & Structure

* **Structure:** Main C# Project Repository with a submodule for the GitHub Wiki.
* **Process:**
    1.  Planning (Current Phase)
    2.  Flesh out Wiki Details
    3.  Define Milestones & Versioning (Each milestone = release)
    4.  Development & Implementation (C#, EF Core Sqlite, xUnit, Design Patterns, SoC)
* **Documentation:**
    * **Main Repo:** Epic README.md, MIT License.
    * **Wiki:** Home page, _Sidebar, _Footer, Changelog, Contributing, MIT License. Link format `[title](link)` (no .md, directory paths preferred). Design documents to be organized (not monolithic).

## 3. Core Game Concept

> Command the stars at your own pace in a single-player reimagining of UmbralEmpires. Build sprawling space stations, colonize distant worlds, amass massive fleets, and outwit ruthless AI empires in a galaxy that evolves with your every move. No timers, no trolls—just you, your strategy, and the infinite void.

Key activities involve: Exploring the galaxy, Expanding the empire (colonizing, building bases), Exploiting resources (economy, trade), and Exterminating AI opponents (fleet combat).

## 4. Initial Player Progression (Starting Guide Summary)

Based on the original Astro Empires "Starting Guide":

1.  Start with a single home astro (planet/base).
2.  Build foundational structures:
    * Metal Refineries (Boost construction/production/economy)
    * Research Labs
3.  Research initial technologies:
    * Computer (Unlocks Robotic Factories)
    * Energy (Unlocks Fusion Plants)
4.  Build more structures:
    * Robotic Factories (Boost construction/production)
    * Fusion Plants (Energy generation)
    * Shipyards (Economy boost, enables ship building)
    * Spaceports (Economy boost, enables trade routes - maybe later focus for SP)
5.  Research further technologies required for expansion:
    * Stellar Drive
    * Warp Drive
6.  Build an Outpost Ship.
7.  Send Outpost Ship to a suitable astro to build the first new base.

## 5. Game Data & Mechanics Reference

*(This section contains the detailed data provided. For brevity in this overview, the full text description is omitted, but the tables are included below. We should eventually organize this data properly in the Wiki).*

### Technologies

|Name                     |Credits  |Labs Level  |Requires                    |Description
|--------------------------|---------|-----------|-----------------------------|------------------------------------------------
|Energy                   |2        |1           |                            |Increases all bases energy output by 5%.
|Computer                 |2        |1           |                            |Allows one campaign fleet per level.
|Armour                   |4        |2           |                            |Increases units and defenses armour by 5%.
|Laser                    |4        |2           |Energy 2                    |Increases laser weapons power by 5%.
|Missiles                 |8        |4           |Computer 4                  |Increases missile weapons power by 5%.
|Stellar Drive            |16       |5           |Energy 6                    |Increases stellar units speed by 5%.
|Plasma                   |32       |6           |Energy 6 + Laser 4          |Increases plasma weapons power by 5%.
|Warp Drive               |64       |8           |Energy 8 + Stellar Drive 4  |Increases warp units speed by 5%.
|Shielding                |128      |10          |Energy 10                   |Increases units and defenses shield by 5%.
|Ion                      |256      |12          |Energy 12 + Laser 10        |Increases ion weapons power by 5%.
|Stealth                  |512      |14          |Energy 14                   |Decreases the time your own fleets can be detected before they arrive.
|Photon                   |1,024    |16          |Energy 16 + Plasma 8        |Increases photon weapons power by 5%.
|Artificial Intelligence  |2,048    |18          |Computer 20                 |Increases all bases research output by 5%.
|Disruptor                |4,096    |20          |Energy 20 + Laser 18        |Increases disruptor weapons power by 5%.
|Cybernetics              |8,192    |22          |Artificial Intelligence 6   |Increases all bases construction and production by 5%.
|Tachyon Communications   |32,768   |24          |Energy 24 + Computer 24     |Allows 1 research link between 2 bases (min labs 20).
|Anti-Gravity             |100,000  |26          |Energy 26 + Computer 26     |Decreases orbital structures construction time by 5% and increases Death Star speed by 5%.

### Structures

|Name                   |Credits  |Energy  |Economy  |Population  |Area  |Advanced  |Requires                        |Description
|-----------------------|---------|--------|---------|------------|------|----------|---------------------------------|------------------------------------------------
|Urban Structures       |1        |-       |-        |(Fertility) |1     |-         |-                                |Increases population capacity by bases fertility.
|Solar Plants           |1        |(Solar) |-        |-           |1     |-         |-                                |Increases bases energy output by bases solar energy.
|Gas Plants             |1        |(Gas)   |-        |-           |1     |-         |-                                |Increases bases energy output by bases gas resource.
|Fusion Plants          |20       |4       |-        |-           |1     |-         |Energy 6                         |Increases bases energy output by 4.
|Antimatter Plants      |2,000    |10      |-        |-           |1     |x         |Energy 20                        |Increases bases energy output by 10.
|Orbital Plants         |40,000   |12      |-        |-           |-     |x         |Energy 25                        |Increases bases energy output by 12. (No Area/Pop)
|Research Labs          |2        |-       |-        |1           |1     |-         |-                                |Increases bases research by 8, allows new technologies.
|Metal Refineries       |1        |-       |1        |1           |1     |-         |-                                |Increases production and construction by bases metal.
|Crystal Mines          |2        |-       |(Crystal)|1           |1     |-         |-                                |Increases bases economy by bases crystals resource.
|Robotic Factories      |5        |-       |1        |1           |1     |-         |Computer 2                       |Increases production and construction by 2.
|Shipyards              |5        |-       |1        |1           |1     |-         |-                                |Increases bases production by 2 and allows new units.
|Orbital Shipyards      |10,000   |-       |2        |-           |1     |-         |Cybernetics 2                    |Increases bases production by 8 and allows new units. (No Pop)
|Spaceports             |5        |-       |2        |1           |1     |-         |-                                |Increases bases economy by 2 and allows trade routes.
|Command Centers        |20       |-       |1        |1           |1     |-         |Computer 6                       |Adds 5% fleet attack power at base and allows 1 occupation.
|Nanite Factories       |80       |-       |2        |1           |1     |x         |Computer 10 + Laser 8            |Increases production and construction by 4.
|Android Factories      |1,000    |-       |2        |1           |1     |x         |Artificial Intelligence 4        |Increases production and construction by 6.
|Economic Centers       |80       |-       |3        |1           |1     |x         |Computer 10                      |Increases bases economy by 3.
|Terraform              |80       |-       |-        |-           |5     |x         |Computer 10 + Energy 10          |Increases bases area by 5. (No Pop)
|Multi-Level Platforms  |10,000   |-       |-        |-           |10    |x         |Armour 22                        |Increases bases area by 10. (No Pop)
|Orbital Base           |2,000    |-       |-        |10          |-     |x         |Computer 20                      |Increase population capacity by 10. (No Area)
|Jump Gate              |5,000    |-       |-        |-           |1     |-         |Warp Drive 12 + Energy 20        |Increases fleet speed by 70%, allows stellar units to move between galaxies. (No Pop)
|Biosphere Modification |20,000   |-       |-        |-           |-     |x         |Computer 24 + Energy 24          |Increases astro fertility by 1. (No Area/Pop)
|Capital                |15,000   |-       |10       |1           |1     |-         |Tachyon Communications 1         |Increases economy by 10 and other bases by 1. -15% empire income while occupied.

*Note: Free AI Players to Lvl 5 Advanced Structures. Biosphere Mod cost modifier on moons/asteroids.*

### Defenses

|Name                |Credits  |Weapon    |Attack  |Armour  |Shield  |Energy  |Area  |Requires                                    |Description
|--------------------|---------|----------|--------|--------|--------|--------|------|--------------------------------------------|------------------------------------------------
|Barracks            |5        |Laser     |4       |4       |-       |-       |1     |Laser 1                                     |Help protect your bases, the cheapest defense.
|Laser Turrets       |10       |Laser     |8       |8       |-       |-       |1     |Laser 1                                     |Small defenses, good against small units.
|Missile Turrets     |20       |Missiles  |16      |16      |-       |1       |1     |Missiles 1                                  |Small defenses, good against small and medium units.
|Plasma Turrets      |100      |Plasma    |24      |24      |-       |2       |1     |Plasma 1 + Armour 6                         |Average defenses, good against medium units.
|Ion Turrets         |250      |Ion       |40      |40      |2       |3       |1     |Ion 1 + Armour 10 + Shielding 2             |Average defenses, good against medium units.
|Photon Turrets      |1,000    |Photon    |80      |80      |6       |4       |1     |Photon 1 + Armour 14 + Shielding 6          |Big defenses, good against large units.
|Disruptor Turrets   |4,000    |Disruptor |320     |320     |8       |8       |1     |Disruptor 1 + Armour 18 + Shielding 8       |Biggest turrets, good against large units.
|Deflection Shields  |4,000    |Ion       |-       |-       |40      |16      |-     |Ion 6 + Shielding 10                        |Strong shields that increase bases protection. (No Area)
|Planetary Shield    |25,000   |Ion       |-       |-       |2000    |20      |-     |Ion 10 + Shielding 14                       |Planetary shields that increases bases protection. (No Area)
|Planetary Ring      |50,000   |Photon    |1600    |1000    |12      |24      |-     |Photon 10 + Armour 22 + Shielding 12        |Planetary defensive ring. (No Area)

*Note: Each defense level requires 1 Population. Shield/Ring cost modifier on moons/asteroids.*

### Units

|Name           |Credits  |Drive   |Weapon    |Attack  |Armour  |Shield  |Hangar  |Speed  |Shipyard  |Requires                                             |Description
|---------------|---------|--------|----------|--------|--------|--------|--------|-------|----------|-----------------------------------------------------|------------------------------------------------
|Fighters       |5        |Inter   |Laser     |2       |2       |-       |-       |1      |1         |Laser 1                                              |Good fighting unit against unshielded units.
|Bombers        |10       |Inter   |Missiles  |4       |2       |-       |-       |1      |2         |Missiles 1                                           |Good fighting unit against unshielded and low shield units.
|Heavy Bombers  |30       |Inter   |Plasma    |10      |4       |-       |-       |2      |3         |Plasma 14                                            |Good fighting unit against medium shielded units.
|Ion Bombers    |60       |Inter   |Ion       |12      |4       |1       |-       |2      |3         |Ion 10 + Shielding 10                                |Good against high shielded units, 50% power cross shields.
|Corvette       |20       |Stellar |Laser     |4       |4       |0       |-       |10     |4         |Laser 2 + Stellar Drive 1 + Armour 2                 |Very fast unit, good against unshielded units.
|Recycler       |30       |Stellar |*Laser    |2       |20      |8       |-       |5      |-         |Laser 1 + Stellar Drive 1 + Armour 2                 |Can collect debris and convert them into credits.
|Destroyer      |40       |Stellar |Plasma    |8       |8       |0       |-       |8      |6         |Plasma 1 + Stellar Drive 2 + Armour 6                |Fast unit, good against low shielded units.
|Frigate        |80       |Stellar |Missiles  |12      |12      |4       |4       |6      |8         |Missiles 6 + Stellar Drive 4 + Armour 8              |Versatile unit, has 4 hangar space.
|Ion Frigate    |120      |Stellar |Ion       |14      |12      |14      |4       |6      |8         |Ion 10 + Stellar Drive 4 + Armour 8 + Shielding 10   |Versatile unit, 50% power cross shields.
|Scout Ship     |40       |Warp    |Laser     |1       |20      |-       |-       |12     |4         |Warp Drive 1                                         |Faster ship, good for scouting.
|Outpost Ship   |100      |Warp    |Laser     |2       |40      |-       |-       |4      |8         |Warp Drive 1                                         |Warp unit that can build a new base.
|Cruiser        |200      |Warp    |Plasma    |24      |24      |2       |4       |5      |10        |Plasma 4 + Warp Drive 2 + Armour 10 + Shielding 2    |Versatile unit, good for long range action and escort.
|Carrier        |400      |Warp    |Missiles  |12      |24      |2       |80      |5      |12        |Missiles 6 + Warp Drive 4 + Armour 10 + Shielding 2  |Unit with 80 hangar spaces.
|Heavy Cruiser  |500      |Warp    |Plasma    |48      |48      |4       |8       |4      |12        |Plasma 6 + Warp Drive 4 + Armour 12 + Shielding 4    |Strong unit, good against large units.
|Battleship     |2,000    |Warp    |Ion       |168     |128     |10      |40      |4      |16        |Ion 6 + Warp Drive 8 + Armour 16 + Shielding 8       |Strong unit, good against large units.
|Fleet Carrier  |2,500    |Warp    |Ion       |64      |96      |8       |500     |4      |16        |Ion 4 + Warp Drive 8 + Armour 14 + Shielding 6       |Large carrier with 500 hangar spaces.
|Dreadnought    |10,000   |Warp    |Photon    |756     |512     |20      |200     |3      |20 (1)    |Photon 6 + Warp Drive 12 + Armour 20 + Shielding 10  |Very strong combat unit.
|Titan          |50,000   |Warp    |Disruptor |3,500   |2,048   |30      |1,000   |3      |22 (3)    |Disruptor 6 + Warp Drive 14 + Armour 22 + Shielding 14 |Very large and strong combat unit.
|Leviathan      |200,000  |Warp    |Photon    |10,000  |6,600   |40      |4,000   |2      |24 (5)    |Photon 12 + Warp Drive 18 + Armour 24 + Shielding 16 |Huge combat unit, gives +5% power and armour to fleet.
|Death Star     |500,000  |Warp    |Disruptor |26,500  |14,000  |60      |10,000  |2      |26 (7)    |Disruptor 10 + Warp Drive 20 + Armour 26 + Shielding 18 |Biggest unit, can’t use jump gates, gives +10% power and armour to fleet.

*\* Recycler can move a galaxy away (200 distance). Note: Shipyard format `X (Y)` means Shipyard Level X and Orbital Shipyard Level Y.*

### Terrains

|Name         |Metal  |Gas  |Crystals  |Fertility  |Area Planet  |Area Moon
|-------------|-------|-----|----------|------------|--------------|-----------
|Arid         |3      |3    |0         |5           |95           |83
|Asteroid     |4      |2    |2         |4           |-            |(65)
|Craters      |4      |2    |2         |4           |85           |75
|Crystalline  |3      |2    |3         |4           |80           |71
|Earthly      |3      |3    |0         |6           |85           |75
|Gaia         |3      |2    |0         |6           |90           |79
|Glacial      |2      |4    |0         |5           |95           |83
|Magma        |3      |5    |0         |5           |80           |71
|Metallic     |4      |2    |2         |4           |85           |75
|Oceanic      |2      |4    |0         |6           |80           |71
|Radioactive  |3      |4    |0         |4           |90           |79
|Rocky        |4      |2    |0         |5           |85           |75
|Toxic        |3      |5    |0         |4           |90           |79
|Tundra       |3      |3    |0         |5           |95           |83
|Volcanic     |3      |5    |0         |5           |80           |71

### Astro Position Modifiers

Okay, absolutely! Capturing our progress so far into a prototype.md file is a great idea. It gives us a solid baseline document.

Here's the content for prototype.md, incorporating our discussion and the data you provided. I'll put the large tables within code blocks for now, as converting them perfectly to markdown tables can be tricky and lengthy, but we can refine this later or link to separate files in the wiki.

Markdown

# Umbral Empires - Prototype Planning

## 1. Project Overview

* **Project Name:** Umbral Empires
* **Goal:** Create a single-player reimagining of the Astro Empires space strategy game.
* **Initial Frontend:** Console.Gui

## 2. Development Philosophy & Structure

* **Structure:** Main C# Project Repository with a submodule for the GitHub Wiki.
* **Process:**
    1.  Planning (Current Phase)
    2.  Flesh out Wiki Details
    3.  Define Milestones & Versioning (Each milestone = release)
    4.  Development & Implementation (C#, EF Core Sqlite, xUnit, Design Patterns, SoC)
* **Documentation:**
    * **Main Repo:** Epic README.md, MIT License.
    * **Wiki:** Home page, _Sidebar, _Footer, Changelog, Contributing, MIT License. Link format `[title](link)` (no .md, directory paths preferred). Design documents to be organized (not monolithic).

## 3. Core Game Concept

> Command the stars at your own pace in a single-player reimagining of UmbralEmpires. Build sprawling space stations, colonize distant worlds, amass massive fleets, and outwit ruthless AI empires in a galaxy that evolves with your every move. No timers, no trolls—just you, your strategy, and the infinite void.

Key activities involve: Exploring the galaxy, Expanding the empire (colonizing, building bases), Exploiting resources (economy, trade), and Exterminating AI opponents (fleet combat).

## 4. Initial Player Progression (Starting Guide Summary)

Based on the original Astro Empires "Starting Guide":

1.  Start with a single home astro (planet/base).
2.  Build foundational structures:
    * Metal Refineries (Boost construction/production/economy)
    * Research Labs
3.  Research initial technologies:
    * Computer (Unlocks Robotic Factories)
    * Energy (Unlocks Fusion Plants)
4.  Build more structures:
    * Robotic Factories (Boost construction/production)
    * Fusion Plants (Energy generation)
    * Shipyards (Economy boost, enables ship building)
    * Spaceports (Economy boost, enables trade routes - maybe later focus for SP)
5.  Research further technologies required for expansion:
    * Stellar Drive
    * Warp Drive
6.  Build an Outpost Ship.
7.  Send Outpost Ship to a suitable astro to build the first new base.

## 5. Game Data & Mechanics Reference

*(This section contains the detailed data provided. For brevity in this overview, the full text description is omitted, but the tables are included below. We should eventually organize this data properly in the Wiki).*

### Technologies

Name                     Credits  Labs Level  Requires                    Energy  Description

Energy                   2        1                                       -       Increases all bases energy output by 5%.
Computer                 2        1                                       -       Allows one campaign fleet per level.
Armour                   4        2                                       -       Increases units and defenses armour by 5%.
Laser                    4        2           Energy 2                    -       Increases laser weapons power by 5%.
Missiles                 8        4           Computer 4                  -       Increases missile weapons power by 5%.
Stellar Drive            16       5           Energy 6                    -       Increases stellar units speed by 5%.
Plasma                   32       6           Energy 6 + Laser 4          -       Increases plasma weapons power by 5%.
Warp Drive               64       8           Energy 8 + Stellar Drive 4  -       Increases warp units speed by 5%.
Shielding                128      10          Energy 10                   -       Increases units and defenses shield by 5%.
Ion                      256      12          Energy 12 + Laser 10        -       Increases ion weapons power by 5%.
Stealth                  512      14          Energy 14                   -       Decreases the time your own fleets can be detected before they arrive.
Photon                   1,024    16          Energy 16 + Plasma 8        -       Increases photon weapons power by 5%.
Artificial Intelligence  2,048    18          Computer 20                 -       Increases all bases research output by 5%.
Disruptor                4,096    20          Energy 20 + Laser 18        -       Increases disruptor weapons power by 5%.
Cybernetics              8,192    22          Artificial Intelligence 6   -       Increases all bases construction and production by 5%.
Tachyon Communications   32,768   24          Energy 24 + Computer 24     -       Allows 1 research link between 2 bases (min labs 20).
Anti-Gravity             100,000  26          Energy 26 + Computer 26     -       Decreases orbital structures construction time by 5% and increases Death Star speed by 5%.


### Structures

Name                   Credits  Energy  Economy  Population  Area  Advanced  Requires                        Description

Urban Structures       1        -       -        (Fertility) 1     -         -                               Increases population capacity by bases fertility.
Solar Plants           1        (Solar) -        -           1     -         -                               Increases bases energy output by bases solar energy.
Gas Plants             1        (Gas)   -        -           1     -         -                               Increases bases energy output by bases gas resource.
Fusion Plants          20       4       -        -           1     -         Energy 6                        Increases bases energy output by 4.
Antimatter Plants      2,000    10      -        -           1     x         Energy 20                       Increases bases energy output by 10.
Orbital Plants         40,000   12      -        -           -     x         Energy 25                       Increases bases energy output by 12. (No Area/Pop)
Research Labs          2        -       -        1           1     -         -                               Increases bases research by 8, allows new technologies.
Metal Refineries       1        -       1        1           1     -         -                               Increases production and construction by bases metal.
Crystal Mines          2        -       (Crystal)1           1     -         -                               Increases bases economy by bases crystals resource.
Robotic Factories      5        -       1        1           1     -         Computer 2                      Increases production and construction by 2.
Shipyards              5        -       1        1           1     -         -                               Increases bases production by 2 and allows new units.
Orbital Shipyards      10,000   -       2        -           1     -         Cybernetics 2                   Increases bases production by 8 and allows new units. (No Pop)
Spaceports             5        -       2        1           1     -         -                               Increases bases economy by 2 and allows trade routes.
Command Centers        20       -       1        1           1     -         Computer 6                      Adds 5% fleet attack power at base and allows 1 occupation.
Nanite Factories       80       -       2        1           1     x         Computer 10 + Laser 8           Increases production and construction by 4.
Android Factories      1,000    -       2        1           1     x         Artificial Intelligence 4       Increases production and construction by 6.
Economic Centers       80       -       3        1           1     x         Computer 10                     Increases bases economy by 3.
Terraform              80       -       -        -           5     x         Computer 10 + Energy 10         Increases bases area by 5. (No Pop)
Multi-Level Platforms  10,000   -       -        -           10    x         Armour 22                       Increases bases area by 10. (No Pop)
Orbital Base           2,000    -       -        10          -     x         Computer 20                     Increase population capacity by 10. (No Area)
Jump Gate              5,000    -       -        -           1     -         Warp Drive 12 + Energy 20       Increases fleet speed by 70%, allows stellar units to move between galaxies. (No Pop)
Biosphere Modification 20,000   -       -        -           -     x         Computer 24 + Energy 24         Increases astro fertility by 1. (No Area/Pop)
Capital                15,000   -       10       1           1     -         Tachyon Communications 1        Increases economy by 10 and other bases by 1. -15% empire income while occupied.

*Note: Free accounts limited to Lvl 5 Advanced Structures. Biosphere Mod cost modifier on moons/asteroids.*

### Defenses

Name                Credits  Weapon    Attack  Armour  Shield  Energy  Area  Requires                                    Description

Barracks            5        Laser     4       4       -       -       1     Laser 1                                     Help protect your bases, the cheapest defense.
Laser Turrets       10       Laser     8       8       -       -       1     Laser 1                                     Small defenses, good against small units.
Missile Turrets     20       Missiles  16      16      -       1       1     Missiles 1                                  Small defenses, good against small and medium units.
Plasma Turrets      100      Plasma    24      24      -       2       1     Plasma 1 + Armour 6                         Average defenses, good against medium units.
Ion Turrets         250      Ion       40      40      2       3       1     Ion 1 + Armour 10 + Shielding 2             Average defenses, good against medium units.
Photon Turrets      1,000    Photon    80      80      6       4       1     Photon 1 + Armour 14 + Shielding 6          Big defenses, good against large units.
Disruptor Turrets   4,000    Disruptor 320     320     8       8       1     Disruptor 1 + Armour 18 + Shielding 8       Biggest turrets, good against large units.
Deflection Shields  4,000    Ion       -       -       40      16      -     Ion 6 + Shielding 10                        Strong shields that increase bases protection. (No Area)
Planetary Shield    25,000   Ion       -       -       2000    20      -     Ion 10 + Shielding 14                       Planetary shields that increases bases protection. (No Area)
Planetary Ring      50,000   Photon    1600    1000    12      24      -     Photon 10 + Armour 22 + Shielding 12        Planetary defensive ring. (No Area)

*Note: Each defense level requires 1 Population. Shield/Ring cost modifier on moons/asteroids.*

### Units

Name           Credits  Drive   Weapon    Attack  Armour  Shield  Hangar  Speed  Shipyard  Requires                                             Description

Fighters       5        Inter   Laser     2       2       -       -       1      1         Laser 1                                              Good fighting unit against unshielded units.
Bombers        10       Inter   Missiles  4       2       -       -       1      2         Missiles 1                                           Good fighting unit against unshielded and low shield units.
Heavy Bombers  30       Inter   Plasma    10      4       -       -       2      3         Plasma 14                                            Good fighting unit against medium shielded units.
Ion Bombers    60       Inter   Ion       12      4       1       -       2      3         Ion 10 + Shielding 10                                Good against high shielded units, 50% power cross shields.
Corvette       20       Stellar Laser     4       4       0       -       10     4         Laser 2 + Stellar Drive 1 + Armour 2                 Very fast unit, good against unshielded units.
Recycler       30       Stellar *Laser    2       20      8       -       5      -         Laser 1 + Stellar Drive 1 + Armour 2                 Can collect debris and convert them into credits.
Destroyer      40       Stellar Plasma    8       8       0       -       8      6         Plasma 1 + Stellar Drive 2 + Armour 6                Fast unit, good against low shielded units.
Frigate        80       Stellar Missiles  12      12      4       4       6      8         Missiles 6 + Stellar Drive 4 + Armour 8              Versatile unit, has 4 hangar space.
Ion Frigate    120      Stellar Ion       14      12      14      4       6      8         Ion 10 + Stellar Drive 4 + Armour 8 + Shielding 10   Versatile unit, 50% power cross shields.
Scout Ship     40       Warp    Laser     1       20      -       -       12     4         Warp Drive 1                                         Faster ship, good for scouting.
Outpost Ship   100      Warp    Laser     2       40      -       -       4      8         Warp Drive 1                                         Warp unit that can build a new base.
Cruiser        200      Warp    Plasma    24      24      2       4       5      10        Plasma 4 + Warp Drive 2 + Armour 10 + Shielding 2    Versatile unit, good for long range action and escort.
Carrier        400      Warp    Missiles  12      24      2       80      5      12        Missiles 6 + Warp Drive 4 + Armour 10 + Shielding 2  Unit with 80 hangar spaces.
Heavy Cruiser  500      Warp    Plasma    48      48      4       8       4      12        Plasma 6 + Warp Drive 4 + Armour 12 + Shielding 4    Strong unit, good against large units.
Battleship     2,000    Warp    Ion       168     128     10      40      4      16        Ion 6 + Warp Drive 8 + Armour 16 + Shielding 8       Strong unit, good against large units.
Fleet Carrier  2,500    Warp    Ion       64      96      8       500     4      16        Ion 4 + Warp Drive 8 + Armour 14 + Shielding 6       Large carrier with 500 hangar spaces.
Dreadnought    10,000   Warp    Photon    756     512     20      200     3      20 (1)    Photon 6 + Warp Drive 12 + Armour 20 + Shielding 10  Very strong combat unit.
Titan          50,000   Warp    Disruptor 3,500   2,048   30      1,000   3      22 (3)    Disruptor 6 + Warp Drive 14 + Armour 22 + Shielding 14 Very large and strong combat unit.
Leviathan      200,000  Warp    Photon    10,000  6,600   40      4,000   2      24 (5)    Photon 12 + Warp Drive 18 + Armour 24 + Shielding 16 Huge combat unit, gives +5% power and armour to fleet.
Death Star     500,000  Warp    Disruptor 26,500  14,000  60      10,000  2      26 (7)    Disruptor 10 + Warp Drive 20 + Armour 26 + Shielding 18 Biggest unit, can’t use jump gates, gives +10% power and armour to fleet.

*\* Recycler can move a galaxy away (200 distance). Note: Shipyard format `X (Y)` means Shipyard Level X and Orbital Shipyard Level Y.*

### Terrains

Name         Metal  Gas  Crystals  Fertility  Area Planet  Area Moon

Arid         3      3    0         5           95           83
Asteroid     4      2    2         4           -            (65)
Craters      4      2    2         4           85           75
Crystalline  3      2    3         4           80           71
Earthly      3      3    0         6           85           75
Gaia         3      2    0         6           90           79
Glacial      2      4    0         5           95           83
Magma        3      5    0         5           80           71
Metallic     4      2    2         4           85           75
Oceanic      2      4    0         6           80           71
Radioactive  3      4    0         4           90           79
Rocky        4      2    0         5           85           75
Toxic        3      5    0         4           90           79
Tundra       3      3    0         5           95           83
Volcanic     3      5    0         5           80           71


### Astro Position Modifiers

|Position      |1  |2  |3  |4  |5
|--------------|---|---|---|---|---
|Solar Energy  |5  |4  |3  |2  |2
|Fertility     |-  |1  |0  |+1 |+1
|Gas           |0  |0  |0  |+1 |+2

### Commander Skills

|Skill         |Description                                                         |Recruit Cost (XP / Credits)
|--------------|---------------------------------------------------------------------|-----------------------------
|Construction  |Decreases construction cost and time by 1% per commander level.     |20 XP / 40 cred.
|Research      |Decreases research cost and time by 1% per commander level.         |20 XP / 40 cred.
|Production    |Decreases production time by 1% per commander level.                |20 XP / 40 cred.
|Defense       |Increases defenses' attack and armour by 1% per commander level.    |20 XP / 40 cred.
|Tactical      |Increases fleet attack power at base location by 1% per commander level. |20 XP / 40 cred.
|Logistics     |Decreases fleet travel time at base location by 1% per commander level. |20 XP / 40 cred.

## 6. Milestone 1 Scope (v0.1.0 - "Foundation")

* **Goal:** Implement the foundational home base loop.
* **Player Start:**
    * Begins with one randomly located home astro.
    * The astro is always a **Planet** with **Earthly** terrain type.
    * Astro stats (`Metal`, `Gas`, `Solar`, `Crystals`, `Fertility`, `Area`) define the base's potential/capacities, derived from its terrain and position. These are **capacities/potentials**, not consumable resources.
    * The base starts with **one Level 1 Urban Structure** pre-built, providing initial population based on the astro's Fertility.
    * The base starts with an inherent **Energy production/capacity of 5 units**.
    * The player begins with **500 Credits**.
    
* **Features:**
    * Implement core resource/limit tracking: Credits (income/spending), Energy (production/consumption), Construction Capacity, Production Capacity, Population (current/max), Area (used/max).
    * Allow building initial structures defined in the "Starting Guide" (e.g., Metal Refineries, Solar/Gas Plants, Research Labs, Shipyards, Urban Structures) respecting their costs, requirements, and impact on base stats/resources/limits. Structures leverage astro capacities (e.g., Metal Refineries use the astro's `Metal` potential).
    * Basic hourly "tick" or update mechanism for resource generation (primarily Credits income based on base economy).
    * Basic `Console.Gui` interface to display base status (resources, limits, structures) and allow initiating structure builds.

