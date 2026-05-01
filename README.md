# Kohler DTV+ System Controller — Local API Reference

Reverse-engineered API documentation for the **Kohler K-99695-NA DTV+
System Controller Module**.

**Status:** community reference; not endorsed by Kohler. Built from
direct testing, source review of the device's web UI, and prior
reverse-engineering work by [Tim Ellery](https://github.com/timelery/Kohler-DTV-Plus).

OpenAPI specification: [`openapi.yaml`](openapi.yaml)

---

## Table of contents

1. [Quick start](#quick-start)
2. [Authentication](#authentication)
3. [Conventions and gotchas](#conventions-and-gotchas)
4. [System endpoints](#system-endpoints)
5. [Files endpoints](#files-endpoints)
6. [Configuration endpoints](#configuration-endpoints)
7. [Hardware control endpoints](#hardware-control-endpoints)
8. [Updates](#updates)
9. [Error logs](#error-logs)
10. [Reset / recovery](#reset--recovery)
11. [Bluetooth](#bluetooth)
12. [REST API](#rest-api)
13. [Internal / unclassified](#internal--unclassified)
14. [Confidence levels](#confidence-levels)

---

## Quick start

```bash
# Find your controller
arp -a | grep '0:14:6f'   # Kohler MAC OUI

# Read identity (safe)
curl http://192.168.1.100/system_info.cgi
curl http://192.168.1.100/serial.cgi
curl http://192.168.1.100/mac.cgi

# List firmware files on the device
curl http://192.168.1.100/files_available.cgi
curl http://192.168.1.100/files.cgi

# Read error logs (safe)
curl http://192.168.1.100/cerror_logs.cgi
```

---

## Authentication

**There is none.**

Every endpoint accepts unauthenticated GET (or POST) from any host on
the LAN. There is no API key, no session cookie, no CSRF token, no
referer check, no origin restriction.

This means:

- Anyone on your local network can issue any of these calls.
- A web page in a browser on your LAN, loaded from any origin, can
  issue these calls (no CORS protection).
- This includes the [hardware actuator endpoints](#hardware-control-endpoints)
  that physically operate the shower.

**Owner mitigation:** put the controller on a VLAN that only your
admin host can reach. See `SECURITY-REPORT.md`.

---

## Conventions and gotchas

### Rate limiting

The MQX RTOS HTTP server (RTCS HTTPSRV) has a small, fixed-size socket
pool. **Bursting requests crashes the controller.** Treat **1 request
per second** as the practical maximum. If you need to scrape multiple
endpoints, sleep ~1 s between calls. A crashed controller requires a
manual power cycle.

### Method support

The web server supports `GET` and `POST`. `HEAD` is **not** supported
— calls with `-I` to curl will return 404 even on existing endpoints.
Use `curl -X GET --head=false` or just plain `curl`.

### Response formats

- Most endpoints return JSON (`Content-Type: application/json`).
- Some return plain text (`text/plain`), notably `/files.cgi`,
  `/cerror_logs.cgi`, `/serial.cgi`, `/mac.cgi`.
- Error responses are HTML: a 21-byte `<HTML>...404 Not Found...</HTML>`.

### URL parameters

Query params on CGI endpoints are passed as standard `?name=value`
pairs. The web UI also adds a cache-buster `_=<timestamp_ms>` to every
GET; this is jQuery's default and the device tolerates / ignores it.

### Destructive endpoints

Several endpoints mutate or destroy state on plain GET with no
confirmation. These are clearly marked ⚠️ in the sections below. Pay
attention.

---

## System endpoints

Read-only identity and status.

### `GET /serial.cgi`

Returns the controller's serial number as plain text.

```bash
$ curl http://192.168.1.100/serial.cgi
12345678
```

### `GET /mac.cgi`

Returns the controller's MAC address.

### `GET /system_info.cgi`

Returns a JSON object with system metadata. Full schema not
characterized — varies by firmware version. Used by the settings UI on
load.

### `GET /values.cgi`

Returns the current values of indexed device variables. The settings
UI polls this periodically as part of live state refresh.

### `GET /landing_url.cgi`

Returns `{"url": "settings.html"}` (or another target). Called by
`index.html` on first load to determine where to redirect.

### `GET /languages.cgi`

Returns the list of UI languages supported by the controller.

### `GET /id_interface.cgi`

Returns information identifying the connected UI interface module.
Behavior not fully characterized.

### `GET /powerclean_check.cgi`

The settings UI polls this periodically as a heartbeat. Returns the
current power-clean cycle state. Read-only.

---

## Files endpoints

### `GET /files.cgi`

Returns a directory listing of the device's MFS filesystem (drive `a:\`).
Plain text in MQX MFS listing format.

```bash
$ curl http://192.168.1.100/files.cgi
a:\
corys.txt    size 144 bytes
\images
    \.
    \..
    versions.txt    size 171 bytes
    dtvplus2_app_v0.0.3.89.S19    size 4715750 bytes
    ui_amulet_v0.1.3.72.S19    size 12992824 bytes
    dtvplus2_uiapp_v0.0.7.44.pack.tar    size 6440960 bytes
data_table.txt    size 10221 bytes
data_table_default.txt    size 10221 bytes
\backup
    \.
    \..
```

**Note:** there is no corresponding *download* CGI. This endpoint
enumerates filenames only. Firmware extraction requires hardware
access (SPI flash dump or JTAG).

### `GET /files_available.cgi`

Returns the firmware images currently installed in `/images`.

```json
{
  "dtv2_app": "dtvplus2_app_v0.0.3.89.S19",
  "dtv2_app_size": "4.497 MB",
  "ui_coldfire": 0,
  "ui_amulet": "ui_amulet_v0.1.3.72.S19",
  "ui_amulet_size": "12.390 MB",
  "ui_language": 0,
  "prompt2_eeprom": 0,
  "prompt2_flash": 0,
  "prompt3_eeprom": 0,
  "light_bridge": 0,
  "prompt3_flash": 0
}
```

`*_size` fields are human-readable strings, not byte counts. Modules
with value `0` are not installed.

---

## Configuration endpoints

Read and write the device's configuration tables.

### `GET /save_variable.cgi?index=N&value=V`

The most-called write endpoint. Used by every form input in the
settings UI to persist a single indexed variable.

```bash
# Set variable index 42 to value "300"
curl 'http://192.168.1.100/save_variable.cgi?index=42&value=300'
```

The index space is opaque. Look at `js/settings.js` for constants like
`const_hospitality`, `const_ambient_light_brightness`, etc., to see
which index corresponds to which setting.

### `GET /datatable.cgi`

Returns the contents of `data_table.txt`. Format not fully
characterized; appears to be a plain-text key-value or tabular
representation of the device's data table.

### `POST /saveDT.cgi`

⚠️ Persists the in-memory data table to `data_table.txt` on flash.
Calling without a fully populated table risks corrupting config.

### `POST /saveUI.cgi`

Persists UI-related settings.

### `POST /save_default.cgi`

⚠️ Saves the current configuration as the new "default" used by the
Reset to Default operation. **This overwrites the saved default.**

### `POST /edit_dt.cgi`

Edits entries in the data table. Parameters not characterized.

### `POST /clear_dt.cgi`

⚠️ Wipes data table state.

### `POST /set_device.cgi`

Top-level device configuration setter. Parameters not characterized.

### `POST /swapvalves.cgi`

Swaps the configured order/assignment of the two valves. Visible as
the "Valve 1 / Valve 2 order" controls in the service page.

### `POST /change_user.cgi`

Switches or modifies a user profile.

### `GET /hiding.cgi`

Behavior not characterized. Likely related to which controls are
visible in the consumer-facing UI.

### `GET /sim_dev_values.cgi`

Likely related to a simulator/test mode. Behavior not characterized.

---

## Hardware control endpoints

⚠️ **These actuate physical hardware in the user's bathroom.** Calling
any of them turns water, lights, audio, or steam on or off in real
time. They take no confirmation and execute on plain GET.

| Endpoint | Effect |
|---|---|
| `GET /quick_shower.cgi` | Start a "quick shower" cycle |
| `GET /start_user.cgi` | Begin a user's saved shower preset |
| `GET /stop_user.cgi` | Stop the active user shower preset |
| `GET /stop_shower.cgi` | Stop the shower |
| `GET /light_on.cgi` | Turn on shower lighting |
| `GET /light_off.cgi` | Turn off shower lighting |
| `GET /music_on.cgi` | Turn on shower audio |
| `GET /music_off.cgi` | Turn off shower audio |
| `GET /steam_on.cgi` | Activate steam generator |
| `GET /steam_off.cgi` | Deactivate steam generator |
| `GET /rain_on.cgi` | Activate rain shower head |
| `GET /rain_off.cgi` | Deactivate rain shower head |
| `GET /massage_toggle.cgi` | Toggle massage mode |

Parameters (water temperature, flow rate, scene preset, audio source)
are not exposed via these CGIs; they're configured through
`/save_variable.cgi` and the `data_table` writes.

---

## Updates

### `GET /check_updates.cgi`

Triggers an update check against `pr0d3ct-upd.kohler.com`. The
controller resolves the host (via 8.8.8.8, hardcoded), then opens an
FTP connection to port 21.

**As of 2026, the configured update server is decommissioned**
(see `SECURITY-REPORT.md` finding 1). Calls return success but the
underlying FTP connection times out silently.

### `POST /update_change.cgi`

Modifies update behavior. Parameters not characterized. ⚠️ Avoid
unless you understand what it changes.

### `GET /ftp_status.cgi`

Returns the controller's FTP update client state.

```json
{
  "value": true,
  "internet_status": "con",
  "loc_upload_status": false,
  "upload_enable": false,
  "ftp_ctl_image_size": 4715750,
  "ftp_ui_image_size": 12992824,
  "ftp_ui_app_file": 6440960,
  "ftp_versions_file": 171,
  "ftp_lang_image_size": 0,
  "ftp_coproc_image_size": 0,
  "ftp_prompt3_flash_size": 0,
  "ftp_prompt3_eeprom_size": 0,
  "ftp_ui_rfs_file0": 0,
  "ftp_ui_rfs_file1": 0,
  "ftp_ui_rfs_file2": 0,
  "ftp_ui_rfs_file3": 0,
  "ftp_ui_rfs_file4": 0,
  "ftp_ui_rfs_file5": 0,
  "ftp_ui_rfs_file6": 0,
  "ftp_ui_rfs_file7": 0,
  "ftp_ui_lang_file": 0,
  "ftp_ui_touch_file": 0,
  "ftp_downloaded_size": 0,
  "ftp_file_count": 0,
  "ftp_current_file_count": 0,
  "ftp_file_id": 0,
  "ftp_download_error": 0
}
```

The `ftp_*_size` fields match exactly the file sizes shown in
`/files.cgi` — confirming the device transfers firmware via FTP
(plaintext, port 21).

### `POST /fileupload.cgi`

⚠️ Multipart file upload. Used by the "Choose File / Upload" form in
`service.html` to push firmware images directly. Signature verification
has not been observed. **Uploaded files are unpacked and applied.**

```html
<form action="fileupload.cgi" method="post" enctype="multipart/form-data">
  <input name="myfile" type="file" />
  <input type="submit" value="Upload" />
</form>
```

### `POST /unpack_bin.cgi`

⚠️ Unpacks an uploaded `.tar` archive into the device's filesystem.
Called as part of the firmware install flow. Risky to invoke outside
that flow.

---

## Error logs

### `GET /cerror_logs.cgi`

Returns the controller's error log as plain text.

```
[05:05.52 p.m. 05/01/2026] 100:  UI Error
[04:17.15 p.m. 05/01/2026] 100:  Prompt3 Error
[03:47.29 p.m. 05/01/2026] 100:  Prompt3 Error
[12:31.08 p.m. 12/31/2015] 100:  DTV Error
```

Each line is `[HH:MM.SS am/pm DD/MM/YYYY] CODE: SOURCE [DESCRIPTION]`.
Entries with date `12/31/2015` or `01/01/2016` are MQX RTC defaults
(used before time sync).

### `GET /kerror_logs.cgi`

Returns the K-97999 Konnect bridge error log. Empty if no bridge is
installed.

### `GET /reset_cfault.cgi`

⚠️ Empties `/cerror_logs.cgi`'s contents.

### `GET /reset_kfault.cgi`

⚠️ Empties `/kerror_logs.cgi`'s contents.

### `GET /reset_fault.cgi`

⚠️ Older alias seen in timelery's RE notes. Likely equivalent to
`reset_cfault.cgi` on this firmware version.

---

## Reset / recovery

⚠️⚠️⚠️ All of these are destructive and execute on plain GET with no
confirmation.

### `GET /reset_factory.cgi`

⚠️⚠️⚠️ **Factory reset.** Wipes ALL configuration — installed valves,
paired devices, user profiles, network settings, error logs.
**Cannot be undone.** Returns the controller to the state it was in
before installation.

### `GET /reset_default.cgi`

⚠️ Reverts configuration to whatever was last saved via
`/save_default.cgi`. Less destructive than factory reset but still
wipes any unsaved changes.

### `GET /reset_users.cgi`

⚠️ Removes all configured user profiles and their saved presets.

### `GET /reset_user.cgi`

⚠️ Resets a single user profile (parameters not characterized — likely
takes a user index).

### `GET /forget_devices.cgi`

⚠️ Clears the list of paired Bluetooth devices and external modules
(prompts, light bridges).

---

## Bluetooth

### `GET /BTKey.cgi`

Read or set the Bluetooth pairing key.

### `GET /BTPin.cgi`

Read or set the Bluetooth PIN.

### `GET /bt_disconnect.cgi`

⚠️ Disconnects any active Bluetooth-paired audio device.

---

## REST API

A newer REST surface coexists with the CGIs.

### `GET /api/v1/device/status`

Documented by timelery's RE notes. Behavior not extensively
characterized. Returns a JSON object describing device state.

There may be additional `/api/v1/...` paths in firmware that the web
UI doesn't currently call. Worth a careful enumeration once the device
recovers from any prior testing.

---

## Internal / unclassified

### `POST /rpc.cgi`

Generic RPC entry point. Exists in firmware but no JS in the public
web UI calls it. Possibly used by an internal Kohler service tool.
⚠️ Avoid invoking without understanding the protocol.

---

## Confidence levels

Endpoints have varying levels of evidence behind them:

| Confidence | Endpoints | Source |
|---|---|---|
| **Tested directly** | `/files.cgi`, `/files_available.cgi`, `/ftp_status.cgi`, `/cerror_logs.cgi`, `/kerror_logs.cgi`, `/check_updates.cgi`, `/system_info.cgi`, `/powerclean_check.cgi`, `/values.cgi` | Direct GET, observed response |
| **JS source confirmed** | `/save_variable.cgi`, `/cerror_logs.cgi`, `/kerror_logs.cgi`, `/reset_default.cgi`, `/reset_factory.cgi`, `/reset_users.cgi`, `/reset_cfault.cgi`, `/reset_kfault.cgi`, `/languages.cgi`, etc. | `$.ajax` calls in `js/settings.js` and `js/service.js` |
| **Community RE only** | All hardware control endpoints, BT endpoints, `unpack_bin.cgi`, `update_change.cgi`, `rpc.cgi` | timelery/Kohler-DTV-Plus |
| **Inferred** | `/api/v1/device/status` | timelery's notes mention but path may differ |

Where a parameter is documented, the source is one of:
- Direct testing (parameters that worked)
- `$.ajax` `data: {...}` blocks in the device's own JS
- Conventional naming for similar consumer IoT devices

---

## Building a custom client

If you're rebuilding the UI:

1. **Use this OpenAPI spec** with `openapi-generator-cli` to scaffold
   a typed client:

   ```bash
   npx @openapitools/openapi-generator-cli generate \
     -i openapi.yaml \
     -g typescript-fetch \
     -o ./client
   ```

2. **Reference the existing UI's JS** in `firmware/js/settings.js` and
   `firmware/js/service.js` for examples of every parameter shape the
   controller accepts. The existing UI is your ground truth for what
   the controller will accept.

3. **Throttle requests** to no more than 1/sec to avoid crashing the
   controller. Implement a request queue, not parallel calls.

4. **Don't expose hardware actuators** to anyone but yourself.
   Wrapping these in your own UI without auth recreates the original
   security flaw at a different layer.

5. **Existing community libraries:**
   - [niemyjski/kohler-python](https://github.com/niemyjski/kohler-python) — Python library, working API client
   - [niemyjski/homeassistant-kohler](https://github.com/niemyjski/homeassistant-kohler) — Home Assistant integration
   - [dcmeglio/hubitat-kohlerdtv](https://github.com/dcmeglio/hubitat-kohlerdtv) — Hubitat integration

   Read these before writing your own — they've already solved many of
   the parameter-format gaps documented above.
