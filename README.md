# pool-range

People keeping a pool inside the database cap.

The size is an integer from 1 to 50.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pool-range
```

Manual:

```bash
cp -r skills/pool-range ~/.claude/skills/pool-range
```

## Command

```bash
python skills/pool-range/scripts/check.py check skills/pool-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
