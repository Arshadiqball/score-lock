---
name: score-lock
description: "Checks that the score is the number on the eval sheet. Use when writing an eval summary."
license: MIT
---

# Eval score

The score is the number on the eval sheet.

This is for People reporting a score that is already on the eval sheet. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "sheet eval score 92",
  "anchor": "eval score",
  "draft": "The eval score is 92."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
