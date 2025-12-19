# Bright Data MCP 详细信息

## 基本信息

- **服务商：** Bright Data（全球 #1 网络数据平台）
- **协议：** Model Context Protocol (MCP)
- **已安装 Token：** `e4b503ea92e4e5efcb917ce4d5a303718c9d946f4c3a7f7ae0756ada1e5f3ca1`
- **MCP URL：** https://mcp.brightdata.com/mcp?token=YOUR_TOKEN

---

## 免费套餐详情

| 项目 | 详情 |
|------|------|
| **免费额度** | 5,000 次请求/月 |
| **有效期** | 前 3 个月完全免费 |
| **模式** | Rapid Mode |
| **包含工具** | `search_engine`, `scrape_as_markdown`, `scrape_batch` |
| **限制** | 不包含 Pro Mode（高级浏览器自动化） |
| **团队账号** | 额度在所有用户间共享 |

---

## 日常使用配额

- 5,000 次/月 ÷ 30 天 = **166 次/天**
- 假设每次抓取 1 页 = 1 次请求
- 每天可抓取 **166 页数据**
- **对个人使用非常充足！**

---

## 付费套餐（超出 5000 次后）

| 套餐 | 月费 | Search/Scrape 成本 | Browser 成本 |
|------|------|-------------------|-------------|
| **按需付费** | $0 | $1.5/千次 | $8/GB |
| **入门版** | $499 | $1.3/千次 | $7/GB |
| **专业版** | $999 | $1.1/千次 | $6/GB |
| **商业版** | $1,999 | $1.0/千次 | $5/GB |

---

## 成本估算示例

### 轻度使用（免费额度内）
- 每月 5,000 次抓取
- 每次采集 10 页 = 10 次请求
- 可进行 **500 次采集操作**
- **成本：$0**

### 中度使用（超出免费额度）
- 每月 25,000 次抓取
  - 前 5,000 次免费
  - 剩余 20,000 次 × $1.5/1000 = $30
- **成本：$30/月**

### 重度使用
- 每月 50,000+ 次抓取
- 建议购买入门版 $499/月
- 50,000 次 = $499 + (45,000 × $1.3/1000) = $557.5
- **成本：~$558/月**

---

## 什么消耗请求次数？

| 操作 | 消耗 |
|------|------|
| Chrome 扩展直接读取当前页 DOM | ✅ 0 次（免费） |
| 调用 `scrape_as_markdown` 抓取 1 页 | ❌ 1 次 |
| 调用 `search_engine` 搜索 | ❌ 1 次 |
| 调用 `scrape_batch` 批量抓 10 个 URL | ❌ 10 次 |

---

## 节省配额的策略

### 1. 优先使用 DOM 解析
- 当前打开的页面直接读取 DOM（0 成本）
- 只在需要绕过反爬时用 MCP

### 2. 批量工具更高效
- 使用 `scrape_batch` 而非多次单独调用
- 一次性传入多个 URL

### 3. 避免重复抓取
- 实现本地缓存机制
- 记录已抓取的 URL

### 4. 用户选择深度
- 默认：轻量级 DOM 解析
- 选项：深度 MCP 抓取

---

## 反爬虫保护机制

Bright Data MCP 内置：
- ✅ Web Unlocker（自动绕过反爬）
- ✅ 全球 195 国代理池轮换
- ✅ 自动处理 CAPTCHA
- ✅ 浏览器指纹伪装
- ✅ 企业级 IP 池

**结果：** 使用 MCP 时，请求来自 Bright Data 的代理网络，不是你的个人 IP，**不会封你的 Etsy 账号**。

---

## 参考资源

- [MCP Server Overview](https://docs.brightdata.com/mcp-server/overview)
- [Bright Data MCP GitHub](https://github.com/brightdata/brightdata-mcp)
- [Free Tier 说明](https://brightdata.com/blog/ai/web-mcp-free-tier)
- [定价页面](https://brightdata.fr/pricing/mcp-server)

---

最后更新：2025-12-19
