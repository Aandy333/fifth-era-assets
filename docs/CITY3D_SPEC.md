# 2D/3D 无缝接力城街沙盘（Three.js Low-Poly）开发规范

目标：在已上线的 2D 外链大地图引擎 `v1.0.0/astrolabe.js` 上，增加一个按需加载的
WebGL / Three.js 实时 Low-Poly 3D 城街沙盘模块。世界/地区继续使用现有 2D 高清地图；
放大到城市/街道时，平滑切换到 3D 城池。首座样板城为 **F01 圣帕拉蒂姆**。

## 一、现状与硬约束

- 线上目录：`v1.0.0/`，由 Cloudflare R2 与 GitHub/jsDelivr 双源提供。
- 当前 `astrolabe.js` 已包括：
  - 2D 地图渲染、51 城、`LOCATION_DRILL_REGISTRY`、L4/L45 视图；
  - 自动加载 manifest + 三张 2D 高清整图；
  - 卡片变量桥读取（`#fe-var-bridge`，支持外部平台替换 `{{时间与气候}}` 等占位符）；
  - 10 秒引导壳、R2/jsDelivr 多源以及 commit 固定 jsDelivr 备源。
- **不能破坏已有功能**：51 城点击/详情、变量桥、商路/疆界/气候层、手札、工坊、L4/L45、
  day/dusk/night 切换、现有 API 与自定义底图入口。
- **首屏不加载 Three.js**：Three.js 与 `city3d.js` 只能在进入 3D 的触发点按需加载。
- 所有 3D 资源均以 `window.FE_CDN_ACTIVE_BASE` / 当前 CDN base 拼接，不得硬编码域名。
- `city3d.js` 依赖全局 `THREE`。若选择打包，可改为单文件 bundle；但必须保持
  `window.FE_CITY3D` 接口。

## 二、双引擎按倍率接力

1. 2D 地图保持现有逻辑；首屏绝不请求 Three.js / `city3d.js` / 3D 城 JSON。
2. 当玩家放大超过城市下潜阈值、点击底部「城市/街道」档位、或点击详情卡的
   「进入 3D 城郭」时，动态加载 `three.min.js`、`city3d.js` 和
   `cities/{locId}_3d.json`。
3. 2D 镜头先聚焦并放大到目标城心；3D Canvas 以 0.35s opacity 淡入接管。
4. 在 3D 视图把相机高度拉远超过 `exitTo2DHeight`，或点「世界/地区」档位时，
   3D 淡出并交还 2D；同时暂停/释放 3D 渲染循环。
5. 2D 渲染循环在 3D 激活时可暂停或降频；返回时恢复。
6. 缺少某城 JSON 或 WebGL 不可用时，保持 2D 并给出 toast；不得报错卡死。

## 三、性能铁律

- 所有同类建筑、城墙、塔楼、树木使用 `THREE.InstancedMesh` / 合并网格；整城
  300–800 栋建筑 + 城墙 + 树木的 WebGL 总 draw calls ≤ 25。
- `renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))`。
- 主平行光阴影：手机 1024²、桌面 2048²；`THREE.PCFSoftShadowMap`。
- 无交互、无动画时可降帧或停帧；离开 3D 必须 cancelAnimationFrame。
- 需要暴露测试信息，如 `getDebugInfo()` → `{ drawCalls, ... }`。

## 四、视觉与镜头

- 透视相机，`FOV = 38°–42°`，俯角 48°–58°，固定等距微缩沙盘感。
- 单指拖拽平移（限制在 `bounds` 内），双指捏合 / 滚轮无级缩放，
  可选旋转与「重置正北」。
- 顶部渐隐暗角层（`pointer-events:none`），保证顶部 UI 可读。
- 白昼暖白主光 + 冷天光半球光；黄昏暖橘低角度光；夜晚冷蓝月光、窗口暖金 emissive。
- 天气（rain/snow/fog/dust/tide/none）用轻量 Points 或尽量少的粒子实现。
- 程序化 Low-Poly 积木库，不依赖外部 `.glb`：
  `house_gable`、`house_row`、`manor_courtyard`、`cathedral_spire`、
  `keep_citadel`、`wall_segment`、`gate_tower`、`dock_crane`、
  `tree_pine`、`tree_broad`；按 12 套政权调色板换肤。

