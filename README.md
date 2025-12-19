# Etsy 数据采集浏览器扩展项目

## 项目概述

这是一个用于手动采集 Etsy 商品数据的 Chrome 浏览器扩展项目。

### 核心目标
- **高效**：快速采集数据，简单操作
- **低成本**：优先使用免费方案（Phase 1 完全免费）
- **易用**：可视化操作，无需技术背景
- **安全**：用户手动操作，避免账号风险

---

## 使用场景

### 用户工作流程
1. 在 Etsy 搜索结果页浏览产品
2. 点击感兴趣的产品进入详情页
3. 手动切换评论排序方式（按时间排序）
4. 点击扩展按钮开始采集
5. 扩展自动点击"加载更多" 2-5 页，采集 20-30 条评论
6. 数据保存到本地，可导出 JSON/CSV

### 使用频率
- 每天 10-50 个产品
- 手动选择性采集，非批量自动化

---

## 采集数据范围

### 1. 产品详情页 - 基础信息

**产品基本信息：**
- 产品标题
- 产品 URL
- 主图/头图 URL
- 收藏数（Favorites）
- 评论总数
- 所属子类目/标签

**价格与变体：**
- 不同颜色/款式的价格列表
- 每个变体的具体信息（颜色、尺寸等）

**时间信息：**
- 上架时间（距今几个月）
- 采集时间戳

### 2. 产品详情页 - 评论数据

**采集方式：**
- ✅ **扩展自动点击"加载更多"或翻页按钮** 2-5 页
- ✅ 等待评论加载完成后采集
- ⚠️ 用户需手动切换评论排序方式（按时间排序）
- 目标：采集 20-30 条评论

**每条评论包含：**
- 评论内容
- 评论时间
- 购买的产品信息（颜色、尺寸等变体）
- 评分（星级）
- 用户名
- 是否有图片

**特殊情况处理：**
- 如果当前产品无评论，显示同店其他产品评论 → **跳过不采集**

### 3. 产品详情页 - 店铺信息

**店铺基础数据（同一页面可见）：**
- 店铺名称
- 店铺 URL
- 店铺总评价数
- 店铺销量
- 店铺开业时间（on Etsy since...）

---

## 不需要处理的场景

- ❌ 搜索结果页不需要任何功能（不在结果页添加按钮或标记）
- ❌ 不采集同店其他产品的评论
- ⚠️ 用户需要手动切换评论排序方式（扩展不自动切换）

---

## 技术方案设计

### Phase 1: 纯 DOM 解析（当前实施）

**工作流程：**
```
用户在 Etsy 产品详情页
  ↓
手动切换评论排序（按时间）
  ↓
点击 Chrome 扩展图标
  ↓
Content Script 自动点击"加载更多" 2-5 页
  ↓
等待评论加载完成
  ↓
读取页面上所有已展示的数据
  ↓
结构化处理数据
  ↓
保存到本地 IndexedDB
  ↓
在扩展弹窗中显示采集结果
  ↓
支持导出 JSON/CSV
```

**为什么选择纯 DOM 解析：**
- ✅ 自动点击 2-5 页评论，轻量级自动化
- ✅ 只读取已展示内容，安全可靠
- ✅ 完全免费，零成本
- ✅ 实现简单，快速上线
- ✅ 每天 10-50 个产品的使用量不会有风险

**成本：** $0

### 数据存储与导出

**本地存储：**
- 使用浏览器本地存储（IndexedDB）
- 在扩展内提供简单的数据查看界面

**导出功能：**
- 导出 JSON 格式（完整数据结构）
- 导出 CSV 格式（产品和评论分开两个文件）

---

## 采集数据结构

