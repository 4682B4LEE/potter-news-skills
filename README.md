# 预言家日报 - 竞品资讯周报生成器

基于哈利波特《预言家日报》风格的 H5 报纸页面，自动收集竞品资讯并排版输出。

<img width="600" height="626" alt="2026-06-0513 25 41-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/2ee8af35-60c1-4d52-8c99-5a193e97c59b" />

## 项目结构

```
Potter-News-Skill/
├── index.html                          # 报纸页面模板（主产物）
├── SKILL.md                            # Skill 定义文件
└── README.md                           # 本说明文件
```

## 快速开始

### 1. 直接预览报纸模板

```bash
# 进入项目目录
cd Potter-News-Skill

# 启动本地服务器
python3 -m http.server 8080

# 打开浏览器访问
# http://localhost:8080
```

### 2. 使用 Skill 生成周报

在支持 Skill 的 AI 助手（如 Trae）中，直接说：

> "帮我收集字节跳动和腾讯这周的新闻，生成预言家日报"

Skill 会自动：
1. 搜索这两个公司的最新动态
2. 提取 5-6 条重要资讯
3. 用魔法术语包装（如"魔法部"代指监管）
4. 生成排版好的 HTML 文件

## 报纸页面特性

### 视觉设计
- **羊皮纸底色** + **深褐墨水**，还原复古报纸质感
- **Harry Potter 字体**（通过 CDN 引入），标题带有闪电装饰
- **报纸横线纹理**背景，增强真实感
- **金色点缀**用于引用框和动图边框

### 内容板块
| 板块 | 用途 |
|------|------|
| **报头** | 报纸名称、日期、售价、天气 |
| **头条新闻** | 最重要的竞品动态（大图+大标题） |
| **双栏新闻** | 次要动态（分类标签+图片+摘要） |
| **引用框** | 魔法世界名言/行业金句 |
| **新闻列表** | 简短动态（缩略图+标题） |
| **页脚** | 报社信息、期号 |

### 动图支持
- Canvas 绘制的魔法动效（漂浮粒子、旋转圆环、闪烁星星）
- GIF 图片自动添加**金色边框** + **微光阴影效果**

### 动效
- **报纸展开动画**：页面加载时从缩小状态展开
- **微光闪烁**：金色元素呼吸灯效果
- **鼠标跟随**：魔杖光效跟随鼠标移动

## 内容映射规则

| 竞品资讯类型 | 报纸板块 | 样式 |
|-----------|---------|------|
| 重大产品发布/更新 | 头条新闻 | 大图 + 大标题 |
| 融资/合作/收购 | 双栏-商业 | 分类标签"商业" |
| 市场竞争动态 | 双栏-魁地奇 | 分类标签"竞争" |
| 行业政策/法规 | 头条或引用框 | 强调显示 |
| 一般动态 | 新闻列表 | 缩略图 + 简短描述 |

## 自定义内容

### 替换新闻内容

编辑 `index.html` 中的以下部分：

```html
<!-- 头条新闻 -->
<h2 class="headline-title">你的头条标题</h2>
<p class="headline-excerpt">你的头条摘要...</p>

<!-- 双栏新闻 -->
<h3 class="column-title">左栏标题</h3>
<p class="column-text">左栏内容...</p>

<h3 class="column-title">右栏标题</h3>
<p class="column-text">右栏内容...</p>

<!-- 新闻列表 -->
<h4 class="news-title">列表项标题</h4>
<p class="news-snippet">列表项摘要...</p>
```

### 替换图片

1. 将图片放到项目目录
2. 修改 `src` 属性为相对路径：

```html
<img src="./images/my-image.png" alt="描述">
```

或使用 Base64 内嵌：
```html
<img src="data:image/png;base64,iVBORw0KGgo..." alt="描述">
```

### 使用 GIF 动图

只需将图片地址改为 `.gif` 结尾，自动触发金色边框：
```html
<img src="./images/animation.gif" alt="动图">
```

## 离线使用

当前版本使用了以下外部资源：
1. **Harry Potter 字体**（CDN Fonts）- 需要联网
2. **Unsplash 图片** - 需要联网

如需完全离线：
1. 下载字体文件到本地 `fonts/` 文件夹
2. 将 Unsplash 图片下载到 `images/` 文件夹
3. 修改路径为相对路径

## 技术栈

- HTML5
- CSS3（Grid、Flexbox、CSS 变量、动画）
- Vanilla JavaScript（Canvas、Intersection Observer）
- 零依赖，无框架

## 浏览器支持

- Chrome / Edge / Safari / Firefox 最新版
- 移动端浏览器（iOS Safari、Chrome Android）
- 支持 `prefers-reduced-motion` 媒体查询

## 许可证

本项目仅供个人学习和非商业用途使用。

Harry Potter 字体为粉丝制作，仅供个人使用。

## 致谢

- 哈利波特字体：[CDN Fonts](https://www.cdnfonts.com/harry-potter.font)
- 图片素材：[Unsplash](https://unsplash.com)
- 灵感来源：《哈利波特》系列中的《预言家日报》
