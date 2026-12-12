<h1 align="center">
  <img src="docs/images/mfg.svg" width="64" height="64" alt=""><br>
  MFG Unlocker
</h1>

<p align="center">
  <strong>NVIDIA DLSS Frame Generation profile manager for single-player games</strong><br>
  Game library · Backups · FPS and frame latency · Neural rendering
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/download/v0.16.13/MFG-Unlocker-v0.16.13-win-x64.zip"><img src="docs/images/download-en.svg" width="328" alt="Download MFG Unlocker v0.16.13 for Windows x64, ZIP, 60 MB"></a>
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/tag/v0.16.13">What's new in v0.16.13</a> &nbsp;·&nbsp;
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases">All releases</a> &nbsp;·&nbsp;
  <a href="README.md">Русский</a>
</p>

![MFG Unlocker library with Cyberpunk 2077 selected, activity history, NR file management and FPS controls](docs/images/library-en.png)

<p align="center"><sub>Sample library in MFG Unlocker v0.16.13. The app checks each installation separately.</sub></p>

## What MFG Unlocker does

MFG Unlocker finds games with built-in DLSS-G support, backs up the original files and installs a third-party Frame Generation profile. The profile requests **up to 6×**. The actual multiplier depends on the game, GPU and driver. **Applied** confirms installation. Check the in-game FPS counter to see whether the game is generating frames.

| FG profile | Requirements |
| --- | --- |
| GPU | GeForce RTX 20, 30 or 40 series with NVIDIA driver R580 or later |
| System | Windows x64, DirectX 12 |
| Game | Built-in NVIDIA DLSS Frame Generation support. DLSS Super Resolution alone is insufficient. |

> [!IMPORTANT]
> Use mods only in single-player games without anti-cheat. The app blocks installation and the overlay for games marked **Anti-cheat** or **Online**, including manually added games. Automatic detection can miss restrictions.

## Get started

1. Extract the ZIP to a separate folder and run `MFG-Unlocker.exe`. The app scans Steam, Epic Games and GOG automatically. Steam discovery also works in offline mode.
2. Select a game. If it's missing, click **Add game** and choose the game's own executable.
3. Close the game and its launcher. Click **Apply DLSS** and read the prompt. The manager checks compatibility, downloads the required files and backs up the originals before installation.
4. Keep MFG Unlocker running. Start the game, enable Frame Generation in the graphics settings and check the counter during gameplay.

**To restore the original files for the FG profile**, close the game, select it in the library and click **Restore**. If the files have changed since installation, the manager stops before overwriting them. The game panel shows the history of these operations.

## Read the FPS counter

Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> to toggle the counter. Change the shortcut and scale under **Show FPS**. The overlay works without MSI Afterburner or RivaTuner.

```text
Native 60 | FG 120
Frame latency 35.5 ms | vs FG off +5.0 ms
```

In this example, the game renders **60 FPS** and the display receives **120 FPS in total**, including generated frames. The `FG` reading appears when the counter detects generation and measures a higher display rate than the native rate.

- **Frame latency** measures the time from the start of CPU work on a frame until the frame is displayed. The counter does not measure end-to-end mouse click latency.
- **vs FG off** compares that measurement with a baseline. Play for several seconds with FG off, then enable it in the same session. Dashes indicate missing data.

## Optional neural rendering

You can install neural rendering (NR) independently of the FG profile. Close the game and its launcher. In the **DLSS 5** panel, click **Connect DLSS 5**, wait for the download and choose **Install NR**. Check the game path and GPU model. Once you confirm, MFG Unlocker verifies the files and installs OptiScaler NR directly from the app. It selects the DLL filename automatically and stops if files conflict.

> [!WARNING]
> For RTX 20, 30 and 40 series GPUs, the app offers a modified ShortFuse model. Its NVIDIA signature is invalid. The download requires separate consent. Standalone NR on RTX 50 series GPUs requires the original signed NVIDIA file, version 310.8.0.

**After a standalone installation**, leave MFG Unlocker running and start the game. Press <kbd>Alt</kbd> + <kbd>C</kbd>, enable **Neural rendering** and click **Apply**. Start with one pass. The default range is 1–3 passes. The **Advanced** tab lets you unlock up to 30. Each extra pass increases processing time. The FG multiplier is a separate setting.

**To remove NR only**, close the game and click **Restore files** in the **DLSS 5** panel. The manager backs up the current `OptiScaler.ini` and removes the files listed in its NR installation record. It stops if a library has changed.

**If you see “Config found”**, close the old OptiScaler wizard and click **Restore files**. If there is no installation record, the manager checks for a complete OptiScaler NR 0.8.93 installation. Once you confirm, it backs up the verified files, removes them from the game folder and shows the backup location. If interrupted, click the same button to resume.

An `OptiScaler.ini` file alone is insufficient. The manager stops if files are missing, checksums differ or an FG backup conflicts with recovery. If the old wizard overwrote original game files, recover them from an earlier backup or verify the game files in your launcher.

<p align="center">
  <img src="docs/images/nr-en.png" width="46%" alt="Neural rendering settings in the combined Cyberpunk 2077 profile">
  &nbsp;
  <img src="docs/images/passes-en.png" width="46%" alt="Expanded picker for 1 to 30 NR passes in the combined profile">
</p>

<details>
<summary><strong>Cyberpunk 2077 · combined 6× and NR profile</strong></summary>

This mode is experimental. First install the 6× profile through MFG Unlocker. Select **borderless windowed mode** in the game, leave 6× enabled and exit. Click **Install NR**. The manager checks the profile and its backup. NR starts with one pass before upscaling. In the <kbd>Alt</kbd> + <kbd>C</kbd> menu, **Show 4–30** expands the picker.

Opening the menu hides the FPS counter and may pause Frame Generation. Exclusive fullscreen mode can hide the menu and counter. Switching windows or display modes during gameplay has caused freezes.

To keep 6×, close the game and click **Restore files** in the **DLSS 5** panel. **Restore** in the game profile removes both components. See `DLSS5-MENU.md` in the ZIP for more details in Russian.

</details>

## Components and feedback

MFG Unlocker is an independent project with no affiliation to NVIDIA. The FG profile uses [DLSSG for SM86](https://github.com/sdli1995/dlssg_for_sm86). Neural rendering uses [OptiScaler NR](https://github.com/jlrouzies-fr/OptiScaler-DLSSNR-PreSR-Multipass). The manager verifies SHA-256 checksums. Some DLLs are self-signed and OptiScaler is unsigned. A matching checksum confirms file integrity and cannot guarantee safety.

[Report an issue](https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/issues/new) · Include the app version, game, GPU, driver and steps to reproduce the issue. Hide personal information in screenshots before posting.
