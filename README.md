# Poker Player Note

把线上德州扑克现金桌的一手牌、截图或观察，整理成可直接写进扑克软件的短 note，以及适合放进 Obsidian 的结构化复盘笔记。

这个 skill 的核心目标不是“给对手贴标签”，而是帮助你把有证据的观察留下来，同时避免因为一手牌过度调整。

## 适合谁

- 线上现金桌玩家
- 会复盘牌局，但觉得对手 note 越写越乱的人
- 想把截图、手牌记录和主观判断统一整理的人
- 想用 AI 辅助扑克学习，但又希望输出谨慎、可验证的人

## 它能做什么

- 从一手牌中提取对手行动线
- 生成扑克软件 note，可直接复制到玩家备注框
- 生成 Obsidian Markdown 笔记，分清事实、判断、可信度和后续验证
- 用固定角色代码描述位置、底池和先后手关系
- 用可信度标记提醒你不要因为单手牌过度 exploit
- 在信息不足时先追问，而不是硬编结论

## 输出示例

软件 note：

```text
V SOC BBvBTN Q92S-5-2: xC50 - x - C100 w A-high. 听牌没中时 bluffcatch 过宽? (?) 继续验证 completed FD。
```

完整 Markdown note：

```markdown
### 软件 note

V SOC BBvBTN Q92S-5-2: xC50 - x - C100 w A-high. 听牌没中时 bluffcatch 过宽? (?) 继续验证 completed FD。

### 事实

- 对象：V
- 角色：SOC
- 位置：BBvBTN
- 底池：SRP
- 牌面：Q92S-5-2
- 行动线：xC50 - x - C100
- 摊牌：A-high
- 时间线索：暂无

### 用户判断

对手可能在听牌没中时跟注过宽。

### 暂定读牌

missed draw runout 上 bluffcatch 偏宽。

### 可信度

?：方向性线索，只影响接近边界的决策。

### 可执行调整

在类似河牌节点，价值下注可以略微放宽，但不做永久标签。

### 下一次验证

继续观察 completed FD 或 missed draw runout 的跟注范围。
```

## 使用方法

把 `poker-player-note` 文件夹放进你的 Codex skills 目录，然后在对话里这样使用：

```text
使用 $poker-player-note，帮我根据这手牌截图和我的观察生成玩家 note。
```

你也可以只输入牌局信息，例如：

```text
V 在 BB，H 在 BTN，SRP。牌面 Q92 两花，转牌 5，河牌 2。
V 翻牌 x/c 50%，转牌 x，河牌面对 pot size bet call，摊牌 A-high。
我感觉他 missed draw 的 bluffcatch 偏宽。
```

skill 会优先检查关键信息是否足够。如果位置、底池类型、行动线、下注尺度或牌面不清楚，它会先追问。

## Windows 安装与校验

在 Windows PowerShell 中运行校验前，先启用 Python UTF-8 模式，避免系统默认 GBK 编码导致中文文件误报解码错误：

```powershell
$env:PYTHONUTF8 = '1'

python "C:\Users\lee\.codex\skills\.system\skill-creator\scripts\quick_validate.py" `
  "C:\Users\lee\.codex\skills\poker-player-note"
```

预期结果：

```text
Skill is valid!
```

如需严格检查目录内所有文件是否能按 UTF-8 解码，可运行：

```powershell
$utf8 = [Text.UTF8Encoding]::new($false, $true)

Get-ChildItem "C:\Users\lee\.codex\skills\poker-player-note" -File -Recurse |
ForEach-Object {
    $null = $utf8.GetString([IO.File]::ReadAllBytes($_.FullName))
    "UTF-8 PASS: $($_.FullName)"
}
```

这项检查验证文件内容，不依赖 PowerShell 控制台能否正确显示中文。当前 skill 文本文件采用 UTF-8 无 BOM。

## 角色代码

```text
LPI = Limped Pot IP
LPO = Limped Pot OOP

ISO-IR = Isolation Pot IP Raiser
ISO-OR = Isolation Pot OOP Raiser
ISO-IC = Isolation Pot IP Caller
ISO-OC = Isolation Pot OOP Caller

SIR = SRP IP Raiser
SOR = SRP OOP Raiser
SIC = SRP IP Caller
SOC = SRP OOP Caller

3IR = 3BP IP Raiser
3OR = 3BP OOP Raiser
3IC = 3BP IP Caller
3OC = 3BP OOP Caller

4IR = 4BP IP Raiser
4OR = 4BP OOP Raiser
4IC = 4BP IP Caller
4OC = 4BP OOP Caller
```

简单理解：

- `LP` 是翻前无人加注的纯 limp pot
- `ISO` 是先 limp、后 isolation raise 的底池
- `S` 是单加注底池
- `3` 是 3-bet 底池
- `4` 是 4-bet 底池
- `I/O` 是有位置/没位置
- `R/C` 是翻前最后主动进攻者/翻前跟注者

必须先按时间顺序读完整条翻前行动线：无加注的 limp pot 使用 `LP`；limp 后只有一次 isolation raise 使用 `ISO`；没有前置 limp 的 open/call 才使用 `S`；3-bet 和 4-bet 继续使用原代码。

## 可信度标记

```text
??? = 猜测，只作为提醒
?   = 有方向，但还没确认，只影响接近边界的决策
!   = 多次出现，小幅可逆调整
!!! = 跨场次确认，可以做更强 exploit，但仍需观察反制
```

## 文件结构

```text
.
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── RELEASE_CHECKLIST.md
├── agents/
│   └── openai.yaml
├── references/
│   └── design.md
└── articles/
    └── wechat-opening-article.md
```

## 设计原则

- 默认记录对象是对手，也就是 `V`
- 行动线只记录对手动作
- 事实、用户判断、暂定读牌和调整建议分开
- 没有摊牌或历史样本也可以记录，但不能硬推结论
- 单手牌不会升级成永久标签
- 花色信息只在影响判断时记录

更完整的设计说明见 [references/design.md](references/design.md)。

## License

MIT License. See [LICENSE](LICENSE).
