# env-key-allow

People writing a .env.example from the real keys.

Every key is one the app reads. Values stay out of the list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/env-key-allow
```

Manual:

```bash
cp -r skills/env-key-allow ~/.claude/skills/env-key-allow
```

## Command

```bash
python skills/env-key-allow/scripts/check.py check skills/env-key-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
