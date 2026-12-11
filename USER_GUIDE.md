# Overtime — User Guide

[Home](README.md) · [FAQ](FAQ.md) · [Privacy](PRIVACY.md)

## Installation

Beta 0.9.10 requirements: Windows 10 version 2004 or later, x64. The .NET runtime is included.

1. Open the [official release](https://github.com/bebellchior/Overtime-/releases/tag/v0.9.10).
2. Download the installer or portable ZIP and verify its SHA-256 checksum as described in the [FAQ](FAQ.md#how-do-i-verify-my-download).
3. Close all running Overtime instances, including the system tray instance.
4. Run the installer or extract the entire ZIP to a folder and open Overtime.exe.

Installation is per-user and does not require elevation. Packages are not digitally signed; do not ignore security warnings without verifying the file's origin.

## Getting started

The engine starts disabled. On the main screen, select a profile and review its binds and enabled actions. **ON** enables the engine; **OFF** disables it. Use only in applications or environments that permit automation.

| Control | Function |
|---|---|
| ON / OFF | Enable or disable the engine |
| F6 | Emergency stop |
| Backslash | Global engine toggle, depending on keyboard layout |
| — | Minimize to the system tray |
| Updates | Check for new versions |

To exit, use the × button or the tray exit option. Minimizing is not the same as exiting. Disable the engine before leaving the computer unattended.

## Profiles and actions

**General** is the shared base profile. Its enabled actions are combined with those of the selected profile. If the same bind is enabled in both, General takes priority. General cannot be deleted, but its actions can be edited.

Use **New profile** to create a profile, **Edit actions** to edit it and **Delete profile** to remove a profile other than General. Creating a profile from a special profile may copy its actions; review the list before saving.

On the main screen, click an action's bind to capture another keyboard key or mouse button; Esc cancels capture. The ON column determines whether an action participates in the profile. F6 and the global toggle are reserved for engine control.

## Visual editor

- **New macro:** create an action.
- **Set bind:** select the trigger.
- **While holding:** repeat the sequence while the trigger is held.
- **Hold key:** hold a single output until the trigger is released.
- **Once:** run the sequence once per activation.
- **+ Key / + Wait:** add a keyboard or mouse action, or a pause after an action.
- **Edit / Duplicate / Delete:** modify, duplicate or remove the selected item.

Drag steps to reorder them or use Alt+Up / Alt+Down. Use unique names and avoid duplicate enabled binds within a profile. Hold mode accepts a single output and no waits. Waits are minimum requested pauses, not guarantees of Windows timing precision.

Select **Save profile** to confirm or **Cancel** to discard changes.

## Customization

Open **Appearance** to choose an accent color, enter a light HEX color, import or remove a wallpaper, adjust dimming and opacity, save themes, and configure opening/closing and activation/deactivation sounds. Select **Save settings** to confirm.

## Updates and backups

Updates checks official releases; downloads and installation are manual. Close the application before updating. Back up `%LOCALAPPDATA%\Overtime` before installing another version. The installer and portable edition share this folder. Settings preservation across upgrades is still being validated.

## Responsible use

Overtime does not guarantee compatibility with every application or permission under third-party service rules. Respect the rules of your environment. Use F6 or OFF to interrupt actions; if stopping fails, exit the application and check the state of your keys.
