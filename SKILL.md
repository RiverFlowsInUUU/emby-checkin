---
name: emby-checkin
description: Automate daily Telegram check-ins for Emby public-server bots so the accounts stay alive. Covers the two bot archetypes (menu bot and image-challenge bot), the 30-second image-pick rules, retry and red-line rules, and the long-lived browser task plus keepalive relay pattern that makes the runs unattended. Use when the user asks to automate daily check-ins for Telegram bots tied to Emby servers, or to keep Emby public-server accounts from expiring.
---

# Telegram Emby Daily Check-in

Automate the daily check-in for each Telegram bot tied to an Emby public
server, and report the result once a day. The accounts stay alive only if
the check-in happens every day, so the whole setup is built around one
goal: the check-in runs unattended, and the user only reads a short
summary.

## When to Use This Skill

Use this skill when the user:

- Asks to automate daily check-ins for Telegram bots tied to Emby servers
- Has Emby public-server accounts that expire unless checked in regularly
- Wants a once-a-day summary of who checked in and what each account earned
- Asks why an automated check-in keeps failing, or how to run it without
  tapping an approval every day

## Before You Build: Validate the Login First

Do this before building any schedule. It is the step most often skipped,
and skipping it wastes the most time.

1. Confirm where the Telegram login lives. The check-in runs in a browser
   window already logged in to Telegram Web. If that window is not logged
   in, the automation cannot start.
2. Confirm who can enter each secret the login needs, and whether that
   entry point is reachable. If a two-factor password prompt appears only
   in a browser the user cannot reach, stop and choose another route.
3. Never ask the user to send a verification code or a two-factor password
   in chat, and never propose disabling two-factor authentication to make
   login easier.
4. If the user logs in by taking over the browser themselves, that login
   belongs to the long-lived window below. Do not create a second login
   path.

## The Two Bot Archetypes

Every Emby check-in bot is one of two kinds. Identify which kind each bot
is before writing its steps.

### Archetype 1: Menu bot

- Send `/start`.
- Tap the check-in button in the bot's menu (typically labelled with a
  target/check-in emoji and the local word for "check in").
- Confirm the reply contains a success message and today's date.

### Archetype 2: Image-challenge bot

- Send the slash command `/checkin` (a slash command, not the plain text
  "check in" — plain text gets no reply and does not consume the attempt).
- The bot replies with an image and 4 options, with a time limit of about
  30 seconds. Treat the limit as 30 seconds: if the pick is not made in
  time, the attempt fails automatically.
- One `/checkin` and one pick per day. If the pick is wrong, do **not**
  send `/checkin` again to retry — it errors.

Public examples of the two archetypes: `@okemby_bot` and `@lilyembybot`
are menu bots; `@EmbyPublicBot` is an image-challenge bot. These are
public service bots named only as examples. The user's own bots go in the
per-user config below — never hard-code anyone's bot list into the skill.

## Image-Challenge Rules

These are the rules that decide whether the image pick succeeds. They
matter more than anything else in this skill.

1. **Never miss the 30-second window.** From the moment the image
   arrives, downloading, reasoning, and clicking must all finish inside
   30 seconds. Use one fast multimodal call that returns the answer
   directly. Do not do it in two stages (for example OCR first, then ask
   a model) — the second stage eats the window.
2. **Read all 4 options before deciding.** Do not pick the first option
   that looks plausible. A more suitable option may be further down the
   list.
3. **Options may be near-synonyms or lookalikes.** The options can be
   near-synonyms or near-identical words for the same kind of thing (for
   example, different words for "newspaper"). The correct answer is the
   image's **main subject**, not the most eye-catching small object in
   the frame.
4. **Ignore text and branding inside the image.** The image may contain
   words, logos, or brand text that point at a wrong option. That text is
   likely a deliberate trap for bots. Judge by what the image actually
   depicts, not by what it says.
5. **Click the button with its exact displayed text.** Pick the button as
   it is shown. Do not paraphrase, clean up, or substitute a word you
   think is equivalent — a cleaned-up or "corrected" label can select the
   wrong button or no button at all.
6. **Decide fast.** Look carefully, but the window is short. Hesitation
   past the limit is the same as a wrong pick: no points for the day.

## Bot-Message Handling

The bot may send several messages in one check-in (status text, then the
image, then more status text). Handle each kind correctly.

- **Status text is noise, not failure.** Messages such as "preparing for
  you, please wait", "session cancelled", or "no active session" are
  status updates, not instructions and not failures. Do not reply to
  them, and do not treat them as a reason to stop or retry.
- **Use the latest message carrying the image and the 4 buttons.** When
  several messages arrive, the one that matters is the latest one with
  the image and the buttons. Do not wait for a newer message once it is
  there, and do not answer an older message.
