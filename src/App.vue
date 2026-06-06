<script setup>
/**
 * LeafletMap v2 演示 — 展示:
 *   dark mode · loading · 多图层 · 增量 markers · XSS 防护
 */
import { ref } from 'vue'
import LeafletMap from './components/LeafletMap.vue'

const mapRef = ref(null)

// ── 状态 ─────────────────────────────────────────────
const currentTile = ref('gaode')
const darkMode = ref(false)
const mapCenter = ref([35.0, 105.0])
const mapZoom = ref(5)
const lastClick = ref(null)
const currentView = ref(null)
const loading = ref(true)

// ── 中国主要城市标记 (layer 区分图层组) ──────────────
const cities = ref([
  { lat: 39.9, lng: 116.4, popup: '<b>北京</b><br>首都 · 人口 2154 万',         tooltip: '北京',   layer: 'capitals' },
  { lat: 31.2, lng: 121.5, popup: '<b>上海</b><br>直辖市 · 人口 2487 万',       tooltip: '上海',   layer: 'capitals' },
  { lat: 23.1, lng: 113.3, popup: '<b>广州</b><br>广东省会 · 人口 1868 万',     tooltip: '广州',   layer: 'provincial' },
  { lat: 22.5, lng: 114.1, popup: '<b>深圳</b><br>经济特区 · 人口 1756 万',     tooltip: '深圳',   layer: 'provincial' },
  { lat: 30.6, lng: 104.0, popup: '<b>成都</b><br>四川省会 · 人口 2093 万',     tooltip: '成都',   layer: 'provincial' },
  { lat: 30.3, lng: 120.2, popup: '<b>杭州</b><br>浙江省会 · 人口 1220 万',     tooltip: '杭州',   layer: 'provincial' },
  { lat: 34.3, lng: 108.9, popup: '<b>西安</b><br>陕西省会 · 人口 1295 万',     tooltip: '西安',   layer: 'provincial' },
  { lat: 29.6, lng: 106.5, popup: '<b>重庆</b><br>直辖市 · 人口 3205 万',       tooltip: '重庆',   layer: 'capitals' },
])

// XSS 攻击测试标记 (sanitize:false 演示)
const xssTest = ref(false)
const testMarkers = ref([])

// ── 瓦片源选项 ───────────────────────────────────────
const tileOptions = [
  { value: 'gaode',      label: '高德地图' },
  { value: 'gaode-sat',  label: '高德卫星' },
  { value: 'osm',        label: 'OpenStreetMap' },
  { value: 'carto',      label: 'CartoDB' },
  { value: 'topo',       label: '地形图' },
]

// ── 图层统计 ─────────────────────────────────────────
const layerCount = ref(0)

// ── 事件处理 ─────────────────────────────────────────
function onReady(map) {
  console.log('[LeafletMap] 地图就绪, 中心:', map.getCenter())
}

function onLoaded() {
  loading.value = false
  layerCount.value = mapRef.value?.listLayers()?.length || 0
}

function onMapClick(latlng) {
  lastClick.value = { lat: latlng.lat.toFixed(4), lng: latlng.lng.toFixed(4) }
}

function onMoveEnd({ center, zoom }) {
  currentView.value = {
    center: center.map((c) => c.toFixed(4)),
    zoom,
  }
}

// P0 fix: 越界保护
function onMarkerClick(marker, index) {
  const allMarkers = cities.value
  if (index >= 0 && index < allMarkers.length) {
    const city = allMarkers[index]
    console.log('[LeafletMap] 标记点击:', city.tooltip)
  }
}

// ── 操作方法 ─────────────────────────────────────────
function flyToBeijing() {
  mapRef.value?.flyTo([39.9, 116.4], 12)
}

function fitAllCities() {
  mapRef.value?.fitMarkers()
}

function resetView() {
  mapRef.value?.setView([35.0, 105.0], 5)
}

function addRandomCity() {
  const lat = 22 + Math.random() * 20
  const lng = 100 + Math.random() * 25
  const names = ['昆明', '拉萨', '南宁', '贵阳', '福州', '长沙', '武汉', '郑州']
  const name = names[Math.floor(Math.random() * names.length)]
  cities.value.push({
    lat, lng,
    popup: `<b>${name}</b><br>随机添加`,
    tooltip: name,
  })
  // 延迟获取图层信息 (等待增量更新完成)
  setTimeout(() => {
    layerCount.value = mapRef.value?.listLayers()?.length || 0
  }, 0)
}

