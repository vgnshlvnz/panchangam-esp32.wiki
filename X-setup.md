# X (Twitter) setup

The firmware posts the day's panchangam to X right after the Slack post. It
signs each request with **OAuth 1.0a** user-context credentials that you set in
menuconfig. They end up in the flashed image via the gitignored `sdkconfig`;
they are never in the repository.

Status: verified on the board. It posted a real tweet (`HTTP 201`, tweet id
logged). The bad-token 401 Slack alert has not been exercised yet.

## Why OAuth 1.0a

`POST /2/tweets` rejects OAuth 2.0 application-only (bearer) tokens with
`403 Unsupported Authentication`. A long-lived credential that works for a daily
post is the OAuth 1.0a set below. (An OAuth 2.0 user-context token also works
but expires after about 2 hours.)

## What you need

In the X developer portal, for your app:

1. Set **User authentication settings** to **Read and write**.
2. Generate the **API key and secret** and the **access token and secret**.
   Generate them *after* setting Read and write, or the tokens stay read-only.

## Configure

```sh
cd firmware
idf.py menuconfig   # Panchangam Configuration
```

| Option | Notes |
|---|---|
| X OAuth 1.0a API key (consumer key) | Secret |
| X OAuth 1.0a API secret (consumer secret) | Secret |
| X OAuth 1.0a access token | Secret |
| X OAuth 1.0a access token secret | Secret |

All four must be set, otherwise X is skipped with a log line and Slack still
posts. `sdkconfig` is gitignored; `sdkconfig.defaults` holds empty placeholders.
`X_OAUTH2_CLIENT_ID` and `X_OAUTH2_CLIENT_SECRET` also exist but are unused.

## What happens each day

After the Slack post, X can never block or delay it:

1. `POST https://api.x.com/2/tweets` with `{"text": "..."}`, an
   `Authorization: OAuth ...` header (HMAC-SHA1; the JSON body is not signed),
   and TLS via the ESP-IDF certificate bundle.
2. The log shows the HTTP status and the tweet id (`tweet posted: HTTP 201, id ...`).

Failure handling:

- **401:** no retry. A Slack alert says "X post failed: 401 Unauthorized. The
  access token may have expired. Update the X_OAUTH1_* credentials." X is
  skipped until the next day's post.
- **403 with duplicate content:** logged, not retried.
- **Anything else (5xx, network):** one retry after 60 seconds, then a Slack
  alert with the status code.
- **Credentials missing:** X is skipped with a log line.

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

Enable **Post once right after time sync** in menuconfig, then build and flash.
This posts to Slack and to X (a real, public post) on every boot, and X rejects
an identical text on the same day as a duplicate. Turn it off again afterwards.

## Troubleshooting

- **`X_OAUTH1_* credentials are not all set; skipping X`:** one of the four values is empty.
- **HTTP 401:** a credential is wrong or revoked. Regenerate and update menuconfig.
- **HTTP 403 `Unsupported Authentication`:** the credentials are an OAuth 2.0 app-only token, not the OAuth 1.0a set.
- **HTTP 403 other:** check that the app has **Read and write** permission and that the access token was generated after that change. Also check your API plan allows posting.
- **Plain-text storage:** the credentials are in the flashed image and are not encrypted (flash encryption is not enabled). Anyone with the board can read them.