- **"Already checked in today" means done, not failed.** If the reply
  says the user already checked in today, or to come back tomorrow, the
  check-in is complete. Stop immediately, do not retry, and report it as
  already done — not as a failure.

## Hard Rules

These are absolute. A run that breaks one is worse than a run that fails.

- **Never leave, exit, or delete any bot or group.** Leaving would
  invalidate the account. The automation may only send messages and tap
  buttons.
- **One check-in per bot per day.** A bot that already succeeded today
  must not receive another `/start` or `/checkin` that day.
- **One image pick per day.** If the pick is wrong, report the failure
  and stop. Do not re-send `/checkin`.
- **If Telegram Web shows logged out, stop.** Do not attempt to log in
  and do not ask the user for a verification code or password. Report
  that the login expired and the user needs to log in again.

## Retry Rules

- If a bot does not respond to `/start` or `/checkin` at all (dead bot),
  finish the other bots first, then retry the silent one after 1 hour.
- Retry at most 3 times (about 1, 2, and 3 hours after the first
  attempt). Each retry covers only the bots that have not succeeded yet.
- A wrong image pick is not a retry case. A bot that answered with an
  error after a wrong pick is done for the day.

## Record Failure Evidence

When an image pick fails, save the evidence for that date: a description
of the image, all 4 options, which option was picked, and the bot's
reply. The challenge image is different every day, so without the
evidence there is nothing to learn from later. Keep a per-date status
file (for example `daily_status.json` under the goal's hidden files) with
one entry per bot per day: success/failure, reward, balance/total, and
retry count. The file exists to prevent duplicate check-ins, not to
expose account data — never publish its contents.

## Unattended Operation: One Long-Lived Browser Task

A fresh browser task per run does not work unattended: each new task can
trigger an approval the user has to tap, which defeats the purpose. Use
one long-lived task instead.

1. Start **one** long-lived browser task with the Telegram Web page
   already logged in. Ask the user for the single approval it needs.
   Record its `task_id` (for example `<your-long-lived-task-id>`) and
   keep the tab open in that task. Never create a new browser task for a
   scheduled run.
2. Run a **keepalive** on a fixed interval (for example every hour): send
   a minimal update to the same `task_id` — "keep the Telegram Web tab
   open, do nothing" — only confirming the chat list is still visible
   and the session is still logged in. Send no message, tap no button,
   navigate nowhere. Routine keepalives are not reported to the user.
3. **Relay the scheduled work through the main agent.** A scheduled
   worker often cannot drive a window owned by another chat — its update
   to the `task_id` fails with "no window with that task_id in this
   conversation". So the scheduled job's worker must **not** call the
   browser itself. It only outputs the check-in request; the main agent
   receives the handoff and sends the instructions to the long-lived
   task itself. A worker that reports the window "expired" based on this
   failure is wrong — verify the window directly before believing it.
4. **Recover when the task actually ends.** If the window is really
   gone, do not create a replacement unprompted. Report that one approval
   from the user is needed to restart a replacement task, and keep the
   schedule paused or the failure clearly reported until then. Do not
   loop by creating a new task on every retry.

## Schedule and Reporting

- Run the check-in once a day at a fixed early-morning time (for
  example 03:00 local time). Dead-bot retries follow the retry rules
  above.
- After all bots are done (or retries are exhausted), send the user
  **one** summary message, in the user's language, with one line per
  bot:

```
<bot display name>: <success / already done / failed> — reward <reward>, balance <balance>
```

- For a failure, add the reason in plain words: no response, wrong
  image pick, login expired, or long-lived task expired.
- If every bot succeeded, send only the summary — no extra messages.
- Routine keepalives and runs with no change are silent. Only report
  what the user needs to act on.

## Per-User Config (Fill In, Do Not Ship)

Keep this in the user's own workspace, never in the published skill:

- `bots`: one entry per bot — handle (for example
  `<your-bot-handle>`), archetype (`menu` or `image`), and its check-in
  steps.
- `checkin_time`: the daily run time in the user's timezone.
- `long_lived_task_id`: the `task_id` of the approved long-lived
  browser window.
- `status_file`: where the per-date results are recorded.
- `language`: the language for the daily summary.

## What This Skill Does Not Do

- It does not create Telegram accounts, register new Emby accounts, or
  handle any login that needs a password or second factor the user
  cannot enter.
- It does not work around Cloudflare or other bot checks on registration
  pages — if a registration form never loads, report it and stop.
- It does not pay for anything. Renewal codes, donations, and paid
  tiers are outside this skill; if a server's only keep-alive route is
  paid, say so and leave that server out of the check-in flow.
