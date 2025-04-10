# 6.4 Defense List

> [!NOTE]
> The definitions in this table represent the 'basemod' content. These values will be loaded from external data files (e.g., JSON) at runtime as part of the data-driven architecture [*](Technical-Specifications_Key-Libraries-Patterns). Mods can potentially override or add to these definitions in the future.

This table lists the available base defense structures.

|Name                |Credits |Weapon   |Attack|Armour|Shield|Energy|Area|Requires                             |Description                                            |
|--------------------|--------|---------|------|------|------|------|----|-------------------------------------|-------------------------------------------------------|
|Barracks            |5       |Laser    |4     |4     |-     |-     |1   |Laser 1                              |Cheapest defense.                                       |
|Laser Turrets       |10      |Laser    |8     |8     |-     |-     |1   |Laser 1                              |Good against small units.                              |
|Missile Turrets     |20      |Missiles |16    |16    |-     |1     |1   |Missiles 1                           |Good against small/medium units.                       |
|Plasma Turrets      |100     |Plasma   |24    |24    |-     |2     |1   |Plasma 1 + Armour 6                  |Good against medium units.                             |
|Ion Turrets         |250     |Ion      |40    |40    |2     |3     |1   |Ion 1 + Armour 10 + Shielding 2      |Good against medium units.                             |
|Photon Turrets      |1,000   |Photon   |80    |80    |6     |4     |1   |Photon 1 + Armour 14 + Shielding 6   |Good against large units.                              |
|Disruptor Turrets   |4,000   |Disruptor|320   |320   |8     |8     |1   |Disruptor 1 + Armour 18 + Shielding 8|Biggest turrets, good against large units.             |
|Deflection Shields  |4,000   |Ion      |-     |-     |40    |16    |-   |Ion 6 + Shielding 10                 |Increases base shield protection. (No Area)           |
|Planetary Shield    |25,000  |Ion      |-     |-     |2000  |20    |-   |Ion 10 + Shielding 14                |Stronger base shield protection. (No Area)          |
|Planetary Ring      |50,000  |Photon   |1600  |1000  |12    |24    |-   |Photon 10 + Armour 22 + Shielding 12 |Planetary defensive ring (Attack/Armour). (No Area)|

*(Note: Each defense level requires 1 Population. Shield/Ring cost modifier on moons/asteroids applies - These original game notes persist but data comes from loaded files).*