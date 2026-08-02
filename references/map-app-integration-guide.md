# 地图APP路线集成指南

本文档提供将规划路线转换为手机地图APP可直接打开的导航链接的方法。支持高德地图、百度地图、腾讯地图三大主流地图APP。

## 一、支持的地图APP

| 地图APP | 适用场景 | 优势 |
|---------|----------|------|
| 高德地图 | 全国通用 | 覆盖最广，驾车导航准确 |
| 百度地图 | 全国通用 | 公交方案丰富 |
| 腾讯地图 | 微信生态 | 微信内可直接打开 |

## 二、路线链接生成方法

### 方案A：网页版导航链接（推荐）

网页版链接会自动检测手机是否安装地图APP，已安装则唤起APP，未安装则在网页版地图中打开。兼容性最好。

#### 1. 高德地图 - 单段导航（起点→终点）

**驾车导航：**
```
https://uri.amap.com/navigation?to={经度},{纬度},{终点名称}&mode=car&coordinate=wgs84&callnative=1
```

**公交导航：**
```
https://uri.amap.com/navigation?to={经度},{纬度},{终点名称}&mode=bus&coordinate=wgs84&callnative=1
```

**步行导航：**
```
https://uri.amap.com/navigation?to={经度},{纬度},{终点名称}&mode=walk&coordinate=wgs84&callnative=1
```

**参数说明：**
- `to`：终点，格式为 `经度,纬度,名称`
- `mode`：car（驾车）/ bus（公交）/ walk（步行）/ ride（骑行）
- `coordinate`：坐标系，使用 wgs84（GPS原始坐标）或 gcj02（国测局坐标）
- `callnative=1`：尝试唤起APP

**含起点的导航：**
```
https://uri.amap.com/navigation?from={起点经度},{起点纬度},{起点名称}&to={终点经度},{终点纬度},{终点名称}&mode=car&coordinate=wgs84&callnative=1
```

#### 2. 百度地图 - 导航

**驾车导航：**
```
https://api.map.baidu.com/direction?origin={起点纬度},{起点经度}&destination={终点纬度},{终点经度}&mode=driving&coord_type=wgs84&output=html&src=webapp.travelplanner
```

**公交导航：**
```
https://api.map.baidu.com/direction?origin={起点纬度},{起点经度}&destination={终点纬度},{终点经度}&mode=transit&coord_type=wgs84&output=html&src=webapp.travelplanner
```

**步行导航：**
```
https://api.map.baidu.com/direction?origin={起点纬度},{起点经度}&destination={终点纬度},{终点经度}&mode=walking&coord_type=wgs84&output=html&src=webapp.travelplanner
```

**注意：百度地图坐标顺序是 纬度,经度（lat,lng），与高德相反！**

#### 3. 腾讯地图 - 导航

**驾车导航：**
```
https://apis.map.qq.com/uri/v1/routeplan?type=drive&from={起点名称}&fromcoord={起点纬度},{起点经度}&to={终点名称}&tocoord={终点纬度},{终点经度}&referer=travelplanner
```

**公交导航：**
```
https://apis.map.qq.com/uri/v1/routeplan?type=bus&from={起点名称}&fromcoord={起点纬度},{起点经度}&to={终点名称}&tocoord={终点纬度},{终点经度}&referer=travelplanner
```

**步行导航：**
```
https://apis.map.qq.com/uri/v1/routeplan?type=walk&from={起点名称}&fromcoord={起点纬度},{起点经度}&to={终点名称}&tocoord={终点纬度},{终点经度}&referer=travelplanner
```

### 方案B：APP Scheme（直接唤起APP）

仅适用于手机端，未安装APP则无法打开。

#### 高德地图 App Scheme：
```
amapuri://route/plan/?slat={起点纬度}&slon={起点经度}&sname={起点名称}&dlat={终点纬度}&dlon={终点经度}&dname={终点名称}&dev=0&t=0
```
- t=0 驾车，t=1 公交，t=2 步行，t=3 骑行

#### 百度地图 App Scheme：
```
baidumap://map/direction?origin={起点纬度},{起点经度}&destination={终点纬度},{终点经度}&mode=driving&coord_type=wgs84
```
- mode: driving / transit / walking / riding

### 方案C：地名搜索链接（无需坐标）

当不确定精确坐标时，可用地名搜索方式生成链接，由地图APP自行匹配定位。

#### 高德地图（关键词导航）：
```
https://uri.amap.com/navigation?to={终点名称}&mode=car&callnative=1
```

#### 百度地图（地点搜索）：
```
https://api.map.baidu.com/place/v1/search?query={景点名称}&region={城市}&output=html
```

## 三、多途经点路线

当一天内有多个景点时，可生成多途经点路线。

### 高德地图多途经点：
```
https://uri.amap.com/navigation?from={起点}&to={终点}&via={途经点1}|{途经点2}|{途经点3}&mode=car&coordinate=wgs84&callnative=1
```
- via 参数格式：`经度,纬度`，多个途经点用 `|` 分隔

### 百度地图多途经点：
```
https://api.map.baidu.com/direction?origin={起点}&destination={终点}&waypoints={途经点1}|{途经点2}&mode=driving&coord_type=wgs84&output=html
```

## 四、坐标获取方法

生成导航链接需要景点的经纬度坐标，获取方式：

### 方法1：WebSearch 搜索
搜索关键词：`"{景点名称} 经度 纬度"` 或 `"{景点名称} 坐标"`

### 方法2：高德地图地理编码API
```
https://restapi.amap.com/v3/geocode/geo?address={景点地址}&key={API_KEY}
```

### 方法3：百度地图地理编码API
```
https://api.map.baidu.com/geocoding/v3/?address={景点地址}&output=json&ak={API_KEY}
```

**注意：本 Skill 不直接调用地图API，需通过 WebSearch 搜索景点坐标，或在生成链接时使用方案C（地名搜索）。**

## 五、坐标系说明

不同地图使用不同坐标系，转换关系：
- WGS84：GPS原始坐标（国际标准）
- GCJ02：国测局坐标（高德、腾讯使用）
- BD09：百度坐标（百度地图使用）

**简化建议**：生成链接时统一使用 WGS84 坐标系并声明 `coordinate=wgs84`，由地图APP自行转换。如使用地名搜索则无需关心坐标系。

## 六、HTML输出中的链接格式

在HTML旅行计划报告中，导航链接应以按钮形式呈现：

```html
<div class="map-nav-buttons">
  <a href="{高德导航链接}" target="_blank" class="btn-amap">高德导航</a>
  <a href="{百度导航链接}" target="_blank" class="btn-baidu">百度导航</a>
  <a href="{腾讯导航链接}" target="_blank" class="btn-qq">腾讯导航</a>
</div>
```

每日行程的相邻景点之间，生成导航按钮组。完整每日路线生成一个含多途经点的导航链接。

## 七、使用建议

1. **驾车出行**：优先推荐高德地图（驾车导航体验最佳）
2. **公交/地铁出行**：优先推荐百度地图（公交方案最全）
3. **微信分享**：优先推荐腾讯地图（微信内可直接打开）
4. **多景点日**：生成多途经点路线，一次导航串联所有景点
5. **景区内部**：不生成导航链接，步行即可

## 八、链接生成流程

1. 确定每日路线的起点和各景点顺序
2. 获取各景点经纬度（WebSearch搜索或用地名搜索方式）
3. 为相邻景点间生成单段导航链接
4. 为整天路线生成多途经点导航链接
5. 同时生成高德、百度、腾讯三个版本
6. 在HTML报告中以按钮组形式呈现
