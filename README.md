<div align="center">
  <img src="lib/assets/default-background.jpg" width="360" alt="dsh-boot-suite 聊天壁纸默认底图">
  <h1>dsh-boot-suite · 分叉版</h1>
  <p><strong>六幕开机动画 + 聊天壁纸，只改了「纱」的透明度</strong></p>
  <p><code>v2.16.19-fork</code> · 基于上游 <code>v2.16.18</code> · <code>DSH Web Bundle</code> · <code>MIT</code></p>
</div>

> ### 📌 Fork of [LeeRolling/dsh-boot-suite](https://github.com/LeeRolling/dsh-boot-suite)
>
> 本仓库是 **[@LeeRolling](https://github.com/LeeRolling)（沈宏宏）** 的
> [`dsh-boot-suite`](https://github.com/LeeRolling/dsh-boot-suite) 的**分叉**，不是原创项目，也不是上游的官方分支。
>
> **唯一目的**：把聊天壁纸「纱」层的透明度调到接近 DSH 原生底色，让侧边栏 / 主聊天区 / 输入框三块的遮挡感一致，
> 而不是上游那样「左边接近原生、中间到右边很透」。除此之外**没有改动任何功能**。
>
> 上游的**名字、代码、模板、素材、文档与发布流程**全部保留原样归原作者；本分叉只对下面表格里列出的常量负责。

---

## 这个分叉改了什么

上游的水印「纱」是一层带渐变的白/黑蒙版：A 端（靠侧栏）浓、B 端（靠主区域）淡，于是同一屏里两块区域的底色不一样。本分叉把两端推平到同一个浓度，并把浓度提到接近 DSH 原生聊天底色。

基线：**上游 `v2.16.18`（最新 Release）** → 本分叉 `2.16.19`。

### 默认值（`lib/host-wallpaper.js` 的 `DEFAULTS`）

| 字段 | 上游值 | 本分叉值 | 位置（本分叉文件:行） |
|---|---|---|---|
| `veilLightA` | `rgba(253,250,254,.80)` | `rgba(255,255,255,.97)` | `lib/host-wallpaper.js:65` |
| `veilLightB` | `rgba(250,247,253,.68)` | `rgba(255,255,255,.97)` | `lib/host-wallpaper.js:66` |
| `veilDarkA` | `rgba(8,10,16,.74)` | `rgba(21,21,23,.96)` | `lib/host-wallpaper.js:74` |
| `veilDarkB` | `rgba(6,8,14,.62)` | `rgba(21,21,23,.96)` | `lib/host-wallpaper.js:75` |
| `sidebarLight` | `rgba(255,255,255,.78)` | `rgba(255,255,255,.80)` | `lib/host-wallpaper.js:67` |
| `sidebarDark` | `rgba(22,24,32,.74)` | **未改**（同上游） | `lib/host-wallpaper.js:76` |
| `fallbackLight` | `#f7f1f8` | `#ffffff` | `lib/host-wallpaper.js:68` |
| `fallbackDark` | `#0b0d12` | `#151517` | `lib/host-wallpaper.js:77` |

### 客户端配合（`lib/client.js`）

| 位置 | 上游 | 本分叉 |
|---|---|---|
| 面板底色（`.dsh-cw-panel-light` / `-dark`） | `rgba(8,11,18,.72)` / `rgba(248,250,253,.93)` | 两者都 `transparent !important`（行 2778-2779） |
| 纱浓度兜底 `veil` | `{ light: 0.80, dark: 0.74 }` | `{ light: 0.97, dark: 0.96 }`（行 3337） |
| 四个 fallback 常量 | 与上游 DEFAULTS 同值 | `rgba(255,255,255,.97)`×2 / `rgba(21,21,23,.96)`×2（行 3340-3343） |
| 滑块强度基准 `BASE` | `{ a: 0.80, b: 0.68 }` / `{ a: 0.74, b: 0.62 }` | `{ a: 0.97, b: 0.97 }` / `{ a: 0.96, b: 0.96 }`（行 3586） |
| 侧栏填充 | — | `--dsw-specific-sidebar-fill: transparent !important`（行 2673/2677，与上游一致，仅作说明） |

### 为什么是这两个数

| 项 | 目标 | 选值 | 实测 |
|---|---|---|---|
| 浅色 | DSH 原生聊天底 `#FFFFFF` | `rgba(255,255,255,.97)` | 默认壁纸合成后 `rgb(248,249,249)`，与原生 `#FFFFFF` 的 **ΔE00 ≈ 1.3**（肉眼不可分） |
| 深色 | 原生深色底 `#151517` | `rgba(21,21,23,.96)` | 合成 `rgb(22,22,25)`，**ΔE00 ≈ 0.9** |
| 旧上游浅色 `.80` | — | — | 合成 `rgb(209,209,217)`，**ΔE00 ≈ 10.5**，明显发灰发紫 |
| 旧上游深色 `.74` | — | — | 合成 `rgb(15,19,30)`，**ΔE00 ≈ 5.7**，偏蓝 |

滑块的语义也随之改变：**100% = 完全盖住壁纸（纯原生色）**，0% = 壁纸全透。两端推平后，「A 端 / B 端」两个滑块调的是同一层纱的两侧，默认相等，所以默认状态下整屏是一个颜色。

> 一句话：**上游让壁纸透出来，本分叉让界面先像原生、壁纸只在需要时透。**

---

## 与上游的关系

| | |
|---|---|
| 上游仓库 | <https://github.com/LeeRolling/dsh-boot-suite> |
| 上游作者 | [@LeeRolling](https://github.com/LeeRolling)（沈宏宏） |
| 上游最新 Release | [`v2.16.18`](https://github.com/LeeRolling/dsh-boot-suite/releases) |
| 本分叉基线 | `v2.16.18` |
| 上游许可 | MIT（见上游 [LICENSE](https://github.com/LeeRolling/dsh-boot-suite/blob/main/LICENSE)，版权行 `Copyright (c) 2026 沈宏宏` 在本仓库原样保留） |
| 差异范围 | 仅上表列出的常量与两处客户端默认值，**无新增功能、无删除功能** |

### 上游更新后怎么合并

本分叉不跟踪上游的自动同步，手动合并：

```bash
git remote add upstream https://github.com/LeeRolling/dsh-boot-suite.git
git fetch upstream
git merge upstream/main
```

冲突几乎只会出现在三个地方，按「保留本分叉的数值」处理即可：

1. `lib/host-wallpaper.js` 的 `DEFAULTS` —— 保留 `.97 / .96 / #ffffff / #151517`；
2. `lib/client.js` 的三个位置 —— `PANEL_LIGHT/PANEL_DARK` 的 `transparent`、`veil` 兜底、滑块 `BASE`；
3. `test/smoke-wallpaper-client.mjs` —— 上游若断言面板底色为具体 rgba，改成 `transparent !important`。

> 上游若把「纱」的机制整体重做（字段名变了），本分叉的补丁就失效了：那种情况下以「合成色 ≈ 原生底色」为准重新取 α，而不是硬套 `.97/.96`。

---

## 它是什么（上游功能，未改动）

DeepSeek Harness（DSH）冷启动时先播一场开机动画，播完进聊天，落在你自己设的底图上：

```text
黑幕 DeepSeek 标识 → 过曝洗白 → 暖白「技术档案」底板
  → 五步交互式访问授权 → 色散故障揭幕 → 聊天壁纸
```

- **不是视频文件，是代码动画**：DOM + CSS 动画 + WebAudio 现场绘制，没有图片序列帧。
- **两个半侧互相独立**：动画坏了不影响壁纸，壁纸坏了不影响进聊天。
- **可换成模板**：v2.2.0 起分幕是数据，可换成 1~24 幕的模板（仓库自带 23 套）。
- 可调项包括身份名称 / 编号 / 权限等级 / 配色 / 速度 / 音色 / 语速 / 每处文案，以及壁纸的默认或自选底图、循环视频、纱浓度、横幅文字。

| | 开机动画 | 聊天壁纸 |
|---|---|---|
| 入口 | 设置页 →「启动动画」 | 设置页 →「聊天背景」 |
| 内容 | 六幕序列、逐字打出的英文副标题、环形准星、色散故障 | 静态底图 / 大字横幅 / 循环视频 |
| 素材 | 5 句真声台词 + 终幕欢迎语 + 2 个界面音效 | 插件自带默认底图 + 你自己的图片 |
| 本分叉改动 | 无 | **纱的浓度与两端一致性**（见上表） |

## 目录结构

```text
dsh-boot-suite/
  package.json            # bundle 元数据（name 仍为 dsh-boot-suite）
  cordis.patch.yml        # Host 注入行
  lib/
    index.js              # 入口，串起两个半侧
    host-startup.js       # 开机动画（宿主半）
    host-wallpaper.js     # 聊天壁纸（宿主半）← 本分叉改这里
    splash.js             # 开机动画（浏览器半）
    splash.css
    client.js             # 设置页两个面板（浏览器半）← 本分叉也改这里
    assets/               # 默认底图、音效、语音
  locale/                 # 中英文标题
  preview/index.html      # 动画预览页（不装插件也能看）
  templates/              # 23 套分幕模板
  test/                   # smoke 测试
  tools/                  # 安装器、编辑器、诊断、打包脚本
  安装.cmd / 打开预览.cmd
  README.md  README.en.md  CHANGELOG.md  INSTALL.md  DESKTOP.md  LICENSE
```

## 安装

> 装完**重启 DSH** 生效（桌面端是完全退出客户端，含托盘；`dsh web` 是重启命令）。

### 桌面端：设置页安装（推荐）

1. 下载本仓库（Code → Download ZIP）或 `git clone`；
2. **完全退出** DeepSeek Harness（任务管理器里确认没有 `DeepSeek Harness` 进程）；
3. 打开 DSH → **设置 → 插件 → 添加插件 → 安装本地目录**，选中仓库根目录（含 `package.json` 的那一层）；
4. 在插件列表启用 → 重新打开客户端。

较新版本的 `dsh plugin` 命令行**按设计拒绝**碰 `desktop` profile（`profile "desktop" is managed exclusively by the Electron application`），所以桌面端请走界面，不要用 `--profile desktop`。

### 双击 `安装.cmd`

仓库根目录的 `安装.cmd` 会自己找到 DSH 命令行、找到已初始化的 profile、卸掉同名旧插件、以 `link:` 方式装好并修正 `bundles` 列表，最后自检。只想看它要做什么：`powershell -File tools\install.ps1 -CheckOnly`。

### 命令行（`dsh web`）

```powershell
# 软链：改源码立即生效，但目录不能移动
dsh plugin --profile web add link:D:\你的路径\dsh-boot-suite

# 拷贝：目录可移动，但改了源码要重新装
dsh plugin --profile web add file:D:\你的路径\dsh-boot-suite
```

### 从 GitHub 安装

```powershell
dsh plugin --profile web add github:anonRTtty/dsh-boot-suite
```

> 仓库地址：`https://github.com/anonRTtty/dsh-boot-suite`。`github:` 装的是**仓库当前状态**，不跟随 Release。
> ⚠️ 上游的 `install-online.ps1` 一行安装**指向的是上游仓库**，用它装会装成上游版（没有本分叉的透明度修改）——想要分叉的行为，请从**本仓库**安装。

### 从上游换过来

```powershell
dsh plugin --profile web remove dsh-boot-suite
dsh plugin --profile web add link:D:\你的路径\dsh-boot-suite
```

桌面上两个都叫 `dsh-boot-suite`，**同一 profile 不能并存**，必须先卸上游。

## 使用

装好后 DSH 设置页多出两个面板：

- **启动动画**：六幕序列、模板选择、身份/配色/速度/音色等 34 项；
- **聊天背景**：底图（自带 / 自选 / 循环视频）、纱浓度与模糊、横幅文字。

本分叉的差别只有一处观感：**聊天区整屏底色一致**。如果你把壁纸换成了自己想看的图，觉得遮得太严实，把「纱」滑块往下拉——现在 100% 是纯原生色，80% 左右还能看见壁纸的轮廓。

预览不装插件也能看：双击 `打开预览.cmd`，或直接打开 `preview/index.html`。

## 验证

- 设置页能看到「启动动画」「聊天背景」两个面板 → 插件被 profile 收下；
- 浅色主题下聊天区底色接近纯白、深色主题接近 `#151517` → 本分叉的改动生效；
- 打开面板把「纱」拉到 0% → 壁纸全透；拉到 100% → 纯色。两端行为一致说明补丁完整。

> 升级/装错 profile 的排查：`dsh --profile web --dump-config` 里能否看到 `dsh-boot-suite`，以及 `%USERPROFILE%\.dsh\profiles\<profile>\package.json` 的 `dsh.profile.bundles`。

## 常见问题

- **装完没变化**：九成是装成了上游版（例如用了上游的 `install-online.ps1`），或者装进了 `web` profile 却用桌面端在看。按「安装」一节从**本仓库**装到桌面端，并完全退出重开。
- **和上游同时装了**：两个包同名，只会生效一个；先 `remove` 再装。
- **改了源码没生效**：`link:` 安装的改动要**重启宿主**（壁纸是宿主半渲染的 CSS，不是热更新）；`file:` 安装的改动根本不会同步，要重装。
- **想要上游原样**：直接去 [上游仓库](https://github.com/LeeRolling/dsh-boot-suite) 装，或者把上表的值改回去。
- **面板里纱的百分比和以前不一样了**：滑块基准从 `.80/.68`（浅）`.74/.62`（深）改成了 `.97/.97`、`.96/.96`，所以同一个百分数对应的实际浓度比以前高——这是本分叉的预期行为。

## 已知限制

- 只处理**聊天壁纸的纱层**，开机动画、模板、音效等完全沿用上游，上游的问题请报给上游。
- 数值是针对 DSH 当前的原生配色（浅色 `#FFFFFF`、深色 `#151517`）取的；DSH 若改了原生底色，需要重新取样。
- 本分叉不对上游的后续版本做自动同步承诺。

## 开发与维护

- 改宿主半（`lib/host-*.js`）→ 重启 DSH；改浏览器半（`lib/*.js`、`lib/splash.css`）→ 硬刷新页面。
- 测试：`npm test`（跑 `test/` 下的 smoke 脚本；本分叉已把面板底色的断言改成 `transparent !important`）。
- 改完记得同步 `lib/index.ts` 之类的 TS 源（若上游提供）与 `CHANGELOG.md`。

## 致谢

- **[LeeRolling](https://github.com/LeeRolling)（沈宏宏）**：上游 [`dsh-boot-suite`](https://github.com/LeeRolling/dsh-boot-suite) 的作者。六幕开机动画、聊天壁纸、23 套模板、安装器、文档与全部素材都出自上游；本仓库只是在他的作品上改了两组数字。
- **DSH 社区**：模板与使用反馈来自上游仓库的 issues / PR。
- 本分叉的透明度取值参考了 DSH 原生设计变量（浅色 `bluish-00 #FFFFFF`、深色 `bluish-950 #151517`）与 CIEDE2000 色差计算。

## 素材与许可

| 内容 | 许可 |
|---|---|
| 上游与本分叉的**代码** | MIT，版权归原作者（`Copyright (c) 2026 沈宏宏`），本分叉的修改同样以 MIT 发布 |
| `lib/assets/` 下的底图、音效、语音 | 随上游插件分发，**不在 MIT 覆盖范围内**，版权归原作者 |
| `templates/` 下的模板与预览图 | 随上游分发，版权归原作者 |
| 插件名称 `dsh-boot-suite` | 归上游作者；本分叉沿用包名以保持可替换性，不代表官方 |

> 需要商用或再分发素材，请找上游作者确认；不要仅依据代码的 MIT 许可使用素材。

## 许可证

MIT，详见 [LICENSE](LICENSE)。版权行保留上游原作者 `Copyright (c) 2026 沈宏宏`，本分叉的修改在同一许可下发布。

<div align="center">
  <sub>Fork of LeeRolling/dsh-boot-suite · 只把「纱」推平了。</sub>
</div>