<div align="center">

<img src="snap/gui/arke.png" alt="Arke logo" width="128" />

# Arke

**A file manager with tabs, previews and fast search.**

[![arke](https://snapcraft.io/arke/badge.svg)](https://snapcraft.io/arke)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Arke](https://github.com/Koimsurai/Arke), a GPU-rendered file manager.

</div>

---

## Getting Started

<a href="https://snapcraft.io/arke"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install arke --beta
```

Launch Arke from your application menu. Settings are managed in the app.

| Optional access | Command |
| --- | --- |
| Mounted removable media | `sudo snap connect arke:removable-media` |
| Save passwords in your desktop keyring | `sudo snap connect arke:password-manager-service` |

## Configure

There are no `snap set` options.

## Limitations

- The upstream Linux build is a release preview.
- Local file access is limited to visible files in your home directory and connected removable storage.
- Administrator operations, whole-system indexing, and replacing the default file manager are unavailable.
- Video previews use the codecs provided by the GNOME runtime.

## Build

```bash
git clone https://github.com/sidalit/arke-snap.git
cd arke-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/arke-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/Koimsurai/Arke/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/arke-snap/blob/main/LICENSE). The Arke source changes in `snap/patches/` follow [Arke's license](https://github.com/Koimsurai/Arke/blob/v0.13.0-rc.1/LICENSE).
