# F01 城街 3D 沙盘验收记录

日期：2026-12-17（Asia/Shanghai）  
运行时提交：`62f6870201e94427b16cb2e8a26eaec097870913`（GitHub `Aandy333/fifth-era-assets`）  
首座样板城：`F01` 圣帕拉蒂姆 · scope 仅 F01；其余 50 城继续走 2D。

## 一、验收结论

| 验收项 | 结果 |
| --- | --- |
| 首屏不加载 Three.js / city3d / 城 JSON | 通过；进入 3D 前无这些网络请求 |
| 2D → 3D 接力（按钮 / 自动缩放 / 底部仪表盘） | 通过；淡入淡出并暂停/恢复 2D 渲染 |
| 3D → 2D（滚轮拉远到 `exitTo2DHeight`） | 通过；回归 2D“地区”视图，`onExitTo2D` 只触发一次 |
| Three.js / city3d / F01 JSON 按需加载 | 通过；从 R2 与 jsDelivr commit 均可加载 |
| 真实 F01 数据完整性 | 5 街巷 S01–S05、15 POI R01–R15、5 街巷门、5 环墙、母亲大河、圣白峰 |
| Draw Call | 静止 14；选中 16；天气 15；目标 ≤25 |
| 建筑/树木/城墙数量 | 372 栋建筑（357 填充 + 15 POI）、132 树、468 城墙段 |
| 射线/标签拾取与 wbKey 回调 | 通过；点击 R02 → `onSelectPoi` 返回 `金轮长街旧铁戟酒馆` |
| 动身前往填写宿主输入框 | 通过；写入框内容为 `动身前往【金轮长街旧铁戟酒馆】` |
| 昼夜 / 天气联动 | 通过；白昼、黄昏、夜晚；雨、雪、雾；雾随相机高度自适应 |
| 手机 390px 视口 | 通过；窄屏布局、DPR≤2、移动端阴影 1024；drawCalls 14 |
| 运行时异常 | 0（仅 headless SwiftShader 截图 ReadPixels 性能提示） |

## 二、测试页面与命令

- 模块自身的全量自动化测试页：
  - `tests/city3d-standalone.html`
  - `tests/city3d-test-report.md`（26/26 项通过）
- 与 2D 引擎集成后的本地测试页：
  - `tests/integration-handoff.html`
- 本地打开方式（浏览器需走 HTTP，不能直接用 file://）：

```powershell
cd fifth-era-map
python -m http.server 8787
# http://127.0.0.1:8787/tests/integration-handoff.html
# http://127.0.0.1:8787/tests/city3d-standalone.html
```
- 模块构建与测试：

```powershell
cd fifth-era-map/tools/city3d
node build.mjs
node test-runner.mjs
```

`test-runner.mjs` 使用无头 Edge（159.0.4402.55）+ SwiftShader 驱动，自动起临时 HTTP 服务。

## 三、关键行为

### 1. 2D → 3D 与自动接力

- 首屏只请求 2D 引擎与 manifest/三张 2D 高清图，不加载 Three.js、`city3d.js` 或 `cities/F01_3d.json`。
- 放大到 F01（阈值为 2D zoom ≥ 7.6 且相机位于 F01 附近）会自动切到 3D；也可通过 F01 详情卡“进入 3D 城郭”或底部仪表盘的“城市/街道”进入。
- 进入时调用模块 `enter(hostEl, 'F01', options)`，成功后 3D 容器以 0.35s 淡入；2D 渲染暂停。

### 2. 底部仪表盘

- `世界`：退出 3D，回 2D 世界视图。
- `地区`：退出 3D，回 2D 奥古斯塔/圣帕拉蒂姆区域视图。
- `城市`：进入/回到 3D 默认高度（F01 默认 `85`）。
- `街道`：进入/拉到最近 3D 街景（`ratio=1`，F01 `minHeight=18`）。
- 3D 时仪表盘保持在 3D 画布上层，不占用模块自己的右上角缩放/复位按钮。

### 3. 环境与变量

