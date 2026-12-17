# Supply Chain Control Tower (Google Sheets + Apps Script)

A live control tower I built for an outerwear manufacturer's imported-fabric supply chain. It automates purchase-order booking, checks supplier documents, plans container consolidation, raises alerts on mismatches, and shows the whole picture in one web dashboard.

> **Privacy note:** the company, buyer, supplier and brand names and all quantities in the screenshot are blurred. Source code is not published because it contains business identifiers.

![Control tower dashboard](assets/control-tower-dashboard.png)

## What it does

- **One-click PO booking:** select a supplier's lines in the planning sheet and run *Generate PO & Send*. The script creates the PO sheet from a template, mails the PDF to the supplier, writes the lines into the shipment sheet and logs the PO in a tracker. A test mode sends mail only to me.
- **Proforma invoice (PI) check:** compares the supplier's PI with the PO (item, quantity tolerance, FOB price, ETD, required document fields) and writes a result tab. Confirmed FOB price and ETD are written back to the shipment sheet.
- **Mismatch alerts:** a PI-bot card flags a PI whose PO number differs from the PO. A seam-tape readiness check warns when tape would arrive after the main fabric or after line start. A daily e-mail summarises what needs attention.
- **FCL consolidation:** groups LCL shipments from the same port of loading whose ETDs fall within a 7-day window and tests whether a 20 ft or 40 ft container would be filled enough to be worth booking.
- **Live data visualisation:** KPI cards (selection, booking instruction, fabric ordered, in-house, PI confirmed, late ETD), an end-to-end pipeline strip, supplier volume vs. missing-ETD risk, planner and brand funnels (selection → booking → FG received), a *HOT Gap* watchlist (required ETD minus actual ETD, in days), fabric received per PO grouped by lot, an ETA simulator, and a shipment-tracking panel.
- **Ask Me assistant (in development):** a chat panel that answers questions from the live sheet through read-only tools (Gemini API).

## How it works

The Google Sheet is the database. An Apps Script web app reads it live on every load (the page also refreshes every 5 minutes), so the dashboard always matches the sheet. Date handling follows the sheet's own rules (day-month dates, required ETD in the present or next year), and every figure is computed from sheet data, not typed in.

## Tech stack

Google Sheets · Google Apps Script (automation, web app, triggers) · Gmail and Drive services · HTML, Tailwind CSS, Chart.js · Gemini API (assistant)

## Results

_Add your real numbers here, for example hours saved per PO, POs sent per week, or delays caught. Leave this section out if you do not have measured figures._

## Author

Md Shahriar Ibne Saad
