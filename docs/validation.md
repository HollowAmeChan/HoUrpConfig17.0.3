# Config 回归检查

## 离线对照

在本仓库根目录运行以下 Python 3 片段。它对照四个整数及其生成宏，可在没有 Unity 的机器上检查漏生成和手工改头。配置值不要求等于默认值。

```python
from pathlib import Path
import re

src = Path("Runtime/ShaderConfig.cs").read_text(encoding="utf-8-sig")
hdr = Path("Runtime/ShaderConfig.cs.hlsl").read_text(encoding="utf-8-sig")
pairs = {
    "k_MaxVisibleLightCountLowEndMobile": "MAX_VISIBLE_LIGHT_COUNT_LOW_END_MOBILE",
    "k_MaxVisibleLightCountMobile": "MAX_VISIBLE_LIGHT_COUNT_MOBILE",
    "k_MaxVisibleLightCountDesktop": "MAX_VISIBLE_LIGHT_COUNT_DESKTOP",
    "k_UseDynamicBranchFogKeyword": "USE_DYNAMIC_BRANCH_FOG_KEYWORD",
}
for field, macro in pairs.items():
    cs = re.findall(r"^\s*public const int " + field + r"\s*=\s*(-?\d+)\s*;", src, re.M)
    hs = re.findall(r"^\s*#define\s+" + macro + r"\s+\((-?\d+)\)", hdr, re.M)
    if len(cs) != 1 or cs != hs:
        raise SystemExit(f"{field} {cs} / {macro} {hs}")
    if field == "k_UseDynamicBranchFogKeyword" and cs[0] not in ("0", "1"):
        raise SystemExit("Fog requires 0 or 1")
    print(macro, hs[0])
```

这段检查针对当前的整数字面量格式。若生成器更改格式，先复核格式和生成命令，再判断数值是否有误。新增常量时同步扩展对照表。

## 消费端与运行时

| 变更 | 验证方法 | 可观察结果 |
| --- | --- | --- |
| 依赖升级 | 在项目锁定的两包中比对 Config Runtime 的 `.asmdef.meta` GUID 和管线 Runtime 的 `references`。从 Shader 的 `Packages/` 路径定位生成头 | 类型与头文件均由同一来源提供。记录项目锁定的 Core、Config、URP 修订 |
| 灯光数或平台条件 | 目标设备记录 `SystemInfo.graphicsDeviceType` 与 `UniversalRenderPipeline.maxVisibleAdditionalLights`，比对同图形 API 编译的 `MAX_VISIBLE_LIGHTS` | 档位一致，检查附加灯数组、探针上限、Tile 和 Z Bin 的单位与尺寸 |
| 集群循环 | 保持相机、主灯及探针相同，比较预算前后各一盏局部灯。用帧捕获核对 `urp_TileBuffer`、`urp_ZBinBuffer`、探针数组与目标像素 | 缓冲绑定与编译声明匹配。区分灯被剔除、未命中 Tile、无阴影切片三种情况 |
| 雾分支 | 对同一受控 Pass 比较 0 和 1 两次生成及编译结果。用相同场景切换四种雾状态，再测目标设备开销 | 记录实际关键字声明、剥离后的变体、画面与 GPU 时间。额外检查移动 Vulkan 的地形和植被 |

只改某个平台时仍需验证至少一个未受影响的分支，尤其是 `SHADER_API_MOBILE` 和 GLCore、WebGPU 的重叠条件。只完成离线对照时，将目标编译、帧捕获和实机结果标为未验证。
