---
title: "Modules"
weight: 20
---

# Modules {#modules}

The 36 modules of **go-macos**. Each links to its source and to
its generated API reference.

| Module | Reference |
| --- | --- |
| [`accessibility`](https://github.com/go-macos/accessibility) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/accessibility) |
| [`appbundle`](https://github.com/go-macos/appbundle) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/appbundle) |
| [`appdmg`](https://github.com/go-macos/appdmg) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/appdmg) |
| [`appicon`](https://github.com/go-macos/appicon) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/appicon) |
| [`appkit`](https://github.com/go-macos/appkit) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/appkit) |
| [`audiotoolbox`](https://github.com/go-macos/audiotoolbox) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/audiotoolbox) |
| [`avfoundation`](https://github.com/go-macos/avfoundation) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/avfoundation) |
| [`brightness`](https://github.com/go-macos/brightness) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/brightness) |
| [`coreaudio`](https://github.com/go-macos/coreaudio) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/coreaudio) |
| [`coreml`](https://github.com/go-macos/coreml) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/coreml) |
| [`diskarbitration`](https://github.com/go-macos/diskarbitration) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/diskarbitration) |
| [`dsstore`](https://github.com/go-macos/dsstore) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/dsstore) |
| [`factors`](https://github.com/go-macos/factors) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/factors) |
| [`fido`](https://github.com/go-macos/fido) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/fido) |
| [`fileprogress`](https://github.com/go-macos/fileprogress) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/fileprogress) |
| [`hotkey`](https://github.com/go-macos/hotkey) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/hotkey) |
| [`iokit`](https://github.com/go-macos/iokit) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/iokit) |
| [`keychain`](https://github.com/go-macos/keychain) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/keychain) |
| [`launchagent`](https://github.com/go-macos/launchagent) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/launchagent) |
| [`localauthentication`](https://github.com/go-macos/localauthentication) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/localauthentication) |
| [`metal`](https://github.com/go-macos/metal) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/metal) |
| [`metallib`](https://github.com/go-macos/metallib) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/metallib) |
| [`multitouch`](https://github.com/go-macos/multitouch) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/multitouch) |
| [`netfs`](https://github.com/go-macos/netfs) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/netfs) |
| [`notch`](https://github.com/go-macos/notch) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/notch) |
| [`notchd`](https://github.com/go-macos/notchd) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/notchd) |
| [`notify`](https://github.com/go-macos/notify) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/notify) |
| [`objc`](https://github.com/go-macos/objc) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/objc) |
| [`pointer`](https://github.com/go-macos/pointer) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/pointer) |
| [`screencapture`](https://github.com/go-macos/screencapture) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/screencapture) |
| [`servicemanagement`](https://github.com/go-macos/servicemanagement) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/servicemanagement) |
| [`sessionwatch`](https://github.com/go-macos/sessionwatch) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/sessionwatch) |
| [`statusitem`](https://github.com/go-macos/statusitem) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/statusitem) |
| [`usernotifications`](https://github.com/go-macos/usernotifications) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/usernotifications) |
| [`videotoolbox`](https://github.com/go-macos/videotoolbox) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/videotoolbox) |
| [`virtualdisplay`](https://github.com/go-macos/virtualdisplay) | [pkg.go.dev](https://pkg.go.dev/github.com/go-macos/virtualdisplay) |

## One owner for the notch {#notchd}

`notchd` is a menu-bar-less `notchd.app` daemon that alone owns the MacBook
notch, through `notch`. Go programs register with it over Connect, gRPC or
gRPC-Web on a Unix socket in the user's configuration directory (mode 0600,
no TCP), then set ears, show menus and send queued notifications; everything a
program shows vanishes when its session ends. `curl --unix-socket` works for
the unary JSON calls, and the repository carries a Go client package. Since
v0.2.0 each release carries `Notchd-<tag>-arm64.dmg` and
`Notchd-<tag>-amd64.dmg`, each with a SHA-256: drag the app to Applications and
open it (no root helper; it is not signed with a Developer ID, so Gatekeeper
refuses the first launch until you allow it, see the README). Since v0.4.1 each
release also carries an unsigned Installer package, `Notchd-<tag>-<arch>.pkg`
(no install scripts), and the app's executable is the lower-case
`Notchd.app/Contents/MacOS/notchd`. Each launch links `~/.local/bin/notchd` to
it (never overwriting a file or a foreign link), so `notchd ctl ping` works from
a shell once `~/.local/bin` is on your `PATH`.
See the
[README](https://github.com/go-macos/notchd#readme) for the API, the limits and
the security model.

## macOS CI on your own Mac {#tartrunner}

`tartrunner` is a command (not a library) that runs GitHub Actions macOS jobs
on a local Apple Silicon machine, each job in a throw-away
[Tart](https://tart.run) virtual machine cloned from a baked image and
destroyed afterwards. It replaces hosted `macos-latest` jobs that are often
never acquired. `tartrunner bake` builds the image (the Go archive checksum is
read from go.dev at bake time), `tartrunner run` serves jobs,
`tartrunner install-agent` keeps it running as a user LaunchAgent and
`tartrunner doctor` checks the setup. Repositories reach the runner group only
through one pinned reusable workflow, `darwin.yml`, which takes no secret and
accepts optional `vet-tags` and `build` inputs. The README states the residual
risks (the root-owned `softnet` copy, VPN egress) and the runner `PATH`; see
the [README](https://github.com/go-macos/tartrunner#readme).

Since v0.3.0 `install-agent` writes its LaunchAgent through `launchagent`, below.

## Starting a program at login {#launchagent}

`launchagent` keeps a program running across logouts and restarts:
`SMAppService` when the process runs inside an application bundle, a plist in
`~/Library/LaunchAgents` otherwise, and it says which one it used. Since v0.1.0
the plist can also carry `ThrottleInterval` and `Environment`; it is written
atomically, and a string XML cannot carry is refused before anything is written.
The plist is a readable file (mode 0644), so put no secret in `Environment`. `SMAppService` ignores both fields: the bundle's own plist
decides. See the [README](https://github.com/go-macos/launchagent#readme).

## Capturing an application's window {#sccheck-app}

`screencapture` v0.3.0 ships `sccheck`, a small command that checks a capture end
to end. `sccheck -app <name|bundle-id> [-out <png>]` captures the main window of
an application, matched by bundle ID or by case-insensitive name, to a PNG, even
when other windows cover it (ScreenCaptureKit captures occluded windows) and
without ever focusing or raising the application. An unknown name lists the
applications that have windows. The PNG is refused inside a git work tree and
defaults to a directory under the user's configuration directory. In Go,
`(*Content).WindowsOfApp` returns an application's windows, main window first.

Descriptions live on the repositories themselves rather than being copied here, so
there is one place to correct when one changes.
