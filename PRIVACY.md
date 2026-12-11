# Overtime — Privacy and Local Data

Scope: documented behavior of version 0.9.10, based on the application's own source code.

## Data on your computer

Overtime uses `%LOCALAPPDATA%\Overtime` to store profiles, configured binds and sequences, appearance preferences, themes, imported images, sound preferences, migration backups and diagnostic logs. The portable edition uses the same folder.

Logs record the version, runtime and system information, engine events, errors and metrics such as CPU, memory and session duration. They may include configured action names or incidental information in error messages. They are not designed to record continuous typing or document contents.

## Input capture

The application uses keyboard and mouse hooks to recognize binds, capture keys when requested and control action execution. This does not constitute an audit of every external dependency. The application's own code does not contain a mechanism to automatically send logs or profiles to a telemetry server.

## External connections

The Update Center requests public release metadata from the GitHub API at startup and when the user checks for updates. The request includes an application version identifier in the User-Agent and does not send credentials, profiles or logs. GitHub may process ordinary connection information, such as IP addresses. Opening a release page or credits link accesses the corresponding external service in your browser.

See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## User control

Close the application before copying, reviewing or deleting local data. Deleting the folder may remove settings and themes. Uninstallation is designed to preserve that data. Do not share complete logs or profiles in public issues without reviewing them.

For questions or corrections to this document, use [Issues](https://github.com/bebellchior/Overtime-/issues).
