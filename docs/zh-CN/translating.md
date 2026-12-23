# 翻译流程（中文版）

> 本文为上游 [docs/translating.md](../translating.md) 的简体中文汉化，内容口径以上游原文为准。注意：上游补丁功能已弃用、翻译迁移至 Hachimi 格式仓库，见根目录 README。

完整翻译流程总览。

若只是想翻译、校对（TLC）或编辑[已有内容](../../translations/)，可直接跳到[翻译](#翻译)一节。

**GitHub 与 git 的用法网上有很好的指南与文档，请自行查阅；这里太复杂讲不清，作者也帮不上忙。** 也建议先通读整个流程再动手。

## 前置条件

- 没读过主 [README](../../README.md) 的，请先看并照做。
- 在项目根目录（`umamusu-translate` 基础文件夹）打开 shell。
  - 小技巧：在 Windows 资源管理器地址栏、位于该文件夹时输入 `cmd`。
- 安装额外依赖：`py -m pip install -r src\devreq.txt`
- （参考）看 [id-structure.md](id-structure.md) 帮助选择*目标*。
  - 所有脚本都接受目标参数：`-g <group> -id <id> (-idx <idx>)`
  - 其他选项用 `-h` 查看。
- （可选）为方便更新，推荐装 [Git](https://git-scm.com/downloads)，可选配其 GUI 客户端。

## 提取文本

- 用你的目标运行 `py src/extract.py -g <group> 等…`。
- 文件会生成在 [translations 文件夹](../../translations/)。

## 翻译

### 手工翻译

运行 `py src/names.py <目标>` 可自动翻译许多 `enName` 字段（见[后续处理](#后续处理)）；也可以在编辑器里逐文件做。

运行 `py src/story_editor.py <目标>` 启动 GUI 剧情编辑器。文本框尺寸接近游戏实际文本显示区（按文件调整），可作参考。若多个/某类文件的框尺寸有问题，请反馈；若只有一个文件，可这样改文件：

> ...**,**
> **"lineLength": \<填满一行的 '0' 字符数\>,**

文本时长自动调整，通常不用改，但可改基础值。有些带复杂选项的文件可能有多条路径与多组文本，务必检查 block 列表。

支持 [Unity 富文本](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/StyledText.html)，但不要用于全局标记（如把所有文本缩小），只在需要处少量使用。若确需对整个文件设字号，这样添加并在[后续处理](#后续处理)时用 `-fsize` 参数：

> ...**,**
> **"textSize": \<数字\>,**

也可以在文本编辑器打开文件、或在 GitHub 上编辑已有文件，把译文写进提供的 `enText` 或 `enName` 字段。不想操心换行的话，见下文[后续处理](#后续处理)中自动按长度断行的脚本。

> "jpText": "日本語",
> "enText": "\<**译文写这里**\>",

**其他内容不要改。那是用来把文本放回正确位置的。**

若想自己加换行，在 `\n` 前留一个空格，以免日志视图（其断行方式不同且自动）把单词粘在一起。没有 `-nl` 参数时，[后续处理](#后续处理)只要各行符合长度约束就不会动已有换行。

也可以给任意 block 加 `skip` 键，让文本处理完全忽略它（极少数特殊情况）：

> "enText": "译文写这里"**,**
> **"skip": true,**

### 用 DeepL 机翻

**UmaTL 已不再接受纯机翻投稿！** 可以自用或用于编辑/校对，但投稿强烈建议认真翻译。

- 在浏览器安装 [deepl-translator.user.js](https://cdn.jsdelivr.net/gh/noccu/umamusu-translate@master/src/deepl-translator.user.js) 脚本。
  - 需要带菜单支持的用户脚本管理器，如 [Violentmonkey](https://violentmonkey.github.io/)。
- 带任意选项运行 `py src\machinetl.py`（参考主 README）。
  - 该脚本自动使用 `textprocess.py`，接受其大部分相同参数。
- 浏览器打开 [DeepL 网站](https://www.deepl.com/en/translator)。
- 打开用户脚本菜单，点击 `Connect WebSocket`。
- 一切正常则自动开始翻译，完成后 Python 脚本退出。
  - 这需要一些时间。终端按 Ctrl+C 强制退出；进度按文件保存。

### 用 Sugoi 机翻

见 [Sugoi 说明](../../src/data/sugoi-model/sugoi-readme.txt)。

## 后续处理

**记得给目标（大概是你提取时用的那些），否则会处理全部文件！**

- `py src\textprocess.py`：应用自动格式化与编辑。
  - 翻译脚本（若用了）会自动运行它，但可带自定义设置重跑。
  - 它使用 `replacer.json` 文件（位于 `src/data/`），可加自己的条目，对名字尤其有用。
    - 机翻时加 `-rep all` 做更激进的编辑。
- `py src\names.py`：自动翻译许多名字。
  - 可把可能重复出现的非马娘名字加进 `names.json`。
  - 翻译的是对话上方名牌，不是对话文本里的名字！

## 收尾

用 `import.py` 脚本把翻译导入游戏，详情见主 README 或脚本本身。

## 翻译界面

界面翻译靠把哈希映射到文本字符串。~~某些更新会改变哈希，导致翻译错位；不想等更新可自己修。~~（使用 TLG 后应不再需要。）

### 翻译静态条目

1. 打开游戏文件夹的 `config.json`（`DMMgames\Umamusume\config.json`）。
2. 把
   > "enableLogger": false,
   > "dumpStaticEntries": false,
   >
   > ⇩⇩⇩
   >
   > "enableLogger": true,
   > "dumpStaticEntries": true,
3. （重新）启动游戏。
4. 打开命令行运行：
   - `py src/manage.py -new -add -src -tlg -O`
   - 自动检测失败时，用 `-src …/dump.txt` 指向第 3 步的文件。
5. 打开 `translations/localify/ui.json`，找到你的文本，翻译并保存：
   `"日本語": "**译文写这里**"`
6. `py src/manage.py -upd`
   - `localify` 文件夹里的界面翻译文件应已更新，可复制到游戏文件夹；基本按常规步骤，或直接运行 `py src/manage.py -M`。
7. （可选）若近期不打算再翻译，还原第 2 步的改动；否则就开着，玩游戏时会生成巨大的 dump 文件……
8. 若想投稿（尤其经 GitHub），先运行 `py src/manage.py -clean both`。

### 翻译动态条目

1. （可选，推荐）若游戏文件夹已有 `dump.txt`，删掉它。
2. 其余同静态条目步骤，但 `dumpStaticEntries` 可保持 `false`，无所谓。
3. 游戏打开后，依次走过想翻译的界面。
4. `py src/manage.py -new -add -src` 应该够了，不过同样无所谓。

### 更新（错位修复）

**这应该已不再需要。**

1. 按上文[翻译界面](#翻译界面)步骤 1–4。
2. 走过几个界面，尤其出现加载或文本错位的（越多越好）。推荐路线：主页圆圈 → 马娘列表 → 比赛/练习 → 育成（如有进行中的）。
3. 打开命令行运行 `py src/manage.py -I -O -src`。
4. 同上文步骤 9–11。

## 分享

若用了 git：分批（有条理地）提交改动，全部完成后开 Pull Request。记得同步更新 `tl-progress.md`。

若没用 git：把新文件上传到某处并开 Issue。~~或在 Discord 私信作者。~~
