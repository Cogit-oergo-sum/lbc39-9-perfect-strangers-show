# AGENTS.md — 仓库双 AI 协作规范（`lbc39-9-perfect-strangers-show`）

本文件面向直接克隆或维护本 GitHub 仓库的 AI 协作者，用于明确多 AI 协作时的目录边界、媒体体积限制与隐私红线，防止互相覆盖。

---

## 一、核心线上入口与 Google Drive 资源 ID

- **GitHub 仓库**：`https://github.com/Cogit-oergo-sum/lbc39-9-perfect-strangers-show`
- **GitHub Pages 线上首页**：`https://cogit-oergo-sum.github.io/lbc39-9-perfect-strangers-show/`
- **全剧总台词本连播页**：`https://cogit-oergo-sum.github.io/lbc39-9-perfect-strangers-show/full-script/`
- **Google Drive 核心源文档与目录**：
  - `LBC39` 总文件夹：`1RhntIXN9gWnObi19HuMsC3vNQlPk_9P5`
  - `00_全员总台词本_v3.2（已填演员名单）`：`1ghVEG2Kx3NYiDYxsX2AoSMOHyWQeB8cIUkYTn_tQW9Y`
  - `分角色个人台词本（v3.2）` 文件夹：`1jOKI4USQQUMi431KGQFjpx4gB21xK1jv`
  - `《完美陌生人》英文表演秀｜项目立项书与核心任务书`：`1L5Zl-hv3TPzbEXNobjaPnfqj5BTUTRmvfvIMZDYYRNY`
  - `剪辑视频测试验证` 文件夹（存放视频原片与粗剪成片）：`1OdOFqUa7gCwDFcmM4bNwigVpqhkHp6xa`
  - `00_全组实时公告与拍片事务板`（首页内嵌公告栏数据源）：`1OBlb1MLoFfvHN2tecSWCi05rxRTYWZ87LFOVHkmihqE`
  - `01_现场26Beat场记打板记录表`（Google Sheets 实时场记）：`17fklkT0zqIzFq2XhUGQCa1mrkUei710Ybxg-fuAt9jo`

---

## 二、目录所有权红线（严禁越界覆盖）

### 1. TTS 自动化区（禁止另一个 AI 手工修改）
以下文件与目录由上游本地工程脚本 `build_multi_role_site.py` 全权生成和维护，每次台词更新都会**直接重建覆盖**，请勿手动编辑：
- `index.html`（已内置自动 `fetch('modules.json')` 渲染扩展卡片）
- `roles.json`
- `audio/`（共享单句 MP3 音频池，按 `<role_id>/<content_hash>.mp3` 存放，共 160 个无 `ID3` 头单句）
- `roles/`（11 个角色个人跟读页）
- `full-script/`（全剧 193 句双语台词本与连播页）

> **[双 AI 协作约定 · 2026-12-04 更新] 全剧台词页 26 Beat 注入钩子**
> - 上游 `build_multi_role_site.py` 已在 `full-script/index.html` 中内置 `fetch("../production/staging/beats.json")` 钩子，按每句对白 `id="seq-<N>"` 自动插入 26 Beat 分拍横幅（含排期时段、场记表跳转与拍摄详情弹窗）。
> - **上游 AI 重建 `full-script/` 或更新台词前，请务必检查并保留 `id="seq-<N>"` 卡片编号与 `beats.json` 动态加载钩子**；拍摄排期、机位与道具明细由制片侧统一在 `production/staging/beats.json` 维护，互不覆盖。
>
> **[双 AI 协作约定 · 2026-12-04 新增] 首页实时公告栏注入钩子**
> - 上游 `build_multi_role_site.py` 的 `render_home_html()` 已在首页 `index.html` 顶部内置 `id="noticeBoard"` 容器及 `fetch("production/notice.json")` 钩子（含内嵌 `iframe`、刷新/收起控制与编辑直达按钮）。
> - **上游 AI 更新或重建 `index.html` 前，请务必检查并保留 `id="noticeBoard"` 容器及 `fetch("production/notice.json")` 动态加载钩子**；公告标题、Google Doc 链接、内嵌参数与隐私红线提示由制片侧统一在 `production/notice.json` 维护，互不覆盖。

