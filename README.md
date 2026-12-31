# Colmillo

![Colmillo banner](docs/assets/colmillo-banner.png)

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/License-OFL_1.1-green)

<p align="center">
  <strong>Chunky ✦ Readable ✦ Free</strong><br>
  <em>A pixel font with cut corners, born in the game Venom Sweep.</em>
</p>

<p align="center">
  <a href="#about">About</a> ✦
  <a href="#download">Download</a> ✦
  <a href="#verify">Verify</a> ✦
  <a href="#compatibility">Compatibility</a> ✦
  <a href="#license">License</a>
</p>

---

## About

**Colmillo** is a pixel font with 2 px stems, 7 px capitals and 240 characters: Basic Latin, Latin-1 and a few typographic extras. This repository only distributes the font files.

Part of the Sxnnyside Project ecosystem.

![Colmillo specimen](specimen.png)

## Download

Get `colmillo-<version>.zip` from the [Releases page](https://github.com/sxnnyside-project/colmillo/releases).

| File | Use |
|---|---|
| `Colmillo.otf` | Desktop apps (recommended) |
| `Colmillo.ttf` | Desktop apps and game engines that prefer TrueType |
| `Colmillo.woff2` | Web |

On desktop, install the OTF **or** the TTF, not both. On macOS, open the file with Font Book.

For the web:

```css
@font-face {
  font-family: "Colmillo";
  src: url("Colmillo.woff2") format("woff2");
}
```

## Verify

Every release ships a `SHA256SUMS` file next to the zip:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On macOS use `shasum -a 256 -c SHA256SUMS --ignore-missing`. If the checksum does not match, download the file again from the Releases page.

## Compatibility

| Version | Formats | Notes |
|---|---|---|
| `1.0.0` | OTF, TTF, WOFF2 | Sharpest at multiples of 12 px with antialiasing off |

No kerning and a single weight.

## License

[SIL Open Font License 1.1](OFL.txt). You may use, modify and redistribute the font, including inside commercial products, but not sell it on its own.

---

<p align="center">
  <strong>Colmillo</strong> — A Sxnnyside Project<br>
  <em>&copy; 2026 Sxnnyside Project</em>
</p>
