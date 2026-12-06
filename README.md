# 闲集 · 手机端

**让附近的人彼此发现，让生活服务触手可及。**

闲集是一张以地图为入口、以人为节点，连接本地活动、邀约、生活服务、商家与公共空间的本地供需网络。

## 当前版本

- Vue 3 + TypeScript + Vite 手机端
- Leaflet 地图交互层 + OpenStreetMap 开放地图数据，无需申请地图 Key
- 湖州吴兴区真实地图底图、缩放拖动和浏览器定位
- 闲集活动、服务、商家、公共空间和内容状态图层
- 地图业务标记、详情浮层、附近动态卡片
- GitHub Actions 自动构建与 Pages 部署

## 地图数据与使用说明

当前使用 OpenStreetMap 标准地图瓦片：
`https://tile.openstreetmap.org/{z}/{x}/{y}.png`

地图会显示 © OpenStreetMap contributors 署名。OSM 数据开放免费，但公共瓦片服务器不是无限量的，也不提供 SLA。必须遵守官方瓦片使用政策：正常用户交互加载、遵守缓存、不批量下载、不制作离线包。商业正式运营前应评估合适的商业瓦片服务或自建服务，不应把公共 OSM 瓦片当作无限量生产服务。

- 瓦片政策：https://operations.osmfoundation.org/policies/tiles/
- 版权说明：https://www.openstreetmap.org/copyright

## 当前数据边界

默认地图中心为湖州吴兴区。底图为真实开放地图数据；地图上的活动、服务等内容目前仍是演示点位，坐标仅用于验证标记显示，不代表真实商家或真实活动。浏览器定位需要用户授权。OSM 与国内常见地图服务可能存在数据覆盖和坐标位置差异，正式上线前需要核验地图数据来源、坐标处理及中国地图相关合规要求。

账号、消息、发布、报名、预约和订单后端尚未接入。

## 本地运行

```bash
npm install
npm run dev
npm run build
```
