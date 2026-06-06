# 🗺️ LeafletMap — Vue 3 + Leaflet 地图组件

基于 **Vue 3 Composition API** 封装的 Leaflet 地图初始化组件，支持多瓦片源、标记管理、搜索过滤、深色模式。

[![Vue](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite)](https://vitejs.dev/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet)](https://leafletjs.com/)

---

## 快速开始

```bash
# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev        # → http://localhost:5173
```

## 项目结构

```
vue3-app/
├── src/
│   ├── components/
│   │   ├── LeafletMap.vue        # 地图核心组件
│   │   └── CitySearchPanel.vue   # 城市搜索过滤面板
│   ├── App.vue                   # 演示页 (8 城市标记 + 全功能展示)
│   └── main.js                   # 入口
├── package.json
├── vite.config.js
└── README.md
```

## LeafletMap 组件

### Props

| Prop | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `center` | `[lat, lng]` | `[35, 105]` | 地图中心点 |
| `zoom` | `Number` | `5` | 初始缩放级别 |
| `tileSource` | `String` | `'gaode'` | 瓦片源: `osm` \| `gaode` \| `gaode-sat` \| `carto` \| `topo` \| `dark` |
| `markers` | `Array` | `[]` | 标记列表 `{ lat, lng, popup?, tooltip?, icon?, layer? }` |
| `dark` | `Boolean` | `false` | 深色模式 |
| `height` | `String` | `'500px'` | 容器高度 |
| `showScale` | `Boolean` | `true` | 显示比例尺 |

### Events

| 事件 | 参数 | 说明 |
|------|------|------|
| `@ready` | `(map)` | 地图实例就绪 |
| `@loaded` | `()` | 瓦片加载完成 |
| `@click` | `(latlng)` | 点击地图 |
| `@moveend` | `({center, zoom, bounds})` | 移动结束 |
| `@marker-click` | `(marker, index)` | 标记点击 |

### Methods (ref)

```js
mapRef.value.flyTo([39.9, 116.4], 12)   // 飞到北京
mapRef.value.fitMarkers()                 // 自适应所有标记
mapRef.value.addMarker(30, 120, 'popup')  // 添加标记
mapRef.value.clearMarkers()               // 清除标记
mapRef.value.addLayer('heat', layer)      // 添加图层组
mapRef.value.invalidateSize()             // 容器尺寸变化刷新
```

### 基础用法

```vue
<script setup>
import LeafletMap from './components/LeafletMap.vue'

const cities = [
  { lat: 39.9, lng: 116.4, popup: '<b>北京</b>' },
  { lat: 31.2, lng: 121.5, popup: '<b>上海</b>' },
]
</script>

<template>
  <LeafletMap
    tile-source="gaode"
    :center="[35, 105]"
    :zoom="5"
    :markers="cities"
    height="600px"
  />
</template>
```

## CitySearchPanel 组件

城市搜索过滤面板，300ms 防抖，支持 v-model 双向绑定。

```vue
<CitySearchPanel
  v-model="query"
  :cities="cities"
  @filter="onFilter"
/>
```

## 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| v2.0 | 2026-06 | XSS 防护、增量标记更新、Dark Mode、图层组管理 |
| v1.0 | 2026-06 | 初始版本，Leaflet 地图 + 多瓦片源 |

## 许可证

MIT

## Feature Branch Demo

This section was added via the `feature/map-controls` branch to demonstrate the PR workflow.
