## 📝 PR 描述

### 变更类型
- [ ] Bug 修复
- [x] 新功能
- [x] 文档更新
- [ ] 重构

### 概述
合并 `feature/map-controls` 分支，为 LeafletMap 组件新增全屏切换和图层可见性控制功能。

### 变更内容
| 文件 | 变更 | 说明 |
|------|------|------|
| `src/components/LeafletMap.vue` | +105 -1 | 全屏控件 + 图层切换按钮 |

### 功能清单
- [x] 全屏切换按钮 (浏览器 Fullscreen API)
- [x] ESC 键同步全屏状态
- [x] 图层组可见性切换按钮 (非 default 图层自动生成)
- [x] 工具栏按钮暗色模式适配
- [x] showFullscreen prop (Boolean, default false)

### 测试
- [x] `vite build` 构建通过
- [x] 全屏按钮切换正常
- [x] 图层切换不影响地图状态

### 截图
```
git log --graph --oneline --all --decorate
*   bd1f439 (HEAD -> main) Merge branch 'feature/map-controls'
|\
| * cc75d4b (feature/map-controls) feat: add fullscreen toggle and layer visibility controls
|/
* 0f7659e chore: add lockfile, static assets, and scaffold component
* d8b788f docs: add prompt engineering comparison artifacts
* 450eedb feat: add CitySearchPanel with debounced search and a11y
* f63593d feat: add LeafletMap component with multi-tile support
* 8a7534c chore: scaffold Vue 3 + Vite project
```
