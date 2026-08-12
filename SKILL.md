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
- Villain role: raiser, caller, or (in an unraised limped pot) limper/checker.
- Pot type: limped pot, isolation-raised pot, SRP, 3BP, or 4BP.
- Flop, turn, and river action line for villain.
- Bet sizes.
- Full board cards.
- Suit details when the user's read depends on flush draws, completed flushes, blockers, or suit interaction.

Do not ask for a read, showdown, or history if the user did not provide one. It is valid to produce a fact-only note with no player tendency.

## Screenshot Preflop Reconstruction

When using a screenshot, first reconstruct the preflop action from the visible hand-history panel before assigning pot type, position matchup, or role code. The hand-history panel is authoritative for preflop; do not infer these fields from the table layout, avatar order, hero position on the screen, or your memory of common seat patterns.

- Read every preflop action in chronological order, including Hero's yellow action bubbles.
- Read the complete preflop action chain before assigning a pot type. Do not classify from the final raise count alone or discard earlier limps.
- Identify the first raise/open, then any later re-raise. A later raise over an open is a 3-bet, not a larger open.
- If there is any 3-bet before the flop, the pot type is 3BP or 4BP as appropriate; do not label it SRP.
- If nobody raises after one or more limps, classify the hand as a limped pot, not an SRP.
- If one or more players limp and the first raise then gets called, classify it as an isolation-raised pot. The earlier limp means a limp/caller is not an ordinary SRP caller even though there is only one raise.
- Classify a one-raise pot as an SRP only when the raise is a direct open with no preceding limp.
- A final call amount can be only the extra amount needed to call a 3-bet. Do not infer SRP from `Hero call` unless there was no earlier re-raise.
- Use the seat tags and action labels in the hand-history panel for position matchup. Do not infer `vs blind` only because Hero is at the bottom of the table or because a player avatar sits near a certain edge of the felt.
- Resolve position from the preflop action chain: open position, 3-bettor position, caller position, then assign IP/OOP from that chain.
- If open, 3-bet, caller, blinds, or seat labels are not readable, stop and ask for clarification before writing the note.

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

Definitions:

- `LP` means a limped pot with no preflop raise; because there is no preflop aggressor, use only the IP/OOP distinction.
- `ISO` means an isolation-raised pot: at least one limp occurred before the first raise. `R` is the isolation raiser and `C` is a caller of that raise, including a player who limped and then called.
- `S` means single-raised pot.
- `3` means 3-bet pot.
- `4` means 4-bet pot.
- `I/O` means in position / out of position.
- `R/C` means last preflop aggressor / preflop caller.

Apply pot types in this order after reading the complete chain:

1. A re-raise over the first raise makes the pot 3BP; another re-raise makes it 4BP. Keep the existing `3*` and `4*` role codes even if a limp occurred before the first raise.
2. With no preflop raise, use `LPI/LPO`.
3. With exactly one raise preceded by any limp, use `ISO-*`.
4. With exactly one direct open and no preceding limp, use `S*`.

Examples:

```text
BTN limp, BB check                       -> BTN LPI / BB LPO (not S*)
UTG limp, BB raise, UTG call             -> UTG ISO-IC / BB ISO-OR
BTN open, BB call                        -> BTN SIR / BB SOC
MP open, CO 3-bet, MP call               -> CO 3IR / MP 3OC
```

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

## Street-by-Street Hand Strength

When describing revealed or showdown hole cards, recalculate their relative hand strength separately on every street that was actually dealt and reached.

- Never carry a flop label forward automatically. Compare the hole cards with the complete board available on the flop, turn, and river in turn.
- If the classification changes, state the transition explicitly, preferably as `F TPGK → T/R second pair`.
- Check at least: top pair falling to second or third pair; a pocket pair gaining or losing overpair status; two pair being counterfeited; a straight or flush completing; a paired board changing relative strength; kicker relevance changing; and a draw completing or expiring.
- Track made-hand class and draw state separately when both matter. Do not describe a completed draw as though the earlier draw label still applies.
- A single hand-strength phrase may cover several streets only after confirming that every later actual board card leaves that classification unchanged. For example, `F/T/R overpair` is valid for `AhAd` on `Ks7c2d-3h-9s`.
- If an accurate transition would make the short note unclear or cannot be established confidently, omit the hand-strength summary. Keep the hole cards, board, and action line rather than applying a wrong flop label to all streets.
- After a fold, ignore any software-displayed rabbit turn or river cards. Evaluate only the last street actually reached; rabbit cards cannot update hand strength, draws, the board string, or the read.

Corrected example:

```text
V 3IR COvUTG 2d7cJc-Qh-9h: x - x - x w KdJd. F TPGK → T/R second pair，三街 check back。仅记录行动线，暂无稳定读牌。
```

Do not write `拿 TPGK 三街 check back` for this hand: the queen on the turn makes the pair of jacks second pair.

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
