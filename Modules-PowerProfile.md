# PowerProfile

> Print the active OS power profile

| | |
|---|---|
| Module type | `powerprofile` |
| Default order | 465 (only used by `--gen-config`) |
| Module source | `src/modules/powerprofile/powerprofile.c` |
| Detection source | `src/detection/powerprofile/` |

Prints a single line holding the power profile the operating system is currently configured for,
named the way the OS itself names it:

```
Power Profile: Balanced
```

The name is the whole story in the default line. Where the value came from is only reachable through
`{platform-api}` in a custom `format`, or through the JSON output.

## Platform support

| Platform | Implementation | Notes |
|---|---|---|
| Linux | `powerprofile_linux.c` | `/sys/firmware/acpi/platform_profile`, else the cpufreq energy preference |
| Windows | `powerprofile_windows.c` | Power overlay (Windows 10 1709+), else the active power plan |
| macOS | `powerprofile_apple.m` | `IOPMCopyPMPreferences()` (private SPI), `NSProcessInfo` as the fallback |
| OpenBSD | `powerprofile_obsd.c` | `hw.perfpolicy`, plus `hw.setperf` for the manual policy |
| Android | `powerprofile_nosupport.c` | Not supported, even though it is a Linux kernel |
| FreeBSD / MidnightBSD / DragonFly | `powerprofile_nosupport.c` | Not supported |
| NetBSD | `powerprofile_nosupport.c` | Not supported |
| Solaris / illumos | `powerprofile_nosupport.c` | Not supported |
| Haiku | `powerprofile_nosupport.c` | Not supported |
| GNU/Hurd | `powerprofile_nosupport.c` | Not supported |

The four implementations do not share a vocabulary; each prints the strings its own OS uses, so the
same machine state can be called `Power Saver` on Linux and `Best Power Efficiency` on Windows. See
the pitfalls.

## Configuration

| Key | Type | Default | Description |
|---|---|---|---|
| `key` | string | `Power Profile` | Module key. A single space hides the key and the separator |
| `keyColor` | color | – | Overrides `display.color.keys` |
| `keyIcon` | string | built-in glyph | Printed when `display.key.type` includes the icon bit. Any glyph works; `""` prints none. |
| `keyWidth` | integer | – | Overrides `display.key.width` |
| `outputColor` | color | – | Overrides `display.color.output` |
| `format` | string | – | Custom output format (see below) |
| `condition` | object | – | Show the module only if the conditions match |

There is **no module-specific option**. Every key other than the generic ones produces
`Unknown JSON key …`.

## Format string

Run `fastfetch -h powerprofile-format` for the authoritative list.

| Variable | Description |
|---|---|
| `{profile}` | Power profile name |
| `{platform-api}` | Platform API used for detection |

Neither is marked `*` in the help output, so neither is available in the key format.

`{platform-api}` is the name of the function or file that produced the value, not a permission or a
capability: `PowerGetEffectiveOverlayScheme`, `PowerGetActiveScheme`, `IOPMCopyPMPreferences`,
`NSProcessInfo`, `ACPI platform_profile`, `cpufreq energy_performance_preference`, `hw.perfpolicy`.

## JSON output

```jsonc
[
    {
        "type": "PowerProfile",
        "result": {
            "profile": "Balanced",
            "platformApi": "PowerGetActiveScheme"
        }
    }
]
```

- `result` is an object, not an array — the module reports one value, not a list.
- Both fields are strings and are never `null` or omitted. `platformApi` is `""` only when a backend
  returned a profile without naming its source, which none of the four implementations does.
- The JSON key is `platformApi` while the format variable is `{platform-api}`, matching the
  camelCase / hyphen split the other modules use.
- When detection fails the module carries `{"type": "PowerProfile", "error": "…"}` instead, with no
  `result` key.

## Examples

```jsonc
// Profile and where it came from
{ "type": "powerprofile", "format": "{profile} ({platform-api})" }
```

That config prints `Power Profile: Balanced (PowerGetActiveScheme)` on a Windows desktop with no
power overlay in effect.

```jsonc
// Rename the line
{ "type": "powerprofile", "key": "Power Mode" }
```

```jsonc
// Keep the module out on the platforms that only have the stub
{ "type": "powerprofile", "condition": { "!system": ["Android", "FreeBSD", "MidnightBSD", "DragonFly", "NetBSD", "SunOS", "Haiku", "GNU"] } }
```

## Pitfalls

- **Windows reports the power *overlay*, not the power plan, whenever an overlay is set.** Settings
  on Windows 11 offers only "Best power efficiency" / "Balanced" / "Best performance" and leaves the
  plan underneath alone; that is what the module shows. The classic plan names (`High Performance`,
  `Power Saver`) therefore only appear on machines without an overlay — Windows 10 1703 and older, or
  a desktop whose overlay was never assigned.
- **`Balanced` is ambiguous on Windows.** It is both the name of the middle overlay and the name of
  the stock plan, and the module prints the same word for either; a config that needs to tell them
  apart has to look at `{platform-api}`.
- **Neither Windows name is localized.** The three plans are recognised by GUID, so `Balanced` is
  printed on an English and on a Chinese install alike. A plan created with
  `powercfg -duplicatescheme` can carry any user-given name, so it is reported as `Custom` instead of
  being echoed back.
- **The Windows backend costs about a millisecond.** `powrprof.dll` is loaded per run and each getter
  is an ALPC call into the Power service; measured 1.2 ms for the whole module here, of which the
  library load and unload dominate. Budget for it the way the module is classified: `--long`-ish,
  not free.
