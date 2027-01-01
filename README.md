<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
  <img src=".github/assets/banner-light.png" alt="plex-discord-presence" width="100%">
</picture>

## Features

- Zero dependencies: one file, Node.js built-ins only
- LAN-only: talks only to your Plex server and the Discord desktop app
- "Watching" for video and "Listening" for music, with a progress bar
- Templates, filters and pause options for your own text
- Browser sign-in to Plex and autostart on Windows, macOS and Linux

## Quick start

Get the one-line installer for your system from the [install page](https://zeroxmrcl.github.io/plex-discord-presence-web/). It installs Node.js if needed, then runs setup, install and status.

Or from a clone:

```bash
node presence.js setup     # sign in to Plex in your browser
node presence.js install   # start automatically at login
node presence.js status
```

Needs Node.js 18 or newer and the Discord desktop app on the same computer.

## Stack

Node.js 18+, no dependencies

## License

[PolyForm Noncommercial 1.0.0](LICENSE), © zeroXmrcl. Releases up to 2.1.0 remain under the MIT License.
