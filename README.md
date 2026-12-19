# sharkord for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for sharkord 0.0.34,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Sharkord/sharkord
Help / documentation: https://github.com/Sharkord/sharkord
Source repository: https://github.com/fe2131-art/tos-sharkord
Publisher: fe2131-art

## Package contents

The submitted package (`sharkord-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `sharkord-fe2131art.lang`, `sharkord-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-sharkord#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT License licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-sharkord (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no analytics. At startup the server tries to learn its public IP for voice (WebRTC announced address) by querying https://ipv4.icanhazip.com, then https://api.ipify.org, then https://ifconfig.me/ip (3-second timeout each); if all fail it logs a warning and starts anyway, and voice on the LAN still works. Every time a user joins, the server sends that user's IP address to https://ipinfo.io to resolve the session location (city, region, country, organisation, timezone), cached per IP. The update check is disabled inside Docker and otherwise runs only when an admin with the manage-updates permission opens the update screen (a GET to api.github.com/repos/Sharkord/sharkord/releases). The server fetches URLs you post only to build link previews, and fetches remote media only for the media proxy (both on by default; the admin can turn them off in Settings). Optional OIDC login and plugins are off by default and contact only the provider or marketplace the admin configures (the plugin marketplace list is fetched from raw.githubusercontent.com). This package is not affiliated with or endorsed by the Sharkord project.

## Licence

Upstream licence: MIT License
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no analytics. At startup the server tries to learn its public IP for voice (WebRTC announced address) by querying https://ipv4.icanhazip.com, then https://api.ipify.org, then https://ifconfig.me/ip (3-second timeout each); if all fail it logs a warning and starts anyway, and voice on the LAN still works. Every time a user joins, the server sends that user's IP address to https://ipinfo.io to resolve the session location (city, region, country, organisation, timezone), cached per IP. The update check is disabled inside Docker and otherwise runs only when an admin with the manage-updates permission opens the update screen (a GET to api.github.com/repos/Sharkord/sharkord/releases). The server fetches URLs you post only to build link previews, and fetches remote media only for the media proxy (both on by default; the admin can turn them off in Settings). Optional OIDC login and plugins are off by default and contact only the provider or marketplace the admin configures (the plugin marketplace list is fetched from raw.githubusercontent.com). This package is not affiliated with or endorsed by the Sharkord project.
