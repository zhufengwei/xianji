<script setup lang="ts">
import { computed, ref } from 'vue'
type Layer={id:string;name:string;icon:string}
type Pin={id:number;title:string;kind:string;desc:string;left:number;top:number;icon:string}
const layers:Layer[]=[{id:'event',name:'活动邀约',icon:'🎈'},{id:'service',name:'生活服务',icon:'🧰'},{id:'shop',name:'吃喝玩乐',icon:'🍡'},{id:'space',name:'公共空间',icon:'🌳'}]
const chosen=ref(['event','service','shop','space']),panel=ref(false),active=ref<number|null>(null),tab=ref('附近'),keyword=ref('')
const pins:Pin[]=[
{id:1,title:'周末羽毛球搭子',kind:'活动邀约',desc:'今晚 19:00 · 还差 2 人',left:24,top:34,icon:'🏸'},
{id:2,title:'家电小修',kind:'生活服务',desc:'附近师傅 · 可预约上门',left:70,top:27,icon:'🔧'},
{id:3,title:'巷口咖啡',kind:'吃喝玩乐',desc:'步行约 5 分钟 · 今日营业',left:53,top:57,icon:'☕'},
{id:4,title:'邻里闲聊角',kind:'公共空间',desc:'社区小公园 · 免费开放',left:18,top:73,icon:'🌳'},
{id:5,title:'周末旧物交换',kind:'活动邀约',desc:'周六 14:00 · 欢迎带闲置物品',left:82,top:78,icon:'🪴'}]
const visible=computed(()=>pins.filter(p=>chosen.value.includes(layers.find(l=>l.name===p.kind)?.id||'')))
const selected=computed(()=>pins.find(p=>p.id===active.value))
const feed=computed(()=>pins.filter(p=>(tab.value==='附近'||p.kind.includes(tab.value==='活动'?'活动':tab.value==='服务'?'服务':'吃喝'))&&(!keyword.value||p.title.includes(keyword.value))))
function publish(){window.alert('发布功能将在下一阶段接入')}
function locate(){if(!navigator.geolocation){window.alert('浏览器不支持定位');return}navigator.geolocation.getCurrentPosition(p=>window.alert('定位成功：'+p.coords.latitude.toFixed(5)+', '+p.coords.longitude.toFixed(5)+'。接入真实地图后将在地图上显示。'),()=>window.alert('定位失败，请检查浏览器定位权限。'),{enableHighAccuracy:true,timeout:10000})}
</script>
<template>
<main class="app">
<header><div class="brand"><b>闲</b><span><strong>闲集</strong><small>附近正在发生</small></span></div><label class="search">⌕ <input v-model="keyword" placeholder="找活动、服务、附近的人"/></label><button class="avatar">🙂</button></header>
<section class="map">
<div class="where">🟢 湖州 · 附近</div><div class="mapart">
<div class="park park1">🌳　🌲<small>邻里公园</small></div><div class="park park2">🌲 🌳</div><div class="river"></div>
<div class="road r1"></div><div class="road r2"></div><div class="road r3"></div><div class="road r4"></div>
<div class="buildings b1">▥ ▥ ▥</div><div class="buildings b2">▥ ▥<br/>▥ ▥</div><div class="buildings b3">▥ ▥ ▥</div>
<div class="street s1">环城东路</div><div class="street s2">社区街</div>
<button v-for="p in visible" :key="p.id" class="pin" :class="{active:active===p.id}" :style="{left:p.left+'%',top:p.top+'%'}" @click="active=p.id"><i>{{p.icon}}</i><small>{{p.title}}</small></button>
</div>
<button class="layerbtn" @click="panel=!panel">▤ 图层 <b>{{chosen.length}}</b></button><button class="locate" @click="locate">◎</button>
<div v-if="panel" class="layers"><div class="layerhead"><strong>地图图层</strong><button @click="panel=false">✕</button></div><p>选择你想发现的附近内容</p><button v-for="l in layers" :key="l.id" @click="chosen.includes(l.id)?chosen=chosen.filter(x=>x!==l.id):chosen.push(l.id)"><span>{{l.icon}}　{{l.name}}</span><b>{{chosen.includes(l.id)?'✓':'+'}}</b></button><button class="reset" @click="chosen=layers.map(l=>l.id)">恢复默认图层</button></div>
<div v-if="selected" class="detail"><button @click="active=null">✕</button><span>{{selected.icon}}</span><div><small>{{selected.kind}}</small><strong>{{selected.title}}</strong><p>{{selected.desc}}</p></div></div>
<div class="disclaimer">示意地图 · 尚未接入真实地图底图</div>
</section>
<section class="sheet"><div class="handle"></div><div class="sheettitle"><span><strong>附近正在发生</strong><small>发现身边有趣的人和事</small></span><button>更多　›</button></div><nav><button v-for="t in ['附近','活动','服务','商家']" :class="{on:tab===t}" @click="tab=t">{{t}}</button></nav>
<article v-for="p in feed.slice(0,4)" :key="p.id" @click="active=p.id"><span class="feedicon">{{p.icon}}</span><span class="feedtext"><b>{{p.title}}</b><small>{{p.desc}}</small></span><i>›</i></article>
</section><button class="publish" @click="publish">＋ 发布</button><footer><button class="on">⌖<small>地图</small></button><button>♡<small>消息</small></button><button>♙<small>我的</small></button></footer>
</main>
</template>