---
name: alt-text-noun
description: "Alt text stays within 140 characters, names the subject, and does not start with image of or picture of. Use when writing alt text or an image description."
license: MIT
---

# Alt text

140 characters or fewer. The subject words appear. It does not start by saying it is an image.

This is for People writing alt text that says image of. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Say what is in the picture, in the subject's words.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "subject": "red receipt",
  "alt": "A red receipt on a wood desk, total circled in pen."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the alt text.

Ask: Ship it, or change it?
