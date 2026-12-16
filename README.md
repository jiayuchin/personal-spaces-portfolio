# 个人空间作品集 · My Little Spaces

四个为日常而设计的小空间：学英文、记旅行、读书观影、好好吃饭。
每个空间都有自己的配色与性格——**漂亮，才会想每天打开。**

> 本仓库为静态 Demo，全部使用虚构示例数据，不包含任何真实个人记录。

Four little spaces designed for everyday life: learning English, journaling trips,
reading & watching, and eating well. Each space has its own palette and personality —
*if it's beautiful, you'll want to open it every day.*

> Static demos with fictional sample data only. No real personal records included.

## 在线预览 / Live Demo

| 空间 Space | Demo | 风格 Style |
|---|---|---|
| 英文学习 English Learning | [`english-learning/`](english-learning/index.html) | 浅蓝方格纸 · 细白藤蔓边框 · 小星星 |
| 旅行记录 Travel Journal | [`travel/`](travel/index.html) | 天蓝/奶油黄/粉 · 贴纸风 |
| 观影读书 Reading & Watching | [`reading/`](reading/index.html) | 象牙白 `#fdfaf1` · 深咖啡 `#3c2f2f` · 衬线斜体 |
| 日常饮食 Daily Diet | [`diet/`](diet/index.html) | 薄荷 `#D4EDE1` · 薰衣草紫 `#CABFE1` |

入口页：[`index.html`](index.html)

## 各空间设计与功能

### ✦ 英文学习空间 English Learning
为雅思备考与「让英文成为工作语言」而设计。浅蓝方格纸底、细白卷曲藤蔓边框、
小星星与卷曲手写英文，像一本让人有学习欲望的笔记本。

- 今日任务卡与学习进度
- 每日 32 词列表（多出的顺延到第二天，纸笔背完再闪卡复习）
- 闪卡复习：先选「忘记 / 模糊 / 记得」才显示意思，模糊与忘记的当轮再考
- 中译英练习：中文出题、英文作答、即时批改与句型讲解
- 错题本：错误自动记录，睡前翻卡复习
- 艾宾浩斯复习排期：背完后第 1 / 2 / 6 / 14 / 30 天到期复习
- 每日阅读选篇卡

### ♥ 旅行记录 Travel Journal
天蓝、奶油黄、粉与亮黄的贴纸风，圆润粗描边，像旅行手账。

- 世界地图标记：粉色爱心 = 去过，黄色星星 = 准备去
- 行程计划按天排布，每天首尾为住宿锚点，中间可加转场交通
- 预算进度条（交通 / 住宿 / 餐饮 / 购物分类）
- 出发前 checklist 与按店铺分组的购物清单
- 每日穿搭记录

### ✧ 观影读书记录 Reading & Watching
象牙白与深咖啡、散落的星星、优雅衬线斜体英文，安静精致。

- 简略打卡日历：只读书 / 只观影 / 两者都有，三种颜色区分
- 详细日历：格子里显示当天看的作品，点击查看摘抄与感想
- 书架 / 影单：电影、电视剧、综艺、电子书、纸质书，状态与星级
- 摘抄卡：原文与感想分开排版

### ❀ 日常饮食记录 Daily Diet
薄荷绿与薰衣草紫的梦幻手账风。

- 热量圆环：今日摄入 / 目标 / 剩余，超额变色提醒
- 餐食记录卡：热量与蛋白质 / 碳水 / 脂肪，附改善建议
- 饮水打卡（按杯记）
- 体重曲线与运动记录
- 日历打卡：饮食 / 运动 / 两者都有

## 本地预览 / Run Locally

纯静态单文件 HTML，内联 CSS/JS，无构建步骤、无框架依赖。

```bash
# 方式一：直接双击 index.html
# 方式二：起一个本地服务器（推荐，相对链接更稳）
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages / Deploy

1. 在 GitHub 新建仓库，把本文件夹全部文件推上去：
   ```bash
   git init
   git add .
   git commit -m "Add spaces portfolio demo"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. 打开仓库 **Settings → Pages**，Source 选择 **Deploy from a branch**，
   Branch 选 `main`、目录选 `/ (root)`，保存。
3. 等一两分钟，访问 `https://<你的用户名>.github.io/<仓库名>/` 即可。

## 技术说明 / Tech Notes

- 原生 HTML / CSS / JavaScript，每个 Demo 为单文件
- 字体使用 Google Fonts（带系统字体 fallback，离线也能打开）
- 响应式布局，手机与桌面均可浏览
- 交互示例：闪卡复习循环、中译英批改、饮水打卡、checklist 勾选等

---

*designed with love, built with Milo*
