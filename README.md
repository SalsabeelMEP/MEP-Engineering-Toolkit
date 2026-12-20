# MEP Engineering Toolkit

A browser-based collection of preliminary mechanical building-services calculators. No installation, external JavaScript libraries, account, or server is required.

## Modules
- Rectangular duct velocity, hydraulic diameter, approximate friction and target height.
- Chilled water velocity, approximate friction and target internal diameter.
- Psychrometric properties from DB + RH or DB + WB, including pressure.
- Theoretical PPR wall geometry from outside diameter and SDR.
- HVAC unit conversions (airflow, capacity, pressure and velocity).
- Single-path external pressure loss estimate.

## Use
Open `index.html` in a browser. On GitHub Pages, publish the main branch from the root folder: **Settings → Pages → Deploy from a branch → main → / (root) → Save**.

## Verification
Example checks:
- 450 L/s through a 350 × 350 mm duct gives 3.67 m/s.
- 330 L/s equals 1,188 m³/h and approximately 699.23 CFM.
- 25 mm OD at SDR 7.4 gives a theoretical wall of 3.378 mm.
- 24 °C DB, 50% RH, 101.325 kPa gives WB ≈ 17.07 °C, humidity ratio ≈ 9.28 g/kg dry air.
- Straight-path pressure: 20 m × 0.8 Pa/m + 12 + 15 + 5 Pa = 48 Pa; with 10% allowance = 52.8 Pa.

## Important limitations
This initial version is for educational and preliminary engineering calculations. It is not a certified selection or code-compliance tool. Confirm all design results with independent calculations, approved manufacturer data and applicable specifications. The duct model uses a hydraulic diameter approximation, the psychrometric model uses simplified above-freezing equations, and SDR geometry is not a certified wall thickness or pressure rating. Pressure calculations do not replace a complete critical-path analysis.

## References
- [PsychroLib documentation](https://psychrometrics.github.io/psychrolib/api_docs.html)
- [Applied Fluid Dynamics Handbook](https://lss.fnal.gov/archive_notes/d0-en/d0-en-317.pdf)
- [SDR definition](https://www.hydroplast.ae/wp-content/uploads/2015/04/Pressure-Limitations-9.pdf)

## Contributing
Report reproducible issues with example inputs, expected results, references and units. Proposed improvements should include independently checked test cases. Do not publish confidential project data in issues or examples.

License: see the repository LICENSE file.
