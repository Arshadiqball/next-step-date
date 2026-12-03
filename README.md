# next-step-date

People leaving a deal with a dated next step.

The next step names an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/next-step-date
```

Manual:

```bash
cp -r skills/next-step-date ~/.claude/skills/next-step-date
```

## Command

```bash
python skills/next-step-date/scripts/check.py check skills/next-step-date/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
