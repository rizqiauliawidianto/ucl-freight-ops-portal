# United Cargo Logistics Operations & Paperwork Automation Portal

A working browser-based operations portal and interactive proof-of-concept modeled on the workflows of United Cargo Logistics, Inc. (16 US terminals, LTL freight, and shipper paperwork).

## Automated Workflows Replaced

1. **Automated LTL Quote, Density Classing & Digital BOL (`?view=intake`)**: Replaces manual `Rate_Quotation_Form_22.pdf` and `UCL_Bill_of_Lading_23.pdf` workflows with real-time cubic density math, NMFC class selection, live DOE Fuel Surcharge calculation, and instant PRO/BOL generation.
2. **Digital POD, Cargo Amendment & Claims Portal (`?view=tickets`)**: Replaces downloadable 2021 PDF request forms with validated digital submission and automatic terminal office routing.
3. **16-Terminal Dispatch Queue & Weekly FSC Sync (`?view=ops`)**: Provides 1-click global DOE Fuel Surcharge updates, dispatch status transitions, CSV export, and structured TMS webhook JSON payloads.

## Local Preview

```bash
python -m http.server 8000
```

Pass `?view=intake`, `?view=tickets`, or `?view=ops` to jump directly to any workflow screen.
