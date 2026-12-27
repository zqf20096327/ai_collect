![HeatTwin AI Pro with its transparent shell-and-tube assembly](docs/media/heattwin-banner.png)

# HeatTwin AI Pro

**What happens to heat duty and pressure drop when you change the tube bundle or water flow?** Inspect a shell-and-tube exchanger in 3D, rate it against explicit boundary conditions, and trace the result to its inputs, model version and evidence.

**v1.0 Research Preview · Phase 14 Company Demo Edition · Supervised demonstration · Industrial design on hold**

[Quick start](#quick-start) · [3D gallery](docs/GALLERY.md) · [Worked example](docs/WORKED_EXAMPLE.md) · [Validation](#validation-and-industrial-pilot) · [فارسی](README_FA.md)

[![Executive workspace with an exchanger preview, study selectors and result panels](docs/media/02-executive-overview.jpg)](screenshots/phase14/02-executive-overview.png)

*The executive workspace puts equipment, study selection and reported quantities on one screen. Inspect the selected case and its source before comparing values.*

## Quick start

**For a presentation:** Download the repository ZIP from **Code → Download ZIP**, extract the entire folder and open `dist/HeatTwin.html` in desktop Chrome. Select **Start Recorded Demo**. In the [Company Demo prerelease](https://github.com/MaMali-c/HeatTwin-AI-Pro/releases/tag/v1.0-research-preview), the same viewer is named `HeatTwin-Company-Demo.html`. Keep its sibling folders alongside it. The recorded tour runs offline. [Presenter’s guide](docs/phase14/OFFLINE_DEMO_GUIDE.md) · [One-page executive brief](docs/phase14/company/HeatTwin_Executive_OnePage_EN.pdf) · [Technical brochure](docs/phase14/company/HeatTwin_Technical_Brochure.pdf)

**For a new calculation:** On the tested macOS path, install Python 3.12+ and Git, then run the following. The prebuilt interface is included. The launcher installs the six pinned Python dependencies on first use and prints the address after its scientific startup checks.

```sh
git clone https://github.com/MaMali-c/HeatTwin-AI-Pro.git
cd HeatTwin-AI-Pro
./Start-Scientific.command
```

Open the printed address, select **Start Live Demo**, open the guided **Scientific simulation** chapter and choose **Run Python rating** with the hot inlet at 90 °C. Expect **693.22 kW** for the guide’s reference. If the browser stays closed, paste the address from the terminal. If the default port is busy, use the new port printed there. Stop with **Ctrl+C**. Windows users have `Start-Scientific.cmd` and Python 3.12+ instructions. Native Windows acceptance is pending. [Live guide](docs/phase14/LIVE_DEMO_GUIDE.md) · [Platform matrix](docs/phase14/PLATFORM_COMPATIBILITY.md)

## From geometry to a rated exchanger

[![Exploded engineering view separating the bundle, shell and end assemblies](docs/media/04-exploded-geometry.jpg)](screenshots/phase14/04-exploded-geometry.png)

*Separate the assembly to see which surfaces divide the two streams. In the transparent view, inspect the baffle windows and compare their spacing with the applied geometry.*

| In the workstation | Change and inspect | Engineering question |
| --- | --- | --- |
| Geometry and virtual probes | Tube count, layout and spacing, applied area, component visibility and bulk-temperature mapping | Does the rating use the geometry I’m viewing? |
| Thermal rating | Inlets, mass flow, fluid-property model and resistance basis. Compare outlet temperatures, duty, overall U and balance | How much heat can this exchanger deliver under these conditions? |
| Hydraulics | Compare preliminary Kern and corrected Bell–Delaware results. Inspect leakage, bypass, end spacing and separate tube/shell pressure drops | Which modeled loss changes with flow or clearance? |
| Dynamics and control | Change an inlet step and compare open-loop, PI, PID and MPC trajectories at matching times | Which controller best meets the chosen error criterion? |
| Fouling, ML and optimization | Apply a resistance, request a surrogate prediction or vary a feasible design. Inspect the full-physics result, constraints and scenario margins | Is a candidate worth a more detailed engineering study? |

The guided rating couples CoolProp HEOS water properties, tube convection and a Bell–Delaware shell film through the wall and fouling resistances on an outside-area basis. The workstation also has constant-property, IF97 and effectiveness–NTU calculations within their own domains. Specified minor-loss coefficients affect the pressure boundary. A complete piping-system curve needs the actual fittings, nozzle losses and pump data. Flow arrows are schematic. The mapped thermal field represents model bulk temperatures. [Thermal equations](docs/GOVERNING_EQUATIONS.md) · [Bell–Delaware and ranges](docs/BELL_DELAWARE_ENGINE.md) · [Pressure boundary](docs/ADVANCED_PRESSURE_DROP.md) · [Thermal mapping](docs/THERMAL_MAPPING_METHOD.md)

[![Bell–Delaware studio showing correction factors and hydraulic results](docs/media/07-bell-delaware-studio.jpg)](screenshots/phase14/07-bell-delaware-studio.png)

*The shell-side studio exposes the corrections behind a rating. Inspect leakage and bypass before interpreting a change in shell-side performance.*

```mermaid
flowchart TD
    A["Applied geometry and stream conditions"] --> B["Water properties and film correlations"]
    B --> C["Coupled thermal and hydraulic rating"]
    A --> D["In-domain hybrid surrogate"]
    A --> E["Constrained design search"]
    D -->|candidate estimates| E
    E -->|verify candidate| C
    C --> F["Duty, outlets, U and pressure losses"]
    F --> G["Balance, limits and evidence"]
```

## Worked example

Keep the same 84 tubes, pressures, geometry and water flows. Raise only the tube-side inlet from **90 to 95 °C**. Heat transfer increases from **693.22 to 750.34 kW**. At the reference condition the calculated internal pressure losses are **330.59 Pa** on the tube side and **446.80 Pa** on the shell side. These are modeled losses for the specified equipment boundary. The reproduction script posts both cases to the same API as the guide and checks all eight scalar outputs. [Exact inputs, commands and results](docs/WORKED_EXAMPLE.md)

## Dynamics, fouling and surrogate models

[![Process control workspace with matched disturbance-response traces](docs/media/10-process-control.jpg)](screenshots/phase14/10-process-control.png)

*In recorded study F, MPC accumulated the smallest absolute tracking error over 150 s. PID finished closest to the setpoint. Read the area under the error curve when performance over the full event matters.* [Controller comparison](docs/CONTROLLER_COMPARISON_REPORT.md)

[![Fouling workspace showing the selected resistance scenario and rating](docs/media/11-fouling-analysis.jpg)](screenshots/phase14/11-fouling-analysis.png)

*Study G uses its own clean baseline. Imposing inner and outer resistances lowers this case’s duty from 710.0 to 632.6 kW. An observed duty loss alone cannot distinguish deposits from changed operating conditions or sensor bias.* [Resistance bases and case data](docs/phase14/SCIENTIFIC_CLAIMS_REGISTRY.md) · [Fouling literature and gaps](docs/phase10/SCIENTIFIC_LITERATURE_REVIEW.md)

[![Physics versus ML workspace with prediction and reference columns](docs/media/13-physics-versus-ml.jpg)](screenshots/phase14/13-physics-versus-ml.png)

*The reference for each prediction is a physics calculation. The hybrid learned from 512 accepted simulations. On 122 points from two held-out geometries its duty RMSE was **0.303 kW**, while the nominal 90% tube ΔP interval included only **58 of 122** targets. Check the output-specific errors, validity decision and physics fallback when using a prediction.* [Model and domain](docs/phase11/MODEL_CARD.md) · [Errors by output](docs/phase11/INDEPENDENT_TEST_REPORT.md) · [Calibration](docs/phase13/ML_UNCERTAINTY_AUDIT.md)

### Design and operating decisions

The optimizer can vary shell water flow and tube count within the declared study bounds. It rechecks candidates with full physics. With a 680 kW minimum duty and 700 kW service demand, lower pumping power can increase purchased makeup heat. Costs depend on the assumed operating hours, utility prices and annualized equipment cost. Under **12 specified disturbances**, the 92-tube candidate met the constraints in all 12 and the nominal ML-selected candidate in four. These are scenario counts for the tested designs. [Design comparison](screenshots/phase14/15-design-comparison.png) · [Scenario inputs and margins](audit13/data/robustness.json) · [Economic assumptions](docs/phase12/ECONOMIC_ASSUMPTIONS.md)

## Validation and industrial pilot

[![Validation Center with its comparison workflow and evidence status](docs/media/17-validation-center.jpg)](screenshots/phase14/17-validation-center.png)

*Select a case and match fluid assignments, geometry and pressure-tap boundaries before interpreting a residual. The evidence register preserves open comparisons.*

| Evidence | What a reader can check |
| --- | --- |
| Internal verification | Analytical references, conservation checks, mesh and operating-envelope studies. [Validation hierarchy](docs/phase13/VALIDATION_HIERARCHY.md) |
| Literature comparison | For an 85-tube shell-side case at 2 kg/s, the calculated C1/A heat-transfer-coefficient ratio is 0.8772. The published fitted ratio is about 0.8952. Missing point temperatures and pressure boundaries restrict the comparison. [Assumptions, measurement rows and original sources](docs/phase13/EXPERIMENTAL_BENCHMARK_85_TUBE.md) |
| Independent industrial evidence | Field performance, experimental transient/fouling response, full-system hydraulics, calibrated hydraulic intervals and mechanical qualification remain open. Direct HYSYS, Aspen EDR and DWSIM matches require corresponding runs. [Scientific limits](docs/phase14/SCIENTIFIC_LIMITATIONS.md) · [Release decisions](docs/phase14/RELEASE_READINESS_REPORT.md) |
| Proposed supervised pilot | Agree on an anonymized datasheet, synchronized inlet/outlet temperatures and flows, pressure-tap positions, uncertainties and cleaning history. Freeze case mapping and acceptance criteria before evaluating withheld rows. [Pilot protocol](docs/phase13/INDUSTRIAL_PILOT_PROTOCOL.md) · [Data-request workbook](docs/phase13/HeatTwin_Industrial_Data_Request.xlsx) |

## Watch, present or develop

[![Frame from the recorded engineering walkthrough](docs/media/walkthrough-poster.jpg)](media/phase14/HeatTwin-Engineering-Walkthrough.mp4)

The **14.53 s** equipment walkthrough is an original screen recording. The separate bilingual company presentation offers guided 3-, 8- and 16-minute tracks. Eleven recorded studies carry inputs, result IDs and units, with CSV/JSON exports. Live Python results receive new calculation IDs. The technical report center also includes PDF and Excel deliverables. [All 18 screen captures](docs/GALLERY.md) · [WebM video](media/phase14/HeatTwin-Engineering-Walkthrough.webm) · [Persian speaker guide](docs/phase14/COMPANY_DEMO_GUIDE_FA.md)

For development, install the locked frontend dependencies with pnpm, use a Python environment with the backend runtime and test dependencies, then run the commands below. Set `HEATTWIN_TEST_PYTHON` to that environment’s Python for the frontend/API integration tests. For a live presentation, the launcher alone is sufficient.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements.txt -r backend/requirements-test.txt
pnpm install --frozen-lockfile
.venv/bin/python -m pytest -q backend/tests
HEATTWIN_TEST_PYTHON="$PWD/.venv/bin/python" pnpm test --maxWorkers=2
pnpm build
```

[Publication checks and provenance](docs/PUBLICATION_CHECKS.md) · [Original release instructions and earlier phases](RELEASE_HISTORY.md) · [Roadmap](docs/phase14/POST_RELEASE_ROADMAP.md) · [Third-party notices](docs/THIRD_PARTY_NOTICES.txt)

**Mohammad Ali Shamshiri** · Chemical Engineering Undergraduate · [GitHub](https://github.com/MaMali-c)
