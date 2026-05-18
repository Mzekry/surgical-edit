# surgical-edit

A Claude Code skill that constrains Claude to make only the minimal, targeted change you ask for — nothing more, nothing less.

## What it does

When active, Claude will:
- Only edit the specific section, element, line, or component you point to
- Never touch anything outside the specified scope without asking for your confirmation first
- Work on **any content type**: code, UI components, screen layouts, button labels, text copy, styles, colors, config values, and more
- Recognize scope from pasted code, quoted text, attached screenshots, or named elements ("this button", "this function", etc.)

## How to install

Download `surgical-edit.skill` and double-click it to install in Claude Code.

## When it triggers

Say things like:
- "just fix this part"
- "only change X, don't touch anything else"
- "edit only what I mentioned"
- "only the content in the screenshot"
- "fix this function/button/screen/label only"

Or attach a screenshot pointing at something specific.

## Confirmation before going further

If Claude needs to touch something outside your specified scope to make the fix work, it will ask first:
> "To fix this, I'd also need to change X in Y. Should I go ahead?"
