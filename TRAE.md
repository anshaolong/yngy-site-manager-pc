# 云南钢友工作台 — 项目提示（TRAE.md）

> 本文件是给在本项目上工作的 AI 助手看的「项目记忆」。
> 接手本项目前请通读一遍：里面记录了已经拍板的决策、约定和踩过的坑，
> **不要重新讨论、不要推翻、不要重复实现已否决的方案。**

---

## 1. 项目身份与目标

- **产品名**：云南钢友工作台
- **包名 / identifier**：`yngy-site-manager-pc`
- **版本**：`0.1.0`（同时写在 `package.json` 和 `src-tauri/tauri.conf.json` 的 `version`）
- **定位**：公司内部「网站导航启动器」桌面应用 —— 首页按分类展示常用工作网站，点击在应用**内嵌窗口**打开，网站列表可在应用内自行维护。
- **目标平台**：Windows + macOS
- **代码仓库**：`https://github.com/anshaolong/yngy-site-manager-pc.git`，默认分支 `main`

---

## 2. 已确认的技术决策（不要再改 / 不要再问）

1. **桌面框架**：Tauri 2（Rust 核心 + 系统 WebView），不是 Electron。
2. **打开网站方式**：在应用内用 `WebviewWindow` 开新窗口打开（内嵌），**不走外部浏览器**。
3. **网站列表可在应用内编辑**（增删改、排序），无需改代码或重启。
4. **目标平台 Windows + macOS**。
5. **首页 UI 走 WeTab 风格**（仿 https://web.wetab.link/ ）：深色壁纸背景 + 左侧分类导航 + 顶部搜索胶囊 + 大圆角图标磁贴网格。已定型，改动须保持该视觉语言。
6. **自动更新**：已集成 `tauri-plugin-updater`，更新源走用户公司服务器的静态 HTTP（**非 HTTPS**，已显式开启 `dangerousInsecureTransportProtocol: true`）。
7. **不支持 Flash**：系统 WebView（WebView2 / WKWebView）没有 Flash 插件，已明确**不做** Flash 打印相关功能。需要 Flash 的站点请用户用外部浏览器，本应用不处理。

---

## 3. 技术栈与环境

| 层 | 技术 |
|---|---|
| 前端 | Vue 3（`<script setup>`）+ TypeScript + Vite |
| 桌面 | Tauri 2（Rust 2024 edition） |
| 状态/存储 | 网站数据 → Rust 写本地 `websites.json`；偏好设置 → WebView `localStorage` |
| 图标 | Iconify（在线按需加载）+ 文字图标 + favicon 回退 |
| 窗口记忆 | `tauri-plugin-window-state` |
| 打开外部链接 | `tauri-plugin-opener` |
| 进程重启（更新后） | `tauri-plugin-process` |
| 自动更新 | `tauri-plugin-updater` |

**环境要求**：
- Node.js 18+
- Rust（rustup 安装，Windows 选 MSVC 工具链，需装 MSVC Build Tools 提供 `link.exe`）
- macOS：`xcode-select --install`

**常用脚本**（`package.json`）：
```bash
npm run dev        # 仅前端，浏览器调试（vite，端口 1420）
npm run build      # vue-tsc --noEmit && vite build（必须过类型检查）
npm run tauri dev  # 桌面开发模式
npm run tauri build # 打包
```

---

## 4. 架构与文件地图

```
yngy-site-manager-pc/
├── src/                          # Vue 前端（所有界面逻辑在这里）
│   ├── main.ts                   # 入口
│   ├── App.vue                   # 根组件：加载 sites/settings、错误条、更新条、挂 HomeView + 弹窗
│   ├── api.ts                    # Site 接口 + 数据读写 + 内嵌窗口打开（Tauri/浏览器双模式）
│   ├── settings.ts               # Settings 接口 + localStorage 读写（key: workbench-settings）
│   ├── categories.ts             # Category 接口 + 预设分类图标 + 按名称猜图标
│   ├── icons.ts                  # Iconify 加载/搜索 + 文字图标解析 + 颜色哈希
│   ├── updater.ts                # 检查/安装更新（调 Rust 命令）
│   ├── views/
│   │   └── HomeView.vue          # 首页：分类导航 + 搜索 + 磁贴网格 + 滚动/拖拽
│   ├── components/
│   │   ├── SettingsModal.vue     # 设置弹窗（6 个 Tab，含网站/分类管理）
│   │   ├── SiteManager.vue       # 网站列表 CRUD + 排序（嵌在设置弹窗里）
│   │   ├── SiteFormModal.vue     # 新增/编辑网站表单（带实时预览、文字/Iconify 图标）
│   │   ├── SiteCard.vue          # 单个网站磁贴
│   │   ├── SiteIcon.vue          # 网站图标渲染（Iconify / 文字 / favicon 回退）
│   │   └── CategoryIcon.vue      # 分类图标渲染
│   └── assets/
│       ├── main.css              # 全部样式（深色玻璃主题 + CSS 变量）
│       └── wallpaper.jpg         # 首页壁纸（水印已去除）
├── src-tauri/
│   ├── src/
│   │   ├── lib.rs                # Rust 命令：get_sites / save_sites / check_update / install_update
│   │   └── main.rs
│   ├── capabilities/default.json # 权限声明
│   ├── keys/                     # 更新签名密钥（已 .gitignore，勿提交）
│   ├── Cargo.toml
│   └── tauri.conf.json           # 应用配置：窗口、签名公钥、更新插件
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
├── README.md                     # 面向用户的说明（可能略滞后，以代码为准）
├── docs/PRD-v1.0.docx            # 产品需求文档
└── .github/workflows/release.yml # tag 触发的 win+mac 矩阵构建
```

