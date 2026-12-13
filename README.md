# 新概念英语 · 全四册点读系统

《New Concept English》全四册在线点读播放器：**单句点读、跟读练习、中英对照**。音频与字幕已内置在仓库中，克隆即可离线使用，无需再配置远程资源。

---

## ✨ 功能特性

| 功能 | 说明 |
|---|---|
| 🎧 双音源朗读 | 美音（NCE1–4）与 1985 英音（NCE1(85)–NCE4(85)），共 8 套、559 课 |
| 📍 单句点读 | 点击任意句子，音频立即定位到该句播放 |
| 🔁 跟读模式 | 逐句播放并留出约 1.2 倍句长的跟读间隙 |
| 📖 中英对照 | 逐句显示英文与中文译文 |
| 💾 离线可用 | 音频、字幕全部随仓库分发，不依赖外部站点 |
| 📱 响应式布局 | 手机、平板、电脑均可使用 |
| 🎨 主题与记忆 | 支持主题切换，自动记忆上次选择的课本与播放设置 |

---

## 🚀 本地运行

播放器是纯静态项目，但**必须通过 HTTP 访问**，且服务器需要支持 **HTTP Range 请求**，否则点击句子时无法定位，会从头播放。

```bash
# 在仓库根目录启动（推荐，serve 支持 Range）
npx serve -l 3000
```

然后打开 <http://localhost:3000/>。

> ⚠️ **不要直接用 `python -m http.server`**：它不支持 Range 请求，浏览器点读时收到整段响应而非 `206 Partial Content`，会导致定位失效、跳回开头。
>
> 同理，直接双击 `index.html`（`file://` 协议）也无法正常加载资源。

---

## 📁 项目结构

```
NCE/
├── index.html              # 播放器入口
├── data.json               # 课本注册与路径配置
├── css/                    # 样式
├── js/
│   ├── main.js             # 应用装配
│   ├── ReadingSystem.js    # 点读 / 跟读核心逻辑
│   ├── config.js
│   ├── player/             # 音频控制（含 seek 定位）
│   ├── services/           # 课本数据加载与预取
│   ├── ui/                 # 歌词、课文、菜单、主题等视图
│   └── utils/              # LRC 解析、存储、DOM 工具
├── NCE-audio/              # 内置音频与字幕（离线资源）
│   ├── NCE1/  NCE2/  NCE3/  NCE4/              # 美音
│   └── NCE1(85)/ ... NCE4(85)/                  # 1985 英音
└── screenshot/             # 界面截图
```

每个课本目录包含一份 `book.json`、封面图，以及每课成对的 `.mp3` 与 `.lrc` 文件。

---

## 📚 四册学习指南

| 分册 | 书名 | 目标 | 课数 | 词汇量 | 适合人群 |
|---|---|---|---:|---:|---|
| 📕 第一册 | First Things First | 打好语音与基础 | 144 | ~600 | 零基础，建立语感与发音 |
| 📘 第二册 | Practice and Progress | 语法体系与听说读写 | 96 | ~1500 | 有基础，系统梳理语法 |
| 📙 第三册 | Developing Skills | 进阶阅读与复杂句型 | 60 | ~2500 | 提升综合能力与原版阅读 |
| 📗 第四册 | Fluency in English | 流利表达与学术阅读 | 48 | ~3500–4000 | 高阶学习、考研 / 雅思 / 托福 |

建议按册顺序学习：第一册打基础 → 第四册冲刺流利。

---

## 🎧 音频资源与路径配置

所有音频内置于 `NCE-audio/`，共 1134 个文件（559 MP3 + 559 LRC + 8 份 `book.json` + 8 张封面，约 378 MB）。

`data.json` 用相对路径注册课本：

```json
{
  "key": "NCE1",
  "title": "NCE1 English Book",
  "path": "./NCE-audio/NCE1"
}
```

系统按 `${path}/${filename}.mp3` 与 `${path}/${filename}.lrc` 拼接资源地址。路径相对于仓库根目录解析，因此**请从仓库根目录启动服务器**。

### 接入自己的课本（外挂资源）

播放器与资源解耦，任何符合以下结构的静态目录都能接入：

```
your-book/
├── book.json      # 课本描述（必需）
├── cover.png      # 封面（可选）
├── unit1.mp3      # 音频
├── unit1.lrc      # 中英对照歌词
└── ...
```

`book.json` 示例：

```json
{
  "name": "新概念英语",
  "level": "1st",
  "cover": "cover.png",
  "units": [
    { "title": "Unit 1 Hello", "filename": "unit1" },
    { "title": "Unit 2 Nice to meet you", "filename": "unit2" }
  ]
}
```

LRC 歌词用 `|` 分隔英文与中文：

```
[00:12.34]Good morning, class. | 早上好，同学们。
[00:15.00]Stand up, please. | 请起立。
[00:18.50]Sit down, please. | 请坐。
```

在 `data.json` 的 `books` 数组中追加一条记录，即可通过 `#<key>` 直达该课本。远程资源需服务器返回 CORS 头（如 `Access-Control-Allow-Origin: *`）。

---

## 🛠️ 技术实现

纯前端实现，HTML + CSS + JavaScript，无构建步骤。代码按职责分层：音频控制与定位、课本数据加载与预取、歌词/课文视图渲染、LRC 解析与本地存储。缓存与预取机制让切换课文更流畅。

---

## ⚠️ 版权声明

- 本项目**仅供个人学习研究使用**，非商业用途。
- 音频素材来源于 [tangx/New-Concept-English](https://github.com/tangx/New-Concept-English)，中文字幕由 AI 生成，可能存在少量错误，欢迎指正。
- 内容版权归原权利人所有，本项目不拥有其版权。如有侵权，请联系处理。
- **强烈建议**支持正版，购买官方教材与音频。

## 🙏 来源与致谢

本项目基于 [iChochy/NCE](https://github.com/iChochy/NCE) 改造，感谢原作者开源分享。本项目在此基础上内置了离线音频资源，并调整为仓库内相对路径，方便克隆后直接使用。

---

**Keep learning — progress comes with persistence.**
**坚持学习，每一天都有进步。**
