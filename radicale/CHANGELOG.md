# Changelog

## 3.9.7
- Includes Radicale 3.9.4
  
## 3.9.6
- Includes **Radicale 3.9.3** (pinned: official image `ghcr.io/kozea/radicale:3.9.3`)
- Base image is now the official Radicale image instead of Alpine + pip/venv. The Radicale version is set via `ARG RADICALE_VERSION` in the `Dockerfile` and is independent of the add-on version.
- Birthday options reduced to the optional `bday_summary_template` (global default). It is only written to the Radicale config when set. Description, alarm, categories and max age are now set per share (Sharing API `Actions.config` or the "Config" section of the share dialog in the web UI); without a value Radicale's own defaults apply (`age_max` 99).
- Removed the unused add-on option `sharing` (it only affected a log line; sharing is always enabled).
- Removed the stale `options.json` (not used by the add-on).
- Removed the add-on options `bday_description_template`, `bday_alarm_trigger_template`, `bday_categories` and `bday_age_max`.
- Fixed: `run.sh` read `conversion_bday_*` while the add-on options are named `bday_*`, so the bday options were never applied.
- Fixed documentation: removed the non-existent `RADICALE_CONFIG_*` variables; `{n:f}` is the family name and `{n:g}` the given name.
- Note: the service user now has uid 1000 (was 2999). `run.sh` fixes ownership of `/data` on every start, so existing data keeps working.

## 3.9.5
- Bumped Radicale version to 3.9.2 (upstream release)

## 3.9.4
- Bumped Radicale version to 3.9.1 (upstream release)

## 3.9.3
- Bumped Radicale version to 3.9.0 (upstream release)

## 3.9.2
- Bumped Radicale version to 3.8.2 (upstream release)
- Updated documentation and references to match new Radicale version
- Removed "Known Issues" section from DOCS.md (issues resolved or migrated to upstream)

## 3.9.1

- Added `icon`, `logo`, and `documentation` fields to `config.yaml` for proper HAOS UI display
- Fixed `run.sh` jq queries to correctly read `conversion_bday_*` options from user settings
- Added missing `conversion_bday_categories` option to schema
- Updated Radicale version reference to 3.9.1

## 3.8.9

- Fixed runtime error when using `conversion_bday_summary_template` with multiple VEVENTs
- Improved template handling to prevent INI format breaks with special characters

## 3.8.8

- Bumped version to 3.8.8 to trigger add-on update detection in HAOS

## 3.8.7

- Bumped version to 3.8.7 to trigger add-on update detection in HAOS (feature changes from 3.8.6 already included)

## 3.8.6

- Added `conversion_bday_*` options for birthday calendar conversion
- New options:
  - `bday_summary_template`: Template for birthday event summary
  - `bday_description_template`: Template for birthday event description
  - `bday_alarm_trigger_template`: Alarm trigger template
  - `bday_categories`: Categories for birthday events
  - `bday_age_max`: Maximum age for birthday events

## 3.8.0.0

- Initial release
- Radicale 3.8.0
- htpasswd authentication support
- Persistent storage via shared folder
- Configurable via add-on options
