# vtium

**vtium is a terminal that runs on the Linux console.**

It takes the place of the login prompt on a Linux virtual terminal, the text screen you reach with Ctrl+Alt and a function key, and turns it into a full terminal: 24-bit color, color emoji, pictures, mouse reporting, right-to-left text, and text in every script your fonts cover. It draws through KMS/DRM, on the CPU or the GPU, with no display server.

- **Read about it:** [vtium.github.io/vtium](https://vtium.github.io/vtium/), the documentation.
- **Try it in your browser:** [vtium.github.io/vtium-demo](https://vtium.github.io/vtium-demo/) boots a small Linux system that starts vtium, inside the browser tab. Nothing is installed.
- **Get the code:** [vtium/vtium](https://github.com/vtium/vtium) holds vtium, its configuration tool vtium-config, its tests and its decision records.

## The other repositories

| Repository | What it does |
|---|---|
| [vtium-demo](https://github.com/vtium/vtium-demo) | Builds the demo image from vtium's releases and publishes the page that runs it in a browser on [unkernel](https://github.com/pithings/unkernel). |
| [vtium-arch](https://github.com/vtium/vtium-arch) | Packages vtium for Arch Linux, as published in the AUR. |
| [vtium-debian](https://github.com/vtium/vtium-debian) | Packages vtium as .deb files for Debian 13 and later. |
| [bad-apple-vtium](https://github.com/vtium/bad-apple-vtium) | Plays Bad Apple!! in the terminal through ASCII, Braille, sixel, emoji and kitty graphics, to show what a terminal can draw. |
| [unicode-bidi](https://github.com/vtium/unicode-bidi) | vtium's fork of servo's unicode-bidi, which lays out right-to-left text for vtium. |

vtium is alpha software. Issues and pull requests go to the repository they concern.
