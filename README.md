<p align="center">
  <img src="docs/banner.png" alt="Sonora" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Windows-Setup.exe"><img src="https://img.shields.io/badge/Windows-Installer_.exe-17161c?style=for-the-badge&labelColor=e8a33d" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Linux-x86_64.AppImage"><img src="https://img.shields.io/badge/Linux-AppImage-17161c?style=for-the-badge&labelColor=e8a33d&logo=linux&logoColor=white" alt="Download the AppImage for Linux"></a>
  <a href="#download"><img src="https://img.shields.io/badge/.deb_·_.rpm-17161c?style=for-the-badge&labelColor=e8a33d" alt="Other Linux packages"></a>
  <a href="https://github.com/Amariless/Sonora-source"><img src="https://img.shields.io/badge/Source_code-e8a33d?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Sonora/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Sonora?label=version&color=e8a33d" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Sonora/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Sonora.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-3d444d" alt="GPL 3.0 license">
  <img src="https://img.shields.io/badge/platform-Windows_|_Linux-3d444d" alt="Windows and Linux">
</p>

<p align="center">
  <img src="docs/01-now-playing.png" alt="Sonora playing a song: the library list on the left, the cover and synced lyrics on the right" width="100%">
</p>

## What it is

Sonora is a music player for the songs you keep as files. Point it at your music folder and it builds the library by itself: artists, albums, genres and covers. It needs no account and works offline.

The first time you open it, a short welcome asks for your music folder, a theme, where playlists live and how to find lyrics.

## Highlights

<table>
<tr>
<td width="50%"><img src="docs/02-cinema-mode.png" alt="Cinema mode: a full-screen visualizer with the lyrics on top"></td>
<td width="50%"><img src="docs/03-lyrics-sync.png" alt="The lyrics sync editor with the waveform and a marker on every line"></td>
</tr>
<tr>
<td valign="top"><b>Cinema mode.</b> The whole screen becomes a MilkDrop visualization that reacts to the music, with the lyrics floating on top. It can change with every song or every few seconds, and you can keep favorites and hide the ones you don't like.</td>
<td valign="top"><b>Lyrics that follow the song.</b> From <code>.lrc</code> files next to your songs, from their tags, or looked up online (LRCLIB and NetEase; optional). No synced lyrics? Play the song and tap a key on each line, with the waveform as a guide.</td>
</tr>
</table>

### Console mode

Your music on a real CRT screen: curved glass, glow, reflections on the frame and letters that fade slowly. Move through songs, artists, albums and playlists with the arrow keys, like on an old console. It needs a graphics card to run well.

<p align="center">
  <img src="docs/04-console.png" alt="Console mode with the Colour Television screen: a list of songs on a curved tube" width="100%">
</p>

<p align="center">
  <img src="docs/05-console-screens.jpg" alt="Several of the 23 screens: amber, green phosphor, blue home computer, worn television and more" width="100%">
  <br><b>23 screens</b>, each with its own font, color and tube. You can adjust every one, and it remembers your changes.
</p>