### 产品数据 JSON 格式
```json
{
  "product_id": "1193808036",
  "product_url": "https://www.etsy.com/listing/1193808036/custom-coffee-mug",
  "title": "Custom Coffee Mug with Photo",
  "main_image": "https://i.etsystatic.com/34923795/r/il/8f3bba/5855230678/il_fullxfull.5855230678_n9el.jpg",
  "favorites_count": 1245,
  "reviews_count": 856,
  "category": "Home & Living > Kitchen & Dining",
  "tags": ["custom mug", "photo gift", "personalized"],
  "listing_date": "2023-06-15",
  "months_since_listing": 18,

  "variants": [
    {
      "option_type": "Size",
      "option_value": "11oz",
      "price": 14.99,
      "currency": "USD"
    },
    {
      "option_type": "Size",
      "option_value": "15oz",
      "price": 18.99,
      "currency": "USD"
    }
  ],

  "shop": {
    "shop_name": "TheGiftBucks",
    "shop_url": "https://www.etsy.com/shop/TheGiftBucks",
    "total_sales": 15234,
    "total_reviews": 4567,
    "shop_opened_date": "2018-03-12"
  },

  "reviews": [
    {
      "reviewer_name": "Sarah M.",
      "review_date": "2025-12-10",
      "review_content": "Love this mug! The print quality is excellent...",
      "rating": 5,
      "purchased_variant": "11oz, White",
      "has_photos": true,
      "is_from_this_product": true
    }
  ],

  "scraped_at": "2025-12-19T15:30:00Z"
}
```

### CSV 导出格式

**产品信息（products.csv）：**
```
product_id,title,price_min,price_max,favorites,reviews,shop_name,shop_sales,listing_date,scraped_at
1193808036,"Custom Coffee Mug",14.99,18.99,1245,856,TheGiftBucks,15234,2023-06-15,2025-12-19 15:30:00
```

**评论信息（reviews.csv）：**
```
product_id,reviewer,date,rating,content,variant,has_photos
1193808036,"Sarah M.",2025-12-10,5,"Love this mug!","11oz White",true
```

---

## 项目结构

```
/Users/changgeng/Desktop/etsy/auto/
├── README.md                 # 本文档（核心需求）
├── docs/                     # 详细文档
│   ├── brightdata-mcp.md    # Bright Data MCP 详细信息
│   ├── architecture.md       # 技术方案对比与选型
│   └── references.md         # GitHub 参考项目
├── manifest.json             # Chrome 扩展配置
├── popup/
│   ├── popup.html           # 弹窗界面
│   ├── popup.js             # 弹窗逻辑
│   └── popup.css            # 样式
├── content/
│   ├── content.js           # 页面注入脚本
│   └── parser.js            # DOM 解析器
├── lib/
│   ├── storage.js           # 本地存储封装
│   ├── exporter.js          # 导出功能
│   └── utils.js             # 工具函数
└── icons/                   # 扩展图标
```

---

## 开发计划

### Phase 1: MVP（最小可用产品）

**目标：** 实现基础的数据采集和导出功能

- [ ] Chrome Extension Manifest V3 基础架构
- [ ] Popup UI（用户界面）
  - 显示当前页面状态（是否为产品详情页）
  - 开始采集按钮
  - 采集进度显示
  - 数据预览
- [ ] Content Script（页面注入）
  - 检测 Etsy 产品详情页
  - 自动点击"加载更多" 2-5 页
  - 等待评论加载完成
  - DOM 解析器（提取所有需求中的数据）
- [ ] 本地存储（IndexedDB）
  - 存储采集的产品数据
  - 简单的历史记录查看
- [ ] 导出功能
  - 导出 JSON
  - 导出 CSV（产品和评论分开两个文件）

**不包含：**
- ❌ 自动切换评论排序方式（用户需手动切换）
- ❌ Bright Data MCP 集成
- ❌ 搜索结果页功能
- ❌ 批量采集

### Phase 2+：可选扩展功能（根据实际需求决定）
- Bright Data MCP 集成（自动加载评论）
- 飞书多维表格集成
- 本地 WebUI 数据管理
- 批量采集功能

---

## 使用建议

- ✅ 每天采集量控制在 50 个以内
- ✅ 不要短时间内连续采集大量产品
- ✅ 正常浏览，手动选择感兴趣的产品采集
- ⚠️ 如需大规模采集（>100个/天），考虑使用 Bright Data MCP 方案（详见 [docs/brightdata-mcp.md](docs/brightdata-mcp.md)）

---

## 参考资料

- **详细技术文档：** 参见 [docs/](docs/) 目录
- **原 n8n 配置：** `/Users/changgeng/Desktop/etsy/etsy.json`
- **Chrome Extension 文档：** https://developer.chrome.com/docs/extensions/mv3/

---

最后更新：2025-12-19
