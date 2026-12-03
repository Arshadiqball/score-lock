# score-lock

People reporting a score that is already on the eval sheet.

The score is the number on the eval sheet.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/score-lock
```

Manual:

```bash
cp -r skills/score-lock ~/.claude/skills/score-lock
```

## Command

```bash
python skills/score-lock/scripts/check.py check skills/score-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