function removeLastCity() {
  if (cities.value.length > 0) {
    cities.value.pop()
    setTimeout(() => {
      layerCount.value = mapRef.value?.listLayers()?.length || 0
    }, 0)
  }
}

function toggleDark() {
  darkMode.value = !darkMode.value
}

// P0: XSS 防护演示
function toggleXSSTest() {
  xssTest.value = !xssTest.value
  if (xssTest.value) {
    // 恶意输入 — sanitize 默认开启，会被转义
    const malicious = {
      lat: 40.0, lng: 117.0,
      popup: '<img src=x onerror="alert(\'XSS!\')">',
      tooltip: 'XSS Test',
      layer: 'test',
    }
    // P0: sanitize:false 允许原始 HTML (仅演示用)
    const malicious2 = {
      lat: 41.0, lng: 117.0,
      popup: '<span style="color:red;font-weight:bold">原始 HTML 注入</span>',
      tooltip: 'Raw HTML',
      sanitize: false,
      layer: 'test',
    }
    testMarkers.value = [malicious, malicious2]
  } else {
    testMarkers.value = []
  }
  setTimeout(() => {
    layerCount.value = mapRef.value?.listLayers()?.length || 0
  }, 0)
}
</script>

<template>
  <div class="app">
    <header class="app-header">
      <h1>🗺️ LeafletMap v2</h1>
      <p>Leaflet 1.9.4 · Vue 3 · XSS 防护 · 增量更新 · 多图层 · Dark Mode</p>
    </header>

    <!-- 控制栏 -->
    <div class="controls">
      <div class="control-group">
        <label>瓦片源</label>
        <select v-model="currentTile">
          <option v-for="t in tileOptions" :key="t.value" :value="t.value">
            {{ t.label }}
          </option>
        </select>
      </div>

      <div class="control-group">
        <button class="btn" @click="toggleDark">
          {{ darkMode ? '☀️ 亮色' : '🌙 暗色' }}
        </button>
        <button class="btn" @click="flyToBeijing">飞到北京</button>
        <button class="btn" @click="fitAllCities">自适应全部</button>
        <button class="btn" @click="resetView">重置视图</button>
      </div>

      <div class="control-group">
        <button class="btn btn-accent" @click="addRandomCity">+ 随机城市</button>
        <button class="btn btn-accent" @click="removeLastCity">- 移除最后</button>
        <button class="btn btn-warn" @click="toggleXSSTest">
          {{ xssTest ? '隐藏 XSS 测试' : 'XSS 测试' }}
        </button>
      </div>

      <div class="control-group info-panel" v-if="lastClick">
        <span>点击: {{ lastClick.lat }}, {{ lastClick.lng }}</span>
      </div>
      <div class="control-group info-panel" v-if="currentView">
        <span>视野: {{ currentView.center[0] }}, {{ currentView.center[1] }} | Z{{ currentView.zoom }}</span>
      </div>
      <div class="control-group info-panel">
        <span>图层: {{ layerCount }} 组 | 标记: {{ cities.length + testMarkers.length }} 个</span>
      </div>
    </div>

    <!-- 地图 -->
    <LeafletMap
      ref="mapRef"
      :center="mapCenter"
      :zoom="mapZoom"
      :tile-source="currentTile"
      :dark="darkMode"
      :markers="[...cities, ...testMarkers]"
      :show-scale="true"
      height="550px"
      @ready="onReady"
      @loaded="onLoaded"
      @click="onMapClick"
      @moveend="onMoveEnd"
      @marker-click="onMarkerClick"
    >
      <template #toolbar>
        <span style="font-size:12px;color:#999">
          {{ cities.length + testMarkers.length }} 标记
        </span>
      </template>
    </LeafletMap>

    <!-- Changelog -->
    <details class="api-doc">
      <summary><b>v2 改进清单</b></summary>
      <div class="changelog">
        <table>
          <thead>
            <tr><th>优先级</th><th>改进项</th><th>状态</th><th>说明</th></tr>
          </thead>
          <tbody>
            <tr class="p0"><td>P0</td><td>XSS sanitize</td><td>✅</td><td><code>sanitizeHTML()</code> 默认转义 popup；<code>sanitize:false</code> 允许原始 HTML</td></tr>
            <tr class="p0"><td>P0</td><td>索引越界防护</td><td>✅</td><td><code>onMarkerClick</code> 增加边界检查</td></tr>
            <tr class="p1"><td>P1</td><td>createTileLayer 消除重复</td><td>✅</td><td>提取公共函数，initMap 与 watch 复用</td></tr>
            <tr class="p1"><td>P1</td><td>增量 marker 更新</td><td>✅</td><td>Map 缓存 → 只增删变化部分，无闪烁</td></tr>
            <tr class="p1"><td>P1</td><td>JSDoc 类型标注</td><td>✅</td><td>Props / State / Functions 全覆盖</td></tr>
            <tr class="p1"><td>P1</td><td>Props validator</td><td>✅</td><td><code>tileSource</code> 添加 validator 校验</td></tr>
            <tr class="p2"><td>P2</td><td>Loading 状态 + 动画</td><td>✅</td><td>瓦片加载中蒙层 + spinner</td></tr>
            <tr class="p2"><td>P2</td><td>Dark mode</td><td>✅</td><td><code>dark</code> prop → CartoDB 暗色瓦片 + UI 适配</td></tr>
            <tr class="p2"><td>P2</td><td>图层组管理</td><td>✅</td><td><code>getOrCreateLayer</code> / <code>addLayer</code> / <code>removeLayer</code> / <code>listLayers</code></td></tr>
            <tr class="p3"><td>P2</td><td>showScale 响应式</td><td>✅</td><td>watch → 动态添加/移除比例尺控件</td></tr>
            <tr class="p3"><td>P2</td><td>loaded / layer-added 事件</td><td>✅</td><td>新增 2 个 emit</td></tr>
          </tbody>
        </table>
      </div>
    </details>
  </div>