> 注意：`README.md` 的「目录结构」里写了 `views/ManageView.vue`，**该文件已不存在**。网站管理已并入 `SettingsModal` 的「网站管理」Tab，由 `SiteManager.vue` 组件承载。以本文件和实际代码为准。

---

## 5. 数据模型

### Site（网站）
前后端字段一致，Rust 端用 `#[serde(rename_all = "camelCase")]`，`description` / `icon` 带 `#[serde(default)]` 以兼容旧数据。

```ts
interface Site {
  id: string;          // newId() 生成：时间戳36进制 + 6位随机
  name: string;        // 显示名
  url: string;         // 完整地址
  category: string;    // 分类名（与分类配置的 name 对应，不是 id）
  description: string; // 描述
  icon: string;        // "" | "iconify:集合:名"（实际存 "集合:名"） | "letter:字|#颜色"
}
```

### Settings（偏好，存 localStorage）
- **localStorage key**：`workbench-settings`

```ts
interface Settings {
  showNames: boolean;       // 磁贴是否显示名称
  showSearch: boolean;      // 是否显示搜索框
  showAddTile: boolean;     // 网格末尾是否显示「+」添加磁贴
  tileSize: "sm" | "md" | "lg";
  overlay: "light" | "mid" | "dark";  // 壁纸遮罩深浅
  navPosition: "left" | "right" | "top" | "bottom";  // 分类导航位置
  updateUrl: string;        // latest.json 地址
  categories: Category[];   // 分类配置
}
```

### Category（分类）
```ts
interface Category {
  id: string;
  name: string;   // 与 Site.category 对应
  icon: string;   // 分类图标 key（见 categories.ts 的 CATEGORY_ICONS）
}
```

---

## 6. 存储与运行时双模式

代码通过 `"__TAURI_INTERNALS__" in window` 判断是否在 Tauri 环境（`api.ts` 的 `isTauri`）。

| | Tauri 桌面模式 | 纯浏览器调试模式（`npm run dev`） |
|---|---|---|
| 网站数据 | Rust 读写 `websites.json` | `localStorage` key `company-sites` |
| 打开网站 | 新建 `WebviewWindow` | `window.open(url, "_blank")` |
| 检查更新 | 可用 | 不可用（抛错提示） |
| 设置 | `localStorage`（同） | `localStorage`（同） |

**网站数据文件位置**（`app_data_dir`）：
- Windows：`%APPDATA%\yngy-site-manager-pc\websites.json`
- macOS：`~/Library/Application Support/yngy-site-manager-pc/websites.json`

首次启动若文件不存在，自动写入 6 条示例站点（OA / 邮箱 / CRM / ERP / 项目管理 / 知识文档，域名都是 example.com）。

分类配置首次启动时从现有 site 的 `category` 字段去重播种（`App.vue` 的 `seedCategories`）。

---

## 7. UI / UX 约定（WeTab 风格，已定型）

- **背景**：深色壁纸 `src/assets/wallpaper.jpg` + 可配遮罩层（`overlay-light/mid/dark`，在 `App.vue` 根 div 加 class）。
- **分类导航**：默认左侧竖排；可在设置里切到 左 / 右 / 上 / 下。
  - 左/右时：透明背景、无边框、图标容器用毛玻璃；在右侧时图标靠右。
  - 上/下时：横向排列，鼠标滚轮转横向滚动。
  - 列表最多 ~10 项（约 500px），超出可滚动：隐藏滚动条 + 两端渐变遮罩，支持滚轮 + 拖拽滚动。
- **顶部搜索**：居中圆角胶囊，输入实时过滤站点。
- **磁贴网格**：大圆角图标在上、名称在下；图标尺寸 sm/md/lg 可配。
- **「+」添加磁贴**：虚线框，位于网格末尾（受 `showAddTile` 控制）。
- **设置按钮**：固定在**左下角**，与分类导航位置无关。
- **全局滚动条**：6px 细圆角、半透明滑块（统一样式在 `main.css`）。
- **错误 / 更新条**：`App.vue` 顶部 `error-bar` / `update-bar`。
- 所有样式集中在 `src/assets/main.css`，用 CSS 变量管理主题色；改样式先看这里。

