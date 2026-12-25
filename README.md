![jayjay9191 · GIS, creative coding and web](./terrain.png)

我从地理信息系统出发，喜欢把算法做成能在浏览器里亲手试的工具。这里有两幅卫星影像的对比、两条音轨的校准，也有一条可以骑着摩托去送信的山路。

## 精选作品

### [格证 · GridProof](https://github.com/jayjay9191/ge-zheng-moonbit)　遥感变化质检

**两期卫星影像错开一个像元，会有多少植被变化是误判？** 格证先检查网格对齐，排除云和阴影，再计算 NDVI 变化面积。四个样区的结果用 Python 和 ArcGIS Pro 交叉核对。

[看演示动图](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/demo/gridproof-preview.gif) · [查看肥东样区的核验记录](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/feidong-arcgis.json)

### [Sculta Studio](https://github.com/jayjay9191/sculta-studio)　浏览器里的参数化 CAD

拖动滑块调整尺寸，在三维视图里观察零件变化，再导出 STEP 或 3MF 文件。工作台基于 [Sculta](https://github.com/wrong-nebula/sculta) 的 WebAssembly 几何引擎构建。

[打开建模工作台 ↗](https://jayjay9191.github.io/sculta-studio/) · [阅读中文说明](https://github.com/jayjay9191/sculta-studio/blob/main/README.zh-CN.md)

## 还可以试试

| 项目 | 从这里开始 | 在线体验 |
| :--- | :--- | :--- |
| [LagLoom](https://github.com/jayjay9191/lagloom) | 听听两条音轨相差 18 毫秒时，校准前后的混音有什么区别。 | [对比试听](https://jayjay9191.github.io/lagloom/) |
| [OrderLens](https://github.com/jayjay9191/orderlens) | 把忽略规则从 `build/` 改成 `build/*`，看看哪些文件会被保留。 | [规则实验室](https://jayjay9191.github.io/orderlens/) |
| [轻律 · Fit](https://github.com/jayjay9191/qinglv-fit) | 用两周示例数据记一餐、补一杯水，看看趋势如何变化。 | [免填写体验](https://jayjay9191.github.io/qinglv-fit/?demo=1) |
| [云端关隘 · 风邮线](https://github.com/jayjay9191/wind-post-pass) | 骑摩托穿过风车谷，沿路收集信封。按 C 切换观景镜头。 | [开始骑行](https://jayjay9191.github.io/wind-post-pass/) |
