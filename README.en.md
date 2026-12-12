<h1 align="center">
  <img src="docs/images/mfg.svg" width="64" height="64" alt=""><br>
  MFG Unlocker
</h1>

<p align="center">
  <strong>NVIDIA DLSS Frame Generation profile manager for single-player games</strong><br>
  Game library · Backups · FPS and frame latency · Neural rendering
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/download/v0.16.11/MFG-Unlocker-v0.16.11-win-x64.zip"><img src="docs/images/download-en.svg" width="328" alt="Download MFG Unlocker for Windows x64, ZIP, 60 MB"></a>
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/tag/v0.16.11">What's new in v0.16.11</a> &nbsp;·&nbsp;
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases">All releases</a> &nbsp;·&nbsp;
  <a href="README.md">Русский</a>
</p>

![MFG Unlocker game library with Cyberpunk 2077 selected, activity history, NR settings and FPS controls](docs/images/library-en.png)

<p align="center"><sub>Version 0.16.11 with a sample library. The app checks each installation separately.</sub></p>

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

**To restore the originals**, close the game, select it in the library and click **Restore**. If the files have changed since installation, the manager stops before overwriting them. The game panel shows the history of these operations.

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

Frame Generation works independently of this component. In the **DLSS 5** panel, click **Connect DLSS 5**, wait for the download and choose **Install NR**. Standalone installation opens the OptiScaler wizard, which asks for a DLL filename. Decline any prompt to overwrite files from other mods.

> [!WARNING]
> For RTX 20, 30 and 40 series GPUs, the app offers a modified ShortFuse model. Its NVIDIA signature is invalid. The download requires separate consent. Standalone NR on RTX 50 series GPUs requires the original signed NVIDIA file, version 310.8.0.

Press <kbd>Alt</kbd> + <kbd>C</kbd> to open the menu. Start with one pass. **Show 4–30** expands the picker. Each extra pass increases processing time. The pass count does not change the FG multiplier.

<p align="center">
  <img src="docs/images/nr-en.png" width="46%" alt="Neural rendering controls for intensity, lighting and materials">
  &nbsp;
  <img src="docs/images/passes-en.png" width="46%" alt="Neural rendering pass picker with values from 1 to 30">
</p>

<details>
<summary><strong>Cyberpunk 2077 · combined 6× and NR profile</strong></summary>

This mode is experimental. Select borderless windowed mode in the game and exit before installation. If the manager recognizes a compatible 6× profile, it installs NR without the separate wizard. Frame Generation may pause while the menu is open. Switching windows or display modes during gameplay has caused freezes.

To keep the 6× profile, close the game and click **Remove NR**. **Restore** removes both components of the combined profile. See `DLSS5-MENU.md` in the ZIP for more details in Russian.

</details>

## Components and feedback

MFG Unlocker is an independent project with no affiliation to NVIDIA. The FG profile uses [DLSSG for SM86](https://github.com/sdli1995/dlssg_for_sm86). Neural rendering uses [OptiScaler NR](https://github.com/jlrouzies-fr/OptiScaler-DLSSNR-PreSR-Multipass). The manager verifies SHA-256 checksums. Some DLLs are self-signed and OptiScaler is unsigned. A matching checksum confirms file integrity and cannot guarantee safety.

[Report an issue](https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/issues/new) · Include the app version, game, GPU, driver and steps to reproduce the issue. Hide personal information in screenshots before posting.
