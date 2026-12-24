# nabu-display

**English** | 中文

SM8150 display support for the Xiaomi Pad 5 (`nabu`): the DPU/DSI changes, the
Novatek NT36523 panel driver and the DRM notifier that lets the panel notify the
touchscreen when it is turned on.

This is a direct source overlay, like the other `nabu-*` repositories: kernel
files keep their original relative paths and are copied over a chosen kernel
baseline by `nabu-main`. It contains no kernel tree, UKI or module tree.

## Contents

```text
kernel-overlay/
├── Documentation/devicetree/bindings/display/panel/novatek,nt36523.yaml
├── drivers/gpu/drm/Makefile
├── drivers/gpu/drm/drm_notifier.c
├── drivers/gpu/drm/msm/disp/dpu1/dpu_core_perf.c  # dual-LM core clock sizing
├── drivers/gpu/drm/msm/disp/dpu1/dpu_plane.c    # per-LM plane split threshold
├── drivers/gpu/drm/msm/msm_gpu_devfreq.c        # 10ms GPU devfreq polling
├── drivers/gpu/drm/msm/disp/dpu1/...            # active-CTL and SSPP changes
├── drivers/gpu/drm/msm/dsi/dsi_host.c           # D-PHY soft reset on enable
├── drivers/gpu/drm/msm/dsi/dsi_manager.c
├── drivers/gpu/drm/msm/msm_mdss.c               # s2idle resume (system sleep PM)
├── drivers/gpu/drm/panel/panel-novatek-nt36523.c
└── include/drm/drm_notifier.h
config/nabu-display.config
```

## Notes

- The DPU/DSI stack and the panel are built in (`CONFIG_DRM_MSM=y`,
  `CONFIG_DRM_PANEL_NOVATEK_NT36523=y`), so this module produces no `.ko`; it is
  an overlay plus a config fragment.
- The active-CTL changes touch several DPU catalogs (`dpu_5_0_sm8150.h` through
  `dpu_9_0_sm8550.h`), so keeping them here also affects other SoCs' catalogs.
- The panel driver comes from the SM8150 port range; the device tree node lives
  in `nabu-platform` (`sm8150-xiaomi-nabu.dts`).
- `msm_mdss.c` replaces the hand-rolled `mdss_pm_suspend()/mdss_pm_resume()`
  system-sleep callbacks with `pm_runtime_force_suspend()/pm_runtime_force_resume()`
  (same as the DPU).  With the old callbacks, suspending the system while the
  display was active left `disp_cc_pll0` unable to re-lock on resume
  (`mdss_pm_resume` returned `-110`), which blacked the panel and then faulted in
  `dpu_reg_read()`; see `KNOWN-ISSUES.md` 2.4.  This is a built-in `msm` file, so
  it needs a kernel+UKI rebuild, not a module reload.
- `dsi_host.c` adds the D-PHY software reset (`DSI_PHY_SW_RESET`, `0x012c`) that the
  vendor driver performs on every display enable (`dsi_ctrl_hw_cmn_phy_sw_reset`);
  mainline only resets the DSI controller.  Also a built-in `msm` file.
- `dpu_core_perf.c` divides the mode pixel rate by the number of active layer
  mixers when sizing the MDP core clock.  The dual-DSI panel uses two mixers in
  parallel, so a 1600x2560@120 mode only needs one 800-pixel slice per mixer;
  without this the driver requested ~556 MHz, above the SM8150's 460 MHz OPP
  ceiling, and was simply clamped there.
- `dpu_plane.c` scales the plane-split clock threshold by the number of
  active layer mixers.  With the old global 460MHz threshold, medium-width
  planes (about 1200-1400px) stayed on one pipe and pulled the MDP clock back
  up to 460MHz; splitting them keeps the whole desktop at the 300MHz OPP.
- `msm_gpu_devfreq.c` lowers the `simple_ondemand` polling interval from 50ms
  to 10ms.  At 120Hz the old 50ms sample spans six frames and made the first
  frames of scrolling feel laggy.  Measured on battery with the screen on, idle
  power was unchanged (~2.12W at 50ms vs ~2.10W at 10ms, within noise).
- `panel-novatek-nt36523.c` exposes a second 60Hz mode for nabu: the SM8150 DSI
  PHY cannot halve its 1GHz-minimum VCO, so the mode keeps the 120Hz pixel
  clock and doubles vtotal through the vertical front porch.  The 120Hz mode
  remains the preferred default; 60Hz is selectable for power saving.
  Because nabu is a TDDI panel, the touch controller runs from the display
  timing and must be told the new rate over DSI (page 0x2a, reg 0x23: 0x0d
  for 120Hz, 0x0c for 60Hz); the panel driver re-applies this at the end of
  every panel init, otherwise the touch firmware watchdog resets after a
  refresh-rate switch.
