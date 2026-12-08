# United Cargo Logistics Ops & Paperwork Automation Portal

A 3-zone freight operations workspace modeled on modern LTL dispatch and TMS patterns (left navigation rail, hairline master queue, live right detail inspector, and Freightview-style Stop 1 to Stop 2 quoting) tailored to United Cargo Logistics, Inc. (16 US terminals).

## Workflows Automated

1. **16-Terminal Dispatch Queue & Master-Detail Inspector (`?view=ops`)**: Live search across `PRO#`, shipper, origin, and destination terminals; status views; 1-click Weekly DOE Fuel Surcharge sync across all terminals; CSV export and TMS webhook JSON inspector.
2. **Stop 1 to Stop 2 LTL Quote & Digital BOL (`?view=intake`)**: Connected Origin -> Destination route sheet with automatic pallet density, NMFC classing, live DOE FSC calculation, and instant PRO/BOL generation.
3. **Digital POD, Cargo Amendment & Claim Intake (`?view=tickets`)**: Replaces 2021 static PDF downloads with validated routing straight to the responsible terminal desk.

## Local Preview

```bash
python -m http.server 8000
```

Supports `?view=ops`, `?view=intake`, and `?view=tickets` query parameters.
