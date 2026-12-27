# Ruina《废都物语》中文高清版

这是枯草章吉《废都物语》原版 1.21 的非官方中文高清化项目。玩家在地图上选择地点、调查线索，一步步走进镇外的遗迹。

高清版支持 **Windows x64 和 Android**。场景、人物、怪物、界面和中文文字经过 4 倍高清重制，保留原作的手绘线条、炭画质感与羊皮纸风格，并配有重制音乐和音效。

[下载最新版](https://github.com/scarletfantasy/ruina-hd/releases/latest) · [日文原作介绍与下载（ふりーむ！）](https://www.freem.ne.jp/win/game/2037) · [中文汉化版获取（百度贴吧）](https://tieba.baidu.com/p/10359196819)

![《废都物语》高清版标题画面，右下角为免费分享/禁止售卖声明与高清化署名](screenshots/title.png)

## 下载与运行

| 版本 | 适用平台 | 下载 v1.3.0 |
| --- | --- | --- |
| Windows 完整包 | Windows x64，内含游戏和运行器 | [下载 ZIP](https://github.com/scarletfantasy/ruina-hd/releases/download/v1.3.0/Ruina-HD-v1.3.0-Windows-x64.zip) |
| Windows 高清补丁 | Windows x64，已有中文 1.21 版游戏 | [下载补丁 ZIP](https://github.com/scarletfantasy/ruina-hd/releases/download/v1.3.0/Ruina-HD-v1.3.0-Patch-Windows-x64.zip) |
| Android 独立版 | Android 6.0 及以上，支持 ARM64 和 32 位 ARM | [下载 APK](https://github.com/scarletfantasy/ruina-hd/releases/download/v1.3.0/Ruina-HD-v1.3.0-Android-Standalone.apk) |

### Windows 完整包

1. 将 ZIP 完整解压到本地文件夹。
2. 双击根目录的 `RuinaHD.exe` 启动游戏。

### Windows 高清补丁

准备一份能正常运行的《废都物语》中文 1.21 版游戏，支持原版 1.21 和 251102 修复优化版。[中文汉化版贴吧帖](https://tieba.baidu.com/p/10359196819)

1. 找到原版的 `RPG_RT.ldb` 和 `RPG_RT.lmt`。
2. 若这两个文件在 `game/` 中，将补丁 ZIP 解压到 `game/` 的上一级。若它们就在原版根目录，将补丁解压到这两个文件旁边。
3. 双击新出现的 `RuinaHD.exe`。高清补丁可直接读取原版目录中的书签。

```text
原版目录/
    RuinaHD.exe
    Ruina-HD.easyrpg
    modern/
    game/
        RPG_RT.ldb
        RPG_RT.lmt
```

两种 Windows 包都请保留解压后的目录结构，并将 `Ruina-HD.easyrpg` 留在同包启动器旁边。运行时会自动读取这个高清资源包。

### Android 独立版

下载后直接安装 APK。虚拟按键布局可以在「游戏设置 → 触控与按键」中编辑。

## v1.3.0 更新

背包支持按分类查找道具，最多可固定 6 件常用品。对话回顾支持搜索和收藏。地图交互提示可在「游戏设置 → 高级设置 → 便捷功能」中开启。Android 版打开冒险手册时会暂时收起虚拟按键，导出书签时也可一并导出自动备份和回滚前的存档。

## 主要功能

- **书签保护**。每个槽位最多保留 3 份滚动备份。书签损坏或缺失时可恢复，也可主动回滚到历史备份。
- **对话回顾与倍速**。可回看最近 120 条对话，并分别调节游戏、战斗和文字速度。安全快进会在选项和输入时暂停。
- **操作与设置**。改善鼠标选点、战斗选目标和起名输入。Android 侧栏支持导入、导出书签及导入自定义字体。
- **画面与声音**。优化高清渲染，可设置帧率上限，并在高清 OGG 配乐与原版 MIDI 之间切换。
- **更新提醒**。Windows 会在标题画面提示新版本，Android 可在侧栏手动检查更新。

标题画面的「游戏设置」可调字体、字号、音量与显示方式。Windows 游玩期间可按 `F1` 打开设置。[v1.3.0 发布说明](https://github.com/scarletfantasy/ruina-hd/releases/tag/v1.3.0)

## 游戏画面

以下为 Windows x64 版以 1280 × 960 运行时的实机截图。点击可查看大图。

| 场景预览 | 场景预览 |
| :---: | :---: |
| [![酒馆内景](screenshots/tavern.png)](screenshots/tavern.png)<br>酒馆内景（云雀亭） | [![城镇广场](screenshots/plaza.png)](screenshots/plaza.png)<br>霍尔姆城镇广场 |
| [![霍尔姆之镇](screenshots/town.png)](screenshots/town.png)<br>霍尔姆之镇全景 | [![领主之馆](screenshots/manor.png)](screenshots/manor.png)<br>领主之馆大厅 |

| 战斗预览 | 战斗预览 |
| :---: | :---: |
| [![战斗画面：赤龙](screenshots/battle_dragon.png)](screenshots/battle_dragon.png)<br>赤龙 | [![战斗画面：狮子神官与山羊神官](screenshots/battle_priests.png)](screenshots/battle_priests.png)<br>狮子神官与山羊神官 |
| [![战斗画面：空之巨人](screenshots/battle_sky_giant.png)](screenshots/battle_sky_giant.png)<br>空之巨人 | [![战斗画面：大废墟异形](screenshots/battle_ruins.png)](screenshots/battle_ruins.png)<br>大废墟石面与异形 |

## Windows 启动参数与存档

可在游戏目录的 PowerShell 中使用以下启动命令。

```powershell
.\RuinaHD.exe --fullscreen
.\RuinaHD.exe --window-resolution 1440x1080
.\RuinaHD.exe --trace
```

迁移旧书签时，把 `Save01.lsd` 等文件复制到游戏数据目录。完整包的游戏数据目录是 `game/`。

如果 Windows 显示 SmartScreen 提示，请先与发布页的校验清单核对压缩包哈希，再运行启动器。

## 开源源码与文件校验

- 修改后的 EasyRPG Player 运行器代码遵循 **GPLv3**，每个 Release 均同页附带对应源码。[v1.3.0 Player 源码](https://github.com/scarletfantasy/ruina-hd/releases/download/v1.3.0/Ruina-HD-v1.3.0-Player-source.zip)
- 可在 PowerShell 中使用 `Get-FileHash <文件名> -Algorithm SHA256` 核对下载文件。[v1.3.0 SHA256SUMS.txt](https://github.com/scarletfantasy/ruina-hd/releases/download/v1.3.0/SHA256SUMS.txt)

## 制作与署名

- 原作　枯草章吉
- 中文翻译　alkd（据游戏片尾署名）
- 高清化　yggdrasil
- 运行引擎　基于 [EasyRPG Player](https://easyrpg.org/player/) 修改

本高清化项目免费分享，仅供个人非商业游玩，请勿删除署名、冒充作者或重新打包收费。完整署名与代码/素材许可范围声明见 [HD-NOTICE.txt](HD-NOTICE.txt)；原作、翻译、EasyRPG 引擎及第三方组件的权利归各自权利人。
