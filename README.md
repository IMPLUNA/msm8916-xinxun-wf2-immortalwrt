# WF2 / MSM8916 ImmortalWrt build

This workspace builds the XinXun WF2 profile (`openstick-wf2`) on the official
ImmortalWrt `v25.12.3` release. It imports the MSM8916 target and WF2
definitions from the pinned `lkiuyu/immortalwrt` commit, and matching
OpenStick packages from `lkiuyu/openstick-feeds`. It is separate from the
MT7621 R3G workflow.

The imported WF2 target declares `ARCH:=aarch64` and a 64-bit kernel. Its DTS
and device profile retain the SIM GPIOs, reset key, LEDs, modem/WCNSS/NV
firmware, and OpenStick startup package, including its device initialization
behavior. The support tree has matching target patches and config for Linux
6.12, so this workflow uses ImmortalWrt's native 6.12 kernel tree instead of
transplanting a different kernel stack. The pinned source resolves to Linux
6.12.122. The target, wireless patches, and package combination still need a
full firmware build and WF2 device testing.

The default image includes the WF2 profile's modem/WCNSS/NV firmware
selections, LuCI with Argon, SmartDNS, the AdGuardHome LuCI manager, nftables
multi-WAN, Netdata, nlbwmon, vnstat2, UPnP, Watchcat, Wake-on-LAN, ttyd,
WireGuard, and basic diagnostics. The AdGuardHome panel detects the router
architecture and offers the ARM64 core; the core itself is not embedded in the
image. TurboACC includes generic flow offloading, BBR, and nftables Fullcone
components built for this ARM64 kernel. It does not assume a Qualcomm NSS/HNAT
accelerator on the MSM8916.

The image includes iStore (`luci-app-store`) and its `luci-compat` dependency;
iStore itself supports ARM64, while individual store applications still need
to match this firmware's packages and kernel. It also includes the late-STA
service and its LuCI page. The service is disabled in the default UCI config;
enable and configure it from LuCI after testing the radio. It creates the
managed STA only after the AP is running, and its watchdog handles lost links,
channel changes, and stalled scans. Periodic active scan probes are disabled
by default because their effect on WF2's AP traffic is unknown. A netifd guard
stops the service around wireless PHY resets in both shell and ucode drivers.
The watchdog can still reload the WCN36xx driver after confirmed failures,
which interrupts AP clients. These scripts were adapted from another MSM8916
project and have not been validated on WF2.

On first boot, WF2 configures dnsmasq to forward to SmartDNS on localhost port
6053, with a small non-persistent cache and AliDNS/DNSPod UDP upstreams. The
same one-way DNS chain used by the R3G profile is retained, while AdGuardHome
remains an optional manually installed core managed by its LuCI page. nlbwmon
and vnstat start for traffic accounting. Netdata, irqbalance, mwan3, and UPnP
are kept stopped until memory, interrupt distribution, WAN topology, and port
mapping needs have been checked. These are first-boot software defaults; they
do not claim WF2 hardware behavior has been tested.
The image includes ImmortalWrt's `cpufreq` helper and LuCI CPU frequency page.
The page can select governors and frequency limits exposed by the WF2 kernel;
the kernel's initial governor remains `schedutil` until changed in LuCI.
The image also includes `kmod-zram` and `zram-swap`; first boot configures a
zram swap capacity equal to 50% of detected RAM (at least 32 MiB) and starts
the swap service with the `lzo-rle` compressor. The build explicitly enables
the matching kernel backend and default compressor, and adds `lzo-rle` to the
LuCI System → System ZRAM algorithm list. The module and service are included
only because the ImmortalWrt 25.12.3 kernel package definition builds
`zsmalloc.ko` and `zram.ko` when `kmod-zram` is selected. Enable or disable
the service from System → Startup.

The build imports the WF2 upstream `power`, `reset`, and `reboot` button
handlers from the pinned support commit. Its PMIC power key powers off after a
three-second hold; the GPIO reset/recovery key retains the upstream short-press
reboot, failsafe, and long-press factory-reset behavior. LuCI's Reboot page has
separate Reboot and Power Off actions. The original Advanced Reboot page is
renamed Advanced Shutdown and keeps its confirmed power-off action; its
dual-partition controls are hidden because WF2 is not a supported dual-firmware
device. Both power-off actions call `/sbin/poweroff`. This requests an orderly
system shutdown; whether the external power-bank board then cuts power to the
410 module still requires device testing.

The build imports WF2's four WCN36xx mac80211 backports for one STA plus one
AP, and fixes the malformed hunk header in the WF2 power-save patch. With one
radio, AP and STA must share a channel; an upstream channel change can move
the AP and interrupt its clients. Travelmate is an optional alternate
netifd-based uplink manager. Do not run Travelmate and late-STA together on the
same radio.

Optional workflow inputs add EasyTier (its ARM64 core and LuCI page),
OpenAppFilter (compiled for the selected target), QModem, QModem TTL controls,
SQM, banIP, DDNS, Docker, and irqbalance with its LuCI page. These options are
off by default. EasyTier remains optional; enable it when you want its mesh VPN
and remote access tools. irqbalance installs its service and configuration,
but does not enable the service automatically.

Docker adds `dockerd`, the CLI, Compose v2, and LuCI management. When enabled,
the build adds the cgroup, bridge, key, and veth options to the WF2 kernel
config fragment, then checks the built kernel `.config` for those
capabilities. Docker is off by default because container image storage and
runtime memory need device-side assessment. QMI/MBIM and ModemManager remain
available for WF2's 4G modem path; the 5G modem panel is omitted. R3G-only USB
power/storage controls are not carried over because they target different
hardware.

Run `.github/workflows/build-wf2.yml` with GitHub Actions. The workflow records
the ImmortalWrt release and WF2/late-STA source commits, then uploads the
generated target images. The base is ImmortalWrt `v25.12.3`, not an OpenWrt
release with ImmortalWrt branding. ImmortalWrt's release number follows its
own cadence and does not need to match OpenWrt's service-release number.

No full build or WF2 device test has been performed from this workspace.
