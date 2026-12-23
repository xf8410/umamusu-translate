# 数据布局（中文版）

> 本文为上游 [docs/data-layout.md](../data-layout.md) 的简体中文汉化，内容口径以上游原文为准。

游戏数据与翻译数据的布局总览，帮助从高层理解本工具的工作方式。具体翻译操作见 [translating.md](translating.md)。

先说两个相关的游戏目录：

- `<安装目录>`：`.exe` 所在的安装目录，安装游戏时由你选定。静态游戏文件与我们添加的配置文件放这里。
- `<本地数据目录>`：`~/AppData/LocalLow/cygames/umamusume/`。游戏下载新（及旧）内容的「本地数据目录」。

## 剧情 / 歌词等

### 游戏侧

本地数据目录里有一个名为 `meta` 的文件，是一个 SQLite 数据库，把剧情/演唱会等 Unity 文件从 Unity 资源路径（看起来像文件路径）映射到其内容的自定义哈希。

这些下载的 Unity 文件存放在 `<本地数据目录>/dat/`，文件名即该哈希，并按哈希前两个字母分组目录。例如某剧情数据哈希为 `QOSUQ2JXFMHDA2LJJR2SDVBQ4LOGOKME`，文件就在 `~/AppData/LocalLow/cygames/umamusume/dat/QO/QOSUQ2JXFMHDA2LJJR2SDVBQ4LOGOKME`。

### 翻译侧

各类剧情/歌曲等文件在本仓库 `translations` 文件夹中，按通常为三段的「剧情 ID」组织；该 ID 由上述 `meta` 数据库中服务器文件路径的结构解析而来。各段含义见 [id-structure.md](id-structure.md)。

存放英文翻译的 JSON 文件（对应游戏的每个数据文件，通常是一场戏）位于本仓库 `translations/<文本类型>/<组 ID>/<子 ID>/<序号>（如有标题）.json`。

例如：`translations\story\04\1026\003 (譲れない答え).json`

## master.mdb（技能、名字等）

### 游戏侧

位于 `~/AppData/LocalLow/cygames/umamusume/master/master.mdb`，是一个 SQLite 数据库，装着各种非对话数据，也包含菜单文本、道具名、技能说明等文本数据。

### 翻译侧

存放在 `translations/mdb`，按 `master.mdb` 的子类型组织为 JSON 文件，每个文件装日文→英文的文本映射。

`src/mdb/index.json` 把这些文件映射到它们作用的 master.mdb 数据表（多数在 `text_data` 表）。

更新 `master.mdb` 的方式很简单：在库里逐条查找这些 JSON 中的日文条目，替换为对应的英文。

因此注意：要应用对已有翻译的更新，只能先把 `master.mdb` 还原成含原始日文的状态，再重跑 `mdb import.bat`。简单做法是删掉 `~/AppData/LocalLow/cygames/umamusume/master/master.mdb` 后重启游戏，它会重新下载；也可以用 `python mdb/import.py --backup` 与 `python mdb/import.py --restore` 备份/还原一份 master.mdb 以便操作。

## 界面（按钮、菜单标签等）

### 游戏侧

这类文本大多来自 `<安装目录>/umamusume_Data` 的资源文件。不过具体在哪不重要，因为这部分由 TLG 工具替我们处理。

### 翻译侧

TLG 把界面对象（如按钮）的哈希映射到其上显示的日文文本，再依据我们提供给 TLG、放在 `<安装目录>/localized_data/` 的两份字典替换文本：

- `dynamic.json`：哈希 → 英文文本的映射。
- `static.json`：日文文本 → 英文文本的映射。

TLG 先查界面对象的哈希是否在 `dynamic.json` 里，是则设为该文本；否则用 `static.json` 的译文替换文本中的子串。

为生成这两份字典，翻译仓库维护自己的两份字典：

- `src/data/static_dump.json`：哈希 → 日文文本。静态文本用短哈希，动态文本用长哈希。注意有些 master.mdb 文本在 TLG 看到之前就已插入，所以该文件里部分日文已经是半翻译状态。
- `translations/localify/ui.json`：日文文本 → 英文文本的映射。

这两个文件用于构建 `localify/localized_data/dynamic.json` 与 `localify/localized_data/static.json`，之后可复制到 `<安装目录>/localized_data/`。
