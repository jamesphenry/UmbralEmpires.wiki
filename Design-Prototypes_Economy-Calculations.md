# Design Prototype: Economy & Resource Calculations

> [!NOTE]
> This pseudocode outlines the high-level logic for calculating key base and empire statistics related to economy and resources, as defined in [*](Economy-Resources_Key-Stats-Limits). These calculations will likely be performed periodically (e.g., hourly ticks) or when changes occur (e.g., structure completion).

## Overview

These functions calculate values like income, capacity, and limits based on a base's structures, the astro's properties, and researched technologies. Assumes access to loaded definitions [*](Design-Prototypes_Data-Loading) and current game state (e.g., `base.Structures` which lists built structures and their levels).

## Data Structures (Conceptual C# - Expanded)

```csharp
CLASS Base:
    PROPERTY List<BuiltStructure> Structures // List of structures built on this base (ID, Level)
    PROPERTY Astro OwningAstro // Reference to the astro this base is on
    // ... other base state properties ...
END CLASS

CLASS BuiltStructure:
    PROPERTY string DefinitionId // ID linking to StructureDefinition
    PROPERTY int Level
END CLASS

CLASS Astro:
    PROPERTY AstroStats Stats // Base stats derived from terrain + position
END CLASS

CLASS AstroStats:
    PROPERTY int MetalPotential
    PROPERTY int GasPotential
    PROPERTY int CrystalPotential
    PROPERTY int SolarEnergyPotential
    PROPERTY int Fertility
    PROPERTY int Area
END CLASS

CLASS StructureDefinition: // As defined in Data Loading prototype
    // ... Id, Name, BaseCreditsCost, Requirements, etc. ...
    // Properties defining effects:
    PROPERTY int EconomyBonus
    PROPERTY int EnergyProduction // Base value if applicable (e.g., Fusion Plant)
    PROPERTY bool UsesSolar // True if output depends on Astro Solar stat
    PROPERTY bool UsesGas // True if output depends on Astro Gas stat
    PROPERTY bool UsesCrystal // True if output depends on Astro Crystal stat
    PROPERTY bool UsesMetal // True if output depends on Astro Metal stat (for Prod/Const bonus)
    PROPERTY int BaseConstructionBonus // e.g., 2 for Robotic Factory
    PROPERTY int BaseProductionBonus // e.g., 2 for Shipyard, 8 for Orbital Shipyard
    PROPERTY int BaseResearchBonus // e.g., 8 for Research Lab
    PROPERTY int PopulationCapacityBonus // e.g., 10 for Orbital Base
    PROPERTY int AreaCapacityBonus // e.g., 5 for Terraform
    PROPERTY bool AddsPopCapacityByFertility // True for Urban Structures
    PROPERTY bool IncreasesAstroFertility // True for Biosphere Mod
END CLASS

CLASS EmpireState: // Represents overall player state
    PROPERTY List<Base> PlayerBases
    PROPERTY Dictionary<string, int> ResearchedTechLevels // TechId, Level
END CLASS

// Assumes DefinitionRegistry exists as per Data Loading prototype
```

# Pseudocode Logic

