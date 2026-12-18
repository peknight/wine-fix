# 补丁说明

五份产物都来自 Wine 11.23 源码；wineserver 一份内含两处修复，其余各改一处。
重建方法统一见
[`build.sh`](build.sh)。

## 1. 输入法候选框跟随光标（winex11）

**产物**：`winex11-xim-spot.so`（来自 `dlls/winex11.drv`，替换
`<wine>/x86_64-unix/winex11.so`）

**现象**：中文能打，但 ibus 的候选窗总出现在窗口左下角（`x` 等于窗口左边，
`y` 等于窗口底边），光标移到哪都一样。

**原因**：两段，缺一段都不行。

一是 wine 建 XIC 时默认选 `XIMPreeditCallbacks | XIMStatusCallbacks` 风格
（组字串交给应用自己画，最接近 Windows 的 IMM 语义）。而
`X11DRV_SetIMECompositionRect()` 只在 `XIMPreeditPosition` 风格下才把光标
位置转成 `XNSpotLocation` 发给输入法，callbacks 风格直接 `return FALSE`。
ibus 的 XIM 前端收不到 spot 时退回 `XTranslateCoordinates(w, root, 0,
w.height)`，也就是窗口左下角。

二是这条链路上根本没人给 wine 光标位置。Chromium 138（Electron 37）里
`ui/base/ime/win/imm32_manager.cc` 已经删了，也不再调
`ImmSetCompositionWindow`；真正的位置出口只剩
`WM_IME_REQUEST / IMR_QUERYCHARPOSITION`——应用收到这个请求时才用
`TextInputClient::GetCaretBounds()` 现算一个屏幕矩形回过去。wine 从来不问，
位置就一直是空的。

**改法**：

- `wine-xim-query-caret.patch`：`post_ime_update()` 在下发组字串前后各问一次
  应用要 `IMECHARPOSITION`（组字开始 `xic_preedit_start` 时再问一次），拿到
  屏幕坐标后交给 `X11DRV_SetIMECompositionRect()`。只在当前线程的窗口上
  `SendMessage`，避免跨线程阻塞输入线程。
- `wine-xim-spot-callbacks.patch`：把上面那个风格判断放宽成
  `XIMPreeditPosition | XIMPreeditCallbacks`，两种风格都发 `XNSpotLocation`，
  组字方式仍是 callbacks。
- `wine-xim-point-line-bottom.patch`：第三段。老版本 Chromium（CEF 107，比如
  企业微信）还走 `ImmSetCompositionWindow( CFS_POINT )`，imm32 在
  `dlls/imm32/imm.c` 里把那个点转成 1 像素高的矩形，spot 就落在光标行上沿。
  这个补丁在 `X11DRV_SetIMECompositionRect()` 认出这种点：先调
  `IMR_QUERYCHARPOSITION` 要精确光标矩形，应用不回就用窗口字体行高补到行底。

**spot 的纵向位置**：ibus 的 XIM 前端把 `XNSpotLocation` 直接当成候选窗位置，
callbacks 模式下它拿不到预编辑高度。spot 取光标行上沿（`pos.pt.y`）时候选窗
压住正在输入的那行；取行底（`pos.pt.y + pos.cLineHeight`）后落到下一行，和
GTK 应用一致。

**验证**：CDP 读输入框光标矩形，和日志里的 `app caret rect`、`xdotool
getwindowgeometry` 量到的 `ibus-ui-gtk3` 候选窗位置对齐；切换光标所在行时
候选窗跟着走。

**注意**：`InputStyle=overthespot` 不是解法——它换来 `XIMPreeditPosition`
风格，但组字串不再回传给应用，候选窗位置照样不对。

## 2. 不再重复画组字串（imm32）

**产物**：`imm32-no-ime-ui-window.dll`（来自 `dlls/imm32`，替换
`<wine>/x86_64-windows/imm32.dll` 和 prefix 里的
`drive_c/windows/system32/imm32.dll`）

**现象**：输入法工作正常，候选框位置也对，但焦点窗口左下角（窗口外、紧贴
窗口下面）额外画着正在输入的那几个字，和输入框里内联的那份重复。

**原因**：`dlls/imm32/ime.c` 的 `ime_ui_update_window()` 在
`CFS_DEFAULT` 时会把组字串画进一个自己的 IME UI 小窗，按 Windows 的老规矩
摆在焦点窗口左下角。Chromium/Electron 自己已经在页面里内联画了同一串字，
于是出现两份。实测那个窗口是 42x36、`WM_CLASS=workbuddy.exe`、
`WM_TRANSIENT_FOR` 指向应用主窗口，里面就是两个 8x13 字形。

