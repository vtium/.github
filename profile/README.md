# VTium

**A terminal for the Linux console.** Log in on a virtual terminal and run your shell, editor or terminal multiplexer without a desktop. VTium supports true color, mouse input, inline images and text in multiple writing systems.

[Try it in your browser](https://vtium.org/try-in-browser/) · [Read the guides](https://vtium.org/) · [Download a VM](https://packages.vtium.org/) · [Explore the Rust API](https://lib.vtium.org/)

[![A VTium console showing a color directory listing, a Git graph, inline images and text in several writing systems](https://raw.githubusercontent.com/vtium/vtium/main/docs/showcase/hero.png)](https://vtium.org/showcase/)

In the [browser demo](https://vtium.github.io/vtium-demo/), log in as `demo` with no password. Run `vtium-demo-help` for things to try. To change the font, open `vtium-config tui` and press Alt+L for Looks.

VTium is in alpha. On your own machine, [try it on one virtual terminal](https://vtium.org/tutorial-try-vtium/) first. On Arch Linux, the packages enable VTium on every free virtual terminal by default.

## Find a repository

### Terminal and applications

| Repository | What it does |
|---|---|
| [vtium](https://github.com/vtium/vtium) | Contains the Linux console terminal, configuration editor, Rust engine, user guides and [contribution guide](https://github.com/vtium/vtium/blob/main/CONTRIBUTING.md). |
| [vtium-tools](https://github.com/vtium/vtium-tools) | Holds small programs for any terminal, run as `vt`. The first, `vt edit`, reads markdown with large headings and pictures. It is new and has no release yet. |
| [vtium-demo](https://github.com/vtium/vtium-demo) | Builds the browser demo and downloadable virtual machines for QEMU, VirtualBox and VMware. |
| [libvtium](https://github.com/vtium/libvtium) | Offers vtium’s terminal engine and renderer to other programs as a Rust library. |
| [vtium-fonts](https://github.com/vtium/vtium-fonts) | Builds Cullet Mono, an outline version of Terminus with icons, from pinned sources. |
| [vtium-qt](https://github.com/vtium/vtium-qt) | Opens a shell in a Qt 6 window. This experimental desktop terminal shows how to embed the Rust engine. |
| [unicode-bidi](https://github.com/vtium/unicode-bidi) | VTium’s fork of the Rust library that orders mixed left-to-right and right-to-left text for display. |
| [bad-apple-vtium](https://github.com/vtium/bad-apple-vtium) | Plays the same video using ASCII, Braille, sixel and other terminal graphics so you can compare them. |

### Linux packages

See [Downloads](https://packages.vtium.org/) for published files. The repositories below also contain packaging work still in development.

| Repository | What it does |
|---|---|
| [vtium-arch](https://github.com/vtium/vtium-arch) | Maintains Arch Linux build recipes for releases and development builds, including the [AUR packages](https://aur.archlinux.org/packages?K=vtium). |
| [vtium-debian](https://github.com/vtium/vtium-debian) | Builds `.deb` packages for Debian 13 and later. Work on Ubuntu packages is in progress. |
| [vtium-rpm](https://github.com/vtium/vtium-rpm) | Builds terminfo packages for Fedora and openSUSE Tumbleweed. Console packaging and installation tests are in development. |
| [vtium-apk](https://github.com/vtium/vtium-apk) | Reserved for Alpine Linux packaging. No APK packages are available yet. |

### Documentation and project pages

| Repository | What it does |
|---|---|
| [libvtium-docs](https://github.com/vtium/libvtium-docs) | Builds the [embedding guide and API reference](https://lib.vtium.org/) from the Rust crates, examples and guides in vtium. |
| [website](https://github.com/vtium/website) | Assembles the console guides, library reference and download links into static sites and tests them locally with nginx. |
| [.github](https://github.com/vtium/.github) | Holds this organization profile and the shared issue and pull request templates. |

## Talk to us

- [Ask a question](https://github.com/vtium/vtium/discussions/categories/q-a) or [share your setup](https://github.com/vtium/vtium/discussions/categories/show-and-tell).
- [Report a terminal problem](https://github.com/vtium/vtium/issues/new/choose), including issues with right-to-left text, or [suggest an idea](https://github.com/vtium/vtium/discussions/categories/ideas).
- [Report a security issue privately](https://github.com/vtium/vtium/security/advisories/new).