## 五、交互

- 用 `THREE.Raycaster` 拾取建筑；位移 `< 6px` 才算点击。
- 命中 POI 后高亮屋顶/轮廓，镜头轻移居中，显示浮卡：
  名称、所属街巷（district）、摘要、当前在场人物（`options.npcs`，为空显示“暂无”）、
  `[动身前往]` 按钮。
- 「动身前往」必须回调出 POI 的 `wbKey`，交由 `astrolabe.js` 的统一填词回调
  写入对话输入框；3D 模块本身不直接操作宿主页面。
- 地标/街巷门/「眼前的人」等标签用 DOM Overlay + `vector.project(camera)`；
  按相机高度做 LOD，不能画进贴图。
- 3D 模块也可提供自己的 +/− / 重置按钮；外部缩放条可通过 `setZoomRatio` 联动。

## 六、city_layout.json 数据协议（全部 51 城通用）

路径：`v1.0.0/cities/{locId}_3d.json`。单位：`1 单位 = 10 米`；
`(0,0)` 城心，`+X` 东，`+Z` 南，`+Y` 海拔。

```json
{
  "version": "1.0.0",
  "locId": "F01",
  "name": "圣帕拉蒂姆",
  "polity": "augusta",
  "scaleMetersPerUnit": 10,
  "bounds": { "minX": -180, "maxX": 180, "minZ": -180, "maxZ": 180 },
  "camera": {
    "defaultTarget": [0, 0, 10],
    "defaultHeight": 85,
    "minHeight": 18,
    "maxHeight": 165,
    "exitTo2DHeight": 175
  },
  "theme": {
    "groundColor": "#7f9458",
    "roadColor": "#b8ab8e",
    "waterColor": "#3e6b82",
    "wallColor": "#636870",
    "roofPalette": ["#c85a3b", "#6f86a3", "#d6be86", "#8c5340"]
  },
  "terrain": {
    "hills": [
      { "id": "white_peak", "x": 0, "z": -135, "radius": 45, "height": 38, "color": "#cfc9bd" }
    ],
    "rivers": [
      { "width": 18, "points": [[160, -25], [70, 20], [-20, 48], [-160, 95]] }
    ],
    "roads": [
      { "width": 3.0, "style": "imperial", "points": [[0, -90], [0, 0], [0, 140]] },
      { "width": 2.2, "style": "main", "points": [[-140, 0], [0, 0], [140, 0]] }
    ]
  },
  "walls": [
    {
      "ring": "outer",
      "style": "star_bastion",
      "height": 2.4,
      "points": [[0, -120], [95, -80], [120, 0], [90, 95], [0, 120], [-95, 85], [-120, 0], [-90, -85]],
      "gates": [
        { "name": "黑铁南门", "x": 0, "z": 120, "rotY": 0 }
      ]
    }
  ],
  "districts": [
    { "id": "S01", "name": "内环·圣座大道", "x": 0, "z": -35, "wbKey": "圣座大道" },
    { "id": "S02", "name": "中环·大河商埠", "x": 30, "z": 40, "wbKey": "大河商埠" }
  ],
  "pois": [
    {
      "id": "R01",
      "districtId": "S01",
      "name": "旧铁戟酒馆",
      "archetype": "house_row",
      "x": 14,
      "y": 0,
      "z": 26,
      "rotY": 0.4,
      "scale": [1.6, 1.3, 1.4],
      "roofColor": "#c85a3b",
      "wbKey": "旧铁戟酒馆",
      "summary": "老兵、雇佣兵与商队护卫聚集的双层半木石基酒馆。"
    }
  ],
  "fillerBlocks": [
    {
      "zone": "mid_residential",
      "center": [24, 18],
      "radius": 28,
      "count": 48,
      "seed": 1042,
      "archetypes": ["house_gable", "house_row"],
      "avoidRoads": true,
      "avoidWater": true
    }
  ],
  "trees": [
    { "center": [-65, -40], "radius": 35, "count": 60, "seed": 2088, "type": "tree_broad" }
  ]
}
```

