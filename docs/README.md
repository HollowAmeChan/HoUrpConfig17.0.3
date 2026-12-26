# HoURP Config 研发索引

[当前手册](../Documentation~/index.md) 定义项目侧的选档和生成流程。这里跟踪跨仓库引用与验收依据。对具体工程复查时，以项目锁定的 HoURP 修订为准，下面的管线源码链接指向主线。

## 改动与影响

| 任务 | 本包 | HoURP 消费端 |
| --- | --- | --- |
| 处理缺失的类型、程序集或头文件 | [包清单](../package.json)、[程序集与 GUID](../Runtime/Unity.RenderPipelines.Universal.Config.Runtime.asmdef.meta) | [Runtime.asmdef](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/Unity.RenderPipelines.Universal.Runtime.asmdef) 以 GUID 引用 Config。HLSL 以完整包 ID 引用 |
| 修改平台容量 | [ShaderOptions](../Runtime/ShaderConfig.cs)、[生成头](../Runtime/ShaderConfig.cs.hlsl) | [UniversalRenderPipeline](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/UniversalRenderPipeline.cs) 决定 CPU 档位，[Input.hlsl](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Input.hlsl) 决定 Shader 数组和集群常量 |
| 调整集群预算 | [派生公式](../Documentation~/light-budget.md) | [ForwardLights](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/ForwardLights.cs)、[Clustering.hlsl](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Clustering.hlsl)、[反射图集](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/ReflectionProbeManager.cs) |
| 修改雾编译策略 | [生成与交付](../Documentation~/shader-includes.md) | [Fog.hlsl](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Fog.hlsl) 和引用它的具体 Pass，含 Shader Graph 生成结果 |

## 可复现验证

[常量核对及目标平台检查](validation.md) 提供离线对照脚本与实际渲染检查。现有 [ConfigurationTest.ValidateConfiguration](../Tests/Editor/ConfigurationTest.cs) 方法体为空，测试显示绿色仍需独立检查生成文件和 Shader 编译结果。

工程使用错误包时，先核对解析来源和 GUID。当前 HoURP 的 `package.json` 未列 Config，`Runtime.asmdef` 仍引用本包。修改本包版本号无法修复工程的依赖解析。

## 历史与交付

[CHANGELOG](../CHANGELOG.md) 保留 Unity 上游版本历史。[版本标记](../version_info.json) 和 [发布说明](../.github/RELEASING.md) 对应 Ho 日期发行批次。对照变更时同时记录管线和 Config 的来源提交。自动化维护可用 [ho-urp-shader-config](../.agents/skills/ho-urp-shader-config/SKILL.md)。
