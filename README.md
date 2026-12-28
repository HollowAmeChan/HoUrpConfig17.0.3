# Ho Universal Render Pipeline Config 17.0.3

HoURP 的编译期配置包。`ShaderOptions` 与生成的 HLSL 共同决定三档可见附加灯光预算和雾关键字策略。当前默认值为 **16 / 32 / 256**，雾使用 `multi_compile_fog`。

与 [HoURP 17.3.0](https://github.com/HollowAmeChan/HoUrp17.3.0) 配套时，先从 [Releases](https://github.com/HollowAmeChan/HoUrpConfig17.0.3/releases) 安装本包，再安装管线。包 ID 为 `com.unity.render-pipelines.universal-config`，依赖 SRP Core 17.3.0。

- [使用手册](Documentation~/index.md) · 平台分档、Forward+ 缓冲、雾变体与生成命令
- [研发索引](https://github.com/HollowAmeChan/HoUrpConfig17.0.3/blob/main/docs/README.md) · 消费端、回归检查与发布记录
- [维护技能](https://github.com/HollowAmeChan/HoUrpConfig17.0.3/blob/main/.agents/skills/ho-urp-shader-config/SKILL.md) · 核对 C#、生成头和实际管线的一致性

**[下载 AI 技能](https://github.com/HollowAmeChan/HoUrpConfig17.0.3/releases/latest)**　解压同页的 `HoUrpConfig17.0.3-Skills-v*.zip`，将 `ho-urp-shader-config` 文件夹复制到项目根目录的 `.agents/skills/`。

基于 Unity Technologies 的 Universal Render Pipeline Configuration Package 维护。上游归属及许可见 [LICENSE.md](LICENSE.md)。
