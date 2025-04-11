# Design Prototype: Data Loading System

> [!NOTE]
> This pseudocode outlines the high-level logic for loading game definitions (Structures, Technologies, Units, etc.) from a single "basemod" JSON file at game startup, as required for Milestone 1 [*](Project-Milestones_Milestone-1-Foundation) and the data-driven architecture [*](Technical-Specifications_Key-Libraries-Patterns).

## Overview

The system locates a predefined JSON file, deserializes its content containing various definition lists (structures, techs, etc.) into corresponding C# objects, and registers these definitions into a central registry for game-wide access.

## Data Structures (Conceptual C#)

```csharp
// Represents the entire content of the JSON file
CLASS BaseModDefinitions:
    PROPERTY List<StructureDefinition> Structures
    PROPERTY List<TechnologyDefinition> Technologies
    PROPERTY List<UnitDefinition> Units
    PROPERTY List<DefenseDefinition> Defenses
    // ... potentially other lists like TerrainTypes, StartingConditions ...
END CLASS

// Represents a single structure definition (example)
CLASS StructureDefinition:
    PROPERTY string Id // Unique identifier (e.g., "UrbanStructures")
    PROPERTY string Name
    PROPERTY int BaseCreditsCost
    PROPERTY int EnergyRequirementPerLevel
    PROPERTY int PopulationRequirementPerLevel
    PROPERTY int AreaRequirementPerLevel
    // ... other properties like Tech Requirements, bonuses provided ...
END CLASS

// (Similar classes needed for TechnologyDefinition, UnitDefinition, DefenseDefinition, etc.)

// Central registry to hold loaded definitions
CLASS DefinitionRegistry:
    PROPERTY Dictionary<string, StructureDefinition> StructureDefinitions
    PROPERTY Dictionary<string, TechnologyDefinition> TechnologyDefinitions
    PROPERTY Dictionary<string, UnitDefinition> UnitDefinitions
    PROPERTY Dictionary<string, DefenseDefinition> DefenseDefinitions
    // ... other dictionaries ...

    METHOD RegisterStructure(StructureDefinition definition)
    METHOD RegisterTechnology(TechnologyDefinition definition)
    // ... other registration methods ...

    METHOD GetStructure(string id)
    METHOD GetTechnology(string id)
    // ... other getter methods ...
END CLASS
```

# Pseudocode Logic

```csharp
// Main entry point, likely called during game initialization
FUNCTION LoadBaseGameDefinitions(filePath AS string, registry AS DefinitionRegistry):
    // 1. Find and Read File
    IF FileExists(filePath) IS FALSE:
        LogError("Base definition file not found at: " + filePath)
        RETURN FAILURE // Or throw exception
    END IF

    jsonContent = ReadAllText(filePath)
    IF IsNullOrEmpty(jsonContent):
        LogError("Base definition file is empty: " + filePath)
        RETURN FAILURE // Or throw exception
    END IF

    // 2. Deserialize Root Object
    TRY:
        loadedData = DeserializeFromJson<BaseModDefinitions>(jsonContent)
    CATCH JsonParseException as ex:
        LogError("Failed to parse base definition file. Invalid JSON format. Error: " + ex.Message)
        RETURN FAILURE // Or throw exception
    END TRY

    IF loadedData IS NULL:
        LogError("Deserialization resulted in null object.")
        RETURN FAILURE
    END IF

    // 3. Register Definitions (with basic duplicate ID check)
    success = TRUE

    // Register Structures
    IF loadedData.Structures IS NOT NULL:
        FOR EACH definition IN loadedData.Structures:
            IF registry.StructureDefinitions.ContainsKey(definition.Id):
                LogWarning("Duplicate Structure ID found, skipping: " + definition.Id)
                success = FALSE // Or handle differently (e.g., override)
            ELSE IF IsValid(definition): // Basic validation check
                registry.RegisterStructure(definition)
            ELSE:
                LogWarning("Invalid Structure definition skipped, ID: " + definition.Id)
                success = FALSE
            END IF
        END FOR
    ELSE:
        LogWarning("No 'Structures' section found in definition file.")
        // Decide if this is an error or acceptable
    END IF

    // Register Technologies (similar loop and checks)
    IF loadedData.Technologies IS NOT NULL:
        FOR EACH definition IN loadedData.Technologies:
            // ... check for duplicates, validity, register ...
        END FOR
    ELSE:
        LogWarning("No 'Technologies' section found...")
    END IF

    // Register Units (similar loop and checks)
    IF loadedData.Units IS NOT NULL:
         FOR EACH definition in loadedData.Units:
              // ... check for duplicates, validity, register ...
          END FOR
    ELSE:
        LogWarning("No 'Units' section found...")
    END IF

    // Register Defenses (similar loop and checks)
    IF loadedData.Defenses IS NOT NULL:
         FOR EACH definition in loadedData.Defenses:
              // ... check for duplicates, validity, register ...
          END FOR
    ELSE:
        LogWarning("No 'Defenses' section found...")
    END IF

    // ... Register other definition types similarly ...

    // 4. Return Status
    IF success:
        LogInfo("Base game definitions loaded successfully.")
        RETURN SUCCESS
    ELSE:
        LogError("Base game definitions loaded with one or more issues (see warnings).")
        RETURN PARTIAL_SUCCESS // Or FAILURE depending on severity
    END IF

END FUNCTION

// Helper for basic validation (example)
FUNCTION IsValid(definition AS StructureDefinition):
    IF IsNullOrEmpty(definition.Id): RETURN FALSE
    IF IsNullOrEmpty(definition.Name): RETURN FALSE
    IF definition.BaseCreditsCost < 0: RETURN FALSE
    // ... add more checks for required fields based on GDD ...
    RETURN TRUE
END FUNCTION

// (Similar IsValid functions for other definition types)
```