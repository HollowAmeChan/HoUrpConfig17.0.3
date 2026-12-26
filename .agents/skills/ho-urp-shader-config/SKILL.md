---
name: ho-urp-shader-config
description: 维护 HoURP Config 的可见附加灯光上限与雾关键字，定位 ShaderOptions、生成头、平台分档或 Forward+ 缓冲布局不一致的问题。
---

# 核对 HoURP Config

先确定项目实际解析的 `com.unity.render-pipelines.universal-config` 和 `com.unity.render-pipelines.universal`。当前 HoURP 清单没有自动引入 Config，C# 通过程序集 GUID 引用，Shader 通过完整包 ID 引用。按 [研发索引](../../../docs/README.md) 分辨缺包、选档和生成问题。

- **局部灯不足**　区分相机可见预算、传统 Forward 单物体上限、集群筛选和阴影图集。只在问题落到全局预算时修改 `Runtime/ShaderConfig.cs`。跨端对照 `maxVisibleAdditionalLights`、`Input.hlsl` 和 [派生布局](../../../Documentation~/light-budget.md)，特别检查非默认数字下的探针数、Tile 和 Z Bin。
- **雾变体异常**　追到目标 Pass 的 `#include_with_pragmas` 和 `Fog.hlsl`，检查目标图形 API。开关只用 0 或 1，不凭某个 Shader 的关键字推断全工程状态。
- **生成漂移**　按 [生成流程](../../../Documentation~/shader-includes.md) 在已接入的可写包运行 Unity 的 Generate Shader Includes，复核生成差异。不要手改生成头来掩盖 C# 编译或包解析错误。

运行 [离线核对脚本](../../../docs/validation.md)，再按受影响平台检查 Shader 编译与实际帧。`ConfigurationTest.ValidateConfiguration` 当前没有断言。报告两包修订、图形 API、实际数值和完成的检查。无法执行 Unity 时区分静态比对、待生成文件与待验证的设备行为。
