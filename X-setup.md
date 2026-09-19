# X (Twitter) setup

The firmware can post the day's panchangam to X after the Slack post. It uses
OAuth 2.0 with a refresh token (a confidential client). The credentials live in
the board's flash (NVS), set from the serial console; they are never in the
repository or in `sdkconfig`.

Status: the formatter, the host tests and the firmware build are done, and the
board boots with the console working and skips X cleanly when no credentials are
set. The live refresh-and-post cycle against the X API has **not** been run yet;
this page describes what the code does, not a verified end-to-end run.

## What you need

An X developer app that is a **confidential client** (it has a client secret),
with OAuth 2.0 enabled and these scopes: `tweet.read`, `tweet.write`,
`users.read`, `offline.access` (the last one is what makes a refresh token
possible). Your API plan must allow posting.

You need three values:

| Value | What it is |
|---|---|
| client id | The app's OAuth 2.0 client ID |
| client secret | The app's OAuth 2.0 client secret |
| refresh token | Obtained once by authorising the app for your account (authorization-code flow with PKCE). Keep the newest one. |

Getting the first refresh token is done outside the firmware, with X's OAuth 2.0
authorisation-code flow.

## Seed the credentials

Open the serial console (the board's USB-serial port, 115200 baud):

```sh
cd firmware
idf.py -p /dev/ttyACM0 monitor
```

At the `panch>` prompt:

```
x_set_client_id <client id>
x_set_secret <client secret>
x_set_refresh <refresh token>
x_status
```

`x_status` shows which values are set and their lengths, never the values.
The console echoes what you type, so do this on a private machine. Other
commands: `x_clear` (erase all three), `help`.

Note: `/dev/ttyACM0` on this board is a USB-serial bridge to UART0, not the
chip's native USB port, so the console runs on UART.

## What happens each day

After the Slack post, once a day:

1. **Refresh:** `POST https://api.x.com/2/oauth2/token` with `grant_type=refresh_token` and HTTP Basic auth (client id and secret).
2. **Persist:** X rotates the refresh token on every use. The new one is written to NVS and committed **before** anything else.
3. **Post:** `POST https://api.x.com/2/tweets` with the new access token.

The access token is never kept; the next day starts with a fresh refresh.

Failure handling:

- **`invalid_grant`** (token rejected): no retry, X is skipped, and a Slack message asks you to re-seed with `x_set_refresh`.
- **Duplicate content:** logged, not retried.
- **Any other failure:** at most one retry.
- **Credentials missing:** X is skipped with a log line; Slack still posts.

## The text

Latin names, no URLs, at most 280 weighted characters (emoji count as 2). If
the full text is too long, karana is dropped first, then yoga. Example:

```
🌙 Panchangam 2026-09-20, Ravivara
Sunrise 07:03 Sunset 19:10
Tithi: Shukla Navami 17:57-20:22, Shukla Dashami 20:22-22:31
Nakshatra: Purva Ashadha 04:13-07:04
Yoga: Saubhagya 16:59-17:52, Shobhana 17:52-18:35
```

Times are MYT (UTC+8).

## Testing without waiting for the schedule

`x_cycle [day_offset]` runs one refresh-then-post cycle now, for today plus
`day_offset` days, and posts to X only (not Slack):

```
x_cycle 0     # today's text
x_cycle 1     # tomorrow's text
```

Both are real, public posts to the connected account. Use different offsets:
X rejects an identical text as a duplicate, so posting `x_cycle 0` twice
exercises the refresh but not the post.

To check that the refresh token survives a reboot: run `x_cycle 0`, reset the
board, then run `x_cycle 1`. If the second cycle refreshes and posts, the token
was persisted.

## Troubleshooting

- **`X credentials not set in NVS; skipping X`:** run `x_status`, then the missing `x_set_*` command.
- **`refresh: HTTP 400 error=invalid_grant`:** the refresh token is used up or revoked. Get a new one and run `x_set_refresh`.
- **Refresh fails with another `error=`:** the log shows X's error text; check the client id and secret.
- **Tweet HTTP 401 or 403 (not duplicate):** check the app permissions, the `tweet.write` scope and your API plan.
- **Refresh worked but the response was lost:** X may already have rotated the token, so the stored one is dead. Re-seed with `x_set_refresh`.
- **Stored in plain text:** NVS is not encrypted (flash encryption is not enabled). Anyone with the board can read the secrets from flash.
