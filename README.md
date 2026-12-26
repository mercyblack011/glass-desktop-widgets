# Glass Desktop Widgets

macOS-style frosted glass widgets for the Windows 11 desktop, made as a
[Windhawk](https://windhawk.net/) mod.

![Glass Desktop Widgets on the desktop](images/desktop.png)

The glass is drawn by the mod itself: your wallpaper is blurred, given a smoky
tint and clipped to smooth rounded corners, with a thin light rim and a soft
shadow. The widgets sit on the desktop under your windows and stay visible when
you press Win+D.

## Widgets

| Widget | What it does |
|---|---|
| **Switches** | Volume slider (drag or scroll), sound settings button, mute toggle |
| **Battery** | Ring gauge and percentage, with alarms to unplug when charged and plug in when low |
| **Calendar** | Month view with today highlighted, plus your to-do list |
| **Sunset / Sunrise** | Sun path with the sun's live position and the next sunset or sunrise |
| **Moon** | The real current moon phase |
| **Clock** | Analog clock with a smooth second hand |
| **Text clock** | Big letter-spaced weekday with date and time (works with fonts like Anurati) |
| **System** | Live CPU and RAM rings |
| **Storage** | Used and free space for your drives |
| **Network** | Today's total data use, download and upload, and the current connection (Wi-Fi name or Ethernet) |
| **Top apps** | The 5 apps that used the most internet today |
| **To-do list** | Your own tasks: + adds one, click to tick it off, right-click to delete or clear completed |
| **Music player** | Album art, title, artist, progress bar and previous / play-pause / next for whatever is playing |
| **Playback** | Compact play-pause / previous / next card over the album art |
| **Power button** | One click to shut down, restart, sleep, hibernate, lock, sign out or turn off the screen |

It can also show your **internet speed inside the taskbar clock**, for example
`🔼 0.00 MB/s | Dec 26 2026` over `🔽 0.00 MB/s | 12:10:05 AM`.

| | |
|---|---|
| ![Text clock](images/text-clock.png) | ![Top apps and network](images/top-apps.png) |
| ![Battery alarm](images/battery-alarm.png) | ![Power button](images/power-button.png) |

![Music player and playback](images/music-playback.png)

![To-do list](images/todo.png)

## Install

1. Install [Windhawk](https://windhawk.net/).
2. In Windhawk, click **Create a new mod**, replace the sample code with
   [`glass-desktop-widgets.wh.cpp`](glass-desktop-widgets.wh.cpp), then click
   **Compile** and **Exit editing mode**.
3. Open the mod's **Settings** to pick widgets, glass style, colours, battery
   alarm levels, the power button action and more.

## Using it

- **Drag** a widget to move it. Positions are remembered.
- **Right-click** a widget for options: lock positions, auto-arrange, hide,
  widget-specific actions.
- Set **Latitude / Longitude** in settings for correct sunrise and sunset times.
- The music player and playback widgets work with Spotify, YouTube and other
  sites in browsers, and any app in the Windows media flyout. AIMP is supported
  through its remote interface (with the cover from your music file), and VLC,
  foobar2000, Winamp, MusicBee, PotPlayer, MPC-HC and others are read from
  their window title.
- For the text clock look, install the free fonts **Anurati** and **Quicksand**,
  or right-click the text clock and choose the font files.

## Notes

- Windows 11, 64-bit.
- The taskbar clock speed meter changes the clock's text, so turn off the speed
  lines in *Taskbar Clock Customization* (or that mod) if you use it.
- While the clock speed meter is on, the mod turns on Windows' "Show seconds in
  system tray clock" setting and restores it when turned off.
- The power button runs its action immediately. Turn on **Ask before running**
  in settings if you want a confirmation.

## License

[MIT](LICENSE)
