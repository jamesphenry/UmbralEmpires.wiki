# Design Prototype: Combat Mechanics

> [!NOTE]
> This pseudocode outlines the high-level logic for resolving combat between fleets and/or base defenses, based on the rules described in [*](Fleets-Combat_Combat-Mechanics). It focuses on the core damage calculation and combat round structure.

## Overview

Combat occurs when opposing forces (fleets, base defenses) occupy the same location and an attack is initiated. Combat proceeds in discrete rounds until one side is eliminated or retreats (retreat mechanic TBD).

## Data Structures (Conceptual C#)

```csharp
// Represents a single unit (ship or defense) participating in combat
CLASS CombatParticipant:
    PROPERTY string DefinitionId // Links to UnitDefinition or DefenseDefinition
    PROPERTY int OwnerPlayerId // Identifies owner
    PROPERTY float CurrentArmour // Current HP, starts at max Armour from definition
    PROPERTY float CurrentShield // Current Shield HP? Or just use max shield from definition for calcs? TBD
    PROPERTY UnitDefinition Definition // Access to base stats like Attack, MaxArmour, MaxShield, IsIonWeapon, Size?
    PROPERTY ParticipantStatus Status // e.g., Active, Damaged (Needs Repair), Destroyed
    // Potentially add temporary combat modifiers
END CLASS

// Represents one side in the combat
CLASS CombatSide:
    PROPERTY List<CombatParticipant> Units // All ships and/or defenses on this side
    PROPERTY int PlayerId
END CLASS

// Maybe store results of combat
CLASS CombatResult:
    PROPERTY bool AttackerWon
    PROPERTY List<CombatParticipant> AttackerLosses
    PROPERTY List<CombatParticipant> DefenderLosses
    // PROPERTY float DebrisGenerated?
    // PROPERTY int ExperienceGained?
END CLASS
```

# Pseudocode Logic

