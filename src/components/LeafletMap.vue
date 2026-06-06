<script setup>
/**
 * LeafletMap — Vue 3 地图初始化组件 (v2)
 *
 * 改进点:
 *   P0 ✅ XSS sanitize | 索引越界防护
 *   P1 ✅ createTileLayer 消除重复 | 增量 marker 更新 | JSDoc 类型标注
 *   P2 ✅ loading 状态 | dark mode | 图层组管理
 */
import { ref, onMounted, onUnmounted, watch, nextTick, computed } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

// =================================================================
//  Props
// =================================================================

/**
 * @typedef {Object}  MarkerDef
 * @property {number}  lat
 * @property {number}  lng
 * @property {string}  [popup]
 * @property {string}  [tooltip]
 * @property {string}  [icon]
 * @property {[number,number]} [iconSize]
 * @property {[number,number]} [iconAnchor]
 * @property {[number,number]} [popupAnchor]
 * @property {boolean} [sanitize]  默认 true, 设为 false 允许原始 HTML
 * @property {string}  [layer]     所属图层组名 (默认 'default')
 */

const props = defineProps({
  /** 中心点 [lat, lng] */
  center: { type: Array, default: () => [35.0, 105.0] },
  /** 初始缩放级别 */
  zoom: { type: Number, default: 5 },
  /** 最小缩放 */
  minZoom: { type: Number, default: 2 },
  /** 最大缩放 */
  maxZoom: { type: Number, default: 18 },
  /** 瓦片源预设 */
  tileSource: {
    type: String,
    default: 'gaode',
    validator: (v) => ['osm', 'gaode', 'gaode-sat', 'carto', 'topo', 'dark'].includes(v),
  },
  /** 自定义瓦片 URL 模板 */
  tileUrl: { type: String, default: '' },
  /** 标记数组 */
  markers: { type: Array, default: () => [] },
  /** 是否显示比例尺 */
  showScale: { type: Boolean, default: true },
  /** 是否显示缩放控件 */
  showZoom: { type: Boolean, default: true },
  /** 是否显示归因 */
  showAttribution: { type: Boolean, default: true },
  /** 容器高度 (CSS 值) */
  height: { type: String, default: '500px' },
  /** 是否可拖拽 */
  dragging: { type: Boolean, default: true },
  /** 是否滚轮缩放 */
  scrollWheelZoom: { type: Boolean, default: true },
  /** 深色模式 (使用暗色瓦片) */
  dark: { type: Boolean, default: false },
  /** 全屏控件 */
  showFullscreen: { type: Boolean, default: false },
})

// =================================================================
//  Emits
// =================================================================
const emit = defineEmits([
  'ready',
  'click',
  'moveend',
  'zoomend',
  'marker-click',
  'loaded',       // ✅ 新增: 瓦片加载完成
  'layer-added',  // ✅ 新增: 图层添加
])

// =================================================================
//  State
// =================================================================
const mapContainer = ref(null)
const loading = ref(true)        // ✅ P2: loading 状态
let map = null
let scaleControl = null
let fullscreenControl = null     // 全屏控件引用

// ✅ P1 / P2: 图层组管理 — 多图层 Map
/** @type {Map<string, L.LayerGroup>} */
const layerGroups = new Map()

// ✅ P1: 增量标记管理 — 标记缓存 Map
/** @type {Map<string, L.Marker>} */
const markerCache = new Map()

// =================================================================
//  瓦片源预设
// =================================================================
/** @type {Record<string, {name:string, url:string, subdomains?:string[], attribution:string}>} */
const TILE_PRESETS = {
  osm: {
    name: 'OpenStreetMap',
    url: 'https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OSM</a>',
  },
  gaode: {
    name: '高德地图',
    url: 'https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}',
    subdomains: ['1', '2', '3', '4'],
    attribution: '&copy; 高德地图',
  },
  'gaode-sat': {
    name: '高德卫星',
    url: 'https://webst0{s}.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}',
    subdomains: ['1', '2', '3', '4'],
    attribution: '&copy; 高德地图',
  },
  carto: {
    name: 'CartoDB',
    url: 'https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png',
    attribution: '&copy; <a href="https://carto.com/">CARTO</a>',
  },
  topo: {
    name: 'OpenTopoMap',
    url: 'https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png',
    attribution: '&copy; <a href="https://opentopomap.org">OpenTopoMap</a>',
  },
  // ✅ P2: dark mode 瓦片
  dark: {
    name: 'CartoDB Dark',
    url: 'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png',
    attribution: '&copy; <a href="https://carto.com/">CARTO</a>',
  },
}

