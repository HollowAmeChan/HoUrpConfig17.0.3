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

## 验收后清理

- 需要临时产物时，新建本任务独占的目录，登记路径和借用方，交付另存。只读排查不删文件。
- 保留配置源、配套生成头、平台选档和编译对照。所有消费包验收结束后再清离线试生成物与编译副本，保留共享工具链和全局缓存。
- 只按登记清单逐项核对真实绝对路径、目录内容、跨对话交接、任务队列、进程和锁。路径越界、涉及符号链接或目录联接、混有外来文件或未交付改动、仍在用或归属不清时跳过。进程退出不代表借用结束。不要停其他任务或清扫共享目录。
- 验收通过、确认交付不依赖临时目录且所有借用方已释放后，直接删除本轮独占且不再需要的临时工程及缓存、逐帧图和验证视频。保留正式工程、源文件、恢复备份和用户指定内容。待复核或验收未过时保留现场。清后复查交付引用，简述结果及跳过原因。
