## ADDED Requirements

### Requirement: Camera uses orthographic projection
The camera SHALL be configured with orthographic projection mode.

#### Scenario: Orthographic projection enabled
- **WHEN** the scene is loaded
- **THEN** the Camera3D SHALL have projection set to PROJECTION_ORTHOGONAL

### Requirement: Camera has appropriate orthographic size
The camera SHALL have an orthographic size that frames the reference cube properly.

#### Scenario: Cube is fully visible
- **WHEN** the scene is viewed from any angle
- **THEN** the reference cube SHALL be fully visible within the camera frustum

### Requirement: Camera initial position is 45 degrees
The camera SHALL be positioned at a 45-degree angle from horizontal as its initial state.

#### Scenario: Initial 45-degree angle
- **WHEN** the scene starts
- **THEN** the camera height and radius SHALL create a 45-degree elevation angle (height ≈ radius)

### Requirement: Camera has proper clipping planes
The camera SHALL have near and far clipping planes configured for the test scene scale.

#### Scenario: Clipping planes configured
- **WHEN** the scene is loaded
- **THEN** the near clipping plane SHALL be 0.1 units
- **AND** the far clipping plane SHALL be 1000 units

### Requirement: Camera node hierarchy is organized
The camera SHALL be properly organized in the scene tree with a clear parent-child relationship.

#### Scenario: Camera hierarchy
- **WHEN** the scene tree is examined
- **THEN** the Camera3D SHALL be a child of an orbit controller node
- **AND** the Camera3D SHALL have the orbit script attached