// =================================================================
//  工具函数
// =================================================================

/** P0: XSS 防护 — 转义 HTML 特殊字符 */
function sanitizeHTML(str) {
  const div = document.createElement('div')
  div.textContent = str
  return div.innerHTML
}

/** 生成 markerKey，用于增量更新去重 */
function getMarkerKey(m, index) {
  return `${m.layer || 'default'}:${m.lat},${m.lng},${index}`
}

/** P1: 创建 TileLayer — 消除 initMap 与 watch 中的重复逻辑 */
function createTileLayer(config) {
  const opts = { attribution: config.attribution }
  if (config.subdomains) opts.subdomains = config.subdomains
  return L.tileLayer(config.url, opts)
}

// =================================================================
//  瓦片配置
// =================================================================

/** 获取当前瓦片配置 (dark prop 优先于 tileSource) */
function getTileConfig() {
  if (props.tileUrl) {
    return { url: props.tileUrl, attribution: '', name: 'Custom' }
  }
  const key = props.dark ? 'dark' : props.tileSource
  return TILE_PRESETS[key] || TILE_PRESETS.gaode
}

// 计算属性供模板使用
const currentTileName = computed(() => getTileConfig().name)

// =================================================================
//  Leaflet 默认图标修复 (Vite 打包兼容)
// =================================================================
function fixDefaultIcon() {
  delete L.Icon.Default.prototype._getIconUrl
  L.Icon.Default.mergeOptions({
    iconRetinaUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-icon-2x.png',
    iconUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-icon.png',
    shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/images/marker-shadow.png',
  })
}

// =================================================================
//  标记系统 — 增量更新 (P1)
// =================================================================

/**
 * P1: 增量更新标记 — 使用 Map 缓存，只增删变化部分
 * 相比全量 clearLayers + 重建，避免闪烁并提升性能
 */
function updateMarkers() {
  const defaultGroup = getOrCreateLayer('default')
  const newKeys = new Set()
  const touchedGroups = new Set()

  props.markers.forEach((m, i) => {
    const key = getMarkerKey(m, i)
    newKeys.add(key)
    const groupName = m.layer || 'default'
    touchedGroups.add(groupName)
    const group = getOrCreateLayer(groupName)

    if (!markerCache.has(key)) {
      // --- 新增标记 ---
      const options = {}
      if (m.icon) {
        options.icon = L.icon({
          iconUrl: m.icon,
          iconSize: m.iconSize || [25, 41],
          iconAnchor: m.iconAnchor || [12, 41],
          popupAnchor: m.popupAnchor || [1, -34],
        })
      }

      const marker = L.marker([m.lat, m.lng], options)

      // P0: popup 默认做 sanitize，sanitize:false 允许原始 HTML
      if (m.popup) {
        const content = m.sanitize !== false ? sanitizeHTML(m.popup) : m.popup
        marker.bindPopup(content)
      }
      if (m.tooltip) {
        marker.bindTooltip(m.tooltip)
      }

      marker.on('click', () => emit('marker-click', marker, i))
      group.addLayer(marker)
      markerCache.set(key, marker)
    }
  })

  // --- 移除不存在的标记 ---
  for (const [key, marker] of markerCache) {
    if (!newKeys.has(key)) {
      const group = getOrCreateLayer('default')
      // 尝试从所有已知组中移除
      for (const [, g] of layerGroups) {
        if (g.hasLayer(marker)) {
          g.removeLayer(marker)
          break
        }
      }
      markerCache.delete(key)
    }
  }

  return touchedGroups
}

// =================================================================
//  P2: 图层组管理
// =================================================================

/**
 * 获取或创建指定名称的图层组
 * @param {string} name
 * @returns {L.LayerGroup}
 */
function getOrCreateLayer(name) {
  if (!layerGroups.has(name)) {
    const group = L.layerGroup()
    if (map) group.addTo(map)
    layerGroups.set(name, group)
    emit('layer-added', { name, group })
  }
  return layerGroups.get(name)
}

