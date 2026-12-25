# Bill Kyun Badha? — Electricity Bill Anomaly Investigator

**Track:** Sustainability Impact Award — Climate Action (`HLT-CA-04`)  
**Event:** HyperlearningTech Winter Hackathon '26

## Problem
Hostels and small businesses often receive unexpectedly high electricity bills and cannot quickly tell whether the spike happened because of longer billing cycles, increased daily usage, or new appliances.

## Solution
A zero-cost, browser-based software tool that:
- Accepts pasted or uploaded CSV bill records (`month, days, units, amount`).
- Normalizes consumption by **billing days** (`units / days`).
- Establishes a **median baseline** and flags anomalies **>10% above normal** in red.
- Provides an interactive **conservation savings calculator** with transparent assumptions.

## How to Run
1. Download `index.html`.
2. Double-click to open in any modern web browser (no backend, API key, or installation required).
3. Click **Bill Check Karo** on the pre-loaded 6-month sample data, or upload your own CSV.

## Assumptions & Disclosure
- Pre-loaded 6-month data is clearly labelled sample data.
- Savings estimates use the dataset's average per-unit rate and assume constant rated wattage (excluding tariff slabs and fixed charges).
- Built with AI-assisted coding during the hackathon build window.