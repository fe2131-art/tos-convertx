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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-convertx#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
