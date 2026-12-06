<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import AMapLoader from '@amap/amap-jsapi-loader'

type Layer = { id: string; title: string; items: { id: string; name: string; icon: string; color: string }[] }
type Pin = { id: number; title: string; kind: string; desc: string; icon: string; color: string; lng: number; lat: number; status: string }
const layers: Layer[] = [
  { id: 'event', title: '社交与活动', items: [{id:'walk',name:'结伴活动',icon:'👥',color:'#ed5b91'},{id:'interest',name:'兴趣组队',icon:'🏆',color:'#f5a623'},{id:'sport',name:'运动健身',icon:'🏃',color:'#20ad68'},{id:'meal',name:'聚餐拼单',icon:'🍴',color:'#a76be8'}] },
  { id: 'service', title: '生活服务', items: [{id:'repair',name:'家庭维修',icon:'🔧',color:'#f39b22'},{id:'clean',name:'家政清洁',icon:'🏠',color:'#3297db'},{id:'care',name:'陪诊陪伴',icon:'✚',color:'#ec6875'},{id:'errand',name:'跑腿代办',icon:'🛵',color:'#21ae75'},{id:'pet',name:'宠物服务',icon:'🐾',color:'#89959b'},{id:'skill',name:'个人技能',icon:'🎓',color:'#a56be2'}] },
  { id: 'shop', title: '消费与商业', items: [{id:'food',name:'餐饮美食',icon:'🏪',color:'#a86be5'},{id:'fun',name:'休闲娱乐',icon:'🎟️',color:'#f4a12d'},{id:'deal',name:'商家优惠',icon:'💎',color:'#329ce0'},{id:'market',name:'本地购物',icon:'🛍️',color:'#38ae77'},{id:'experience',name:'体验活动',icon:'⭐',color:'#9b6ce4'},{id:'swap',name:'闲置交换',icon:'♻️',color:'#32a9a4'}] },
  { id: 'space', title: '公共空间与资源', items: [{id:'court',name:'运动场地',icon:'🌲',color:'#27a85d'},{id:'park',name:'公园绿地',icon:'🌳',color:'#42a77a'},{id:'facility',name:'公共设施',icon:'🏢',color:'#e99b38'},{id:'venue',name:'活动空间',icon:'⛺',color:'#a36de2'}] },
  { id: 'status', title: '地图内容状态', items: [{id:'now',name:'正在发生',icon:'⚡',color:'#28a5e8'},{id:'join',name:'等待参与',icon:'◷',color:'#f0a331'},{id:'bookable',name:'可预约',icon:'✓',color:'#48ad72'},{id:'open',name:'长期开放',icon:'∞',color:'#a36be4'}] }
]
const pins: Pin[] = [
  {id:1,title:'周末徒步',kind:'活动邀约',desc:'3 人同行 · 欢迎加入',icon:'🏃',color:'#25ae68',lng:120.0912,lat:30.8971,status:'等待参与'},
  {id:2,title:'换灯泡',kind:'家庭维修',desc:'附近服务者 · 可预约',icon:'🔧',color:'#f19a24',lng:120.0808,lat:30.8918,status:'可预约'},
  {id:3,title:'羽毛球活动',kind:'运动健身',desc:'今晚 19:00 · 报名中',icon:'🏸',color:'#e94f86',lng:120.0962,lat:30.8898,status:'正在发生'},
  {id:4,title:'咖啡店',kind:'商家优惠',desc:'附近商家 · 优惠体验',icon:'☕',color:'#9560df',lng:120.0758,lat:30.8848,status:'长期开放'},
  {id:5,title:'家政服务',kind:'家政清洁',desc:'可预约上门服务',icon:'🏠',color:'#329ce0',lng:120.1015,lat:30.8828,status:'可预约'}
]
const selectedLayers = ref<string[]>(layers.flatMap(g => g.items.map(i => i.id)))
const expanded = ref<string[]>(layers.map(g => g.id))
const panel = ref(false), selected = ref<Pin|null>(null), keyword = ref(''), activeTab = ref('附近')
const mapStatus = ref('正在准备地图…')
const hasKey = Boolean(import.meta.env.VITE_AMAP_KEY)
let map: any = null
let markerInstances: any[] = []
let AMapRef: any = null
const filteredPins = computed(() => pins.filter(p => {
  const item = layers.flatMap(g=>g.items).find(i=>i.name===p.kind || i.id===p.status)
  const enabled = item ? selectedLayers.value.includes(item.id) : true
  return enabled && (!keyword.value || p.title.includes(keyword.value) || p.kind.includes(keyword.value))
}))
const feed = computed(() => filteredPins.value.filter(p => activeTab.value==='附近' || (activeTab.value==='活动' ? p.kind.includes('活动') || p.kind.includes('运动') : activeTab.value==='服务' ? p.kind.includes('维修') || p.kind.includes('家政') : p.kind.includes('商家'))))
function toggleLayer(id:string) { selectedLayers.value = selectedLayers.value.includes(id) ? selectedLayers.value.filter(x=>x!==id) : [...selectedLayers.value,id]; renderMarkers() }
function toggleGroup(id:string) { expanded.value = expanded.value.includes(id) ? expanded.value.filter(x=>x!==id) : [...expanded.value,id] }
function resetLayers() { selectedLayers.value = layers.flatMap(g=>g.items.map(i=>i.id)); renderMarkers() }
function renderMarkers() {
  if (!map || !AMapRef) return
  markerInstances.forEach(m=>map.remove(m)); markerInstances=[]
  filteredPins.value.forEach(p => {
    const content = document.createElement('button')
    content.className = 'map-marker'
    content.style.setProperty('--pin-color', p.color)
    content.innerHTML = '<span>'+p.icon+'</span><b>'+p.title+'</b>'
    content.addEventListener('click', () => { selected.value=p })
    const marker = new AMapRef.Marker({position:[p.lng,p.lat],content,offset:new AMapRef.Pixel(-48,-24),anchor:'bottom-center'})
    map.add(marker); markerInstances.push(marker)
  })
}
async function initMap() {
  if (!hasKey) { mapStatus.value='请配置高德地图 Key 后显示真实地图'; return }
  try {
    const securityCode = import.meta.env.VITE_AMAP_SECURITY_CODE
    if (securityCode) (window as any)._AMapSecurityConfig = { securityJsCode: securityCode }
    AMapRef = await AMapLoader.load({key:import.meta.env.VITE_AMAP_KEY,version:'2.0',plugins:['AMap.Scale','AMap.ToolBar']})
    map = new AMapRef.Map('real-map',{zoom:14,center:[120.0868,30.8944],viewMode:'3D',pitch:42,mapStyle:'amap://styles/normal',resizeEnable:true})
    map.addControl(new AMapRef.Scale())
    mapStatus.value='真实地图已加载 · 湖州吴兴区'
    renderMarkers()
  } catch (error) {
    console.error('AMap initialization failed',error)
    mapStatus.value='地图加载失败，请检查 Key、白名单和网络'
  }
}
function locate() {
  if (!navigator.geolocation) { mapStatus.value='当前浏览器不支持定位'; return }
  navigator.geolocation.getCurrentPosition(pos => {
    if (map && AMapRef) { const point=[pos.coords.longitude,pos.coords.latitude]; map.setZoomAndCenter(16,point); new AMapRef.Marker({position:point,map,title:'我的位置',content:'<div class="my-location"></div>',offset:new AMapRef.Pixel(-10,-10)}) }
    else mapStatus.value='已获取定位；配置地图 Key 后可在地图上显示'
  },()=>{mapStatus.value='定位未成功，请检查浏览器定位权限'},{enableHighAccuracy:true,timeout:10000})
}
onMounted(initMap)
onBeforeUnmount(()=>{ if(map){map.destroy();map=null} })
</script>

