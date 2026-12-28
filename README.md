# extremeOS

English | [繁體中文](README.zh-TW.md)

A desktop that runs in the browser and brings my web tools together in one place. Click an icon to open a tool in a window you can move, resize and place side by side, on top of animated, interactive wallpapers.

The whole desktop is a single `index.html` written in plain HTML, CSS and JavaScript, with no framework and nothing to install or build.

## Getting started

Open `index.html` in a browser. Keep `strata.png`, the default wallpaper, in the same folder.

The interface starts in Traditional Chinese. Click "EN" on the right of the taskbar to switch to English; your browser remembers the choice.

The desktop works offline, but each app is a separate website and needs an internet connection. Offline, text falls back to system fonts.

## Included apps

| Name | What it does |
| --- | --- |
| [WowFocus](https://highq77.github.io/claude-0023-wowfocus/) | Depth of field for photos |
| [P5.py](https://highq77.github.io/claude-0022-p5.py/) | Creative Python in the browser |
| [Paper](https://highq77.github.io/claude-0021-paper/) | Documents, slides and sheets |
| [IDBSQL](https://highq77.github.io/claude-0019-idb-sql-manager/) | Manage IndexedDB with SQL |
| [PeerRoom](https://highq77.github.io/claude-0018-mini-room/) | Encrypted peer-to-peer video calls |
| [Ink (墨韻)](https://highq77.github.io/claude-0015-calligraphy/) | Chinese calligraphy brush |
| [Works](https://highq77.github.io) | William77’s portfolio |

## Wallpapers

Click the wallpaper button on the right of the taskbar to change it.

| Wallpaper | Interaction |
| --- | --- |
| Strata (default) | Still image |
| 101 Fireworks | Click the sky to launch fireworks, click Taipei 101 to set off a barrage, and move the mouse to look around |
| Storm at Sea | Drag to orbit the camera, or drag up to dive underwater. Scroll to zoom, and click to call down lightning |
| Koi Pond | Click the water to feed the fish, move across it to make ripples, and drag the lily pads and lotus flowers |
| Firefly Meadow | Move to part the grass, click it to startle the fireflies, and click a dandelion to scatter its seeds |
| My Photo | Use your own image |

"Time-of-day colors" offers Dawn, Day, Dusk and Night. Auto follows the current time.

## Controls

| Action | How |
| --- | --- |
| Search for and open an app | `⌘K` or `Ctrl+K`, arrow keys to select, `Enter` to open |
| Maximize or restore a window | Double-click the title bar, or drag the window to the top edge |
| Place windows side by side | Drag a window to the left or right edge |
| See all windows | Window overview button on the left of the taskbar |
| Arrange icons | Drag them; right-click the desktop and choose "Tidy icons" to reset |
| Switch language | "EN" / "中文" button on the right of the taskbar |
| Close a panel or the window overview | `Esc` |

Switching language affects only the desktop. Set the language inside each app separately.

## Browser requirements

- The four animated wallpapers need **WebGL2**.
- Storm at Sea and 101 Fireworks are demanding on the graphics card. Storm at Sea lowers its resolution automatically when it can’t keep up; if it still isn’t smooth, choose another wallpaper.
- Animated wallpapers pause while a maximized window covers them.
- If your system is set to reduce motion, animated wallpapers show a still picture.
- Tested only in desktop Chrome so far. Safari, Firefox and touch devices have not been fully tested.

## Where your data is stored

Language, wallpaper, time-of-day colors, icon positions, open windows and your own photo are kept in this browser’s localStorage and never uploaded. Clearing browsing data restores the defaults. A very large photo may not fit; if so, the default wallpaper returns after a refresh.

## Customizing

Everything is in `index.html`. Search for the names below to find each part. Interface text is written as `['中文', 'English']`; use a single string when both languages are the same.

| To change | Search for |
| --- | --- |
| Apps | `const APPS` |
| Interface text | `const TEXT` |
| Wallpaper names and tips | `const WALLS`, `const TIPS` |
| Still wallpapers and thumbnails | `const ART` |
| List of animated wallpapers | `const LIVE` |
| Vignette, chromatic aberration and grain in 101 Fireworks and Storm at Sea | `const LENS` (one per wallpaper) |
| Brightness of the ship’s lights in Storm at Sea | `GLOW` |

To add an app, add an entry to `APPS`:

```js
{id:'myapp', name:'My App', desc:['中文說明', 'English description'], url:'https://example.com/',
 bar:'#131415', fg:'#ffffff', w:1100, h:740, icon:`<rect width="64" height="64" fill="#1d1e20"/>`},
```

`bar` and `fg` are the title bar’s background and text colors, `w` and `h` are the default window size, and `icon` is the contents of a 64 × 64 SVG. The website must allow being embedded in an iframe, or the window will be blank.

## Files

| File | Description |
| --- | --- |
| `index.html` | The whole desktop |
| `strata.png` | Default wallpaper |
| `tips.txt` | Original list of app names and URLs; not read at runtime |