**改法**：`wine-imm32-no-ime-ui-window.patch` 让
`ime_ui_update_window()` 始终 `ShowWindow( hwnd, SW_HIDE )`。组字串仍然照常
经 `WM_IME_COMPOSITION` 送进应用，只是不再画那份回退 UI。

**验证**：`xwininfo -root -tree` 里不再出现 42x36 的 IME UI 窗，左下角也没有
多出来的字；中文输入、候选框位置都不受影响。

**注意**：这个改动假定应用自己画组字串。真给不画 preedit 的老 Win32 程序用，
会把回退显示一起关掉——用 `WINE_FIX_DISABLE=imm32` 跳过。

## 3. 托盘右键菜单弹不出来（explorer）

**产物**：`explorer-systray-foreground.exe`（来自 `programs/explorer`，替换
`<wine>/x86_64-windows/explorer.exe` 和 prefix 里的
`drive_c/windows/system32/explorer.exe`）

**现象**：托盘图标单击、双击都正常，右键毫无反应，`xwininfo` 里看不到新的
菜单窗口。

**原因**：explorer 收到 `WM_RBUTTONUP` 后先把点击 `SendMessageW(TTM_RELAYEVENT)`
转发，再 `notify_owner()` 给应用。这条消息走 explorer 自己的输入队列，`user_time`
比应用队列里的新；Electron 的托盘实现随后调用 `SetForegroundWindow()`，而
wineserver 的 `set_foreground_window()` 会拿调用方 input 的 `user_time` 跟
当前前台比较，小的一方直接返回 `STATUS_ACCESS_DENIED`。Electron 收到失败就
放弃 `NotifyIcon::PopUpContextMenu()`，菜单窗口根本不会创建。

**改法**：`explorer-systray-foreground.patch` 在转发前替应用抢一次前台
（`SetForegroundWindow( icon->owner )`，只在 `WM_RBUTTONDOWN`）。explorer
是桌面窗口的所属进程，这一步不会被时间检查拒掉；应用成了前台之后自己再抢
就通过了。只对 button down 生效，否则松开时会把刚弹出的菜单顶得失活，
Esc 和点外面都关不掉它。

**注意**：wine 顶层 Makefile 给 explorer 的链接命令带 `-Wl,--wine-builtin`，
产物带 `Wine builtin DLL` 标记，被 `explorer.exe=n` 按 native 加载时会以
`c0000135` 起不来。`build.sh` 去掉这个标记重链一次。

## 4. 企业微信会议持续电流声（kernelbase）

**产物**：`kernelbase-wecom-meet-sandbox.dll`（来自 `dlls/kernelbase`，32 位，
替换 `<wine>/i386-windows/kernelbase.dll` 和 prefix 里的
`drive_c/windows/syswow64/kernelbase.dll`）

**现象**：企业微信的快速会议一进去就是持续的电流声、爆音，有人说话时更明显；
会议画面本身正常。整机负载也跟着升高。

**原因**：企微的会议宿主是单独的 32 位进程（`wwmapp.exe`，命令行带
`--module=...\wemeet.dll`），它自带的 CEF 107 起 GPU 子进程时走 Chromium 的
Windows 沙箱。这套沙箱在 wine 下建不起来，`tbs_core.log` 里每秒刷
`GPU process launch failed: error_code=43`，Chromium 约每秒重试 12 次，
会议宿主长期占用 60% 以上 CPU，音频线程被挤得填不满缓冲，于是持续爆音。

主客户端（`WXWorkWeb.exe`）本来就带 `--disable-gpu-sandbox`，所以主界面、弹窗
都正常，只有会议链路出问题。

**改法**：`wine-kernelbase-wecom-meet-sandbox.patch` 在
`dlls/kernelbase/process.c:create_process_params()` 里改写命令行——命令行同时
含 `--module=` 和 `wemeet.dll`、且没有 `--disable-gpu-sandbox` 时追加这个开关。
必须在这里改：CEF 在进程起来后就把自己的命令行缓存成 sandbox 策略，等应用层
DLL 注入（比如 `SLWGA.dll`）再改已经晚了，实测无效。

**验证**：会议宿主和它拉起的 GPU 子进程命令行都带
`--disable-gpu-sandbox`；`tbs_core.log` 不再新增 `error_code=43`；会议宿主
CPU 从 60%+ 掉到个位数；实际入会试听无爆音。

**注意**：kernelbase 是所有 32 位进程的地基，产物只按编译时那个 wine 版本挂
（版本不一致就跳过），也可以用 `WINE_FIX_DISABLE=kernelbase` 单独关掉。
改动只对命令行里既有 `--module=` 又有 `wemeet.dll` 的进程生效，其它程序不受
影响。

## 5. 企业微信卡死（wineserver）

**产物**：`wineserver-terminate-process-null`（来自 `server/wineserver`，替换
`/usr/bin/wineserver`；与第 6 节共用同一份产物）