</template>

<style>
/* 全局 — 不污染第三方 Leaflet 实例 */
.leaflet-map-wrapper .leaflet-container {
  font-family: inherit;
}
</style>

<style scoped>
.app {
  max-width: 1100px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.app-header {
  text-align: center;
  margin-bottom: 16px;
}
.app-header h1 {
  margin: 0;
  font-size: 26px;
  color: #1a1a2e;
}
.app-header p {
  margin: 4px 0 0;
  color: #888;
  font-size: 14px;
}

/* ── 控制栏 ── */
.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
  padding: 12px 16px;
  background: #f9f9fb;
  border-radius: 8px;
  border: 1px solid #eee;
}

.control-group {
  display: flex;
  align-items: center;
  gap: 6px;
}

.control-group label {
  font-size: 13px;
  color: #666;
  font-weight: 500;
}

select {
  padding: 5px 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 13px;
  background: #fff;
  cursor: pointer;
}

.btn {
  padding: 5px 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #fff;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}
.btn:hover {
  background: #1a73e8;
  color: #fff;
  border-color: #1a73e8;
}

.btn-accent {
  border-color: #34a853;
  color: #34a853;
}
.btn-accent:hover {
  background: #34a853;
  color: #fff;
  border-color: #34a853;
}

.btn-warn {
  border-color: #ea4335;
  color: #ea4335;
}
.btn-warn:hover {
  background: #ea4335;
  color: #fff;
  border-color: #ea4335;
}

.info-panel {
  padding: 4px 12px;
  background: #eef;
  border-radius: 4px;
  font-size: 12px;
  color: #556;
}

/* ── Changelog ── */
.api-doc {
  margin-top: 16px;
  padding: 16px;
  background: #fafafa;
  border: 1px solid #eee;
  border-radius: 8px;
}
.api-doc summary {
  cursor: pointer;
  font-size: 15px;
  margin-bottom: 12px;
}
.changelog table {
  width: 100%;
  font-size: 13px;
  border-collapse: collapse;
}
.changelog th {
  text-align: left;
  padding: 6px 10px;
  background: #f0f0f0;
  border-bottom: 2px solid #ddd;
  font-size: 12px;
}
.changelog td {
  padding: 6px 10px;
  border-bottom: 1px solid #eee;
}
.changelog code {
  background: #e8e8f0;
  padding: 1px 5px;
  border-radius: 3px;
  font-size: 11px;
}
.changelog .p0 { background: #fff0f0; }
.changelog .p1 { background: #fffbe6; }
.changelog .p2 { background: #f0f8ff; }
.changelog .p3 { background: #fafafa; }
</style>
