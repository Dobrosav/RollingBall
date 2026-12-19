# RollingBall

A **JavaFX physics simulation** featuring a ball rolling through an arena with holes, obstacles, and camera controls. Built as a laboratory project (`lab2`) demonstrating JavaFX 3D graphics, animation loops, and user interaction.

## Features

- **Physics-Based Ball Movement**: Realistic rolling with velocity, friction, and collision detection
- **Arena Environment**: Configurable arena with walls, holes, and boundaries
- **Camera Controls**: Pan-and-zoom camera for viewing the simulation
- **Timer System**: Frame-based update loop with precise timing
- **Orientation Mapping**: Input handling for ball direction control
- **JavaFX 15**: Modern JavaFX with FXML support
- **Maven Build**: Standardized project structure

## Tech Stack

- **Language**: Java 15
- **UI Framework**: JavaFX 15 (Controls + FXML)
- **Build Tool**: Apache Maven
- **Testing**: JUnit 5 (Jupiter)

## Project Structure

```
RollingBall/
├── src/
│   └── main/
│       └── java/
│           └── com/example/lab2/
│               ├── SuperMain.java              # Application entry point
│               ├── Main.java                   # Alternative entry
│               ├── Form.java                   # Main UI form/controller
│               ├── Utilities.java              # Helper functions
│               ├── arena/
│               │   ├── Arena.java              # Arena boundaries & layout
│               │   ├── Ball.java               # Ball physics & rendering
│               │   └── Hole.java               # Hazard zones
│               ├── camera/
│               │   └── PanAndZoomCamera.java   # Camera controller
│               ├── hub/
│               │   └── OrientationMap.java     # Input → direction mapping
│               └── timer/
│                   ├── Timer.java              # Timer interface
│                   ├── TimerSecond.java        # Second-based timer
│                   └── Updatable.java          # Update callback interface
├── pom.xml                                     # Maven configuration
└── README.md
```

## Prerequisites

- **Java JDK 15** or higher (Java 11+ should work with JavaFX modules)
- **Apache Maven** 3.6+

## Building

```bash
mvn clean compile
```

## Running

### Option 1: JavaFX Maven Plugin (Recommended)

```bash
mvn javafx:run
```

This uses the configured `SuperMain` class as entry point.

### Option 2: Executable JAR

```bash
mvn clean package
java -jar target/lab2-1.0-SNAPSHOT.jar
```

*Note: Requires JavaFX modules on module path if running non-shaded JAR.*

## Key Components

| Class | Purpose |
|-------|---------|
| `SuperMain` | Primary entry point, launches JavaFX application |
| `Form` | Main controller, manages scene graph and game loop |
| `Arena` | Defines play area, walls, collision boundaries |
| `Ball` | Physics body: position, velocity, rotation, rendering |
| `Hole` | Circular hazards that end the game |
| `PanAndZoomCamera` | Mouse-controlled camera (drag to pan, scroll to zoom) |
| `OrientationMap` | Maps keyboard/mouse input to ball force vectors |
| `Timer` / `TimerSecond` | Fixed-timestep simulation loop |

## Physics Model

- **Integration**: Semi-implicit Euler for stability
- **Forces**: User input → acceleration → velocity → position
- **Friction**: Velocity damping per frame
- **Collisions**: Circle-rectangle (walls) and circle-circle (holes)
- **Constraints**: Ball clamped within arena bounds

## Controls

| Input | Action |
|-------|--------|
| **Arrow Keys / WASD** | Apply force to ball |
| **Mouse Drag** | Pan camera |
| **Mouse Scroll** | Zoom camera |
| **R** | Reset ball position (if implemented) |

## Development

### Running Tests

```bash
mvn test
```

### IDE Setup

1. Import as Maven project
2. Configure JDK 15+
3. Ensure JavaFX plugin for FXML support (if used)

## Academic Context

This project was developed as **Laboratory Exercise 2** (`lab2`) for a **Computer Graphics / Game Development** course, demonstrating:

- JavaFX scene graph manipulation
- Animation loop implementation
- 2D physics simulation
- Camera/viewport management
- Input handling and mapping

## License

Educational / Academic project.

---

*Physics-based ball rolling simulation in JavaFX.*