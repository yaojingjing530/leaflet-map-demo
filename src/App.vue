<template>
  <div id="app">
    <h1 class="title">Leaflet 地图示例</h1>
    <!-- 通过 props 配置地图参数，组件可灵活复用 -->
    <LeafletMap
      :center="[39.9042, 116.4074]"
      :zoom="10"
      markerText="你好！这里是北京市中心。"
    />
  </div>
</template>

<script setup>
import LeafletMap from './LeafletMap.vue'
</script>

<style scoped>
.title {
  text-align: center;
  margin-bottom: 16px;
  color: #333;
  font-size: 24px;
}
</style>