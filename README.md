![jayjay9191 · GIS, creative coding and web](./terrain.png)

我主要开发三维建模、空间数据分析和软件测试工具，关注几何计算、数据质量与算法验证。我使用 WebAssembly 实现浏览器端交互式建模，使用 MoonBit 开发遥感分析、音频同步和路径比对工具。

## 精选作品

### [Sculta Studio](https://github.com/jayjay9191/sculta-studio)　Web 参数化 CAD 工作台

基于 [Sculta](https://github.com/wrong-nebula/sculta) 的 WebAssembly 几何引擎，在浏览器中实现参数化建模。调整尺寸后可实时预览三维模型，并导出 STEP 或 3MF 文件。

[打开建模工作台 ↗](https://jayjay9191.github.io/sculta-studio/) · [阅读中文说明](https://github.com/jayjay9191/sculta-studio/blob/main/README.zh-CN.md)

### [Chunkglass](https://github.com/jayjay9191/chunkglass)　流式响应解析测试工具

记录 Server-Sent Events（SSE）客户端收到的字节和分块边界，定位漏收、重复处理和乱码。在浏览器中精简分块，用 Node.js 的 [`--pairs`](https://github.com/jayjay9191/chunkglass/blob/main/README.zh-CN.md#自动找出会丢消息的三次读取方式) 自动查找三次读取时会丢消息的切点。

[将七次读取精简为两次 ↗](https://jayjay9191.github.io/chunkglass/?case=recorded) · [复现漏收](https://jayjay9191.github.io/chunkglass/?case=repeat) · [下载离线版](https://github.com/jayjay9191/chunkglass/releases/latest) · [实测案例 · 为什么 6 个 token 被记成 18 个？](https://jayjay9191.github.io/chunkglass/case/zh.html)

### [格证 · GridProof](https://github.com/jayjay9191/ge-zheng-moonbit)　遥感变化质检

针对 Landsat 影像的跨期对比，检查网格对齐情况，排除云、阴影等干扰后计算植被指数（NDVI）变化面积。四个样区的结果均通过 Python 和 ArcGIS Pro 交叉核验。

[看演示动图](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/demo/gridproof-preview.gif) · [查看肥东样区的核验记录](https://github.com/jayjay9191/ge-zheng-moonbit/blob/main/docs/feidong-arcgis.json)

## GIS 案例

### [逐县取整，为什么会少画 215 个点？](./case-studies/dot-density/)

用美国 2020 年人口普查的 3,143 个县及同级单位比较三种点密度图绘制方法。每点代表 5 万人时，全图平衡把全国点数从 6,414 补到目标 6,629，县级平均绝对误差也增加了 251 人。案例提供五档比例和分州对照，附 [Mapshaper 代码提案](https://github.com/mbloch/mapshaper/pull/734)。

[查看实验与地图 ↗](./case-studies/dot-density/) · [单页 PDF](./case-studies/dot-density/mapshaper-2020.pdf)

## 开源贡献

以下改动均已合并到上游仓库。

| 项目 | 改进与验证 |
| :--- | :--- |
| [Tear #414](https://github.com/anomalyco/tear/pull/414) · [#413](https://github.com/anomalyco/tear/pull/413) | 修复本地测试导出时 JSON 重新序列化和重复响应头丢失的问题。[维护者在 Linux 上复验](https://github.com/anomalyco/tear/pull/414#pullrequestreview-6516716453)，92 个边界样例的响应正文和内容类型均与原始记录一致。 |
| [Homelab Diagram #72](https://github.com/Goblinmine/homelab-diagram/pull/72) | 为打开和粘贴项目失败的场景补充错误对话框，保留当前图和撤销记录。用浏览器复核四种语言，验证旧版文件兼容性。 |
| [OpenTV #902](https://github.com/nexu-io/opentv/pull/902) | 修复鼠标离开窗口时画布连接手柄无法复位的问题。通过浏览器端到端测试覆盖两侧连接点和移出视口的操作。 |
| [Codex Prism #23](https://github.com/XiGuaOhh/codex-prism/pull/23) | 修复调整壁纸参数时画廊滚动位置跳动的问题。维护者验证连续调整五个滑杆后仍可停留在原位置，修复随 [v0.4.7](https://github.com/XiGuaOhh/codex-prism/releases/tag/v0.4.7) 发布。 |

<details>
<summary>更多已合并贡献 · 开发工具、推理服务与流式处理</summary>

- [Tear #412](https://github.com/anomalyco/tear/pull/412)　修复 Bun 在非 ISO 日历转换时误报读取系统时钟的问题。补充跨日期类型的回归测试，验证应用自身读取时间时仍会触发检测。[维护者复核](https://github.com/anomalyco/tear/pull/412#pullrequestreview-6515910541)
- [NVlabs · nanolize #94](https://github.com/NVlabs/nanolize/pull/94)　改进 Yarn 和 pnpm 环境检查，在检测到 Git 依赖时提示审批要求，列出锁文件中的相关行号，便于定位问题，同时避免在报错中暴露依赖地址。
- [Lyra #13](https://github.com/luka0x12/Lyra/pull/13)　把训练数据依赖移到实际使用处，修复按文档安装推理依赖后仍无法启动本地聊天的问题。在 Windows 隔离环境里用单层 GPT 验证权重读写、CPU 推理和聊天启动。
- [OpenUltron · #350](https://github.com/codeWithNitish01/OpenUltron/pull/350)　优化本地推理引擎的连接初始化。vLLM、Ollama 和 NIM 的同步客户端复用默认 TLS 上下文，减少重复加载根证书的开销。选择引擎时仍逐次检查可用性，自定义证书配置单独处理。
- Luna Translator　[实时字幕 #218](https://github.com/VUILabsAI/Luna-Translator/pull/218) 区分已确认内容和仍可能修订的末尾文字，保留播放高亮。[历史搜索 #222](https://github.com/VUILabsAI/Luna-Translator/pull/222) 修复清空关键词后输入框失焦的问题，支持直接输入下一次查询。
- [whale_girl · #310](https://github.com/Banan1cee/whale_girl/pull/310)　修复流式响应在分块时重复输出文本、重复累计用量的问题。用四种换行组合验证了 704 个字节切点。
- [Google Trends for Agent · #94](https://github.com/meka-im/google-trends-for-agent/pull/94)　补充 Node.js MCP SDK 接入示例，在 Windows 上验证本地与 Apify 两种模式下的工具发现流程。
- [ANOLISA · #10357](https://github.com/agentic-os-org/ANOLISA/pull/10357)　修复 SkillFS 会话用量按日期统计时的时区偏差，并正确处理数值为零的 Unix 时间戳。

</details>

## 其他项目

| 项目 | 核心功能 | 在线体验 |
| :--- | :--- | :--- |
| [LagLoom](https://github.com/jayjay9191/lagloom) | 估计双轨音频的延迟、极性与时钟漂移，提供校准前后的混音对比。 | [对比试听](https://jayjay9191.github.io/lagloom/) |
| [OrderLens](https://github.com/jayjay9191/orderlens) | 分析有序路径规则的差异，生成可复现的反例与回归测试用例。 | [规则实验室](https://jayjay9191.github.io/orderlens/) |
| [轻律 · Fit](https://github.com/jayjay9191/qinglv-fit) | 整合饮食、饮水与训练记录，提供趋势分析和两周示例数据。 | [免填写体验](https://jayjay9191.github.io/qinglv-fit/?demo=1) |
| [云端关隘 · 风邮线](https://github.com/jayjay9191/wind-post-pass) | 三维山地骑行游戏，支持动态光照、多视角切换与沿途收集。 | [开始骑行](https://jayjay9191.github.io/wind-post-pass/) |
