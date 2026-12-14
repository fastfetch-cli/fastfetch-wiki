# NPU

> Print information about Neural Processing Units

| | |
|---|---|
| Module type | `npu` |
| Default order | 655 (only used by `--gen-config`) |
| Module source | `src/modules/npu/npu.c` |
| Detection source | `src/detection/npu/` |

Prints one line per Neural Processing Unit — the matrix accelerator that has shipped next to the CPU
since the Ryzen AI and Meteor Lake generation. Each line holds the model name and, when the platform
exposes them, the core count and the maximum frequency:

```
NPU: AMD XDNA NPU (20 cores, 1.60 GHz)
NPU: Apple Neural Engine (16 cores)
NPU: Intel AI Boost NPU
```

The parentheses are omitted entirely when neither the core count nor the frequency is known, so on
Windows the module always prints the bare name. Cores come first, the frequency second, separated by
`, `; the frequency is formatted with `display.freq`, i.e. in GHz with two digits by default. The key
gains a 1-based index suffix only when more than one NPU is printed.

Unlike `Modules-GPU`, the module never falls back to the PCI bus: a device that no kernel driver has
bound to an accelerator class is simply not reported.

## Platform support

| Platform | Implementation | Notes |
|---|---|---|
| Linux | `npu_linux.c` | Walks `/sys/class/accel`; AMD XDNA additionally asks the driver through a DRM ioctl |
| macOS | `npu_apple.c` | IOKit `H11ANEIn`, falling back to the `IODeviceTree:/arm-io/ane` node |
| Windows | `npu_windows.c` | `CMAPI` enumeration of the `ComputeAccelerator` device class; name only |
| Android | `npu_nosupport.c` | Not supported |
| FreeBSD / MidnightBSD / DragonFly | `npu_nosupport.c` | Not supported |
| NetBSD | `npu_nosupport.c` | Not supported |
| OpenBSD | `npu_nosupport.c` | Not supported |
| Solaris / illumos | `npu_nosupport.c` | Not supported |
| Haiku | `npu_nosupport.c` | Not supported |
| GNU/Hurd | `npu_nosupport.c` | Not supported |

Android is the one stub that runs on hardware which does have these accelerators: its platform block
picks `npu_nosupport.c`, so a phone with an NPU prints nothing.

## Configuration

| Key | Type | Default | Description |
|---|---|---|---|
| `key` | string | `NPU` | Module key. A single space hides the key and the separator |
| `keyColor` | color | – | Overrides `display.color.keys` |
| `keyIcon` | string | built-in glyph | Printed when `display.key.type` includes the icon bit. Any glyph works; `""` prints none. |
| `keyWidth` | integer | – | Overrides `display.key.width` |
| `outputColor` | color | – | Overrides `display.color.output` |
| `format` | string | – | Custom output format (see below) |
| `condition` | object | – | Show the module only if the conditions match |

There is **no module-specific option**. Every key other than the generic ones produces
`Unknown JSON key …`.

## Format string

Run `fastfetch -h npu-format` for the authoritative list.

| Variable | Description |
|---|---|
| `{name}` | NPU model name |
| `{frequency}` | Maximum frequency (`1.60 GHz`); empty when unavailable |
| `{core-count}` | Core count as a plain integer; empty when unavailable |

None of the three is marked `*` in the help output, so none of them is available in the key format.
`{core-count}` is passed as a string that is built only when the count is non-zero, so a format that
prints `({core-count} cores)` keeps its literal ` cores)` on Windows — guard it with
`{?core-count}…{?}` instead of assuming the number is there.

## JSON output

```jsonc
[
    {
        "type": "NPU",
        "result": [
            {
                "name": "AMD XDNA NPU",
                "frequency": 1600,
                "coreCount": 20
            }
        ]
    }
]
```

- `result` is an array, one object per NPU, in the order the platform enumerated them — the module
  does not sort.
- `frequency` is in MHz and `coreCount` is the raw count; both are `0` rather than `null` or absent
  when the platform does not expose them, which is always the case for `frequency` on macOS and for
  both on Windows.
- **No NPU found is an empty array, not an error**: the object is `{ "type": "NPU", "result": [] }`.
  Only a platform without an implementation produces `{ "type": "NPU", "error": "…" }`, with no
  `result` key.

## Examples

```jsonc
// Name and core count only
{ "type": "npu", "format": "{name} [{core-count}]" }
```

```jsonc
// Hide the parenthesis when the count is unknown
{ "type": "npu", "format": "{name}{?core-count} ({core-count} cores){?}" }
```

```jsonc
// One line per NPU with the frequency forced to MHz
{ "type": "npu", "format": "{name} {frequency}" }
```

The last example needs `display.freq.ndigits: -1` to print MHz; with the default settings
`{frequency}` renders `1.60 GHz`, not `1600`.

## Pitfalls

