## Context

This change establishes a foundational 3D camera testing environment for the PlaySpecK Godot project. The project needs a reliable way to test orthographic camera systems with orbit controls before implementing more complex camera features. This test scene will serve as a visual validation tool and reusable template for future camera development.

Current state:
- PlaySpecK is a Godot 4.x project
- No existing camera test infrastructure
- Need to validate orthographic projection with specific 45-degree angle setup

Constraints:
- Must use Godot 4.x built-in nodes and features
- Should be self-contained (no external dependencies)
- Must not affect existing main.tscn scene

## Goals / Non-Goals

**Goals:**
- Create a standalone 3D test scene with visual reference (cube)
- Implement orthographic camera with 45-degree initial angle
- Build reusable camera orbit system around a target
- Provide adjustable rotation speed parameter
- Ensure proper lighting for visibility

**Non-Goals:**
- Complex camera behaviors (zoom, pan, manual control)
- Integration with main game scene
- Physics-based camera movement
- Multi-camera setups
- Save/load camera state

## Decisions

**1. Camera Node: Camera3D vs Camera3D + RemoteTransform3D**
- **Decision**: Use Camera3D directly attached to a Node3D parent for orbit
- **Rationale**: Simpler hierarchy, direct control via script. RemoteTransform adds unnecessary complexity for a test scene.
- **Alternative considered**: SpringArm3D - rejected as overkill for simple orbit rotation without collision detection needs.

**2. Orbit Implementation: Script-based vs Built-in FollowCamera**
- **Decision**: Custom GDScript implementation using _process(delta)
- **Rationale**: Full control over orbit parameters, educational value, no external dependencies
- **Alternative considered**: Godot 4 Camera3D built-ins - insufficient for custom orbit behavior

**3. Rotation Axis: Y-axis horizontal only vs full 3D orbit**
- **Decision**: Horizontal Y-axis rotation only
- **Rationale**: Matches proposal requirements, keeps implementation focused. Can extend later if needed.
- **Alternative considered**: Full spherical orbit with pitch - rejected to maintain simplicity

**4. Target Reference: MeshInstance3D cube vs Marker3D**
- **Decision**: Use visible MeshInstance3D with BoxMesh
- **Rationale**: Provides immediate visual feedback, serves as both target and reference point
- **Alternative considered**: Invisible Marker3D - rejected as provides no visual reference

**5. Camera Positioning: Mathematical orbit vs Scene tree positioning**
- **Decision**: Calculate position in script using trigonometry (radius + angle)
- **Rationale**: Precise control, easy to adjust distance and angle programmatically
- **Implementation**: position = target + Vector3(sin(angle) * radius, height, cos(angle) * radius)

## Risks / Trade-offs

**[Risk] Camera orbit might feel unnatural at certain speeds**
→ **Mitigation**: Expose rotation_speed as exported variable, default to comfortable 0.5 rad/s, allow runtime adjustment in editor

**[Risk] Orthographic size might not frame cube properly at all angles**
→ **Mitigation**: Set orthographic size based on cube size + margin (size = 2.5 for 1-unit cube), test at all rotation points

**[Risk] Scene might be accidentally modified and break tests**
→ **Mitigation**: Document expected scene structure, keep script self-contained with clear setup instructions

**[Trade-off] Simple implementation vs Feature richness**
- Accepting limited features (no zoom, no manual control) for clarity and maintainability

## Migration Plan

**Deployment:**
1. Create scenes/camera_test.tscn (new file - no conflicts)
2. Create scripts/camera_orbit.gd (new file - no conflicts)
3. Configure scene: add DirectionalLight3D, WorldEnvironment if needed
4. Test: Open scene, verify cube visible, camera rotates smoothly
5. Validate: Check orthographic projection settings, confirm 45-degree angle

**Rollback:**
- Delete scenes/camera_test.tscn
- Delete scripts/camera_orbit.gd
- No impact on existing scenes or configurations

## Open Questions

None - requirements are clear from proposal.
