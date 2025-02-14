# Maintainer: John Sanpe <sanpeqf@gmail.com>
# Maintainer: BigfootACA <bigfoot@classfun.cn>

pkgname=bfenv-devel-git
_gitname=bfenv
pkgver=r22.ec6eb82
pkgrel=2
pkgdesc="An open source development library"
arch=(x86_64 i686 pentium4 arm armv6h armv7h aarch64)
url="https://github.com/openbfdev/bfenv.git"
_branch="devel"
license=('GPL-3.0-or-later' 'LGPL-3.0-or-later')
depends=('bfdev-devel')
makedepends=('git' 'cmake' 'gcc' 'fakeroot')
source=("${_gitname}::git+https://gitea.classfun.cn:4443/mirrors/bfenv.git#branch=${_branch}")
md5sums=('SKIP')
provides=(bfenv-devel bfenv)
conflicts=(bfenv-devel bfenv)
replaces=(bfenv-devel bfenv)
options=(staticlibs)

pkgver() {
	cd "${srcdir}/${_gitname}"
	(
		set -o pipefail
		git describe --long 2>/dev/null | sed 's/\([^-]*-g\)/r\1/;s/-/./g' ||
		printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
	)
}

build() {
	cmake -B build -S ${_gitname%-git} \
		-D CMAKE_INSTALL_PREFIX=/usr \
		-D CMAKE_BUILD_TYPE=Release
	cmake --build build -j$(nproc)
}

package() {
	DESTDIR="$pkgdir" cmake --install build
}
