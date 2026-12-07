<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'

type Layer = { id: string; title: string; items: { id: string; name: string; icon: string; color: string }[] }
type Pin = { id: number; title: string; kind: string; categoryId: string; statusId: string; desc: string; icon: string; color: string; lng: number; lat: number; status: string }
const layers: Layer[] = [
  { id: 'event', title: '社交与活动', items: [{id:'walk',name:'结伴活动',icon:'👥',color:'#ed5b91'},{id:'interest',name:'兴趣组队',icon:'🏆',color:'#f5a623'},{id:'sport',name:'运动健身',icon:'🏃',color:'#20ad68'},{id:'meal',name:'聚餐拼单',icon:'🍴',color:'#a76be8'}] },
  { id: 'service', title: '生活服务', items: [{id:'repair',name:'家庭维修',icon:'🔧',color:'#f39b22'},{id:'clean',name:'家政清洁',icon:'🏠',color:'#3297db'},{id:'care',name:'陪诊陪伴',icon:'✚',color:'#ec6875'},{id:'errand',name:'跑腿代办',icon:'🛵',color:'#21ae75'},{id:'pet',name:'宠物服务',icon:'🐾',color:'#89959b'},{id:'skill',name:'个人技能',icon:'🎓',color:'#a56be2'}] },
  { id: 'shop', title: '消费与商业', items: [{id:'food',name:'餐饮美食',icon:'🏪',color:'#a86be5'},{id:'fun',name:'休闲娱乐',icon:'🎟️',color:'#f4a12d'},{id:'deal',name:'商家优惠',icon:'💎',color:'#329ce0'},{id:'market',name:'本地购物',icon:'🛍️',color:'#38ae77'},{id:'experience',name:'体验活动',icon:'⭐',color:'#9b6ce4'},{id:'swap',name:'闲置交换',icon:'♻️',color:'#32a9a4'}] },
  { id: 'space', title: '公共空间与资源', items: [{id:'court',name:'运动场地',icon:'🌲',color:'#27a85d'},{id:'park',name:'公园绿地',icon:'🌳',color:'#42a77a'},{id:'facility',name:'公共设施',icon:'🏢',color:'#e99b38'},{id:'venue',name:'活动空间',icon:'⛺',color:'#a36de2'}] },
  { id: 'status', title: '地图内容状态', items: [{id:'now',name:'正在发生',icon:'⚡',color:'#28a5e8'},{id:'join',name:'等待参与',icon:'◷',color:'#f0a331'},{id:'bookable',name:'可预约',icon:'✓',color:'#48ad72'},{id:'open',name:'长期开放',icon:'∞',color:'#a36be4'}] }
]
const pins: Pin[] = [
  {id:1,title:'周末徒步',kind:'活动邀约',categoryId:'walk',statusId:'join',desc:'3 人同行 · 欢迎加入',icon:'🏃',color:'#25ae68',lng:120.0912,lat:30.8971,status:'等待参与'},
  {id:2,title:'换灯泡',kind:'家庭维修',categoryId:'repair',statusId:'bookable',desc:'附近服务者 · 可预约',icon:'🔧',color:'#f19a24',lng:120.0808,lat:30.8918,status:'可预约'},
  {id:3,title:'羽毛球活动',kind:'运动健身',categoryId:'sport',statusId:'now',desc:'今晚 19:00 · 报名中',icon:'🏸',color:'#e94f86',lng:120.0962,lat:30.8898,status:'正在发生'},
  {id:4,title:'咖啡店',kind:'商家优惠',categoryId:'deal',statusId:'open',desc:'附近商家 · 优惠体验',icon:'☕',color:'#9560df',lng:120.0758,lat:30.8848,status:'长期开放'},
  {id:5,title:'家政服务',kind:'家政清洁',categoryId:'clean',statusId:'bookable',desc:'可预约上门服务',icon:'🏠',color:'#329ce0',lng:120.1015,lat:30.8828,status:'可预约'}
]
const selectedLayers = ref<string[]>(layers.flatMap(g => g.items.map(i => i.id)))
const expanded = ref<string[]>(layers.map(g => g.id))
const panel = ref(false), selected = ref<Pin|null>(null), keyword = ref(''), activeTab = ref('附近')
const mapStatus = ref('真实地图已加载')
const locationMessage = ref('')
const locating = ref(false)
let map: L.Map | null = null
let markerInstances: L.Marker[] = []
let myLocationMarker: L.Marker | null = null
let myAccuracyCircle: L.Circle | null = null
const categoryLayerIds = computed(() => layers.filter(g=>g.id!=='status').flatMap(g=>g.items.map(i=>i.id)))
const statusLayerIds = computed(() => layers.find(g=>g.id==='status')?.items.map(i=>i.id) ?? [])
const activeQuickGroup = computed(() => {
  const selectedCategories=categoryLayerIds.value.filter(id=>selectedLayers.value.includes(id))
  if (selectedCategories.length===categoryLayerIds.value.length) return 'all'
  const matched=layers.find(g=>g.id!=='status' && g.items.length===selectedCategories.length && g.items.every(i=>selectedCategories.includes(i.id)))
  return matched?.id ?? ''
})
const filteredPins = computed(() => pins.filter(p =>
  selectedLayers.value.includes(p.categoryId) &&
  selectedLayers.value.includes(p.statusId) &&
  (!keyword.value || p.title.includes(keyword.value) || p.kind.includes(keyword.value))
))
const feed = computed(() => filteredPins.value.filter(p => activeTab.value==='附近' || (activeTab.value==='活动' ? p.kind.includes('活动') || p.kind.includes('运动') : activeTab.value==='服务' ? p.kind.includes('维修') || p.kind.includes('家政') : p.kind.includes('商家'))))
function toggleLayer(id:string) {
  selectedLayers.value = selectedLayers.value.includes(id)
    ? selectedLayers.value.filter(x=>x!==id)
    : [...selectedLayers.value,id]
  if (selected && !filteredPins.value.some(p=>p.id===selected.value?.id)) selected.value=null
}
function toggleGroup(id:string) {
 const g=layers.find(x=>x.id===id); if(!g)return
 const ids=g.items.map(x=>x.id), allOn=ids.every(x=>selectedLayers.value.includes(x))
 selectedLayers.value=allOn?selectedLayers.value.filter(x=>!ids.includes(x)):[...new Set([...selectedLayers.value,...ids])]
 selected.value=null
 // 图层开关只改变选择状态；统一由 filteredPins 监听器刷新地图，避免漏刷或重复刷
}
function toggleExpand(id:string) { expanded.value=expanded.value.includes(id)?expanded.value.filter(x=>x!==id):[...expanded.value,id] }
function selectQuickGroup(groupId:string) {
  const group=layers.find(g=>g.id===groupId)
  if (!group) return
  const statusIds=layers.find(g=>g.id==='status')?.items.map(i=>i.id) ?? []
  selectedLayers.value=[...group.items.map(i=>i.id),...statusIds]
  activeTab.value=groupId==='event'?'活动':groupId==='service'?'服务':groupId==='shop'?'商家':'附近'
  selected.value=null
  renderMarkers()
}
function resetLayers() {
  selectedLayers.value = layers.flatMap(g=>g.items.map(i=>i.id))
  renderMarkers()
}
function renderMarkers() {
  if (!map) return
  markerInstances.forEach(m=>m.remove()); markerInstances=[]
  filteredPins.value.forEach(p => {
    const icon = L.divIcon({className:'xianji-marker-wrap',html:'<div class="map-marker" style="--pin-color:'+p.color+'"><span class="marker-icon">'+p.icon+'</span><b>'+p.title+'</b></div>',iconSize:[96,76],iconAnchor:[48,68]})
    const marker = L.marker([p.lat,p.lng],{icon}).addTo(map!)
    const popupHtml = '<div class="pin-popup"><strong>'+p.title+'</strong><div class="pin-popup-meta">'+p.kind+' · '+p.status+'</div><p>'+p.desc+'</p></div>'
    marker.bindPopup(popupHtml,{className:'xianji-popup',closeButton:true,autoPan:true,maxWidth:220})
    markerInstances.push(marker)
  })
}
function initMap() {
  map = L.map('real-map',{zoomControl:false,attributionControl:true,preferCanvas:true}).setView([30.8944,120.0868],14)
  L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png',{subdomains:'abcd',maxZoom:20,attribution:'© <a href="https://www.openstreetmap.org/copyright" target="_blank" rel="noreferrer">OpenStreetMap</a> · © <a href="https://carto.com/attributions" target="_blank" rel="noreferrer">CARTO</a>'}).addTo(map)
  L.control.zoom({position:'bottomright'}).addTo(map)
  mapStatus.value='彩色城市地图已加载 · © OpenStreetMap · CARTO'
  renderMarkers()
}
let locationWatchId: number | null = null
let centeredOnFirstFix = false
function locate() {
  if (!('geolocation' in navigator)) {
    locationMessage.value='此浏览器没有提供 GPS 定位接口。请复制网址到手机 Chrome/Safari 打开'
    return
  }
  if (!window.isSecureContext) {
    locationMessage.value='网页不是安全 HTTPS 环境，浏览器已限制定位。请使用 GitHub Pages 地址'
    return
  }
  if (locationWatchId !== null) {
    navigator.geolocation.clearWatch(locationWatchId)
    locationWatchId = null
  }
  locating.value=true
  centeredOnFirstFix=false
  locationMessage.value='正在连接手机 GPS…请在浏览器弹窗中选择“允许”'
  // watchPosition 会持续接收手机位置更新；首次定位成功后地图立即跳转，
  // 后续位置变化时同步更新蓝点和精度圈。
  locationWatchId = navigator.geolocation.watchPosition(pos => {
    locating.value=false
    if (!map) { locationMessage.value='地图尚未准备好，请刷新页面重试'; return }
    const point:L.LatLngExpression=[pos.coords.latitude,pos.coords.longitude]
    if (myLocationMarker) {
      myLocationMarker.setLatLng(point)
    } else {
      const locationIcon=L.divIcon({
        className:'xianji-my-location',
        html:'<div class="my-location-pulse"><span></span></div>',
        iconSize:[30,30],
        iconAnchor:[15,15]
      })
      myLocationMarker=L.marker(point,{icon:locationIcon,zIndexOffset:2000}).addTo(map)
        .bindPopup('你现在的位置')
    }
    if (myAccuracyCircle) {
      myAccuracyCircle.setLatLng(point).setRadius(pos.coords.accuracy)
    } else {
      myAccuracyCircle=L.circle(point,{radius:pos.coords.accuracy,color:'#1689ed',weight:1,fillColor:'#1689ed',fillOpacity:.10}).addTo(map)
    }
    // 首次定位或用户主动重新定位时移动地图；持续 GPS 更新只更新蓝点和精度圈，避免地图动画反复打断用户拖动。
    if (!centeredOnFirstFix) {
      map.flyTo(point,17,{duration:.8})
      centeredOnFirstFix=true
    }
    locationMessage.value='手机 GPS 已连接 · 精度约 '+Math.round(pos.coords.accuracy)+' 米'
  },err => {
    locating.value=false
    if (err.code===1) locationMessage.value='浏览器拒绝了定位：请在 Chrome 地址栏左侧的网站设置中，把“位置”改为允许'
    else if (err.code===2) locationMessage.value='设备没有返回 GPS 位置：请检查系统定位开关，并移到室外重试'
    else if (err.code===3) locationMessage.value='等待手机 GPS 超时：请在室外重试，或检查浏览器是否允许定位'
    else locationMessage.value='浏览器定位接口错误，代码 '+err.code+'：'+err.message
  },{enableHighAccuracy:true,timeout:30000,maximumAge:0})
}
watch(
  () => filteredPins.value.map(p=>p.id).join(','),
  () => {
    renderMarkers()
    if (selected.value && !filteredPins.value.some(p=>p.id===selected.value?.id)) selected.value=null
  },
  { flush:'post' }
)
onMounted(initMap)
onBeforeUnmount(()=>{ if(locationWatchId!==null) navigator.geolocation?.clearWatch(locationWatchId); locationWatchId=null; if(map){map.remove();map=null} myLocationMarker=null; myAccuracyCircle=null })
</script>

