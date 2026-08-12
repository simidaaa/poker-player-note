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
- Villain role: R, C, or (in an unraised limped pot) limper/checker.
- Pot type: limped pot, isolation-raised pot, SRP, 3BP, 4BP.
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

`R` is the last preflop aggressor. In a 3BP, the 3-bettor is `R`; the player calling the 3-bet is `C`.

Assign the code only after reconstructing the complete chronological preflop chain:

1. A re-raise over the first raise creates a 3BP; another re-raise creates a 4BP. Earlier limps do not replace the existing `3*` or `4*` codes.
2. One or more limps with no raise create a limped pot. Use `LPI/LPO`; there is no `R/C` because there is no preflop aggressor.
3. A limp followed by exactly one raise creates an isolation-raised pot. Use `ISO-*R` for the isolation raiser and `ISO-*C` for a caller, including a limp/caller.
4. A direct open with no earlier limp and no re-raise creates an SRP. Continue to use `SIR/SOR/SIC/SOC`.

Do not treat all pots with one total raise as SRPs. The prior limp is the distinguishing event.

Regression examples:

```text
BTN limp, BB check                       -> BTN LPI / BB LPO
UTG limp, BB raise, UTG call             -> UTG ISO-IC / BB ISO-OR
BTN open, BB call                        -> BTN SIR / BB SOC
MP open, CO 3-bet, MP call               -> CO 3IR / MP 3OC
```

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

## Street-by-Street Hand Strength

For revealed or showdown hole cards, recalculate relative hand strength on each street actually reached. A flop label is not a hand-wide label.

- Compare the hole cards against the flop, then add the turn and recalculate, then add the river and recalculate.
- State every material change explicitly. Prefer compact transitions such as `F TPGK → T/R second pair`.
- Check top pair falling to second or third pair, overpair changes, counterfeited two pair, completed straights or flushes, paired-board effects, kicker relevance, and draws completing or expiring.
- Keep made-hand class separate from draw state when both matter.
- Use one label across multiple streets only after verifying that later board cards do not alter it; for example, `F/T/R overpair` for `AhAd` on `Ks7c2d-3h-9s`.
- If an accurate short summary is not possible, omit the strength summary and retain only hole cards, board, and action line.
- Ignore rabbit cards displayed after a fold. They did not occur in the played hand and cannot change the recorded hand strength, draw, board, or read.

Correct:

```text
V 3IR COvUTG 2d7cJc-Qh-9h: x - x - x w KdJd. F TPGK → T/R second pair，三街 check back。仅记录行动线，暂无稳定读牌。
```

Incorrect:

```text
3bet KJs 后，湿润J高牌面拿 TPGK 三街 check back。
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
