#           ❄︎ WinterIsComing ❄︎

Let it snow on your Mac! ☃️

Snow falls on your desktop and piles up on your windows and Dock. Roll it into snowballs and build a little snowman. It's all one Swift file, and every flake is drawn in code.

<!-- ![demo](docs/demo.gif) -->

## What it can do ✨

- 🌨️ **Cozy snowfall**: three layers of flakes (near, middle and far) drifting in a gentle wind
- 🏔️ **Snow piles up** on top of your windows, along the Dock and at the bottom of the screen, up to half the screen tall
- 🪟 **Drag a window and *whoosh*!** The snow flies off. The faster you drag, the farther it goes
- ⚪ **Roll snowballs** just by moving your mouse sideways over the snow (no clicking!). They grow as they roll
- 🎳 **Snowballs push each other** along, and one that's pushed off the edge falls down
- 🖐️ **Hold a snowball** with the left mouse button and carry it anywhere
- ⛄ **Stack snowballs** and they turn into a snowman with a carrot nose and a red scarf. Pick how many it takes (2 to 10) in the menu
- 💥 **A falling snowball goes *poof*** into a soft heap of snow, ready to be rolled again
- 🌪️ **Snowstorm mode**: thousands of flakes blown sideways by strong, gusty wind
- 🎉 **Snow Burst!**: one click dumps a huge load of snow on the whole screen at once

## Try it 🚀

```sh
git clone https://github.com/ziggy3412/winter-is-coming.git
cd winter-is-coming
zsh build.sh
```

Click the ❄︎ in the menu bar to:

- **Pause Snow** / **Resume Snow**
- **Snow Amount**: Light, Medium, Heavy, Extra Heavy or Snowstorm
- **Snow Burst!**: drop a big pile of snow all at once (shortcut: **B** while the menu is open)
- **Snowman Size**: how many stacked snowballs make a snowman, from 2 to 10 (remembered between launches)
- **Clear Snow** or **Quit**

- No `swiftc`? Run `xcode-select --install` first.
- Want snow on the Dock too? Turn on **Terminal** in System Settings → Privacy & Security → Accessibility.

## Make it yours 🎨

Every setting lives at the top of `WinterIsComing.swift` (`enum Cfg`): how many flakes fall, how fast they fall, how big a snowball can grow… Change a number and run `zsh build.sh` again. A few fun ones:

| Setting | Default | What it does |
|---|---|---|
| `pileMaxFraction` | `0.5` | Max snow height as a share of the screen height (0.5 = half) |
| `stormFlakes` | `2500` | Number of flakes in Snowstorm mode |
| `stormWind` | `4` | How many times stronger the wind is in Snowstorm mode |
| `burstFlakes` | `4000` | Number of flakes dropped by Snow Burst! |
| `snowmanBalls` | `3` | Starting snowman size (you can also change it in the menu) |

## License

[MIT](LICENSE) · Made with 💙 and a little help from Claude

Based on [WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING) by yike-shi, with taller snow, Extra Heavy and Snowstorm modes, Snow Burst!, and adjustable snowman size added.
