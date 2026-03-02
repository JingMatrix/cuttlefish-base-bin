# Maintainer: JingMatrix <jingmatrix@gmail.com>
pkgname=cuttlefish-base-bin
_pkgname=cuttlefish-base
pkgver=1.44.0
pkgrel=1
pkgdesc="Cuttlefish Android Virtual Device companion package (pre-compiled binary)"
arch=('x86_64')
url="https://github.com/google/android-cuttlefish"
license=('Apache')
depends=('dnsmasq' 'python')
provides=("${_pkgname}")
conflicts=("${_pkgname}" "${_pkgname}-git")

# Disable stripping and debug package generation for pre-compiled binaries
options=('!strip' '!debug')

backup=(
  'etc/default/cuttlefish-host-resources'
  'etc/modules-load.d/cuttlefish-common.conf'
  'etc/security/limits.d/1_cuttlefish.conf'
  'etc/NetworkManager/conf.d/99-cuttlefish.conf'
)
install="${_pkgname}.install"

_repo_url="https://us-apt.pkg.dev/projects/android-cuttlefish-artifacts/pool/android-cuttlefish"

# Reference: https://us-apt.pkg.dev/projects/android-cuttlefish-artifacts/dists/android-cuttlefish/main/binary-amd64/Packages
source=(
  "${_repo_url}/${_pkgname}_${pkgver}_amd64_724d655f82d138a6285c2d276bc86f24.deb"
  "cuttlefish-host-resources.service"
)

sha256sums=(
  'a997203a84003728848678af13967629234ad9dce00e8e40f16ea0a8168094df'
  '816a26740fa85b6302b3d674a5e5be3ad2e35761bfae56fe6ddc77d15c90a1e5'
)

prepare() {
  cd "${srcdir}"

  # makepkg unpacks the .deb container into data.tar.xz (or .zst/.gz) and control.tar.*
  # We need to manually unpack the internal data tarball to access the filesystem.
  tar -xf data.tar.*

  # Fixup init.d script to work natively as a systemd script wrapper.
  # This dynamically removes the Debian-specific LSB import.
  sed -i '/^\. \/lib\/lsb\/init-functions/d' etc/init.d/cuttlefish-host-resources
}

package() {
  cd "${srcdir}"

  # 1. Install primary binaries and WebRTC assets to standard system paths
  install -d "${pkgdir}/usr/lib" "${pkgdir}/usr/bin" "${pkgdir}/usr/share"

  # Use 'cp -a' to perfectly preserve all relative internal symlinks
  cp -a usr/lib/cuttlefish-common "${pkgdir}/usr/lib/"

  # Copy the top-level cvd binary
  cp -a usr/bin/cvd "${pkgdir}/usr/bin/"

  # 2. Install Configuration Files
  install -Dm644 etc/default/cuttlefish-host-resources "${pkgdir}/etc/default/cuttlefish-host-resources"
  install -Dm644 etc/modules-load.d/cuttlefish-common.conf "${pkgdir}/etc/modules-load.d/cuttlefish-common.conf"
  install -Dm644 etc/security/limits.d/1_cuttlefish.conf "${pkgdir}/etc/security/limits.d/1_cuttlefish.conf"

  if [ -f "etc/NetworkManager/conf.d/99-cuttlefish.conf" ]; then
    install -Dm644 etc/NetworkManager/conf.d/99-cuttlefish.conf "${pkgdir}/etc/NetworkManager/conf.d/99-cuttlefish.conf"
  fi

  install -Dm644 lib/udev/rules.d/60-cuttlefish-base.rules "${pkgdir}/usr/lib/udev/rules.d/60-cuttlefish-base.rules"

  # 3. Systemd Service & Init script wrapper
  install -Dm755 etc/init.d/cuttlefish-host-resources "${pkgdir}/usr/bin/cuttlefish-host-resources"
  install -Dm644 "${srcdir}/cuttlefish-host-resources.service" "${pkgdir}/usr/lib/systemd/system/cuttlefish-host-resources.service"

  # 4. Documentation & License
  install -Dm644 usr/share/doc/cuttlefish-base/copyright "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 usr/share/doc/cuttlefish-base/changelog.gz "${pkgdir}/usr/share/doc/${pkgname}/changelog.gz"
}
