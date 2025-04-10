# 7.2 Unit List

> [!NOTE]
> The definitions in this table represent the 'basemod' content. These values will be loaded from external data files (e.g., JSON) at runtime as part of the data-driven architecture [*](Technical-Specifications_Key-Libraries-Patterns). Mods can potentially override or add to these definitions in the future.

This table details the available ship units, their stats, costs, and requirements.

|Name           |Credits |Drive  |Weapon   |Attack|Armour|Shield|Hangar|Speed|Shipyard|Requires                                            |Description                                    |
|---------------|--------|-------|---------|------|------|------|------|-----|--------|----------------------------------------------------|-----------------------------------------------|
|Fighters       |5       |Inter  |Laser    |2     |2     |-     |-     |1    |1       |Laser 1                                             |Good against unshielded units.                 |
|Bombers        |10      |Inter  |Missiles |4     |2     |-     |-     |1    |2       |Missiles 1                                          |Good against unshielded/low shield units.      |
|Heavy Bombers  |30      |Inter  |Plasma   |10    |4     |-     |-     |2    |3       |Plasma 4 *(Corrected assumption)* |Good against medium shielded units.            |
|Ion Bombers    |60      |Inter  |Ion      |12    |4     |1     |-     |2    |3       |Ion 10 + Shielding 10                               |50% damage bypasses shields. Good vs high shield.|
|Corvette       |20      |Stellar|Laser    |4     |4     |0     |-     |10   |4       |Laser 2 + Stellar Drive 1 + Armour 2                |Fast unit, good against unshielded.            |
|Recycler       |30      |Stellar|*Laser   |2     |20    |8     |-     |5    |?       |Laser 1 + Stellar Drive 1 + Armour 2                |Collects debris. *(Needs Shipyard Level)* |
|Destroyer      |40      |Stellar|Plasma   |8     |8     |0     |-     |8    |6       |Plasma 1 + Stellar Drive 2 + Armour 6               |Fast unit, good against low shield.            |
|Frigate        |80      |Stellar|Missiles |12    |12    |4     |4     |6    |8       |Missiles 6 + Stellar Drive 4 + Armour 8             |Versatile, 4 hangar space.                     |
|Ion Frigate    |120     |Stellar|Ion      |14    |12    |14    |4     |6    |8       |Ion 10 + Stellar Drive 4 + Armour 8 + Shielding 10|Versatile, 50% damage bypasses shields.        |
|Scout Ship     |40      |Warp   |Laser    |1     |20    |-     |-     |12   |4       |Warp Drive 1                                        |Fast scout.                                    |
|Outpost Ship   |100     |Warp   |Laser    |2     |40    |-     |-     |4    |8       |Warp Drive 1                                        |Builds new bases.                              |
|Cruiser        |200     |Warp   |Plasma   |24    |24    |2     |4     |5    |10      |Plasma 4 + Warp Drive 2 + Armour 10 + Shielding 2   |Versatile escort/long range.                   |
|Carrier        |400     |Warp   |Missiles |12    |24    |2     |80    |5    |12      |Missiles 6 + Warp Drive 4 + Armour 10 + Shielding 2 |80 hangar space.                               |
|Heavy Cruiser  |500     |Warp   |Plasma   |48    |48    |4     |8     |4    |12      |Plasma 6 + Warp Drive 4 + Armour 12 + Shielding 4   |Strong unit vs large targets.                  |
|Battleship     |2,000   |Warp   |Ion      |168   |128   |10    |40    |4    |16      |Ion 6 + Warp Drive 8 + Armour 16 + Shielding 8      |Strong unit vs large targets.                  |
|Fleet Carrier  |2,500   |Warp   |Ion      |64    |96    |8     |500   |4    |16      |Ion 4 + Warp Drive 8 + Armour 14 + Shielding 6      |500 hangar space.                              |
|Dreadnought    |10,000  |Warp   |Photon   |756   |512   |20    |200   |3    |20 (1)  |Photon 6 + Warp Drive 12 + Armour 20 + Shielding 10 |Very strong combat unit.                       |
|Titan          |50,000  |Warp   |Disruptor|3,500 |2,048 |30    |1,000 |3    |22 (3)  |Disruptor 6 + Warp Drive 14 + Armour 22 + Shielding 14|Very large combat unit.                        |
|Leviathan      |200,000 |Warp   |Photon   |10,000|6,600 |40    |4,000 |2    |24 (5)  |Photon 12 + Warp Drive 18 + Armour 24 + Shielding 16|Huge combat unit, +5% fleet power/armour.      |
|Death Star     |500,000 |Warp   |Disruptor|26,500|14,000|60    |10,000|2    |26 (7)  |Disruptor 10 + Warp Drive 20 + Armour 26 + Shielding 18|Biggest unit, +10% fleet power/armour. No JG/WH.|

*(Note: Shipyard format `X (Y)` means Shipyard Level X and Orbital Shipyard Level Y. Corrected HBomber req assumption, noted Recycler SY level needed - These original game notes persist but data comes from loaded files).*