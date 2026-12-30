# 实现参考

## 两层视觉树

应用内的玻璃从宿主已有场景取得输入。独立桌面小组件在 Win32 层定位 Wallpaper Engine、`WorkerW` 或 `Progman`，用 `PrintWindow` 输出到顶向下的 32 位 DIB。DesktopWidgets 先传 `PW_RENDERFULLCONTENT`，调用失败时退回普通标志，再用稀疏采样识别疑似黑帧。深色壁纸也可能被启发式判错，应在黑色场景验证。捕获目标随桌面版本和壁纸程序变化时保留静态背景及主题画刷降级。

WPF 层让背景矩形使用共享 `ImageSource`、独立 `ImageBrush` 和 `ShaderEffect`，并关闭背景矩形的命中测试。前景使用普通 WPF 内容，保持文字清晰、按钮和滑条可操作。`CrystalLiquid` 在透镜可用时清掉普通底色和边框，由着色器输出材质。回退时隐藏透镜矩形并恢复主题画刷和边框。若项目已有 DWM 模糊材质，保持它的现有模式切换逻辑。

## 从窗口位置得到采样区域

将窗口内容的屏幕原点、尺寸与背景帧矩形统一到物理像素。独立窗口可用窗口客户区到屏幕的物理像素位置与当前设备变换，保留虚拟桌面的负坐标。混合 DPI 时验证跨屏原点和大小，尤其是主屏左侧及上方的显示器。DesktopWidgets 使用 WPF 的 `TransformToDevice`、相对 `ImageBrush.Viewbox` 和 `26` 物理像素的外扩作为起点。

单轴计算示意如下。两轴独立处理，示意覆盖完整外扩区域。

```text
requestedStart = cardScreenStart - padding
requestedSize  = cardScreenSize + 2 * padding
viewStart      = (requestedStart - frameScreenStart) / frameScreenSize
viewSize       = requestedSize / frameScreenSize
shaderBaseUV   = (padding + cardUV * cardScreenSize) / requestedSize
```

视口贴近帧边界时，让着色器按**实际**裁剪后的视口计算输入偏移和比例。有效区域不足时，可钳住局部采样或减弱该侧折射。固定对称 margin 只适合两侧外扩完整的视口。窗口移动、尺寸、DPI、帧矩形或帧源变化时重算，普通像素帧更新沿用原视口。纯色壁纸不易暴露错位，先用带网格和斜线的图案验证。

## HLSL 和 WPF 接线

DesktopWidgets 用 Windows 的 `d3dcompiler_47.dll` 将 HLSL 编译为 `ps_3_0`，将流交给 WPF `PixelShader` 并冻结后共享。接线时用 `RegisterPixelShaderSamplerProperty` 注册 `s0`，每组四元数依赖属性用对应的 `PixelShaderConstantCallback(index)`，构造后调用 `UpdateShaderValue`。编译成功只代表字节码可加载，仍需在目标渲染环境验证效果与降级。

| 寄存器 | DesktopWidgets 布局 |
| --- | --- |
| `s0` | 已裁好外扩区域的背景输入 |
| `c0` | 卡片宽、高、圆角半径、倒角宽度 |
| `c1` | 归一化指针 X/Y、悬停强度、按压强度 |
| `c2` | 折射强度、色散强度、色调不透明度、亮色主题标志 |
| `c3` | 两轴归一化 margin、环境光 R/G |
| `c4` | 环境光 B、环境光强度、编辑状态、保留量 |
| `c5` | 归一化辉光中心 X/Y、半径比例、强度比例 |

1. 由圆角矩形 SDF 得到透明度与轮廓法线。源项目用有限差分估算法线，`saturate(0.5 - distance)` 生成过渡覆盖，透明区域提前返回。
2. 从轮廓向内按距离衰减倒角斜率，用法线偏移底图。中心趋于平坦。按 RGB 施加略有差别的偏移，并按归一化指针位置加局部扰动。
3. 采样后叠加烟熏或浅色衰减、主题色、可定位的柔和辉光及沿轮廓衰减的高光。用预乘-alpha 输出 `float4(color * mask, mask)`。宿主代码里的 `20` 圆角与 `22` 倒角按卡片布局坐标传入，和用于采集区域的 `26` 物理像素属于不同坐标空间。

## 源码位置

- [液态玻璃着色器与 WPF 注册](https://github.com/fencingcell/DesktopWidgets/blob/76b9c15ca0d739da3e3850e4978e80cdaf63436f/src/DesktopWidgets.App/Effects/LiquidGlassLensEffect.cs)
- [运行时 HLSL 编译](https://github.com/fencingcell/DesktopWidgets/blob/76b9c15ca0d739da3e3850e4978e80cdaf63436f/src/DesktopWidgets.Win32/Graphics/HlslShaderCompiler.cs)
- [窗口接线、取景和交互](https://github.com/fencingcell/DesktopWidgets/blob/76b9c15ca0d739da3e3850e4978e80cdaf63436f/src/DesktopWidgets.App/Views/WidgetWindowBase.cs)
- [壁纸窗口定位与像素采集](https://github.com/fencingcell/DesktopWidgets/blob/76b9c15ca0d739da3e3850e4978e80cdaf63436f/src/DesktopWidgets.Win32/Graphics/DesktopBackdropCapturer.cs)
