---
name: emby-checkin
description: Automate daily Telegram check-ins for Emby public-server bots so the accounts stay alive. Covers the two bot archetypes (menu bot and image-challenge bot), the probe-first daily flow, the 30-second image-pick rules, retry and red-line rules, and the local-Chrome open-check-close setup with a persistent profile that makes runs unattended. Also documents why the earlier cloud-browser route was abandoned. Use when the user asks to automate daily check-ins for Telegram bots tied to Emby servers, or to keep Emby public-server accounts from expiring.
---

# Telegram Emby Daily Check-in

Automate the daily check-in for each Telegram bot tied to an Emby public
server, and report the result once a day. The accounts stay alive only if
the check-in happens every day, so the whole setup is built around one
goal: the check-in runs unattended, and the user only reads a short
summary.

**Current method (2026-12): local Chrome with a persistent profile,
opened for the check-in and closed right after.** The earlier
cloud-browser method is documented below under "Why the Cloud-Browser
Route Was Abandoned" — read it before choosing a route, because its
failure modes are the reason this skill looks the way it does.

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

1. Confirm where the Telegram login lives and who controls that storage.
   If the login data sits in an environment you cannot back up or
   inspect (for example a hosted cloud browser profile), it can vanish
   without warning — see the abandoned-route section.
2. Confirm who can enter each secret the login needs, and whether that
   entry point is reachable. If a two-factor password prompt appears
   only in a browser the user cannot reach, stop and choose another
   route (the one-time remote-desktop login below exists for exactly
   this).
3. Never ask the user to send a verification code or a two-factor
   password in chat, and never propose disabling two-factor
   authentication to make login easier.

## The Two Bot Archetypes

Every Emby check-in bot is one of two kinds. Identify which kind each bot
is before writing its steps.

### Archetype 1: Menu bot

- Send `/start`.
- Tap the check-in button in the bot's menu (typically labelled with a
  target/check-in emoji and the local word for "check in").
- Confirm the reply contains a success message and today's date.
- Record the reward and balance, reading the balance digit by digit —
  a misread balance hides periodic keep-alive deductions and makes
  later reconciliation impossible.

### Archetype 2: Image-challenge bot

- Send the slash command `/checkin` (a slash command, not the plain text
  "check in" — plain text gets no reply and does not consume the attempt).
- The bot replies with an image and 4 options, with a time limit of about
  30 seconds. Treat the limit as 30 seconds: if the pick is not made in
  time, the attempt fails automatically.
- One `/checkin` and one pick per day. If the pick is wrong or the
  attempt times out, do **not** send `/checkin` again — it errors, and
  the day is done.
- The feature may be switched off server-side for stretches (the bot
  replies that check-in is closed pending an announcement). That is
  not a failure: record one line, do not re-send, try again tomorrow.

Public examples of the two archetypes: `@okemby_bot` and `@lilyembybot`
are menu bots; `@EmbyPublicBot` is an image-challenge bot. These are
public service bots named only as examples. The user's own bots go in the
per-user config below — never hard-code anyone's bot list into the skill.

## Image-Challenge Rules

These rules decide whether the image pick succeeds.

1. **All preparation happens before `/checkin`.** Conversation open, in
   focus, page fully loaded, cursor at the input box, network stable.
   After sending `/checkin` there is no time to go find the conversation
   or scroll.
2. **Decide on the spot, in the browser.** The image and its 4 options
   are judged where they appear and the button is clicked immediately.
   Never send the image back to an orchestrating agent and wait for its
   decision — that round trip alone can eat the 30-second window.
3. **Read all 4 options before deciding.** Do not pick the first option
   that looks plausible. A more suitable option may be further down the
   list.
4. **Accuracy before speed.** 30 seconds is a ceiling, not a target.
   A total of about 15–17 seconds is fine. Never sacrifice accuracy to
   save a few seconds; a fast wrong pick and a timeout cost the same
   day.
5. **The answer is the main subject.** Options may be near-synonyms or
   lookalikes. Pick what the image is actually of, not the most
   eye-catching small object in the frame.
