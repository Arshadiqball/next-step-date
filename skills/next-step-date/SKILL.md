---
name: next-step-date
description: "The next step has an owner on the roster and a date on or after today. Use when writing the next step, a CRM task, or a deal follow-up."
license: MIT
---

# Next step date

The next step names an owner on the roster and a date on or after today.

This is for People leaving a deal with a dated next step. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say the step, who owns it, and the date.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Book the scope review",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the step.

Ask: Ship it, or change it?
