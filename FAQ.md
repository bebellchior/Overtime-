# Overtime — FAQ and Troubleshooting

[Home](README.md) · [User Guide](USER_GUIDE.md)

## Is Overtime free?

Yes. The project is distributed free of charge, with no paid features or built-in advertising.

## What is the difference between the installer and portable edition?

The installer creates shortcuts and registers the installation for the current user. The ZIP can be extracted and run without installation. Both use `%LOCALAPPDATA%\Overtime` for settings and logs. The portable edition does not isolate its configuration.

## Why does v0.9.10 display RC1?

The release preserves the RC1 executable approved in practical testing. The numeric version is 0.9.10; the RC1 label remains. The Update Center does not treat the same numeric version as an update.

## How do I verify my download?

Download SHA256SUMS.txt from the same official release. In PowerShell, from the downloads folder, run:

```powershell
Get-FileHash .\Overtime_Setup_0.9.10.exe -Algorithm SHA256
Get-FileHash .\Overtime_Portable_0.9.10.zip -Algorithm SHA256
```

Compare the hash of your chosen file with the corresponding line in SHA256SUMS.txt. If it differs, do not execute the file. A match verifies integrity relative to the reference, not the developer's identity. Current binaries are not digitally signed.

## Why does the application or my antivirus display a warning?

The application uses input hooks and emits keyboard and mouse events, and packages are unsigned. Warnings may have different causes; they are not proof of a false positive. Verify the source, checksum and results from your computer's security protection. Do not disable antivirus protection to install Overtime. If uncertain, do not run the file and open an issue.

## An action does not work

Check whether the engine is active, the action is enabled, the bind is configured and no conflict with General exists. The current version limits automation to destinations recognized by the engine; it does not operate in every window. Test in a permitted environment and verify that actions stop when focus changes. Input acceptance by the target application is not guaranteed.

## The engine stopped or a key appears stuck

Press F6, confirm the OFF state and release the physical keys. If the problem persists, exit Overtime completely. Do not continue running it if an output remains active. Record the version and reproduction steps in an issue.

## The Update Center could not find a version

Check your connection and visit [Releases](https://github.com/bebellchior/Overtime-/releases). The checker ignores drafts and compares numeric versions. Published betas may also be detected. Downloads and installation are manual.

## How do I uninstall or back up Overtime?

Close the application and use Windows Installed apps to remove the installation. Settings are stored in `%LOCALAPPDATA%\Overtime`; copy the folder before updating or uninstalling. Uninstallation is designed to retain local data, but full validation is pending. To remove data manually, close Overtime and delete the folder only if you no longer need your profiles, themes and logs.

## How do I report a problem?

[Open an issue](https://github.com/bebellchior/Overtime-/issues/new/choose) with the Overtime version, Windows version, reproduction steps, expected result and observed result. If necessary, share only relevant log excerpts after removing personal data. Do not publish credentials, private configurations or complete logs.
