# 闲集 · 手机端

**让附近的人彼此发现，让生活服务触手可及。**

闲集是一张以地图为入口、以人为节点，连接本地活动、邀约、生活服务、商家与公共空间的本地供需网络。

## 当前版本

- Vue 3 + TypeScript + Vite 手机端
- 高德地图 JS API 2.0 接入层：真实道路、地理底图、3D 视角与手机定位
- 闲集活动、服务、商家、公共空间和内容状态图层
- 地图业务标记、详情浮层、附近动态卡片
- GitHub Actions 自动构建与 Pages 部署

## 高德地图配置

复制 `.env.example` 为本地 `.env.local`，填写高德开放平台申请的 Web 端（JS API）Key 和安全密钥：

```env
VITE_AMAP_KEY=你的Web端Key
VITE_AMAP_SECURITY_CODE=你的安全密钥
```

生产环境请在 GitHub 仓库 Settings → Secrets and variables → Actions 中添加同名 Repository secrets，并在 Pages 构建 workflow 中注入；不要把真实密钥提交到仓库。高德控制台应配置网站应用及允许的域名白名单。前端 Key 会出现在浏览器请求中，必须设置来源限制和配额。

## 当前数据边界

默认地图中心为湖州吴兴区。地图底图由高德提供真实地理数据；地图上的活动、服务等内容目前仍是演示点位，坐标仅用于验证地图标记显示，不代表真实商家或真实活动。后续接入真实发布数据后再开放实际供需信息。

未配置 Key 时页面会明确提示等待配置，不会用示意底图伪装成真实地图。账号、消息、发布、报名、预约和订单后端尚未接入。

## 本地运行

```bash
npm install
npm run dev
npm run build
```
