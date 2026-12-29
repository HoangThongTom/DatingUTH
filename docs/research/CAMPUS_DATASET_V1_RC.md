# UTH Campus Architectural Dataset — V1.0 Release Candidate

> Status: **Internal research RC / conditionally ready for Art Direction**. This document is a public-facing summary reconstructed from the Phase 01 consolidation report dated 29 December 2026, not a publication of the underlying dataset or an independent audit of its files. DatingUTH is an independent student project, not an official UTH service.

## Scope and research outcome

The goal is an Illustrated Campus Diorama: recognizable, animated architectural illustrations, not a digital twin or a survey-grade map. Six research locations have been documented. The consolidation report records six reference boards approved for concept work with limitations, 25 reference records (including excluded or restricted evidence), 72 sampled colors, 93 files, and an internal ZIP of 74.4 MiB. No production asset has been created.

| Campus ID | Display name | Main landmark | Optional secondary / background | Restrictions |
| --- | --- | --- | --- | --- |
| UTH-CS01 | Võ Oanh | Tòa A: triangular pediment, four columns, red louvers, blue roof | Tòa D and clock tower | Do not mix architectural periods; gate condition unverified |
| UTH-CS02 | An Khánh | Dormitory: horizontal corridors, orange panels, low triangular entrance | Landmark 81 as optional external background, identification not independently confirmed | Gate and separate lecture building unresolved; do not imply tower belongs to UTH |
| UTH-CS03 | Tô Ký | Blue-column and white-corridor courtyard | None required | Limited courtyard view; do not claim verified U-shaped footprint or attach dormitory/workshop exteriors without evidence |
| UTH-CS04 | Đào Trí | Cream-and-peach lecture building | Nhà Bè river and pier, optional | August 2026 handover reference; post-handover condition and vessel ownership unverified |
| UTH-CS05 | Vũng Tàu | Training center: horizontal louvers and right-hand blue bay | None required | Limited front view; address 17/17A discrepancy; no invented roof, sides or coastal scenery |
| UTH-CS06 | Đồng Nai | Central arched entrance and two red-roof wings | Football field; historical gate optional | Campus identity partially verified; organizational relationship and legal branch status unresolved |

Names and IDs are project conventions unless explicitly supported by the source. No seventh campus is inferred.

## Evidence and palette inventory

| Campus | Reference records | Color samples |
| --- | ---: | ---: |
| Võ Oanh | 7 | 17 |
| An Khánh | 3 | 10 |
| Tô Ký | 4 | 11 |
| Đào Trí | 6 | 11 |
| Vũng Tàu | 2 | 10 |
| Đồng Nai | 3 | 13 |
| Total | 25 | 72 |

The report identifies 16 records as at least partly eligible for concept reference and 9 as comparison-only or excluded. This is a research eligibility classification, not a copyright license. DT-REF-006 must not be used for building geometry. Architectural samples are RGB medians of selected image regions, not certified paint colors or an approved artistic palette.

## Internal validation (reported, not independently rerun)

The consolidation report states PASS for unique IDs, foreign keys, counts, HEX/RGB consistency, 72/72 color replays, six POIs consistent across CSV/JSON/GeoJSON, SHA-256 checks of 25 image records, relative paths, retained uncertainty flags, ZIP CRC and 93-file inventory. Five original sampling scripts were retained; a replay script was used for Võ Oanh where its original standalone script was unavailable. The dashboard has undergone structural checks only; browser visual QA, filter interaction, responsive layout and dark mode remain untested in the consolidation run. These results do not independently verify the accuracy of architecture, GPS points, dates, permissions or source interpretation.

## Internal deliverables (not included in this repository)

- Dataset Card, README, CHANGELOG, FILES and public manifest.
- Campus CSV/JSON/GeoJSON; evidence, palette, landmark, design-constraint and copyright registries.
- Six campus research folders, reference boards, private references, sampling scripts and validation script.
- Research dashboard, final research report, QA report and internal ZIP.

The original 93 files are on the research agent's local workspace; this document does not claim that they were uploaded. Preserve the original data and backup before cleanup.

## Data governance and publication

The internal dataset is **NOT APPROVED FOR PUBLIC RELEASE**. No reference photograph has confirmed publication permission. Do not commit source images, embedded-image HTML, Google Maps previews, internal ZIPs, private paths, personal data, or GIS/source metadata pending terms review. Review the actual files against the proposed public manifest before any further upload. Concept work must respect applicable image and platform terms; research eligibility is not authorization to redistribute or transform an image. Review UTH name/branding and any third-party rights before release.

## Public research starting points

- [UTH facilities](https://ut.edu.vn/articles/co-so-vat-chat-17.html)
- [UTH quality management facilities](https://qm.ut.edu.vn/co-so-vat-chat/)
- [UTH admissions](https://tuyensinh.ut.edu.vn/)

These links are starting points recorded in the research reports, not an independent source verification in this commit.

## Next checkpoint

Phase 01 research consolidation is reported complete; concept readiness is conditional. Phase 02 is not started. Compare art directions using the same reference-backed campus and consistent framing; do not select an art direction automatically. Dashboard visual QA remains a separate backlog item. Official asset production, source code and public dataset release remain unapproved.