<template>
<main class="app-shell">
  <div id="real-map" class="real-map"></div>
  <div v-if="!hasKey || mapStatus.includes('失败')" class="map-state"><span>🗺️</span><b>{{mapStatus}}</b><small>{{hasKey ? '请检查高德控制台配置' : '真实地图接入已就绪，等待开发者 Key'}}</small></div>
  <header class="top-ui">
    <div class="topline"><div class="brand">闲集</div><div class="location">📍 让附近的人彼此发现</div><button class="city">📍 湖州 · 吴兴区⌄</button></div>
    <label class="searchbar"><span>⌕</span><input v-model="keyword" placeholder="搜索附近的活动、服务或需求…" /></label>
    <div class="quick-filters"><button class="filter active" @click="resetLayers">全部⌄</button><button class="filter" @click="activeTab='活动'">🏃 活动</button><button class="filter" @click="activeTab='服务'">🛠 服务</button><button class="filter" @click="activeTab='商家'">🏪 商家</button><button class="filter" @click="panel=true">📍 场地</button><button class="layer-round" @click="panel=!panel">▱</button></div>
  </header>
  <button class="locate-btn" @click="locate">◎</button>
  <aside v-if="panel" class="layer-panel">
    <div class="panel-head"><b>▱ 地图图层</b><button @click="panel=false">×</button></div>
    <div class="all-row"><b>📍 显示全部</b><button class="switch" :class="{enabled:selectedLayers.length>0}" @click="selectedLayers.length ? selectedLayers=[] : resetLayers()"></button></div>
    <section v-for="group in layers" :key="group.id" class="layer-group">
      <button class="group-title" @click="toggleGroup(group.id)"><b>{{group.title}}</b><small>{{expanded.includes(group.id)?'收起⌃':'展开⌄'}}</small></button>
      <div v-if="expanded.includes(group.id)" class="layer-items">
        <button v-for="item in group.items" :key="item.id" class="layer-item" @click="toggleLayer(item.id)"><span class="check" :class="{checked:selectedLayers.includes(item.id)}">{{selectedLayers.includes(item.id)?'✓':''}}</span><i :style="{color:item.color}">{{item.icon}}</i><span>{{item.name}}</span></button>
      </div>
    </section>
    <button class="reset-btn" @click="resetLayers">恢复默认</button>
  </aside>
  <div v-if="selected" class="pin-detail"><button class="close-detail" @click="selected=null">×</button><span class="detail-icon">{{selected.icon}}</span><div><small>{{selected.kind}} · {{selected.status}}</small><b>{{selected.title}}</b><p>{{selected.desc}}</p></div></div>
  <section class="nearby-panel">
    <div class="panel-grip"></div>
    <div class="nearby-title"><div><b>▮ 附近正在发生</b><small>探索身边的人和事</small></div><button>更多 ›</button></div>
    <div class="feed-tabs"><button v-for="tab in ['附近','活动','服务','商家']" :key="tab" :class="{chosen:activeTab===tab}" @click="activeTab=tab">{{tab}}</button></div>
    <div class="feed-cards"><button v-for="pin in feed.slice(0,3)" :key="pin.id" class="feed-card" @click="selected=pin;map?.setZoomAndCenter(16,[pin.lng,pin.lat])"><span class="card-art" :style="{'--pin-color':pin.color}">{{pin.icon}}</span><b>{{pin.title}}</b><small>{{pin.desc}}</small></button></div>
  </section>
  <button class="publish-btn" @click="mapStatus='发布功能将在下一阶段接入'">＋</button>
  <footer class="bottom-nav"><button class="current"><b>◆</b><small>首页</small></button><button><b>♧</b><small>消息</small></button><button><b>♙</b><small>我的</small></button></footer>
</main>
</template>
