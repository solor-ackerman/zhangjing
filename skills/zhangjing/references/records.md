# 记录格式

作品文件采用 UTF-8 JSON。段号从 1 开始，所有文本为单行非空字符串，不留首尾空格。正式章放在 `chapters/001.json` 起的连续文件中，试稿放在 `drafts/001.json` 起的同名文件中。达到千章后自然写为 `1000.json`。卷纲单独放在 `outline.md`。

## book.json

```json
{
  "title": "夜班",
  "cast": {"乔梨": "值班员", "老汪": "送货员"},
  "facts": {"key": "钥匙藏在票夹的夹层里"}
}
```

cast 的键是稳定角色名，facts 是可记录的事实或说法。登记事实不代表所有人都知道它。未证实的说法可单独建编号。保留旧编号的含义，真相反转时另设编号。只将已写入事件的事实带入故事的知情记录。

## drafts/001.json

```json
{
  "title": "夹层",
  "summary": "乔梨摸到备用钥匙，试开抽屉时发现一张自己的旧照片。",
  "paragraphs": ["乔梨撕开票夹的衬布。钥匙掉在手心。","她开了抽屉。老汪压在最底下的，是她十岁那年的照片。"],
  "events": [
    {"at":1,"op":"learn","who":"乔梨","id":"key"},
    {"at":2,"op":"use","who":"乔梨","id":"key"},
    {"at":2,"op":"plant","id":"photo","question":"老汪为何留着照片","due":3}
  ],
  "episode": {
    "seconds": 8,
    "shots": [
      {"p":1,"s":3,"camera":"俯拍近景","action":"银钥匙落进手心。","sound":"衬布撕裂。"},
      {"p":2,"s":5,"camera":"肩后缓推","action":"抽屉拉出，照片在灯下露出来。","sound":"木轨摩擦。","speaker":"乔梨","line":"那是我。","cue":[2,4]}
    ]
  }
}
```

- 必填 title、summary、paragraphs。段落顺序与正文一致。events 可省，按 at 递增或相同段落内的叙事先后排列。
- learn 登记角色得知某事的证据。use 代表依据该事实说话或行动，需已登记 learn。两种操作都要填 who，id 对应 facts。脚本无法从未标记的文字判断谁听到了什么。
- plant 记录新伏笔，id 全书唯一，question 是问题，due 是计划揭晓的章号。揭晓时用 `{"at":2,"op":"resolve","id":"photo"}`。到期只提醒。
- 没有改编任务时省略整个 episode。需要时填写 seconds 和 shots。p 对应本章原段，s 是镜头整数秒数，camera、action、sound 必填。无对白时省略 speaker、line、cue。有对白时 speaker 必须是已登记人物或“旁白”，line 必填。cue 可选，单位是相对本镜开始的整数秒，默认为全镜。每镜一条字幕。单集上限 3600 秒。
- check 默认查看全部定稿，--draft 额外读取紧接着的一章试稿，--through N 只重放到第 N 章。build 只导出本次读取的最后一章，并附截至该章的记录。accept 只复制经检查的下一章试稿，保留原试稿。
