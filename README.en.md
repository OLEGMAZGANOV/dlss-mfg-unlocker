<h1 align="center">
  <img src="docs/images/mfg.svg" width="64" height="64" alt=""><br>
  MFG Unlocker
</h1>

<p align="center">
  <strong>NVIDIA DLSS Frame Generation and neural rendering for single-player games</strong><br>
  Find compatible games · Install and remove profiles · Monitor FPS and frame latency in-game
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/download/v1.17.5/MFG-Unlocker-v1.17.5-win-x64.zip"><img src="docs/images/download-en.svg" width="328" alt="Download MFG Unlocker v1.17.5 for Windows x64, ZIP"></a>
</p>

<p align="center">
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases/tag/v1.17.5">What's new in v1.17.5</a> &nbsp;·&nbsp;
  <a href="https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/releases">All releases</a> &nbsp;·&nbsp;
  <a href="README.md">Русский</a>
</p>

![MFG Unlocker sample library with Hogwarts Legacy selected, activity history and controls for MFG, NR and FPS](docs/images/library-en.png)

<p align="center"><sub>Sample MFG Unlocker library. The app checks each installation separately.</sub></p>

## Updating MFG Unlocker

**If you're using v1.17 or earlier**, download the ZIP above, close the manager and extract the archive into the application folder, replacing the EXE. You only need to do this once. Keep your game profiles installed.

**Starting with v1.17.1**, the app automatically checks for updates at launch and every six hours while running.

**In v1.17.5**, checks run in the background without opening a window or downloading the ZIP. A green dot on the arrow button at the bottom right is the only notification. Hover over the button to see the available version.

![Green dot at the bottom right of the update button](docs/images/update-dot.png)

- **Without a dot**, clicking the button checks for updates manually. If one is available, the dot appears. The dialog opens only when you click again.
- **With a dot**, clicking the button opens the dialog. Download and installation start only when you select **Download and update**. If you decline, the dot stays visible.

The app verifies the archive’s SHA-256 against GitHub’s digest, replaces the EXE and restarts. The application folder must be writable.

**Starting with v1.17.5**, the updater no longer saves the previous EXE as a `.bak` file. Existing backups and game backups stay intact. If you update from v1.17.4 or earlier, the old updater may still create a `.bak` file. To avoid it, close the app and extract the ZIP, replacing the EXE.

## What MFG Unlocker does

MFG Unlocker finds games with built-in DLSS-G support, backs up the original files and installs a third-party Multi Frame Generation (MFG) profile. You can add neural rendering (NR) to that profile in any compatible single-player game without anti-cheat once the manager verifies the profile and its backup.

The profile requests **up to 6×**. The manager selects 6× automatically only on a verified build of Cyberpunk 2077. In other games, choose an available multiplier in the game settings. The actual multiplier depends on the game, GPU and driver. **MFG installed** confirms file installation. Check the in-game FPS counter to see whether the game is generating frames.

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
3. Close the game and its launcher. Click **Install MFG** and read the prompt. The manager checks compatibility, downloads the required files and backs up the originals before installation.
4. Keep MFG Unlocker running. Start the game, enable Frame Generation in the graphics settings and check the counter during gameplay.

**To restore the original files and settings**, close the game and select it in the library. Click **Remove MFG** or **Remove MFG and NR** if you installed both components. To keep MFG, click **Remove NR** in the **DLSS 5** panel. If the installed libraries have changed, the manager stops before overwriting them. The game panel shows the history of these operations.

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

**Starting with v1.17.3, you can choose the NR mode before downloading components.** Select a game in the library, open **DLSS 5** → **NR mode**, choose a mode and click **Save**. The manager remembers your choice separately for each game. Game files stay untouched until you install NR.

If you haven't chosen a mode for this game, the manager starts with one pass and uses the following defaults.

| NR installation | Default mode |
| --- | --- |
| Added to an existing MFG profile | **After upscaling** processes the upscaled image before the game presents the final frame. |
| Standalone | **Final frame** processes the final image and may affect text and other elements of the game's HUD. |

For either installation, you can also choose **Before upscaling** to process the original image.

