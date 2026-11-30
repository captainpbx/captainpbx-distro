# CaptainPBX module channel

Official signed packages for **Captain Update Center** live in this repository, next to the product guides.

CaptainPBX appliances use this repository as the public update channel. A platform administrator checks for updates in the product UI, reads the changelog, downloads a package, and applies it only after confirmation.

You do not need to clone this repository to update an appliance.

## What this repository contains

| Path | Purpose |
| --- | --- |
| [`channel/v1/index.json`](channel/v1/index.json) | Channel catalog: the **current** and **previous** version of each module |
| [`out/`](out/) | Installable package for each version, plus checksum, signature, and changelog |
| [`keys/channel-v1.pub`](keys/channel-v1.pub) | Public key used to verify package signatures |
| Guides and architecture | Introduction, [RELEASES.md](RELEASES.md), and [`guides/`](guides/) |

Each published version includes:

- a module package (`.tar.gz`)
- a SHA-256 checksum
- an Ed25519 signature
- a short changelog

The catalog keeps two versions per module: the one you can install now, and the one you can roll back to.

## Integrity

Packages on this channel are **signed**. A CaptainPBX appliance:

1. Reads the catalog
2. Downloads the package to local staging storage
3. Verifies the checksum and signature **before** any live files change
4. Applies the update only when an administrator confirms

Do not install a package from any other location unless you trust the publisher and can verify the signature against the public key in this repository.

Private signing keys are not stored here.

## Publishing packages

From a development host with the signing key at `keys/channel-v1.secret`:

```bash
sudo -u captain /usr/src/captaincore/bin/captain modules:release audit --bump
sudo -u captain /usr/src/captaincore/bin/captain modules:release --all --bump
sudo -u captain /usr/src/captaincore/bin/captain modules:release audit --bump=minor --push
```

`--bump` (patch by default) raises the version above the catalog **current**, writes that version into the module's `module.json`, and packs a new tarball so Captain Update Center can offer an upgrade. Omit `--bump` when `module.json` is already newer than the catalog. With `--all`, `--bump` raises every implemented module, including ones that did not change, so prefer bumping the modules you changed. `--push` commits `out/` and `channel/v1/index.json` on this repository.

## Using updates

On a CaptainPBX appliance, open **Captain Update Center** (System). From there you can:

- check the channel
- review what is new
- download and verify a package
- apply the update
- roll back to the previous package if needed

Auto-rollback on failure is available in the same screen.

## License

The packages here are built from the module sources in [captainpbx-modules](https://github.com/captainpbx/captainpbx-modules) and are covered by the same license as this repository: the GNU Affero General Public License v3.0 or later, with additional terms under section 7.

Packages are provided as is, without warranty. If you mirror or republish them, keep `LICENSE`, `NOTICE`, `TRADEMARKS.md`, and `DISCLAIMER.md` with them and do not present a modified package as an official CaptainPBX release.

## Support

Questions about a release belong with the changelog for that version, or [crew@captainpbx.com](mailto:crew@captainpbx.com). Bugs and feature requests go to [captainpbx-issues](https://github.com/captainpbx/captainpbx-issues).
