# Firmware

An ESP-IDF v5.5 project in `firmware/` for an ESP32-S3 N16R8 (16 MB flash,
8 MB octal PSRAM). It joins Wi-Fi, syncs the clock over SNTP, computes the
panchangam for the local date at a fixed time each day, and posts it to a Slack
Incoming Webhook. It never posts before SNTP has synced.

The panchangam calculation is `core/panchangam.c`, the same code the host tests
exercise. Run the [host tests](Host-build-and-tests) first; nothing should be
flashed until they pass.

See [Slack setup](Slack-setup) for creating the webhook and [X setup](X-setup) for X posting.

## Prerequisites

- ESP-IDF v5.5 installed and exported (`. $IDF_PATH/export.sh`)
- A Slack Incoming Webhook URL
- The submodule checked out: `git submodule update --init`

## Configure

```sh
cd firmware
idf.py set-target esp32s3
idf.py menuconfig
```

`set-target` regenerates `sdkconfig` (the previous one is kept as
`sdkconfig.old`), so run it before `menuconfig`, not after, or your Wi-Fi and
webhook settings will be reset.

Open **Panchangam Configuration**:

| Option | Default | Notes |
|---|---|---|
| Wi-Fi SSID / password | empty | |
| Slack Incoming Webhook URL | empty | A secret. `sdkconfig` is gitignored |
| X OAuth 1.0a API key / secret, access token / secret | empty | Secrets. All four needed for X; see [X setup](X-setup) |
| Daily post hour / minute (MYT) | 05:30 | |
| Post once right after time sync | off | Turn on to test connectivity. Posts to Slack and X on every boot |
| Latitude / longitude (millidegrees) | 3141 / 101686 | Kuala Lumpur. A firmware choice; the Python core has no default location |
| Elevation (m) | 56 | Changes sunrise by a few seconds |

Coordinates are integers in millidegrees, so 3.1073 is `3107` and 101.6067 is
`101607`.

Settings that need no secrets are in `sdkconfig.defaults` (16 MB flash, octal
PSRAM, certificate bundle for TLS).

## Build, flash, monitor

Status: built with ESP-IDF v5.5 for `esp32s3` with no warnings (image about
1.3 MB, `0x14d800` bytes, roughly 67% of the 4 MB app partition free), flashed
to an ESP32-S3 with 8 MB octal PSRAM, and run. On that board it connected to
Wi-Fi, synced time over SNTP, computed the day and posted to Slack
(`Slack HTTP 200`), then scheduled the next post. Sunrise, sunset, tithi and
nakshatra in the posted message matched the Python reference for Kuala Lumpur;
yoga, karana and the inauspicious periods were not compared on the board (the
host tests cover them). The daily 05:30/06:00 post itself has not been observed yet.

```sh
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

Use your board's serial port. On boot the log shows the Wi-Fi connection,
`time synced`, then `next post in N s`. With **Post once right after time sync**
on, the message text and `Slack HTTP 200` appear first; computing the day takes
about 10 to 12 seconds on the chip.

If the port is not readable, add yourself to the `dialout` group
(`sudo usermod -aG dialout $USER`, then log in again). A one-off
`sudo chmod a+rw /dev/ttyACM0` works too, but the permission reverts whenever
the board re-enumerates (after a flash or unplug). If flashing says the port is
busy, close any running `idf.py monitor`.

## How it behaves

- The timezone is fixed to MYT (`MYT-8`, UTC+8, no daylight saving).
- One task (`calc`, 32 KB stack) does all Swiss Ephemeris work, because the
  library is not thread-safe.
- The wait loop sleeps in chunks of at most 60 s so a clock correction from
  SNTP is picked up.
- The Slack post contains the vara name, sunrise/sunset, each anga's name and
  times, and the three inauspicious periods. After it, the firmware posts a
  shorter text to X if credentials are set (see [X setup](X-setup)).
- X failures are handled after Slack has posted (401 alert, one retry, duplicate skip); see [X setup](X-setup).

## Testing without waiting until morning

Enable **Post once right after time sync** in menuconfig, rebuild, flash, and
watch the monitor and your Slack channel. It also posts to X if credentials are
set, and X rejects a repeat of the same text on one day as a duplicate. Turn it
off again afterwards.

## Troubleshooting

- **Boot loop, log stops after `spi_flash: flash io: dio`, reset reason
  `RTCWDT_RTC_RST`:** Swiss Ephemeris built with thread-local storage. It makes a
  ~300 KB TLS segment that FreeRTOS copies onto every task's stack and exhausts
  RAM. The `swisseph` component defines `TLSOFF` to prevent this; it is safe
  because all `swe_*` calls run in the single `calc` task. Do not remove it.

- **Nothing posts:** the log will say `waiting for SNTP sync; not posting` if
  the clock is not set. Check Wi-Fi credentials and that `pool.ntp.org` is reachable.
- **`Slack HTTP` not 200:** check the webhook URL.
- **X errors:** see the troubleshooting section of [X setup](X-setup).
- **Wrong sunrise:** check latitude, longitude and elevation. Millidegrees are easy to get wrong.
