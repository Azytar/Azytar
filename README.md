# Azytar

I build tools for my Linux desktop in **Rust**. Maverick decides where my terminal window goes. IZAR decides where each dot in `⣿` goes.

## [Maverick](https://github.com/Azytar/Maverick) · X11 window manager

Maverick tiles windows in columns that scroll horizontally. Adding a column leaves the others at their original width.

Press <kbd>Super</kbd> + <kbd>O</kbd> to zoom out. Maverick scales a live preview of each window. You can see more of your desktop without making your browser rewrap a single line of text.

[Architecture](https://github.com/Azytar/Maverick#architecture) · [How Overview works](https://github.com/Azytar/Maverick#overview-is-a-navigation-viewport) · [`maverickctl`](https://github.com/Azytar/Maverick#maverickctl)

## [IZAR](https://github.com/Azytar/Izar) · Vulkan terminal emulator

IZAR has its own VT parser, text shaping pipeline and Vulkan renderer. I can test how text wraps and where the cursor lands after a resize without starting X11 or touching the GPU.

A fallback font once left visible gaps in Braille plots. Now the shader positions the eight dots in `⣿` on a 2 × 4 grid, keeping the spacing even across cell boundaries.

[Architecture](https://github.com/Azytar/Izar/blob/main/docs/ARCHITECTURE.md) · [Why Braille plots had gaps](https://github.com/Azytar/Izar/blob/main/docs/CELL_GRAPHICS.md#why-braille-plots-had-gaps)

---

*Simple doesn't mean easy.*