6. **Ignore text and branding inside the image.** Words and logos in
   the picture may point at a wrong option — that text is likely a
   deliberate trap for bots. Judge by what the image depicts, not by
   what it says.
7. **Click the button with its exact displayed text.** Do not
   paraphrase or substitute a word you think is equivalent.

## Bot-Message Handling

- **Status text is noise, not failure.** Messages such as "preparing
  for you, please wait", "session cancelled", or "no active session"
  are status updates, not instructions and not failures.
- **Use the latest message carrying the image and the 4 buttons.**
- **"Already checked in today" means done, not failed.** Stop, do not
  retry, report it as already done.
- **"Check-in feature closed" means wait for tomorrow.** Record it in
  one line, do not re-send, do not raise a failure alarm.

## Hard Rules

These are absolute. A run that breaks one is worse than a run that fails.

- **Never leave, exit, block, or delete any bot or group tied to a
  keep-alive account.** Leaving would invalidate the account. The
  automation may only send messages and tap buttons. Cleaning up
  failed-registration bots or accidental joins is a separate, manual
  action that needs the user's explicit authorization each time.
- **One check-in per bot per day.** A bot that already succeeded today
  must not receive another `/start` or `/checkin` that day.
- **One image attempt per day.** One `/checkin`, one pick. Wrong pick,
  timeout, or feature-closed: stop, record, retry tomorrow.
- **If Telegram shows logged out, stop.** Do not attempt to log in, do
  not ask the user for a verification code or password, and **never
  clear site storage** to "fix" it — clearing destroys whatever session
  data remains. Report once and wait for the user to re-login.

## Retry Rules

- If a bot does not respond at all (dead bot), finish the other bots
  first, then retry the silent one after 1 hour.
- Retry at most 3 times, covering only bots that have not succeeded.
- A wrong image pick, a timeout, and a feature-closed reply are not
  retry cases.

## Record Failure Evidence

When an image pick fails, save the evidence for that date: a description
of the image, all 4 options, which option was picked, and the bot's
reply. Keep a per-date status file (for example `daily_status.json`)
with one entry per bot per day: success/failure, reward, balance/total,
retry count. The file prevents duplicate check-ins; never publish its
contents.

## Why the Cloud-Browser Route Was Abandoned

The first version of this skill ran the check-in in a hosted cloud
browser: one long-lived browser task kept open with an hourly keepalive
heartbeat. It worked for days at a time and then failed in ways that
could not be engineered around, because the environment was never under
our control. Recorded here so nobody rebuilds it by accident.

What went wrong, and why:

- **The window expires on the host's schedule, not yours.** The
  long-lived task died after about 5.5 days; an idle window closes
  after roughly 2 hours, so an hourly keepalive heartbeat was needed
  just to stay alive. When the task did expire, reopening needed a
  manual approval tap from the user, and the approval card offered no
  "always allow" — so "unattended" really meant "unattended until the
  next expiry".
- **The login data was not ours to protect.** Telegram Web keeps its
  session in the browser profile's IndexedDB (not in cookies or
  localStorage). In the cloud browser that profile could not be backed
  up, inspected, or restored. One evening the login was simply gone:
  reopening showed the QR/phone login page, and a careful read-only
  reopen the next day did not self-heal. The most likely causes are a
  half-written or corrupted IndexedDB that Chrome then deleted and
  rebuilt, or partial loss of the cloud profile's persisted state; a
  server-side session kick by Telegram is possible but less likely.
  Either way there was no recovery path — and clearing storage, the
  usual folk remedy, would only have destroyed what remained.
- **Wrong-browser traps.** Starting a browser task without explicitly
  naming the cloud browser could land the session in the user's phone
  browser, which has no Telegram login, and the check-in silently
  became a login page.
- **Page-state failures hit the timed step.** Telegram Web's
  "Updating"/reconnecting states and image-download failures are
  client/network issues no browser choice eliminates; when the
  challenge image stayed a blurry thumbnail, the 30-second window
  expired with no pick made.
