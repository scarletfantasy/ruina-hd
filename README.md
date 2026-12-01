# Ruina《废都物语》高清化

这是枯草章吉《废都物语》原版 1.21 的非官方中文高清化项目。玩家在地图上选择地点、调查线索，一步步走进镇外的遗迹。[日文原作介绍与下载（ふりーむ！）](https://www.freem.ne.jp/win/game/2037) · [中文汉化版获取（百度贴吧）](https://tieba.baidu.com/p/10359196819)

![《废都物语》高清版标题画面，右下角为免费分享/禁止售卖声明与高清化署名](screenshots/title.png)

## 游戏画面

以下是 Windows x64 版以 1280 × 960 运行时的实机游戏截图，完整保留了原作的手绘钢笔线条、炭画质感与羊皮纸边框，并对场景、人物、怪物、界面与中文文字进行了 4 倍高清重制（点击可查看大图）：

| 场景预览 | 场景预览 |
| :---: | :---: |
| [![酒馆内景](screenshots/tavern.png)](screenshots/tavern.png)<br>酒馆内景（云雀亭） | [![城镇广场](screenshots/plaza.png)](screenshots/plaza.png)<br>霍尔姆城镇广场 |
| [![霍尔姆之镇](screenshots/town.png)](screenshots/town.png)<br>霍尔姆之镇全景 | [![领主之馆](screenshots/manor.png)](screenshots/manor.png)<br>领主之馆大厅 |

| 战斗预览 | 战斗预览 |
| :---: | :---: |
| [![战斗画面：赤龙](screenshots/battle_dragon.png)](screenshots/battle_dragon.png)<br>赤龙 | [![战斗画面：狮子神官与山羊神官](screenshots/battle_priests.png)](screenshots/battle_priests.png)<br>狮子神官与山羊神官 |
| [![战斗画面：空之巨人](screenshots/battle_sky_giant.png)](screenshots/battle_sky_giant.png)<br>空之巨人 | [![战斗画面：大废墟异形](screenshots/battle_ruins.png)](screenshots/battle_ruins.png)<br>大废墟石面与异形 |

## 下载与运行

所有安装包、运行器、对应源码与 `SHA256SUMS.txt` 校验文件均在 **Releases → Assets** 中提供。以下两种方式二选一即可：

### 方式一：完整包（Windows x64，解压即玩）

1. 在目标 Release 的 **Assets** 中下载名称以 `-Windows-x64.zip` 结尾的完整压缩包。
2. 完整解压到本地普通目录（支持中文路径，建议不要解压到 `Program Files` 等受保护目录，也不要直接在压缩软件预览窗口中运行）。
3. 双击根目录的 `start_modern.cmd` 启动游戏。

### 方式二：纯高清补丁包（适用于自备中文 1.21 原版）

请先准备一份能正常运行的《废都物语》中文 1.21 版游戏（支持原版 1.21 与 251102 修复优化版，可参考[中文汉化版贴吧帖](https://tieba.baidu.com/p/10359196819)获取）。补丁压缩包已内置配套高清运行器与加密高清资源包，提供高清图片、重制音乐、音效与场景校准，不覆盖原版启动方式与存档。

1. 在目标 Release 的 **Assets** 中下载名称以 `-Patch-Windows-x64.zip` 结尾的纯补丁压缩包。
2. 找到原版的 `game` 文件夹（其内有 `RPG_RT.ldb` 和 `RPG_RT.lmt`），把补丁 ZIP 的全部内容解压到 `game` 的上一级（如果这两个文件直接位于原版根目录，就直接解压到它们旁边）。
3. 双击 `start_modern.cmd` 启动游玩（无需手动解压 `Ruina-HD.easyrpg`）。

```text
原版目录/
    start_modern.cmd
    Ruina-HD.easyrpg
    modern/
    game/
        RPG_RT.ldb
        RPG_RT.lmt
```

### 启动参数与常见问题

- **可选启动参数（PowerShell）**：
  ```powershell
  .\start_modern.cmd -Fullscreen
  .\start_modern.cmd -WindowSize 2560x1920
  .\start_modern.cmd -Trace
  ```
- **迁移旧存档**：把原版的 `Save01.lsd` 等存档文件复制到 `game/` 目录即可兼容读取。
- **Windows 安全提示**：当前 Windows 运行器未进行商业代码签名，首次运行如触发 SmartScreen 提示，请先用同 Release 提供的 `SHA256SUMS.txt` 核对压缩包哈希确认无误后再运行。
- **保持配套版本一致**：`Ruina-HD.easyrpg` 采用 AES-256 封装，须与同一 Release 内的 `Player.exe` 配套使用，无需输入密码或手动解压内层文件。

## 开源源码与文件校验

- 修改后的 EasyRPG Player 运行器代码遵循 **GPLv3**，每个 Release 均同页附带对应版本的 `*-Player-source.zip` 源代码压缩包。
- 每个 Release 均提供 `SHA256SUMS.txt`，可在 PowerShell 中使用 `Get-FileHash <文件名> -Algorithm SHA256` 核对完整性。

## 制作与署名

- 原作　枯草章吉
- 中文翻译　alkd（据游戏片尾署名）
- 高清化　yggdrasil
- 运行引擎　基于 [EasyRPG Player](https://easyrpg.org/player/) 修改

本高清化项目免费分享，仅供个人非商业游玩，请勿删除署名、冒充作者或重新打包收费。完整署名与代码/素材许可范围声明见 [HD-NOTICE.txt](HD-NOTICE.txt)；原作、翻译、EasyRPG 引擎及第三方组件的权利归各自权利人。
