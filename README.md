# 章镜 · Zhangjing

**从连载小说到竖屏短剧，逐章查知情，逐镜对原文。**

A Chinese fiction and short-drama skill with a local continuity checker, a timed storyboard reader and SRT export. Python 3.9+ · No third-party packages · MIT

> “我来领我的声音。”
>
> 柜台外那女孩的嘴一直闭着。说话的是她怀里的旧录音机。

读者看见了空电池槽，玻璃外的女孩也看见了吗？章镜让作者把这种差别记下来。写到下一章，如果角色用上了她还没得知的信息，检查器会指出具体段落。改成短剧后，点一个镜头就能回到对应的小说段落。

![《失物招领处》逐镜审阅，左边是镜头动作和对白，右边是对应原段](docs/reader.png)

[读第一章](docs/chapter.md) · [看字幕时间轴](docs/subtitles.srt) · [离线试播文件](docs/reader.html) · [记录格式](skills/zhangjing/references/records.md)

## 一分钟试用

下载项目，解压后用浏览器打开 `docs/reader.html`。在 GitHub 上点开 HTML 文件会看到源码，先下载到本地即可。示例文件自带数据，无需账号或 API Key。

1. 点第 8 镜。台词在第 38 秒开始，镜头比台词早一秒。
2. 点右边第 10 段，查看最后一个镜头怎样把一笔签名变成动作。
3. 在「创作记录」里看尚未解开的两个问题。点「导出文件」保存分镜 CSV、字幕 SRT、正文或记录。

试播展示镜头说明和时间，不生成音视频。校验器读取作品里标好的事件。漏标的情节、角色动机和镜头重排后的泄密仍需人读稿。

## 装进写作助手

把 [skills/zhangjing](skills/zhangjing) 整个文件夹复制到下表位置，保留脚本、参考和预览模板。已有同名版本时先备份到技能目录以外。

| 工具 | 放置路径 | 调用 |
| --- | --- | --- |
| Codex | `~/.agents/skills/zhangjing/` | `$zhangjing` |
| Claude Code | 项目下的 `.claude/skills/zhangjing/` | `/zhangjing` |

`~` 表示个人主目录。Windows 可以在资源管理器地址栏输入 `%USERPROFILE%` 找到。创作由所用 AI 助手完成，模型费用和数据处理方式取决于助手。附带的检查、计时和导出脚本只用本地 Python 标准库。

下面三种请求可以直接发给助手。

> 用 $zhangjing 开一本悬疑小说。旧车站关门前一分钟，女孩来领回自己的声音。只写第一章试稿，限定两个角色。记下谁看到了什么，留一个能在第三章解开的疑问。

> 把这一章改成一集 60 秒竖屏短剧。开头先听到人声，再让观众看见说话的是录音机。结尾给演员四秒反应时间。生成能打开的分镜预览、CSV 和 SRT。

> 读取已有作品，按第二章结束时的知情记录审第三章。遇到提前泄密，列出位置、原文证据和最小改法，保留原稿。

## 从命令行复现

在项目根目录运行。Windows 可以将 `python3` 替换成 `py -3`。每次导出请指定新目录。

```sh
python3 skills/zhangjing/scripts/zhangjing.py check examples/voice
python3 skills/zhangjing/scripts/zhangjing.py check examples/voice --draft
python3 skills/zhangjing/scripts/zhangjing.py build examples/voice --through 1 -o output/voice
python3 skills/zhangjing/scripts/zhangjing.py build examples/coast --draft -o output/coast
```

| 示例 | 可核对的结果 |
| --- | --- |
| [失物招领处](examples/voice) | 第 1 章有 10 镜、60 秒、4 条字幕。加读第 2 章试稿后，待回收伏笔从 2 条减为 1 条。 |
| [海的音量](examples/coast) | 只有试稿。海边一场戏，2 人、9 镜、24 秒，最后一秒留给动作。 |

在 `output/voice/` 打开 `reader.html`。给剪辑师交 `shots.csv` 和 `subtitles.srt`。正文在 `chapter.md`，作者记录在 `memory.md`。预览文件也含创作记录，发给读者前留意剧透。纯文字章没有 episode，只导出正文和记录。

### 自己开书

```sh
python3 skills/zhangjing/scripts/zhangjing.py init books/night --title "夜班"
```

按[最小示例](skills/zhangjing/references/records.md)填好 `book.json` 和 `drafts/001.json`，或请助手填写。按需扩充 `outline.md`。

```sh
python3 skills/zhangjing/scripts/zhangjing.py check books/night --draft
python3 skills/zhangjing/scripts/zhangjing.py build books/night --draft -o output/night-review
```

作者选定下一章后再运行下面的命令。它会重新校验并复制到 `chapters/`，保留试稿。修改已采纳章节前先在项目外做备份。

```sh
python3 skills/zhangjing/scripts/zhangjing.py accept books/night
```

## 规则与边界

- **人物知情**　每件事按角色单独登记。看到、听说和猜测应分开写。用到事实时检查前文的获知记录。
- **伏笔**　记录首次出现的章段和预计回收章。到期仍未揭晓只作提醒。重复埋设或无来源的回收会阻止采纳。
- **镜头**　每镜关联一个原段，时长按整数秒计。每镜至多一条对白，允许在镜内留白。字幕超出镜头、段号越界、总时长不符会阻止导出。
- **作品安全**　新书目录和导出目录拒绝覆盖。个人书稿建议放在公开项目之外。提交反馈时请使用虚构片段，不要贴未发表的作品或密钥。

## 参与开发

运行 `python3 -m unittest discover -s tests -v`。欢迎带最小复现、期望结果和实际输出提交问题。改动格式时请同步更新记录说明与测试。当前版本 v0.1.0，使用 [MIT 许可](LICENSE)。

[Codex 技能说明](https://developers.openai.com/codex/skills/) · [Claude Code 技能说明](https://code.claude.com/docs/en/skills)