**To install NR**, close the game and its launcher. If you haven't downloaded the components yet, click **Connect DLSS 5** in the **DLSS 5** panel and wait for the download. Choose **Install NR**. Check the game path, GPU model and NR mode. Once you confirm, MFG Unlocker verifies the files and installs OptiScaler NR directly from the app. It selects the DLL filename automatically and stops if files conflict.

> [!WARNING]
> For RTX 20, 30 and 40 series GPUs, the app offers a modified ShortFuse model. Its NVIDIA signature is invalid. The download requires separate consent. Standalone NR on RTX 50 series GPUs requires the original signed NVIDIA file, version 310.8.0.

**If NR is already installed**, updating the manager preserves the existing mode. To change it, close the game, select it in the library, open **DLSS 5** → **NR mode**, choose a mode and click **Apply**. The change takes effect the next time you launch the game.

> [!TIP]
> **If the NR effect flickers with Frame Generation enabled**, close the game, choose **DLSS 5** → **NR mode** → **After upscaling** → **Apply** and relaunch the game. A user reported that this helped in Hogwarts Legacy on an RTX 3080 Ti. Results may vary in other games.

Final frame does not require a specific DLSS Super Resolution preset. The game must provide depth data and motion vectors. Compatibility depends on the game, graphics mode, GPU and driver.

**In-game settings.** Keep MFG Unlocker running, start the game and press <kbd>Alt</kbd> + <kbd>C</kbd>. Check that **Neural rendering** is enabled. The default range is 1–3 passes. The **Advanced** tab lets you unlock up to 30. Click **Apply** to save changes. Each extra pass increases processing time. The FG multiplier is a separate setting.

**To remove NR only**, close the game and click **Remove NR** in the **DLSS 5** panel. The manager backs up the current `OptiScaler.ini` and removes the files listed in its NR installation record. It stops if a library has changed.

**If you see “Config found”**, close the old OptiScaler wizard and click **Remove NR**. If there is no installation record, the manager checks for a complete OptiScaler NR 0.8.93 installation. Once you confirm, it backs up the verified files, removes them from the game folder and shows the backup location. If interrupted, click the same button to resume.

An `OptiScaler.ini` file alone is insufficient. The manager stops if files are missing, checksums differ or an FG backup conflicts with recovery. If the old wizard overwrote original game files, recover them from an earlier backup or verify the game files in your launcher.

<p align="center">
  <img src="docs/images/nr-en.png" width="46%" alt="Neural rendering settings in the combined Cyberpunk 2077 profile">
  &nbsp;
  <img src="docs/images/passes-en.png" width="46%" alt="Expanded picker for 1 to 30 NR passes in the combined profile">
</p>

<details>
<summary><strong>How to add NR to an existing MFG profile</strong></summary>

This combination is experimental. Check both features in the game after installation.

1. If your game profile shows **MFG installed**, leave it in place. If you have only NR installed, click **Remove NR** first, then **Install MFG**.
2. Select **borderless windowed mode** in the game. On the verified Cyberpunk 2077 build, leave 6× enabled. Close the game and its launcher.
3. Click **Install NR** in the **DLSS 5** panel. The manager verifies the MFG installation record, all seven profile files and the backup, then checks for conflicts. Review the game path and GPU before confirming.
4. Once you see **NR installed**, keep the manager running and launch the game. Press <kbd>Alt</kbd> + <kbd>C</kbd> to open the menu. Click **Show 4–30** to expand the pass picker. Click **Apply** to save changes.

Opening the menu hides the FPS counter and may pause Frame Generation. Exclusive fullscreen mode can hide the menu and counter. Switching windows or display modes during gameplay has caused freezes.

See `DLSS5-MENU.md` in the ZIP for more details in Russian.

</details>

## Components and feedback

MFG Unlocker is an independent project with no affiliation to NVIDIA. The FG profile uses [DLSSG for SM86](https://github.com/sdli1995/dlssg_for_sm86). Neural rendering uses [OptiScaler NR](https://github.com/jlrouzies-fr/OptiScaler-DLSSNR-PreSR-Multipass). The manager verifies SHA-256 checksums. Some DLLs are self-signed and OptiScaler is unsigned. A matching checksum confirms file integrity and cannot guarantee safety.

[Report an issue](https://github.com/OLEGMAZGANOV/dlss-mfg-unlocker/issues/new) · Include the app version, game, GPU, driver and steps to reproduce the issue. Hide personal information in screenshots before posting.
