# 雾关键字与 Shader Includes

`Runtime/ShaderConfig.cs` 的 `ShaderOptions` 标有 `[GenerateHLSL]`。源文件决定 C# 常量，`Runtime/ShaderConfig.cs.hlsl` 将它们交给 Shader。单改任意一侧都会留下不一致的包。

## 雾变体与动态分支

| `k_UseDynamicBranchFogKeyword` | 配套 [Fog.hlsl](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/ShaderLibrary/Fog.hlsl) 的声明 | 评估重点 |
| --- | --- | --- |
| `0`（默认） | `#pragma multi_compile_fog` | 目标构建保留的变体与剥离结果 |
| `1` | `#pragma dynamic_branch _ FOG_LINEAR FOG_EXP FOG_EXP2` | 运行时开销与各雾模式的切换结果 |

只使用 0 或 1。HLSL 用 `#if` 判断非零，管线的编辑器辅助函数 `UseDynamicBranchFogKeyword()` 只把 1 识别为开启。该配置决定雾关键字的编译方式，场景雾开关、颜色和密度仍由项目控制。

[Lit.shader](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Shaders/Lit.shader) 等通过下列引用引入管线的声明。

```hlsl
#include_with_pragmas "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Fog.hlsl"
```

自定义 Pass 若写了独立的 `#pragma multi_compile_fog`，需单独检查是否跟随此开关。移动 Vulkan 还要检查 [TerrainLit](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Shaders/Terrain/TerrainLit.shader) 与 [SpeedTree8](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Shaders/Nature/SpeedTree8.shader) 对动态雾的条件分支。不要凭变体减少推断性能收益。

## 生成和交付

在项目实际引用的可写 Config 源码中编辑 [ShaderConfig.cs](../Runtime/ShaderConfig.cs)。等待 Unity 完成 C# 编译，执行 **Edit → Rendering → Generate Shader Includes**。检查本包的 [ShaderConfig.cs.hlsl](../Runtime/ShaderConfig.cs.hlsl) 变化，随源码一起交付，生成命令波及的其他包单独核对。

| C# 常量 | HLSL 宏 | 默认 |
| --- | --- | --- |
| `k_MaxVisibleLightCountLowEndMobile` | `MAX_VISIBLE_LIGHT_COUNT_LOW_END_MOBILE` | 16 |
| `k_MaxVisibleLightCountMobile` | `MAX_VISIBLE_LIGHT_COUNT_MOBILE` | 32 |
| `k_MaxVisibleLightCountDesktop` | `MAX_VISIBLE_LIGHT_COUNT_DESKTOP` | 256 |
| `k_UseDynamicBranchFogKeyword` | `USE_DYNAMIC_BRANCH_FOG_KEYWORD` | 0 |

**生成头没变化**　确认当前配置来源与编辑路径一致，C# 编译无错误且字段仍属于带生成标记的 `ShaderOptions`。生成文件顶部保留生成器说明，手改的内容会被下次生成覆盖。

**生成成功后**　使用目标图形 API 编译实际引用这些宏的 Shader。雾分别验证关闭、Linear、Exp、Exp2，灯光复查 [平台预算和派生布局](light-budget.md)。保存目标平台、图形 API、两包修订和测试场景，便于另一台设备重现。