// =================================================================
//  地图初始化
// =================================================================
function initMap() {
  if (!mapContainer.value) return
  if (map) return // 已初始化 (HMR 安全)

  fixDefaultIcon()

  const tileConfig = getTileConfig()

  // 创建地图
  map = L.map(mapContainer.value, {
    center: props.center,
    zoom: props.zoom,
    minZoom: props.minZoom,
    maxZoom: props.maxZoom,
    zoomControl: props.showZoom,
    attributionControl: props.showAttribution,
    dragging: props.dragging,
    scrollWheelZoom: props.scrollWheelZoom,
  })

  // P1: 使用提取的 createTileLayer
  const tileLayer = createTileLayer(tileConfig).addTo(map)

  // P2: loading 状态 — 瓦片加载完成
  tileLayer.on('load', () => {
    loading.value = false
    emit('loaded', map)
  })

  // 比例尺
  if (props.showScale) {
    scaleControl = L.control.scale({ metric: true, imperial: false, position: 'bottomleft' }).addTo(map)
  }

  // 全屏控件 (浏览器 Fullscreen API)
  if (props.showFullscreen) {
    // 全屏按钮在 template toolbar 中渲染
    fullscreenControl = true
  }

  // 标记 — P1 增量更新
  updateMarkers()

  // 事件监听
  map.on('click', (e) => emit('click', e.latlng))
  map.on('moveend', () => {
    const c = map.getCenter()
    emit('moveend', {
      center: [c.lat, c.lng],
      zoom: map.getZoom(),
      bounds: map.getBounds(),
    })
  })
  map.on('zoomend', () => emit('zoomend', map.getZoom()))

  // 就绪
  nextTick(() => emit('ready', map))
}

// =================================================================
//  销毁
// =================================================================
function destroyMap() {
  if (map) {
    map.remove()
    map = null
    markerCache.clear()
    layerGroups.clear()
    scaleControl = null
    fullscreenControl = null
    loading.value = true
  }
}

// =================================================================
//  Watchers
// =================================================================

// P1: markers 使用增量更新替代全量重建
watch(() => props.markers, () => {
  if (map) updateMarkers()
}, { deep: true })

watch(() => props.center, (val) => {
  if (map) map.setView(val, map.getZoom())
})

watch(() => props.zoom, (val) => {
  if (map) map.setZoom(val)
})

// P1: tileSource 切换 — 复用 createTileLayer
watch([() => props.tileSource, () => props.dark], () => {
  if (map) {
    // 移除当前所有非 group 瓦片层
    map.eachLayer((layer) => {
      if (layer instanceof L.TileLayer) {
        map.removeLayer(layer)
      }
    })
    const cfg = getTileConfig()
    const newTile = createTileLayer(cfg).addTo(map)
    loading.value = true
    newTile.on('load', () => {
      loading.value = false
    })
  }
})

watch(() => props.showScale, (val) => {
  if (!map) return
  if (val && !scaleControl) {
    scaleControl = L.control.scale({ metric: true, imperial: false, position: 'bottomleft' }).addTo(map)
  } else if (!val && scaleControl) {
    map.removeControl(scaleControl)
    scaleControl = null
  }
})

// =================================================================
//  生命周期
// =================================================================
onMounted(() => {
  nextTick(initMap)
})

onUnmounted(() => {
  destroyMap()
})

// =================================================================
//  Feature: 全屏切换 + 图层可见性 (feature/map-controls)
// =================================================================

const isFullscreen = ref(false)

/** 全屏切换 — 使用浏览器 Fullscreen API */
function toggleFullscreen() {
  const el = mapContainer.value
  if (!el) return

  if (!document.fullscreenElement) {
    el.requestFullscreen?.()
      .then(() => { isFullscreen.value = true })
      .catch(() => { /* 用户取消或浏览器不支持 */ })
  } else {
    document.exitFullscreen?.()
      .then(() => { isFullscreen.value = false })
  }
}

// 监听 ESC 退出全屏
document.addEventListener('fullscreenchange', () => {
  isFullscreen.value = !!document.fullscreenElement
})

/** 切换图层组可见性 */
function toggleLayer(name) {
  const group = layerGroups.get(name)
  if (group && map) {
    if (map.hasLayer(group)) {
      map.removeLayer(group)
    } else {
      group.addTo(map)
    }
  }
}

/** 获取图层是否可见 */
function isLayerVisible(name) {
  const group = layerGroups.get(name)
  return group ? map?.hasLayer(group) ?? true : false
}

