pkgname=rubberband
pkgver=4.0.0
pkgrel=1
pkgdesc="Time-stretching and pitch-shifting audio library and utility"
arch=('x86_64')
url="https://www.breakfastquay.com/rubberband/"
license=('GPL-2.0-or-later')
depends=(
    'fftw'
    'gcc-libs'
    'glibc'
    'libsamplerate'
    'libsndfile'
)
makedepends=('meson')
source=(https://github.com/breakfastquay/rubberband/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(24300f48a8014b7c863b573a9647e61b1b19b37875e2cdd92005e64c6424d266)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D fft=fftw
        -D resampler=libsamplerate
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    # rubberband is unstripped: https://github.com/breakfastquay/rubberband/issues/72
    strip ${pkgdir}/usr/bin/${pkgname}
}
