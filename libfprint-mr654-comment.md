Second tester's findings for `04f3:0c3d`, on different hardware from the author's: **ASUS UX305CA with a FeinTech FPS00201**, Arch (Omarchy), libfprint build based on `6f9479c3d55f847c1b3769f28ceb99227f9858cf`, fprintd 1.94.5.

With the unmodified driver from this MR the sensor was detected and touches were reported, but `fprintd-enroll` never produced a profile after ~50 touches. Debug logs showed coverage stuck at 76–86% while `ELANPRESS_ACCEPT_COVERAGE` is 0.85: 104 frames rejected, 0 accepted, nothing written to `/var/lib/fprint`.

The cause on this pad is that a settled press only lifts pixels about 300–900 above the background, not 1200+, so the global `ELANPRESS_TOUCH_PIXEL_DELTA` is too high. I got it working by:

1. moving `0x0c3d` from the `elan` id table to `elanpress_id_table`, with an `ELANPRESS_0C3D` `driver_data` flag;
2. selecting `ELANPRESS_TOUCH_PIXEL_DELTA_WEAK 600` for that PID, leaving `0c4f`, `0c63` and `0c6e` on the default 1200;
3. moving `usb:v04F3p0C3D*` in `data/autosuspend.hwdb` from the generic autosuspend list to the `# Supported by libfprint driver elanpress` section.

After that, coverage reaches 94–96%, enrollment completes all 24 stages plus `enroll-completed`, `fprintd-verify` returns `verify-match (done)`, and sudo/polkit/lock-screen authentication work. The pad needs a firm, centred ~1 s press, then the finger fully lifted for ~1 s between stages; light or rapid taps are skipped.

So a per-PID touch delta — or thresholds derived from the measured background — looks like the right fix for this sensor. Note that I tested this on the `elanpress` driver from filip-rs/libfprint, not this MR's new matching implementation, so the same threshold may need separate tuning here.

Details, logs, patches and a working PKGBUILD: https://github.com/jedbillyb/linux-fingerprint-drivers/issues/52 and https://github.com/iverlaek/libfprint-elanpress-0c3d. The device entry is now in https://github.com/jedbillyb/linux-fingerprint-drivers/pull/53; the same change is also proposed at https://github.com/filip-rs/libfprint/pull/14.
