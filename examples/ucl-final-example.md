# Example output — UCL Final 2026

PSG vs Arsenal · UEFA Champions League Final
Puskás Arena, Budapest · 2026-05-30 18:00 CET

Produced by SportMind MCP server
T-48h · 2026-05-28 · All five layers loaded

---

## Pre-match signal

```
DIRECTION:          PSG (HOME — administrative)
ADJUSTED SCORE:     55
CONFIDENCE:         MEDIUM
ACTION:             ENTER
SMS:                100

MODIFIERS APPLIED:
  Macro modifier:   ANXIETY ×1.00
  Venue modifier:   NEUTRAL — no true home advantage
  Athlete modifier: applied within adjusted score

FLAGS:
  lineup_unconfirmed:    false
  macro_override_active: false
  neutral_venue:         true
  path2_active:          true ($AFC)
```

---

## T-24h update

```
ADJUSTED SCORE:     56-57
Reason: Hakimi and Dembélé both confirmed fit and in squad.
        Both DSM gates cleared.
        Ben White OUT confirmed.
        Signal locked at T-24h.
```

---

## T-2h update

```
ADJUSTED SCORE:     58
CONFIDENCE:         MEDIUM-HIGH

Hakimi confirmed starting — HIGH RISK fully resolved.
Kvaratskhelia vs Mosquera identified as structural PSG advantage.
Dembélé confirmed starting.
Arsenal: Mosquera starts at right back — inexperienced at this level.
Signal locked. No further gates.
```

---

## $AFC FTP PATH_2

```
TOKEN:              $AFC Arsenal Fan Token
STATUS:             ACTIVE — Model 2 PATH_2
PRE-LIQUIDATION:    ~111,500 $AFC at T-48h

WIN (Arsenal): proceeds buy back and burn $AFC from secondary market
LOSS (Arsenal): $AFC tokens minted to treasury — supply increases
DRAW: no supply event — 0 burned, 0 minted

Note: This is the FIRST UCL Final where a live FTP supply event
mechanism fires based on the match result.
```

---

## Result

```
RESULT:             PSG win 4-3 on penalties (1-1 AET)
DIRECTION:          CORRECT ✓
CALIBRATION RECORD: #130

$AFC PATH_2 outcome: LOSS → MINT EVENT
~111,500 $AFC minted to treasury
```

Full record: sportmind.dev/first-record/

---

## What this demonstrates

- All five layers loaded (SMS 100)
- Neutral venue correctly identified — home advantage modifier = 0
- FTP PATH_2 active flag set at T-48h
- Signal updated at T-24h and T-2h as lineup information confirmed
- Direction CORRECT despite: neutral venue, extra time, near-equal squads
- MEDIUM-HIGH confidence was appropriate — 120 minutes + penalties confirmed genuine closeness

---

*SportMind MCP Server · MIT License · sportmind.dev*
