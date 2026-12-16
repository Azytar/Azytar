![Azytar — Systems, graphics and computation · Linux, Rust, Vulkan](assets/horizon.svg)

I write systems software in **Rust** for my **Linux** desktop. Maverick decides where my terminal window goes. IZAR decides where each dot in `⣿` goes.

I like tracing a single keystroke through the system, from the X11 event that starts it to the pixels that change on screen.

## [Maverick](https://github.com/Azytar/Maverick) · Spatial tiling window manager

Open a new column and the workspace grows sideways. Your editor keeps its width. Press <kbd>Super</kbd> + <kbd>O</kbd> and Overview shows live previews without asking applications to resize.

**[Maverick 2.0.0-rc.1](https://github.com/Azytar/Maverick/tree/develop)** on `develop` lets you adjust the height of each row. Enable `stillpoint` and the desktop scrolls only when the focused column falls outside the viewport, just enough to bring it back into view.

One binary now handles both `maverick reload` and `maverick restart`. A restart preserves the layout, floating window positions and camera position.

[Watch the 41-second demo](https://github.com/Azytar/Maverick/blob/develop/docs/screenshots/motion.webp) · [Layout](https://github.com/Azytar/Maverick/blob/develop/docs/layout.md) · [Migration guide](https://github.com/Azytar/Maverick/blob/develop/docs/migration-2.0.md) · [Español](https://github.com/Azytar/Maverick/blob/develop/README.es.md)

## [IZAR](https://github.com/Azytar/Izar) · Vulkan terminal emulator

IZAR takes bytes from a Linux pseudoterminal, parses escape sequences, shapes Unicode text and draws the grid with Vulkan. The terminal core can reflow text and track the cursor through a resize without opening a window.

The **[`develop` branch](https://github.com/Azytar/Izar/tree/develop)** uses Fontconfig when available, opens OSC 8 links with <kbd>Ctrl</kbd> + click and lets you change Vulkan presentation modes without restarting the terminal.

[Architecture](https://github.com/Azytar/Izar/blob/develop/docs/ARCHITECTURE.md) · [Compatibility report](https://github.com/Azytar/Izar/blob/develop/reports/universal-compatibility/FINAL_VERDICT.md) · [Performance](https://github.com/Azytar/Izar/blob/develop/docs/PERFORMANCE.md)

## Engineering notes

- **[Why did Braille plots have gaps?](https://github.com/Azytar/Izar/blob/develop/docs/CELL_GRAPHICS.md)** A fallback font spaced dots unevenly across cells. The shader now places the eight dots in `⣿` on a uniform 2 × 4 grid.
- **[Why did a hyperlink benchmark take 32.6 seconds?](https://github.com/Azytar/Izar/blob/develop/reports/universal-compatibility/PERFORMANCE_REGRESSION.md)** Once the link table filled up, each new link triggered a scan of 10,000 scrollback rows. Spacing out those scans brought the same benchmark down to **28.2 ms**.
- **[Can I test focus without stealing it from my editor?](https://github.com/Azytar/Maverick/blob/develop/docs/testing/native-suite.md)** Maverick’s Rust test suite starts its own X server with Xvfb, creates windows and checks which one has focus and which one is on top.

---

*Simple doesn't mean easy.*
