---
name: multi-search-engine
description: Use when searching for hot topics, news, or content across multiple Chinese search engines simultaneously. Triggered by requests like "multi-search", "search multiple engines", "全网搜索", "多搜索引擎搜索", "深度搜索".
---

# Multi-Search Engine Automation

## Overview

使用浏览器自动化（Agent Browser + CDP协议）深度搜索多个中文搜索引擎，获取全面的热门内容、趋势和话题洞察。

**核心优势：**
- 利用已打开的Chrome浏览器（CDP调试端口9222）
- 无需重新登录，可访问所有已登录状态的搜索结果
- 支持高级搜索语法（site:, filetype:, 公众号搜索等）

---

## CDP连接已打开的浏览器

### 启动已打开浏览器的CDP调试模式

**重要：用户必须先手动启用Chrome远程调试**

1. **关闭所有Chrome窗口**
2. **通过命令行启动Chrome并开启调试端口：**

```bash
# Windows
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

# 或Windows任务栏快捷方式目标添加参数：
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

3. **确认浏览器已打开**（会看到Chrome窗口）

### Agent Browser CDP连接命令

```bash
# 使用npx执行（推荐，自动安装）
npx agent-browser --cdp 9222 open <URL>

# 常用命令链
npx agent-browser --cdp 9222 open <URL> && npx agent-browser --cdp 9222 wait 2000 && npx agent-browser --cdp 9222 snapshot -i
```

### CDP连接故障排除

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| `command not found` | agent-browser未安装 | `npm i -g agent-browser` |
| `Exit code 127` | Windows路径问题 | 使用 `npx agent-browser` 而非直接 `agent-browser` |
| 页面卡住 | 页面还在加载 | 增加 `wait` 时间 |
| 元素找不到 | 页面结构变化 | 使用 `find text` 语义搜索 |

---

## 搜索引擎完整列表

### 1. 夸克搜索 (Quark) ⭐推荐

| 功能 | URL | 说明 |
|------|-----|------|
| **AI聚合搜索** | `https://www.quark.cn/s/<searchId>?q=<关键词>` | AI整合多源内容 |
| **今日热点** | `https://www.quark.cn/s/Ce8E3vfmJ23DQJRmus?q=今日热点` | 实时热点榜 |

```bash
# 夸克AI搜索（推荐，一站式聚合）
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/GCrJMk221wNoQu8grw?q=<关键词>&by=submit&from=kkframenew"
```

---

### 2. 百度搜索 (Baidu) 🔴中文索引最全

| 功能 | URL | 说明 |
|------|-----|------|
| **基础搜索** | `https://www.baidu.com/s?wd=<关键词>` | 网页搜索 |
| **站内搜索** | `https://www.baidu.com/s?wd=site:<域名>+<关键词>` | 限定站点 |
| **文件类型** | `https://www.baidu.com/s?wd=<关键词>+filetype:<格式>` | PDF/DOC/PPT |
| **百度学术** | `https://xueshu.baidu.com/s?wd=<关键词>` | 学术资源 |
| **百度新闻** | `https://news.baidu.com/` | 新闻聚合 |

```bash
# 基础搜索
npx agent-browser --cdp 9222 open "https://www.baidu.com/s?wd=情感早安文案 2026"

# 站内搜索（例：只搜知乎）
npx agent-browser --cdp 9222 open "https://www.baidu.com/s?wd=site:zhihu.com+早安文案"

# 文件类型搜索（例：只搜PDF）
npx agent-browser --cdp 9222 open "https://www.baidu.com/s?wd=早安文案+filetype:pdf"

# 学术搜索
npx agent-browser --cdp 9222 open "https://xueshu.baidu.com/s?wd=深度学习+图像识别"
```

**百度高级搜索语法：**
| 语法 | 示例 | 说明 |
|------|------|------|
| `site:` | `site:github.com python` | 限定网站 |
| `filetype:` | `filetype:pdf 机器学习` | 限定文件类型 |
| `""` | `"精准匹配短语"` | 精确匹配 |
| `-` | `苹果 -手机` | 排除词 |

---

### 3. 必应搜索 (Bing) 🌐中英双语

| 功能 | URL | 说明 |
|------|-----|------|
| **中文结果** | `https://cn.bing.com/search?q=<关键词>&ensearch=0` | 默认中文 |
| **英文结果** | `https://cn.bing.com/search?q=<关键词>&ensearch=1` | 国际内容 |
| **学术搜索** | `https://cn.bing.com/academic/search?q=<关键词>` | 学术资源 |

