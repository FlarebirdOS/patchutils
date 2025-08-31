pkgname=patchutils
pkgver=0.4.3
pkgrel=1
pkgdesc="A small collection of programs that operate on patch files"
arch=('x86_64')
url="http://cyberelk.net/tim/patchutils"
license=('GPL-2.0-or-later')
depends=(
    'python'
    'pcre2'
)
makedepends=('xmlto')
source=(http://cyberelk.net/tim/data/patchutils/stable/${pkgname}-${pkgver}.tar.xz)
sha256sums=(0efc96a9565fd156fc1064fdcc54c82b6229db0d402827c4c48b02f6ef956445)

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
