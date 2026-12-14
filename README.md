# Angle of View Calculator

Free tool: [The Yield Grid](https://theyieldgrid.com/angle-of-view-calculator/)

Compute horizontal, vertical and diagonal angle of view for any lens and sensor — including anamorphic squeeze, crop factor and framing size at a subject distance.

## How the calculation works

The horizontal angle is `H = 2 * atan(squeeze * sw / (2 * fl)) * (180 / pi)` degrees, where `sw` is sensor width, `fl` is focal length and `squeeze` is the anamorphic factor (1.0x for spherical lenses). Vertical and diagonal angles use sensor height and diagonal the same way. Feet and metres convert at exactly 0.3048, and framing width/height at the subject distance derive from the angles so the shown size matches the chosen unit.

## Worked examples

**50 mm on full-frame (36.0 x 24.0 mm), squeeze 1.0x.** Horizontal **39.60°**, vertical **26.99°**, diagonal **46.79°** — the classic "normal lens" field of view.

**24 mm on full-frame.** Horizontal widens to **73.74°** — nearly double the 50 mm horizontal angle from halving the focal length, which is why wide lenses exaggerate foreground/background separation.

**50 mm on APS-C (23.6 mm width).** Horizontal narrows to **26.56°** — the same lens frames like a short telephoto on the smaller sensor.

**85 mm on full-frame.** Horizontal **23.91°**, inside the 70–135 mm equivalent range the tool benchmarks as portrait territory.

## Thresholds and notes

- Diagonal angle above 130° triggers a fisheye / ultra-wide notice about curvilinear distortion.
- Magnification at or above 0.1 triggers a macro focus notice.
- Equivalent focal lengths beyond 800 mm get an extreme telephoto note.
- Input ranges: custom sensor width/height 1.0–300.0 mm, focal length 1.0–2,000.0 mm, anamorphic squeeze 1.0x–2.0x, subject distance 0.1–50,000.0.
- Angles display to two decimals, crop factor to two decimals, equivalent focal length to one decimal.
