# Slack setup

The firmware posts the daily panchangam to a Slack Incoming Webhook. This page
walks through creating the webhook, testing it, and putting it into the firmware.

## 1. Create a Slack app with an Incoming Webhook

1. Go to https://api.slack.com/apps and click **Create New App**, then **From scratch**.
2. Name it (for example "Panchangam") and pick your workspace.
3. In the left sidebar, open **Incoming Webhooks** and switch **Activate Incoming Webhooks** on.
4. Click **Add New Webhook to Workspace**, choose the channel to post in, and click **Allow**. If your workspace restricts app installs, an admin may need to approve it.
5. Copy the webhook URL. It looks like `https://hooks.slack.com/services/T.../B.../...`. Treat it as a secret, because anyone with it can post to that channel.

## 2. Test the URL from your computer first

```sh
curl -X POST -H 'Content-type: application/json' \
  --data '{"text":"Hello from Panchangam"}' \
  'https://hooks.slack.com/services/T.../B.../...'
```

It should print `ok`, and the message should appear in the channel. If it does,
the URL is good. Any Slack-side problem shows up here rather than on the board.

## 3. Put the settings into the firmware

```sh
cd firmware
idf.py menuconfig
```

Open **Panchangam Configuration** and set:

- **Wi-Fi SSID** and **Wi-Fi password**. The ESP32 needs a 2.4 GHz network.
- **Slack Incoming Webhook URL**: paste the URL.
- **Post once right after time sync (connectivity test)**: turn this on for the first run.

These land in `firmware/sdkconfig`, which is gitignored, so they won't be committed.
If you run `idf.py set-target` again it regenerates `sdkconfig` and resets these
settings, so run it before `menuconfig`.

## 4. Flash and check

```sh
idf.py -p /dev/ttyACM0 flash monitor
```

Use your board's serial port. In the log, look for `time synced`, then the
message text, then `Slack HTTP 200`. The message should also appear in the
channel. Its astronomy values are real, because the firmware uses the core in
`core/panchangam.c`, not a stub.

## 5. Switch to normal operation

Turn the boot-post option off again in `menuconfig` and reflash. The board will
then post daily at 05:30 MYT (or the time set in **Daily post hour / minute**).

## If it doesn't work

- **HTTP 404 or 403:** the webhook URL is wrong or was revoked.
- **TLS error:** check the log for the mbedTLS error text. The clock must be synced first, which the firmware already waits for.
- **Stuck on `waiting for SNTP sync`:** Wi-Fi is connected but blocks NTP (UDP 123).
- **No Wi-Fi at all:** wrong SSID or password, or a 5 GHz-only network.

## Keep the URL secret

The webhook URL is compiled into the firmware binary, so don't share the `.bin`
or `sdkconfig`. If the URL leaks, revoke it on the app's **Incoming Webhooks**
page and create a new one.
