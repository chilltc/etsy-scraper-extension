# GitHub 参考项目

收集了一些 GitHub 上与 Etsy 数据采集和 Chrome 扩展相关的开源项目，供参考学习。

---

## Etsy 专用扩展

### somayaji-a/etsy-chrome-extension
- **Stars：** 1
- **语言：** JavaScript
- **说明：** 查看 listing 详情的 Chrome 扩展
- **链接：** https://github.com/somayaji-a/etsy-chrome-extension
- **价值：** 参考如何与 Etsy 页面交互

### vstetter/EtsyChromeExtension
- **Stars：** 0
- **语言：** JavaScript
- **说明：** 加载最新 10 个 listing
- **链接：** https://github.com/vstetter/EtsyChromeExtension
- **价值：** 参考基础扩展架构

### Master8825/etsy-scanner
- **Stars：** 0
- **语言：** HTML
- **说明：** Etsy 扫描器
- **链接：** https://github.com/Master8825/etsy-scanner
- **价值：** 了解扫描逻辑

---

## 通用 Web Scraper 扩展（架构参考）

### martinsbalodis/web-scraper-chrome-extension ⭐⭐⭐
- **Stars：** 1,348
- **语言：** JavaScript
- **说明：** 最成熟的通用抓取扩展，功能完善
- **链接：** https://github.com/martinsbalodis/web-scraper-chrome-extension
- **价值：**
  - **强烈推荐学习！** 最佳架构参考
  - Content Script 设计
  - 数据存储方案
  - 导出功能实现
  - UI/UX 设计

### ispras/web-scraper-chrome-extension
- **Stars：** 271
- **语言：** JavaScript
- **说明：** 俄罗斯科学院 fork 版本，增强了一些功能
- **链接：** https://github.com/ispras/web-scraper-chrome-extension
- **价值：** 参考功能扩展思路

---

## Etsy 爬虫项目（数据结构参考）

### oxylabs/etsy-scraper ⭐⭐
- **Stars：** 120
- **语言：** Java
- **说明：** 功能全面的企业级 Etsy 爬虫
- **链接：** https://github.com/oxylabs/etsy-scraper
- **价值：**
  - 完整的数据结构定义
  - 了解 Etsy 页面结构
  - 参考数据提取逻辑

### anastasiabizyayeva/Etsy_Scraper
- **Stars：** 29
- **语言：** Python
- **说明：** 使用 Selenium 实现的 Etsy 爬虫
- **链接：** https://github.com/anastasiabizyayeva/Etsy_Scraper
- **价值：** 参考自动化浏览器操作

### sandypockets/etsy-scraper
- **Stars：** 2
- **语言：** JavaScript
- **说明：** Puppeteer + CSV 导出
- **链接：** https://github.com/sandypockets/etsy-scraper
- **价值：** 参考 CSV 导出格式

---

## 学习建议

### 优先级 1：必看
1. **martinsbalodis/web-scraper-chrome-extension**
   - 完整的 Chrome 扩展架构
   - 学习如何设计 Content Script
   - 学习数据存储和导出

2. **oxylabs/etsy-scraper**
   - 了解 Etsy 页面结构
   - 参考数据字段定义

### 优先级 2：选看
- 其他 Etsy 扩展项目（了解实现细节）
- Selenium/Puppeteer 项目（了解自动化思路）

---

## 关键代码参考点

### 1. Chrome 扩展 Manifest 配置
参考 `web-scraper-chrome-extension` 的 `manifest.json`：
- Content Scripts 配置
- Permissions 设置
- Background Script 设置

### 2. DOM 解析
参考 Etsy 爬虫项目的选择器：
- 产品标题、价格、图片等基础信息
- 评论列表解析
- 店铺信息提取

### 3. 数据存储
参考 `web-scraper-chrome-extension` 的：
- IndexedDB 封装
- 数据增删改查
- 导出功能

### 4. UI 设计
参考 `web-scraper-chrome-extension` 的：
- Popup UI 设计
- 用户交互流程
- 状态展示

---

## 相关工具和库

### Chrome Extension 开发
- **webextension-polyfill：** 跨浏览器兼容库
- **idb：** IndexedDB 封装库

### DOM 解析
- **cheerio：** 服务端 HTML 解析（如果需要）
- 原生 DOM API（推荐）

### 数据处理
- **papaparse：** CSV 解析和生成
- **json2csv：** JSON 转 CSV

---

## 注意事项

1. **许可证：** 使用前检查项目许可证，遵守开源协议
2. **代码质量：** Stars 数量不代表一切，需要实际查看代码质量
3. **更新时间：** 优先参考近期更新的项目
4. **社区活跃度：** 活跃的项目更容易获得帮助

---

最后更新：2025-12-19
