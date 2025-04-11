# Design Prototype: Base Building Process

> [!NOTE]
> This pseudocode outlines the high-level logic for managing the structure build queue at a base, handling resource checks, calculating costs/times, and processing construction completion, as described in [*](Base-Building-Management_Structures-Overview).

## Overview

The process involves adding requested builds to a queue, validating resource/limit availability (predictively and at start time), managing active construction timers, and applying effects upon completion. This assumes a game loop or ticker calls an update function periodically.

## Data Structures (Conceptual C#)

```csharp
CLASS Player:
    PROPERTY int Credits
    PROPERTY EmpireState Empire // Contains tech levels, list of bases etc.
END CLASS

CLASS Base:
    PROPERTY List<BuiltStructure> Structures
    PROPERTY List<BuildQueueItem> BuildQueue // Max 5 items
    PROPERTY BuildQueueItem CurrentlyBuilding // Item actively under construction
    PROPERTY Astro OwningAstro
    // Calculated Stats (updated when needed)
    PROPERTY int CurrentConstructionCapacity
    PROPERTY int CurrentEnergyProduction
    PROPERTY int CurrentEnergyConsumption
    PROPERTY int CurrentMaxPopulation
    PROPERTY int CurrentUsedPopulation
    PROPERTY int CurrentMaxArea
    PROPERTY int CurrentUsedArea
END CLASS

CLASS BuildQueueItem:
    PROPERTY string StructureDefinitionId
    PROPERTY int TargetLevel
    PROPERTY int CalculatedCost // Store cost when added?
    PROPERTY float CalculatedTime // Store total time when added?
    PROPERTY float RemainingTime // Time left for active construction
    PROPERTY QueueItemStatus Status // e.g., Queued, Building, Paused
END CLASS

// Assumes StructureDefinition, Astro, EmpireState, DefinitionRegistry exist as per previous prototypes
```

# Pseudocode Logic

