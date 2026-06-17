# Poker Player Note Skill Design

## Goal

Create player notes from poker hand screenshots and user observations. The skill should help preserve useful evidence without overclaiming.

The main use case is online cash-game screenshots. Future versions may support live poker and handwritten examples, but v1 should remain focused.

## Core Principles

1. The note object is villain.
2. Record villain's line, not both players' full line.
3. Ask for missing required information before generating.
4. Do not force a read when the user only wants to record a hand.
5. Separate facts from user judgment.
6. Use confidence marks to prevent over-adjustment.
7. Keep client notes short and Markdown notes structured.
8. Use suit notation only when suit information changes the interpretation.

## Required Information

Ask for missing information when any of these are unclear:

- Villain position and matchup.
- Villain role: R or C.
- Pot type: SRP, 3BP, 4BP.
- Villain action by street.
- Bet sizes.
- Board cards.
- Suit information if the read depends on flush draw, completed flush, blockers, or suit texture.

Do not require:

- Showdown.
- Historical sample.
- Player tendency.
- Hero's full strategy.

## Role Code System

```text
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

`R` is the last preflop aggressor. In a 3BP, the 3-bettor is `R`; the player calling the 3-bet is `C`.

## Software Note Style

Default:

```text
V [role] [matchup] [board]: [F] - [T] - [R] [showdown/result]. [read] ([confidence]) [verify].
```

Use Chinese with English poker keywords:

```text
V SOC BBvBTN Q92S-5-2: xC50 - x - C100 w A-high. 听牌没中时 bluffcatch 过宽? (?) 继续验证 completed FD。
```

Fact-only:

```text
V SOC BBvBTN Q92S-5-2: xC50 - x - F100. 仅记录行动线，暂无读牌结论。
```

## Action Line

Only villain actions:

- `xC50`: villain checked and called a 50% pot bet.
- `x`: villain checked.
- `C100`: villain called a pot-sized bet.
- `b50`: villain bet 50% pot.
- `F75`: villain folded facing 75% pot.
- `xR75`: villain checked and raised to 75% pot.

Street separator is ` - `.

## Suit Detail

Use when relevant:

- `AKsS`: suited AK matching board flush draw.
- `AKsO`: suited AK not matching board flush draw.
- `AS KO`: A blocks flush draw, K does not.
- `Q92S-5-8U`: two-tone flop, flush completes by river.
- `Q92S-5SS-8UU`: two flush draws turn; backdoor flush completes river.
- `A72(S1)`: top pair can also have flush draw.

If this is too dense for the user, spell it out in Chinese.

## Confidence

`???`: speculative, no action except observe.  
`?`: directional, only affects close decisions.  
`!`: repeated evidence, small reversible adjustment.  
`!!!`: cross-session confirmed, stronger exploit but still monitor反制.

## Markdown Note Template

```markdown
### 软件 note

...

### 事实

- 对象：V
- 角色：
- 位置：
- 底池：
- 牌面：
- 行动线：
- 摊牌：
- 时间线索：

### 用户判断

...

### 暂定读牌

...

### 可信度

...

### 可执行调整

...

### 下一次验证

...
```

## Clarification Style

Ask only for missing fields:

```text
我还需要确认两个信息，避免写错 note：
1. V 是哪个位置，H 是哪个位置？
2. 河牌下注尺度大约是多少？
```

Do not ask broad questions if the screenshot already provides the information.
