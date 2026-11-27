# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=cros-minijail
pkgver=18
pkgrel=1
pkgdesc='ChromiumOS helper binary and library for sandboxing and restricting privileges of services'
arch=('x86_64')
url='https://google.github.io/minijail/'
license=('BSD-3-Clause')
depends=('glibc' 'libcap' 'python')
makedepends=(
  'git'
  'python-build'
  'python-installer'
  'python-setuptools'
  'python-wheel'
)
checkdepends=('gtest')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/tree/src/platform/minijail" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/tree/src/platform/minijail"
    elif [[ -d "${CROS_LOCAL_SRC}/platform/minijail" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/platform/minijail"
    elif [[ -d "${CROS_LOCAL_SRC}/src/platform/minijail" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src/platform/minijail"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=('0001-util-unittest-include-limits.patch')
  sha256sums=('068cfc426c9e4f561e432424232ee7c97a425d0e16085bd44ff2c59395d66053')
else
  source=(
    'minijail::git+https://chromium.googlesource.com/chromiumos/platform/minijail#branch=main'
    '0001-util-unittest-include-limits.patch'
  )
  sha256sums=(
    'SKIP'
    '068cfc426c9e4f561e432424232ee7c97a425d0e16085bd44ff2c59395d66053'
  )
fi

prepare() {
  local src_dir="${srcdir}/minijail"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work" "${srcdir}/out"
  mkdir -p "${srcdir}/work" "${srcdir}/out"

  tar -C "${src_dir}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-util-unittest-include-limits.patch"
}

build() {
  cd "${srcdir}/work"

  local _make_args=(
    -r
    -j"$(nproc)"
    OUT="${srcdir}/out"
    LIBDIR=/usr/lib
    USE_seccomp=yes
    ALLOW_DEBUG_LOGGING=yes
    USE_SYSTEM_GTEST=yes
    DEFAULT_PIVOT_ROOT=/var/empty
    USE_LIBC_COMPATIBILITY_ALLOWLIST=yes
  )

  make "${_make_args[@]}" all dump_constants

  "${srcdir}/out/dump_constants" > "${srcdir}/out/constants.json"

  PYTHONDONTWRITEBYTECODE=1 python3 tools/compile_seccomp_policy.py \
    --arch-json "${srcdir}/out/constants.json" \
    policies/cros_default_v0.policy \
    "${srcdir}/out/v0.bin" \
    --denylist

  ./platform2_preinstall.sh "${pkgver}" "/usr/include/chromeos"

  python3 -m build --wheel --no-isolation
}

check() {
  cd "${srcdir}/work"

  PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tools -p '*_unittest.py'

  local _test_targets=(
    'CXX_BINARY(config_parser_unittest)'
    'CXX_BINARY(system_unittest)'
    'CXX_BINARY(syscall_filter_unittest)'
    'CXX_BINARY(minijail0_cli_unittest)'
    'CXX_BINARY(util_unittest)'
  )

  make -r -j"$(nproc)" \
    OUT="${srcdir}/out" \
    LIBDIR=/usr/lib \
    USE_seccomp=yes \
    ALLOW_DEBUG_LOGGING=yes \
    USE_SYSTEM_GTEST=yes \
    DEFAULT_PIVOT_ROOT=/var/empty \
    USE_LIBC_COMPATIBILITY_ALLOWLIST=yes \
    "${_test_targets[@]}"

  SRC="${srcdir}/work" "${srcdir}/out/config_parser_unittest"
  SRC="${srcdir}/work" "${srcdir}/out/system_unittest"
  SRC="${srcdir}/work" "${srcdir}/out/syscall_filter_unittest"
  SRC="${srcdir}/work" "${srcdir}/out/minijail0_cli_unittest"
  SRC="${srcdir}/work" "${srcdir}/out/util_unittest"

  LD_LIBRARY_PATH="${srcdir}/out" "${srcdir}/out/minijail0" \
    --preload-library="${srcdir}/out/libminijailpreload.so" \
    -- /bin/true
  LD_LIBRARY_PATH="${srcdir}/out" "${srcdir}/out/minijail0" \
    -n \
    --seccomp-bpf-binary "${srcdir}/out/v0.bin" \
    --preload-library="${srcdir}/out/libminijailpreload.so" \
    -- /bin/true
  PKG_CONFIG_PATH="${srcdir}/work" pkg-config --cflags --libs libminijail >/dev/null
}

package() {
  install -Dm755 "${srcdir}/out/minijail0" "${pkgdir}/usr/bin/minijail0"
  install -Dm755 "${srcdir}/out/libminijail.so" "${pkgdir}/usr/lib/libminijail.so"
  install -Dm755 "${srcdir}/out/libminijailpreload.so" "${pkgdir}/usr/lib/libminijailpreload.so"

  install -Dm644 "${srcdir}/work/libminijail.pc" "${pkgdir}/usr/lib/pkgconfig/libminijail.pc"
  install -Dm644 "${srcdir}/work/libminijail.h" "${pkgdir}/usr/include/chromeos/libminijail.h"
  install -Dm644 "${srcdir}/work/scoped_minijail.h" "${pkgdir}/usr/include/chromeos/scoped_minijail.h"

  install -Dm644 "${srcdir}/work/minijail0.1" "${pkgdir}/usr/share/man/man1/minijail0.1"
  install -Dm644 "${srcdir}/work/minijail0.5" "${pkgdir}/usr/share/man/man5/minijail0.5"

  install -Dm644 "${srcdir}/out/constants.json" "${pkgdir}/usr/share/minijail/constants.json"
  install -Dm644 "${srcdir}/out/v0.bin" "${pkgdir}/etc/security/minijail/v0.bin"

  python3 -m installer --destdir="${pkgdir}" \
    "${srcdir}/work/dist/minijail-${pkgver}-py3-none-any.whl"

  install -Dm644 "${srcdir}/work/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/work/NOTICE" "${pkgdir}/usr/share/licenses/${pkgname}/NOTICE"
}