```csharp
// --- Called by UI when player initiates build/upgrade ---
FUNCTION EnqueueStructureBuild(player AS Player, base AS Base, structureIdToBuild AS string, registry AS DefinitionRegistry) RETURNS StatusResult:
    IF base.BuildQueue.Count >= 5:
        RETURN FAILURE("Build queue is full (max 5).")
    END IF

    definition = registry.GetStructure(structureIdToBuild)
    IF definition IS NULL:
        RETURN FAILURE("Structure definition not found: " + structureIdToBuild)
    END IF

    // Determine target level (current level + 1)
    currentLevel = 0
    existing = FindStructureInBase(base, structureIdToBuild)
    IF existing IS NOT NULL:
        currentLevel = existing.Level
    END IF
    targetLevel = currentLevel + 1

    // Check Technology Requirements
    IF NOT CheckTechRequirements(player.Empire, definition.RequiresTechnology): // Assumes RequiresTechnology is parsed list
         RETURN FAILURE("Technology requirements not met.")
    END IF

    // Calculate Cost and Time (Based on target level)
    cost = CalculateStructureCost(definition, targetLevel)
    base.CurrentConstructionCapacity = CalculateBaseConstructionCapacity(base, player.Empire, registry) // Ensure capacity is current
    buildTime = CalculateBuildTime(cost, base.CurrentConstructionCapacity) // In hours? Convert to seconds?

    // *** Predictive Validation (Complex Part) ***
    // Needs to simulate the completion of items currently in queue + the new item.
    // For each step in simulation:
    //   - Check if Energy/Pop/Area limits would be exceeded AT THE TIME this item would complete.
    //   - This requires calculating future resource states based on queued item completions.
    //   - If prediction fails, return FAILURE("Predicted resource/limit conflict.").
    // --> SIMPLIFICATION for initial pseudocode: Perform check against CURRENT limits + demands of item itself.
    // --> NOTE: This simplification is NOT robust as per GDD spec. Full predictive check is hard.
    energyDemand = definition.EnergyRequirementPerLevel * targetLevel // Total demand at target level
    popDemand = definition.PopulationRequirementPerLevel * targetLevel
    areaDemand = definition.AreaRequirementPerLevel * targetLevel
    // (Need functions to get CURRENT max/used energy/pop/area - assume available on 'base')
    IF (base.CurrentEnergyConsumption + definition.EnergyRequirementPerLevel) > base.CurrentEnergyProduction: // Simplified check
         // RETURN FAILURE("Insufficient Energy for new level.") // Predictive would check future state
    END IF
    IF (base.CurrentUsedPopulation + definition.PopulationRequirementPerLevel) > base.CurrentMaxPopulation: // Simplified check
         // RETURN FAILURE("Insufficient Population for new level.")
    END IF
     IF (base.CurrentUsedArea + definition.AreaRequirementPerLevel) > base.CurrentMaxArea: // Simplified check
         // RETURN FAILURE("Insufficient Area for new level.")
    END IF
    // --- End Predictive Validation Section ---

    // Add to queue
    newItem = new BuildQueueItem(
        StructureDefinitionId = structureIdToBuild,
        TargetLevel = targetLevel,
        CalculatedCost = cost,
        CalculatedTime = buildTime * 3600, // Assuming time is hours, convert to seconds
        RemainingTime = buildTime * 3600,
        Status = Queued
    )
    base.BuildQueue.Add(newItem)
    RETURN SUCCESS("Structure added to build queue.")

END FUNCTION

// --- Cost & Time Calculations ---
FUNCTION CalculateStructureCost(definition AS StructureDefinition, level AS int) RETURNS int:
    // Cost(Level L) = floor(BaseCost * (1.5 ^ (L - 1)))
    baseCost = definition.BaseCreditsCost
    cost = Floor(baseCost * Power(1.5, level - 1))
    RETURN cost
END FUNCTION

FUNCTION CalculateBuildTime(cost AS int, capacity AS int) RETURNS float: // Returns time in hours
    IF capacity <= 0:
        RETURN Infinity // Or a very large number / handle error
    END IF
    timeHours = (float)cost / capacity
    RETURN timeHours
END FUNCTION


// --- Called periodically by game loop/ticker ---
FUNCTION UpdateBaseConstruction(base AS Base, player AS Player, timeDelta AS float, registry AS DefinitionRegistry): // timeDelta in seconds
    // 1. Update Active Construction
    IF base.CurrentlyBuilding IS NOT NULL:
        base.CurrentlyBuilding.RemainingTime = base.CurrentlyBuilding.RemainingTime - timeDelta

        // 2. Handle Completion
        IF base.CurrentlyBuilding.RemainingTime <= 0:
            completedItem = base.CurrentlyBuilding
            LogInfo("Construction complete: " + completedItem.StructureDefinitionId + " Level " + completedItem.TargetLevel)

            // Apply Effects: Find or add structure and set its level
            structure = FindStructureInBase(base, completedItem.StructureDefinitionId)
            IF structure IS NULL:
                structure = new BuiltStructure(DefinitionId = completedItem.StructureDefinitionId, Level = completedItem.TargetLevel)
                base.Structures.Add(structure)
            ELSE:
                structure.Level = completedItem.TargetLevel
            END IF

            base.CurrentlyBuilding = NULL

            // Trigger recalculation of base stats affected by the new structure level
            RecalculateBaseStats(base, player.Empire, registry)

        END IF
    END IF

    // 3. Start Next Queued Item (if idle and queue has items)
    IF base.CurrentlyBuilding IS NULL AND base.BuildQueue.Count > 0:
        // Check if queue is paused (e.g., due to insufficient funds previously)
        // IF base.QueueStatus IS Paused AND CanAfford(player, base.BuildQueue[0].CalculatedCost):
        //    base.QueueStatus = Running
        // ELSE IF base.QueueStatus IS Paused:
        //    RETURN // Still paused, do nothing
        // END IF

        nextItem = base.BuildQueue[0] // Get first item

        // Perform Final Validation (Credits, Limits at THIS moment)
        cost = nextItem.CalculatedCost
        definition = registry.GetStructure(nextItem.StructureDefinitionId) // Needed for limit check
        targetLevel = nextItem.TargetLevel // Needed for limit check

        // Recalculate current limits/usage before check
        RecalculateBaseStats(base, player.Empire, registry)

        canAfford = player.Credits >= cost
        limitsOk = TRUE
        IF (base.CurrentEnergyConsumption + definition.EnergyRequirementPerLevel) > base.CurrentEnergyProduction: limitsOk = FALSE
        IF (base.CurrentUsedPopulation + definition.PopulationRequirementPerLevel) > base.CurrentMaxPopulation: limitsOk = FALSE
        IF (base.CurrentUsedArea + definition.AreaRequirementPerLevel) > base.CurrentMaxArea: limitsOk = FALSE

        IF canAfford AND limitsOk:
            LogInfo("Starting construction: " + nextItem.StructureDefinitionId + " Level " + nextItem.TargetLevel)
            player.Credits = player.Credits - cost
            base.CurrentlyBuilding = nextItem
            base.CurrentlyBuilding.Status = Building
            base.BuildQueue.RemoveAt(0) // Dequeue
        ELSE IF NOT canAfford:
            LogWarning("Cannot start " + nextItem.StructureDefinitionId + ": Insufficient Credits. Pausing queue.")
            // base.QueueStatus = Paused // Need mechanism to pause/resume queue
        ELSE: // Limits not okay
            LogError("Cannot start " + nextItem.StructureDefinitionId + ": Resource/Limit conflict detected at start time. Item removed?")
            // Handle this scenario - maybe remove item? Notify player? This shouldn't happen if predictive check was perfect.
            base.BuildQueue.RemoveAt(0) // Remove problematic item for now
        END IF
    END IF

END FUNCTION

// --- Helper Functions (Conceptual) ---
FUNCTION FindStructureInBase(base AS Base, structureId AS string) RETURNS BuiltStructure:
    // Find and return BuiltStructure with matching DefinitionId, or NULL
END FUNCTION

FUNCTION CheckTechRequirements(empire AS EmpireState, requiredTechs AS List<TechRequirement>) RETURNS bool:
    // Check if all tech levels in requiredTechs are met in empire.ResearchedTechLevels
END FUNCTION

FUNCTION RecalculateBaseStats(base AS Base, empire AS EmpireState, registry AS DefinitionRegistry):
    base.CurrentConstructionCapacity = CalculateBaseConstructionCapacity(base, empire, registry)
    base.CurrentProductionCapacity = CalculateBaseProductionCapacity(base, empire, registry) // If needed elsewhere
    base.CurrentResearchCapacity = CalculateBaseResearchCapacity(base, empire, registry) // If needed elsewhere
    base.CurrentEnergyProduction = CalculateBaseEnergyProduction(base, registry)
    base.CurrentEnergyConsumption = CalculateBaseEnergyConsumption(base, registry)
    base.CurrentMaxPopulation = CalculateBaseMaxPopulation(base, registry)
    base.CurrentUsedPopulation = CalculateBaseUsedPopulation(base, registry)
    base.CurrentMaxArea = CalculateBaseMaxArea(base, registry)
    base.CurrentUsedArea = CalculateBaseUsedArea(base, registry)
    // Update UI potentially?
END FUNCTION
```