# Personal Running OS (PROS)

<img src="assets/running-personal-os-logo.png" alt="Personal Running OS logo" width="120" height="120">

**Human-controlled adaptive running training.**

Personal Running OS (PROS) is an early-stage running training and athlete-data platform developed by an independent developer. It brings together training plans, athlete context, connected fitness data, and structured workouts in one user-controlled workflow.

## Garmin integration

The planned Garmin integration uses the Garmin Connect Training API to deliver structured running workouts and approved training plans to Garmin Connect and compatible Garmin devices.

User control is a core design principle. Training recommendations may be created or imported from multiple sources, but a workout is not eligible for device publishing until the applicable training plan has been explicitly reviewed and approved by the athlete.

The integration is currently in development and validation. Garmin API access is not represented as approved until Garmin grants the applicable access.

## Google Drive integration (optional)

PROS can connect to the athlete's own Google account to keep database backups in a Google Drive folder the athlete chooses, and, optionally, to read one Google Sheet the athlete chooses as a source of training feedback. It requests only the `drive.file` permission, which limits access to files PROS creates and files the athlete explicitly selects in Google's file picker. PROS works without any Google connection.

## Product principles

- Athlete approval remains authoritative for training-plan and device-publishing decisions.
- Garmin data is used only to provide athlete-requested product functionality.
- Device publishing is designed to be traceable, reviewable, and fail closed when authorization is missing or stale.
- Garmin-derived data is not sold or licensed to third parties.
- Google user data is used only for the backup and feedback features the athlete turns on, under Google's Limited Use requirements.

## Status

Early-stage development / private validation.

## Privacy and terms

See the [Privacy Policy](https://ericwahoo.github.io/running-personal-os/privacy.html) and [Terms of Service](https://ericwahoo.github.io/running-personal-os/terms.html).

---

Personal Running OS (PROS) is an independent project and is not affiliated with or endorsed by Garmin Ltd. or Google LLC. Garmin is a trademark of Garmin Ltd. or its subsidiaries. Google Drive and Google Sheets are trademarks of Google LLC.
