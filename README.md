# header-allow

People naming headers the API documents.

Every header is in the spec.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/header-allow
```

Manual:

```bash
cp -r skills/header-allow ~/.claude/skills/header-allow
```

## Command

```bash
python skills/header-allow/scripts/check.py check skills/header-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
