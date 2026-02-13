## 1. Project Structure Setup

- [ ] 1.1 Create scenes/ directory if not exists
- [ ] 1.2 Create scripts/ directory if not exists

## 2. Camera Orbit Script

- [ ] 2.1 Create scripts/camera_orbit.gd with class_name CameraOrbit
- [ ] 2.2 Add exported variables: rotation_speed (float, default 0.5), orbit_radius (float, default 10.0), orbit_height (float, default 10.0)
- [ ] 2.3 Add target_node export (Node3D) for orbit center
- [ ] 2.4 Implement _ready() to initialize camera position based on radius and height
- [ ] 2.5 Implement _process(delta) to update rotation angle and recalculate position
- [ ] 2.6 Implement position calculation using trigonometry: x = sin(angle) * radius, z = cos(angle) * radius, y = height
- [ ] 2.7 Add look_at() call to orient camera toward target each frame

## 3. Test Scene Creation

- [ ] 3.1 Create scenes/camera_test.tscn with Node3D root named "CameraTest"
- [ ] 3.2 Add MeshInstance3D child named "ReferenceCube" at (0, 0, 0)
- [ ] 3.3 Configure ReferenceCube with BoxMesh (size 1x1x1) and default material
- [ ] 3.4 Add Node3D child named "OrbitController" at (0, 0, 0)
- [ ] 3.5 Add Camera3D as child of OrbitController named "Camera"
- [ ] 3.6 Attach scripts/camera_orbit.gd to OrbitController
- [ ] 3.7 Set Camera projection to PROJECTION_ORTHOGONAL
- [ ] 3.8 Set Camera orthographic size to 2.5
- [ ] 3.9 Set Camera near clipping to 0.1 and far to 1000
- [ ] 3.10 Configure OrbitController target_node to point to ReferenceCube
- [ ] 3.11 Set initial orbit parameters: radius=10, height=10 (45-degree angle)

## 4. Lighting and Environment

- [ ] 4.1 Add DirectionalLight3D to scene with appropriate rotation for visibility
- [ ] 4.2 Configure DirectionalLight3D energy and color for good visibility
- [ ] 4.3 Add WorldEnvironment if needed for background color

## 5. Testing and Validation

- [ ] 5.1 Open scene in Godot and verify no errors on load
- [ ] 5.2 Run scene and verify cube is visible and centered
- [ ] 5.3 Verify camera is rotating smoothly around the cube
- [ ] 5.4 Verify camera maintains 45-degree angle (height ≈ radius)
- [ ] 5.5 Test rotation_speed adjustment in editor (change value, verify speed changes)
- [ ] 5.6 Test orbit_radius adjustment in editor
- [ ] 5.7 Verify orthographic projection is working (no perspective distortion)
- [ ] 5.8 Confirm scene does not affect main.tscn (no shared resources modified)

## 6. Documentation

- [ ] 6.1 Add script header comment explaining CameraOrbit usage
- [ ] 6.2 Document exported variables with comments
