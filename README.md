# sudo-review

People reviewing commands sudo may run.

Every command is on the allow list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sudo-review
```

Manual:

```bash
cp -r skills/sudo-review ~/.claude/skills/sudo-review
```

## Command

```bash
python skills/sudo-review/scripts/check.py check skills/sudo-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
