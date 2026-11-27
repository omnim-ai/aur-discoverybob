# aur-discoverybob

The recipe for [`discoverybob-bin`](https://aur.archlinux.org/packages/discoverybob-bin),
DiscoveryBob's desktop app, on the Arch User Repository (AUR).

This repository is automated. Each DiscoveryBob release (`v*` tag in the
private application repository) renders `PKGBUILD` for the new version and
pushes it here with `LICENSE`. `publish-aur.yml` then builds and installs the
package in an Arch container, generates `.SRCINFO` and pushes the recipe to
the AUR. Do not edit the recipe by hand.

## Install

```sh
yay -S discoverybob-bin
```

Arch Linux support is best effort. The maintainer is tozes.
