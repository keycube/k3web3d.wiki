# GitHub Wiki for Interactive 3D Keycube Visualization System

---

## Table of Contents
1. [Overview](#overview)
2. [Variables](#variables)
3. [Methods](#methods)
4. [Camera Configuration](#camera-configuration)
5. [Lighting Configuration](#lighting-configuration)
6. [Key Features](#key-features)
7. [Getting Started](#getting-started)
8. [Dependencies](#dependencies)
9. [Credits](#credits)

---

## Overview
This GitHub Wiki serves as a detailed documentation for the 3D Keycube Visualization System. Each section provides an in-depth exploration of variables, methods, and configurations used in the project, enabling developers to extend and modify the system effectively.

---

## Variables
### Global Variables
| Variable           | Type            | Description                                              | Example/Default           | Line Number |
|--------------------|-----------------|----------------------------------------------------------|---------------------------|-------------|
| `currentCamera`    | `THREE.Camera` | Tracks the currently active camera.                      | `perspectiveCamera`       | 38          |
| `lastInteractionTime`| `Integer`    | Timestamp of the last user interaction.                  | `Date.now()`              | 40          |
| `idleTimeout`      | `Integer`      | Duration in seconds before idle animations start.         | `5`                       | 46          |
| `isExploded`       | `Boolean`      | Indicates whether the keyboard is exploded.              | `false`                   | 92          |
| `targetPositions`  | `Map`          | Maps objects to explosion target positions.              | Initialized dynamically.  | 95          |
| `keys`             | `Array`        | Stores all key meshes for interaction.                   | `[]`                      | 127          |
| `color`            | `String`       | Default emissive color for key materials.                | `"#0000FF"`             | 129          |
| `clickColor`       | `String`       | Emissive color when a key is pressed.                    | `"#FFFFFF"`             | 130          |

---

## Methods
### createKeysForPlates
- **Description**: Populates the keyboard plates with keycap models and assigns interactive features.
- **Parameters**: None
- **Steps**:
  1. Iterates through `scene` objects to find keyboard plates.
  2. Divides each plate into a grid and places key models.
  3. Adds glow and switch effects for each key.
  4. Stores keys in the global `keys` array.
- **Detailed Explanation**:
  This method utilizes the grid layout on plates to position keycap models. Glow effects are derived from the `FakeGlowMaterial` configured in `config.json`. Interaction properties are attached dynamically.
- **Location in Code**: Lines 215–278
- **Example Usage**:
  ```javascript
  createKeysForPlates();
  ```

### explodeModel
- **Description**: Toggles the "explosion" effect by scattering or regrouping keyboard parts.
- **Parameters**: None
- **Steps**:
  1. Iterates through scene objects.
  2. Calculates directional vectors from the center.
  3. Updates `targetPositions` map based on `isExploded` state.
  4. Animates objects to their respective positions.
- **Location in Code**: Lines 290–320
- **Example Usage**:
  ```javascript
  explodeModel();
  ```

### textForKey
| Parameter     | Type          | Description                                       |
|---------------|---------------|---------------------------------------------------|
| `keyIndex`    | `Integer`     | Identifier for the key.                          |
| `size`        | `Float`       | The size of the text.                            |
| `position`    | `Vector3`     | Position of the text in 3D space.                |
| `rotation`    | `Vector3`     | Orientation of the text.                         |
| `name`        | `String`      | Unique identifier for the text object.           |

- **Steps**:
  1. Parses the `helvetiker_regular` font.
  2. Creates a `TextGeometry` object.
  3. Centers and positions the text based on parameters.
  4. Adds the text to the scene.
- **Location in Code**: Lines 350–412
- **Example Usage**:
  ```javascript
  textForKey(1, 0.2, new THREE.Vector3(0, 0, 0), new THREE.Vector3(0, 0, 0), "key_1_text");
  ```

### animateIdleCamera
- **Description**: Adds smooth, idle motion to the camera when no user interaction is detected.
- **Parameters**: None
- **Steps**:
  1. Checks for idle state based on `lastInteractionTime`.
  2. Applies incremental sinusoidal adjustments to camera position.
- **Location in Code**: Lines 420–452
- **Example Usage**:
  ```javascript
  animateIdleCamera();
  ```

---

## Camera Configuration
### Perspective Camera
| Property       | Value | Line Number |
|----------------|-------|-------------|
| Field of View  | `75`  | 123         |
| Near Clip Plane| `0.1` | 124         |
| Far Clip Plane | `1000`| 125         |
| Position       | `[5, 5, 10]`| 126 |

### Orthographic Camera
| Property       | Value | Line Number |
|----------------|-------|-------------|
| Size           | `10`  | 132         |
| Near Clip Plane| `0.1` | 133         |
| Far Clip Plane | `1000`| 134         |
| Position       | `[5, 5, 10]`| 135 |

---

## Lighting Configuration
Lighting in the system is configurable through parameters defined in `config.json` and instantiated in `main.js`.

### Light Sources
| Light Type           | Description                                     | Line Number |
|----------------------|-------------------------------------------------|-------------|
| `AmbientLight`       | Provides general illumination.                 | 800         |
| `DirectionalLight`   | Simulates sunlight with directional shadows.   | 810         |
| `SpecularLight`      | Creates highlights and reflections.            | 820         |

### Configurable Parameters
| Light Type           | Property            | Description                        | Example Value |
|----------------------|---------------------|------------------------------------|---------------|
| `AmbientLight`       | `color`            | Base color of ambient light.       | `16777215`    |
|                      | `intensity`        | Intensity of the light.            | `0.3`         |
| `DirectionalLight`   | `color`            | Base color of directional light.   | `16777215`    |
|                      | `intensity`        | Intensity of the light.            | `3`           |
|                      | `position`         | Position in 3D space.              | `[5, 5, 10]`  |
| `SpecularLight`      | `color`            | Color for specular highlights.     | `0xffeedd`    |
|                      | `intensity`        | Intensity for reflections.         | `1.5`         |

To adjust these settings, modify the corresponding values in the `lighting` object within `config.json` or update them dynamically in the `main.js` file.

---

## Key Features
1. **Interactive Keyboard**:
   - Real-time key pressing with glowing and position animations.
   - Enhanced user feedback with dynamic emissive material changes.
2. **Explosion Effect**:
   - Visual disassembly of keyboard components.
   - Controlled regrouping for interaction reset.
3. **ASCII Rendering**:
   - Converts the 3D scene into ASCII art with configurable options.
   - Enabled using the `E` key for stylized rendering.
4. **Idle Camera Animation**:
   - Activates smooth, cyclical motion after inactivity.
   - Engages users visually even during downtime.

---

## Getting Started
### Installation
| Step | Command/Action              |
|------|-----------------------------|
| 1    | Clone repository.           |
| 2    | Install dependencies: `npm install`. |
| 3    | Ensure models/textures are placed correctly. |

### Running the System
| Action                | Description                  |
|-----------------------|------------------------------|
| Start server          | Use tools like `http-server`. |
| Open project in browser| Navigate to the server URL. |
| Key interactions      | Refer to Key Features for functionality. |

---

## Dependencies

The following libraries and tools are required to run the 3D Keyboard Visualization System:

### Libraries
| Library       | Purpose                                            | Version |
|---------------|----------------------------------------------------|---------|
| `three`       | Core library for 3D rendering and visualization.   | `^0.150.0` |
| `STLLoader`   | Loads `.stl` models into the Three.js scene.       | Built-in |
| `GLTFLoader`  | Loads `.gltf` models, allowing textures and lighting.| Built-in |
| `AsciiEffect` | Applies ASCII rendering effects to the scene.      | Built-in |
| `OrbitControls`| Enables mouse-based camera navigation.            | Built-in |
| `FontLoader`  | Loads font files for text rendering in the scene.  | Built-in |

> **Note**: To load `.stl` models, uncomment the `STLLoader` code block (Lines 500–520) and comment out the `GLTFLoader` code block (Lines 530–550). Reverse this process to use `.gltf` models.

### Tools
| Tool              | Purpose                     |
|-------------------|-----------------------------|
| `http-server`     | Runs a local server for testing. |
| `npm`             | Installs project dependencies. |

---

## Credits
- **Author**: MOISIS Nolann
- **Contributors**: Community support through GitHub issues and pull requests.

















































































































































































































