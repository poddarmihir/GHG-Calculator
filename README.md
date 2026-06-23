# GHG CO₂ Emissions Calculator

A lightweight, single-file browser tool for calculating organizational greenhouse gas emissions across Scope 1, Scope 2, and Scope 3 — aligned with the **GHG Protocol Corporate Standard**.

No installation. No dependencies. No server. Just open the HTML file in any browser and start calculating.

---

## What it does

Most GHG calculators are either locked behind expensive ESG platforms or buried in complex Excel macros. This tool strips it down to what actually matters: enter your activity data, get your emissions figures and derived KPIs instantly.

It covers the full E-Pillar emissions framework:

- **Scope 1** — Direct emissions from combustion, industrial processes, and owned vehicles. Add multiple fuel/activity rows with quantity and emission factor.
- **Scope 2** — Purchased electricity, calculated both ways simultaneously: location-based (grid emission factor) and market-based (supplier-specific factor), as required under GHG Protocol.
- **Scope 3** — Value chain emissions across 12 categories (Cat 1–15, GHG Protocol), from purchased goods to employee commuting to use of sold products.

Beyond raw emissions, it also calculates:

| KPI | Formula |
|-----|---------|
| Total GHG Emissions | Scope 1 + Scope 2 + Scope 3 |
| Carbon Intensity | Total GHG / Revenue |
| Emissions per Employee | Total GHG / Total FTEs |
| YoY Emissions Reduction | (Y1 − Y2) / Y1 × 100 |

Results include a scope contribution breakdown with a visual bar chart showing what share of your footprint comes from each scope.

---

## How to use

1. Download `ghg_calculator.html`
2. Open it in any browser (Chrome, Edge, Firefox)
3. Enter your data across Scope 1, 2, and 3
4. Hit **Calculate emissions**

That's it. Works fully offline.

---

## Emission factor sources

The tool accepts any emission factor — you bring your own from authoritative sources:

- [IEA](https://www.iea.org/data-and-statistics) — international grid factors
- [CEA](https://cea.nic.in) — India grid emission factors
- [DEFRA](https://www.gov.uk/government/collections/government-conversion-factors-for-company-reporting) — UK conversion factors
- [EPA](https://www.epa.gov/climateleadership/ghg-emission-factors-hub) — US emission factors

---

## Methodology note

Scope 1/2/3 figures are only comparable when calculated under the GHG Protocol Corporate Standard with a clearly disclosed emission factor source. Without that, carbon neutrality claims are unverifiable. This tool does not supply default emission factors — intentionally, to ensure your numbers are traceable to a source you own.

---

## Built with

Pure HTML, CSS, and vanilla JavaScript. No frameworks, no npm, no build step. The entire tool is one file under 15KB.

---

*Aligned with GHG Protocol Corporate Standard · E-Pillar KPI Framework*