- **Windows reports a name and nothing else.** The `ComputeAccelerator` devnodes expose no stable
  core-count or frequency property through CMAPI, so both stay `0` and the default line is just the
  device's `DEVPKEY_NAME` (usually something like `NPU Compute Accelerator Device`). Do not read the
  absence as "this NPU has no cores".
- **macOS never reports a frequency.** The ANE runs at a fixed clock that no public or private
  property exposes; the backend writes `0` deliberately.
- **The core count is a heuristic on Linux.** There is no unified `accel` ABI for it, so the backend
  probes `num_cores`, `num-cores`, `cores`, `core_count`, `column_count` and `aie_columns` in that
  order and takes the first file that parses to a non-zero integer. For AMD XDNA the value is the
  number of AIE **columns**, not a core count in the CPU sense.
- **The AMD ioctl is optional at build time.** It is compiled only when the build's kernel headers
  provide `<drm/amdxdna_accel.h>`. A build against older headers loses the ioctl silently — cores and
  frequency then come from sysfs alone, which the amdxdna driver does not populate, so the module
  prints the name by itself.
- **The ioctl path needs a readable `/dev/accel/<name>`.** When the node cannot be opened the two
  values stay at whatever sysfs supplied (normally `0`) and nothing is printed about the failure.
- **No PCI fallback means an unbound NPU is invisible.** A device whose driver does not register with
  the `accel` class — an out-of-tree driver, or a kernel built without it — never appears, even
  though `lspci` shows the hardware.
- **The text output and the JSON disagree about an empty result.** With no NPU the text path prints
  `NPU: No NPU detected` through `ffPrintError()` — invisible unless `display.showErrors` is true —
  while `--format json` returns `"result": []`. A consumer that only checks for an `error` key sees
  nothing at all on such a machine.
- **The name is whatever the kernel or driver calls the device.** Linux prefers the vendor string in
  `device/vbnv` (e.g. a marketing name), then the device tree's `compatible`/`name`, then a friendly
  name derived from the driver (`amdxdna` → `AMD XDNA NPU`, `intel_vpu`/`ivpu` → `Intel AI Boost
  NPU`, `qaic` → `Qualcomm Cloud AI`, `habanalabs` → `Habana Gaudi`), and finally the raw driver
  name. Two devices on one machine can therefore be named in two different styles.

## Implementation

`FFNpuDevice` is a name, a `uint32_t frequency` in MHz and a `uint32_t coreCount`; `ffDetectNpu()`
fills a list and returns an error string or `nullptr`. `ffPrintNpu()` prints the list and then frees
every name. Nothing is cached, so `--dynamic-interval` re-enumerates on every round.

### Linux

`/sys/class/accel` is walked, keeping only entries named `accel` followed by a digit. For each one:

1. `<node>/device/uevent` is parsed for `DRIVER`, `OF_NAME` and `OF_COMPATIBLE_0`.
2. The name is `device/vbnv` (trimmed), then `OF_COMPATIBLE_0`, then `OF_NAME`, then a name derived
   from `DRIVER`, then the driver name as is.
3. The core count is the first readable file among `num_cores`, `num-cores`, `cores`, `core_count`,
   `column_count`, `aie_columns`, parsed as an unsigned decimal.
4. The frequency is `npu_max_frequency_mhz`, then `freq/hw_max_freq`, in MHz.
5. Only when the driver is `amdxdna` and either value is still `0`, `/dev/accel/<name>` is opened and
   `DRM_IOCTL_AMDXDNA_GET_INFO` is issued twice: `DRM_AMDXDNA_QUERY_AIE_METADATA` supplies `cols` as
   the core count, `DRM_AMDXDNA_QUERY_RESOURCE_INFO` supplies `npu_clk_max` as the frequency. A
   sysfs value that was already non-zero is never overwritten.

A missing `/sys/class/accel` is not an error — the backend returns an empty list, and the module
prints `No NPU detected`.

### macOS

`IOServiceGetMatchingService("H11ANEIn")` finds the Apple Neural Engine; when that fails, the
`IODeviceTree:/arm-io/ane` node is tried instead. The core count is read from the service's
`DeviceProperties` dictionary (`ANEDevicePropertyNumANECores`), then from the same key directly on the
service, then from `num-cores`. The name is always `Apple Neural Engine` and the frequency is always
`0`. Intel Macs have no such service and report nothing.

### Windows

`CM_Get_Device_ID_List_SizeW()` / `CM_Get_Device_ID_ListW()` enumerate present devnodes of the
`ComputeAccelerator` device class (`{f01a9d53-3ff6-48d2-9f97-c8a7004be10c}`, spelled out as a string
because mingw's `devguid.h` does not define `GUID_DEVCLASS_COMPUTEACCELERATOR`). Each devnode is
opened with `CM_Locate_DevNodeW()` and named from `DEVPKEY_NAME`, falling back to
`DEVPKEY_Device_DeviceDesc` and then to the literal `NPU`.
