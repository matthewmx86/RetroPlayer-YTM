# RetroPlayer-YTM

WMP-inspired Firefox `userChrome.css` / `userContent.css` themes for YouTube Music.

These themes restyle the Firefox window itself (hiding toolbars, changing chrome, etc.) so YouTube Music looks and feels more like a classic media player. They are **not** regular Stylus/userstyle themes.

## Screenshots

![WMP9 Theme](Screenshots/wmp9_2.png)

![WMP9 Theme](Screenshots/wmp9.png)

![WMP10 Theme](Screenshots/wmp10.png)

## ⚠️ Important: Use a Dedicated Profile

**Do not install these themes in your main Firefox profile.**

The included `userChrome.css` hides the address bar, tabs, and most browser UI. If you apply it to your normal profile, Firefox becomes unusable for regular browsing.

Always create and use a separate profile that is only for YouTube Music.

## Installation

1. Create a new Firefox profile  
   - Type `about:profiles` in the address bar, or  
   - Run `firefox -P` and create a new profile (e.g. name it `yt-music`).

2. Download or clone this repository.

3. Copy the `chrome` folder from the theme you want into the profile directory.

   Profile locations (typical):
   - **Linux**: `~/.mozilla/firefox/<profile-folder>/`
   - **Windows**: `%APPDATA%\Mozilla\Firefox\Profiles\<profile-folder>\`
   - **macOS**: `~/Library/Application Support/Firefox/Profiles/<profile-folder>/`

   Final structure should look like:
   ```
   <profile-folder>/
   └── chrome/
       ├── userChrome.css
       └── userContent.css
   ```

4. Enable userChrome styles (if not already enabled):
   - Go to `about:config`
   - Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`
   - Restart Firefox

## Launching

Always start Firefox with the dedicated profile and open YouTube Music directly.

### Linux example
```bash
firefox -P yt-music --name YouTube_Music --class YouTube_Music --no-remote https://music.youtube.com
```

### Windows (shortcut)
Create a shortcut with a target like:
```
"C:\Program Files\Mozilla Firefox\firefox.exe" -P yt-music --no-remote https://music.youtube.com
```

### macOS
```bash
/Applications/Firefox.app/Contents/MacOS/firefox -P yt-music --no-remote https://music.youtube.com
```

You can also pin the window or set it to start maximized for a more app-like feel.

## Themes

- **WMP10** – Inspired by Windows Media Player 10
- **WMP9** – Inspired by Windows Media Player 9

More themes coming.

## Known Issues
Mini player and fullscreen modes are not currently supported and are visually broken when using these themes. Work in progress...

## License

MIT — feel free to use, modify, and redistribute.
