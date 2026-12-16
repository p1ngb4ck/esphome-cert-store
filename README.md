# esphome-cert-store

## Purpose
`cert_store`: TLS certificates for every TLS client of a device from one place. A client names its CA, client
certificate and key; each can be a file built into the firmware, a file on a storage (replaceable without a new
build), or a name looked up in a certificate folder, in Home Assistant (through the relay link) or on HTTP servers.
Without a CA the built-in Mozilla CA bundle is used (public CAs such as Let's Encrypt).

## How it works
A TLS client (`ftp` with `auth_tls: true`, `s3_client` with `tls: true`) asks `cert_store` for its `ca`,
`client_certificate` and `client_certificate_key` when it sets up a connection. A value with `/` at the start is read
from a storage (`storage`, esphome-storage-interface); a path with `/` or `.` is built in; a plain name is looked up
in the `directory`, then in Home Assistant (`relay`), then on the `http_sources`. A certificate (at most 10 KB) is
read into a PSRAM buffer that is freed once it is parsed. `cert_store:` also turns on ESP-IDF's certificate bundle.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3, ESP32-P4

Needs: [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform);
`relay` / `http_sources` also [esphome-relay-link](https://github.com/p1ngb4ck/esphome-relay-link)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-cert-store@main
    components: [cert_store]
  - source: github://p1ngb4ck/esphome-storage-interface@main
    components: [storage]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

storage:

cert_store:
  directory: /sdcard/certs
```

A TLS client then names `ca:` / `client_certificate:` / `client_certificate_key:`, e.g. `ftp` and `s3_client` of
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers): `ca: certs/home-ca.pem` (a file next
to the YAML, built in) or `ca: home-ca` (looked up as `/sdcard/certs/home-ca` on a mounted storage).

## Main options
| Option | What it does | Default |
|---|---|---|
| `cert_store` [`directory`][o-cs] | storage folder searched first for named certificates | - |
| `cert_store` [`relay`][o-cs] | look names up in Home Assistant (needs `relay_link`) | `false` |
| `cert_store` [`http_sources`][o-cs] | up to 4 web servers asked for names, in order (needs `relay_link`) | `[]` |
| client [`ca`][o-tls] | CA of the server's certificate; without it the CA bundle | CA bundle |
| client [`client_certificate` / `client_certificate_key`][o-tls] | certificate and key for mutual TLS | - |

[o-cs]: CONFIGURATION.md#cert_store
[o-tls]: CONFIGURATION.md#tls-options-of-a-client
[o-ex]: CONFIGURATION.md#examples

## Catalog
Components (folder on `main` - options):
- [`cert_store`](https://github.com/p1ngb4ck/esphome-cert-store/tree/main/components/cert_store) -
  [cert_store][o-cs], [TLS options of a client][o-tls], [examples][o-ex]

Branches:
- [main](https://github.com/p1ngb4ck/esphome-cert-store/tree/main) (the whole topic)
- [pr/cert-store](https://github.com/p1ngb4ck/esphome-cert-store/tree/pr/cert-store)

Needed topic repos:
- [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface): `storage` (cert_store
  includes its headers; certificate files on a storage).
- [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform): `esp32` (`LOOP_TASK_CORE` of the
  storage worker).
- For `relay` / `http_sources`: [esphome-relay-link](https://github.com/p1ngb4ck/esphome-relay-link) (`relay_link`).
- The TLS clients: [esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers) (`ftp`,
  `s3_client`).

All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

`cert_store`: TLS certificates for every TLS client of a device from one place. A client names its CA, client
certificate and key; each can be a file built into the firmware, a file on a storage (replaceable without a new
build), or a name that is looked up in a certificate folder, in Home Assistant (through the relay link) or on HTTP
servers. Without a CA the built-in Mozilla CA bundle is used, which covers public CAs such as Let's Encrypt.

Used by `ftp` (FTPS) and `s3_client` in
[esphome-storage-drivers](https://github.com/p1ngb4ck/esphome-storage-drivers).

Base: ESPHome `dev` at `994a87176f`.

## Examples

A private CA for an FTPS server, from a file next to the YAML:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-cert-store@main
    components: [cert_store]
  - source: github://p1ngb4ck/esphome-storage-interface@main
    components: [storage]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]
  - source: github://p1ngb4ck/esphome-storage-drivers@main
    components: [ftp]

storage:

cert_store:

ftp:
  clients:
    - server: nas.local
      username: !secret ftp_user
      password: !secret ftp_password
      mount_path: /ftp
      auth_tls: true
      ca: certs/home-ca.pem
```

Needs: `storage` from [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (with a
`storage:` block; cert_store includes its headers) and `esp32` from
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform).

Certificates kept on the SD card instead, looked up by name (the file `/sdcard/certs/home-ca`):

```yaml
cert_store:
  directory: /sdcard/certs

ftp:
  clients:
    - server: nas.local
      username: !secret ftp_user
      password: !secret ftp_password
      mount_path: /ftp
      auth_tls: true
      ca: home-ca
```

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option, the lookup order, mutual TLS, certificates from Home
Assistant and HTTP servers.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `994a87176f`.

- `pr/cert-store`: `cert_store`: CA, client certificate and key per TLS client - embedded, from a storage, or by name
  from a folder, Home Assistant or HTTP sources; the CA bundle as fallback; chips ESP32, ESP32-S2, ESP32-S3,
  ESP32-P4 (ESP-IDF); needs `pr/storage`
  ([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)), `pr/esp32-cert-bundle-sha512`
  ([esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)).

`relay` and `http_sources` also need `relay_link` from
[esphome-relay-link](https://github.com/p1ngb4ck/esphome-relay-link).

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).

## Thanks

Everyone this project builds on: [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

- `pr/cert-store`: `pr/esp32-cert-bundle-sha512` of p1ngb4ck/esphome-esp32-platform, `pr/storage` of
  p1ngb4ck/esphome-storage-interface
