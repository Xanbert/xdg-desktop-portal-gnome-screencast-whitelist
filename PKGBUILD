# Maintainer: Your Name <you@example.com>

pkgname=xdg-desktop-portal-gnome-rustdesk-whitelist
_pkgname=xdg-desktop-portal-gnome
pkgver=50.0
pkgrel=1
pkgdesc="GNOME xdg-desktop-portal backend patched with ScreenCast auto-approve whitelist"
url="https://gitlab.gnome.org/GNOME/xdg-desktop-portal-gnome"
arch=(x86_64 aarch64)
license=(LGPL-2.1-or-later)
depends=(
  cairo
  dconf
  fontconfig
  gcc-libs
  gdk-pixbuf2
  glib2
  glibc
  gnome-desktop-4
  graphene
  gtk4
  libadwaita
  libx11
  nautilus
  wayland
  xdg-desktop-portal
  'xdg-desktop-portal-gtk>=1.10.0-2'
)
makedepends=(
  git
  glib2-devel
  meson
)
optdepends=('evince: print previews')
provides=(xdg-desktop-portal-gnome xdg-desktop-portal-impl)
conflicts=(xdg-desktop-portal-gnome 'xdg-desktop-portal-gtk<1.10.0-2')
replaces=('xdg-desktop-portal-gtk<1.10.0-2')
backup=('etc/xdg/xdg-desktop-portal-gnome/screencast.conf')
source=(
  "git+https://gitlab.gnome.org/GNOME/${_pkgname}.git?signed#tag=${pkgver/[a-z]/.&}"
  "git+https://gitlab.gnome.org/GNOME/libgxdp.git#commit=e68375c7aced97705953b8e3b30af9f17991153b"
  'rustdesk-screencast-whitelist.patch'
  'screencast.conf.example'
)
sha256sums=(
  'SKIP'
  'SKIP'
  '9a68e9968422135dae885a0797f1fdcb29db14d620f95bfb429fb7288a31ad0c'
  'af8aa7443a9017fd500575c1f9ea75edc2c203a09e14aedc72315eb63548a2d0'
)
validpgpkeys=(
  8307C0A224BABDA1BABD0EB9A6EEEC9E0136164A # Jonas Ådahl <jadahl@gmail.com>
  9038F70CA72FAC9D10C6327B89AFE307C861D158 # Georges Basile Stavracas Neto
)

prepare() {
  cd "${_pkgname}"
  patch -Np1 -i "${srcdir}/rustdesk-screencast-whitelist.patch"
}

build() {
  # Inject libgxdp subproject from source array
  export MESON_PACKAGE_CACHE_DIR="${srcdir}"

  arch-meson "${_pkgname}" build
  meson compile -C build
}

package() {
  meson install -C build --destdir "${pkgdir}"

  # Install active config with pacman backup handling.
  install -Dm644 "${srcdir}/screencast.conf.example" \
    "${pkgdir}/etc/xdg/xdg-desktop-portal-gnome/screencast.conf"

  # Keep an explicit example copy under documentation.
  install -Dm644 "${srcdir}/screencast.conf.example" \
    "${pkgdir}/usr/share/doc/${pkgname}/screencast.conf.example"
}
