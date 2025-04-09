# 7.4 Combat Mechanics

Combat occurs when a player orders a fleet to attack an AI fleet or base at the same location.

* **Core Stats:** Attack, Armour (HP), Shielding (Damage Reduction).
* **Damage Calculation:** Per shot: `Damage = max(Attack - Shield, 0) + (Attack * 1%)`. Ion units deal 50% damage through shields *(Clarification needed)*. Formula needs verification.
* **Unit Destruction:** Unit destroyed if Damage >= Armour.
* **Partial Damage/Repair:** Cruisers+ become partial units if damaged but not destroyed. Need repair (cost based on % damage) to move again. Smaller units fully repaired or destroyed *(TBC)*.
* **Targeting Limits:** Max fighters targeting unit = `2 * Target Unit Size` *(Unit Size TBD)*.
* **Combat Rounds:** Proceeds in discrete rounds.
* **Experience (XP):** Awarded post-combat based on value destroyed & level difference. Used for Commanders (future). Original formulas provided in data dump.