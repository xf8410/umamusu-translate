# umamusu-translate（旧版 UmaTL）— 中文说明

> **本仓库是 [noccu/umamusu-translate](https://github.com/noccu/umamusu-translate) 的 fork，保留上游完整提交历史与署名；本页为简体中文汉化说明。**
> 上游作者 noccu（Hachimi 作者线）。原英文 README 见上游仓库及本仓库 git 历史。

[![Patreon](https://img.shields.io/badge/Patreon-支持原作者-ff424d?style=flat-square&logo=patreon)](https://patreon.com/noccu)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-支持原作者-00aff1?style=flat-square&logo=kofi)](https://ko-fi.com/noccyu)
[![Discord](https://img.shields.io/badge/Discord-社区-5865F2?style=flat-square&logo=discord)](https://discord.gg/agKWcH8zJq)

## ⚠️ 已弃用：请改用 Hachimi

**本项目（旧版 UmaTL 的补丁功能）已经弃用。** 想玩英文翻译版游戏的玩家，请改用后继方案 **Hachimi**：

- Hachimi 官网：<https://hachimi.noccu.art>
- UmaTL 翻译数据已迁移到独立的翻译仓库，采用 Hachimi 可用的格式：[UmaTL/hachimi-tl-en](https://github.com/UmaTL/hachimi-tl-en)，安装说明看那边的页面。
- 翻译进度页也已迁移到 [Hachimi 格式翻译仓库的 Wiki](https://github.com/UmaTL/hachimi-tl-en/wiki/Translation-Progress)。

按上游原话：**翻译工具的开发会继续，补丁（patching）功能不会再继续。** 本 fork 只做中文文档汉化与历史保存，不恢复补丁维护，也不提供新的游戏补丁。

## 这是什么

这是一套把《赛马娘 Pretty Derby》（ウマ娘 プリティーダービー）翻译成英文的工具集；仓库里附带的一些脚本也能让它作为游戏补丁运行。

实现机制分三条线：

1. **改 `master.mdb`**：游戏主数据 SQLite 数据库，装着技能名/技能说明、马娘名、道具名、菜单文本等非对话文本。工具按 `translations/mdb/` 里的日→英映射 JSON 逐条查找并替换。
2. **改 Unity 资源文件**：剧情、歌词等文本在本地数据目录的 Unity 资源里（由 `meta` 数据库以内容哈希索引）。工具把文本提取成翻译文件（Translation Files），译好后再写回资源。
3. **DLL 劫持（经 TLG）**：界面（UI）文本与图片大多靠 [TLG（Trainers' Legend G）](https://github.com/MinamiChiwa/Trainers-Legend-G) 在运行时按 UI 对象哈希/原文映射替换，字典放在游戏安装目录的 `localized_data/`（`dynamic.json` 按哈希、`static.json` 按日文原文）。

补丁主要面向 **DMM 版（Windows）**；工具集本身在 Linux/macOS 上应该也能跑，但有一定限制。

数据布局的详细说明见 [docs/zh-CN/data-layout.md](docs/zh-CN/data-layout.md)（中文）或上游原文 [docs/data-layout.md](docs/data-layout.md)。

## 功能（上游原文口径）

支持翻译：

- 教程
- 角色剧情
- 主线与活动剧情（含比赛片段与活动序章）
- 特殊活动
- 育成与剧本剧情
- 主页互动（大厅角色）
- 系统文本（主要是主页、育成等处的对话气泡）
- 演唱会（live）歌词
- 大部分界面文本（经 TLG）
- 技能、名字、任务等「动态」文本
- 图片（经 TLG）

其他：

- DeepL / fairseq 自动机器翻译接入
- 剧情编辑器：方便翻译（带音频支持），也可以只当阅读器用、不打补丁
- 与任意帧率同步的支持
- 可调的阅读速度
- 基础的文件/资源管理工具（进行中）
- 自动更新

附带翻译与译者署名见[翻译进度](docs/zh-CN/tl-progress.md)；工具集说明见下方[脚本一览](#脚本一览)。

## 术语口径（本 fork 汉化采用）

为避免瞎译，本页与中文文档统一采用我们项目（umaai-matsuri / umaai-rs 一线）的中文口径：

| 概念 | 本页写法 | 说明 |
|---|---|---|
| skill | 技能 | 含技能名、技能说明、固有技能、进化技能 |
| 跑法（脚质） | 逃 / 先 / 差 / 追 | 分别对应逃げ / 先行 / 差し / 追込 |
| 适性 | 适性（场地：草/泥；距离：短/英里/中/长） | 等级 G–S |
| 干劲（やる気） | 干劲 | 绝好调/好调/普通/不调/绝不调 |
| 育成 | 育成 | 含剧本、训练、合宿 |
| 支援卡 | 支援卡 | 含牵绊（羁绊）、擅长率（得意率）、灵感（Hint） |
| 技能点 | 技能点数（PT） | 学技能消耗的点数 |
| master.mdb | 主数据（master.mdb） | 不译文件名 |

## 支持原项目

本项目自 2021 年起耗费了作者大量时间精力，绝大部分工作由作者本人完成，难以继续无偿提供。后续工作（以翻译为重点）在捐赠与支持者的帮助下量力延续。月度支持者可获得（视档位与供应情况）：

- 投票
- 翻译笔记（展开讲解部分术语、文化背景与译法）

想捐赠或以支持者身份参与，请看本页顶部链接或上游仓库右侧链接：[Patreon](https://patreon.com/noccu) / [Ko-fi](https://ko-fi.com/noccyu)。

## 免责声明

UmaTL 与 Cygames 无任何关联，纯属粉丝社区项目。

资源文件仅为翻译目的而修改，维护者相信这无害、也不太可能引发问题[^1]。但此类修改违反相关服务条款（TOS），**请自担风险**！

维护者与贡献者不对使用造成的任何问题负责。

## 安装（历史流程，仅供存档参考）

> 再次提醒：补丁功能已弃用，新玩家请用 [Hachimi](https://hachimi.noccu.art)。以下为上游原安装流程的中文转述，保留作历史与工具研究参考。

1. 从 [Python 官网此页](https://www.python.org/downloads/release/python-3116/)底部下载并安装 Python 3.11（[直达下载](https://www.python.org/ftp/python/3.11.6/python-3.11.6-amd64.exe)）。
   - 默认选项即可；如要自定义，需要 pip、py 启动器和 tcl/tk。不懂的话**不要**勾选「add to path」。
2. 确认游戏至少打开并登录过一次。
3. 下载 [Releases 里的安装脚本](../../releases/latest) 并运行（双击）。
   - 它会在脚本所在文件夹新建名为 `UmaTL` 的文件夹，之后可以移动；脚本本身可删除。

~~[CryDuringItAll 的图文版指南](https://docs.google.com/document/d/1_Ze8oez90d3Ic1rJhbK4F3wWe7hAIB_j2vJFjmcHfkY)~~ 非常过时，但可能还有些额外信息可用。

### 排障（求助、报错！）

- [「building wheels」之类的问题？](https://github.com/noccu/umamusu-translate/issues/56)
- 报「pip not found」？
  - 不常见，因为 pip 是 Python 的组成部分。[点此](https://pip.pypa.io/en/stable/installation/#ensurepip)查看解决办法。
  - 若仍有问题，先删掉 `.venv` 文件夹。

## 配置

安装时在文件夹里生成的 `umatl.json` 保存各工具的用户配置，可用任意文本编辑器随时修改或添加设置。

有些配置默认只对新/更新文件生效。要强制更新全部文件，可（临时）把 `import -> update` 设为 `false`。

进阶用户：该文件格式为 `相对脚本路径（无扩展名） -> 参数 -> 值`。参数列表可用 `-h` 运行脚本查看，或看对应 `.py` 文件底部附近。

## 打补丁（历史流程）

补丁过程由三部分组成，本意是一起使用，整体也按此假设优化；但也可以单独使用，缺点相对较小。

双击 `patch.bat`，选择要打的部分。**打界面翻译补丁要求安装时选了 TLG。**

随时可重跑以补其他部分或应用新翻译（文件很多，首次可能要几分钟）。UmaTL 会在打补丁前自动更新到最新版；只想更新不想打补丁，运行 `update.bat`（通常不需要）。

各部分的详细说明与排障见下。

### 界面（菜单、按钮……）

TLG 本身可通过在 UmaTL 父文件夹重跑安装脚本选更新模式来更新，或手动用新版覆盖它的 2 个 `.dll` 文件。

#### 排障

- 启动游戏**报错**：
  - 确认 `version.dll` 不是 0 KB（应约 7 MB）。
  - [安装 VC++ X64 运行库](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170)（[备选链接](https://github.com/abbodi1406/vcredist)），可能也需要 X86 版。
- 游戏界面**没被翻译**：
  - 再确认所有文件都在正确位置。
  - 把 `version.dll` 改名为 `xinput1_3.dll` 或 `umpdc.dll`。
- 界面尺寸看起来不对：
  - 打开游戏安装目录的 `config.json`，调整 `uiScale` 值（通常 0.8–1.2）。

### 技能与其他可变文本

想看技能的原始发动条件与效果，把配置里的 `skill_data` 改为 `true`。

**打 mdb 补丁时务必关闭游戏。**

- 被修改的 mdb 文件会定期更新（通常随卡池更新），覆盖掉修改，需要重跑这个 `.bat`。
- 另有[网页版](https://noccu.github.io/umamusume-db-translate/)供手机等场景使用，但已不再维护。

### 对话

想导入机器翻译填补社区未译部分，把配置里的 `skip_mtl` 改为 `false`。注意 UmaTL 本身已不再更新机翻（MTL）。

若用 TLG 改帧率，按其 cfg 格式另起一行加 `"fps": 60`（或你想要的值）。

- 可随时关闭再续跑，也可以边跑边玩。
- 修改无需重启游戏即生效。
- 结束时会清理过期备份，这一步可能很久且不重要，可以直接关窗口。

#### 排障

- 出现 commit/merge 错误：
  - 在文件夹里打开命令行，粘贴 `.mingit\mingw64\bin\git.exe reset --hard` 回车。
  - 若你（或你电脑上的东西）改过任何非配置文件（包括用了别人发的测试/修复文件），就会这样。
- 还不行就重装 UmaTL。

## 进阶用法

一般来说直接看脚本；大概还需要 `pip install -r src/devreq.txt`。

1. **对话**
   - 只安装特定内容：看 [ID 结构](docs/zh-CN/id-structure.md)，用 `py src/import.py -O -g <group> -id <id>`。
   - 用 DeepL 添加翻译或贡献自己的翻译：看[翻译流程](docs/zh-CN/translating.md)。
2. **界面**
   - ~~翻译错位时自己更新的方法~~ 使用 TLG 后应不再需要。
3. **技能与其他可变文本**：看 `src/mdb/` 下脚本的 `-h` 帮助。

## 脚本一览

游戏数据文件与本仓库翻译文件如何对应的总览见 [data-layout.md](docs/zh-CN/data-layout.md)。

所有脚本都在根目录运行，如 `py src/script.py -arg val`。目标参数一般都应给出，每次只处理所需的最少文件（见 [ID 结构](docs/zh-CN/id-structure.md)）。详细参数用 `-h` 查看。

| 脚本 | 说明 |
|---|---|
| filecopy | 把游戏目录文件复制到项目目录作备份 |
| restore | 从早期备份或 Cygames 服务器恢复原始游戏文件 |
| extract | 读取游戏文件，把相关数据写到本地文件夹待翻译，生成「翻译文件」 |
| import | 反向操作：加载「翻译文件」写回游戏资源，导入游戏 |
| machinetl + deepl-translator.user.js | 配合使用，用 DeepL 或 fairseq 兼容神经网络模型翻译「翻译文件」 |
| names | 翻译「翻译文件」里的名字/说话人字段 |
| textprocess | 以各种方式处理「翻译文件」里的对话文本，主要是调整行长以适配游戏显示 |
| subtransfer | 在 ASS、SRT、TXT 字幕文件与「翻译文件」间互转，需遵守若干约定，见其帮助 |
| edit_story | 编辑「翻译文件」的 GUI，最初由 [KevinVG207](https://github.com/KevinVG207) 发起 |
| manage | 管理 TLG 翻译数据的小工具，需要 TLG |
| common/helpers | 不是脚本，放各脚本共用的函数与数据 |

## 参与贡献

贡献翻译见[翻译流程](docs/zh-CN/translating.md)；开发贡献请开 PR 或 Issue。也可以通过 [Patreon](https://patreon.com/noccu) 与 [Ko-fi](https://ko-fi.com/noccyu) 支持原项目。

## 数据使用与许可证声明（重要）

**本仓库没有开放许可证。** 上游 README「Data usage」一节原文要点如下（中文转述，以上游英文为准）：

- 原始游戏数据版权归 Cygames 所有。
- UmaTL 是粉丝社区项目，与游戏开发商/发行商无任何关联。
- 在适用范围内：本仓库所含数据视为 UmaTL 的一部分，包含本项目特有的修改与表现形式。**该数据仅可带署名地用于与本游戏相关的其他社区项目，且其范围须与 UmaTL 不同。**
- 底层翻译与其他数据仍归其各自贡献者或来源所有。
- **UmaTL 未以开放许可证发布。**
- 此外，**严禁将 UmaTL 的数据以任何形式用于生成式机器学习模型及类似用途。**

因此本 fork 的处理方式：

- 采用 GitHub fork，**完整保留上游提交历史、作者与署名**，不做孤儿快照复制；
- 只汉化文档（本 README 与 `docs/zh-CN/`），**不修改、不再分发加工 `translations/` 等翻译数据**，也不将其用于任何模型训练；
- 代码与数据的使用请遵循上游上述声明；如需超出范围使用，请联系上游作者 noccu。

## 致谢

[全体译者](docs/zh-CN/tl-progress.md)、[项目贡献者](https://github.com/noccu/umamusu-translate/graphs/contributors)、[UnityPy](https://github.com/K0lb3/UnityPy)、[TLG](https://github.com/MinamiChiwa/Trainers-Legend-G) 与 [umamusume-localify](https://github.com/GEEKiDoS/umamusume-localify)、[最初的 umamusume-db-translate](https://github.com/FabulousCupcake/umamusume-db-translate)、[赛马娘翻译 Discord](https://discord.gg/HpMRFNvsMv)、各位数据挖掘者，以及 UmaTL 的慷慨支持者们。

[^1]: 据作者经验，Cygames 对非作弊、非破坏性的工具与玩家一向比较宽容；即使要打击，也大概率先公告警告、后封号。
