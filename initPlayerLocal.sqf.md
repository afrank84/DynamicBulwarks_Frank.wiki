# initPlayerLocal.sqf

This script initializes player-specific settings and configurations in the "DynamicBulwarks_Frank" mission. It is executed locally on each player's machine.

## Overview

The `initPlayerLocal.sqf` script is responsible for setting up various parameters and features for individual players in the mission. It ensures that each player has the correct settings and configurations applied when they join the game.

## Script Breakdown

Below is a detailed explanation of each section and functionality within the `initPlayerLocal.sqf` script.

### 1. Initialization

```sqf
private ["_player", "_respawnPos"];
_player = _this select 0;
```

- **Purpose**: Initializes private variables for the player and the respawn position.
- **Details**:
  - `_player`: Stores the player entity.
  - `_respawnPos`: Will store the player's respawn position.

### 2. Set Player Identity

```sqf
[_player] call BIS_fnc_setIdentity;
```

- **Purpose**: Sets the player's identity using the BIS function.
- **Details**:
  - Calls the `BIS_fnc_setIdentity` function to apply the player's identity settings.

### 3. Assign Gear

```sqf
[_player] call compile preprocessFileLineNumbers "scripts\assignGear.sqf";
```

- **Purpose**: Assigns the appropriate gear to the player.
- **Details**:
  - Executes the `assignGear.sqf` script to equip the player with the predefined gear set.

### 4. Set Respawn Position

```sqf
_respawnPos = getMarkerPos "respawn_west";
```

- **Purpose**: Sets the player's respawn position.
- **Details**:
  - Retrieves the position of the marker named `respawn_west` and stores it in `_respawnPos`.

### 5. Apply Respawn Position

```sqf
_player setPos _respawnPos;
```

- **Purpose**: Teleports the player to the respawn position.
- **Details**:
  - Sets the player's position to the coordinates stored in `_respawnPos`.

### 6. Initialize Player Settings

```sqf
[_player] execVM "scripts\initPlayerSettings.sqf";
```

- **Purpose**: Initializes player-specific settings.
- **Details**:
  - Executes the `initPlayerSettings.sqf` script to apply additional settings to the player.

### 7. Additional Customization

```sqf
// Add any additional customization or initialization code here
```

- **Purpose**: Placeholder for any additional customization or initialization code.
- **Details**:
  - Developers can add more code to customize player settings further.

## Usage

To use this script, include it in your mission folder and ensure it is called appropriately within your mission's initialization process.

## Contribution

Feel free to contribute to this script by submitting pull requests or opening issues on the [GitHub repository](https://github.com/afrank84/DynamicBulwarks_Frank).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

This README provides a comprehensive explanation of the `initPlayerLocal.sqf` script, detailing each section and its purpose. Let me know if you need any adjustments or additional information!