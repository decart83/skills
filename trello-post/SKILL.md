---
name: trello-post
description: >-
  Add cards to the user's Trello board by emailing Trello's create-by-email
  address. Use whenever the user wants to add a task, card, note, reminder, or
  to-do to Trello, or says things like "post to Trello", "add to my board",
  "make Trello cards", "put this on the board", or "turn this list into Trello
  cards". Each email creates one card: the subject becomes the card title and
  the body becomes the card description.
---

# Post to Trello

Create Trello cards by sending email to the board's create-by-email address.
One email = one card. **Subject = card title. Body = card description.**

## Board address

> **Note:** The real create-by-email address is a secret (it acts like a write
> password for the board) and has been redacted from this public repo. Replace
> the placeholder below with your actual address, which you can find in Trello:
> **Board menu → Settings → Email-to-board**.

```
YOUR_BOARD_EMAIL_TOKEN@boards.trello.com
```

## How to send

Send each card as a separate email via a prefilled Gmail compose window, using
the Claude in Chrome extension (or any logged-in email client).

1. Build the compose URL (URL-encode subject and body; the `+` in the address
   must be `%2B`, spaces `%20`, newlines `%0A`, commas `%2C`, quotes `%22`,
   parens `%28`/`%29`, apostrophes `%27`):

   ```
   https://mail.google.com/mail/?view=cm&fs=1&to=<BOARD_EMAIL>&su=<TITLE>&body=<DESCRIPTION>
   ```

2. `navigate` the Chrome MCP tab to that URL.
3. `wait` ~5 seconds for the compose window to fully load.
4. `find` the "Send button", then click it.

### IMPORTANT — the send-click quirk

Gmail's Send button often swallows the first click as a *hover* (you'll see the
"Send (⌘Enter)" tooltip and the compose stays open). It only fires on a
**second standalone click after a real gap**. Reliable rhythm:

- click Send → `screenshot` → if compose still open, click Send again → `screenshot`
- Repeat until you see the **"Message sent"** toast (or the compose tab closes).
- Do NOT batch the clicks together — back-to-back clicks in one `browser_batch`
  register as hover only and never send. Each click must be its own call with a
  screenshot (or short wait) between.
- The keyboard shortcut `cmd+Enter` does **not** reliably send here. Don't rely on it.

The standalone compose tab auto-closes a few seconds after a successful send, so
for the next card start a fresh `navigate` (omit tabId to auto-create a tab).

## Routing to lists

Email-to-board drops every card into the board's **single default list** — it
cannot target a specific list/column. If the user assigns cards to particular
lists, note the intended list in the card description (e.g. append `(Kids To-Do)`)
and tell the user they'll need to drag cards into the right lists afterward.

## Verify when done

Sends are easy to miss (drafts get left behind silently). After sending, always
verify: navigate to
`https://mail.google.com/mail/u/0/#search/to%3Aboards.trello.com`
and confirm the result count matches the number of cards you intended to create,
and that each title appears. Resend any that are missing. Mention any stray
drafts the user may want to clear from their Drafts folder.

## Multiple cards

When the user gives a list, parse it into discrete cards (title + description)
first, confirm the breakdown if it's ambiguous, then send them one by one using
the loop above.
