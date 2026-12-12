# bindery for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bindery 4.3.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/jarynclouatre/bindery
Help / documentation: https://github.com/jarynclouatre/bindery
Source repository: https://github.com/fe2131-art/tos-bindery
Publisher: fe2131-art

## Package contents

The submitted package (`bindery-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bindery-fe2131art.lang`, `bindery-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-bindery#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-bindery (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: there is no telemetry and no version check, and the Apprise notification URLs are empty by default, so nothing is sent anywhere outside your NAS unless you enter notification URLs yourself in the WebUI. If you do, conversion success and failure notices containing the file name (and the error text on failure) are sent to exactly the services you configure, such as ntfy, Discord, Slack, Telegram, Pushover or email. Those URLs are stored in config/settings.json in the app data folder and are shown in the unauthenticated WebUI, so prefer notification targets that need no secret token. Your books, comics, settings, job history and statistics stay in the app data folder only. Root-start exemption: the upstream entrypoint must start as root to create the abc user matching PUID/PGID 1000 and chown the six app data folders, then it drops privileges with gosu to uid/gid 1000 and the server itself runs unprivileged

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: there is no telemetry and no version check, and the Apprise notification URLs are empty by default, so nothing is sent anywhere outside your NAS unless you enter notification URLs yourself in the WebUI. If you do, conversion success and failure notices containing the file name (and the error text on failure) are sent to exactly the services you configure, such as ntfy, Discord, Slack, Telegram, Pushover or email. Those URLs are stored in config/settings.json in the app data folder and are shown in the unauthenticated WebUI, so prefer notification targets that need no secret token. Your books, comics, settings, job history and statistics stay in the app data folder only.
