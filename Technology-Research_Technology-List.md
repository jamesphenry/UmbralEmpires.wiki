# 5.2 Technology List

> [!NOTE]
> The definitions in this table represent the 'basemod' content. These values will be loaded from external data files (e.g., JSON) at runtime as part of the data-driven architecture [*](Technical-Specifications_Key-Libraries-Patterns). Mods can potentially override or add to these definitions in the future.

This table lists the technologies available for research, their costs, prerequisites, and effects.

|Name                     |Credits  |Labs Level|Requires                    |Description                                                                     |
|-------------------------|---------|----------|----------------------------|--------------------------------------------------------------------------------|
|Energy                   |2        |1         |                            |Increases all bases energy output by 5%.                                        |
|Computer                 |2        |1         |                            |*(Original: Allows one campaign fleet per level.)* For SP: Effect TBD - maybe increases max active fleets or command points? |
|Armour                   |4        |2         |                            |Increases units and defenses armour by 5%.                                      |
|Laser                    |4        |2         |Energy 2                    |Increases laser weapons power by 5%.                                            |
|Missiles                 |8        |4         |Computer 4                  |Increases missile weapons power by 5%.                                          |
|Stellar Drive            |16       |5         |Energy 6                    |Increases stellar (non-warp) units speed by 5%.                                 |
|Plasma                   |32       |6         |Energy 6 + Laser 4          |Increases plasma weapons power by 5%.                                           |
|Warp Drive               |64       |8         |Energy 8 + Stellar Drive 4  |Increases warp units speed by 5%. Unlocks Outpost Ship, Scout Ship.              |
|Shielding                |128      |10        |Energy 10                   |Increases units and defenses shield by 5%.                                      |
|Ion                      |256      |12        |Energy 12 + Laser 10        |Increases ion weapons power by 5%.                                              |
|Stealth                  |512      |14        |Energy 14                   |Decreases the time enemy AI fleets can detect player fleets before arrival.     |
|Photon                   |1,024    |16        |Energy 16 + Plasma 8        |Increases photon weapons power by 5%.                                           |
|Artificial Intelligence  |2,048    |18        |Computer 20                 |Increases all bases research output by 5%.                                      |
|Disruptor                |4,096    |20        |Energy 20 + Laser 18        |Increases disruptor weapons power by 5%.                                        |
|Cybernetics              |8,192    |22        |Artificial Intelligence 6   |Increases all bases construction and production by 5%.                          |
|Tachyon Communications   |32,768   |24        |Energy 24 + Computer 24     |*(Original: Allows 1 research link.)* For SP: Effect TBD - maybe faster communication, intel, or removed entirely? |
|Anti-Gravity             |100,000  |26        |Energy 26 + Computer 26     |Decreases orbital structures construction time by 5% and increases Death Star speed by 5%. |

*(Embedded the table and added notes clarifying potential SP adaptations for Computer/Tachyon tech effects - These notes may need refinement based on final data-driven implementation).*