`fillerBlocks` 与 `trees` 必须由固定 `seed` 在前端确定性生成；放置时避开
道路/河道/POI，并与已有建筑保持间距。单城 JSON 应控制在 5–15 KB 量级。
为满足 F01「五环骨架」，`walls` 可包含多条同心环墙（如 `ring: "ring1"…"ring5"`），
模块按每条的 `points` 与 `height` 生成。

### F01 实际数据来源

`astrolabe.js` 的 `LOCATION_DRILL_REGISTRY.l4.F01` 中已有 5 条街巷和 15 个真实 POI
（R01–R15）。F01 数据必须保留这些真实 id、名称、街区关系与 `note` 作为 `summary`。
必须在 F01 JSON 中体现正北圣白峰、五环骨架、大河、5 街巷门、15 个可点击地标。

## 七、对外接口（必须实现）

```js
window.FE_CITY3D = {
  enter(containerEl, locId, options) {}, // 返回 Promise；options.baseUrl 必填
  setEnvironment(tod, weather) {},
  setZoomRatio(ratio) {},                 // 0=城市全景，1=街道最近
  leave() {}
};
```

补充约定（与 `astrolabe.js` 对接）：

- `options = { baseUrl, tod, weather, npcs, onSelectPoi, onTravel, onExitTo2D,
  onZoomRatioChange, onReady }`。
- `options.baseUrl` 以 `/` 结尾；JSON 地址为 `baseUrl + 'cities/' + locId + '_3d.json'`。
- `onSelectPoi(poi, { action: 'select' })` 在建筑被选中时调用；
  `onTravel(poi)` 在浮卡「动身前往」点击时调用。
- `onExitTo2D()` 在高度超过 `exitTo2DHeight` 或需要交还 2D 时调用。
- `onReady(info)` 首帧渲染完成后调用，`info` 至少包含 `drawCalls`、`poiCount`。
- 3D 模块可在容器内注入自己的样式、浮卡、标签、控制按钮；类名需加
  `fe-city3d-` 前缀避免污染。必须响应容器尺寸变化和 `leave()` 的资源释放。

## 八、MVP 验收

1. `v1.0.0/city3d.js` + `v1.0.0/three.min.js`（或自包含 bundle）与
   `v1.0.0/cities/F01_3d.json`。
2. F01 JSON：正北圣白峰、五环骨架、大河、5 街巷门、15 个真实 POI。
3. `astrolabe.js` 底部接入世界—地区—城市—街道缩放接力；放大进 F01 切 3D，
   拉远退回 2D；首屏不加载 Three.js。
4. 本地可测 HTML：白昼/黄昏/夜晚切换、模拟 390px 手机视口、draw calls 显示；
   0 运行时报错、draw calls ≤ 25、点击建筑能回调 `wbKey`。
5. 不能破坏 2D 已有功能、变量桥和现有 CDN 地址。

## 九、执行/文件约定

- 3D 模块源代码可放 `fifth-era-map/src/city3d/`，构建产物必须是
  `cdn-release/v1.0.0/city3d.js` 与 `cdn-release/v1.0.0/three.min.js`；
  最终交付的 `city3d.js` 可直接被 `<script>` 加载并注册 `window.FE_CITY3D`。
- 构建工具（Three.js、esbuild 等）可放在临时或 `fifth-era-map/tools/`，不得把
  `node_modules/` 放进最终 `cdn-release` 或项目 zip。
- Three.js 使用固定版本并保留 MIT 许可声明。
- F01 JSON 生成脚本放 `fifth-era-map/scripts/`，数据输出到
  `cdn-release/v1.0.0/cities/F01_3d.json`。
- 本地测试页放 `fifth-era-map/tests/`；所有测试输出/截图放 `fifth-era-map/tests/` 或
  `docs/`，不要污染 `cdn-release/v1.0.0/` 的运行时目录。
