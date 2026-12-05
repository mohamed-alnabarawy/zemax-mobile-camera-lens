# Zemax mobile camera lens (reproduction)

A 4-element plastic aspheric mobile camera lens, rebuilt in Zemax OpticStudio from a published
patent prescription and analysed (spot size, MTF, field curvature, distortion).

**This is a reproduction of a published design, made to learn sequential lens modelling. It is not
my own design.**

## The design

- Source: **US 8,760,776 B2**, "Optical image capturing lens assembly having four lenses",
  Largan Precision, granted 24 Jun 2014, filed 21 Feb 2012. **Embodiment 1** (TABLE 1 + TABLE 2).
  - https://patents.google.com/patent/US8760776B2/en
- f = 1.83 mm, F/2.45, full field of view 70 deg (HFOV 35 deg), four plastic aspheric elements
  plus an IR filter.
- Reference wavelength 587.6 nm (d-line). Analysis wavelengths: 486.1 / 587.6 / 656.3 nm.

## How it was built

1. Sequential mode, lens units mm, object at infinity.
2. Aperture type Entrance Pupil Diameter = 0.747 mm, which gives F/2.45 with f = 1.83 mm (and makes
   the stop position irrelevant).
3. 12 surfaces entered from the patent table (see `lens-data/US8760776B2_embodiment1.txt`),
   image plane as surface 12.
4. Surfaces 2-9 set to Even Aspheric with the patent conic and A4...A16 coefficients.
   Gotcha for beginners: the Even Aspheric columns in OpticStudio start at r^2, so the patent's A4
   goes in the r^4 column.
5. Model glasses with the patent's nd / Vd (1.544 / 55.9 and 1.634 / 23.8); IR filter 1.516 / 64.1.
   Real plastic catalog names are not substituted, because the patent prescription was optimised
   with these indices.

## Results

| Quantity | Value |
| --- | --- |
| EFFL | 1.833 mm (patent: 1.83 mm) |
| Working F/# | 2.428 (patent: 2.45) |
| Total track (TOTR) | 2.256 mm |
| RMS spot radius, 0 deg | 1.29 um |
| RMS spot radius, 24.5 deg | 2.84 um |
| RMS spot radius, 35 deg | 6.16 um |
| Max distortion | 1.52 % |
| Field curvature at 35 deg | 0.021 mm sagittal, 0.038 mm tangential |

Polychromatic FFT MTF was also analysed.

## What went wrong and what it taught

- The first spot diagram showed a 60 um spot at the middle field, worse than the 35 deg field. The
  cause was the sign of the stop thickness on surface 1: the patent table gives -0.103 mm. With the
  stop placed on the correct side, the spots dropped to 1.29 / 2.84 / 6.16 um.
- Lesson: a spot that grows and then shrinks across the field usually means a geometry error, not
  real aberration.

## Files

- `design/mobile-camera-lens.zmx` - the OpticStudio file (saved by OpticStudio 2025 R1; text is UTF-16).
  The stop thickness on surface 1 is -0.103 mm, as in the patent.
- `lens-data/US8760776B2_embodiment1.txt` - the patent prescription and aspheric coefficients typed out
- `report/mobile-camera-lens-report.pdf` - short project report: purpose, method, results and limitations (English, then Arabic)
- `results/spot-diagram.png` - RMS spot radius 1.293 / 2.835 / 6.157 um at 0 / 24.5 / 35 deg
- `results/fft-mtf.png` - polychromatic FFT MTF
- `results/field-curvature-distortion.png` - field curvature and distortion (max 1.52 %)

## Limitations

- Reproduction only. The prescription and its optimisation belong to the patent; nothing here is an
  original design.
- No tolerancing or fabrication analysis.
