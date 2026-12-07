# Radicale Add-on for Home Assistant

## Overview

Radicale is a small but powerful CalDAV (calendars, to-do lists) and CardDAV (contacts) server.
This add-on runs Radicale 3.9.3 (official `ghcr.io/kozea/radicale` image) inside a Docker container managed by the Home Assistant Supervisor.

## Configuration

The add-on is configured through the add-on options panel.

| Option | Description | Default |
|--------|-------------|---------|
| `auth_type` | `none` or `htpasswd` | `none` |
| `storage_folder` | Directory for calendar/contact data | `/data/collections` |
| `log_level` | `debug`, `info`, `warning`, `error`, `critical` | `info` |
| `sharing` | Only shown in the log; sharing (CSV backend) is always enabled | `default` |
| `bday_summary_template` | Optional global default for birthday event titles (see below) | *(not set)* |

### Authentication

With `auth_type: htpasswd` the add-on reads users from `/data/users` (bcrypt).

1. Stop the add-on
2. Create an htpasswd file in the add-on data folder:
   ```bash
   htpasswd -Bbn username password > /path/to/data/users
   ```
3. Set `auth_type` to `htpasswd`
4. Start the add-on

### Storage

Collections are stored in `storage_folder` (default `/data/collections`) and survive updates and restarts.

## Connecting Clients

Once the add-on is running, connect your calendar/contact client to:

```
http://<home-assistant-ip>:5232
```

Or via the Home Assistant add-on proxy (if enabled):

```
http://<home-assistant-ip>:8123/api/addons/radicale/proxy/
```

### Example: Thunderbird + Lightning

1. Install the [Lightning](https://www.thunderbird.net/) extension
2. New Calendar → On the Network → CalDAV
3. URL: `http://<ha-ip>:5232`
4. Username/Password: as configured in htpasswd

## Birthday Calendar Conversion

Radicale can convert the birthdays of an address book into a calendar through a *share* with `Conversion=bday`.
Create the share with the Sharing API (`/.sharing/v1/map/create`) or in the web UI (share dialog, Conversion = bday).

Only one add-on option exists: `bday_summary_template`, an optional global default for the event title. It is
written to the `[sharing]` section only when set. All other values can be set per share and fall back to Radicale's defaults:

| Setting (`Actions.config` key) | Radicale default |
|--------------------------------|------------------|
| `conversion_bday_summary_template` | add-on option `bday_summary_template`, otherwise Radicale's default |
| `conversion_bday_description_template` | `BDAY={year}-{month}-{day}` |
| `conversion_bday_alarm_trigger_template` | *(empty, no alarm)* |
| `conversion_bday_categories` | `Birthday` (plain string) |
| `conversion_bday_age_max` | `99` (maximum 199) |

A value on the share takes precedence over the global default. In the web UI these values are in the "Config"
section of the share dialog. Example API request:

```json
{"PathMapped": "/user/contacts/", "PathOrToken": "/user/birthdays/", "User": "user",
 "Conversion": "bday",
 "Actions": {"config": {"conversion_bday_summary_template": "{fn} turns {age}"}}}
```

An invalid template (for example an unknown placeholder) stops Radicale at startup with
`Invalid configuration` in the add-on log.

### Placeholders

Verified against `radicale.item.VCF_TO_ICS_SUPPORTED_PLACEHOLDERS` (Radicale 3.9.3):

| Placeholder | Meaning |
|-------------|---------|
| `{fn}` | Full name (FN) |
| `{n:f}` | Family name (N) |
| `{n:g}` | Given name (N) |
| `{n:a}` | Additional names (N) |
| `{nickname}` | Nickname |
| `{age}` | Age in years (needs `age_max` > 0) |
| `{year}` | Year of birth |
| `{month}` | Month of birth |
| `{day}` | Day of birth |

There is **no** `{name}` placeholder. Fallback syntax: `[{a}|{b}|text]` uses the first part that can be resolved.
Example: `[{n:f} {n:g}|{fn}|{nickname}] [{age} |][({year})|]` gives `Mutter 65 (1961)`.
