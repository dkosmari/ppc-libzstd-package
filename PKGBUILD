_pkgname=zstd
pkgname=ppc-libzstd
pkgver=1.5.7
pkgrel=1
pkgdesc='The Zstandard (zstd) compression library.'
arch=('any')
url='https://facebook.github.io/zstd/'
license=('BSD' 'GPLv2')
options=(!buildflags !strip staticlibs)
makedepends=('dkp-toolchain-vars')
groups=('ppc-portlibs')
source=("https://github.com/facebook/zstd/releases/download/v${pkgver}/${_pkgname}-${pkgver}.tar.gz")

build() {
  cd ${srcdir}/${_pkgname}-$pkgver

  source "${DEVKITPRO}/ppcvars.sh"

  CMAKE_C_COMPILER_LAUNCHER=ccache \
  CMAKE_CXX_COMPILER_LAUNCHER=ccache \
  ${DEVKITPRO}/devkitPPC/bin/powerpc-eabi-cmake \
    -DCMAKE_INSTALL_PREFIX="${PORTLIBS_PREFIX}" \
    -DCMAKE_BUILD_TYPE=Release \
    -DZSTD_BUILD_PROGRAMS=Off \
    -DZSTD_BUILD_SHARED=Off \
    -DZSTD_BUILD_STATIC=On \
    -DZSTD_MULTITHREAD_SUPPORT=Off \
    build/cmake \
    -B build-cmake

    make -C build-cmake VERBOSE=1
}

package() {
  cd ${_pkgname}-$pkgver

  source "${DEVKITPRO}/ppcvars.sh"

  make -C build-cmake install DESTDIR="${pkgdir}"

  install -Dm 644 COPYING -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
  install -Dm 644 LICENSE -t "${pkgdir}${PORTLIBS_PREFIX}/licenses/${pkgname}"
}

sha256sums=('eb33e51f49a15e023950cd7825ca74a4a2b43db8354825ac24fc1b7ee09e6fa3')
