# YT Music Mini

A small floating player for the YouTube Music app on Windows 10 and 11. It appears in the corner of your screen when you minimize or cover YouTube Music, and goes away when you come back to it.

<p align="center">
  <img src="docs/demo.gif" width="900" alt="Animated demo on a simulated Windows 11 desktop: YouTube Music is playing Clair de Lune by Claude Debussy. The pointer clicks a notes window, which comes to the front and covers YouTube Music, and the mini player slides into the bottom-right corner. The pointer then clicks back on YouTube Music, and the mini player slides away.">
</p>
<p align="center"><sub>Click another window over YouTube Music and the player slides in; click back on YouTube Music and it slides away.</sub></p>
<p align="center">
  <img src="docs/mini-player.png" width="388" alt="Close-up of the mini player: moonlit artwork, Clair de Lune by Claude Debussy, previous, pause and next buttons, and a red time bar at 1:47 of 5:02">
  &nbsp;&nbsp;
  <img src="docs/compact-player.png" width="164" alt="Close-up of the compact player: the moonlit cover on top, with previous, pause and next buttons underneath">
</p>
<p align="center"><sub>Full player and compact player (the − button switches; clicking the cover switches back). Simulated desktop and music app. "Clair de Lune" by Claude Debussy is in the public domain, and the moonlit artwork is an original drawing, not a real album cover.</sub></p>

## What it does

- Shows the song's artwork, title and artist.
- Has previous, play/pause and next buttons, and a time bar you can click or drag.
- Shrinks to a compact player with the **−** button. Click the cover to bring the full player back.
- Takes its colors from the song's artwork.
- Goes where you drag it, and remembers the spot.
- Stays out of the way of games, full-screen videos and slideshows.

It uses Windows' own media controls, so it changes nothing inside YouTube Music and you stay signed in.

## Download

1. Install YouTube Music as an app: open [music.youtube.com](https://music.youtube.com) in Chrome or Edge and click **Open in app** (or the install icon in the address bar).
2. Download **YTMusicMini.exe** from the [latest release](https://github.com/MayankKonduri/Youtube-Music-App/releases/latest).
3. Move it somewhere permanent, such as your Documents folder. It starts with Windows from there.
4. Double-click it. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. You see this because the app isn't code-signed.
5. Minimize YouTube Music, or click another window over it, to see the mini player.

Nothing else needs installing.

## Uninstall

1. Right-click the tray icon (by the clock, possibly under the **^** arrow), untick **Start with Windows**, then choose **Exit**.
2. Delete `YTMusicMini.exe` (or `%LOCALAPPDATA%\Programs\YT Music Mini` if you used `build.ps1`) and the settings folder `%LOCALAPPDATA%\YT Music Mini`.

## Technical details

<details>
<summary><b>How it works</b></summary>

- **The app:** YouTube Music installed from the browser ("Open in app" on music.youtube.com in Chrome, Edge or Brave).
- **When it shows:** the mini player listens for Windows window events (minimize and restore, another window coming to the front, a window finishing a move or resize) and also checks a few times a second. It shows when YouTube Music is minimized, or when more than half of it is hidden behind other windows. It hides once at least two-thirds of it is back in view. A YouTube Music window that's in plain view on another monitor doesn't bring it up, and it doesn't pop up over games, full-screen videos or slideshows. To have it show only on minimize, untick **Show when YouTube Music is covered** in the tray menu.
- **Song info and controls:** these come from Windows' own media controls (the same source as the volume flyout), so nothing inside YouTube Music is changed and you stay signed in as usual.
- **Choosing the right session:** the session reported by the installed web app is matched against the song title in the YouTube Music window, so a video playing in an ordinary browser tab is ignored. Once found, the app's session id is remembered, so a paused song (whose window title is just "YouTube Music") is still recognized.

</details>

<details>
<summary><b>Design touches</b></summary>

- **Colors from the artwork:** the artwork's main color fills the left and its second color the right, meeting at a soft, wavy edge that slowly drifts and tilts around the middle. Both are bright, bold colors built in OKLCH (a color model where equal lightness looks equally bright). Covers with a single main color get a nearby shifted shade on the right. It fades to the next song's colors.
- **Smooth animations:** it fades and slides in when you minimize, and the artwork crossfades between songs.
- **Sharp on every monitor:** it renders at each monitor's own display scaling, with pixel-snapped text that stays crisp while it scrolls.
- **Snaps to the bottom:** drop it near the bottom edge or a bottom corner and it glides into place. Anywhere else, it stays where you drop it. It remembers the spot, and a snapped corner stays that corner even if monitors or scaling change.
- **Out of the way:** it never takes keyboard focus and stays out of Alt+Tab.

</details>

<details>
<summary><b>Build it yourself</b></summary>

No SDK is needed. It's built with the C# compiler that ships with Windows (.NET Framework 4.x).

```powershell
.\build.ps1             # builds, installs to %LOCALAPPDATA%\Programs\YT Music Mini and starts it
.\build.ps1 -NoInstall  # only builds into .\bin
```

The first run turns on "Start with Windows" by putting a YT Music Mini shortcut in your Startup folder (versions before 1.0.5 used a registry entry, which some Windows 11 setups skip at sign-in; it's replaced automatically). To turn it off, right-click the tray icon (in the hidden-icons area by the clock). The tray menu also has **Show when YouTube Music is covered** (on by default) and **Exit**.

To check the design without touching any media:

```powershell
.\bin\YTMusicMini.exe --preview        # neutral colors
.\bin\YTMusicMini.exe --preview 140    # tinted as if the artwork were green (any hue 0-360)
.\docs\make-screenshot.ps1             # re-renders the README images in docs\ (the GIF needs ffmpeg)
```

`--preview` also takes `--title`, `--artist`, `--art <image>`, `--position m:ss`, `--duration m:ss`, `--snapshot <file.png>`, `--desktop` (snapshot on a simulated Windows desktop), `--compact` (the compact player) and `--demo <folder>` (the animated demo, as PNG frames).

The background colors live in `Theme` (`BgLightness`, `Bg2Lightness`, `BgChroma`) and the edge and its motion in `MiniWindow` (`GradientEdge`, `GradientMovement`, `GradientSpeed`) in `MiniPlayer.cs`. `--preview` also takes `--hue2` to set the right-hand color.

| File | Purpose |
|---|---|
| `MiniPlayer.cs` | The whole app (C# 5, WPF) |
| `build.ps1` | Compile, install and start |
| `make-icon.ps1` | Draws `app.ico` (run automatically by the build) |
| `app.manifest` | Tells Windows the app handles per-monitor display scaling |
| `docs/make-screenshot.ps1` | Renders the README images (`docs/demo.gif`, `docs/desktop.png`, `docs/mini-player.png`, `docs/compact-player.png`) |

Settings and a small log are kept in `%LOCALAPPDATA%\YT Music Mini`.

</details>