```bash
# 中文搜索（ensearch=0）
npx agent-browser --cdp 9222 open "https://cn.bing.com/search?q=人工智能技术&ensearch=0"

# 英文搜索（ensearch=1）
npx agent-browser --cdp 9222 open "https://cn.bing.com/search?q=artificial+intelligence&ensearch=1"

# 学术搜索
npx agent-browser --cdp 9222 open "https://cn.bing.com/academic/search?q=机器学习算法"
```

---

### 4. 搜狗搜索 (Sogou) 💬微信/知乎强项

| 功能 | URL | 说明 |
|------|-----|------|
| **网页搜索** | `https://www.sogou.com/web?query=<关键词>&ie=utf8` | 通用搜索 |
| **微信公众号** | `https://wx.sogou.com/weixin?type=2&query=<关键词>` | 公众号文章 |
| **知乎内容** | `site:zhihu.com` 配合搜索 | 知乎优化 |

```bash
# 网页搜索
npx agent-browser --cdp 9222 open "https://www.sogou.com/web?query=Python教程&ie=utf8"

# 微信公众号搜索（唯一渠道！）
npx agent-browser --cdp 9222 open "https://wx.sogou.com/weixin?type=2&query=Python编程"

# 搜索特定公众号
npx agent-browser --cdp 9222 open "https://wx.sogou.com/weixin?type=2&query=公众号:机器之心"

# 知乎内容搜索
npx agent-browser --cdp 9222 open "https://www.sogou.com/web?query=site:zhihu.com+机器学习"
```

---

### 5. 360搜索 (360) 🔒安全搜索

| 功能 | URL | 说明 |
|------|-----|------|
| **基础搜索** | `https://www.so.com/s?q=<关键词>` | 默认安全过滤 |
| **站内搜索** | `https://www.so.com/s?q=site:<域名>+<关键词>` | 限定站点 |

```bash
npx agent-browser --cdp 9222 open "https://www.so.com/s?q=网络安全"
```

---

### 6. 神马搜索 (Shenma) 📱移动端优化

| 功能 | URL | 说明 |
|------|-----|------|
| **移动搜索** | `https://m.sm.cn/s?q=<关键词>` | 移动端优化 |
| **UC内容** | 整合阿里系内容 | UC浏览器默认 |

```bash
npx agent-browser --cdp 9222 open "https://m.sm.cn/s?q=python入门教程"
```

---

### 7. 头条搜索 (Toutiao) 📰热点资讯

| 功能 | URL | 说明 |
|------|-----|------|
| **热点搜索** | `https://www.toutiao.com/search/?keyword=<关键词>` | 资讯聚合 |

```bash
npx agent-browser --cdp 9222 open "https://www.toutiao.com/search/?keyword=人工智能"
```

---

## 按搜索目标选择引擎

| 搜索目标 | 首选引擎 | 原因 |
|----------|----------|------|
| **综合中文内容** | 百度 | 中文索引最全 |
| **微信公众号** | 搜狗微信 | 唯一支持公众号搜索 |
| **知乎内容** | 搜狗 | 知乎优化好 |
| **移动端内容** | 神马 | 移动端优化 |
| **学术资源** | 必应学术 / 百度学术 | 学术索引 |
| **中英文双语** | 必应（ensearch切换） | 一键切换 |
| **新闻资讯** | 百度新闻 / 头条 | 新闻聚合 |
| **AI聚合内容** | 夸克 | 多源整合 |

---

## 搜索结果提取工作流

### Step 1: 连接浏览器并打开搜索

```bash
# 打开夸克AI搜索（推荐，AI聚合能力强）
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/GCrJMk221wNoQu8grw?q=<关键词>&by=submit&from=kkframenew"
npx agent-browser --cdp 9222 wait 3000
```

### Step 2: 获取页面元素

```bash
# 获取交互元素列表
npx agent-browser --cdp 9222 snapshot -i

# 搜索框填充（如果需要重新搜索）
npx agent-browser --cdp 9222 click @<textbox_ref>
npx agent-browser --cdp 9222 fill @<textbox_ref> "<搜索词>"
npx agent-browser --cdp 9222 click @<search_button>
npx agent-browser --cdp 9222 wait 3000
```

### Step 3: 提取搜索结果

从snapshot输出中识别：
- **heading**: 标题（搜索结果文章标题）
- **link**: 链接（来源网站）
- **generic**: 内容片段或摘要
- **button**: 相关话题按钮（可点击探索更多）

### Step 4: 语义搜索（备选）

如果元素引用不稳定，使用语义搜索：

```bash
# 查找并点击包含特定文本的元素
npx agent-browser --cdp 9222 find text "要找的文本" click
```

