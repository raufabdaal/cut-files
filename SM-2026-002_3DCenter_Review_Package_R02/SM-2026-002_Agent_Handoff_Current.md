# SM-2026-002 — 3D Center Front-Face Sign | Agent Handoff (Living)

**Last updated:** 2026-11-26 (Africa/Kampala)  
**Current revision:** R02 candidate / draft review  
**Owner intent:** This file is the portable source of project context. Read it before editing; update its status, decisions, and revision log whenever work changes. Keep the DOCX and Markdown companions synchronized.

## Current status — read first

- **R02 files exist** in this project folder: smoothed master SVG/DXF, two-sheet nest SVG/DXF, four-page technical review PDF, project-record XLSX, visual QA image, and review ZIP.
- R02 replaces the visibly jagged R01 polygon trace with cubic-spline fitting; curves are flattened to at most **0.35 source-pixel chords** in the current SVG/DXF. This improves appearance but is still an approximation from a **1,376 × 768 px raster**, not true native CAD geometry.
- R02 nesting uses **7.5 mm minimum part clearance** (measured **8.137 mm**) and **15 mm edge margin**. It still uses **two 5 × 3 ft sheets** after 55 ordering trials. This is not proof one sheet is impossible and **not yet accepted as an optimized layout**.
- The user accepts two sheets if needed. Main nesting goal: group parts compactly to preserve the largest practical **contiguous rectangular reusable offcut**. A reclaim/cut rectangle must be identified and shop-validated; do not claim one is already defined.
- User feedback images are saved in `00_Source/User_Manual_Nesting_Reference_R02.png` and `00_Source/User_Cut_Contour_Quality_Reference_R02.png`. Use them as QA/optimization references, not as geometric source files.
- **Do not machine-release.** Shop process/tool clearance, edge allowance, source-vector fidelity, and final nest/remnant plan are not approved. The earlier R01 ZIP is superseded; use the R02 package only as a review candidate.

## Project purpose

Prepare a branded technical package for the 3D Center shop sign using the verified front orthographic artwork, scaled proportionally to a maximum envelope height of 36 in / 914.4 mm. Fabrication scope is the individual 3 mm foam-board front faces only.

## Authoritative decisions and constraints

1. Preserve the approved orthographic proportions/design. Current traced reference envelope is 3,125.8 × 914.4 mm; envelope rectangle is non-cut reference only.
2. Parts are separate wall-mounted pieces: three cube facets plus letters of `3DCenter`, `3D PRINTING`, and digits `0701098494`.
3. No backing panel. No return strips, backs, fasteners, or attachment details in Scale Media cut files. Any 100 mm 3D depth in the review is illustration only; fabricator decides returns.
4. Stock supplied: 5 × 3 ft = 1,524 × 914.4 mm. Two sheets are acceptable if necessary; do not silently change material or stock quantity.
5. Maximum part-to-part nest gap: **7.5 mm**, per latest user correction. Use **15 mm** edge margin as a provisional assumption pending shop confirmation.
6. Nest to maximize contiguous rectangular reusable remnant/offcut. Leave salvage zones uncut unless a shop-approved reclaim rectangle is deliberately added and clearly marked non-cut/optional.
7. Cut outer silhouette and genuine counters only. Paired inner parallel strokes are visual guides, not additional cut paths.
8. Follow Scale Media Brand Guideline v1.0: cobalt `#004AAC`, warm beige `#F4F1EB`, large clear sans serif, visible brand; no contents page.
9. Never state approval, machine readiness, or verified process clearance without evidence.

## Source and reference files

- `00_Source/3DCenter_Approved_Orthographic_View_Source.jpg` — current 1,376 × 768 raster used for R01/R02 tracing. Inspect against the user-approved outline before cutting. If the original AI/SVG/DXF/vector PDF exists, request and use it; the current raster limits true geometric precision.
- `00_Source/3DCenter_Installed_Sign_Visual_Context.png` — installed sign photograph only; do not derive scale or cut geometry from it.
- `00_Source/User_Manual_Nesting_Reference_R02.png` — user’s manually rearranged layout reference; use to improve packing/usable offcuts.
- `00_Source/User_Cut_Contour_Quality_Reference_R02.png` — enlarged R01 jagged-path evidence; use for curve-quality QA.
- `03_Review/ScaleMedia_Brand_Guideline_v1.pdf` — applicable brand standard.

## Deliverables and QA snapshot

- `01_Master/SM-2026-002_3DCenter_Front_Faces_Master_R02.svg` and `.dxf` — sign arrangement and individual front-face cuts.
- `02_Nested/SM-2026-002_3DCenter_Front_Faces_Nested_5x3_R02.svg` and `.dxf` — current 2-sheet candidate; `REF_*_DO_NOT_CUT` layers are reference only.
- `03_Review/SM-2026-002_3DCenter_Technical_Review_R02.pdf` — branded 4-page technical review.
- `04_QA/SM-2026-002_3DCenter_Project_Record_R02.xlsx` — job record, 31-part schedule, QA and revision log.
- `04_QA/SM-2026-002_Visual_QA_Comparison_R02.png` — source vs. cubic-fitted contour comparison.
- `SM-2026-002_3DCenter_Review_Package_R02.zip` — current review package, includes the handoff and source/reference images.
- Geometry counts: **31 front-face pieces, 15 genuine counters, 46 closed contours**. SVG/DXF read-back and units-mm checks passed for the generated files. R02 minimum measured gap **8.137 mm**; edge margin **15.00 mm**.

## Open work / acceptance gates

1. **Nesting:** improve from the current R02 candidate using user’s manual arrangement as a visual comparison. Keep ≥7.5 mm part gap and 15 mm provisional sheet edge. Prefer a compact occupied zone and large contiguous rectangular reusable remnant. Quantify remnant dimensions before claiming usability. Two sheets are okay if needed.
2. **Curve fidelity:** R02 is smoother, but raster-derived. Obtain original vector geometry if possible. Otherwise, compare smooth contour overlay to approved orthographic and obtain explicit review before fabrication. Do not describe fitted curves as exact CAD geometry.
3. **QA:** independently verify no duplicate/self-intersecting paths, closed loops, accurate counter count, SVG/DXF correspondence, stock bounds, part gap, edge margin, remnant boxes, and exported file archive integrity.
4. **Handoff maintenance:** after each change, update this document and the project record; increment revision; record what changed, what was tested, and what remains open. Preserve superseded files rather than overwriting them.

## Revision history

| Rev | Date | Change | Status |
|---|---|---|---|
| R01 | 2026-11-26 | Initial front-face package, polygonal trace, 10 mm provisional gap; ZIP path fixed. 500-order nest still used two sheets. | Superseded; rough contours and nest not accepted. |
| R02 | 2026-11-26 | Cubic-spline trace flattened to ≤0.35 source px; gap reduced to 7.5 mm; 55-order candidate; recorded reusable rectangular offcut goal and user’s QA references. | Draft candidate; nest optimization and vector-source fidelity open. |

## Instructions for the next agent

Start with this handoff plus the R02 ZIP. Inspect the R02 vector previews and the two user feedback images. Do not rerun a slow brute-force search without a clear stopping rule. Prioritize a fast, deterministic compact nest / rectangular-remnant strategy, and report runtime. Do not use the installed-sign photograph as geometry. Preserve the separate-face scope, 36 in envelope, 3 mm foam board, 7.5 mm gap, 15 mm provisional edge, counters-only cuts, and draft/no-machine-release language. When an original vector source is supplied, replace the raster trace and document the source/revision.
