_pkgname=zstd
pkgname=ppc-libzstd
pkgver=1.5.7
pkgrel=1
pkgdesc='The Zstandard (zstd) compression library.'
arch=('any')
url='https://facebook.github.io/zstd/'
license=('BSD' 'GPLv2')
options=(!buildflags !strip libtool staticlibs)
makedepends=('dkp-toolchain-vars')
groups=('ppc-portlibs')
source=("https://github.com/facebook/zstd/releases/download/v${pkgver}/${_pkgname}-${pkgver}.tar.gz")

build() {
  cd ${srcdir}/${_pkgname}-$pkgver

  source "${DEVKITPRO}/ppcvars.sh"

  make -C lib \
       libzstd.a-nomt \
       libzstd.pc-nomt \
       CC=${TOOL_PREFIX}gcc \
       CXX=${TOOL_PREFIX}g++ \
       PREFIX=${PORTLIBS_PREFIX} \
       V=1 
}

package() {
  cd ${_pkgname}-$pkgver

  source "${DEVKITPRO}/ppcvars.sh"

  make -C lib \
       DESTDIR="${pkgdir}" \
       PREFIX=${PORTLIBS_PREFIX} \
       install-static-nomt \
       install-pc-nomt \
       install-includes

  install -Dm 644 COPYING -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
  install -Dm 644 LICENSE -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
}

sha256sums=('eb33e51f49a15e023950cd7825ca74a4a2b43db8354825ac24fc1b7ee09e6fa3')
