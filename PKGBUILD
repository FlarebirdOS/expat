pkgname=expat
pkgver=2.7.1
pkgrel=1
pkgdesc="An XML parser library"
arch=('x86_64')
url="https://libexpat.github.io/"
license=('MIT')
depends=('glibc')
source=(https://github.com/libexpat/libexpat/releases/download/R_${pkgver//./_}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(354552544b8f99012e5062f7d570ec77f14b412a3ff5c7d8d0dae62c0d217c30)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -v -m644 doc/*.{html,css} ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
