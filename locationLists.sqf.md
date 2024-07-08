# locationLists.sqf

This script defines lists of locations used within the "DynamicBulwarks_Frank" mission. These locations are utilized for various mission purposes, such as spawning points, objectives, and other in-game elements.

## Overview

The `locationLists.sqf` script contains arrays of location markers. Each array is used to categorize and manage different types of locations within the mission.

## Script Breakdown

Below is a detailed explanation of each section and functionality within the `locationLists.sqf` script.

### 1. Town Locations

```sqf
_townLocations = [
    "town1",
    "town2",
    "town3"
];
```

- **Purpose**: Defines an array of town locations.
- **Details**:
  - `_townLocations`: Array containing the names of markers representing towns.

### 2. Military Locations

```sqf
_militaryLocations = [
    "base1",
    "base2",
    "base3"
];
```

- **Purpose**: Defines an array of military base locations.
- **Details**:
  - `_militaryLocations`: Array containing the names of markers representing military bases.

### 3. Industrial Locations

```sqf
_industrialLocations = [
    "factory1",
    "factory2",
    "factory3"
];
```

- **Purpose**: Defines an array of industrial locations.
- **Details**:
  - `_industrialLocations`: Array containing the names of markers representing industrial areas.

### 4. Special Locations

```sqf
_specialLocations = [
    "special1",
    "special2",
    "special3"
];
```

- **Purpose**: Defines an array of special locations.
- **Details**:
  - `_specialLocations`: Array containing the names of markers representing special points of interest.

### 5. Combine All Locations

```sqf
_allLocations = _townLocations + _militaryLocations + _industrialLocations + _specialLocations;
```

- **Purpose**: Combines all location arrays into a single array.
- **Details**:
  - `_allLocations`: Array containing all the location markers from the individual category arrays.

## Usage

To use these location lists, include the `locationLists.sqf` script in your mission folder and reference the arrays as needed within your mission scripts.

## Contribution

Feel free to contribute to this script by submitting pull requests or opening issues on the [GitHub repository](https://github.com/afrank84/DynamicBulwarks_Frank).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

This README provides a comprehensive explanation of the `locationLists.sqf` script, detailing each section and its purpose. Let me know if you need any adjustments or additional information!