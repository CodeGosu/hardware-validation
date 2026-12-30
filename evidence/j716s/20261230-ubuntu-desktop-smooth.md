# J716s desktop frame pacing and hardware cursor, 30 December 2026

On the 16-inch M5 Pro MacBook Pro (J716s, T6050), GNOME Wayland kept
the cursor on a dedicated DRM plane during pointer motion. The display
controller completed swaps at 119.78 Hz on a static application surface.
One interval exceeded 1.5 refresh periods. Both animation passes ran
near 120 Hz without a gap above that threshold.

## System

- Ubuntu 26.04.1 arm64, GNOME Shell 50.1, Mutter 50.1-0ubuntu2.5+aurora3.
- Stock 7.4.0-aurora27-1 at [ec75a78e48849ad98960676830301ac0a168686d](https://github.com/aurora-silicon/linux/commit/ec75a78e48849ad98960676830301ac0a168686d).
  The normal command line, measured Stage 2 and installed J716s device
  tree matched the stock baseline. The loaded appledrm build ID matched
  the installed module.
- Aura Stage 2 `1.0.0b23.2-2-gf9939cd4`, OS stub and system firmware 27.2.
- Only eDP-1 was lit. Mutter and DRM reported 3456×2234 at 120 Hz with
  variable refresh enabled. GDK scale was 2. The internal DCP surface
  layout was 1, 1, 0, 0. The kernel reported that it set opaque X.

## Measurements

A full-screen GTK 4 window animated a moving dot, held its content still
while the pointer moved, then repeated the animation. The middle phase
used 1,000 relative horizontal motion requests through Mutter RemoteDesktop
over 7.991 seconds, reversing direction every 50 requests. No clicks.
The app drew 839, 0 and 839 frames in the three measured windows.

I measured seven seconds per phase, at 1.5–8.5, 10–17 and
19–26 seconds from the start. I timed successive `dcp:iomfb_swap_complete`
events with the monotonic trace clock and separately checked GTK frame
clock presentation timestamps. There were no trace buffer overruns.
Rates use interval count divided by elapsed time. Gaps exceed 12.5 ms
at the selected 120 Hz mode.

| Phase | Source | Intervals | Hz | Median ms | p99 ms | Max ms | Gaps |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Animation | DCP | 839 | 120.000 | 8.333 | 8.391 | 8.437 | 0 |
| Animation | GTK | 838 | 119.915 | 8.333 | 9.340 | 11.689 | 0 |
| Pointer only | DCP | 837 | 119.785 | 8.333 | 8.397 | 20.787 | 1 |
| Repeat | DCP | 839 | 119.929 | 8.333 | 8.386 | 12.487 | 0 |
| Repeat | GTK | 838 | 119.894 | 8.335 | 9.365 | 10.929 | 0 |

I identified cursor plane 54 on active CRTC 58 with `modetest -M apple -a -p`
and sampled its atomic properties about every 40 ms. The plane had a
nonzero framebuffer on that CRTC in 175/175 samples in each window.
The cursor position changed in 174/174 successive sample pairs during
motion and 0/174 in each animation control. This checks actual cursor
use while the application was idle.

## Scope and health

No new kernel warnings or errors appeared during the run. System and
user units had zero failures before and after. GTK logged an unavailable
Intel Vulkan device and a usable suboptimal swapchain during setup.
I excluded an earlier attempt that lacked the GTK drawing binding and
kernel timing data.

This result covers native GNOME Wayland on the internal display. KDE
Wayland, physical mouse input, dragging windows, external displays,
fixed refresh and resume remain untested.

> I’m contributing in a personal capacity. This work is independent of AMD and does not represent AMD’s views or endorsement.
