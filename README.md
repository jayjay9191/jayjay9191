![jayjay9191 · GIS, creative coding and web](./terrain.png)

我主要开发基于浏览器的三维建模与数据分析工具，关注几何计算、空间数据质量和算法验证。在这些项目中，我使用 WebAssembly 支持交互式建模，使用 MoonBit 实现遥感分析、音频同步和路径规则比对。

## 精选作品

### [Sculta Studio](https://github.com/jayjay9191/sculta-studio)　Web 参数化 CAD 工作台

基于 [Sculta](https://github.com/wrong-nebula/sculta) 的 WebAssembly 几何引擎，在浏览器中实现参数化建模。调整尺寸后可实时预览三维模型，并导出 STEP 或 3MF 文件。

[打开建模工作台 ↗](https://jayjay9191.github.io/sculta-studio/) · [阅读中文说明](https://github.com/jayjay9191/sculta-studio/blob/main/README.zh-CN.md)

### [格证 · GridProof](https://github.com/jayjay9191/ge-zheng-moonbit)　遥感变化质检

针对 Landsat 影像的跨期对比，检查网格对齐情况，排除云、阴影等干扰后计算植被指数（NDVI）变化面积。四个样区的结果均通过 Python 和 ArcGIS Pro 交叉核验。

[看演示动图](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/demo/gridproof-preview.gif) · [查看肥东样区的核验记录](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/feidong-arcgis.json)

## 其他项目

| 项目 | 核心功能 | 在线体验 |
| :--- | :--- | :--- |
| [LagLoom](https://github.com/jayjay9191/lagloom) | 估计双轨音频的延迟、极性与时钟漂移，提供校准前后的混音对比。 | [对比试听](https://jayjay9191.github.io/lagloom/) |
| [OrderLens](https://github.com/jayjay9191/orderlens) | 分析有序路径规则的差异，生成可复现的反例与回归测试用例。 | [规则实验室](https://jayjay9191.github.io/orderlens/) |
| [轻律 · Fit](https://github.com/jayjay9191/qinglv-fit) | 整合饮食、饮水与训练记录，提供趋势分析和两周示例数据。 | [免填写体验](https://jayjay9191.github.io/qinglv-fit/?demo=1) |
| [云端关隘 · 风邮线](https://github.com/jayjay9191/wind-post-pass) | 三维山地骑行游戏，支持动态光照、多视角切换与沿途收集。 | [开始骑行](https://jayjay9191.github.io/wind-post-pass/) |