**现象**：企业微信运行中突然整个卡死、窗口无响应，随后 wineserver 消失；
wine 会打印 `wineserver crashed, please enable coredumps ...`。同一 prefix
里的进程全部失联，托盘图标可能残留。

**原因**：`server/process.c` 的 `req_terminate_process()` 在
`terminate_process()` 返回后直接访问 `current->process`。企业微信融合会议的
`wwmapp.exe` 会创建带 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 的 job，子
`wwmapp.exe` 调用 `TerminateProcess()` 终止父进程；父进程退出时最后一个 job
句柄关闭，`terminate_job()` 以 `skip = NULL` 终止 job 内所有进程，包括正在
处理这次请求的子进程线程。`kill_thread()` 把全局 `current` 清空，返回后解引用
`current->process` 就触发 SIGSEGV。

**改法**：`wine-wineserver-terminate-process-null.patch` 在
`req_terminate_process()` 里对 `current` 判空；`call_req_handler()` 本身已经
支持 `current == NULL`，请求可以正常收尾。

**验证**：8 个历史 core 全部停在同一处，`current == 0`，目标进程都是
`wwmapp.exe`，调用线程已 `TERMINATED`，调用进程的 job 带
`KILL_ON_JOB_CLOSE`。最小 Win32 复现程序（父进程建 kill-on-close job 并把子
进程放进 job，子进程 `TerminateProcess` 父进程）在原版 wineserver 上稳定触发
`wineserver crashed`；换用补丁版后 wine 正常退出，wineserver 进程仍然存活。

**注意**：wineserver 与客户端共用 server protocol，产物只按编译时那个 wine
版本挂（版本不一致就跳过）；装完或升级后必须完全退出企业微信并重启它的
wineserver 才会生效。也可以用 `WINE_FIX_DISABLE=wineserver` 单独关掉。

## 6. 企业微信 @ 候选框白边残留（wineserver）

**产物**：`wineserver-terminate-process-null`（来自 `server/wineserver`，替换
`/usr/bin/wineserver`；与第 5 节共用同一份产物）

**现象**：在企业微信输入框输入 `@` 弹出被 @ 候选框，选中候选或取消 @ 后，
候选框本身消失了，但屏幕上留下候选框形状的白边；多次操作后白边会叠加残留。

**原因**：候选框 `menu` 窗口和 DuiLib 画的 `PerryShadowWnd` 阴影窗口是
owner/owned 关系。阴影窗口由主 UI 线程创建，`menu` 窗口在另一个线程创建；
该线程退出或被终止时，wineserver 的 `destroy_thread_windows()` 会通过
`free_window_handle()` 释放 `menu` 窗口，但 `free_window_handle()` 只处理
children/unlinked 子窗口，不扫描 owned 窗口。于是 `menu` 的 HWND 已经被释放，
阴影窗口却仍然 `IsWindowVisible=1`、`GW_OWNER` 指向失效句柄，X11 窗口也继续
mapped，屏幕上就留下白边。

**改法**：`wine-wineserver-destroy-owned-windows.patch` 在
`server/window.c:free_window_handle()` 里扫描所有窗口，找到
`owner == win->handle` 且属于其他线程的 owned 窗口：先清掉 server 侧 owner，
再给该窗口所在线程发 `WM_WINE_DESTROYWINDOW`，让它走正常的
`destroy_window()` 流程（包括 `pDestroyWindow()` 销毁 X11 窗口）。

**验证**：最小复现程序在 worker 线程建 owner 窗口、主线程建 layered owned
popup，worker 正常退出或 `TerminateThread`：原版 wineserver 下 owned 窗口仍
`IsWindowVisible=1`、`GW_OWNER` 指向失效句柄、X11 窗口仍 mapped；换补丁版后
owned 窗口 `IsWindow=0`、X11 窗口消失。同线程 `DestroyWindow()` 和跨线程
`DestroyWindow()` 的既有行为不变。

**注意**：与第 5 节共用 wineserver 产物和版本绑定，装完或升级后需要完全退出
企业微信并重启它的 wineserver 才会生效；已有残留窗口会随企业微信重启消失。

## 五份产物的落地路径

```
/usr/lib/wine-fix/winex11-xim-spot.so
/usr/lib/wine-fix/imm32-no-ime-ui-window.dll
/usr/lib/wine-fix/explorer-systray-foreground.exe
/usr/lib/wine-fix/kernelbase-wecom-meet-sandbox.dll
/usr/lib/wine-fix/wineserver-terminate-process-null
/usr/lib/wine-fix/wine-version          # 形如 wine-11.23
```

`wine-fix-run` 在运行时把它们挂到真实路径上，见 [README.md](README.md)。
