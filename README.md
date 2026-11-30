# Game · 脚本与插件合集 / Scripts & Plugins

收录篡改猴（Tampermonkey）用户脚本与 DeepSeek Harness（DSH）插件。各项目独立使用，安装方式见下方导航与说明。

A collection of Tampermonkey userscripts and DeepSeek Harness (DSH) plugins. Each project can be installed independently; see the project links and installation notes below.

## 项目导航 / Projects

| 项目 / Project | 简介 / Description | 入口 / Entry |
| --- | --- | --- |
| Aero ABC · 玻璃花园播放器 / Glass Garden Player | 网页悬浮音乐播放器，支持 ABC 乐谱、MIDI 和本机音频。 / A floating in-page player for ABC notation, MIDI and local audio. | [安装包 / Installation archive](tampermonkey_篡改猴脚本/Aero-ABC-安装包.zip) |
| 产物收敛 / Permission Converge | 为 DSH 增加保留审批通道的全盘文件访问权限预设。 / Adds a DSH preset with full file access and the approval channel kept open. | [插件说明 / Plugin README](plugins_插件/deepseek-harness-permission-converge_产物收敛/README.md) |

## 目录结构 / Repository layout

```text
Game/
├── README.md
├── LICENSE
├── tampermonkey_篡改猴脚本/
│   └── Aero-ABC-安装包.zip
└── plugins_插件/
    └── deepseek-harness-permission-converge_产物收敛/
        ├── README.md
        ├── package.json
        ├── cordis.patch.yml
        ├── icon.svg
        └── locale/
            ├── en.json
            └── zh.json
```

项目目录采用“英文标识_中文名称”。插件内部的 `locale` 是包配置引用的资源目录，保留原名；包名、入口文件与压缩包内容保持不变。

Project directories use `English-identifier_中文名称`. The plugin's internal `locale` directory keeps its existing name because the package configuration references it. The package name, entry files and archive contents are unchanged.

## 篡改猴脚本 / Tampermonkey userscripts

### Aero ABC · 玻璃花园播放器 / Glass Garden Player

当前仓库提供 **1.2.2** 安装包，包含：

The repository contains the **1.2.2** installation archive with:

- `Aero-ABC.user.js`：用户脚本 / userscript
- `使用说明.md`：详细安装、操作与限制说明 / installation, controls and limitations
- `验证记录.md`：随包附带的验证记录 / bundled verification notes
- `abcjs-LICENSE.txt` 与 `MusyngKite-LICENSE.txt`：第三方许可 / third-party licenses

**安装 / Installation**

1. 下载并解压 [Aero ABC 安装包](tampermonkey_篡改猴脚本/Aero-ABC-安装包.zip)。 / Download and extract the [Aero ABC archive](tampermonkey_篡改猴脚本/Aero-ABC-安装包.zip).
2. 在已安装篡改猴的浏览器中选择“添加新脚本”，以 `Aero-ABC.user.js` 的全部内容替换示例代码并保存。 / In a browser with Tampermonkey installed, create a new script, replace the example code with the full contents of `Aero-ABC.user.js`, and save.
3. 刷新普通 HTTP / HTTPS 网页，点击悬浮音乐按钮展开播放器。 / Reload an ordinary HTTP / HTTPS page and click the floating music button to open the player.

升级时替换已有脚本，避免重复安装。完整功能、音色下载与缓存、浏览器支持和内存占用说明，以压缩包内的 `使用说明.md` 为准。

To upgrade, replace the existing script instead of installing a duplicate. See `使用说明.md` inside the archive for full details about features, soundfont downloads and caching, browser support and memory usage.

**主要功能与限制 / Features and limitations**

- 支持 ABC 输入与乐谱显示、标准 MIDI 0/1 和浏览器支持的本机音频；可导入本机目录并按来源分组。 / Supports ABC input and notation, standard MIDI 0/1 and browser-supported local audio, with folder import and source grouping.
- 脚本内含 abcjs 与精选音色采样；未包含的音高可能从 `paulrosen.github.io` 下载。 / Includes abcjs and selected sound samples; missing pitches may be downloaded from `paulrosen.github.io`.
- 在当前网页内播放；刷新或离开发声页面会中断播放。移动端需要支持用户脚本的浏览器，随包记录未声明真实手机安装验证。 / Playback belongs to the current page and stops when that page reloads or closes. Mobile use requires a userscript-capable browser; the bundled notes do not claim testing on physical phones.

## DSH 插件 / DeepSeek Harness plugins

### 产物收敛 / Permission Converge

- **包名 / Package:** `dsh-permission-converge`
- **版本 / Version:** `1.0.0`
- **目录与说明 / Directory and documentation:** [deepseek-harness-permission-converge_产物收敛](plugins_插件/deepseek-harness-permission-converge_产物收敛/)

根据插件配置，它为权限菜单增加“产物收敛”预设，组合为 `sandbox: danger-full-access` 与 `approval: ask`：放开文件沙盒范围，同时保留审批询问通道。这不是管理员提权，也不表示每次文件读写都会弹出确认。

The plugin configuration adds the Converge preset with `sandbox: danger-full-access` and `approval: ask`: file sandbox restrictions are lifted while the approval channel remains available. This does not grant administrator privileges or prompt for every file operation.

**安装 / Installation**

1. 下载本仓库并解压，或使用本地 Git 克隆。 / Download and extract the repository, or clone it with Git.
2. 在 DSH 的“插件”页面选择“添加插件”，指向 `plugins_插件/deepseek-harness-permission-converge_产物收敛` 目录。 / In DSH, open Plugins → Add plugin and select `plugins_插件/deepseek-harness-permission-converge_产物收敛`.
3. 安装后重载，再在权限菜单选择“产物收敛”。 / Reload after installation, then select the Converge preset from the permission menu.

安装本身不会更改当前会话已选权限；兼容性与生效范围详见 [插件 README](plugins_插件/deepseek-harness-permission-converge_产物收敛/README.md)。

Installation does not change the current session's selected permissions. See the [plugin README](plugins_插件/deepseek-harness-permission-converge_产物收敛/README.md) for behavior and compatibility notes.

## 旧路径迁移 / Previous paths

| 原路径 / Previous path | 新路径 / New path |
| --- | --- |
| `tapermonkey/` | `tampermonkey_篡改猴脚本/` |
| `plugins/` | `plugins_插件/` |
| `plugins/deepseek-harness-permission-converge/` | `plugins_插件/deepseek-harness-permission-converge_产物收敛/` |

收藏或文档中若引用了旧目录，请更新链接。 / Update bookmarks or documentation that refer to the previous directory paths.

## 许可 / License

仓库根目录使用 [GNU AGPL v3](LICENSE)。随包附带的第三方组件与素材另有许可：abcjs 为 MIT；Musyng Kite 音色采样为 CC BY-SA 3.0，具体声明见安装包中的许可文件。

The repository's root [LICENSE](LICENSE) is GNU AGPL v3. Bundled third-party components and assets have their own licenses: abcjs uses MIT and Musyng Kite sound samples use CC BY-SA 3.0. See the license notices inside the installation archive.
