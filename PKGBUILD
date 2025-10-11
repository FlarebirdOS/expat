pkgname=expat
pkgver=2.7.3
pkgrel=2
pkgdesc="An XML parser library"
arch=('x86_64')
url="https://libexpat.github.io/"
license=('MIT')
depends=('glibc')
source=(https://github.com/libexpat/libexpat/releases/download/R_${pkgver//./_}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(71df8f40706a7bb0a80a5367079ea75d91da4f8c65c58ec59bcdfbf7decdab9f)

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