---

## 多搜索引擎深度搜索流程

### 推荐流程：先聚合再对比

```bash
# Step 1: 夸克AI聚合搜索（一站式获取多源结果）
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/GCrJMk221wNoQu8grw?q=<关键词>&by=submit&from=kkframenew"
npx agent-browser --cdp 9222 wait 3000
npx agent-browser --cdp 9222 snapshot -i
# 记录夸克结果

# Step 2: 百度深度搜索（中文最强）
npx agent-browser --cdp 9222 open "https://www.baidu.com/s?wd=<关键词>+2026"
npx agent-browser --cdp 9222 wait 2000
npx agent-browser --cdp 9222 snapshot -i
# 记录百度结果

# Step 3: 搜狗微信搜索（如需公众号内容）
npx agent-browser --cdp 9222 open "https://wx.sogou.com/weixin?type=2&query=<关键词>"
npx agent-browser --cdp 9222 wait 2000
npx agent-browser --cdp 9222 snapshot -i
# 记录微信结果
```

---

## 输出格式

### 搜索结果汇总模板

```markdown
## 📊 [搜索引擎名称] 搜索结果

**搜索词：** `<关键词>`

### 精选内容
- [标题1] - [来源] ([日期])
- [标题2] - [来源] ([日期])

### 相关话题
- [话题按钮1]
- [话题按钮2]

### 摘要/片段
> "<提取的内容片段>"

---

## 按目标快速搜索

### 搜索今日热点
```bash
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/Ce8E3vfmJ23DQJRmus?q=今日热点"
```

### 搜索微信公众号文章
```bash
npx agent-browser --cdp 9222 open "https://wx.sogou.com/weixin?type=2&query=<关键词>"
```

### 搜索学术资源
```bash
npx agent-browser --cdp 9222 open "https://xueshu.baidu.com/s?wd=<关键词>"
```

### 搜索知乎内容
```bash
npx agent-browser --cdp 9222 open "https://www.sogou.com/web?query=site:zhihu.com+<关键词>&ie=utf8"
```

---

## 快速命令参考

| 任务 | 命令 |
|------|------|
| 打开URL | `npx agent-browser --cdp 9222 open <URL>` |
| 等待加载 | `npx agent-browser --cdp 9222 wait <毫秒>` |
| 获取元素 | `npx agent-browser --cdp 9222 snapshot -i` |
| 填充输入 | `npx agent-browser --cdp 9222 fill @<ref> <文本>` |
| 点击元素 | `npx agent-browser --cdp 9222 click @<ref>` |
| 语义搜索 | `npx agent-browser --cdp 9222 find text "<文本>" click` |
| 获取URL | `npx agent-browser --cdp 9222 get url` |
| 滚动页面 | `npx agent-browser --cdp 9222 scroll <方向> <像素>` |

---

## 常见场景

### 场景1: 全网热点搜索
```bash
# 夸克热点聚合
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/Ce8E3vfmJ23DQJRmus?q=今日热点"
npx agent-browser --cdp 9222 wait 3000
npx agent-browser --cdp 9222 snapshot -i
```

### 场景2: 情感早安文案深度搜索
```bash
# 1. 夸克AI搜索
npx agent-browser --cdp 9222 open "https://www.quark.cn/s/GCrJMk221wNoQu8grw?q=情感早安文案 2026"
npx agent-browser --cdp 9222 wait 3000

# 2. 百度搜索（含百家号）
npx agent-browser --cdp 9222 open "https://www.baidu.com/s?wd=情感早安文案 2026年热门"

# 3. 搜狗微信搜索（公众号独家）
npx agent-browser --cdp 9222 open "https://wx.sogou.com/weixin?type=2&query=早安文案"
```

### 场景3: 在搜索结果页面重新搜索
```bash
# 点击搜索框并输入新关键词
npx agent-browser --cdp 9222 click @e11  # 搜索框ref
npx agent-browser --cdp 9222 wait 500
npx agent-browser --cdp 9222 keyboard type "新搜索词"
npx agent-browser --cdp 9222 press Enter
npx agent-browser --cdp 9222 wait 3000
```

---

## 注意事项

1. **CDP端口**：确保Chrome以 `--remote-debugging-port=9222` 启动
2. **等待时间**：动态内容加载慢，增加wait时间（2000-5000ms）
3. **元素引用**：页面刷新后ref会变化，需要重新snapshot
4. **结果提取**：优先提取heading和link标签内容
5. **隐私安全**：CDP连接为本地通信，安全可靠
6. **引擎选择**：根据搜索目标选择最佳引擎（见上文表格）
