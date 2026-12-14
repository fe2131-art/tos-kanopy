# kanopy for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for kanopy 1.9.12,
packaged unmodified from the official upstream Docker image.
Official site: https://acidvegas.github.io/kanopy/
Help / documentation: https://github.com/acidvegas/kanopy
Source repository: https://github.com/fe2131-art/tos-kanopy
Publisher: fe2131-art

## Package contents

The submitted package (`kanopy-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `kanopy-fe2131art.lang`, `kanopy-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-kanopy#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the ISC licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-kanopy (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the update check is disabled in this package (KANOPY_UPDATE_CHECK=0), so the server makes no automatic outbound calls and sends no telemetry. The built-in MCP server at /mcp answers only on this LAN port and every tool call needs a personal API token; without a token only the handshake and the tool list answer. Optional GitHub, Google or OpenID sign-in, ntfy push notifications and team webhooks are not configured, so nothing is sent to those services. The web app is served by the container itself with no CDN. Accounts and tasks stay on this NAS in the SQLite database. This package is not affiliated with or endorsed by the kanopy project.

## Licence

Upstream licence: ISC
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the update check is disabled in this package (KANOPY_UPDATE_CHECK=0), so the server makes no automatic outbound calls and sends no telemetry. The built-in MCP server at /mcp answers only on this LAN port and every tool call needs a personal API token; without a token only the handshake and the tool list answer. Optional GitHub, Google or OpenID sign-in, ntfy push notifications and team webhooks are not configured, so nothing is sent to those services. The web app is served by the container itself with no CDN. Accounts and tasks stay on this NAS in the SQLite database. This package is not affiliated with or endorsed by the kanopy project.
