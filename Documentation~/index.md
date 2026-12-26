# HoURP Config · 编译期配置

`com.unity.render-pipelines.universal-config` 提供 C# 与 HLSL 共用的全项目常量。灯光配置改变运行时数组、剔除预算和着色器布局。雾配置改变接入 `Fog.hlsl` 的 Pass 如何编译关键字。

| 用途 | 当前值 | 消费位置 |
| --- | --- | --- |
| [可见附加灯光预算](light-budget.md) | 低端移动 16、移动与 WebGPU 等 32、桌面默认 256 | `UniversalRenderPipeline.maxVisibleAdditionalLights` 与 `MAX_VISIBLE_LIGHTS` |
| [雾关键字](shader-includes.md) | `k_UseDynamicBranchFogKeyword = 0` | `ShaderLibrary/Fog.hlsl` 选择 `multi_compile_fog` |
| [生成与交付](shader-includes.md#生成和交付) | C# 源与 HLSL 头成对发布 | `Edit → Rendering → Generate Shader Includes` |

## 配套与版本识别

[本包清单](../package.json) 保留 Config **17.0.3** 和 Unity **6000.0** 的包元数据，显式依赖 **SRP Core 17.3.0**。与 [HoURP 17.3.0](https://github.com/HollowAmeChan/HoUrp17.3.0/blob/main/Documentation~/index.md) 一起使用时，按管线的 **Unity 6000.3** 基线配置项目。两包的小版本差异符合当前依赖声明。

**直接使用**　从 [Config Releases](https://github.com/HollowAmeChan/HoUrpConfig17.0.3/releases) 获取 `.tgz`，在 Package Manager 用 `Install package from tarball` 安装，然后安装 HoURP。当前 HoURP 的清单没有自动引入 Config，运行时程序集和 Shader 会直接引用本包。

**修改配置**　让项目通过本地包引用可写的 Config 源码目录。已有同 ID 的 Unity 包时切换来源，避免两套程序集和头文件共存。临时修改 `Library/PackageCache` 容易在重新解析包时丢失。

**识别安装来源**　用 Package Manager 或 `Packages/packages-lock.json` 确认所选来源，再查 [version_info.json](../version_info.json) 的仓库、发布标签与提交。`dev` 表示源码版本，核对实际检出的修订。`17.0.3` 本身无法区分上游版本与 Ho 发行批次。

## 从故障定位配置层

| 现象 | 优先检查 |
| --- | --- |
| 找不到 `ShaderOptions` 或 `ShaderConfig.cs.hlsl` | 核对 Config 包 ID、[Runtime 程序集](../Runtime/Unity.RenderPipelines.Universal.Config.Runtime.asmdef) 和 [生成头](../Runtime/ShaderConfig.cs.hlsl) 是否来自同一包 |
| 只有个别物体受灯数不足 | 检查 Forward 的 Per Object Limit、Lighting 模式和灯光层。全局可见灯光预算与单物体预算分开计算 |
| 编辑器正常，目标设备灯光或探针异常 | 对照目标图形 API 的 CPU 分支、Shader 宏和 [Forward+ 缓冲派生值](light-budget.md#调整预算时的联动) |
| 雾设置改了，仍有旧变体 | 检查生成头和实际 Pass 的 `#include_with_pragmas`。独立声明雾关键字的 Shader 可以有自己的策略 |

## 上游与接口

保留 Unity 的 [URP Config 说明](https://docs.unity3d.com/Manual/urp/URP-Config-Package.html)、[URP 用户手册](https://docs.unity3d.com/Manual/urp/urp-introduction.html) 和 [包内脚本 API 入口](api_index.md)。Ho 管线的实际分档见本手册及配套源码。
