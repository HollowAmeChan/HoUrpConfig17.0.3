# 可见附加灯光预算与 Forward+ 布局

[ShaderOptions](../Runtime/ShaderConfig.cs) 定义三档常量。HoURP 在 C# 的 [maxVisibleAdditionalLights](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/UniversalRenderPipeline.cs) 与 Shader 的 [MAX_VISIBLE_LIGHTS](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Input.hlsl) 分别选档。预判结果要看目标图形 API 和平台宏，仅看设备名称容易误判。

## 默认分档

依表从上到下命中第一项。表中 C# 常量省略前缀 `k_MaxVisibleLightCount`，HLSL 宏省略 `MAX_VISIBLE_LIGHT_COUNT_`。

| 值 | C# / HLSL 后缀 | C# 选档 | Shader 选档 |
| --- | --- | --- | --- |
| 16 | `LowEndMobile` / `LOW_END_MOBILE` | 移动标记生效，使用 OpenGLES3 且最低 GLES 版本 ≤ 3.0 | `SHADER_API_MOBILE` 且 `SHADER_API_GLES30` |
| 32 | `Mobile` / `MOBILE` | 其余移动平台，或 OpenGLCore、OpenGLES3、WebGPU | `MOBILE`、`GLES3`、`WEBGPU` 任一，或 `GLCORE` 且排除 `SWITCH`、`SWITCH2`，这些宏均带 `SHADER_API_` 前缀 |
| 256 | `Desktop` / `DESKTOP` | 其余情况 | 其余情况 |

例如桌面使用 OpenGLCore 时走 32 档。移动平台的 Vulkan 通常也走 32 档。C# 的移动标记取自 `GraphicsSettings.HasShaderDefine(BuiltinShaderDefine.SHADER_API_MOBILE)`，涉及切换构建目标时应按实际编译结果复核。

## 三种容易混淆的限制

- **相机剔除**　[UniversalRenderer](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/UniversalRenderer.cs) 对集群灯光循环使用当前档位，主灯计入其中。传统 Forward 多预留一个主灯位置。非集群 Deferred 使用单独的剔除上限 `0xFFFF`，不代表附加灯数组也有这么大。
- **可见附加灯**　生成灯光数据时，从可见灯集合中扣除实际存在的主灯，再将附加灯数量限制到当前档位。附加灯阴影还受图集、灯光阴影设置和相机请求限制。
- **单物体 Forward 光照**　`maxPerObjectLights` 为 8，实际还取 URP Asset 的 Per Object Limit 与 8 中较小者。单纯把桌面预算改大不会突破这个上限。Forward+ 使用集群灯光循环。

## 调整预算时的联动

设当前档位为 `N`。C# 按 `ceil(N / 32) × 32` 计算 `lightsPerTile`，按 `min(N, 64)` 计算可见反射探针上限。HLSL 采用分段宏。下表给出默认设置下二者对齐后的声明值。

| N | `lightsPerTile` / `MAX_LIGHTS_PER_TILE` | Tile 缓冲（`float4`） | Z Bin 缓冲（`float4`） | 反射探针 |
| --- | --- | --- | --- | --- |
| 16 | 32 | 1024 | 1024 | 16 |
| 32 | 32 | 1024 | 1024 | 32 |
| 256 | 256 | 4096 | 1024 | 64 |

实际运行时，[ForwardLights](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/ForwardLights.cs) 用当前本地灯数与可用反射探针数之和计算 `wordsPerTile`，每 32 项占一个字，再按分辨率、视图数和缓冲容量调整 Tile 宽度。表中的分档常量不能直接当作每个 Tile 的实际灯数。

**不能只对照生成头里的数字。** 例如把 32 档改为 48，C# 的 `lightsPerTile` 变为 64、探针上限变为 48，当前 HLSL 分支却得到 48 和 64。此时即使生成头已同步，也需一并检查并对齐管线的派生公式。

检查 [Input.hlsl](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Input.hlsl) 中的 `MAX_LIGHTS_PER_TILE`、`MAX_TILE_VEC4S`、`MAX_ZBIN_VEC4S`、`MAX_REFLECTION_PROBES`，以及 `ForwardLights` 的分配。C# 的 Tile 与 Z Bin 容量以 32 位字计，与 `float4` 对比时要除以 4。附加灯阴影列表按桌面常量分配，修改各档相对大小也要复核 [AdditionalLightsShadowCasterPass](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Runtime/Passes/AdditionalLightsShadowCasterPass.cs)。

验收时用同一相机分别测试预算以内、临界点和超限场景，固定主灯、阴影、材质和光照层，比较 Forward 与 Forward+ 的可见灯数、物体受光及反射探针。变更生成流程见 [Shader Includes](shader-includes.md)。
