pkgname=ckbcomp
pkgver=1.244
pkgrel=1
pkgdesc="Compile a XKB keyboard description to a keymap suitable for loadkeys or kbdcontrol"
url="https://salsa.debian.org/installer-team/console-setup"
license=('GPL-2.0-or-later')
arch=('x86_64')
depends=('perl')
makedepends=('git')
source=(git+https://salsa.debian.org/installer-team/console-setup.git#tag=${pkgver})
sha256sums=(56e5b5122ed8f9566ac51cee8bccb2588054a2a89219f3a0e0bf8eca57a0e3c4)

package() {
    cd console-setup

    install -Dm755 Keyboard/ckbcomp -t ${pkgdir}/usr/bin/
}
