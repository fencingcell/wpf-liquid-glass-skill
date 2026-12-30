# WPF Liquid Glass Skill

把 DesktopWidgets 的 Windows WPF 液态玻璃实现与性能优化方法整理成一个 Agent Skill。适用于需要接入 HLSL 玻璃透镜、实时采样桌面壁纸，或定位卡顿和高占用的桌面小组件。

- [SKILL.md](SKILL.md) 是 Agent 入口，包含实现、移植与排查流程。
- [实现参考](references/implementation.md) 包含 WPF 接线、着色器寄存器、边缘外扩、混合 DPI 与降级。
- [性能排查参考](references/performance.md) 包含共享位图、采集节拍、帧交接、全屏与前后对照测量。

## 安装到 Cindy

克隆或下载本仓库，将含 `SKILL.md` 和 `references/` 的 `wpf-liquid-glass-skill` 文件夹放入使用项目的 `.agents/skills/`。新建或重启 Agent 会话后，可用 `/wpf-liquid-glass-skill` 调用，也可直接提出任务，例如「在这个 WPF 小组件加入随壁纸变化的液态玻璃」或「检查液态玻璃为何空闲时仍然占用 CPU」。

## 来源与许可

根据 DesktopWidgets 的 `76b9c15ca0d739da3e3850e4978e80cdaf63436f` 提取。采样频率是源项目的调度参数，实际速度取决于设备和壁纸。仓库使用 [MIT 许可](LICENSE)。[DesktopWidgets 源码](https://github.com/fencingcell/DesktopWidgets/tree/76b9c15ca0d739da3e3850e4978e80cdaf63436f)
