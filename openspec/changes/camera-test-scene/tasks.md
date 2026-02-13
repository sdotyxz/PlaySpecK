## 1. 项目结构设置

- [ ] 1.1 如果不存在则创建 scenes/ 目录
- [ ] 1.2 如果不存在则创建 scripts/ 目录

## 2. 相机轨道脚本

- [ ] 2.1 创建 scripts/camera_orbit.gd，包含 class_name CameraOrbit
- [ ] 2.2 添加导出变量：rotation_speed（浮点数，默认 0.5）、orbit_radius（浮点数，默认 10.0）、orbit_height（浮点数，默认 10.0）
- [ ] 2.3 添加 target_node 导出（Node3D）作为轨道中心
- [ ] 2.4 实现 _ready() 以根据半径和高度初始化相机位置
- [ ] 2.5 实现 _process(delta) 以更新旋转角度并重新计算位置
- [ ] 2.6 使用三角函数实现位置计算：x = sin(angle) * radius, z = cos(angle) * radius, y = height
- [ ] 2.7 添加 look_at() 调用以每帧将相机朝向目标

## 3. 测试场景创建

- [ ] 3.1 创建 scenes/camera_test.tscn，根节点为 Node3D，命名为 "CameraTest"
- [ ] 3.2 添加 MeshInstance3D 子节点，命名为 "ReferenceCube"，位于 (0, 0, 0)
- [ ] 3.3 配置 ReferenceCube 使用 BoxMesh（尺寸 1x1x1）和默认材质
- [ ] 3.4 添加 Node3D 子节点，命名为 "OrbitController"，位于 (0, 0, 0)
- [ ] 3.5 在 OrbitController 下添加 Camera3D 子节点，命名为 "Camera"
- [ ] 3.6 将 scripts/camera_orbit.gd 附加到 OrbitController
- [ ] 3.7 设置 Camera 投影为 PROJECTION_ORTHOGONAL
- [ ] 3.8 设置 Camera 正交尺寸为 2.5
- [ ] 3.9 设置 Camera 近裁剪为 0.1，远裁剪为 1000
- [ ] 3.10 配置 OrbitController 的 target_node 指向 ReferenceCube
- [ ] 3.11 设置初始轨道参数：radius=10, height=10（45 度角）

## 4. 照明和环境

- [ ] 4.1 添加 DirectionalLight3D 到场景，旋转适当以确保可见性
- [ ] 4.2 配置 DirectionalLight3D 的能量和颜色以获得良好的可见性
- [ ] 4.3 如有需要添加 WorldEnvironment 用于背景颜色

## 5. 测试和验证

- [ ] 5.1 在 Godot 中打开场景，验证加载无错误
- [ ] 5.2 运行场景，验证立方体可见且居中
- [ ] 5.3 验证相机平滑地围绕立方体旋转
- [ ] 5.4 验证相机保持 45 度角（高度 ≈ 半径）
- [ ] 5.5 在编辑器中测试 rotation_speed 调整（更改值，验证速度变化）
- [ ] 5.6 在编辑器中测试 orbit_radius 调整
- [ ] 5.7 验证正交投影正常工作（无透视畸变）
- [ ] 5.8 确认场景不影响 main.tscn（未修改共享资源）

## 6. 文档

- [ ] 6.1 添加脚本头部注释，说明 CameraOrbit 的用法
- [ ] 6.2 为导出变量添加注释说明
