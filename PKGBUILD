pkgname=libao
pkgver=1.2.2
pkgrel=7
pkgdesc="Cross-platform audio output library and plugins"
arch=('x86_64')
url="https://xiph.org/ao/"
license=('GPL-2.0-or-later')
depends=('glibc')
makedepends=(
    'alsa-lib'
    'libpulse'
)
backup=(etc/libao.conf)
source=(https://gitlab.xiph.org/xiph/libao/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz
    libao.conf
    libao-1.2.2-add-missing-time-include.patch::https://gitlab.xiph.org/xiph/libao/-/commit/1f998f5d6d77674dad01b181811638578ad68242.patch)
sha256sums=(df8a6d0e238feeccb26a783e778716fb41a801536fe7b6fce068e313c0e2bf4d
    c6cde8eaa3516ab6a2e6f154a70961b3f448f4b739491a82e0c512f2740525af
    9dbb85c0aaf0f35791e5ca8f6f0a2d8a0686baa129543ae63d956b6728393723)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/libao-1.2.2-add-missing-time-include.patch

    autoreconf -fiv
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-alsa-mmap
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    # default config
    install -vDm 644 ../$pkgname.conf -t ${pkgdir}/etc/
}
