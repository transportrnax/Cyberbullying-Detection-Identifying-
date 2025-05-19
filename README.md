# CG-Project

A 3D graphics rendering project based on OpenGL, implemented using modern OpenGL techniques.

## Team Members

| Name | Student ID | Responsibilities |
|------|------------|-----------------|
| Xia Yixin | 2230026171 | Demo Record and Test function in the project |
| Yang Junya | 2230026188 | Code Implementation |
| Tao Manxi | 2230026145 | Demo Record and Search resources |
| Su Boxin | 2230026138 | Search resources and Test function in the project |

## Interaction Guide

- WASD: Camera movement
- Mouse: View control
- ESC: Exit program
- F: Toggle fullscreen mode

| Key | Action | Description |
|-----|--------|-------------|
| W | Move Forward | Move camera forward in the current direction |
| A | Move Left | Strafe camera left |
| S | Move Backward | Move camera backward |
| D | Move Right | Strafe camera right |
| H | Full Screen | Toggle fullscreen mode |
| ESC | Exit | Close the application |

## Project Structure

```python
GL-Project/
├── bin/                    # Build output directory
├── includes/              # Third-party library headers
├── src/
│   └── GL-Project/       # Main project code
│       ├── include/      # Project headers
│       │   ├── effects/  # Special effects
│       │   ├── objects/  # 3D objects
│       │   └── utils/    # Utility classes
│       ├── src/          # Source files
│       └── shaders/      # GLSL shader files
├── CMakeLists.txt        # CMake build configuration
└── run.sh               # Build and run script
```

### macOS Dependencies Installation

Install dependencies using Homebrew:

```bash
brew install glfw glew glm assimp freetype
```

## Build Instructions

### Building with CMake

1. Create build directory:

```bash
mkdir build
cd build
```

2. Configure project:

```bash
cmake ..
```

3. Build project:

```bash
make
```

### Building with Script

The project provides a `run.sh` script for quick building and running:

```bash
./run.sh src/GL-Project/main.cpp
```
