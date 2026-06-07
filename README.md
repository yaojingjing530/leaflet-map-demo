# Leaflet 地图示例

基于 **Vue 3 + Vite + Leaflet** 的交互式地图应用，使用高德地图瓦片服务保障国内访问稳定。

## 功能特性

- 高德地图瓦片底图
- 可配置的地图中心点与缩放级别
- 标记点弹窗信息展示
- 响应式布局，适配移动端

## 技术栈

- **Vue 3** — 前端框架（Composition API）
- **Vite** — 构建工具
- **Leaflet** — 开源地图库

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 构建生产版本
npm run build
```

## 项目结构

```
src/
  App.vue          # 根组件，配置地图参数
  LeafletMap.vue   # 地图组件，封装 Leaflet 逻辑
  main.js          # 应用入口
  global.css       # 全局样式
```

## 许可证

MIT