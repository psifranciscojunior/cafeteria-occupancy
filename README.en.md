<p align="center"><a href="README.md">Português</a> · <b>English</b></p>

# Cafeteria occupancy

<img src="https://img.shields.io/badge/type-case_study-a371f7?style=flat-square&labelColor=0d1117" alt="type: case study">

> [!NOTE]
> This repository is a case study. The code belongs to the organization where it was built; here you'll find scope, architecture and lessons learned, using fictitious data.

## The problem

The cafeterias had queues at some times, but nobody knew exactly when or how long. There was no per-time-slot view to decide when to release teams for lunch.

## The solution

- Python pipeline that reads the exported entry logs and validates the format, flagging inconsistencies and duplicates
- Counts entries per 15-minute slot, per day and per cafeteria, and builds the heatmap
- Estimates seat demand under stay-duration scenarios and compares it with each cafeteria's capacity
- Highlights slots that need attention and lower-traffic windows worth testing
- Produces an HTML report and a spreadsheet, with a routine to refresh it day by day

## How it works

```mermaid
flowchart LR
  A[Exported entry logs] --> B[Parser + validation]
  B --> C[Entries per 15-min slot]
  C --> D[Heatmap]
  C --> E[Estimated demand vs capacity]
  D --> F[HTML report + spreadsheet]
  E --> F
```

## Results

- Clear view of peaks by time slot and by cafeteria
- Grounds to choose gradual release and alternative windows instead of releasing everyone at the peak
- Analysis limits stated in the report itself: entries are not simultaneous people

## Privacy and LGPD

The report only shows counts aggregated by time slot, day and cafeteria. No person is identified. Individual records never appear in the report.

## Screens (fictitious data)

<img src="docs/01-heatmap.png" width="100%" alt="Heatmap of entries per 15-minute slot">

<sub>Heatmap of entries per 15-minute slot</sub>

<img src="docs/02-capacidade.png" width="100%" alt="Estimated daily peak compared with capacity">

<sub>Estimated daily peak compared with capacity</sub>

## Stack

`Python` · `Data visualization` · `HTML` · `Excel`
