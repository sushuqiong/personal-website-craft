<div align="center">

**Skill Atelier · 13 public Agent Skills**

[中英文首发 / Bilingual Launch](https://sushuqiong.github.io/agent-skills-showcase/launch-2026-12.html) · [完整作品集 / Explore the Collection](https://sushuqiong.github.io/agent-skills-showcase/)

</div>

---

<div align="center">

# 🌌 深空实验室 · 个人网站构建 Skill

**从 v1 到 v115 —— 一个纯原生 HTML/CSS/JS 个人网站的完整构建与迭代实录**

包含设计定论、动效体系、验证方法论，以及**十几个真实踩过的坑**（这才是省时间的地方）

[![Website](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E7%AB%99%E7%82%B9-sushuqiong.github.io-16a34a?style=for-the-badge)](https://sushuqiong.github.io/)
[![Stack](https://img.shields.io/badge/stack-%E9%9B%B6%E6%A1%86%E6%9E%B6%20%E5%8E%9F%E7%94%9F%20HTML%2FCSS%2FJS-0ea5e9?style=for-the-badge)](#-技术栈)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-%E7%9B%B4%E6%8E%A5%E6%89%98%E7%AE%A1-4c1d95?style=for-the-badge)](#-快速复现)
[![Iterations](https://img.shields.io/badge/iterations-v1%20%E2%86%92%20v115-f59e0b?style=for-the-badge)](#-踩坑大全最有价值的部分)
[![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)

[**中文**](README.md) · [English](README.en.md)

<img src="docs/screenshots/01-hero.webp" width="860" alt="深空实验室个人网站首屏">

</div>

---

## 📖 这是什么

一份**可直接参考、可复现**的个人网站构建 skill —— 记录 [sushuqiong.github.io](https://sushuqiong.github.io/) 从 v1 迭代到 v87 的全过程。

它回答三类问题：

| | 问题 | 在这里 |
|---|---|---|
| 🎨 | 个人网站怎么做才**不只是"能用"**？（设计定论、视觉层次、动效节奏） | [设计定论](#-设计定论多轮纠偏后确立) |
| 🔧 | 零框架的静态站怎么加**动效 / 播放器 / 主题切换**而不翻车？ | [动效体系](#-动效体系) · [核心机制](#-核心机制) |
| 🐛 | 为什么"改了没效果""页面空白""元素重叠""文字看不见"？ | [**踩坑大全**](#-踩坑大全最有价值的部分) ⭐ |

> **配套**：网站内也有一份同步版本 → <https://sushuqiong.github.io/skill.html>

---

## 🖼️ 效果预览

| 首屏（星空 + 光束 + 吉祥物） | 内容区（明亮 + 丰富卡片） |
|---|---|
| ![hero](docs/screenshots/01-hero.webp) | ![content](docs/screenshots/02-content.webp) |

| Skills Hub | 构建 Skill 展示页 | 公众号精选 |
|---|---|---|
| ![skills](docs/screenshots/03-skills.webp) | ![skillpage](docs/screenshots/04-skillpage.webp) | ![wechat](docs/screenshots/05-wechat.webp) |

<div align="center">
<img src="docs/screenshots/06-rooster.webp" width="150" alt="公鸡 DJ 吉祥物">
<br><sub>全站吉祥物：公鸡 DJ（SVG 手绘 + 点击互动 + 呼吸光晕）</sub>
</div>

---

## 🧱 技术栈

- **零框架零构建**：原生 HTML / CSS / JS，GitHub Pages 直接托管，无 npm、无打包、无 CDN 运行时依赖
- **规模**：15+ 页面 ｜ `styles.css` ~246 KB ｜ `site.js` ~111 KB ｜ 图片全 WebP
- **单文件换肤**：只改 `styles.css` + `site.js` → 全站（含子页）同时改版
- **外部库**：只有 1 个 —— Anime.js（本地化到 `assets/vendor/`，**缺失时站点照常可用**）

---

## ⚙️ 核心机制

### ⭐ 版本号缓存机制（最重要的一条）

所有 CSS/JS 引用都带版本号：`href="/assets/styles.css?v62"`。

**每次改完必须批量 bump**（`?v62 → ?v63`），否则：

- 用户的浏览器继续用缓存的旧文件 → **"你根本没改"**
- GitHub Pages 的 CDN 边缘节点也会继续吐旧版

```python
# 遍历所有 html 批量 bump
import glob
old, new = "?v62", "?v63"
for f in glob.glob("*.html") + glob.glob("*/*.html"):
    t = open(f, encoding="utf-8").read()
    if old in t:
        open(f, "w", encoding="utf-8").write(t.replace(old, new))
```

### 安全的三层兜底（凡是"初始不可见"的动效都要）

1. 初始隐藏态挂在 **JS 添加的类**下（`body.reveal-ready .reveal { opacity: 0 }`）→ JS 失败时照常可见
2. `@media print` + `@media (prefers-reduced-motion: reduce)` 强制可见
3. `IntersectionObserver` **2 秒超时兜底**：未触发也强制显示

> 缺少任何一层，都会出现"页面一片空白"（本站真实发生过两次）。

---

## 🎨 设计定论（多轮纠偏后确立）

1. **内容区必须明亮丰富** —— 忌全站暗色（曾被否："难看的暗色系还很空洞"）
2. **风景图做背景层融入**（半透明遮罩透出）—— 忌横幅占位、忌硬切
3. **区块间用渐变过渡**，不要色块拼接
4. **色彩分层**：金 + 红 + 蓝 + 紫点缀，忌全黄 / 全黑
5. **宣言/引语区**：黎明渐变 + 发光大字 + 彩色关键词（顶部遮罩 ≤0.62，"黎明不能像夜晚"）
6. **现代无衬线字体栈**（PingFang SC / Microsoft YaHei / Noto Sans SC）—— 中文站**不要**用 Google Fonts
7. **动效克制但丰富**：一定要有一个"记忆点"（本站 = 公鸡 DJ + 音乐区）
8. **不做移动端专项**，移动端只需不崩
9. **拟物/质感 > 纯堆动效**（仪表卡、胶囊、按压反馈比"到处飘"更耐看）

---

## ✨ 动效体系

全部 `prefers-reduced-motion` 保护，全部纯 CSS/JS 实现：

| 模块 | 实现要点 |
|---|---|
| **星空 hero** | canvas 粒子 + 鼠标排斥 + 亮星连线 |
| **首屏光束与光斑** | 3 条 `blur(30px)` 柔光束缓慢漂移 + 2 个光斑呼吸（`pointer-events:none`，内容之下） |
| **标题"模糊消散"进入** | 滚动触发，从 `blur(9px) + 下沉 22px` 消散归位，eyebrow → h2 → 副标题级联 |
| **右侧章节小地图** | 自动读取 `section[id]` 生成圆点导航，悬停显示名称、点击平滑滚动、当前章节高亮 |
| **卡片交错入场** | IO 触发 + `--stagger` 延迟变量 |
| **3D 倾斜卡片** | 鼠标位置 → `perspective() rotateX/rotateY` |
| **聚光灯卡片** | `radial-gradient` 跟随 `--spot-x/--spot-y` |
| **磁吸按钮** | `mousemove` 计算偏移 |
| **拟物控件** | 仪表卡（内高光 + 内刻数字 + 刻度线）、徽章胶囊、按钮按压反馈 |
| **公鸡吉祥物** | SVG 手绘 + 单击 hop / 连点跳舞 / DJ 模式 + 呼吸光晕 |
| **黑胶音乐播放器** | 网易云真实音源 + 密纹唱片 + 唱臂 + 频谱 + 歌词面板 |
| **主题切换** | `html[data-theme=dark]` + 首帧内联脚本防 FOUC + 跟随系统 |

---


---

## ✨ 动效体系（36 项，全部带无障碍保护）

一次"让它更震撼"的集中迭代新增的效果，全部 `prefers-reduced-motion` 保护 + 低端设备自动降级：

| 分组 | 效果 |
|---|---|
| **首屏氛围（9）** | 鼠标光晕跟随 · 星光拖尾 · 点击粒子爆散 · 标题错落浮现 · 元素依次浮现 · 副标题下划线 · 星空增强 · 星空闪烁 · 流星增强 |
| **滚动叙事（9）** | 标题模糊消散 · 标题高光扫过 · 章节小地图（含序号）· 内容图片淡入 · 进度流光 · 视差纵深 · 粘性章节标题 · 波浪背景 · 章节分隔线 |
| **交互质感（10）** | 按钮涟漪 · 卡片流光边框 · 卡片光泽斜扫 · 导航栏玻璃 · 唱片光晕 · 火箭发射动画 · 图片灯箱 · 自定义滚动条 · 文字选中样式 · 列表侧光 |
| **全局氛围（8）** | 动态渐变背景 · 页面转场 · 主题过渡 · 加载光幕 · 论文列表滑入 · 宣言逐行揭示 · 数字弹性 · 性能自适应 |

> 每项的**具体实现要点**（CSS 关键属性、JS 驱动方式、性能注意事项）见 [SKILL.md](SKILL.md) 的「三之二、动效体系扩展」章节。

---

## 🐛 踩坑大全（最有价值的部分）

**每一条都对应用户真实反馈过的现象。** 按时间倒序：

| # | 现象 | 根因 | 修复 |
|---|---|---|---|
| 1 | **半个网站的动效莫名不执行** | `cover` 变量在第 2852 行才声明、第 2846 行就使用 → `ReferenceError`（TDZ）→ **该错误之后的所有顶层初始化全部中断** | 把使用移到声明之后；排查用 `--enable-logging=stderr` 抓控制台 |
| 2 | **卡片内容看不清** | 把深色玻璃卡改成白底，而里面是 `background-clip:text` 的青绿渐变数字 + 浅灰标签 → 白底上几乎不可见 | 深色主题的卡片**必须保持深色玻璃**；改配色后回归检查文字对比度 |
| 3 | **图标与吉祥物重叠** | 吉祥物从 76px 放大到 114px，右下角浮动按钮没跟着调 | 用 CSS 变量统一排布：`--rooster-top = 22px + 尺寸`，其余元素 `calc()` 引用 |
| 4 | **动画完全不启用** | `initReveal()` 执行时页面还没有 `.reveal` 元素 → 提前 `return` → `reveal-ready` 永远加不上 | 标记逻辑前置，或标记后补跑一次 |
| 5 | **只有首页有改进，子页面没反应** | 动画选择器只匹配 `.hero` / `.section-head`，而子页面用的是 `.article-header` | 推广前先 grep 各页面的类名差异 |
| 6 | **响应式分支"没生效"** | Edge headless 默认窗口 800×600 → `innerWidth < 1100` 判断失败 | 截图必须显式 `--window-size=1440,900` |
| 7 | **文字被"隐藏"** | `color: transparent` + `background-clip: text` 在部分渲染环境完全不可见 | 关键文字一律纯色 + 光晕；渐变仅作装饰并加 `@supports not` 兜底 |
| 8 | **页面大片空白** | `.reveal { opacity: 0 }` 未触发 IO 就永久透明 | 三层兜底（见上文"核心机制"），JS 超时是最后那道保险 |
| 9 | **3D 倾斜失效** | 入场动画用 `transform: translateY` 覆盖了 tilt 的 `perspective()` | 改用 `translate` 独立属性，把 `transform` 留给倾斜 |
| 10 | **宣言文字永空** | JS 清空 DOM 再逐字"打字"，链路卡住就再也不显示 | 文字静态写在 HTML，JS 只做增强 |
| 11 | **子页面背景图消失** | 后加的 `background: transparent` 覆盖了各页差异化背景（同优先级后者赢） | 在文件末尾重新声明最终意图 |
| 12 | **改了用户说"没变"** | 版本号没 bump → 浏览器/CDN 用旧文件 | 每次部署必须 bump `?vN` 并线上验证 |
| 14 | **一半动效又是静默失效** | IIFE 前缺分号 → `setTimeout(...) is not a function`，其后的所有初始化全部中断 | IIFE 前统一加前置分号 `;`；先抓控制台错误 |
| 15 | **本地验证"什么都没生效"** | 用 `file://` 打开站点，绝对路径资源（`/assets/site.js`）加载不到 → 所有 JS 静默不执行 | 静态站验证必须用 `http://127.0.0.1`；`file://` 会掩盖 JS 问题 |
| 16 | **4 个批次被标记完成却没应用** | 幂等检查用了截断的 id（`"批次 1"` 匹配到已有的 `批次 1` 注释） | 幂等标记必须用完整唯一的字符串 |
| 13 | **图片被误删** | 批量删"未引用"图前没 grep 引用 | 删前全量 grep；误删用 `git checkout --` 恢复 |

---

## 🧪 验证方法论（不要靠"应该没问题"）

每次改动走完这一套 —— 上面 13 个坑里，大部分都是靠它抓出来的：

```
① node --check assets/site.js          # 语法
② 花括号平衡检查（CSS）                 # 结构
③ Edge headless --dump-dom             # 渲染后 DOM：JS 真的执行了吗
④ --enable-logging=stderr + grep 错误  # 控制台：有未捕获异常吗（关键！）
⑤ PIL 像素检测                         # 视觉：特征像素数量是否合理
⑥ OCR 复核                            # 文字真的可见吗（像素判断不了语义）
⑦ 线上 curl ?cb=随机数                 # 版本号与关键规则是否真的生效
```

**一条实用经验**：任何"某段代码莫名不执行"，**第一步就去抓控制台错误**（第 ④ 步）——
一个未捕获的 `ReferenceError` 会让它之后的所有初始化静默失效。

---

## ⚡ 快速复现

```bash
# 1. 克隆（本仓库只含 skill 与截图；网站源码在 sushuqiong.github.io）
git clone https://github.com/sushuqiong/personal-website-craft.git

# 2. 通读 SKILL.md（完整教程，含全部坑与代码片段）
#    → SKILL.md

# 3. 想要网站本身
git clone https://github.com/sushuqiong/sushuqiong.github.io.git
cd sushuqiong.github.io
python -m http.server 8777      # 本地预览
```

**改完代码后的固定动作**：

```bash
# ① bump 版本号（脚本见上文）  ② 语法检查  ③ 提交推送
node --check assets/site.js
git add -A && git commit -m "update" && git push
# ④ 等 90 秒后验证线上版本号
curl -sL --noproxy "*" "https://sushuqiong.github.io/?cb=$RANDOM" | grep -o "styles.css?v[0-9]*"
```

---

## 📂 仓库内容

```
personal-website-craft/
├── README.md                  ← 本文件（中文总览）
├── README.en.md               ← English overview
├── SKILL.md                   ← ⭐ 完整 skill 全文（教程主体，17KB）
├── LICENSE                    ← MIT
└── docs/
    ├── og-cover.webp          ← 社交分享封面
    └── screenshots/           ← 6 张效果截图（WebP，已压缩 90%+）
```

**建议阅读顺序**：本 README（了解全貌）→ `SKILL.md`（动手时对照）→ 遇到问题直接查
[踩坑大全](#-踩坑大全最有价值的部分)。

---

## 🔒 关于隐私

本站作者在公开页面上**不放置**邮箱、手机号、住址、后台入口等私人信息，
人物与机构叙事做了抽象化处理。这份 skill 同样只包含技术内容。

---

## 📄 许可

[MIT](LICENSE) — 随意参考、复制、改造。如果它对你有帮助，**点个 ⭐ Star** 是最大的鼓励 🙌

<div align="center">

**把踩过的坑写下来，后来的人就不必再踩一遍。**

<sub>本 skill 由网站作者与 AI 助手在 2026 年多轮迭代中共同沉淀 · 最后更新 v115</sub>

</div>