```csharp
// --- Main Combat Simulation Entry Point ---
FUNCTION ResolveCombat(attackingSide AS CombatSide, defendingSide AS CombatSide) RETURNS CombatResult:
    // Initialize combat state if needed (e.g., set CurrentArmour from definitions)
    InitializeCombatParticipants(attackingSide)
    InitializeCombatParticipants(defendingSide)

    combatRound = 0
    maxRounds = 100 // Example limit to prevent infinite loops

    WHILE AreBothSidesActive(attackingSide, defendingSide) AND combatRound < maxRounds:
        combatRound = combatRound + 1
        LogInfo("Starting Combat Round " + combatRound)

        // --- Attacker's Turn ---
        // Create lists of damage to apply *after* all attackers shoot
        damageApplications = new List<DamageApplication>()
        FOR EACH attacker IN attackingSide.Units WHERE attacker.Status == Active:
            target = SelectTarget(attacker, defendingSide)
            IF target IS NOT NULL:
                damage = CalculateDamage(attacker, target)
                damageApplications.Add(new DamageApplication(Target = target, DamageAmount = damage))
            END IF
        END FOR
        // Apply all calculated damage from attackers
        ApplyAllDamages(damageApplications, defendingSide)
        // Check for newly destroyed defenders
        CheckAllForDestruction(defendingSide) // Updates participant Status

        // --- Defender's Turn (if still active) ---
        IF AreBothSidesActive(attackingSide, defendingSide):
            damageApplications = new List<DamageApplication>()
            FOR EACH defender IN defendingSide.Units WHERE defender.Status == Active:
                target = SelectTarget(defender, attackingSide)
                IF target IS NOT NULL:
                    damage = CalculateDamage(defender, target)
                    damageApplications.Add(new DamageApplication(Target = target, DamageAmount = damage))
                END IF
            END FOR
            // Apply all calculated damage from defenders
            ApplyAllDamages(damageApplications, attackingSide)
            // Check for newly destroyed attackers
            CheckAllForDestruction(attackingSide) // Updates participant Status
        END IF

    END WHILE // End of combat loop

    // Determine results
    result = DetermineCombatResult(attackingSide, defendingSide, combatRound >= maxRounds)
    HandlePostCombat(result) // Calculate XP, Debris, Repair status etc.
    RETURN result

END FUNCTION


// --- Helper: Damage Calculation ---
FUNCTION CalculateDamage(attacker AS CombatParticipant, defender AS CombatParticipant) RETURNS float:
    attackPower = attacker.Definition.Attack // Base attack from definition
    defenderShield = defender.Definition.MaxShield // Base shield from definition

    // Apply tech/commander/other modifiers to attackPower and defenderShield here? TBD

    damageThroughShield = 0
    IF attacker.Definition.IsIonWeapon: // Check if attacker has Ion weapon property
        // Ion deals 50% damage directly to armour, 50% affected by shield
        directDamage = attackPower * 0.5
        shieldAffectedDamage = attackPower * 0.5
        damageThroughShield = Max(0, shieldAffectedDamage - defenderShield) + (shieldAffectedDamage * 0.01) // GDD formula applied to 50%
        totalDamage = directDamage + damageThroughShield
    ELSE:
        // Standard damage calculation
        damageThroughShield = Max(0, attackPower - defenderShield) + (attackPower * 0.01) // GDD Formula
        totalDamage = damageThroughShield
    END IF

    // Add randomness factor? e.g., +/- 10%? TBD
    RETURN totalDamage
END FUNCTION


// --- Helper: Target Selection ---
FUNCTION SelectTarget(attacker AS CombatParticipant, targetSide AS CombatSide) RETURNS CombatParticipant:
    // Simple initial logic: Choose a random active target
    activeTargets = targetSide.Units.Where(u => u.Status == Active)
    IF activeTargets.Count == 0:
        RETURN NULL
    END IF

    // GDD mentions targeting limits based on size - complex logic TBD
    // Needs definition of Unit Size first.
    // Example: IF attacker.IsFighter AND target.IsCapitalShip AND target.NumFightersTargeting >= MaxFightersPerTarget(target): RETURN NULL

    randomIndex = RandomInt(0, activeTargets.Count - 1)
    RETURN activeTargets[randomIndex]
    // More advanced: Prioritize threats? Lowest health? Specific counters?
END FUNCTION


// --- Helper: Apply Damage ---
// Structure to hold damage application details for processing after all units fire
CLASS DamageApplication:
    PROPERTY CombatParticipant Target
    PROPERTY float DamageAmount
END CLASS

FUNCTION ApplyAllDamages(damageList AS List<DamageApplication>, targetSide AS CombatSide):
    // Group damage by target to apply once
    groupedDamage = damageList.GroupBy(d => d.Target)
    FOR EACH group IN groupedDamage:
        target = group.Key
        totalDamageForTarget = group.Sum(d => d.DamageAmount)
        target.CurrentArmour = target.CurrentArmour - totalDamageForTarget
        LogInfo(target.Definition.Name + " takes " + totalDamageForTarget + " damage, remaining Armour: " + target.CurrentArmour)
    END FOR
END FUNCTION


// --- Helper: Check Destruction ---
FUNCTION CheckAllForDestruction(side AS CombatSide):
    FOR EACH unit IN side.Units WHERE unit.Status == Active:
        IF unit.CurrentArmour <= 0:
            unit.Status = Destroyed
            LogInfo(unit.Definition.Name + " destroyed!")
            // Trigger event for XP calculation, debris generation?
        // ELSE IF unit RequiresRepair AND unit.CurrentArmour < unit.Definition.MaxArmour: // GDD "Partial Damage/Repair" for Cruisers+ TBD
           // unit.Status = Damaged
           // LogInfo(unit.Definition.Name + " damaged, requires repair.")
        END IF
    END FOR
END FUNCTION


// --- Other Helpers (Conceptual) ---
FUNCTION AreBothSidesActive(sideA AS CombatSide, sideB AS CombatSide) RETURNS bool:
    // Return TRUE if both sides have at least one unit with Status == Active
END FUNCTION

FUNCTION DetermineCombatResult(sideA, sideB, timeoutReached) RETURNS CombatResult:
    // Determine winner based on remaining active units or timeout
END FUNCTION

FUNCTION HandlePostCombat(result AS CombatResult):
    // Calculate XP based on value destroyed
    // Calculate debris field?
    // Mark units needing repair (Status = Damaged)
END FUNCTION

FUNCTION InitializeCombatParticipants(side AS CombatSide):
    // Set CurrentArmour = Definition.MaxArmour, Status = Active for all units initially
END FUNCTION
```