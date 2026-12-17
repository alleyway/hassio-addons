<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->

## 0.2.0

- Update Vere runtime to `v5.0-cba2573` (current `edge` as of 2026-12-17). This includes fixes that improve compatibility of `/bin/get_urbit_code` used for the Landscape login code.
- Bump minimum Home Assistant version to 2026.6 (still compatible with your 2026.12.2).

## 0.1.0

- initial release
- runs the official `tloncorp/vere` image, pinned to `v5.0-697fc95` (the `edge` tag as of 2026-11-18)
- amd64 only; that image is not published for aarch64
- boots from a keyfile, an imported pier, or a comet
- Landscape on container port 80 (host 8080 by default) and Ames on UDP 34343
