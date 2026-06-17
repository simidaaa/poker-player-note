---
name: poker-player-note
description: Generate concise online cash-game poker player notes from hand screenshots, hand histories, or user observations. Use when the user asks to turn a poker hand, player read, screenshot, or observation into a software note and/or Obsidian Markdown note using role codes, street-separated action lines, confidence levels, and verification targets.
---

# Poker Player Note

## Purpose

Turn a single hand screenshot, hand history, or user observation into:

1. A short note suitable for a poker client player-note box.
2. A structured Markdown note suitable for Obsidian.

Default to online cash-game hands. Do not extend to live tells, handwritten examples, tournaments, or ICM unless the user explicitly asks and supplies enough context.

## Required First Step

Before generating a note, check whether the hand has enough information.

Ask concise follow-up questions if any required item is missing or unclear:

- Villain position and position matchup.
- Villain role: raiser or caller.
- Pot type: SRP, 3BP, or 4BP.
- Flop, turn, and river action line for villain.
- Bet sizes.
- Full board cards.
- Suit details when the user's read depends on flush draws, completed flushes, blockers, or suit interaction.

Do not ask for a read, showdown, or history if the user did not provide one. It is valid to produce a fact-only note with no player tendency.

## Object And Action Rules

- Default note object is villain, written as `V`.
- Record only villain's actions in the action line.
- Separate streets with ` - `.
- Do not write `xx` for a checked-through street; write only villain's action, usually `x`.
- Use `H` for hero only when necessary to avoid ambiguity.

Examples:

```text
xC50 - x - C100
b50 - x - x
xC33 - xR75 - F100
```

## Role Codes

Use these role codes after `V`:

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

Definitions:

- `S` means single-raised pot.
- `3` means 3-bet pot.
- `4` means 4-bet pot.
- `I/O` means in position / out of position.
- `R/C` means last preflop aggressor / preflop caller.

## Software Note Format

Use this compact format:

```text
V [role] [position matchup] [board]: [F action] - [T action] - [R action] [showdown/result if useful]. [short Chinese read + English poker keyword] ([confidence]) [verification target].
```

Examples:

```text
V SOC BBvBTN Q92S-5-2: xC50 - x - C100 w A-high. 听牌没中时 bluffcatch 过宽? (?) 继续验证 completed FD。
```

```text
V SIR BTNvBB Q92S-5-2: b50 - x - x w JTo. Missed draw 未开 river bluff? (?) 继续验证 missed draw runout。
```

Fact-only example:

```text
V SOC BBvBTN Q92S-5-2: xC50 - x - F100. 仅记录行动线，暂无读牌结论。
```

If there is no showdown, omit `w ...` unless `no SD` is useful.

## Markdown Output Format

When the user asks for Markdown or a full note, output:

```markdown
### 软件 note

...

### 事实

- 对象：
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

Use `暂无` where appropriate. Do not invent reads.

## Confidence

Use:

```text
??? = guess, one-off soft clue, reminder only
?   = directional but not confirmed; only affects close decisions
!   = repeated evidence; small reversible adjustment allowed
!!! = cross-session confirmed; stronger exploit allowed, still monitor反制
```

Never upgrade a single hand to a permanent label. If the user gives a subjective read with weak evidence, usually mark it `???`.

## Suit Notation

Use suit notation only when strategically relevant.

Optional notation:

```text
S = card suit interacts with the flush draw
O = card suit does not interact with the flush draw
R = rainbow board
S = two-tone board / flush draw exists
U = flush completed
M = monotone board
S1/S2/S3 = which board card pair forms the two-tone structure
```

Examples:

```text
AKsS   suited AK that matches the board flush draw
AKsO   suited AK that does not match the board flush draw
AS KO  A blocks the flush draw, K does not
44S    pocket pair with one suit interacting with flush draw
Q92S-5-8U  two-tone flop, flush completes by river
Q92S-5SS-8UU  two flush draws on turn; backdoor flush completes river
A72(S1)  top pair can also have flush draw
```

If notation would be confusing, write plain language instead, such as `河牌完成后门同花`.

## Judgment Rules

- Separate fact, user judgment, tentative read, and adjustment.
- If the user provides a read, preserve it but calibrate confidence.
- If the user provides no read, generate a fact-only note and say there is no player tendency yet.
- If critical screenshot information is unclear, ask for clarification before generating.
- Keep software notes short; put nuance in Markdown.
- Prefer Chinese judgment with English poker keywords, e.g. `听牌没中时 bluffcatch 过宽?`.

## Reference

For design rationale and fuller examples, read `references/design.md` when creating or revising this skill, or when the user asks how the skill is intended to work.
