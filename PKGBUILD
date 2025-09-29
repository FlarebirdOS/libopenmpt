pkgname=libopenmpt
pkgver=0.8.3
pkgrel=1
pkgdesc="A library to render tracker music to a PCM audio stream"
arch=('x86_64')
url="https://lib.openmpt.org/libopenmpt/"
license=('BSD-3-Clause')
depends=(
    'flac'
    'gcc-libs'
    'glibc'
    'libogg'
    'libpulse'
    'libsndfile'
    'libvorbis'
    'mpg123'
    'portaudio'
    'zlib'
)
makedepends=(
    'autoconf-archive'
    'doxygen'
    'help2man'
)
source=(https://lib.openmpt.org/files/libopenmpt/src/${pkgname}-${pkgver}+release.autotools.tar.gz)
sha256sums=(25d486a4da9728819274ed0959fd79a1c6358954710d54c14047c6457c8ca8ac)

prepare() {
    cd ${pkgname}-${pkgver}+release.autotools

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}+release.autotools

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}+release.autotools

    make DESTDIR=${pkgdir} install
}
