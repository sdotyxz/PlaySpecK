## ADDED Requirements

### Requirement: Camera rotates around target horizontally
The camera SHALL continuously rotate around a target point on the horizontal plane (Y-axis rotation).

#### Scenario: Continuous orbit rotation
- **WHEN** the scene is running
- **THEN** the camera SHALL rotate around the target at the configured rotation speed

#### Scenario: Configurable rotation speed
- **WHEN** the rotation_speed parameter is set to 1.0
- **THEN** the camera SHALL complete one full orbit in approximately 6.28 seconds

### Requirement: Camera maintains constant distance from target
The camera SHALL maintain a fixed radius distance from the target point during rotation.

#### Scenario: Fixed orbit radius
- **WHEN** the camera is orbiting
- **THEN** the distance between camera and target SHALL remain constant at the configured radius

### Requirement: Camera always faces the target
The camera SHALL continuously orient itself to look at the target point.

#### Scenario: Camera looks at target
- **WHEN** the camera is at any position in its orbit
- **THEN** the camera SHALL be oriented to look at the target point

### Requirement: Orbit parameters are configurable
The camera orbit system SHALL expose configurable parameters via exported variables.

#### Scenario: Adjust rotation speed in editor
- **WHEN** a developer adjusts the rotation_speed in the Godot editor
- **THEN** the orbit speed SHALL update immediately without restarting

#### Scenario: Adjust orbit radius in editor
- **WHEN** a developer adjusts the orbit_radius in the Godot editor
- **THEN** the camera distance SHALL update immediately

#### Scenario: Adjust orbit height in editor
- **WHEN** a developer adjusts the orbit_height in the Godot editor
- **THEN** the camera vertical position SHALL update immediately
