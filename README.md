# ConvertX for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[ConvertX](https://github.com/C4illin/ConvertX) — the open-source
file converter: convert documents, images, audio, video and
ebooks between more than 1000 formats from the web interface —
for TerraMaster NAS devices running TOS 7.0+.

Single container with embedded SQLite. Packaged from the
official ConvertX container image,
`c4illin/convertx:v0.20.0` (Docker Hub; identical manifest digests to the GHCR image) (package version is 0.20.0).
The image is large (about 1.5 GB to download), so the first
install takes a while.

## License

ConvertX is licensed under the **AGPL-3.0** license (see
`upstream-LICENSE.txt`). There is no commercial carve-out in
the shipped image.

## First run

No account is packaged. On first use, create the first account
in the web interface promptly; registration closes after that.
Until the first account exists, anyone who can reach the port
could create it first, so keep it on a trusted LAN and do not
expose it beyond the LAN.

Sign-in works over plain HTTP on the LAN only. Sessions reset
when the container restarts (no fixed secret is packaged), and
converted files are deleted after 24 hours, so download results
promptly.

The TOS data folder holds the embedded SQLite database,
uploads and conversion results. Back the whole TOS data folder
up with the rest of the NAS data, and keep the backup private.

Only the web interface port is published (18132 → 3000).

## Package contents

The submitted package (`convertx-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide: `config.ini`, `convertx-fe2131art.lang`,
`convertx-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- ConvertX project:
  https://github.com/C4illin/ConvertX
