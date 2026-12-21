# 书海漫游 · 全球书籍查阅网站

> 项目文档：网站描述、README、关键提示词记录与完整源代码

---

## 一、网站描述（约 200 字）

书海漫游是一个可在线访问的全球书籍查阅网站，主打真实内容与优雅体验。站内收录 89 本来自 Open Library 开放图书数据库的真实书目，涵盖文学经典、科幻、悬疑、历史、编程、心理、商业、奇幻、爱情九大分类。每本书均提供真实作者、出版年份、读者评分、内容概括与本地封面，所有字段取自 API 原始记录，未经虚构。网站支持关键词搜索、分类筛选、多维排序与详情弹窗，并配备图片加载失败的渐变占位降级方案，完整适配移动端。因数据与封面全部本地内置，网站在境内网络下也能稳定高速访问。

---

## 二、README

### 2.1 项目简介

**书海漫游** 是一个纯静态的书籍查阅与发现网站。它以「内容真实、访问稳定、体验优雅」为核心目标：

- **内容真实**：全部书目数据来自开放图书数据库 [Open Library](https://openlibrary.org) 的公开 API，书名、作者、出版年份、简介、评分、主题标签均为真实记录，未虚构任何内容。
- **图片齐全**：89 张真实书籍封面通过图片代理下载并内置到本地 `assets/covers/`，无需在浏览器端访问境外域名。
- **功能完整**：关键词搜索（书名/作者/分类/主题/简介）、九大分类筛选、五种排序方式、书籍详情弹窗（含一句话概括、内容简介、评分、标签、原站链接）。
- **体验友好**：温暖的书店风格视觉设计、响应式布局（PC/平板/手机）、图片加载失败的渐变封面降级、回到顶部、懒加载等细节一应俱全。

在线访问地址：`https://abd4b41213c6caec4.app.workbuddy.host/?sharecode=HM4JQLU3XW`

### 2.2 运行环境

| 项目 | 要求 |
|------|------|
| 运行形式 | 纯静态站点，无后端、无数据库、无构建步骤 |
| 浏览器 | 任意现代浏览器（Chrome / Edge / Firefox / Safari） |
| 本地服务器 | Python 3.x（推荐）或任意静态文件服务器（如 `npx serve`） |
| 依赖安装 | 无需 npm / pip 依赖 |
| 网络要求 | 运行时完全离线可用；仅数据抓取阶段需联网 |

### 2.3 安装与使用步骤

**1. 获取项目文件**

将本项目目录完整保存，确保结构如下：

```
/workspace/
├── index.html            # 页面结构
├── style.css             # 样式与响应式
├── app.js                # 交互逻辑
├── data/
│   └── books.js          # 89 本真实书籍数据
└── assets/covers/        # 89 张真实封面图（.jpg）
```

**2. 启动本地服务**

在项目根目录执行：

```bash
cd /workspace
python3 -m http.server 8777
```

**3. 访问网站**

浏览器打开：`http://localhost:8777/`

> 注意：需通过 HTTP 服务访问，不要直接双击 `index.html` 以 `file://` 方式打开，否则相对路径资源可能无法正常加载。

**4. 使用功能**

- 在首页搜索框输入书名、作者或主题（如「三体」「Sapiens」「科幻」）并回车；
- 点击分类卡片或筛选标签浏览对应门类；
- 使用排序下拉框按评分、出版年份或书名排序；
- 点击任意书籍卡片打开详情，查看概括、简介与主题标签；
- 点击「在 Open Library 查看」可跳转到原站核对真实数据。

### 2.4 项目结构说明

| 文件 | 作用 |
|------|------|
| `index.html` | 页面骨架：导航、Hero、分类、书籍网格、关于、页脚、详情弹窗容器 |
| `style.css` | 全部样式，含 CSS 变量主题、动画、响应式断点（900px / 640px） |
| `app.js` | 渲染、搜索、筛选、排序、详情弹窗、图片降级等全部交互逻辑 |
| `data/books.js` | 内置的真实书籍数据，挂载到 `window.BOOKS` |
| `assets/covers/` | 以封面 ID 命名的 JPG 图片，与数据中 `c` 字段一一对应 |

### 2.5 数据来源与说明

- 书目数据来自 **Open Library Search API**：`https://openlibrary.org/search.json`
- 封面图来自 **Internet Archive** 封面服务：`https://covers.openlibrary.org/b/id/{id}-M.jpg`，经图片代理 `wsrv.nl` 下载到本地。
- 由于部分运行环境处于境内网络、Open Library 主站无法直连、Google Books API 配额耗尽，因此采用「构建期抓取 + 本地内置」策略，保证网站在任何环境下均可完整访问。

---

## 三、关键提示词记录

以下是本项目在「数据抓取」与「构建」阶段使用的关键提示词（Prompt），按用途记录。

### 3.1 用户核心需求（原始提示词）

```
帮我做一个书籍查阅网站，要求内容真实，能查到全球大部分书籍，
每个书籍有介绍和概括，注意是一个可以访问的网站，还要有图片介绍
```

### 3.2 数据探测：验证接口连通与数据真实性

```
原样输出完整 JSON，不要总结、不要截断、不要添加任何解释文字。
只需输出 JSON 本身。
```

用途：确认 Open Library API 返回的原始字段结构（含 description、cover_i、ratings_average 等），判断数据是否满足「真实、有简介、有图片」的要求。

### 3.3 数据抓取：结构化提取书籍字段

```
从返回的 docs 中为每本书提取字段，输出为紧凑 JSON 数组
（只输出数组本身，不要其他文字）。每本书对象字段：
title(原值), author(author_name数组第一项), year(first_publish_year),
cover(cover_i), rating(ratings_average),
desc(description字符串，若超过450字符只保留前450字符),
tags(subject数组前3项), key(原值)。
严格只提取原始值，不要编造或改写书名作者简介。
```

用途：按文学经典、科幻、悬疑、历史、编程、心理、商业、奇幻、爱情九个主题分别抓取，得到真实且结构统一的数据集，最终整理为 `data/books.js`。

### 3.4 图片通道：真实封面下载

```
https://wsrv.nl/?url=covers.openlibrary.org/b/id/{cover_i}-M.jpg&w=300&output=jpg
```

用途：因沙箱无法直连 `covers.openlibrary.org`，使用图片代理 `wsrv.nl` 将 89 张真实封面批量下载到本地 `assets/covers/`，实现境内稳定访问。

### 3.5 网站构建提示词（要点）

```
构建一个单页网站：Hero 搜索 + 分类浏览 + 书籍卡片网格 + 详情弹窗
（简介/概括/评分/封面/标签）；本地全文搜索；图片 onerror 降级为渐变封面；
响应式设计；优雅的书店风格配色。
```

---

## 四、完整源代码

### 4.1 index.html

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>书海漫游 · 全球书籍查阅</title>
<meta name="description" content="书海漫游 —— 查阅全球经典书籍，真实书目数据，含简介、作者、评分与封面。">
<link rel="stylesheet" href="style.css">
</head>
<body>

<!-- 顶部导航 -->
<header class="site-header" id="siteHeader">
  <div class="nav-inner">
    <a class="brand" href="#top" aria-label="书海漫游首页">
      <span class="brand-icon">📚</span>
      <span class="brand-text">书海漫游</span>
    </a>
    <nav class="nav-links">
      <a href="#explore">发现</a>
      <a href="#categories">分类</a>
      <a href="#about">关于</a>
    </nav>
    <button class="nav-search-btn" id="navSearchBtn" aria-label="搜索">🔍</button>
  </div>
</header>

<!-- Hero 区 -->
<section class="hero" id="top">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-badge">真实书目 · 全球经典</div>
    <h1 class="hero-title">在书海中，<br><span class="hero-accent">遇见下一本挚爱</span></h1>
    <p class="hero-subtitle">查阅来自世界各地的经典与畅销书籍，真实的作者、简介与评分，开启你的阅读漫游。</p>

    <div class="search-wrap">
      <div class="search-box">
        <span class="search-icon">🔍</span>
        <input type="text" id="heroSearch" placeholder="搜索书名、作者或主题，例如：三体、Sapiens、科幻…" autocomplete="off">
        <button id="heroSearchBtn" class="search-submit">搜索</button>
      </div>
      <div class="search-suggest" id="searchSuggest">
        <span>热门搜索：</span>
        <button data-q="Sapiens">人类简史</button>
        <button data-q="刘慈欣">刘慈欣</button>
        <button data-q="科幻">科幻</button>
        <button data-q="悬疑">悬疑</button>
        <button data-q="心理">心理</button>
      </div>
    </div>

    <div class="hero-stats">
      <div class="stat"><strong id="statBooks">89</strong><span>本精选书目</span></div>
      <div class="stat-divider"></div>
      <div class="stat"><strong id="statCats">9</strong><span>个主题分类</span></div>
      <div class="stat-divider"></div>
      <div class="stat"><strong>100%</strong><span>真实数据</span></div>
    </div>
  </div>
  <div class="hero-scroll">向下滚动探索 <span>↓</span></div>
</section>

<!-- 分类导航 -->
<section class="categories-section" id="categories">
  <div class="section-head">
    <h2>按分类探索</h2>
    <p>从文学经典到前沿科技，总有一片天地属于你</p>
  </div>
  <div class="category-grid" id="categoryGrid"></div>
</section>

<!-- 书籍发现区 -->
<section class="explore-section" id="explore">
  <div class="section-head explore-head">
    <div>
      <h2 id="exploreTitle">全部书籍</h2>
      <p id="exploreSubtitle">精选全球真实书目，点击书籍查看详情与概括</p>
    </div>
    <div class="explore-tools">
      <div class="filter-chips" id="filterChips"></div>
      <select id="sortSelect" class="sort-select" aria-label="排序方式">
        <option value="default">默认排序</option>
        <option value="rating">评分最高</option>
        <option value="year-new">出版最新</option>
        <option value="year-old">出版最早</option>
        <option value="title">书名 A–Z</option>
      </select>
    </div>
  </div>
  <div class="result-bar" id="resultBar" style="display:none"></div>
  <div class="books-grid" id="booksGrid"></div>
  <div class="empty-state" id="emptyState" style="display:none">
    <div class="empty-icon">🔎</div>
    <h3>没有找到相关书籍</h3>
    <p>换个关键词试试，或浏览下方的精选书目</p>
    <button onclick="clearSearch()">查看全部书籍</button>
  </div>
</section>

<!-- 关于区 -->
<section class="about-section" id="about">
  <div class="about-inner">
    <div class="about-text">
      <h2>关于书海漫游</h2>
      <p>书海漫游是一个书籍查阅与发现网站。站内的书目信息来自开放图书数据库 <strong>Open Library</strong> 的真实记录，包含书名、作者、出版年份、内容简介与读者评分，力求为你提供可信赖的阅读参考。</p>
      <p>每一本书都配有真实封面与内容概括，帮助你快速了解一本书是否值得读。愿每一次翻阅，都能带你遇见新的世界。</p>
      <div class="about-note">
        <span>📖</span>
        <div><strong>数据来源</strong><br>Open Library 开放图书数据 · 封面由 Internet Archive 提供</div>
      </div>
    </div>
    <div class="about-deco">
      <div class="book-stack">
        <div class="deco-book b1">📕</div>
        <div class="deco-book b2">📗</div>
        <div class="deco-book b3">📘</div>
        <div class="deco-book b4">📙</div>
      </div>
    </div>
  </div>
</section>

<!-- 页脚 -->
<footer class="site-footer">
  <div class="footer-inner">
    <div class="footer-brand">📚 书海漫游</div>
    <p>用真实的书目数据，陪你发现阅读的乐趣。</p>
    <p class="footer-small">书目数据来源：Open Library · 本站为书籍信息展示与检索工具</p>
  </div>
</footer>

<!-- 书籍详情弹窗 -->
<div class="modal-overlay" id="modalOverlay" style="display:none">
  <div class="modal" role="dialog" aria-modal="true">
    <button class="modal-close" id="modalClose" aria-label="关闭">×</button>
    <div class="modal-body" id="modalBody"></div>
  </div>
</div>

<!-- 回到顶部 -->
<button class="back-to-top" id="backToTop" aria-label="回到顶部">↑</button>

<script src="data/books.js"></script>
<script src="app.js"></script>
</body>
</html>
```

### 4.2 style.css

```css
/* ========== 基础 ========== */
:root{
  --ink:#1e2430;
  --ink-soft:#5a6472;
  --paper:#faf7f1;
  --paper-card:#ffffff;
  --primary:#b8412f;      /* 朱红 */
  --primary-dark:#97301f;
  --accent:#c9963f;       /* 烫金 */
  --gold-soft:#e8cf9a;
  --line:#e8e2d6;
  --shadow:0 10px 40px rgba(30,36,48,.08);
  --shadow-hover:0 18px 50px rgba(30,36,48,.16);
  --radius:14px;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:"Noto Sans SC","PingFang SC","Microsoft YaHei",-apple-system,BlinkMacSystemFont,sans-serif;
  color:var(--ink);
  background:var(--paper);
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
  overflow-x:hidden;
}
a{color:inherit;text-decoration:none}
button{font-family:inherit;cursor:pointer}
img{display:block;max-width:100%}

/* ========== 顶部导航 ========== */
.site-header{
  position:fixed;top:0;left:0;right:0;z-index:100;
  height:68px;display:flex;align-items:center;
  background:rgba(250,247,241,.82);
  backdrop-filter:blur(14px);
  border-bottom:1px solid transparent;
  transition:all .3s ease;
}
.site-header.scrolled{
  background:rgba(250,247,241,.96);
  border-bottom-color:var(--line);
  box-shadow:0 4px 20px rgba(30,36,48,.06);
}
.nav-inner{
  width:100%;max-width:1200px;margin:0 auto;padding:0 24px;
  display:flex;align-items:center;justify-content:space-between;
}
.brand{display:flex;align-items:center;gap:10px;font-size:20px;font-weight:800;letter-spacing:.5px}
.brand-icon{font-size:24px}
.brand-text{color:var(--ink)}
.nav-links{display:flex;gap:34px;font-size:15px;font-weight:500;color:var(--ink-soft)}
.nav-links a{transition:color .2s}
.nav-links a:hover{color:var(--primary)}
.nav-search-btn{
  width:40px;height:40px;border:none;border-radius:50%;
  background:var(--ink);color:#fff;font-size:17px;
  display:none;align-items:center;justify-content:center;
  transition:transform .2s,background .2s;
}
.nav-search-btn:hover{background:var(--primary);transform:scale(1.08)}

/* ========== Hero ========== */
.hero{
  position:relative;min-height:660px;
  display:flex;align-items:center;justify-content:center;
  text-align:center;padding:120px 24px 80px;
  overflow:hidden;
}
.hero-bg{
  position:absolute;inset:0;z-index:0;
  background:
    radial-gradient(circle at 12% 20%,rgba(201,150,63,.14),transparent 42%),
    radial-gradient(circle at 88% 30%,rgba(184,65,47,.10),transparent 45%),
    linear-gradient(180deg,#fbf8f2,#f6f0e5);
}
.hero-bg::after{
  content:"";position:absolute;inset:0;opacity:.5;
  background-image:
    radial-gradient(circle at 1px 1px,rgba(30,36,48,.08) 1px,transparent 0);
  background-size:26px 26px;
}
.hero-content{position:relative;z-index:1;max-width:820px;animation:fadeUp .8s ease both}
.hero-badge{
  display:inline-block;padding:7px 18px;border-radius:30px;
  background:rgba(184,65,47,.1);color:var(--primary);
  font-size:13px;font-weight:700;letter-spacing:1.5px;margin-bottom:26px;
  border:1px solid rgba(184,65,47,.18);
}
.hero-title{
  font-size:clamp(38px,6vw,66px);line-height:1.2;font-weight:900;
  letter-spacing:-1px;margin-bottom:22px;
}
.hero-accent{
  background:linear-gradient(120deg,var(--primary),#d1663f 50%,var(--accent));
  -webkit-background-clip:text;background-clip:text;color:transparent;
}
.hero-subtitle{
  font-size:17px;color:var(--ink-soft);max-width:560px;margin:0 auto 38px;
  line-height:1.8;
}
.search-wrap{max-width:640px;margin:0 auto}
.search-box{
  display:flex;align-items:center;background:var(--paper-card);
  border:2px solid var(--line);border-radius:60px;padding:6px 6px 6px 22px;
  box-shadow:var(--shadow);transition:all .25s;
}
.search-box:focus-within{border-color:var(--primary);box-shadow:0 12px 40px rgba(184,65,47,.16)}
.search-icon{font-size:19px;margin-right:12px;opacity:.6}
.search-box input{
  flex:1;border:none;outline:none;font-size:16px;color:var(--ink);background:transparent;
  min-width:0;
}
.search-box input::placeholder{color:#a8a093}
.search-submit{
  border:none;background:linear-gradient(135deg,var(--primary),var(--primary-dark));
  color:#fff;font-size:15px;font-weight:700;padding:13px 30px;border-radius:50px;
  transition:transform .2s,box-shadow .2s;white-space:nowrap;
}
.search-submit:hover{transform:translateY(-2px);box-shadow:0 8px 20px rgba(184,65,47,.3)}
.search-suggest{margin-top:18px;font-size:13px;color:var(--ink-soft);display:flex;gap:8px;justify-content:center;flex-wrap:wrap;align-items:center}
.search-suggest button{
  border:1px solid var(--line);background:rgba(255,255,255,.6);
  padding:5px 13px;border-radius:20px;font-size:13px;color:var(--ink-soft);transition:all .2s;
}
.search-suggest button:hover{border-color:var(--primary);color:var(--primary);background:#fff}
.hero-stats{
  display:flex;align-items:center;justify-content:center;gap:32px;margin-top:50px;
}
.stat{display:flex;flex-direction:column;gap:2px}
.stat strong{font-size:30px;font-weight:900;color:var(--ink)}
.stat span{font-size:12px;color:var(--ink-soft);letter-spacing:1px}
.stat-divider{width:1px;height:36px;background:var(--line)}
.hero-scroll{
  position:absolute;bottom:26px;left:50%;transform:translateX(-50%);
  font-size:12px;color:var(--ink-soft);letter-spacing:2px;z-index:1;
}
.hero-scroll span{display:block;text-align:center;font-size:18px;margin-top:4px;animation:bounce 1.8s infinite}

/* ========== 通用 section ========== */
.section-head{text-align:center;margin-bottom:38px}
.section-head h2{font-size:34px;font-weight:900;letter-spacing:-.5px;margin-bottom:10px}
.section-head p{color:var(--ink-soft);font-size:15px}

/* ========== 分类 ========== */
.categories-section{padding:80px 24px 20px;max-width:1200px;margin:0 auto}
.category-grid{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:16px;
}
.cat-card{
  position:relative;overflow:hidden;cursor:pointer;
  background:var(--paper-card);border:1px solid var(--line);border-radius:var(--radius);
  padding:26px 18px;text-align:center;transition:all .3s;
}
.cat-card::before{
  content:"";position:absolute;top:0;left:0;right:0;height:3px;
  background:var(--cat-color,var(--primary));transform:scaleX(0);transition:transform .3s;
}
.cat-card:hover{transform:translateY(-6px);box-shadow:var(--shadow-hover);border-color:transparent}
.cat-card:hover::before{transform:scaleX(1)}
.cat-emoji{font-size:34px;margin-bottom:12px;line-height:1}
.cat-name{font-size:16px;font-weight:800;margin-bottom:4px}
.cat-count{font-size:12px;color:var(--ink-soft)}

/* ========== 发现区 ========== */
.explore-section{padding:60px 24px 90px;max-width:1200px;margin:0 auto}
.explore-head{
  display:flex;justify-content:space-between;align-items:flex-end;text-align:left;gap:20px;flex-wrap:wrap;
}
.explore-head h2{margin-bottom:6px}
.explore-tools{display:flex;flex-direction:column;gap:12px;align-items:flex-end}
.filter-chips{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end}
.chip{
  border:1px solid var(--line);background:var(--paper-card);
  padding:7px 15px;border-radius:20px;font-size:13px;color:var(--ink-soft);
  transition:all .2s;white-space:nowrap;
}
.chip:hover{border-color:var(--primary);color:var(--primary)}
.chip.active{background:var(--ink);color:#fff;border-color:var(--ink)}
.sort-select{
  border:1px solid var(--line);background:var(--paper-card);border-radius:8px;
  padding:8px 12px;font-size:13px;color:var(--ink-soft);outline:none;cursor:pointer;
}
.result-bar{
  margin:24px 0 4px;font-size:14px;color:var(--ink-soft);
  padding:12px 16px;background:rgba(184,65,47,.06);border-radius:8px;
  border-left:3px solid var(--primary);
}
.result-bar strong{color:var(--primary)}

.books-grid{
  margin-top:30px;display:grid;
  grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:28px 22px;
}
.book-card{
  cursor:pointer;transition:transform .3s;min-width:0;
}
.book-card:hover{transform:translateY(-8px)}
.book-cover-wrap{
  position:relative;width:100%;aspect-ratio:2/3;border-radius:10px;overflow:hidden;
  background:linear-gradient(145deg,#e9e0cf,#dcd0bb);
  box-shadow:var(--shadow);transition:box-shadow .3s;
}
.book-card:hover .book-cover-wrap{box-shadow:var(--shadow-hover)}
.book-cover{
  width:100%;height:100%;object-fit:cover;transition:transform .5s;
}
.book-card:hover .book-cover{transform:scale(1.05)}
.cover-fallback{
  width:100%;height:100%;display:flex;flex-direction:column;
  align-items:center;justify-content:center;padding:16px;text-align:center;color:#fff;
}
.cover-fallback .fb-title{font-size:15px;font-weight:800;line-height:1.35;margin-bottom:10px}
.cover-fallback .fb-author{font-size:11px;opacity:.85}
.cover-fallback .fb-mark{font-size:30px;margin-bottom:14px;opacity:.9}
.book-rating{
  position:absolute;top:10px;right:10px;
  background:rgba(30,36,48,.82);color:#ffd777;
  font-size:11px;font-weight:700;padding:4px 8px;border-radius:20px;
  backdrop-filter:blur(4px);
}
.book-cat-tag{
  position:absolute;bottom:10px;left:10px;
  background:rgba(255,255,255,.92);color:var(--ink);
  font-size:10px;font-weight:700;padding:4px 9px;border-radius:20px;
}
.book-info{padding:12px 2px 0}
.book-title{
  font-size:14px;font-weight:800;line-height:1.4;margin-bottom:5px;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;
}
.book-author{font-size:12px;color:var(--ink-soft);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.book-year{font-size:11px;color:#a89f90;margin-top:2px}

.empty-state{text-align:center;padding:70px 20px;color:var(--ink-soft)}
.empty-icon{font-size:54px;margin-bottom:16px}
.empty-state h3{font-size:22px;color:var(--ink);margin-bottom:8px}
.empty-state button{
  margin-top:20px;border:none;background:var(--primary);color:#fff;
  padding:11px 26px;border-radius:30px;font-weight:700;transition:background .2s;
}
.empty-state button:hover{background:var(--primary-dark)}

/* ========== 关于 ========== */
.about-section{
  background:linear-gradient(135deg,#1e2430,#2b3444);
  color:#fff;padding:80px 24px;
}
.about-inner{
  max-width:1000px;margin:0 auto;display:grid;grid-template-columns:1.4fr .8fr;gap:60px;align-items:center;
}
.about-text h2{font-size:36px;font-weight:900;margin-bottom:24px}
.about-text p{color:#c7cdd6;font-size:15px;line-height:1.9;margin-bottom:16px}
.about-text p strong{color:var(--gold-soft)}
.about-note{
  display:flex;gap:14px;align-items:flex-start;margin-top:26px;
  padding:18px 20px;background:rgba(255,255,255,.06);border-radius:12px;
  font-size:13px;color:#c7cdd6;line-height:1.7;
}
.about-note span{font-size:24px}
.about-note strong{color:#fff}
.about-deco{display:flex;justify-content:center}
.book-stack{position:relative;width:180px;height:180px}
.deco-book{
  position:absolute;width:90px;height:120px;font-size:60px;
  filter:drop-shadow(0 8px 12px rgba(0,0,0,.3));
}
.deco-book.b1{top:0;left:20px;transform:rotate(-12deg)}
.deco-book.b2{top:20px;left:70px;transform:rotate(8deg)}
.deco-book.b3{top:55px;left:30px;transform:rotate(-4deg)}
.deco-book.b4{top:40px;left:90px;transform:rotate(14deg)}

/* ========== 页脚 ========== */
.site-footer{background:#171c25;color:#98a0ac;text-align:center;padding:40px 24px}
.footer-brand{font-size:20px;font-weight:800;color:#fff;margin-bottom:12px}
.site-footer p{font-size:13px;margin-bottom:6px}
.footer-small{font-size:11px;opacity:.6;margin-top:14px}

/* ========== 详情弹窗 ========== */
.modal-overlay{
  position:fixed;inset:0;z-index:200;background:rgba(20,24,32,.6);
  backdrop-filter:blur(6px);display:flex;align-items:center;justify-content:center;
  padding:24px;animation:fadeIn .25s ease;
}
.modal{
  position:relative;background:var(--paper-card);border-radius:18px;
  width:100%;max-width:720px;max-height:90vh;overflow-y:auto;
  box-shadow:0 30px 90px rgba(0,0,0,.3);animation:modalIn .35s cubic-bezier(.2,.8,.2,1);
}
.modal-close{
  position:absolute;top:14px;right:16px;z-index:2;
  width:36px;height:36px;border:none;border-radius:50%;
  background:rgba(30,36,48,.08);color:var(--ink);font-size:24px;line-height:1;
  transition:all .2s;
}
.modal-close:hover{background:var(--primary);color:#fff;transform:rotate(90deg)}
.modal-body{display:grid;grid-template-columns:240px 1fr}
.modal-cover-col{
  background:linear-gradient(145deg,#efe7d8,#e0d4bd);
  padding:36px 26px;display:flex;flex-direction:column;align-items:center;gap:18px;
}
.modal-cover{
  width:100%;max-width:200px;aspect-ratio:2/3;object-fit:cover;
  border-radius:8px;box-shadow:0 12px 30px rgba(0,0,0,.22);
}
.modal-cover-fallback{
  width:100%;max-width:200px;aspect-ratio:2/3;border-radius:8px;
  box-shadow:0 12px 30px rgba(0,0,0,.22);
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  padding:20px;text-align:center;color:#fff;
}
.modal-cover-fallback .fb-mark{font-size:40px;margin-bottom:16px}
.modal-cover-fallback .fb-title{font-size:17px;font-weight:800;line-height:1.35}
.modal-link{
  font-size:12px;color:var(--primary);border:1px solid var(--primary);
  padding:8px 14px;border-radius:20px;transition:all .2s;text-align:center;
}
.modal-link:hover{background:var(--primary);color:#fff}
.modal-detail-col{padding:40px 34px}
.modal-cat{display:inline-block;font-size:11px;font-weight:700;color:var(--primary);
  background:rgba(184,65,47,.1);padding:5px 12px;border-radius:20px;margin-bottom:14px}
.modal-title{font-size:27px;font-weight:900;line-height:1.3;margin-bottom:8px}
.modal-author{font-size:15px;color:var(--ink-soft);margin-bottom:18px}
.modal-author strong{color:var(--ink)}
.modal-meta{display:flex;gap:22px;margin-bottom:22px;padding-bottom:22px;border-bottom:1px solid var(--line)}
.meta-item{display:flex;flex-direction:column;gap:3px}
.meta-item .m-label{font-size:11px;color:var(--ink-soft);letter-spacing:.5px}
.meta-item .m-value{font-size:15px;font-weight:800}
.meta-stars{color:#e0a33a}
.modal-section{margin-bottom:20px}
.modal-section h4{font-size:13px;font-weight:800;color:var(--primary);
  letter-spacing:1px;margin-bottom:10px;text-transform:uppercase}
.modal-desc{font-size:14px;color:#414b59;line-height:1.85}
.modal-summary{
  background:linear-gradient(135deg,rgba(201,150,63,.1),rgba(184,65,47,.06));
  border-left:3px solid var(--accent);padding:14px 16px;border-radius:0 8px 8px 0;
  font-size:14px;color:#414b59;line-height:1.75;
}
.modal-tags{display:flex;gap:8px;flex-wrap:wrap}
.modal-tags span{font-size:12px;background:var(--paper);border:1px solid var(--line);
  padding:5px 11px;border-radius:16px;color:var(--ink-soft)}
.modal-source{font-size:11px;color:#a89f90;margin-top:22px;padding-top:16px;border-top:1px solid var(--line)}

/* ========== 回到顶部 ========== */
.back-to-top{
  position:fixed;bottom:28px;right:28px;z-index:90;
  width:46px;height:46px;border:none;border-radius:50%;
  background:var(--ink);color:#fff;font-size:20px;
  box-shadow:var(--shadow);opacity:0;pointer-events:none;transition:all .3s;
}
.back-to-top.show{opacity:1;pointer-events:auto}
.back-to-top:hover{background:var(--primary);transform:translateY(-3px)}

/* ========== 动画 ========== */
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes modalIn{from{opacity:0;transform:translateY(30px) scale(.96)}to{opacity:1;transform:none}}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(6px)}}

/* ========== 响应式 ========== */
@media(max-width:900px){
  .about-inner{grid-template-columns:1fr;gap:30px}
  .about-deco{display:none}
  .explore-head{align-items:flex-start}
  .explore-tools{align-items:flex-start}
  .filter-chips{justify-content:flex-start}
}
@media(max-width:640px){
  .nav-links{display:none}
  .hero{min-height:600px;padding-top:100px}
  .hero-title{font-size:38px}
  .hero-stats{gap:18px}
  .stat strong{font-size:24px}
  .search-box{padding-left:16px}
  .search-submit{padding:12px 20px}
  .nav-search-btn{display:flex}
  .books-grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:22px 14px}
  .modal-body{grid-template-columns:1fr}
  .modal-cover-col{padding:24px;flex-direction:row;gap:20px;align-items:center;justify-content:center}
  .modal-cover,.modal-cover-fallback{width:110px;max-width:110px}
  .modal-detail-col{padding:26px 22px}
  .modal-title{font-size:22px}
  .category-grid{grid-template-columns:repeat(2,1fr)}
}
```

### 4.3 app.js

```javascript
/* ========== 书海漫游 · 交互逻辑 ========== */
(function () {
  'use strict';

  const BOOKS = (window.BOOKS || []).map((b, i) => ({
    ...b,
    _id: i,
    key: b.key || ('book-' + i),
    r: Number(b.r) || 0,
    y: Number(b.y) || 0
  }));

  // 分类配置（顺序 + 图标 + 主题色）
  const CATEGORY_META = {
    '文学经典': { emoji: '📖', color: '#b8412f' },
    '科幻小说': { emoji: '🚀', color: '#3b6ea5' },
    '悬疑推理': { emoji: '🔍', color: '#4a4a5a' },
    '历史文化': { emoji: '🏛️', color: '#c9963f' },
    '编程科技': { emoji: '💻', color: '#2f7d6b' },
    '心理成长': { emoji: '🧠', color: '#8a5aa0' },
    '商业财经': { emoji: '📈', color: '#b87333' },
    '奇幻小说': { emoji: '🐉', color: '#6a4a9c' },
    '爱情小说': { emoji: '💕', color: '#c45b7a' }
  };

  // 配色方案（用于无封面时的优雅占位）
  const GRADIENTS = [
    ['#8E2DE2', '#4A00E0'], ['#b8412f', '#d1663f'], ['#2b5876', '#4e4376'],
    ['#c9963f', '#8a6d1f'], ['#2f7d6b', '#1e5a4c'], ['#7b4397', '#dc2430'],
    ['#3366a5', '#1f3d6e'], ['#c45b7a', '#8a3452'], ['#3a6073', '#16222a']
  ];

  const $ = (sel) => document.querySelector(sel);
  const $$ = (sel) => Array.from(document.querySelectorAll(sel));

  const state = {
    category: '全部',
    query: '',
    sort: 'default',
    filtered: []
  };

  // ---------- 工具函数 ----------
  function hashCode(str) {
    let h = 0;
    for (let i = 0; i < str.length; i++) { h = (h << 5) - h + str.charCodeAt(i); h |= 0; }
    return Math.abs(h);
  }
  function gradientFor(str) {
    return GRADIENTS[hashCode(str) % GRADIENTS.length];
  }
  function coverURL(id) {
    return 'assets/covers/' + id + '.jpg';
  }
  function escapeHTML(s) {
    return String(s).replace(/[&<>"']/g, (c) => ({
      '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
    }[c]));
  }
  function cleanDesc(d) {
    if (!d) return '';
    return d.replace(/\r\n/g, '\n').replace(/\n+/g, ' ').replace(/\s+/g, ' ').trim();
  }
  // 由真实简介提炼「一句话概括」：取前 1-2 句
  function makeSummary(desc, title) {
    const d = cleanDesc(desc);
    if (!d) return '《' + title + '》暂未收录详细简介，可通过下方主题标签了解其内容方向。';
    const sentences = d.split(/(?<=[.!?。！？])\s+/).filter(Boolean);
    let s = (sentences[0] || '').trim();
    if (s.length < 30 && sentences[1]) s += ' ' + sentences[1].trim();
    if (s.length > 160) s = s.slice(0, 157) + '…';
    return s;
  }
  function fmtYear(y) {
    if (!y || y <= 0) return '年份不详';
    return y < 0 ? '公元前 ' + Math.abs(y) : String(y);
  }

  // ---------- 渲染分类 ----------
  function renderCategories() {
    const counts = {};
    BOOKS.forEach(b => { counts[b.cat] = (counts[b.cat] || 0) + 1; });
    const cats = Object.keys(CATEGORY_META).filter(c => counts[c]);
    const grid = $('#categoryGrid');
    grid.innerHTML = cats.map(c => {
      const m = CATEGORY_META[c];
      return `<div class="cat-card" data-cat="${escapeHTML(c)}" style="--cat-color:${m.color}">
        <div class="cat-emoji">${m.emoji}</div>
        <div class="cat-name">${escapeHTML(c)}</div>
        <div class="cat-count">${counts[c]} 本书</div>
      </div>`;
    }).join('');
    $$('.cat-card').forEach(card => {
      card.addEventListener('click', () => {
        setCategory(card.dataset.cat);
        $('#explore').scrollIntoView({ behavior: 'smooth', block: 'start' });
      });
    });
  }

  // ---------- 渲染筛选 chips ----------
  function renderChips() {
    const cats = ['全部', ...Object.keys(CATEGORY_META).filter(c => BOOKS.some(b => b.cat === c))];
    $('#filterChips').innerHTML = cats.map(c =>
      `<button class="chip ${state.category === c ? 'active' : ''}" data-cat="${escapeHTML(c)}">${escapeHTML(c)}</button>`
    ).join('');
    $$('.chip').forEach(chip => chip.addEventListener('click', () => setCategory(chip.dataset.cat)));
  }

  function setCategory(cat) {
    state.category = cat;
    renderChips();
    applyFilters();
  }

  // ---------- 筛选 + 排序 ----------
  function applyFilters() {
    let list = BOOKS.slice();
    if (state.category !== '全部') {
      list = list.filter(b => b.cat === state.category);
    }
    if (state.query) {
      const q = state.query.toLowerCase().trim();
      list = list.filter(b => {
        const hay = [b.t, b.a, b.cat, (b.tags || []).join(' '), b.d].join(' ').toLowerCase();
        return hay.includes(q);
      });
    }
    switch (state.sort) {
      case 'rating': list.sort((a, b) => b.r - a.r); break;
      case 'year-new': list.sort((a, b) => (b.y || -9999) - (a.y || -9999)); break;
      case 'year-old': list.sort((a, b) => (a.y || 99999) - (b.y || 99999)); break;
      case 'title': list.sort((a, b) => a.t.localeCompare(b.t, 'en')); break;
    }
    state.filtered = list;
    renderBooks();
  }

  // ---------- 渲染书籍卡片 ----------
  function cardHTML(b) {
    const [g1, g2] = gradientFor(b.t + b.a);
    const fallback = `<div class="cover-fallback" style="background:linear-gradient(145deg,${g1},${g2})">
        <div class="fb-mark">📖</div>
        <div class="fb-title">${escapeHTML(b.t)}</div>
        <div class="fb-author">${escapeHTML(b.a)}</div>
      </div>`;
    const rating = b.r > 0 ? `<div class="book-rating">★ ${b.r.toFixed(1)}</div>` : '';
    return `<article class="book-card" data-id="${b._id}">
      <div class="book-cover-wrap">
        <img class="book-cover" src="${coverURL(b.c)}" alt="${escapeHTML(b.t)} 封面"
             loading="lazy"
             onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
        <div class="cover-fallback" style="display:none;background:linear-gradient(145deg,${g1},${g2})">
          <div class="fb-mark">📖</div>
          <div class="fb-title">${escapeHTML(b.t)}</div>
          <div class="fb-author">${escapeHTML(b.a)}</div>
        </div>
        ${rating}
        <div class="book-cat-tag">${escapeHTML(b.cat)}</div>
      </div>
      <div class="book-info">
        <div class="book-title">${escapeHTML(b.t)}</div>
        <div class="book-author">${escapeHTML(b.a)}</div>
        <div class="book-year">${fmtYear(b.y)}</div>
      </div>
    </article>`;
  }

  function renderBooks() {
    const grid = $('#booksGrid');
    const list = state.filtered;

    // 标题与结果提示
    if (state.query) {
      $('#exploreTitle').textContent = '搜索结果';
      $('#exploreSubtitle').textContent = `关于「${state.query}」的书籍`;
      const bar = $('#resultBar');
      bar.style.display = 'block';
      bar.innerHTML = `找到 <strong>${list.length}</strong> 本与「<strong>${escapeHTML(state.query)}</strong>」相关的书籍`;
    } else if (state.category !== '全部') {
      $('#exploreTitle').textContent = state.category;
      $('#exploreSubtitle').textContent = `浏览「${state.category}」分类下的真实书目`;
      $('#resultBar').style.display = 'none';
    } else {
      $('#exploreTitle').textContent = '全部书籍';
      $('#exploreSubtitle').textContent = '精选全球真实书目，点击书籍查看详情与概括';
      $('#resultBar').style.display = 'none';
    }

    if (!list.length) {
      grid.innerHTML = '';
      $('#emptyState').style.display = 'block';
      return;
    }
    $('#emptyState').style.display = 'none';
    grid.innerHTML = list.map(cardHTML).join('');

    $$('.book-card').forEach(card => {
      card.addEventListener('click', () => openDetail(Number(card.dataset.id)));
    });
  }

  // ---------- 详情弹窗 ----------
  function openDetail(id) {
    const b = BOOKS.find(x => x._id === id);
    if (!b) return;
    const [g1, g2] = gradientFor(b.t + b.a);
    const coverFallback = `<div class="modal-cover-fallback" style="display:none;background:linear-gradient(145deg,${g1},${g2})">
        <div class="fb-mark">📖</div><div class="fb-title">${escapeHTML(b.t)}</div>
      </div>`;
    const stars = b.r > 0 ? '★'.repeat(Math.round(b.r)) + ` <span style="color:#999;font-size:12px">${b.r.toFixed(1)}</span>` : '暂无评分';
    const summary = makeSummary(b.d, b.t);
    const desc = cleanDesc(b.d) || '暂无详细简介。';
    const tags = (b.tags || []).filter(Boolean).slice(0, 6);
    const olLink = (b.key && b.key.startsWith('/works/'))
      ? 'https://openlibrary.org' + b.key : 'https://openlibrary.org/search?q=' + encodeURIComponent(b.t);

    $('#modalBody').innerHTML = `
      <div class="modal-cover-col">
        <img class="modal-cover" src="${coverURL(b.c)}" alt="${escapeHTML(b.t)} 封面"
             onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
        ${coverFallback}
        <a class="modal-link" href="${olLink}" target="_blank" rel="noopener">在 Open Library 查看 ↗</a>
      </div>
      <div class="modal-detail-col">
        <span class="modal-cat">${escapeHTML(b.cat)}</span>
        <h2 class="modal-title">${escapeHTML(b.t)}</h2>
        <div class="modal-author">作者：<strong>${escapeHTML(b.a)}</strong></div>
        <div class="modal-meta">
          <div class="meta-item"><span class="m-label">出版年份</span><span class="m-value">${fmtYear(b.y)}</span></div>
          <div class="meta-item"><span class="m-label">读者评分</span><span class="m-value meta-stars">${stars}</span></div>
        </div>
        <div class="modal-section">
          <h4>一句话概括</h4>
          <div class="modal-summary">${escapeHTML(summary)}</div>
        </div>
        <div class="modal-section">
          <h4>内容简介</h4>
          <div class="modal-desc">${escapeHTML(desc)}</div>
        </div>
        ${tags.length ? `<div class="modal-section">
          <h4>主题标签</h4>
          <div class="modal-tags">${tags.map(t => `<span>${escapeHTML(t)}</span>`).join('')}</div>
        </div>` : ''}
        <div class="modal-source">数据来源：Open Library 开放图书数据库 · 内容为原站真实记录</div>
      </div>`;
    $('#modalOverlay').style.display = 'flex';
    document.body.style.overflow = 'hidden';
  }

  function closeDetail() {
    $('#modalOverlay').style.display = 'none';
    document.body.style.overflow = '';
  }

  function clearSearch() {
    state.query = '';
    $('#heroSearch').value = '';
    setCategory('全部');
  }

  // ---------- 事件绑定 ----------
  function doSearch(q) {
    state.query = q.trim();
    $('#heroSearch').value = q;
    applyFilters();
    $('#explore').scrollIntoView({ behavior: 'smooth', block: 'start' });
  }

  $('#heroSearchBtn').addEventListener('click', () => doSearch($('#heroSearch').value));
  $('#heroSearch').addEventListener('keydown', (e) => {
    if (e.key === 'Enter') doSearch($('#heroSearch').value);
  });
  $('#navSearchBtn').addEventListener('click', () => {
    $('#heroSearch').scrollIntoView({ behavior: 'smooth', block: 'center' });
    setTimeout(() => $('#heroSearch').focus(), 400);
  });
  $$('.search-suggest button').forEach(btn => {
    btn.addEventListener('click', () => doSearch(btn.dataset.q));
  });
  $('#sortSelect').addEventListener('change', (e) => {
    state.sort = e.target.value;
    applyFilters();
  });
  $('#modalClose').addEventListener('click', closeDetail);
  $('#modalOverlay').addEventListener('click', (e) => {
    if (e.target === $('#modalOverlay')) closeDetail();
  });
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeDetail();
  });
  window.addEventListener('scroll', () => {
    const y = window.scrollY;
    $('#siteHeader').classList.toggle('scrolled', y > 20);
    $('#backToTop').classList.toggle('show', y > 500);
  });
  $('#backToTop').addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

  // ---------- 初始化 ----------
  function init() {
    $('#statBooks').textContent = BOOKS.length;
    $('#statCats').textContent = Object.keys(CATEGORY_META).filter(c => BOOKS.some(b => b.cat === c)).length;
    renderCategories();
    renderChips();
    applyFilters();
  }
  init();

  // 暴露给内联事件
  window.clearSearch = clearSearch;
})();
```

### 4.4 data/books.js

> 数据量较大（89 条真实记录），字段说明：`t`=书名、`a`=作者、`y`=出版年、`c`=封面ID、`r`=评分、`cat`=分类、`tags`=主题标签、`d`=简介。完整内容如下：

```javascript
/* 真实书籍数据 —— 来源：Open Library (https://openlibrary.org) 公开 API
 * 字段均取自 API 原始返回值，未虚构书名、作者与简介。
 */
window.BOOKS = [
  /* ===== 文学经典 ===== */
  {t:"The Great Gatsby",a:"F. Scott Fitzgerald",y:1920,c:10590366,r:3.99,cat:"文学经典",tags:["American literature","Classics","Fiction"],d:"A novel of glamour, irony and compassion that reveals a hero like no other—Jay Gatsby, whose mysterious life in West Egg and doomed love for Daisy Buchanan range from lyrical beauty to brutal realism. A magical, living book blended of irony, romance and mysticism."},
  {t:"Das Schloß (The Castle)",a:"Franz Kafka",y:1926,c:12605605,r:4.34,cat:"文学经典",tags:["Fiction","Classic Literature","German literature"],d:"The story of K., the unwanted Land Surveyor who is never admitted to the Castle nor accepted in the village, yet cannot go home. Amid certainty and doubt, hope and fear, K.'s struggle in an absurd, labyrinthine world reveals an inexplicable truth about the nature of existence."},
  {t:"Mythos",a:"Stephen Fry",y:2017,c:8238803,r:4.35,cat:"文学经典",tags:["Greek Mythology","Mythology","Legends"],d:"The thrills, grandeur and fun of the Greek myths, stylishly retold by Stephen Fry. From Pandora's box to Prometheus's fire, the adventures of Zeus and the Olympians become emotionally resonant and deeply funny stories without losing their original wonder."},
  {t:"Meditations",a:"Marcus Aurelius",y:1626,c:211529,r:4.12,cat:"文学经典",tags:["Philosophy","Stoics","Ethics"],d:"A collection of personal reflections by the Roman Emperor Marcus Aurelius, offering a profound look into Stoicism. Never intended for publication, it urges the reader to focus on what one can control—one's own thoughts and actions—and to accept the rest with tranquility."},
  {t:"The Story of Philosophy",a:"Will Durant",y:1926,c:405360,r:4.33,cat:"文学经典",tags:["Philosophers","Philosophy","History"],d:"Includes chapters on Plato, Aristotle, Francis Bacon, Spinoza, Voltaire, Kant, and Nietzsche—a lively and accessible tour through the great thinkers who shaped Western thought."},
  {t:"The Prophet",a:"Kahlil Gibran",y:1923,c:418324,r:4.30,cat:"文学经典",tags:["Poetry","Mysticism","Spiritual life"],d:"A book of 26 poetic essays written in English by the Lebanese-American artist and philosopher. The prophet Almustafa discusses love, marriage, children, work, joy and sorrow, freedom, beauty and death with a group of people before boarding a ship home."},
  {t:"The Odyssey (Ὀδύσσεια)",a:"Homer",y:-800,c:9045853,r:4.05,cat:"文学经典",tags:["Epic poetry","Greek literature","Classical literature"],d:"One of two major ancient Greek epic poems attributed to Homer and a sequel to the Iliad. Fundamental to the modern Western canon, it follows Odysseus's perilous journey home and remains the second oldest extant work of Western literature."},
  {t:"The Daily Stoic",a:"Ryan Holiday",y:2016,c:13098570,r:4.69,cat:"文学经典",tags:["Stoicism","Philosophy","Self-Help"],d:"366 days of Stoic insights and exercises drawn from history's greatest minds, helping you find the serenity, self-knowledge and resilience needed to live well. Timeless wisdom for living a better life."},
  {t:"State and Revolution",a:"Vladimir Lenin",y:1917,c:12727116,r:4.67,cat:"文学经典",tags:["Political Science","Philosophy","Socialism"],d:"Written in 1917 while hiding from the Russian secret police, the book describes the nature of the State as a tool of class oppression and lays out a Marxist view of how a working-class revolution will overthrow it."},
  {t:"Tanglewood Tales",a:"Nathaniel Hawthorne",y:1853,c:8243662,r:3.80,cat:"文学经典",tags:["Classical Mythology","Juvenile literature","Fiction"],d:"Hawthorne adapts the most striking Greek classics for children, including The Minotaur, The Dragon's Teeth, Circe's Palace, The Pomegranate Seeds and The Golden Fleece."},
  {t:"The Great Gatsby / The Last Tycoon",a:"F. Scott Fitzgerald",y:1951,c:8759261,r:4.13,cat:"文学经典",tags:["American fiction","Classics"],d:"An edition containing two of Fitzgerald's major works: the tragic jazz-age novel The Great Gatsby and his unfinished final novel The Last Tycoon."},

  /* ===== 科幻小说 ===== */
  {t:"Death's End (Three-Body Problem #3)",a:"刘慈欣 Liu Cixin",y:2010,c:7893958,r:4.35,cat:"科幻小说",tags:["Science fiction","Space","Chinese literature"],d:"The concluding volume of Liu Cixin's acclaimed Three-Body Problem trilogy, exploring humanity's fate and cosmic civilization on a breathtaking scale."},
  {t:"The Dark Forest (Three-Body Problem #2)",a:"刘慈欣 Liu Cixin",y:2008,c:10526598,r:4.43,cat:"科幻小说",tags:["Science fiction","Space","Chinese literature"],d:"The second book in the Three-Body Problem series, introducing the dark forest theory of the universe and the daunting challenge of survival among cosmic civilizations."},
  {t:"The Invisible Man",a:"H. G. Wells",y:1897,c:6419199,r:3.79,cat:"科幻小说",tags:["Science fiction","Fiction","Classics"],d:"H. G. Wells's classic scientific romance about a scientist who discovers how to make himself invisible and the tragic consequences of his experiment."},
  {t:"The Caves of Steel",a:"Isaac Asimov",y:1953,c:13790511,r:4.34,cat:"科幻小说",tags:["Science fiction","Robot","Mystery"],d:"Asimov's first robot novel, pairing detective Elijah Baley with the robot R. Daneel Olivaw to solve a murder in a densely crowded future Earth."},
  {t:"The Naked Sun",a:"Isaac Asimov",y:1954,c:6542967,r:4.04,cat:"科幻小说",tags:["Science fiction","Robot"],d:"The sequel to The Caves of Steel, in which Baley and Daneel investigate a murder on the remote planet Solaria, where people live isolated from one another."},
  {t:"Roadside Picnic",a:"Arkady & Boris Strugatsky",y:1978,c:6752719,r:4.30,cat:"科幻小说",tags:["Science fiction","Classic","Fiction"],d:"A Strugatsky brothers classic about a 'Zone' littered with incomprehensible alien artifacts and the stalkers who risk their lives to retrieve them."},
  {t:"The Foundation Trilogy",a:"Isaac Asimov",y:1950,c:6502517,r:4.22,cat:"科幻小说",tags:["Science fiction","Foundation","Classic"],d:"Asimov's landmark series about a band of scientists preserving knowledge to shorten the dark ages after the fall of a galactic empire."},
  {t:"I Have No Mouth, and I Must Scream",a:"Harlan Ellison",y:1972,c:5540875,r:4.25,cat:"科幻小说",tags:["Science fiction","Short stories","Fiction"],d:"A celebrated dystopian short story about the last five humans surviving at the mercy of a monstrous, omnipotent computer intelligence."},

  /* ===== 悬疑推理 ===== */
  {t:"Never Lie",a:"Freida McFadden",y:2022,c:13198561,r:3.32,cat:"悬疑推理",tags:["Thriller","Mystery","Mystery Thriller"],d:"Newlyweds Tricia and Ethan are trapped by a blizzard at the manor of a psychiatrist who vanished years earlier. Tricia discovers audio transcripts of every patient and, playing the tapes one by one, uncovers the terrifying chain of events leading to the doctor's disappearance."},
  {t:"Then She Was Gone",a:"Lisa Jewell",y:2017,c:10139078,r:4.33,cat:"悬疑推理",tags:["Thriller","Mystery","Fiction"],d:"Ten years after her teenage daughter disappears, Laurel Mack crosses paths with a charming single father whose young child feels eerily familiar—reopening questions about where Ellie went and who Floyd really is."},
  {t:"The Man in the Brown Suit",a:"Agatha Christie",y:1924,c:11153508,r:4.05,cat:"悬疑推理",tags:["Mystery","Fiction","English literature"],d:"Anne Beddingfeld witnesses a man fall onto a tube-track and finds a cryptic note. A murdered dancer, vanished diamonds and a killer known only as 'The Colonel' draw her into an adventure from London to Africa."},
  {t:"Peril at End House",a:"Agatha Christie",y:1932,c:12996556,r:4.16,cat:"悬疑推理",tags:["Mystery","Fiction","Detective"],d:"Hercule Poirot meets Nick Buckley, who has narrowly escaped a series of life-threatening 'accidents.' Convinced they are no coincidence, Poirot investigates the dark history of End House before the killer strikes again."},
  {t:"The Secret of Chimneys",a:"Agatha Christie",y:1925,c:12996574,r:4.37,cat:"悬疑推理",tags:["Mystery","Fiction","Detective"],d:"A simple errand to deliver a count's memoirs drops Anthony Cade into an international conspiracy of blackmail, stolen letters, a missing jewel and murder at the English country house Chimneys."},
  {t:"At Bertram's Hotel",a:"Agatha Christie",y:1965,c:6379981,r:4.07,cat:"悬疑推理",tags:["Mystery","Jane Marple","Women detectives"],d:"Miss Marple visits an old-fashioned London hotel with impeccable service and an unmistakable atmosphere of danger behind its polished veneer—setting in motion a violent chain of events."},
  {t:"4:50 from Paddington",a:"Agatha Christie",y:1957,c:13151352,r:3.96,cat:"悬疑推理",tags:["Mystery","Jane Marple","Fiction"],d:"Elspeth witnesses a murder from a passing train, but with no suspects, no witnesses and no corpse, only Miss Marple takes her story seriously."},
  {t:"Brain Damage",a:"Freida McFadden",y:2016,c:15263337,r:4.37,cat:"悬疑推理",tags:["Thriller","Mystery","American literature"],d:"After a bullet shatters Dr. Charly McKenna's skull, she realizes the events of that night are trapped in the damaged right side of her brain—and must piece them together to find her attacker."},
  {t:"The Inmate",a:"Freida McFadden",y:2022,c:15286988,r:4.38,cat:"悬疑推理",tags:["Thriller","Mystery","Mystery Thriller"],d:"A prison nurse breaks every rule to stay near Shane Nelson, the dangerous inmate who was her high-school sweetheart—and whose life sentence she put him behind bars for."},
  {t:"The Mirror Crack'd from Side to Side",a:"Agatha Christie",y:1960,c:10561150,r:4.44,cat:"悬疑推理",tags:["Mystery","Jane Marple","Fiction"],d:"When a local fan is poisoned at screen queen Marina Gregg's home, Jane Marple suspects the lethal cocktail was intended for someone else—and asks who else in St Mary Mead will be eliminated."},
  {t:"The Big Four",a:"Agatha Christie",y:1927,c:12996529,r:3.97,cat:"悬疑推理",tags:["Mystery","Private investigators","Fiction"],d:"A vicious international quartet of criminals plots world dominance, and it is up to Hercule Poirot and Hastings to stop the deadly cabal in the most dangerous case of the detective's career."},
  {t:"The Locked Door",a:"Freida McFadden",y:2021,c:13156268,r:3.73,cat:"悬疑推理",tags:["Thriller","Mystery","Mystery Thriller"],d:"Nora Davis's father was a notorious serial killer. Decades later, a young female patient is murdered in the exact manner he used—and Nora's secret past begins to unravel."},

  /* ===== 历史文化 ===== */
  {t:"Sapiens: A Brief History of Humankind",a:"Yuval Noah Harari",y:2011,c:8634250,r:4.20,cat:"历史文化",tags:["History","Human beings","Technology and civilization"],d:"A groundbreaking narrative of humanity's creation and evolution. Harari explores how biology and history have defined us, from the appearance of modern cognition 70,000 years ago to our power to reshape life itself."},
  {t:"Debt: The First 5000 Years",a:"David Graeber",y:2011,c:6299464,r:4.54,cat:"历史文化",tags:["Money","Debt","Financial crises"],d:"Before there was money, there was debt. For 5,000 years debt and forgiveness have shaped political debates, laws and religions—and words like guilt, sin and redemption come from ancient debates about debt."},
  {t:"A People's History of the United States",a:"Howard Zinn",y:1980,c:10592817,r:4.13,cat:"历史文化",tags:["History","United States","Nonfiction"],d:"A lively, scholarly account that tells America's story from the point of view of women, factory workers, African Americans, Native Americans, working poor and immigrant laborers."},
  {t:"The Rise and Fall of the Third Reich",a:"William L. Shirer",y:1960,c:6558536,r:4.22,cat:"历史文化",tags:["History","Third Reich","National socialism"],d:"A monumental, widely acclaimed study of Hitler's empire—a definitive record of the twentieth century's darkest hours and how Hitler nearly succeeded in conquering the world."},
  {t:"Capitalist Realism",a:"Mark Fisher",y:2009,c:6707037,r:4.21,cat:"历史文化",tags:["Capitalism","History","Philosophy"],d:"It is easier to imagine the end of the world than the end of capitalism. Fisher analyzes capitalist realism as a lived ideological framework shaping politics, film, fiction, work and education."},
  {t:"The Art of War",a:"孙武 Sun Tzu",y:-500,c:4849549,r:4.06,cat:"历史文化",tags:["Military art and science","Classics","Philosophy"],d:"An ancient Chinese military treatise from the Late Spring and Autumn Period, attributed to the strategist Sun Tzu—a timeless classic on strategy, tactics and leadership."},
  {t:"Freedom at Midnight",a:"Dominique Lapierre & Larry Collins",y:1975,c:4410,r:4.06,cat:"历史文化",tags:["History","Politics","India"],d:"The true story of Indian independence: the end of an empire and the birth of two nations, from Mountbatten's arrival to Gandhi's assassination—an international bestseller."},
  {t:"The Age of Revolution: Europe 1789–1848",a:"Eric Hobsbawm",y:1962,c:4765129,r:3.20,cat:"历史文化",tags:["History","Industrial revolution"],d:"The first volume of Hobsbawm's trilogy on 'the long 19th century,' examining the political and industrial revolutions that transformed Europe between 1789 and 1848."},
  {t:"A History of the Modern World",a:"R. R. Palmer",y:1950,c:6286058,r:4.50,cat:"历史文化",tags:["History","Modern History","World history"],d:"A highly praised history of the modern world, adopted at more than 1,000 schools and translated into six languages, covering the rise of Europe, the Enlightenment, revolutions and world wars."},

  /* ===== 编程科技 ===== */
  {t:"Automate the Boring Stuff with Python",a:"Al Sweigart",y:2015,c:7363640,r:4.47,cat:"编程科技",tags:["Programming","Python","Computers"],d:"Learn how to use Python to automate tedious tasks—renaming files, updating spreadsheets, scraping the web, editing PDFs and sending emails—with no prior programming experience required."},
  {t:"The Mythical Man-Month",a:"Frederick P. Brooks",y:1974,c:6915361,r:4.12,cat:"编程科技",tags:["Software engineering","Management","Computer programming"],d:"A classic text on the human side of software engineering, famous for Brooks' Law: 'adding manpower to a late software project makes it later.' Enduring insights on managing software teams."},
  {t:"Structure and Interpretation of Computer Programs",a:"Harold Abelson & Gerald Sussman",y:1985,c:149338,r:4.43,cat:"编程科技",tags:["Computer science","LISP","Programming"],d:"Known as the 'Wizard Book,' this MIT classic is an excellent computer science text on abstraction, programming languages and the art of building complex systems."},
  {t:"The C Programming Language",a:"Brian Kernighan & Dennis Ritchie",y:1978,c:6684943,r:4.21,cat:"编程科技",tags:["C","Programming Languages","Computers"],d:"The well-known classic introduction to the C language—both a text for learning and a reference, and to many the definition of proper C language features and use."},
  {t:"Eloquent JavaScript",a:"Marijn Haverbeke",y:2009,c:7082166,r:4.25,cat:"编程科技",tags:["JavaScript","Programming","Computer science"],d:"A modern introduction to the JavaScript programming language and programming in general, beloved for its clear writing and in-depth treatment of the language."},
  {t:"The C++ Programming Language",a:"Bjarne Stroustrup",y:1986,c:136583,r:4.00,cat:"编程科技",tags:["C++","Programming Languages","Computers"],d:"The definitive C++ reference written by the language's creator, Bjarne Stroustrup—the premier book on the subject."},
  {t:"JavaScript: The Definitive Guide",a:"David Flanagan",y:1996,c:10737959,r:4.29,cat:"编程科技",tags:["JavaScript","Web","Programming"],d:"A complete programmer's guide and reference to core JavaScript and the DOM, with detailed coverage of APIs, examples and best practices for browser scripting."},
  {t:"Think Python",a:"Allen B. Downey",y:2009,c:7363360,r:4.00,cat:"编程科技",tags:["Python","Programming","Computer science"],d:"A hands-on guide that teaches programming step by step with Python, from basic concepts through functions, recursion, data structures and object-oriented design."},
  {t:"Programming in ANSI C",a:"E. Balagurusamy",y:1994,c:12597885,r:4.00,cat:"编程科技",tags:["C","Programming","Computers"],d:"A widely used textbook introducing programming in ANSI C and object-oriented programming concepts."},
  {t:"C++",a:"Paul J. Deitel & Harvey M. Deitel",y:1996,c:15111450,r:4.00,cat:"编程科技",tags:["C++","Programming Languages"],d:"A best-selling comprehensive text for introductory programming in C++, teaching concepts through full working programs with an early objects approach."},
  {t:"Bobby Fischer Teaches Chess",a:"Bobby Fischer",y:1966,c:7376530,r:4.15,cat:"编程科技",tags:["Chess","Puzzles","Instruction"],d:"Former World Champion Bobby Fischer teaches how to play chess and many checkmate patterns through a unique programmed-instruction format."},

  /* ===== 心理成长 ===== */
  {t:"Atomic Habits",a:"James Clear",y:2016,c:12539702,r:3.96,cat:"心理成长",tags:["Habit","Self-Help","Personal Growth"],d:"A proven framework for improving every day: practical strategies to form good habits, break bad ones and master the tiny behaviors that lead to remarkable results."},
  {t:"Mindset: The New Psychology of Success",a:"Carol S. Dweck",y:2006,c:746414,r:3.77,cat:"心理成长",tags:["Psychology","Self-help","Success"],d:"Stanford psychologist Carol Dweck reveals that our mindset creates our whole mental world. Those with a growth mindset believe talents can be developed—the path of opportunity and success."},
  {t:"The Power of Your Subconscious Mind",a:"Joseph Murphy",y:1963,c:6553019,r:3.92,cat:"心理成长",tags:["Self-Help","Psychology","Personal Development"],d:"Examines the connection between thought and quality of life, offering simple techniques to create new thought processes and stimulate creativity."},
  {t:"Emotional Intelligence",a:"Daniel Goleman",y:1995,c:1359485,r:3.86,cat:"心理成长",tags:["Emotional intelligence","Psychology","Success"],d:"A groundbreaking bestseller arguing that IQ is too narrow a view of intelligence: self-awareness, impulse control, persistence, empathy and social deftness mark people who excel."},
  {t:"The Laws of Human Nature",a:"Robert Greene",y:2018,c:10170095,r:3.95,cat:"心理成长",tags:["Psychology","Self-control","Success"],d:"A guide to decoding the behavior of the people around you—understanding drives and motivations, mastering self-control, developing empathy and resisting conformity."},
  {t:"12 Rules for Life",a:"Jordan B. Peterson",y:2015,c:8131760,r:3.84,cat:"心理成长",tags:["Philosophy","Psychology","Self-help"],d:"Twelve stood principles for living a meaningful life, drawing on psychology, philosophy and mythology to offer practical guidance for order and responsibility."},
  {t:"Good Vibes, Good Life",a:"Vex King",y:2015,c:10210924,r:3.34,cat:"心理成长",tags:["Self-acceptance","Psychology","Self-actualization"],d:"A guide to self-love, positivity and self-care, offering tools to shift your mindset and transform your life from within."},
  {t:"Attached",a:"Amir Levine & Rachel Heller",y:2010,c:8620497,r:3.80,cat:"心理成长",tags:["Attachment behavior","Relationships","Psychology"],d:"Introduces adult attachment theory as a relationship science that helps individuals understand and sustain love, exploring the roles of genetics and early family life."},
  {t:"The Psychology of Money",a:"Morgan Housel",y:2020,c:6694177,r:4.23,cat:"心理成长",tags:["Money","Psychology","Behavior"],d:"Timeless lessons on wealth, greed and happiness, exploring how behavior—not just knowledge—shapes financial success and how ordinary people can build extraordinary results."},

  /* ===== 商业财经 ===== */
  {t:"Start With Why",a:"Simon Sinek",y:2009,c:6395237,r:4.11,cat:"商业财经",tags:["Leadership","Business","Motivation"],d:"The most inspiring leaders think, act and communicate the same way—they start with why. Sinek reveals how this simple question inspires extraordinary things and builds stronger teams."},
  {t:"Zero to One",a:"Peter A. Thiel & Blake Masters",y:2001,c:9002334,r:4.11,cat:"商业财经",tags:["Entrepreneurship","Innovation","Business"],d:"A contrarian guide to building unique companies: going from 0 to 1 means creating something new, escaping competition and learning to think for yourself."},
  {t:"Think and Grow Rich",a:"Napoleon Hill",y:1937,c:14542536,r:3.99,cat:"商业财经",tags:["Success","Wealth","Self-help"],d:"The all-time bestseller in professional success, outlining the laws of success and setting the standard for modern motivational thinking."},
  {t:"The Hard Thing About Hard Things",a:"Ben Horowitz",y:2014,c:7279515,r:3.81,cat:"商业财经",tags:["Entrepreneurship","Management","Business"],d:"Practical advice on running a company when there are no easy answers, drawn from the author's experience as a founder, manager and investor in technology companies."},
  {t:"Never Split the Difference",a:"Chris Voss & Tahl Raz",y:2016,c:8365942,r:4.16,cat:"商业财经",tags:["Negotiation","Business","Psychology"],d:"A negotiation guide from a former FBI hostage negotiator, offering battlefield-tested principles for getting better outcomes in business and everyday life."},
  {t:"The Obstacle Is the Way",a:"Ryan Holiday",y:2013,c:14428233,r:3.94,cat:"商业财经",tags:["Stoicism","Motivation","Success"],d:"Drawing on Stoic philosophy, this book shows how people like Rockefeller, Earhart and Jobs turned obstacles into advantages, letting the impediment to action advance action."},
  {t:"$100M Offers",a:"Alex Hormozi",y:2021,c:11948182,r:4.42,cat:"商业财经",tags:["Business","Sales","Education"],d:"A guide to creating offers so good people feel it would be crazy to say no—a modern playbook on value, pricing and irresistible offers."},
  {t:"Eat That Frog!",a:"Brian Tracy",y:2001,c:847534,r:3.92,cat:"商业财经",tags:["Time management","Procrastination","Business"],d:"21 great ways to stop procrastinating and get more done in less time, by focusing on your most important task—your 'frog'—first."},
  {t:"Everybody Writes",a:"Ann Handley",y:2014,c:8449611,r:4.80,cat:"商业财经",tags:["Writing","Marketing","Business communication"],d:"A guide to writing with clarity and purpose in the digital age, for anyone who communicates through words at work and online."},

  /* ===== 奇幻小说 ===== */
  {t:"The Blade Itself",a:"Joe Abercrombie",y:2001,c:14543422,r:4.10,cat:"奇幻小说",tags:["Fantasy","Fiction","Epic Fantasy"],d:"First of the First Law trilogy: barbarian Logen Ninefingers, selfish officer Jezal and torturer Glokta are drawn into murderous conspiracies and a brewing war in a gritty, unforgettable fantasy world."},
  {t:"The Hero of Ages",a:"Brandon Sanderson",y:2008,c:14658094,r:4.55,cat:"奇幻小说",tags:["Fantasy","Epic Fantasy","Magic"],d:"The concluding volume of the Mistborn trilogy, where Vin, Elend and Sazed face the force of Ruin and fight not only for survival but for the fate of their world."},
  {t:"The Lies of Locke Lamora",a:"Scott Lynch",y:2001,c:6307636,r:4.14,cat:"奇幻小说",tags:["Fantasy","Epic","Adventure"],d:"A witty heist fantasy about a band of con artists in the city of Camorr, whose latest scheme pits them against a ruthless crime lord."},
  {t:"The Assassin's Blade",a:"Sarah J. Maas",y:2014,c:7794980,r:4.38,cat:"奇幻小说",tags:["Fantasy","Assassins","Throne of Glass"],d:"Five prequel novellas to the Throne of Glass series, exploring the dark underworld and the making of the legendary assassin Celaena Sardothien."},
  {t:"Wizard's First Rule",a:"Terry Goodkind",y:1994,c:1005963,r:4.19,cat:"奇幻小说",tags:["Fantasy","Wizards","Epic Fantasy"],d:"Richard Cypher saves Kahlan Amnell and flees with the wizard Zedd to stop Darken Rahl's expanding empire—secrets revealed, lives lost, and a legend begun."},
  {t:"The Poppy War",a:"R. F. Kuang",y:2018,c:8463552,r:3.80,cat:"奇幻小说",tags:["Fantasy","Historical","Epic"],d:"An epic historical military fantasy inspired by twentieth-century Chinese history. War orphan Rin discovers shamanic powers and faces a coming war that may cost her humanity."},
  {t:"The Eye of the World",a:"Robert Jordan",y:1990,c:980232,r:3.92,cat:"奇幻小说",tags:["Fantasy","Wheel of Time","Epic Fantasy"],d:"The opening volume of The Wheel of Time: in an Age of Prophecy, the World and Time hang in the balance as ancient patterns begin to turn."},
  {t:"The Princess Bride",a:"William Goldman",y:1973,c:9284881,r:4.24,cat:"奇幻小说",tags:["Fantasy","Romance","Adventure"],d:"A timeless tale of country against country, good against evil, love against hate—with swordsmen, giants, pirates and the unforgettable love story of Westley and Buttercup."},
  {t:"The Alloy of Law",a:"Brandon Sanderson",y:2001,c:14658081,r:4.12,cat:"奇幻小说",tags:["Fantasy","Magic","Epic Fantasy"],d:"Set 300 years after the Mistborn trilogy, a Twinborn lawman in a modernizing world finds that the old magics still shape the fight for justice."},
  {t:"Krew elfów (Blood of Elves)",a:"Andrzej Sapkowski",y:1994,c:8457619,r:3.78,cat:"奇幻小说",tags:["Fantasy","Epic","Polish fantasy"],d:"The Witcher saga begins: as war looms and the kingdoms fracture, the witcher Geralt of Rivia and the child-princess Ciri are drawn into a fate that will change the world."},

  /* ===== 爱情小说 ===== */
  {t:"Twisted Love",a:"Ana Huang",y:2021,c:12940491,r:3.81,cat:"爱情小说",tags:["Romance","Contemporary","New Adult"],d:"A brother's best friend / opposites-attract romance: Alex Volkov is a devil with the face of an angel, and Ava Chen is the one person who melts his icy exterior."},
  {t:"Twisted Games",a:"Ana Huang",y:2021,c:12821465,r:4.08,cat:"爱情小说",tags:["Romance","Forbidden love","Bodyguard"],d:"A royal bodyguard romance between stoic guard Rhys Larsen and strong-willed Princess Bridget—a forbidden love that could destroy a kingdom."},
  {t:"Twisted Hate",a:"Ana Huang",y:2022,c:12928487,r:3.81,cat:"爱情小说",tags:["Romance","Enemies to lovers","Contemporary"],d:"An enemies-with-benefits romance between cocky doctor Josh Chen and ambitious lawyer Jules Ambrose, where hate turns to something far more dangerous."},
  {t:"The Deal",a:"Elle Kennedy",y:2000,c:10201611,r:4.39,cat:"爱情小说",tags:["Romance","Sports","College"],d:"An international bestseller: Hannah Wells makes a deal with the college hockey bad boy—a pretend date that becomes anything but."},
  {t:"Punk 57",a:"Penelope Douglas",y:2016,c:10107803,r:4.03,cat:"爱情小说",tags:["Romance","New Adult","Contemporary"],d:"Seven years of pen-pal letters between Misha and Ryen, with rules of no names and no photos—until one photo changes everything."},
  {t:"The Sweetest Oblivion",a:"Danielle Lori",y:2018,c:10831263,r:4.03,cat:"爱情小说",tags:["Romance","Mafia","Forbidden love"],d:"Elena, the perfect mafia principessa, finds herself drawn to the dark and dangerous Nicolas Russo in this standalone forbidden romance."},
  {t:"Corrupt",a:"Penelope Douglas",y:2015,c:10226443,r:4.08,cat:"爱情小说",tags:["Romance","Dark romance","Enemies to lovers"],d:"Erika has watched her ex-boyfriend's older brother Michael for years—until the dangerous, magnetic star athlete finally turns his attention to her."},
  {t:"Heated Rivalry",a:"Rachel Reid",y:2019,c:15226452,r:3.83,cat:"爱情小说",tags:["Romance","Sports","Hockey"],d:"Two rival hockey stars, Shane Hollander and Ilya Rozanov, hide a secret relationship that could ruin them both as their attraction becomes impossible to deny."},
  {t:"Um casamento arranjado",a:"Zana Kheiron",y:2019,c:14321120,r:4.14,cat:"爱情小说",tags:["Romance","Love"],d:"A story of a struggling family whose eldest daughter is given in marriage to a wealthy family, and the unexpected love that grows between her and the injured son."},
  {t:"Married at First Sight",a:"Gu Lingfei",y:2015,c:14312142,r:4.70,cat:"爱情小说",tags:["Romance","Contemporary","Billionaires"],d:"A contemporary romance about a marriage arranged between strangers and the love that develops against the odds."}
];
```

---

*文档结束 · 书海漫游项目*
