# Privacy Policy

**Effective date: December 4, 2026**

Personal Running OS (PROS) is an early-stage running training and athlete-data application developed by an independent developer. This Privacy Policy explains how information may be processed when a user chooses to connect services such as Garmin or Google Drive.

## Information processed

Depending on the features a user enables, the application may process account identifiers, training plans, structured workouts, activity and fitness information, and related athlete-provided context needed to provide the requested training experience.

The application is designed to request and process only information needed for enabled functionality.

## Garmin data

When Garmin integration is enabled, Garmin-derived data is used only to provide user-requested functionality such as training-plan integration, workout delivery, training analysis, synchronization, and related athlete-facing features.

Garmin-derived data is not sold, rented, or licensed to third parties.

## Google Drive and Google Sheets data

Connecting a Google account is optional. PROS works without it, and no Google data is accessed unless the user connects from PROS Settings.

**What PROS can access.** PROS requests a single Google permission, `https://www.googleapis.com/auth/drive.file`. This limits PROS to files it creates itself and files or folders the user explicitly selects in Google's own file picker. PROS cannot list, read, or change any other content in the user's Google Drive. The basic identifier of the connected Google account is used only to confirm that later connections use the same account.

**How Google data is used.**

- *Backups (Google Drive).* When the user turns on Drive backups, PROS writes copies of its own database to the Drive folder the user chose and reads them back only to list available backups or to restore one at the user's request.
- *Feedback sheet (Google Sheets, optional).* If the user chooses one spreadsheet as a feedback source, PROS reads that spreadsheet so the user can review and import their own training feedback. PROS does not write to the spreadsheet. Imported feedback becomes part of the user's own training notes and is then handled like other athlete-provided context, including by AI-assisted features the user has enabled, solely to provide those features to the user.

**Storage.** The Google authorization token is stored on the computer that runs the user's PROS installation, with access restricted to the owner, and is not sent to any other party. Backup files remain in the user's own Google Drive.

**Limited Use.** PROS's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. In particular, Google user data:

- is used only to provide or improve the user-facing backup and feedback features described above;
- is not sold, and is not transferred to others except as necessary to provide those features, to comply with applicable law, or as part of a merger or acquisition with notice to users;
- is not used for advertising, including personalized or interest-based advertising;
- is not used to develop, improve, or train generalized artificial-intelligence or machine-learning models;
- is not read by humans, except with the user's explicit consent, for security purposes, to comply with applicable law, or for internal operations where the data has been aggregated and anonymized.

**Disconnecting and deleting.** The user can disconnect Google from PROS Settings at any time, and can remove PROS's access in their Google Account at <https://myaccount.google.com/connections>. Backup files stay in the user's Google Drive until the user deletes them there.

## User control and workout publishing

Training recommendations may originate from multiple sources, including user input, imported plans, analytical software, or AI-assisted tools. A recommendation does not by itself authorize publication to a Garmin account or device.

The application is designed so that device-directed training output requires an applicable user-approved training plan and authorization before publishing.

## Service providers and AI

The application may use third-party infrastructure and software providers for hosting, storage, analytics, application operation, and AI-assisted analysis. Such providers may process information only as needed to provide application functionality.

Where AI-assisted features are used, they support analysis or recommendations; they do not replace the application's user-approval controls for device publishing.

## Data security

Reasonable technical and organizational safeguards are used to protect information, including access controls, credential separation, and limiting access to information needed for application operation. No internet-connected system can guarantee absolute security.

## Data retention and deletion

Information is retained only as reasonably necessary to provide enabled functionality, maintain system integrity, satisfy applicable requirements, and support user-requested history. Users may request deletion of their application data and disconnection of connected services, including Garmin and Google.

## Sharing

Personal information, Garmin-derived data, and Google user data are not sold. Information may be shared with service providers only as needed to operate requested features, or when required by law.

## Changes

This policy may be updated as the application develops. Material changes will be reflected by updating this page and its effective date.

## Contact

For privacy questions or data-deletion requests, contact the project owner through the public GitHub profile associated with this project.

---

Personal Running OS (PROS) is an independent project and is not affiliated with or endorsed by Garmin Ltd. or Google LLC.
