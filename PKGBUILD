# Maintainer: tozes
# Rendered by packaging/render.sh from the DiscoveryBob release workflow and
# published through omnim-ai/aur-discoverybob. Do not edit the AUR copy.
pkgname=discoverybob-bin
pkgver=0.1.20
pkgrel=1
pkgdesc='Live coach for customer-discovery calls: real-time transcript and the next question to ask'
arch=('x86_64' 'aarch64')
url='https://discoverybob.com/'
license=('LicenseRef-DiscoveryBob')
# fontconfig, vulkan-icd-loader and wayland are loaded with dlopen at run time,
# so namcap cannot see them in the binary's link table.
depends=('alsa-lib' 'fontconfig' 'gcc-libs' 'glibc' 'hicolor-icon-theme' 'libxcb' 'libxkbcommon' 'libxkbcommon-x11' 'vulkan-icd-loader' 'wayland')
optdepends=('pipewire-pulse: capture the other side of the call (PulseAudio also works)'
            'artifactbridge-bin: load interview scripts and save transcripts to ArtifactBridge')
provides=('discoverybob')
conflicts=('discoverybob')
options=('!strip' '!debug')
source_x86_64=("discoverybob-linux-x86_64-${pkgver}.tar.gz::https://discoverybob.com/download/v${pkgver}/discoverybob-linux-x86_64.tar.gz")
source_aarch64=("discoverybob-linux-aarch64-${pkgver}.tar.gz::https://discoverybob.com/download/v${pkgver}/discoverybob-linux-aarch64.tar.gz")
sha256sums_x86_64=('cb319ef09414b926163593495777bd6fa91a5b33be83c449eafb620591b7ebe5')
sha256sums_aarch64=('c755ffc48b7ca98a4bcf75c6d435aa15c3a08e165b85a8d7861e7e58ec9ff7bd')

package() {
  cp -a "${srcdir}/usr" "${pkgdir}/"
  install -Dm644 "${srcdir}/usr/share/doc/discoverybob/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
