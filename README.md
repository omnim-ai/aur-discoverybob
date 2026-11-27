# aur-discoverybob

The recipe for [`discoverybob-bin`](https://aur.archlinux.org/packages/discoverybob-bin),
DiscoveryBob's desktop app, on the Arch User Repository (AUR).

This repository is automated. Each DiscoveryBob release (`v*` tag in the
private application repository) renders `PKGBUILD` for the new version and
pushes it here with `LICENSE`. `publish-aur.yml` then builds and installs the
package in an Arch container, generates `.SRCINFO` and pushes the recipe to
the AUR. Do not edit the recipe by hand.

## Install

Until the package is on the AUR, build it from this repository:

```sh
git clone https://github.com/omnim-ai/aur-discoverybob.git
cd aur-discoverybob && makepkg -si
```

`makepkg` downloads the release from discoverybob.com, checks its SHA-256 and
installs it through pacman. Update with `git pull && makepkg -si`.

Once it is published: `yay -S discoverybob-bin`.

## AUR publishing

`publish-aur.yml` pushes with `AUR_SSH_PRIVATE_KEY`. Its public half must be
registered on the AUR maintainer account (My Account → SSH Public Key):

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINRDsoVdiRiJxNhonbKU6z5YPIO5xmJ3YdtvXgWgPw4Q discoverybob-bin AUR publishing (omnim-ai/aur-discoverybob)
```

Then re-run the workflow (`gh workflow run publish-aur.yml -R omnim-ai/aur-discoverybob`).

Arch Linux support is best effort. The maintainer is tozes.