---

## 8. 设置弹窗（6 个 Tab，结构勿随意增删）

`SettingsModal.vue`，Tab 顺序与 key（`SettingsTab` 类型）：

1. **常规设置**（general）：显示图标名称 / 显示搜索 / 显示添加磁贴（开关）
2. **网站管理**（sites）：列表 + 上移/下移排序 + 编辑 + 删除（需确认）+ 新增；改动即时保存
3. **分类管理**（categories）：新增 / 重命名 / 排序 / 删除 / 换图标；删除前校验该分类下无站点；重命名同步更新所有该分类下站点的 `category` 字段（`App.vue` 的 `renameCategory`）
4. **外观**（appearance）：导航位置、图标尺寸、背景遮罩
5. **更新**（update）：当前版本（读真实版本 `getVersion`）、更新地址配置、手动检查、立即更新
6. **关于**（about）：应用名、版本、技术栈、数据存储说明

---

## 9. 图标系统

每个站点 / 分类的图标有三种来源，按优先级：

1. **Iconify 图标**：`icon` 字段存 `"集合:名"`（如 `mdi:home`、`lucide:rocket`），命中正则 `/^[a-z0-9-]+:[a-z0-9-]+$/i`。从 `https://api.iconify.design` 按需拉取 SVG，缓存到 `localStorage`（key 前缀 `icon-svg:`）和内存。表单里可搜索或手填。
2. **文字图标**：`icon` 字段存 `"letter:字|#颜色"`（如 `letter:OA|#2f6bff`），取前 2 个字符，颜色可空。
3. **回退**：站点 favicon（`origin/favicon.ico`）→ 仍失败则用名称首字母 + 按名称哈希自动选色（`colorForName`，8 色 `ICON_COLORS` 轮询）。

分类图标另用 `categories.ts` 的 `CATEGORY_ICONS`（11 个内置 SVG path），按名称正则 `iconForName` 自动匹配。

---

## 10. 自动更新机制

- 插件：`tauri-plugin-updater`，已在 `lib.rs` 注册，Rust 命令 `check_update` / `install_update`。
- **公钥**写死在 `src-tauri/tauri.conf.json` 的 `plugins.updater.pubkey`，与私钥配对。
- **更新源**：用户公司服务器静态托管 `latest.json` + 更新包；因是 HTTP，配置了 `"dangerousInsecureTransportProtocol": true`。
- **地址来源**：用户在「设置 → 更新」里填 `latest.json` 地址，存 `settings.updateUrl`。想免填可在打包前改 `src/settings.ts` 的 `DEFAULT_UPDATE_URL` 为固定地址（当前为空字符串）。
- **触发**：应用启动时静默检查（`App.vue` 的 `autoCheck`，失败不打扰）；也可在设置里手动检查；发现新版本首页顶部出更新条，点「立即更新」下载安装并自动重启（`plugin-process` 的 `relaunch`）。
- `latest.json` 需手写（本地构建不会自动生成），服务器要设 `Cache-Control: no-store`、允许匿名 GET、不需要 CORS。
- **限制**：macOS 未做 Apple 代码签名，自动更新会失败；Windows 未签名会有 SmartScreen 警告，但更新可用。

---

## 11. 构建、打包与发布

```bash
# 开发
npm install
npm run tauri dev

# 打包（见下节，先设签名私钥环境变量）
npm run tauri build
```

产物在 `src-tauri/target/release/bundle/`：
- Windows：`.msi` / `.exe` 安装包 + 更新包 `*.nsis.zip` + `.sig`
- macOS：`.dmg`（需在 Mac 上构建）+ 更新包 `*.app.tar.gz` + `.sig`

发布新版本：
1. 同时改 `package.json` 与 `src-tauri/tauri.conf.json` 的 `version`
2. 构建
3. 上传更新包和手写的 `latest.json` 到服务器
4. `latest.json` 里 `signature` 填对应 `.sig` 文件完整内容
5. `.github/workflows/release.yml` 支持打 tag 触发 win+mac 矩阵构建（CI 会自动生成 latest.json；本地构建则需手写）

---

## 12. 签名密钥（重要，别丢）

- **私钥文件**：`src-tauri/keys/updater.key`（**无密码**）。已加入 `.gitignore`，**永远不要提交**。
- 私钥已由用户下载到本地，**必须自行备份**。沙箱销毁后旧密钥不可恢复，丢了就得重新生成一对、更新 `tauri.conf.json` 的公钥、并让所有已装客户端重装。
- 构建前设置环境变量（私钥路径或内容均可）：
  - Windows PowerShell：`$env:TAURI_SIGNING_PRIVATE_KEY = "src-tauri\keys\updater.key"`（密码环境变量设空或不设）
  - macOS/Linux：`export TAURI_SIGNING_PRIVATE_KEY=src-tauri/keys/updater.key`
