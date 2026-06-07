<template>
  <!-- 地图容器，使用 ref 替代 id，避免多实例冲突 -->
  <div ref="mapRef" class="map-container"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

// 通过 props 接收配置，提升组件复用性
const props = defineProps({
  // 地图中心点坐标 [纬度, 经度]
  center: {
    type: Array,
    default: () => [39.9042, 116.4074]
  },
  // 缩放级别
  zoom: {
    type: Number,
    default: 10
  },
  // 标记点弹窗文字
  markerText: {
    type: String,
    default: '你好！这里是北京市中心。'
  },
  // 瓦片图层地址
  tileUrl: {
    type: String,
    default: 'https://webrd0{s}.is.autonavi.com/appmaptile?lang=zh_cn&size=1&scale=1&style=8&x={x}&y={y}&z={z}'
  },
  // 瓦片子域
  subdomains: {
    type: String,
    default: '1234'
  }
})

// 通过 ref 获取 DOM 元素，避免 id 选择器的多实例冲突
const mapRef = ref(null)
let map = null

onMounted(() => {
  // 初始化地图，使用 ref 获取容器节点
  map = L.map(mapRef.value).setView(props.center, props.zoom)

  // 加载瓦片图层
  const tileLayer = L.tileLayer(props.tileUrl, {
    maxZoom: 18,
    subdomains: props.subdomains,
    attribution: '&copy; <a href="https://www.amap.com">高德地图</a>'
  }).addTo(map)

  // 瓦片加载失败时的错误提示
  tileLayer.on('tileerror', () => {
    console.warn('[LeafletMap] 瓦片加载失败，请检查网络连接')
  })

  // 添加比例尺控件
  L.control.scale({ imperial: false, position: 'bottomleft' }).addTo(map)

  // 添加缩放控件
  L.control.zoom({ position: 'topright' }).addTo(map)

  // 添加标记点并绑定弹窗
  L.marker(props.center)
    .addTo(map)
    .bindPopup(props.markerText)
    .openPopup()
})

// 组件卸载时销毁地图实例，释放资源
onUnmounted(() => {
  if (map) {
    map.remove()
    map = null
  }
})
</script>

<style scoped>
/* 地图容器响应式高度，适配不同屏幕 */
.map-container {
  width: 100%;
  height: 600px;
  border-radius: 8px;
  overflow: hidden;
}

@media (max-width: 768px) {
  .map-container {
    height: 400px;
  }
}

@media (max-width: 480px) {
  .map-container {
    height: 300px;
  }
}
</style>