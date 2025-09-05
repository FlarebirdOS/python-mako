pkgname=python-mako
pkgver=1.3.10
pkgrel=1
pkgdesc="A super-fast templating language that borrows the best ideas from the existing templating languages"
arch=('x86_64')
url="https://www.makotemplates.org/"
license=('MIT')
depends=(
    'python'
    'python-markupsafe'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/sqlalchemy/mako/archive/rel_${pkgver//./_}/${pkgname#*-}-rel_${pkgver//./_}.tar.gz)
sha256sums=(e8f1334904611d5cb357b6396790fd4375ac21ad901f4314d222d5d5758979b9)

build() {
    cd ${pkgname#*-}-rel_${pkgver//./_}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-rel_${pkgver//./_}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