- `tod` 传 `day|dusk|night`（`dawn` 映射到 `day`）；初始值来自变量桥/时间解析。
- 天气读取引擎 `resolveLocationClimate('F01').particle` + 特效开关，映射为 `rain/snow/fog/dust/tide/none`。
- 切换引擎顶部“昼夜/特效”按钮时，会同步调用 `FE_CITY3D.setEnvironment()`。
- 变量桥仍由引擎读取 `#fe-var-bridge`；人物文本传给 3D 浮卡显示。
- 当前限制：变量只提供人物自由文本，没有 3D 场景坐标；因此人物显示在详情浮卡中，不生成场景内 NPC 标记。若后续人物变量带 `poiId`/`x,z` 数组，模块已支持投影标签。

### 4. 镜头与交互

- FOV 40、俯角 52°、朝北、固定俯视。
- F01 `camera`：`defaultHeight 85`、`minHeight 18`、`maxHeight 165`、`exitTo2DHeight 175`、`defaultTarget [0,0,31]`。
- 鼠标拖拽平移、滚轮缩放；触屏单指平移、双指捏合；右上角 +/−/⟲；键盘 Esc +/−/0。
- `setZoomRatio(0..1)`：0 为最远，1 为最近；`onZoomRatioChange` 会回传手势与 API 变化。
- 点击建筑/街巷门：`onSelectPoi(poi,{action:'select'})`；浮卡里“动身前往”调用 `onTravel(poi)`；引擎写 `injectHostInput('动身前往【' + poi.wbKey + '】')`。
- 拖拽位移 <6px 才算点击；射线拾取只对带 POI 的 archetype 实例有效，填充建筑跳过继续。

### 5. 视觉与性能

- 10 个程序化 archetype 全部使用 InstancedMesh；地面/道路/水/桥合并网格。静止 14 draw calls，加高亮环 16，加天气 Points 15。
- 建筑/树使用 `VISUAL_SCALE=2.2`，同时以放大的碰撞半径参与填充，避免大面积穿插；实际填充 357/372（目标范围内）。
- 雾天气随相机高度调整：`near=max(18,h*0.3)`、`far=max(220,h*2.2+150)`，避免远景被整片雾吞掉。
- 移动端只启用 1024 阴影、DPR 封顶 2；无交互时停帧（`rafActive=false`），`leave()` 取消 RAF 并释放 GPU 资源。

## 四、线上源验证

在无头 Edge 中分别用 `live-base.html` 直接指向远程 base，并加载真实加载壳：

- R2：引擎、Three.js、city3d.js、F01 JSON 均返回 200 并带 CORS `*`；3D 进入后 drawCalls=14，建筑 372。
- jsDelivr commit `62f6870201e94427b16cb2e8a26eaec097870913`：同样 200；3D drawCalls=14，建筑 372。
- 引导壳（R2 主源）成功进入 3D。
- 模拟 R2 不可达（阻断 `r2.dev` 请求）时，引导壳自动切换到 commit 固定的 jsDelivr，仍成功进入 3D（drawCalls=14）。

## 五、截图

- `docs/preview-city3d-engine.png`：集成后的 3D 城郭默认视图（引擎 UI + city3d）。
- `docs/preview-city3d-engine-night.png`：R02 浮卡 + 夜晚 + 雨。
- `docs/preview-city3d-mobile.png`：模块 390px 移动端演示页截图。
- `docs/preview-city3d-standalone.png`：模块自带测试页及 drawCalls 面板。
- `tests/city3d-*.png`：模块完整验收用例截图（含街道、fog、snow、fixture 回退等）。

## 六、已知限制

- 仅 F01 有真实 3D 数据；其余 50 城回退 2D。
- 人物变量为字符串时仅显示在浮卡；场景内 NPC 标记需要结构化坐标。
- 桥与路面有约 0.4 单位高差；地形没有岸线/悬崖细节；无积水/积雪材质。
- 当前 `@v1.0.0` jsDelivr 精确 tag 缓存可能仍返回旧引擎；线上引导壳固定使用 commit URL。
