## ADDED Requirements

### Requirement: Scene contains a visual reference cube
The test scene SHALL contain a visible cube mesh at the center as a reference point.

#### Scenario: Cube exists at origin
- **WHEN** the scene is loaded
- **THEN** there SHALL be a MeshInstance3D at position (0, 0, 0)
- **AND** the mesh SHALL be a BoxMesh with size 1x1x1

#### Scenario: Cube is visible
- **WHEN** the scene is rendered
- **THEN** the cube SHALL be visible with a default material

### Requirement: Scene has appropriate lighting
The test scene SHALL have lighting configured to ensure the cube is visible.

#### Scenario: Directional light present
- **WHEN** the scene is loaded
- **THEN** there SHALL be a DirectionalLight3D in the scene
- **AND** the light SHALL illuminate the cube

### Requirement: Scene is self-contained
The test scene SHALL be a standalone scene file that can be opened and run independently.

#### Scenario: Scene opens correctly
- **WHEN** scenes/camera_test.tscn is opened in Godot
- **THEN** the scene SHALL load without errors
- **AND** the scene SHALL be runnable

### Requirement: Scene does not affect main scene
The test scene SHALL not modify or depend on the main project scene.

#### Scenario: Isolated scene
- **WHEN** the camera test scene is examined
- **THEN** it SHALL not reference main.tscn
- **AND** it SHALL not modify any global project settings

### Requirement: Scene is organized logically
The test scene SHALL have a clear node hierarchy.

#### Scenario: Node organization
- **WHEN** the scene tree is viewed
- **THEN** nodes SHALL be organized with descriptive names
- **AND** the root node SHALL be a Node3D named "CameraTest"