```csharp
// --- Income Calculation ---
FUNCTION CalculateBaseCreditsIncome(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    totalEconomy = 0
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            // Direct economy bonus
            totalEconomy = totalEconomy + (definition.EconomyBonus * builtStructure.Level)

            // Crystal bonus (example)
            IF definition.UsesCrystal:
                 astro = base.OwningAstro
                 totalEconomy = totalEconomy + (astro.Stats.CrystalPotential * builtStructure.Level)
            END IF
             // Note: Original game had complex formulas, simplified here to direct bonuses per level based on GDD Structure List interpretation
        END IF
    END FOR
    RETURN totalEconomy
END FUNCTION

// --- Energy Balance ---
FUNCTION CalculateBaseEnergyProduction(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    production = 5 // Base production
    astro = base.OwningAstro
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            // Fixed production
            production = production + (definition.EnergyProduction * builtStructure.Level)
            // Solar dependent
            IF definition.UsesSolar:
                production = production + (astro.Stats.SolarEnergyPotential * builtStructure.Level)
            END IF
            // Gas dependent
            IF definition.UsesGas:
                production = production + (astro.Stats.GasPotential * builtStructure.Level)
            END IF
        END IF
    END FOR
    RETURN production
END FUNCTION

FUNCTION CalculateBaseEnergyConsumption(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    consumption = 0
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            consumption = consumption + (definition.EnergyRequirementPerLevel * builtStructure.Level)
        END IF
    END FOR
    // Also add consumption from Defenses using similar logic
    // FOR EACH builtDefense IN base.Defenses ...
    RETURN consumption
END FUNCTION

// --- Construction Capacity ---
FUNCTION CalculateBaseConstructionCapacity(base AS Base, empire AS EmpireState, registry AS DefinitionRegistry) RETURNS int:
    baseValue = 15
    structureBonuses = 0
    astro = base.OwningAstro
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
             // Metal bonus
            IF definition.UsesMetal:
                 structureBonuses = structureBonuses + (astro.Stats.MetalPotential * builtStructure.Level)
            END IF
            // Direct construction bonus
            structureBonuses = structureBonuses + (definition.BaseConstructionBonus * builtStructure.Level)
        END IF
    END FOR

    cyberneticsLevel = empire.ResearchedTechLevels.GetValueOrDefault("Cybernetics", 0)
    cyberneticsMultiplier = 1.0 + (0.05 * cyberneticsLevel)

    capacity = RoundDown((baseValue + structureBonuses) * cyberneticsMultiplier)
    RETURN capacity
END FUNCTION

// --- Production Capacity ---
FUNCTION CalculateBaseProductionCapacity(base AS Base, empire AS EmpireState, registry AS DefinitionRegistry) RETURNS int:
    baseValue = 0 // Starts at 0
    structureBonuses = 0
    astro = base.OwningAstro
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
             // Metal bonus (shared with construction)
            IF definition.UsesMetal:
                 structureBonuses = structureBonuses + (astro.Stats.MetalPotential * builtStructure.Level)
            END IF
            // Direct construction bonus (shared with construction)
            structureBonuses = structureBonuses + (definition.BaseConstructionBonus * builtStructure.Level)
            // Direct production bonus (Shipyards, etc.)
            structureBonuses = structureBonuses + (definition.BaseProductionBonus * builtStructure.Level)
        END IF
    END FOR

    cyberneticsLevel = empire.ResearchedTechLevels.GetValueOrDefault("Cybernetics", 0)
    cyberneticsMultiplier = 1.0 + (0.05 * cyberneticsLevel)

    capacity = RoundDown((baseValue + structureBonuses) * cyberneticsMultiplier)
    RETURN capacity
END FUNCTION

// --- Research Capacity ---
FUNCTION CalculateBaseResearchCapacity(base AS Base, empire AS EmpireState, registry AS DefinitionRegistry) RETURNS int:
    baseValue = 0 // Starts at 0
    structureBonuses = 0
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL AND definition.Id == "ResearchLabs": // Or check based on BaseResearchBonus > 0
             structureBonuses = structureBonuses + (definition.BaseResearchBonus * builtStructure.Level) // e.g., 8 * Level
        END IF
    END FOR

    aiTechLevel = empire.ResearchedTechLevels.GetValueOrDefault("ArtificialIntelligence", 0)
    aiMultiplier = 1.0 + (0.05 * aiTechLevel)

    // GDD Note: Research might use capacity of initiating base OR highest OR empire total?
    // Assuming calculation is PER BASE for now.
    capacity = RoundDown((baseValue + structureBonuses) * aiMultiplier)
    RETURN capacity
END FUNCTION

// --- Population Limit ---
FUNCTION CalculateCurrentAstroFertility(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    astro = base.OwningAstro
    currentFertility = astro.Stats.Fertility
    // Check for Biosphere Mods
    FOR EACH builtStructure IN base.Structures:
         definition = registry.GetStructure(builtStructure.DefinitionId)
         IF definition IS NOT NULL AND definition.IncreasesAstroFertility: // Biosphere Mod
              currentFertility = currentFertility + (1 * builtStructure.Level) // Adds +1 per level
         END IF
    END FOR
    RETURN currentFertility
END FUNCTION

FUNCTION CalculateBaseMaxPopulation(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    maxPop = 0
    currentFertility = CalculateCurrentAstroFertility(base, registry)
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            IF definition.AddsPopCapacityByFertility: // Urban Structures
                maxPop = maxPop + (currentFertility * builtStructure.Level)
            ELSE: // Other structures adding fixed pop capacity (Orbital Base)
                maxPop = maxPop + (definition.PopulationCapacityBonus * builtStructure.Level)
            END IF
        END IF
    END FOR
    RETURN maxPop
END FUNCTION

FUNCTION CalculateBaseUsedPopulation(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    usedPop = 0
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            usedPop = usedPop + (definition.PopulationRequirementPerLevel * builtStructure.Level)
        END IF
    END FOR
    // Add used pop from Defenses
    // FOR EACH builtDefense IN base.Defenses ...
    RETURN usedPop
END FUNCTION

// --- Area Limit ---
FUNCTION CalculateBaseMaxArea(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    astro = base.OwningAstro
    maxArea = astro.Stats.Area
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            maxArea = maxArea + (definition.AreaCapacityBonus * builtStructure.Level) // Terraform, Multi-Level Platforms
        END IF
    END FOR
    RETURN maxArea
END FUNCTION

FUNCTION CalculateBaseUsedArea(base AS Base, registry AS DefinitionRegistry) RETURNS int:
    usedArea = 0
    FOR EACH builtStructure IN base.Structures:
        definition = registry.GetStructure(builtStructure.DefinitionId)
        IF definition IS NOT NULL:
            usedArea = usedArea + (definition.AreaRequirementPerLevel * builtStructure.Level)
        END IF
    END FOR
    // Defenses might take area? Check Defense List GDD again. Assume 0 for now.
    RETURN usedArea
END FUNCTION

// --- Fleet Size Limit ---
FUNCTION CalculateEmpireFleetSizeLimit(empire AS EmpireState, registry AS DefinitionRegistry) RETURNS int:
    totalProductionCapacity = 0
    FOR EACH base IN empire.PlayerBases:
        totalProductionCapacity = totalProductionCapacity + CalculateBaseProductionCapacity(base, empire, registry)
    END FOR

    maxFleetSize = totalProductionCapacity * 2500
    RETURN maxFleetSize
END FUNCTION

// Calculate Current Fleet Value would involve summing credit costs of all existing units (needs Unit Definitions)

```