<template>
<main class="app-shell">
  <div id="real-map" class="real-map"></div>
  <div v-if="locationMessage" class="map-state map-message"><span>📍</span><b>{{locationMessage}}</b><button @click="locationMessage=''">×</button></div>
  <header class="top-ui">
    <div class="topline"><div class="brand">闲集</div><div class="location">📍 让附近的人彼此发现</div><button class="city">📍 湖州 · 吴兴区⌄</button></div>
    <label class="searchbar"><span>⌕</span><input v-model="keyword" placeholder="搜索附近的活动、服务或需求…" /></label>
    <div class="quick-filters"><button class="filter" :class="{active:activeQuickGroup==='all'}" @click="resetLayers">全部⌄</button><button class="filter" :class="{active:activeQuickGroup==='event'}" @click="selectQuickGroup('event')">🏃 活动</button><button class="filter" :class="{active:activeQuickGroup==='service'}" @click="selectQuickGroup('service')">🛠 服务</button><button class="filter" :class="{active:activeQuickGroup==='shop'}" @click="selectQuickGroup('shop')">🏪 商家</button><button class="filter" :class="{active:activeQuickGroup==='space'}" @click="selectQuickGroup('space');panel=true">📍 场地</button><button class="layer-round" @click="panel=!panel">▱</button></div>
  </header>
  <button class="locate-btn" :class="{locating}" :disabled="locating" @click="locate" :aria-label="locating ? '正在定位' : '定位到我的位置'" style="position:absolute!important;top:230px!important;right:16px!important;bottom:auto!important;z-index:10000!important;display:flex!important;visibility:visible!important;opacity:1!important"><span class="locate-symbol">◎</span><span>{{locating ? '定位中…' : '我的位置'}}</span></button>
  <aside v-if="panel" class="layer-panel">
    <div class="panel-head"><b>▱ 地图图层</b><button @click="panel=false">×</button></div>
    <div class="all-row"><b>📍 显示全部</b><button class="switch" :class="{enabled:selectedLayers.length>0}" @click="selectedLayers.length ? selectedLayers=[] : resetLayers()"></button></div>
    <section v-for="group in layers" :key="group.id" class="layer-group">
      <div class="group-title"><button class="group-master" @click="toggleGroup(group.id)"><span class="check" :class="{checked:group.items.every(i=>selectedLayers.includes(i.id))}">{{group.items.every(i=>selectedLayers.includes(i.id))?'✓':''}}</span><b>{{group.title}}</b></button><button class="group-expand" @click="toggleExpand(group.id)">{{expanded.includes(group.id)?'收起⌃':'展开⌄'}}</button></div>
      <div v-if="expanded.includes(group.id)" class="layer-items">
        <button v-for="item in group.items" :key="item.id" class="layer-item" @click="toggleLayer(item.id)"><span class="check" :class="{checked:selectedLayers.includes(item.id)}">{{selectedLayers.includes(item.id)?'✓':''}}</span><i :style="{color:item.color}">{{item.icon}}</i><span>{{item.name}}</span></button>
      </div>
    </section>
    <button class="reset-btn" @click="resetLayers">恢复默认</button>
  </aside>
  <button class="publish-btn" @click="mapStatus='发布功能将在下一阶段接入'">＋</button>
  <footer class="bottom-nav"><button class="current"><b>◆</b><small>首页</small></button><button><b>♧</b><small>消息</small></button><button><b>♙</b><small>我的</small></button></footer>
</main>
</template>