- `.gitignore` 已排除 `src-tauri/keys/` 和 `*.key`，确认新机器 clone 后没有私钥，需手动放入。

---

## 13. 明确不做的事（Non-goals）

- **Flash 支持 / Flash 打印**：不做。系统 WebView 无 Flash 插件，已确认放弃。
- **Apple 代码签名 / 公证**：暂不做（需付费开发者账号）。macOS 分发走未签名 dmg，用户在「系统设置 → 隐私与安全性」手动允许。
- **不在本应用内打开需 Flash 的站点**：用户自行用外部浏览器。
- 不要引入 UI 组件库（Element Plus 等）：当前用原生 + `main.css` 自绘，保持轻量与风格统一。
- 不要引入状态管理库（Pinia 等）：当前用 Vue `ref` + 组件 props/events 足够。

---

## 14. 常见坑与排查

1. **`cargo metadata: program not found` / `cargo: command not found`**
   Rust 装了但当前终端 PATH 没刷新。**完全关闭并重开终端**，或临时 `$env:Path += ";$env:USERPROFILE\.cargo\bin"`。Windows 还需 MSVC Build Tools（`link.exe`）。

2. **改了前端代码但打包后还是旧界面**
   `npm run tauri build` 会先跑 `npm run build`（`vue-tsc --noEmit && vite build`），产物输出到 `dist/` 再被 Tauri 打包。确认 `vue-tsc` 类型检查通过（任一类型错误都会让 build 失败、沿用旧 dist）。见 `src-tauri/tauri.conf.json` 的 `frontendDist: "../dist"` 与 `beforeBuildCommand`。

3. **`npm run build` 类型检查报错**
   先修 TS 错误再构建；`vue-tsc --noEmit` 是硬门槛。

4. **Trae 预览端口「Service Unavailable」缓存**
   被 kill 的端口会卡在 Trae 预览层。换一个从未用过的端口跑 `vite preview`。

5. **GitHub clone / push 网络问题（Windows）**
   - TLS 握手失败：`git config --global http.sslBackend openssl` 或配代理。
   - 凭证报错 `credential-manager-core is not a git command`：`git config --global credential.helper manager`。
   - 用 token 推送时直接把 token 嵌进 URL：`git push https://<token>@github.com/anshaolong/yngy-site-manager-pc.git main`。

6. **更新不生效 / 检查失败**
   - 确认 `settings.updateUrl` 是完整可访问的 `latest.json` 地址。
   - 确认服务器允许匿名 GET 且 `latest.json` 不被缓存（`Cache-Control: no-store`）。
   - 确认 `latest.json` 里的版本号高于当前版本、`signature` 与 `.sig` 内容一致、`pubkey` 与私钥配对。

7. **壁纸水印**
   `wallpaper.jpg` 的水印已用 PIL 去除（采样干净区域均值色 + 圆角矩形高斯模糊遮罩）。换壁纸时注意别再带水印。

---

## 15. Git 与协作

- 远程：`origin` → `https://github.com/anshaolong/yngy-site-manager-pc.git`，分支 `main`。
- 最新提交：`c2eedc3`（更新签名公钥 + 补充 PRD 文档 + `.gitignore` 排除 `*.key`）。
- 提交前确认：私钥文件没被 add（`git status` 不应出现 `src-tauri/keys/` 或 `*.key`）。
- 用户在 Windows 本地开发，clone 后先 `npm install`，再按第 3 节配置 Rust 环境。

---

## 16. 修改代码时的注意事项

- **用户用中文沟通**，回复用中文，简洁、给可执行步骤；大改动先确认。
- 改 UI 时**保持 WeTab 视觉风格**和 6-Tab 设置结构，不要随意重构。
- 改数据字段时：前端 `api.ts` 的 `Site` 接口、Rust `lib.rs` 的 `Site` 结构体、以及 `settings.ts` 的 `Settings` 要同步；Rust 端新字段务必加 `#[serde(default)]` 兼容旧 `websites.json`。
- 新增 Tauri 命令要：在 `lib.rs` 加 `#[tauri::command]` + 注册进 `invoke_handler`，并在 `capabilities/default.json` 加对应权限（如 `core:default` 等）。
- 新增窗口/权限时同步更新 `src-tauri/capabilities/default.json`。
- 改样式优先改 `src/assets/main.css` 的 CSS 变量，避免散落内联样式。
- `npm run build` 必须通过再提交（CI / 打包会跑）。
- 不要创建未被要求的文档或脚手架文件；用户要的是可运行的最小改动。
