## Why

为了在 PlaySpecK 项目中建立一个基础的 3D 相机测试环境，验证正交投影相机系统的工作效果，特别是 45 度俯视视角和围绕中心物体的轨道旋转功能。这是后续相机系统开发的基础测试场景。

## What Changes

- 创建 3D 测试场景 `scenes/camera_test.tscn`
- 在场景中心放置一个立方体（MeshInstance3D）作为视觉参考点
- 配置正交投影相机（Orthographic Camera）
- 设置相机初始位置：45 度俯视角度
- 实现相机围绕立方体的自动旋转功能（轨道旋转）
- 添加相机控制脚本，支持可调节的旋转速度
- 配置合适的环境光照，确保立方体可见

## Capabilities

### New Capabilities
- `camera-orbit`: 相机轨道旋转系统 - 支持围绕目标点的水平旋转
- `orthographic-camera-setup`: 正交相机配置 - 包含投影模式、尺寸、裁剪平面设置
- `test-scene-3d`: 3D 测试场景模板 - 可复用的基础 3D 测试环境

### Modified Capabilities
- 无

## Impact

- 新增场景文件：`scenes/camera_test.tscn`
- 新增脚本文件：`scripts/camera_orbit.gd`
- 新增场景资源可能需要添加到项目配置
- 不影响现有 `main.tscn` 场景
