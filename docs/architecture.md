# 技术方案对比与选型

## 方案概览

本项目有多种技术实现路径，根据不同的需求和资源情况，可以选择不同的方案。

---

## Phase 1：纯 DOM 解析（推荐 - 当前实施）

### 工作流程

```
用户在 Etsy 产品详情页
  ↓
手动点击"加载更多"评论（至 20-30 条）
  ↓
点击 Chrome 扩展图标
  ↓
Content Script 读取页面上已展示的所有数据
  ↓
结构化处理数据
  ↓
保存到本地 IndexedDB
  ↓
在扩展弹窗中显示采集结果
  ↓
支持导出 JSON/CSV
```

### 优势

- ✅ 用户手动加载评论，避免触发反爬
- ✅ 只读取已展示内容，安全可靠
- ✅ 完全免费，零成本
- ✅ 实现简单，快速上线
- ✅ 每天 10-50 个产品的使用量不会有风险

### 劣势

- ⚠️ 依赖用户手动操作，无法全自动化
- ⚠️ DOM 结构变化时需要更新解析器
- ⚠️ 依赖用户记得加载评论和切换排序

### 成本

**$0 / 完全免费**

---

## Phase 2：集成 Bright Data MCP

### 使用场景

- 需要自动加载评论（不依赖用户手动操作）
- 需要大规模采集（>100个/天）
- 需要绕过反爬虫检测

### 工作流程

```
用户在 Etsy 产品详情页
  ↓
点击扩展按钮
  ↓
扩展调用 Bright Data MCP API
  ↓
自动加载完整页面（包括所有评论）
  ↓
返回结构化数据
  ↓
保存到本地或推送到云端
```

### 优势

- ✅ 全自动化，无需用户手动操作
- ✅ 强大的反爬保护（代理池、CAPTCHA 处理）
- ✅ 可以批量采集多个页面
- ✅ 不使用个人 IP，避免账号风险

### 劣势

- ❌ 超出免费额度后有成本（$1.5/千次）
- ❌ 依赖第三方服务
- ❌ 实现复杂度较高

### 成本

- **免费额度：** 5,000 次/月
- **超出后：** $1.5/千次
- **估算：** 如果每天采集 50 个产品，月 1,500 次，**免费额度内**

详见：[brightdata-mcp.md](brightdata-mcp.md)

---

## Phase 3：接入飞书多维表格

### 使用场景

- 需要在线查看和管理数据
- 团队协作分析数据
- 需要数据可视化

### 工作流程

```
扩展采集数据
  ↓
通过飞书 API 推送到多维表格
  ↓
在线查看、筛选、分析
  ↓
团队协作标注和处理
```

### 优势

- ✅ 数据在线化，随时随地访问
- ✅ 多人协作友好
- ✅ 飞书免费版功能充足
- ✅ 可视化报表

### 劣势

- ⚠️ 需要飞书账号和配置
- ⚠️ 数据存储在云端（隐私考虑）
- ⚠️ 依赖网络连接

### 成本

**$0 / 飞书免费版足够使用**

---

## Phase 4：本地数据库 + WebUI

### 使用场景

- 需要强大的本地数据管理
- 完全离线使用
- 隐私要求高

### 工作流程

```
扩展采集数据
  ↓
保存到本地数据库（SQLite）
  ↓
启动本地 Web 服务器
  ↓
浏览器访问本地 WebUI
  ↓
查看、搜索、分析数据
```

### 优势

- ✅ 完全离线，数据不上云
- ✅ 强大的查询和分析能力
- ✅ 完全自主控制

### 劣势

- ❌ 开发成本高
- ❌ 需要本地运行服务
- ❌ 不适合跨设备使用

### 成本

**$0 / 开发时间投入**

---

## 方案对比表

| 方案 | 自动化程度 | 反爬能力 | 成本 | 实现复杂度 | 适用场景 |
|------|-----------|---------|------|-----------|---------|
| **Phase 1: 纯 DOM 解析** | 半自动 | 低风险 | $0 | 简单 | ✅ 日常使用（10-50个/天） |
| **Phase 2: Bright Data MCP** | 全自动 | 强 | $0-30/月 | 中等 | 大规模采集（>100个/天） |
| **Phase 3: 飞书表格** | - | - | $0 | 简单 | 团队协作、在线管理 |
| **Phase 4: 本地 WebUI** | - | - | $0 | 复杂 | 隐私优先、离线使用 |

---

## 推荐实施路线

### 第一步（当前）：Phase 1
- 快速上线
- 验证需求
- 零成本试错

### 第二步（可选）：根据实际使用情况决定
- 如果每天需要采集 >100 个产品 → 考虑 Phase 2（Bright Data MCP）
- 如果需要团队协作 → 考虑 Phase 3（飞书表格）
- 如果需要强大本地管理 → 考虑 Phase 4（本地 WebUI）

---

## Chrome Extension 开发参考

### 核心技术栈

- **Manifest V3：** Chrome 扩展最新版本规范
- **Content Scripts：** 页面注入脚本，用于 DOM 解析
- **Service Worker：** 后台脚本，处理逻辑和 API 调用
- **IndexedDB：** 本地数据库存储
- **Popup UI：** 扩展弹窗界面

### 关键 API

```javascript
// 检测 Etsy 产品页
const isEtsyProductPage = () => {
  return window.location.href.match(/etsy\.com\/listing\/\d+/);
};

// DOM 解析示例（需要根据实际页面结构调整）
const parseProduct = () => {
  const title = document.querySelector('h1[data-listing-title]')?.textContent;
  const price = document.querySelector('[data-price]')?.textContent;
  // ... 更多字段
};

// 保存到 IndexedDB
const saveToLocalDB = async (productData) => {
  const db = await openDB('etsyData', 1);
  await db.put('products', productData);
};

// 导出为 JSON
const exportJSON = (data) => {
  const blob = new Blob([JSON.stringify(data, null, 2)],
    { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  // 触发下载
};
```

---

## 参考资源

- [Chrome Extensions Manifest V3](https://developer.chrome.com/docs/extensions/mv3/)
- [Content Scripts](https://developer.chrome.com/docs/extensions/mv3/content_scripts/)
- [Service Workers](https://developer.chrome.com/docs/extensions/mv3/service_workers/)

---

最后更新：2025-12-19
