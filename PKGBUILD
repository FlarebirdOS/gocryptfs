pkgname=gocryptfs
pkgver=2.6.1
pkgrel=1
pkgdesc="Encrypted overlay filesystem written in Go."
arch=('x86_64')
url="https://github.com/rfjakob/gocryptfs"
license=('MIT')
depends=(
    'fuse'
    'glibc'
    'openssl'
)
makedepends=(
    'go'
    'man-db'
)
source=(https://github.com/rfjakob/gocryptfs/releases/download/v${pkgver}/${pkgname}_v${pkgver}_src-deps.tar.gz)
sha256sums=(9a966c1340a1a1d92073091643687b1205c46b57017c5da2bf7e97e3f5729a5a)

build() {
    cd ${pkgname}_v${pkgver}_src-deps

    export CGO_LDFLAGS="${LDFLAGS}"

    export GOFLAGS="-buildmode=pie -trimpath -mod=vendor"

    ./build.bash
}

package() {
    cd ${pkgname}_v${pkgver}_src-deps

    make DESTDIR=${pkgdir} install
}
