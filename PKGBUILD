pkgname=libxv
pkgver=1.0.13
pkgrel=1
pkgdesc="X11 Video extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=(
    'SMLNJ'
    'HPND-sell-variant'
)
depends=(
    'glibc'
    'libx11'
    'libxext'
    'xorgproto'
)
source=(https://www.x.org/pub/individual/lib/libXv-${pkgver}.tar.xz)
sha256sums=(7d34910958e1c1f8d193d828fea1b7da192297280a35437af0692f003ba03755)

build() {
    cd libXv-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXv-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXv-${pkgver}

    make DESTDIR=${pkgdir} install
}