The effect comes from [cool-retro-term](https://github.com/Swordfish90/cool-retro-term) by Filippo Scognamiglio, through [this fork](https://github.com/Amariless/cool-retro-term).

### Winamp and Windows Media Player skins

The mini player can wear the skins you remember. Drop one on the window, or right-click the mini player to switch.

#### Winamp

<table>
<tr>
<td width="42%"><img src="docs/07-winamp.png" alt="The mini player as classic Winamp: main window, equalizer and playlist, one under the other"></td>
<td valign="top"><br>The mini player becomes Winamp, with its windows, menus, buttons and animations. Your songs, queue and equalizer are the ones in Sonora, and the theme of the app stays as it is. Right-click to switch between your skins.<br><br>
<b>Classic skins</b> (<code>.wsz</code>), drawn by <a href="https://github.com/captbaritone/webamp">Webamp</a>: main window, equalizer, playlist, visualizer and shade mode.<br><br>
<b>Modern skins</b> (<code>.wal</code>), experimental: free shapes, sliding drawers and color themes. Some of them may not work well yet.<br><br>
The <a href="https://skins.webamp.org">Winamp Skin Museum</a> has thousands to choose from.<br><br>
<sub>The skin in the picture was made for this project. Sonora does not include Winamp skins.</sub></td>
</tr>
</table>

#### Windows Media Player

Skins in <code>.wmz</code> format work too, on Linux only and still experimental. They are drawn by the engine of [nts-desktop-wmp](https://github.com/data-tuna/nts-desktop-wmp) and run isolated, without access to your files or the internet.

- Extra windows such as the playlist and the equalizer, drop-down menus, fades, animated pictures and sounds.
- Shuffle, repeat, equalizer presets, star ratings and the cover in the video area.
- Sonora's own visualizers inside the skin, if you turn them on in *Settings → Appearance → Mini player*.
- Right-click for the mini player options. Hold Ctrl and scroll to resize it.

Not everything works: skins cannot play video or choose playlists from inside, and a few behave only in part.

Sonora does not include any of these skins.

### Themes for the whole window

<p align="center">
  <img src="docs/06-glass.png" alt="Sonora with the Glass theme: translucent panels over a blue sky and green hills" width="100%">
</p>

**Glass** (in the picture) brings back glossy buttons, translucent panels and a bright sky; its controls are adapted from [7.css](https://github.com/khang-nd/7.css) by Khang Nguyen Duy. There are also Sonora and Native, both in dark and light, System (your desktop colors), Groove, Trace, Neon and Moss. The theme list says which ones use more of your computer.

**Make your own.** A theme is a folder or a `.zip` with a small text file and, if you like, images, cursors and sounds. Install it from *Settings → Appearance → Themes*. The [theme guide](https://github.com/Amariless/Sonora-source/blob/main/docs/themes.md) explains every option.

### And the basics

<table>
<tr>
<td width="50%"><img src="docs/08-welcome.png" alt="The first step of the welcome, with the language choices"></td>
<td valign="top"><br><b>Ready in a minute.</b> The welcome sets your language, music folder, look, playlists and lyrics.<br><br>
<b>Browse your way.</b> Library, artists, albums and genres, plus smart lists: most played, recently added and songs you haven't heard in a while.<br><br>
<b>Colors from the cover.</b> The side panel and cinema mode can take their color from the cover that is playing.</td>
</tr>
</table>

<details>
<summary><b>Sound</b></summary>
<br>

- No gaps between songs, optional crossfade, and volume normalization with ReplayGain.
- An equalizer with presets and profiles for many headphone models (from AutoEq).
- On Windows, bit-perfect output: lossless files go to your sound card untouched (WASAPI exclusive mode).
- Plays MP3, FLAC, WAV, ALAC, AIFF, OGG and more.

</details>

<details>
<summary><b>Library and playlists</b></summary>
<br>

- Fast with thousands of songs. The library updates itself when you add or remove music, and songs on a network folder stay listed while it is disconnected.
- Smart playlists that fill themselves from rules.
- Open and save `.m3u8` and `.pls` playlists, and import the ones from MusicBee.
- Edit tags and lyrics, and cut a song to the part you like (MP3s are cut without re-encoding).
- Ratings, favorites and columns you can arrange.
- A mini player for when you only want the controls, with its own options.

</details>

<details>
<summary><b>Your year in music, and sharing</b></summary>
<br>

- **Unwrapped** turns what you played into a full-screen story: minutes listened, your song, artist and genre of the year, your best days and streaks. It is computed on your computer, and you can export it as an image, PDF or data file.
- Optional Last.fm and ListenBrainz scrobbling, and showing what you play on Discord.

</details>

<details>
<summary><b>Privacy</b></summary>
<br>

No account and no tracking. Sonora only goes online for the update check and for what you turn on: lyrics lookups, Last.fm, ListenBrainz, Discord, and the birthplace of your artists in Unwrapped.

</details>

<details>
<summary><b>What's new in 1.4</b></summary>
<br>

**1.4.1**

- Lyrics sync editor: hold the arrows that move every marker to keep moving them, or click the number and type the offset.

**1.4.0**

- Mini player: right-click opens a menu with your skins, its size, its position and its settings. Ctrl + wheel changes its size, and each skin remembers its own.
- You can choose whether Sonora opens in the normal window, the mini player or console mode.
- Windows Media Player skins (`.wmz`, Linux only): shuffle, repeat, star ratings, equalizer presets, drop-down menus and the cover in the video area now work, and more skins look right.
- Those skins can also show Sonora's own visualizers. It is off by default: turn it on in *Settings → Appearance*.
- Console mode: new screens with their own backdrop and sounds, and its options are also in *Settings*.

**1.3.0**

- Windows Media Player skins (`.wmz`, Linux only) can open their extra windows, such as the playlist and the equalizer. More skins open, playlists fill, and buttons show their names on hover.
- Skins use less memory: their windows share one copy of the file and only load what they draw.
- Sonora asks before replacing a skin or theme you already have.
- The welcome tour has an optional step to customize the player bar, the play button, the mini player and console mode.
- Console mode: the exit button is now part of the screen.

**1.2.1**

- Windows Media Player skins now have fades, animated size changes, animated GIFs and their own sounds. If you had already imported one, import it again to hear its sounds.
- *Settings → Credits* shows the version.

**1.2.0**

- On Linux, the mini player also takes Windows Media Player skins (`.wmz`), as an experiment.
- On Linux, the interface can no longer reach the internet by itself. Lyrics, scrobbling and updates work as before.
- A skin that cannot be opened no longer leaves the mini player empty.

**1.1.0**

- Winamp skins are now a choice for the mini player only, each with a real preview. Right-click the mini player to switch between them.
- Optional title bar buttons for the mini player and for console mode. Mini player settings moved to *Appearance*.
- Theme previews use covers from your own library.
- When one song is set to repeat, Sonora always shows it, even if you hid the repeat button.
- Console mode: color themes with several tones, the new Acid Orb theme, softer Long Persistence and Worn Television, and click to pause.
- Console mode fixes: the wheel, the sliders, resetting colors and the flicker of short fades.
- Keyboard shortcuts for every mode, which you can change in *Settings*.
- Every window fits the screen it opens on.

**1.0.1**

- Drop a Winamp skin on the window to add it to your themes. Themes also has a link to the Winamp Skin Museum.
- Importing the same skin again replaces it instead of adding a copy.
- The selected row is easier to read in console mode.

**1.0.0**

- **Console mode**, with 20 CRT screens you can adjust.
- **Winamp skins that work like Winamp**: the classic ones (`.wsz`) complete, and the modern ones (`.wal`) as an experiment.
- **Glass**, a new theme for the whole window.
- The theme list shows a real preview, and says which themes use more resources.
- You can install themes from a folder or a `.zip`.
- A switch to turn icon animations off, and a new motion for shuffle.
- Long song names use the free space of the player bar.
- The list of unused genres can be closed again.
- Texts that were still in Spanish are now translated.
- Credits link to the page of each author and library.

</details>

## Download

Click the file for your system. The links always point to the latest version.

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Windows 10 or 11** | [`Sonora-Windows-Setup.exe`](https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Windows-Setup.exe) | Run it. If SmartScreen appears, choose *More info*, then *Run anyway*. |
| **Any Linux** | [`Sonora-Linux-x86_64.AppImage`](https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Linux-x86_64.AppImage) | Make it executable (`chmod +x`) and open it. |
| **Ubuntu, Debian, Linux Mint** | [`Sonora-Linux-amd64.deb`](https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Linux-amd64.deb) | `sudo apt install ./Sonora-Linux-amd64.deb` |
| **Fedora, openSUSE** | [`Sonora-Linux-x86_64.rpm`](https://github.com/Amariless/Sonora/releases/latest/download/Sonora-Linux-x86_64.rpm) | `sudo dnf install ./Sonora-Linux-x86_64.rpm` or `sudo zypper install --allow-unsigned-rpm ./Sonora-Linux-x86_64.rpm` |

</div>

Tested: the `.deb` on Ubuntu 22.04, Ubuntu 24.04 and Debian 13; the `.rpm` on Fedora 44 and openSUSE Tumbleweed; the AppImage on Ubuntu 22.04, Debian 13, Fedora 44 and openSUSE Tumbleweed.

Not sure which Linux file to pick? Take the AppImage: it runs on any distribution and updates itself. The Linux builds are made on Ubuntu 22.04, so your system needs to be at least that recent.

Older versions and their notes are on the [Releases](https://github.com/Amariless/Sonora/releases) page. There is no macOS version.

**Updates** are signed, so Sonora only accepts files published here. Go to *Settings → General → Updates*. On Windows the installer runs by itself; the AppImage replaces itself; if you installed the `.deb` or `.rpm`, Sonora shows you the command to paste in a terminal.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

<p align="center">Sonora uses your system language and falls back to English.</p>

## Music in the screenshots

The songs and covers on this page are real, shared by their authors under Creative Commons Attribution:

- [*Ashes*](https://archive.org/details/JoshWoodward-Ashes) and [*Crawford Street*](https://archive.org/details/Crawford_Street-17897) by Josh Woodward, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- [*Directionless EP*](https://archive.org/details/DirectionlessEP) by Broke For Free, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)
- [*Glow*](https://archive.org/details/Scott_Buckley-glow) by Scott Buckley, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Sonora/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-e8a33d?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Sonora/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-e8a33d?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Sonora/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-e8a33d?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Sonora-source](https://github.com/Amariless/Sonora-source)**, under the GPL 3.0 license (or later): you can use it, change it and share it, as long as what you share stays under the same license. Versions up to 0.3.0 were MIT. The libraries inside Sonora, the fonts, the MilkDrop visualizations and the AutoEq headphone profiles keep their own licenses; the full list is in *Settings → Credits*.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Socialite"><img src="docs/apps/socialite.png" width="56" alt=""><br><b>Socialite</b></a><br><sub>All your chats</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
