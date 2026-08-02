# 🗺️ Travel Route Planner / 旅游路线制订助手

> A [WorkBuddy](https://www.codebuddy.cn/) Skill for comprehensive travel route planning.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![WorkBuddy Skill](https://img.shields.io/badge/WorkBuddy-Skill-blueviolet)](https://www.codebuddy.cn/)

## ✨ 功能特性

本 Skill 提供完整的旅游路线规划能力，整合 **九大核心能力**：

| 能力 | 说明 |
|------|------|
| 🗺️ **路线规划** | 遵循"单日不折返、多日线性推进、节奏匹配、预留弹性"四大原则，避免同一天方向相反的折返路线 |
| 🌤️ **天气查询与穿衣推荐** | 查询游玩期间天气，生成穿衣推荐和行李清单 |
| 🚗 **交通方案对比** | 出行方式不确定时，同时生成公共交通（飞机/高铁/大巴）和自驾两套方案 |
| 🏨 **酒店跨平台比价** | 覆盖携程/美团/飞猪/去哪儿/官方渠道，按价格从低到高排序，优先路线便捷 |
| 🎫 **景点门票一键购票** | 显示官方/携程/美团/飞猪购票链接，点击即可购买 |
| 🆓 **免费观景点搜索** | 搜索知名景区周边不买门票即可看到核心景观的免费位置 |
| 📍 **地图APP导航直达** | 生成高德/百度/腾讯地图导航链接，手机点击直接唤起APP导航 |
| 🛒 **物资采购建议** | 按目的地类型推荐药品/器材/特殊装备，标注在哪里用到、在哪里采购 |
| 📄 **精美报告输出** | 生成含景点图片的 HTML 报告，视觉生动，可分享可打印 |

## 📁 项目结构

```
travel-route-planner/
├── SKILL.md                              # 主文件：触发条件 + 九步工作流程
├── references/
│   ├── route-planning-guide.md           # 路线规划方法论
│   ├── transportation-guide.md            # 交通方式选择指南
│   ├── hotel-selection-guide.md          # 酒店选择与推荐指南
│   ├── weather-clothing-guide.md         # 天气查询与穿衣推荐指南
│   ├── map-app-integration-guide.md      # 地图APP导航集成指南
│   ├── platform-search-guide.md         # 平台搜索指南（酒店比价+门票+观景点）
│   └── supplies-purchasing-guide.md      # 出行物资采购指南
└── assets/
    ├── travel-plan-template.html         # HTML 精美报告模板（含景点图片）
    └── travel-plan-template.md           # Markdown 简洁模板
```

## 🚀 安装方式

### 方式一：WorkBuddy 桌面应用安装

1. 确保已安装 [WorkBuddy](https://www.codebuddy.cn/) 桌面应用
2. 将本仓库下载为 ZIP 或 clone 到本地
3. 将 `travel-route-planner` 文件夹复制到：
   - **用户级（全局可用）**：`~/.workbuddy/skills/travel-route-planner/`
   - **项目级（仅当前项目）**：`{workspace}/.workbuddy/skills/travel-route-planner/`
4. 重启 WorkBuddy，新开对话即可使用

### 方式二：Git Clone

```bash
git clone https://github.com/Junzhe-zhe/travel-route-planner.git
cp -r travel-route-planner ~/.workbuddy/skills/
```

## 💬 使用示例

触发本 Skill 的常见说法：

| 试试这么说 | 预期效果 |
|------------|---------|
| "我想去云南旅游，8月出发，从北京走，玩7天" | 生成完整 7 天云南环线计划 |
| "帮我规划成都到九寨沟自驾4天" | 生成自驾路线 + 高原注意事项 |
| "下个月去三亚，做个出游攻略" | 生成海滨游攻略 + 防晒建议 |
| "厦门5天怎么安排？预算人均4000" | 生成预算可控的 5 天计划 |
| "青海湖有哪些免费的观景点？" | 搜索环湖免费观景点 |

Skill 会自动收集出行日期、出发地、目的地、出行方式、预算等信息，然后：

1. 📍 按地理方位规划每日路线（避免折返）
2. 🌤️ 查询天气并推荐穿衣
3. 🚗 对比公共交通和自驾方案
4. 🏨 推荐酒店并跨平台比价
5. 🎫 生成门票购票链接
6. 🆓 搜索免费观景点
7. 🗺️ 生成手机地图导航链接
8. 🛒 推荐出行物资及采购地点
9. 📄 输出精美 HTML 旅行计划报告

## 🔧 技术说明

- 本 Skill 不直接对接第三方 API，所有实时信息通过 WebSearch 获取
- 天气预报超过 15 天仅供参考，建议出发前 3 天再次确认
- 酒店和航班价格波动大，规划中的费用为参考值
- 地图导航链接支持手机端唤起地图 APP，电脑端在浏览器打开网页版

## 📝 License

[MIT](LICENSE) - 可自由使用、修改、分发

## 🤝 贡献

欢迎提 Issue 或 PR 改进本 Skill！

---

Made with ❤️ using [WorkBuddy](https://www.codebuddy.cn/)
