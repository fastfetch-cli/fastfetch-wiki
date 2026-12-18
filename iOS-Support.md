# iOS support

Fastfetch runs on jailbroken iOS and iPadOS devices (arm64). There is no App Store build: the
binary is a command-line tool that you compile yourself and run from a terminal such as NewTerm
or over SSH. macOS remains the primary Apple platform; iOS support reuses the macOS detectors
where the two systems expose the same APIs, and falls back to a separate `*_ios` implementation
only where iOS genuinely differs.

See [Building on iOS](Building#building-on-ios) for step-by-step compilation instructions.

## Requirements

- A jailbroken iPhone or iPad with a working shell. Both rootless jailbreaks (palera1n, Dopamine,
  which relocate the filesystem under `/var/jb`) and rootful ones work; paths below assume rootless.
- The Procursus toolchain from the jailbreak's package manager: `clang`, `cmake`, `make`, `git`,
  and `ldid`. No Xcode and no Apple developer account are involved — the compiler is the one
  installed on the device and targets iOS by default.
- A libc-compatible build environment. Some rootless images do not ship `/bin/sh` at the real
  root; the workaround is described in [Building on iOS](Building#building-on-ios).

## How detection works

Most modules are shared with macOS through files that compile on both systems: IOKit-based ones
(`chassis`, `physicalmemory`, `physicaldisk`, `diskio`, `poweradapter`, `tpm`, `keyboard`, `mouse`,
`battery`, `camera`, ...), BSD/sysctl ones (`cpu`, `memory`, `swap`, `processes`, `top`, `loadavg`,
`uptime`, `disk`, ...), and portable ones built from libc.

Where iOS has no equivalent desktop API, the build selects a dedicated implementation instead:

| Area | iOS source | Data source |
|---|---|---|
| OS version | `os_ios.m` | UIDevice / `sysctl` |
| Host name, model | `host_ios.c` | MobileGestalt + IOKit `IOPlatformExpertDevice` (UUID) |
| Display | `displayserver_ios.c` | MobileGestalt main-screen keys |
| GPU | `gpu_ios.c` | IOKit `IOGPU` (core count, utilization, driver, shared memory) |
| Packages | `packages_ios.c` | dpkg database |
| Power profile | `powerprofile_ios.m` | `NSProcessInfo.lowPowerModeEnabled` |
| Battery | `battery_ios.c` | IOKit battery service |
| Brightness | `brightness_ios.m` | UIScreen |
| DNS | `dns_ios.c` | `resolv.conf` / `SCDynamicStore` where available |
| Net I/O | `netio_ios.c` | `netif` sysctls |
| Sound | `sound_ios.m` | AVAudioSession (input / output routes, Bluetooth audio) |
| Font | `font_ios.m` | CoreText / UIFont |
| Gamepad | `gamepad_ios.m` | GameController (`GCController`) |
| Theme / WM Theme | `theme_ios.c`, `wmtheme_ios.m` | OS version / UIKit `userInterfaceStyle` (Light / Dark) |
| Wallpaper | `wallpaper_ios.m` | SpringBoard preferences plist |
| Terminal font | `terminalfont_ios.m` | NewTerm's preferences plist |
| Media | `media_apple.m` | MediaRemote over `dlopen` (private framework) |

The media player name is resolved from the app's bundle id through LaunchServices
(`LSApplicationProxy` on iOS, `NSWorkspace` on macOS), so it reads `VLC` rather than a mangled
bundle id.

## Module support

Verified on an iPad (iOS 18.7, rootless). Modules not listed here work through shared macOS or
portable implementations.

| Module | Status | Notes |
|---|---|---|
| BIOS, Bootmgr, Board, Chassis | Working | Read from `IOPlatformExpertDevice` / device tree; values differ from a Mac (e.g. bootloader `pongoOS`) |
| Battery, PowerAdapter | Working | IOKit; power adapter shows nothing when unplugged |
| Brightness | Working | UIScreen, main screen only |
| Camera | Working | Front and rear cameras via AVFoundation |
| Codec | Working | VideoToolbox |
| CPU, CPUCache, CPUUsage, Memory, PhysicalMemory, Swap | Working | SoC name from MobileGestalt; core count etc. from sysctl / IOKit |
| Disk, DiskIO, PhysicalDisk | Working | BSD devices from IOKit; SMART temperature/health unavailable because the SMART plug-in is a macOS-only framework |
| DNS, LocalIp, NetIO, PublicIp | Working | |
| Font, TerminalFont | Working | TerminalFont recognizes NewTerm |
| Gamepad, Keyboard, Mouse | Working | Only report devices that are actually connected; IOHID is reached through compatibility headers |
| GPU | Working | Driver, core count and utilization from `IOGPU`; Metal is unavailable to a CLI process on iOS |
| Host | Working | UUID from `IOPlatformUUID`; marketing name from MobileGestalt |
| Media | Working | Requires an app that publishes now-playing info (VLC, Music, ...). CLI-side Music.app import of local files is not scanned |
| OS, Kernel, Uptime, Loadavg, Processes, Top, Users, Shell, DateTime, Locale | Working | |
| Packages, PowerProfile, Sound, Theme, WMTheme, Wallpaper, TPM, NPU | Working | |
| Weather | Working | |
| OpenGL, Vulkan, OpenCL | **Not supported** | No EGL/GL headers on the SDK; GPU compute APIs are macOS-only |
| Bluetooth, BluetoothRadio | **Not supported** | IOBluetooth is macOS-only; the private BluetoothManager framework is not usable from a CLI process, and CoreBluetooth covers BLE only |
| Wifi | **Not supported** | CoreWLAN is macOS-only; MobileWiFi needs entitlements a CLI process lacks |
| LM, DE, WM, Icons, Cursor, Btrfs | **Not supported** | No login window, window manager, cursor theme or Btrfs on iOS |

`DE` and `WM` compile but have nothing to report, so they show `No DE found` / `No WM found`;
`Terminal`-family modules depend on the terminal you run fastfetch in and report nothing when the
terminal is unknown (for example a plain SSH session).

## tvOS

tvOS shares the iOS build path but uses a much smaller SDK with no IOKit. IOKit-based detectors
are compiled as stubs, as are battery, sound, font, wallpaper and the other modules listed as
iOS-only above. The rest of the module set is the same as iOS.

## Known limitations

- **Running from SSH.** Modules tied to a GUI session (wallpaper, brightness, theme, terminal
  font) need the iOS API to see a real screen / app; values measured over SSH may reflect the
  system defaults rather than what is on screen.
- **Deployment target.** The Procursus clang targets iOS by default while CMake reports the
  system as `Darwin`. The build passes `-miphoneos-version-min=<version>` directly to the driver
  instead of relying on `CMAKE_OSX_DEPLOYMENT_TARGET`; see [Building](Building) for details.
- **Signing.** iOS refuses to start the binary the linker signs, so every build is re-signed with
  `ldid` as a post-build step. `codesign` is not available off macOS.
- **No App Store distribution.** This is a jailbreak-only, self-compiled tool.