- **macOS reads a private SPI.** `IOPMCopyPMPreferences()` lives in `IOPMLibPrivate.h`, which is not
  in the SDK and not in IOKit's public stub file. It is what `pmset` itself reads, and the module
  resolves it with `dlopen`, but Apple has never promised it.
- **On macOS the value is the configured mode of the power source in use, not the instantaneous
  governor.** A machine can be set to High Power and still run at a lower ceiling, and there is no
  public API that separates the two.
- **The macOS fallback cannot see High Power.** When the preferences are unreadable the module falls
  back to `-[NSProcessInfo isLowPowerModeEnabled]`, which is a boolean: `High Power` then shows as
  `Automatic`. That fallback also sets macOS 12 as the minimum, since the getter did not exist before
  Monterey.
- **Linux desktops usually report an error rather than a profile.** Both sources are firmware and
  cpufreq interfaces that many desktop boards do not expose; the module then fails, and because
  `display.showErrors` defaults to `false` the line simply disappears.
- **OpenBSD can print a bare `Manual`.** `hw.perfpolicy` is `manual` whenever the user pinned a
  speed; the percentage is only appended when `hw.setperf` is readable.
- **Windows, the BSDs, Solaris, Haiku and GNU/Hurd have no implementation**, so on those platforms
  the module never prints anything unless `display.showErrors` is `true`.

## Implementation

`FFPowerProfileResult` holds one `FFstrbuf` — `profile` — and a `const char* platformApi` that points
at a string literal. `ffDetectPowerProfile()` fills both and returns an error string, or `nullptr` on
success. `platformApi` is deliberately left untouched on failure, so a backend cannot report a source
it did not use. Nothing is cached: each `--dynamic-interval` round calls the backend again.

### Linux

Two sources, tried in order, both read as text:

1. `/sys/firmware/acpi/platform_profile` — the kernel's
   [platform profile](https://docs.kernel.org/userspace-api/sysfs-platform_profile.html). `low-power`
   → `Power Saver`, `quiet` → `Quiet`, `cool` → `Cool`, `balanced` → `Balanced`,
   `balanced-performance` → `Balanced Performance`, `performance` → `Performance`. Vendors add their
   own tokens; anything unrecognised is printed verbatim, since it is already human readable.
2. `/sys/devices/system/cpu/cpufreq/policy0/energy_performance_preference` — the
   [energy performance preference](https://docs.kernel.org/admin-guide/pm/cpufreq.html). `power` →
   `Power Saver`, `balance_power` → `Balanced Power`, `default` → `Balanced`,
   `balance_performance` → `Balanced Performance`, `performance` → `Performance`, unknown verbatim.

`policy0` is used because the profile is system wide. On a hybrid CPU each policy carries its own
preference and they can disagree; reporting the first keeps the module to one line, which is the point
of it.

### Windows

Two APIs, asked in order, both resolved with `dlsym()` on `powrprof.dll` so that a
`BINARY_LINK_TYPE=dlopen` build grows no link dependency on it:

1. `PowerGetEffectiveOverlayScheme()` (Windows 10 1709+). GUID `961cc777…` → `Best Power Efficiency`,
   `3af9b8d9…` → `Balanced`, `ded574b5…` → `Best Performance`. A **null GUID with
   `ERROR_SUCCESS`** means no overlay is in effect — a plain desktop has no slider at all and returns
   exactly that — and an OEM overlay is not one of the three, so both fall through to step 2.
2. `PowerGetActiveScheme()`. GUID `381b4222…` → `Balanced`, `8c5e7fda…` → `High Performance`,
   `a1841308…` → `Power Saver`, anything else → `Custom`.

`platformApi` names the function that answered, which is the only way to tell the two apart afterwards.
The older revision of this module printed the plan and the overlay joined as `Balanced (Best
Performance)`; that was dropped when the two Windows-only fields were folded into `profile`, because
every mode runs on top of the stock plan and the parentheses were mostly noise.

### macOS

`IOPMCopyPMPreferences()` returns the same dictionary `pmset -g custom` prints: one entry per power
source (`AC Power`, `Battery Power`, `UPS Power`), each of them a dictionary of settings. The entry for
the source in use is selected with `IOPSCopyPowerSourcesInfo()` /
`IOPSGetPowerSourceDescription()`; a machine with no battery lists no source and is treated as AC, and
a source without a profile of its own falls back to `AC Power`.

Inside that dictionary:

| Key | Meaning |
|---|---|
| `LowPowerMode` | `0` Automatic, `1` Low Power Mode, `2` High Power Mode |
| `HighPowerMode` | Optional boolean; present on releases that keep the two flags apart |

Both are read, because the three-way value lives in `LowPowerMode` on current releases while older
ones store `0`/`1` there and set `HighPowerMode` on top of it. `High Power` is therefore reported when
`LowPowerMode` is `2`, or when it is `0` and `HighPowerMode` is `1`. A value outside `0..2` is printed
as `Unknown (n)` rather than guessed at.

When the SPI cannot be read the backend falls back to `isLowPowerModeEnabled` and says so in
`platformApi`; that path can only produce `Low Power` and `Automatic`.

### OpenBSD

`sysctl(hw.perfpolicy)` is a string enumeration: `high` → `High Performance`, `auto` → `Automatic`,
`manual` → `Manual`, and an unknown policy is printed verbatim. The underlying `hw.perfpolicy` default
is `high,auto`, meaning `high` on AC and `auto` on battery; the sysctl ABI only exports the value in
effect, so the module reports exactly that. Under `manual` the backend also reads `hw.setperf`, the
0–100 setting behind it, and renders `Manual (N%)`; without it the bare `Manual` is printed.
