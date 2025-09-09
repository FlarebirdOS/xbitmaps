pkgname=xbitmaps
pkgver=1.1.3
pkgrel=1
pkgdesc="X.org Bitmap files"
arch=('x86_64')
url="https://xorg.freedesktop.org"
license=(
    'HPND'
    'ICU'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/data/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ad6cad54887832a17d86c2ccfc5e52a1dfab090f8307b152c78b0e1529cd0f7a)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
