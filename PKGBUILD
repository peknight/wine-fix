# Maintainer: Peknight <JKpeknight@gmail.com>

pkgname=wine-fix
pkgver=11.23
pkgrel=2
pkgdesc='按进程挂载的 wine 补丁：输入法候选框跟随光标、Electron 不重复画组字串、托盘右键菜单可用、企业微信会议不再卡电流声、wineserver 不再崩溃、@ 候选框白边不再残留 | per-process wine patches for IME, tray behaviour, WeCom meetings, wineserver crashes and popup shadow cleanup'
arch=('x86_64')
url='https://github.com/peknight/wine-fix'
license=('LGPL-2.1-or-later')
options=(!strip !debug)

depends=(
    'wine>=11.23'
    'bubblewrap'   # 单点挂载补丁库，见 README
)

source=(
    'wine-fix-run'
    'wine-fix-status'
    'wine-fix-common.sh'
    'winex11-xim-spot.so'
    'imm32-no-ime-ui-window.dll'
    'explorer-systray-foreground.exe'
    'kernelbase-wecom-meet-sandbox.dll'
    'wineserver-terminate-process-null'
    'wine-xim-spot-callbacks.patch'
    'wine-xim-query-caret.patch'
    'wine-xim-point-line-bottom.patch'
    'wine-imm32-no-ime-ui-window.patch'
    'explorer-systray-foreground.patch'
    'wine-kernelbase-wecom-meet-sandbox.patch'
    'wine-wineserver-terminate-process-null.patch'
    'wine-wineserver-destroy-owned-windows.patch'
    'build.sh'
    'PATCHES.md'
    'LICENSE'
)
sha256sums=(
    'ae85784b4ab4d181c32323bf94751cd0db8193c749da4e1adc13c8883909e15e'
    'e9006dba683e2ba84b64d145609b2e0bc402018dcbfb99be2b02e00e0c2ca3b4'
    'a1616216d0418484666d0e8178146d2e270f8bdc42444e441a5aa4ab2e28436c'
    'e82fdea9b6a95ca8c3f1c9a9c577a18e39d4a8eca2226f98a7df1f11eefefee8'
    '90b217634f9f47978ca2b458e426cc135b74e719c7fe075cc32cf1eb7ac4815a'
    '827980e21b779bd350b8ed771ceec0e0182536f45f09e1aa5b48872204347510'
    'eaaa2f4d6f97bef24c043dd0296a591707c611aad031e267ce497aec63749482'
    '326af4f817af25c241382111a73a7f7508df4261a4b383057119341d0971287e'
    '1b25cd613ec4eceeb1063fc354203014c9692d17407022904e4f79b0e94281fa'
    '05cf8eeb98161ffcfe6daf1a4bc3565b90f178dc4260a1e9bec7c27007c46a1d'
    '75671b6a6d918fc1ba65cb808833cf46948d80fb740a008b70cfaecae5eb81c3'
    '6f4661e9e9d56bf961520b7a522707be91b86f8c12081746c77709323591532f'
    'ee62a44fc8b15607bd62f232f93eb7f9681fb339556745a0002c0a4a93bc1e00'
    'd1dd7503ff3e0741423fea954486aec17f18906b5645019da46b59faad553d53'
    '354b4850dfd6f4e91d8b5b7bf02dd71e96a74ee7be0518633405b8adcc32b4ed'
    '7b92d285b9b1ddb82be640816c8f33c30495f741980ede464a011e8bdeb7fa47'
    '568c0058ed2615b67cef2874f6ffee1bbc4bcb2e6f45cb783c8de979f74e4c64'
    '0f820bcc5cdf625dea1dfb45521d3774ca0f02244a849c1079f7a05021c04184'
    '72c8ea56696891cd15c619c1a8af1c28eb8e8e232e2450782d821710beb940bd'
)

package() {
    local lib="$pkgdir/usr/lib/$pkgname"
    local share="$pkgdir/usr/share/$pkgname"

    install -Dm755 "$srcdir/wine-fix-run" "$pkgdir/usr/bin/wine-fix-run"
    install -Dm755 "$srcdir/wine-fix-status" "$pkgdir/usr/bin/wine-fix-status"
    install -Dm644 "$srcdir/wine-fix-common.sh" "$lib/wine-fix-common.sh"

    # 五份补丁产物和它们编译时用的 wine 版本。unix 库、kernelbase 和 wineserver
    # 与版本绑定，wine-fix-run 拿 wine --version 跟这个文件比对，对不上就不挂
    # 它们；imm32 和 explorer 是 PE 镜像，照挂。
    install -Dm755 "$srcdir/winex11-xim-spot.so" "$lib/winex11-xim-spot.so"
    install -Dm644 "$srcdir/imm32-no-ime-ui-window.dll" \
        "$lib/imm32-no-ime-ui-window.dll"
    install -Dm755 "$srcdir/explorer-systray-foreground.exe" \
        "$lib/explorer-systray-foreground.exe"
    install -Dm755 "$srcdir/kernelbase-wecom-meet-sandbox.dll" \
        "$lib/kernelbase-wecom-meet-sandbox.dll"
    install -Dm755 "$srcdir/wineserver-terminate-process-null" \
        "$lib/wineserver-terminate-process-null"
    printf 'wine-%s\n' "$pkgver" >"$lib/wine-version"
    chmod 644 "$lib/wine-version"

    # 补丁源和重建脚本一起装，wine 升版后可以照着重出产物
    install -Dm644 "$srcdir/wine-xim-spot-callbacks.patch" "$share/wine-xim-spot-callbacks.patch"
    install -Dm644 "$srcdir/wine-xim-query-caret.patch" "$share/wine-xim-query-caret.patch"
    install -Dm644 "$srcdir/wine-xim-point-line-bottom.patch" "$share/wine-xim-point-line-bottom.patch"
    install -Dm644 "$srcdir/wine-imm32-no-ime-ui-window.patch" "$share/wine-imm32-no-ime-ui-window.patch"
    install -Dm644 "$srcdir/explorer-systray-foreground.patch" "$share/explorer-systray-foreground.patch"
    install -Dm644 "$srcdir/wine-kernelbase-wecom-meet-sandbox.patch" \
        "$share/wine-kernelbase-wecom-meet-sandbox.patch"
    install -Dm644 "$srcdir/wine-wineserver-terminate-process-null.patch" \
        "$share/wine-wineserver-terminate-process-null.patch"
    install -Dm644 "$srcdir/wine-wineserver-destroy-owned-windows.patch" \
        "$share/wine-wineserver-destroy-owned-windows.patch"
    install -Dm755 "$srcdir/build.sh" "$share/build.sh"
    install -Dm644 "$srcdir/PATCHES.md" "$share/PATCHES.md"

    install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
