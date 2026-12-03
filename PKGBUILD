# Maintainer: tozes
# Rendered by packaging/render.sh from the DiscoveryBob release workflow and
# published through omnim-ai/aur-discoverybob. Do not edit the AUR copy.
pkgname=discoverybob-bin
pkgver=0.1.34
pkgrel=1
pkgdesc='Live coach for customer-discovery calls: real-time transcript and the next question to ask'
arch=('x86_64' 'aarch64')
url='https://discoverybob.com/'
license=('LicenseRef-DiscoveryBob')
# fontconfig, vulkan-icd-loader and wayland are loaded with dlopen at run time,
# so namcap cannot see them in the binary's link table.
# desktop-file-utils brings the pacman hook that rebuilds the MIME cache on
# install; without the cache a clicked discoverybob:// link finds no app.
depends=('alsa-lib' 'desktop-file-utils' 'fontconfig' 'gcc-libs' 'glibc' 'hicolor-icon-theme' 'libxcb' 'libxkbcommon' 'libxkbcommon-x11' 'vulkan-icd-loader' 'wayland')
optdepends=('pipewire-pulse: capture the other side of the call (PulseAudio also works)'
            'artifactbridge-bin: load interview scripts and save transcripts to ArtifactBridge')
provides=('discoverybob')
conflicts=('discoverybob')
options=('!strip' '!debug')
source_x86_64=("discoverybob-linux-x86_64-${pkgver}.tar.gz::https://discoverybob.com/download/v${pkgver}/discoverybob-linux-x86_64.tar.gz")
source_aarch64=("discoverybob-linux-aarch64-${pkgver}.tar.gz::https://discoverybob.com/download/v${pkgver}/discoverybob-linux-aarch64.tar.gz")
sha256sums_x86_64=('081c979edac280c298008d830e98789e1455476fd0099568de27c85aad6331d3')
sha256sums_aarch64=('5a0c42103df4fe80d2f5c09e23ffa2b9edc750c41d14416d668bdbac93181965')

package() {
  cp -a "${srcdir}/usr" "${pkgdir}/"
  install -Dm644 "${srcdir}/usr/share/doc/discoverybob/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