### 2. 制片与全流程扩展区（专供另一个 AI 自由写入，TTS 脚本永不覆盖）
- `production/notice.json`：首页全局实时公告栏配置文件（Google Doc 预览/编辑链接、高度与隐私红线提示）。
- `production/staging/`：现场调度、民宿布景图、机位平面图、道具清单页（建议各自建 `index.html` 与 `assets/`）。
- `production/progress/`：整个事项的进展、里程碑追踪与任务看板页。
- `production/editing/`：剪辑中间结果的版本记录、修改说明、时间码审片反馈表及指向 Google Drive 的视频直达链接。
- `modules.json`：首页扩展入口注册表。

---

## 三、如何把新页面挂载到首页（`modules.json` 规范）

将页面放入 `production/` 对应子目录后，只需编辑根目录 `modules.json` 的 `"modules"` 数组并推送至 `main` 分支，首页 `index.html` 会自动在“现场调度、事项进展与剪辑审片”区块渲染卡片（`enabled: true` 才会显示）：

```json
{
  "description": "外部协作模块注册表",
  "modules": [
    {
      "id": "staging",
      "title": "🎬 现场调度与布景机位",
      "subtitle": "餐厅主桌、厨房、阳台动线与道具清单",
      "badge": "调度 · 已更新",
      "path": "production/staging/",
      "color": "#0f766e",
      "enabled": true
    },
    {
      "id": "progress",
      "title": "📋 全组事项进展看板",
      "subtitle": "排练、拍摄与后期里程碑追踪",
      "badge": "进度 · 持续更新",
      "path": "production/progress/",
      "color": "#1d4ed8",
      "enabled": true
    },
    {
      "id": "editing",
      "title": "🎞️ 剪辑中间结果与审片索引",
      "subtitle": "粗剪版本记录与 Google Drive 观看链接",
      "badge": "剪辑 · v1",
      "path": "production/editing/",
      "color": "#7c3aed",
      "enabled": true
    }
  ]
}
```

> 页面文本风格约定：前端网页主要给剧组同学日常查看，标题与文案保持直观实用，避免堆砌内部技术术语。

---

## 四、媒体体积与公开隐私红线

1. **图片压缩规范**：上传到 `production/` 的布景照片与平面图必须压缩为 **WebP 或 JPG**，长边 `≤ 1600px`，单图 `< 300 KB`，新增图片总体积控制在 **50 MB** 以内（当前音频池占 34.08 MB，GitHub Pages 软上限 1 GB）。
2. **严禁直传视频进 Git**：GitHub 单文件硬上限为 100 MB。严禁将 `.mp4`、`.mov` 等视频文件提交入库。剪辑中间结果与测试视频一律上传 Google Drive `剪辑视频测试验证`（`1OdOFqUa7gCwDFcmM4bNwigVpqhkHp6xa`），网页内仅放版本号、修改说明与 Drive 跳转链接。
3. **公开仓库隐私底线**：本仓库为 **Public**，任何人可通过公网访问。严禁上传：
   - 民宿具体街道门牌号、导航定位截图或门锁密码；
   - 房东或剧组人员的真实姓名、手机号、证件号、微信二维码等个人隐私信息；
   - 未打码的敏感私人空间照片；
   - 任何 `.env`、API Key、Token 或本地凭证。
4. **音频播放兼容性提示**：如扩展页面内嵌音频，请采用单页共享 1 个 `<audio id="mainPlayer" preload="metadata">` 控件 + 无 `ID3v2` 头的标准 MPEG MP3，勿在同页放置多个 `preload="none"` 标签（手机浏览器会显示 `0:00` 无法播放）。
