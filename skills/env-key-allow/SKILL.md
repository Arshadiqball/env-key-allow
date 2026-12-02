---
name: env-key-allow
description: "Checks that every example key is one the app reads. Use when writing .env.example or a deploy checklist."
license: MIT
---

# Env example keys

Every key is one the app reads. Values stay out of the list.

This is for People writing a .env.example from the real keys. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "INVOICE_LIMIT",
    "LOG_LEVEL",
    "DATABASE_HOST"
  ],
  "used": [
    "INVOICE_LIMIT",
    "LOG_LEVEL"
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

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
