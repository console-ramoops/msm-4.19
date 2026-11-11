# Santoni batteryless recovery experiment

The `test/santoni-batteryless` branch adds an opt-in experiment to the
Mi-Thorium `qpnp-smbcharger-mi8937` driver. It activates only when the kernel
parameter `qpnp_smbcharger_mi8937.batteryless_test=1` is set, the detected
machine is santoni, and the PMIC reports no battery. A failed PMIC read stops
charger initialization rather than being treated as an absent battery.

The experiment preserves the bootloader's USB current-limit selector and
ignores ordinary USB current-limit votes during enumeration. It skips the
fake-battery USB-suspend vote, disables battery charging with a persistent
vote, and disables HVDCP negotiation and parallel charging. Battery presence,
temperature sensing, hardware input limiting, weak-charger suspension and
thermal USB suspension remain active. Thermal current-limit votes are still
applied even when an ignored enumeration vote would hide them. A thermal
current reduction remains in effect after the thermal vote is removed until
reboot; the test does not guess the bootloader's original current limit.

`Mi8937_batteryless_defconfig` copies the existing `Mi8937_defconfig`, adds
the opt-in parameter and a distinct version suffix, and builds the LCD class
into the kernel. It retains unified device trees and LZMA ramdisk support.
Other detected devices and boots with a present battery use the normal
charger behavior.

Build with the existing kernel-ci workflow using:

- Repository: `https://github.com/console-ramoops/msm-4.19`
- Branch: `test/santoni-batteryless`
- Defconfig: `Mi8937_batteryless_defconfig`
- KernelSU: `none`

Use the CI artifact's `Image.gz-dtb` in a copy of the supplied recovery image.
Remove the old recovery kernel modules and use modules from this same build;
the original recovery uses a different kernel and symbol versions. The LCD
class needs no module in this configuration. Preserve the base recovery's
boot header, command line and LZMA ramdisk format.

Test the repacked image using `fastboot boot`, then collect `/tmp/recovery.log`,
`dmesg` and `/sys/fs/pstore` once adb becomes available. The expected kernel
log is `Batteryless test: preserving bootloader USB ICL`. Compilation and
archive verification do not establish that USB can sustain this board. A
reset before the kernel or a PMIC power collapse cannot be fixed by this
driver experiment.
