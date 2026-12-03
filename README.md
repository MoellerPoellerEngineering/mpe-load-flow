# MPE Load Flow Dashboard

An independent Streamlit tool for exploring PowerFactory load-flow sweep results. It provides interactive plots for wind turbine, point-of-connection and equipment results, optional limit checks, and plotted-data CSV export. It does not run PowerFactory studies.

## Open the app

- [Load Flow Dashboard](https://mpe-load-flow.streamlit.app/)
- [MPE Engineering Tools](https://mpe-engineering-tools.streamlit.app/) — landing page for all three dashboards.

The dashboard and landing page are separate public Streamlit Community Cloud apps.

## Input files

- Upload result CSV files individually or together in a ZIP archive.
- Optionally upload a mapping workbook (.xlsx) to label case tokens and group equipment.
- CSV files must use the PowerFactory result format expected by the parser. A mapping workbook changes labels only; it does not change parsed engineering values.

Uploaded files remain in the current browser session. Do not use client data in public issue reports or examples.

## Equipment selection and violation tables

Use **All** beside the equipment chips to select every channel available in the active chart or group. A plain chip click selects one channel; Ctrl-click adds or removes channels.

The WTG P–Q and terminal-voltage violation tables compare **With boost — worst point in sweep** with **Without boost — 15 MW operating point**. At 15 MW, the dashboard uses an exact sample or interpolates between adjacent samples that bracket 15 MW; it does not extrapolate. P–Q also interpolates the matching Qmin or Qmax limit. Terminal voltage uses the current Min/Max reference, shown once for both operating points.

The measured value and limit remain visible when the 15 MW point is within limits. **None** in Excess means no breach; a dash means there is no usable 15 MW point. A small positive excess that would round to `0.000` displays as `<0.001`. Selecting violation rows filters the matching plot traces; clearing the selection restores all currently filtered traces.

## Run locally

Create the dedicated Conda environment and start the app from this repository directory:

    conda env create -f environment.yml
    conda activate mpe-load-flow
    streamlit run app.py

Run the test suite in this environment with:

    python -m pytest -q

## Review and limitations

The tool analyses supplied CSV values and applies the configured plots and limit checks. Confirm input mapping, units and study assumptions, then have a competent engineer review results before using them in a decision.

## Deployment

Deploy app.py from the main branch of this repository in Streamlit Community Cloud. Dependencies are listed in requirements.txt.