- **Decision round trips blew the time limit.** Sending the challenge
  image back to an orchestrating agent for a decision, then clicking,
  took longer than 30 seconds at least once — the correct answer was
  known but never clicked in time.

Conclusion: a check-in that must run every day cannot depend on a
browser environment whose lifetime, storage integrity, and reopening
permissions are controlled by someone else. The fix is to own the
browser and its profile.

## Current Method: Local Chrome, Open–Check–Close

Run a real Chrome on a machine you control, with the Telegram login in a
persistent profile directory on disk. Open it for the check-in, close it
immediately after. No resident browser, no keepalive.

### Setup

- **Pinned versions.** Chrome for Testing at a fixed version (not an
  auto-updating system Chrome, whose behavior can change overnight),
  driven by a fixed-version automation CLI (for example
  `chrome-devtools-mcp` pinned, not `@latest`).
- **Fixed persistent profile.** Always pass an explicit user-data
  directory (for example `--userDataDir=<fixed-path>`). Automation
  tools default to an isolated temporary profile that is wiped every
  run — with the default, the login disappears every time. The profile
  directory *is* the login credential: restrict its permissions
  (mode 700), never share it, back it up (below).
- **Minimal footprint.** Headless, single tab, small viewport
  (for example 1024×768), GPU/extensions/audio off, renderer process
  limit 1, usage statistics off, and navigation restricted to
  `https://web.telegram.org/*`. In containers add `--no-sandbox` and
  `--disable-dev-shm-usage`. Do not use `--single-process`.
- **Egress.** If the host has no direct internet egress, Chrome may
  need a local forwarding proxy bridge that exists only while Chrome
  runs. Keep any proxy credentials out of files and logs: read them
  from the environment at runtime, strip them before use, never print
  them.
- **Memory test before switching.** On a small VM, headless Chrome's
  peak can approach or exceed free memory. Do an empty-load test first
  (open the Telegram login page, sample memory, close gracefully,
  reopen on the same profile) and only proceed if the host survives it
  with headroom. Logged-in use with chats and images uses more than
  the empty test.

### First Login (One Time, by the User)

The login must be entered by the user personally — phone number,
verification code, and two-factor password go only into the Telegram
page, never into chat, scripts, or files.

- **QR-screenshot login does not work.** The QR token expires in about
  30 seconds and refreshes, the same phone cannot scan its own screen,
  and with two-factor authentication enabled the web client still asks
  for the password after scanning.
- **Use a one-time remote desktop.** Start a virtual display
  (Xvfb/Xtigervnc) with headed Chrome on the same persistent profile,
  expose it through noVNC bound to localhost, and reach it through a
  one-time tunnel link protected by a random temporary password. Keep
  the window short (about 15 minutes). The user opens the link, logs
  in by phone number, and tells you when done.
- **Close everything immediately after.** Kill the tunnel and noVNC
  first, then close Chrome gracefully (below), delete the temporary
  password file, and back up the whole profile. Verify persistence by
  reopening headless on the same profile and confirming the logged-in
  chat list appears — read-only, clicking nothing.

### Daily Run

1. **Open and warm up.** Start Chrome on the persistent profile, open
   Telegram Web, confirm the logged-in chat list. Wait for loading and
   any "Updating"/reconnecting state to finish and the network to be
   stable (about 5 minutes of warm-up before the check-in time works
   well). Never check in the moment the page opens.
2. **Menu bots first, as probes.** Check in the menu bots, confirming
   success and today's date, recording rewards and balances. They are
   the canary: if they fail, the environment is not healthy.
3. **Verify images load.** Open another chat/group and confirm images
   render as clear originals. Only with probes green, no Updating,
   and images loading do you touch the image bot.
4. **Image bot, fully prepared.** Conversation open, input focused,
   then one `/checkin`. Judge the image on the spot with the rules
   above and click. Feature-closed reply: one line in the summary,
   retry tomorrow.
5. **Close gracefully, every time.** Close the tab, wait 30–60 seconds
   for IndexedDB writes to land, exit Chrome normally, and confirm the
   process has fully ended. **Never `kill -9`** — a hard kill is how
   you get the half-written session that killed the cloud route.
