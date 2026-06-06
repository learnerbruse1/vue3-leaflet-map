<script setup>
/**
 * CitySearchPanel — 城市标记搜索过滤组件
 *
 * 功能: 实时搜索过滤 + 防抖 + 地图联动
 */
import { ref, watch, onUnmounted, computed } from 'vue'

// =================================================================
//  Props
// =================================================================
const props = defineProps({
  /** v-model 搜索文本 */
  modelValue: { type: String, default: '' },
  /** 占位文本 */
  placeholder: { type: String, default: '搜索城市...' },
  /** 防抖间隔 (ms) */
  debounceMs: { type: Number, default: 300 },
  /** 城市列表 */
  cities: { type: Array, default: () => [] },
})

// =================================================================
//  Emits
// =================================================================
const emit = defineEmits(['update:modelValue', 'filter'])

// =================================================================
//  State
// =================================================================
const inputText = ref(props.modelValue)
const inputEl = ref(null)
let debounceTimer = null

// 是否有输入内容
const hasValue = computed(() => inputText.value.trim().length > 0)

// =================================================================
//  防抖逻辑
// =================================================================
function onInput(e) {
  const val = e.target.value
  inputText.value = val

  // 清除旧定时器 (P1 边界: 防止内存泄漏)
  clearTimeout(debounceTimer)

  debounceTimer = setTimeout(() => {
    // 纯空格视为空 (P1 边界)
    const trimmed = val.trim()
    emit('update:modelValue', trimmed)
    performFilter(trimmed)
  }, props.debounceMs)
}

// =================================================================
//  过滤逻辑
// =================================================================
function performFilter(query) {
  if (!query) {
    // 空输入 → 全部显示 (P1 边界)
    emit('filter', props.cities.map((_, i) => i))
    return
  }

  const lowerQuery = query.toLowerCase()
  const matched = []

  props.cities.forEach((city, i) => {
    // P1: name || tooltip 双重匹配
    const name = (city.name || city.tooltip || '').toLowerCase()
    if (name.includes(lowerQuery)) {
      matched.push(i)
    }
  })

  emit('filter', matched)
}

// =================================================================
//  清除
// =================================================================
function clearSearch() {
  inputText.value = ''
  emit('update:modelValue', '')
  emit('filter', props.cities.map((_, i) => i))
  inputEl.value?.focus()
}

// =================================================================
//  外部 modelValue 同步
// =================================================================
watch(() => props.modelValue, (val) => {
  if (val !== inputText.value) {
    inputText.value = val
  }
})

// =================================================================
//  生命周期
// =================================================================
onUnmounted(() => {
  clearTimeout(debounceTimer)  // P1 边界: 组件销毁时清理定时器
})

// 匹配计数 (UI 显示用)
const matchedCount = computed(() => {
  if (!inputText.value.trim()) return props.cities.length
  const q = inputText.value.trim().toLowerCase()
  return props.cities.filter(c =>
    (c.name || c.tooltip || '').toLowerCase().includes(q)
  ).length
})

// 暴露 input 引用 (焦点管理)
defineExpose({ focus: () => inputEl.value?.focus() })
</script>

<template>
  <div class="search-panel">
    <div class="search-input-wrap">
      <!-- 搜索图标 -->
      <svg class="search-icon" viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
        <path fill="currentColor" d="M15.5 14h-.79l-.28-.27A6.47 6.47 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/>
      </svg>

      <input
        ref="inputEl"
        :value="inputText"
        :placeholder="placeholder"
        class="search-input"
        aria-label="搜索城市"
        autocomplete="off"
        @input="onInput"
      />

      <!-- 清除按钮 — 有内容时显示 (P1 交互) -->
      <button
        v-if="hasValue"
        class="search-clear"
        aria-label="清除搜索"
        @click="clearSearch"
      >
        &times;
      </button>
    </div>

    <!-- 结果计数 (P1 aria-live) -->
    <div class="search-count" aria-live="polite">
      <slot name="count" :total="cities.length" :matched="matchedCount">
        找到 {{ matchedCount }} / {{ cities.length }} 个城市
      </slot>
    </div>

    <!-- 无匹配提示 (P1 边界) -->
    <div v-if="cities.length > 0 && hasValue && matchedCount === 0" class="search-empty">
      无匹配城市
    </div>
  </div>
</template>

<style scoped>
/* ── 面板容器 ── */
.search-panel {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 1000;
  min-width: 220px;
}

/* ── 输入框容器 ── */
.search-input-wrap {
  display: flex;
  align-items: center;
  gap: 6px;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(8px);
  border-radius: 8px;
  padding: 6px 10px;
  border: 1.5px solid transparent;
  transition: border-color 0.25s, box-shadow 0.25s;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
}

/* P1: 焦点高亮 */
.search-input-wrap:focus-within {
  border-color: #1a73e8;
  box-shadow: 0 2px 14px rgba(26, 115, 232, 0.18);
}

/* ── 输入框 ── */
.search-input {
  flex: 1;
  border: none;
  outline: none;
  background: transparent;
  font-size: 14px;
  color: #333;
  min-width: 0;
}
.search-input::placeholder {
  color: #aaa;
}

/* ── 图标 ── */
.search-icon {
  color: #999;
  flex-shrink: 0;
}

/* ── 清除按钮 ── */
.search-clear {
  flex-shrink: 0;
  width: 22px;
  height: 22px;
  border: none;
  background: #e0e0e0;
  color: #666;
  border-radius: 50%;
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}
.search-clear:hover {
  background: #ccc;
  color: #333;
}

/* ── 结果计数 ── */
.search-count {
  margin-top: 6px;
  padding: 3px 10px;
  font-size: 12px;
  color: #888;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 4px;
  backdrop-filter: blur(4px);
}

/* ── 空结果 ── */
.search-empty {
  margin-top: 4px;
  padding: 4px 10px;
  font-size: 12px;
  color: #c0392b;
  background: rgba(255, 240, 240, 0.9);
  border-radius: 4px;
}
</style>