// =================================================================
//  暴露方法
// =================================================================
defineExpose({
  /** 获取 Leaflet Map 实例 */
  getMap: () => map,
  /** 获取加载状态 */
  isLoading: () => loading.value,
  /** 飞到指定位置 */
  flyTo: (center, zoom) => map?.flyTo(center, zoom),
  /** 设置视野 */
  setView: (center, zoom) => map?.setView(center, zoom),
  /** 自适应所有标记 */
  fitMarkers: () => {
    const group = layerGroups.get('default')
    if (group && group.getLayers().length > 0) {
      try {
        map?.fitBounds(group.getBounds().pad(0.1))
      } catch (_) { /* 无标记时忽略 */ }
    }
  },
  /** P2: 添加图层 */
  addLayer: (name, layer) => {
    const group = getOrCreateLayer(name)
    group.addLayer(layer)
  },
  /** P2: 获取图层组 */
  getLayer: (name) => layerGroups.get(name) || null,
  /** P2: 移除图层组 */
  removeLayer: (name) => {
    const group = layerGroups.get(name)
    if (group && map) {
      map.removeLayer(group)
      layerGroups.delete(name)
    }
  },
  /** 添加标记 */
  addMarker: (lat, lng, popup, layer = 'default') => {
    const marker = L.marker([lat, lng])
    if (popup) marker.bindPopup(sanitizeHTML(popup))
    const group = getOrCreateLayer(layer)
    group.addLayer(marker)
    return marker
  },
  /** 清除所有标记 */
  clearMarkers: () => {
    for (const [, group] of layerGroups) {
      group.clearLayers()
    }
    markerCache.clear()
  },
  /** 失效尺寸 */
  invalidateSize: () => map?.invalidateSize(),
  /** P2: 获取所有图层名称 */
  listLayers: () => [...layerGroups.keys()],
})
</script>

<template>
  <div class="leaflet-map-wrapper" :class="{ dark: dark }" :style="{ height: height }">
    <div ref="mapContainer" class="leaflet-map-container"></div>

    <!-- P2: Loading 蒙层 -->
    <Transition name="fade">
      <div v-if="loading" class="map-loading">
        <span class="loading-spinner" />
        <span>地图加载中...</span>
      </div>
    </Transition>

    <!-- 工具栏 -->
    <div class="leaflet-map-toolbar">
      <span class="tile-label">{{ currentTileName }}</span>

      <!-- Feature: 全屏按钮 -->
      <button
        v-if="showFullscreen"
        class="toolbar-btn"
        :title="isFullscreen ? '退出全屏' : '全屏'"
        @click="toggleFullscreen"
      >
        {{ isFullscreen ? '[-]' : '[ ]' }}
      </button>

      <!-- Feature: 图层切换按钮 -->
      <button
        v-for="[name] in [...layerGroups].filter(([n]) => n !== 'default')"
        :key="name"
        class="toolbar-btn layer-toggle"
        @click="toggleLayer(name)"
      >
        {{ name }}
      </button>

      <slot name="toolbar" />
    </div>
  </div>
</template>

<style scoped>
/* ── 容器 ── */
.leaflet-map-wrapper {
  position: relative;
  width: 100%;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  transition: box-shadow 0.3s;
}

/* P2: dark mode 容器 */
.leaflet-map-wrapper.dark {
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.4);
}

.leaflet-map-container {
  width: 100%;
  height: 100%;
}

/* ── Loading 蒙层 (P2) ── */
.map-loading {
  position: absolute;
  inset: 0;
  z-index: 1001;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(2px);
  font-size: 14px;
  color: #666;
}

.dark .map-loading {
  background: rgba(30, 30, 30, 0.85);
  color: #ccc;
}

.loading-spinner {
  width: 28px;
  height: 28px;
  border: 3px solid #e0e0e0;
  border-top-color: #1a73e8;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* 加载淡入淡出 */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* ── 工具栏 ── */
.leaflet-map-toolbar {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 1000;
  display: flex;
  align-items: center;
  gap: 8px;
}

.tile-label {
  background: rgba(255, 255, 255, 0.92);
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 12px;
  color: #666;
  pointer-events: none;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.12);
}

.dark .tile-label {
  background: rgba(40, 40, 40, 0.92);
  color: #aaa;
}

/* ── 工具栏按钮 (Feature: 全屏 + 图层切换) ── */
.toolbar-btn {
  padding: 3px 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.9);
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
  color: #555;
  white-space: nowrap;
}
.toolbar-btn:hover {
  background: #1a73e8;
  color: #fff;
  border-color: #1a73e8;
}

.dark .toolbar-btn {
  background: rgba(40, 40, 40, 0.9);
  border-color: #444;
  color: #aaa;
}
.dark .toolbar-btn:hover {
  background: #1a73e8;
  color: #fff;
  border-color: #1a73e8;
}
</style>