6. **Back up after exit.** Only once Chrome has fully exited, copy the
   entire profile directory to a timestamped backup, keeping several
   generations. Backing up a running profile copies a moving target.
   Restore by copying a backup to a fresh directory before launch;
   never run the original and a copy at the same time.

### Schedule and Reporting

- Run once a day at a fixed early-morning time (open a few minutes
  early for warm-up). Dead-bot retries follow the retry rules.
- After all bots are done, send **one** summary in the user's language:
  per bot, success / already done / feature closed / failed, reward,
  and balance/total, plus any expiry-date change the bot reported.
- If a bot's expiry notice is just a reminder with automatic
  coin-deduction renewal (confirm the mechanics with the user — they
  often know), record the date only. Do not open renewal menus or
  spend coins.
- Routine runs need no extra messages beyond the summary.

## Alternatives Evaluated (Not Recommended as the Main Route)

- **MTProto userbot (Telethon/tg-signer style).** Technically the
  steadiest login — a session file has no browser to lose — but the
  account risk is asymmetric: unofficial-client automation can draw
  observation or a ban, and no source guarantees a low-frequency
  check-in is safe. One session file must also live in exactly one
  process; duplicating it invalidates the auth key permanently. Only
  with the user's informed, explicit acceptance of the ban risk.
- **Telegram Desktop (Linux) GUI automation.** Official client, single
  `tdata` directory to back up, but no automation API and no DOM:
  button clicks become screenshot/template/coordinate work and result
  reading becomes OCR. The 30-second image challenge gets slower and
  less accurate than in a browser, where button text and the original
  image are directly readable.
- **Playwright `storageState`.** Cannot carry the Telegram Web login:
  it lives in IndexedDB, which `storageState` does not capture. Any
  browser route must persist the whole profile directory, and must pin
  one Telegram Web version (the A and K clients have separate storage
  and authorizations).
- **Browser sidebar extensions.** Interactive by design, with no
  documented scheduled, unsupervised, zero-approval operation, and
  they require the user's own computer and Chrome to be always on.
  A manual backup at most.
- **LLM-driven browser agents for the timed step.** Per-step agent
  latency makes the 30-second image window unreliable. Deterministic
  navigation plus one fast multimodal judgment call is the shape that
  fits.

## Honest Risks of the Current Method

Do not oversell this setup. It is the best state reached so far, not a
proven months-unattended system.

- **Memory is tight on small hosts.** Empty-load tests pass; logged-in
  peaks are higher. Watch the first days of runs.
- **Telegram Web can change.** Redesigns, Updating/reconnecting
  states, and image-download failures are outside your control and can
  still cost a day.
- **Server-side session kicks still require re-login.** No browser
  choice prevents Telegram from revoking a session; recovery is the
  one-time remote-desktop login again.
- **Half-written profile risk is reduced, not eliminated.** Graceful
  close plus cold backups make it unlikely; a host hard-kill, VM
  sleep, or snapshot rollback can still truncate unflushed writes.
- **Prove it over time.** A clean week of unattended daily runs is
  evidence; one successful trial is not.

## Per-User Config (Fill In, Do Not Ship)

Keep this in the user's own workspace, never in the published skill:

- `bots`: one entry per bot — handle, archetype (`menu` or `image`),
  and its check-in steps.
- `checkin_time`: the daily run time in the user's timezone.
- `profile_dir` and `backup_dir`: the persistent Chrome profile and
  its timestamped backups.
- `status_file`: where the per-date results are recorded.
- `language`: the language for the daily summary.

## What This Skill Does Not Do

- It does not create Telegram accounts, register new Emby accounts, or
  handle any login secret the user cannot enter themselves.
- It does not work around Cloudflare or other bot checks on
  registration pages — if a registration form never loads, report it
  and stop.
- It does not pay for anything. Renewal codes, donations, and paid
  tiers are outside this skill; if a server's only keep-alive route is
  paid, say so and leave that server out of the check-in flow.
- It does not publish account data. Balances, status files, profile
  backups, and subscription details stay in the user's workspace.
