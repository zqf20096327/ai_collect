# Construction drawing datasets

A catalogue of 109 public sources of construction and architectural drawings: what each one
holds, how many sheets I counted in it, what its licence says, and where the trap is. It holds links
and licences only. No drawing, PDF or CAD file is stored here; the two charts are drawn from the CSV.

It is for two kinds of reader:

- **People who train or test models on drawings** and need to know which sets are labelled, which
  have legends, and which may be used in commercial work.
- **People who need real sheets to try a tool on**: full multi-trade building sets, standard
  details, symbol libraries, CAD files.

I gathered these on 11 and 12 October 2026, for work on reading symbols from a drawing's legend. The
whole collection was 116 sources, about 94,700 pages and image files, about 30 GB. This page lists
109 of them. The other 7 are left out because they had no clean public home to link to: a copy
on a third party's site, a private school's own submission, a mixed bag of loose sheets, or a download
form. The same rows are in [`sources.csv`](sources.csv), one per source.

![One dot per source, grouped by kind, placed by how many pages or files it holds on a log scale and coloured by whether commercial use is allowed: every project-set dot is grey](docs/sources_by_group.png)
<sub>The 109 sources in the tables below, one dot each, by group, placed by the count I downloaded and coloured
by the commercial-use flag. Look at the two project-set rows: 55 real building sets, all grey (unclear). Counts
are in each source's own unit (pages, files, plans, crops), so dots in different groups are not like for like,
and no group total is drawn. Drawn by `scripts/make_figures.py` from `sources.csv`.</sub>

## How to read the tables

- **Count** is what I downloaded and counted on disk on 11-12 October 2026, not what the site holds.
  Some sources were sampled on purpose; the row says so.
- **Drawing pages (of all)**: many bid PDFs are a specification manual with the drawings bound in.
  The first number is the pages a script judged to be drawings; the number in brackets is every
  page in the PDFs.
- **Legend pages**: pages where LEGEND, SYMBOL(S), ABBREVIATIONS or KEY stands as a short heading
  line in the PDF's text layer. A scanned page has no text layer, so a low number there proves
  nothing.
- **Use** has two flags, read from the stated terms:
  - `commercial`: may the material be used in commercial work?
  - `pictures`: may a sheet be reproduced, for example in a paper or a repository? A `yes` can
    still carry conditions (attribution, a notice, non-commercial, share-alike, no changes). The
    licence cell names them.
  - `unclear` means nothing is stated, or the statement does not settle it. Treat it as "ask first".
- **Trap** is the thing that would have saved me time had I known it before downloading.

## Labelled research datasets

Academic sets with labels. Almost none of them has a legend.

### Floor plans (9)

| Source | What it holds | Count | Licence | Use | Trap |
|---|---|---|---|---|---|
| [FloorPlanCAD](https://floorplancad.github.io/) | Crops of real CAD floor plans, every line tagged with one of 35 classes (6 door types, windows, furniture, sanitary, appliances) and an instance id | 15,663 crops (each as SVG and PNG) | CC BY-NC 4.0 for the annotations; the authors state they do not own the copyright of the drawings | commercial: no<br>pictures: unclear | Crops, not whole sheets. No legends. The class names come from third-party code, not from the dataset. |
| [CubiCasa5K](https://zenodo.org/records/2613548) | Real-estate floor plans with SVG polygons for walls, doors, windows, rooms and fixed furniture (about 80 categories) | 5,000 plans | CC BY-NC-SA 4.0 | commercial: no<br>pictures: yes | Marketing-style plans, not CAD-standard symbols. No legends. Non-commercial and share-alike. I unpacked one image and the label file per plan. |
| [CVC-FP](https://dag.cvc.uab.es/dataset/cvc-fp-database-for-structural-floor-plan-analysis/) | Scanned real floor plans in 4 drawing styles, with SVG polygons for walls, rooms, windows, doors, separations and parking, plus room relations | 123 plans, 122 with labels | CC BY-NC 4.0 (the page wording is ambiguous; I took the stricter reading) | commercial: no<br>pictures: yes | Only 7 classes are actually drawn; the furniture classes are declared but never used. No legends. |
| [WAFFLE](https://tau-vailab.github.io/WAFFLE/) | Real floor plans from Wikimedia Commons (churches, castles, houses, hospitals, stations) where feature names are linked to their text labels or legend keys on the plan; a separate wall / door / window segmentation benchmark | 1,496 images of the 2,930 plans that carry grounded labels (labels for all 2,930); 931 plans have keyed legends | Per image on Wikimedia Commons (of the 1,497 I fetched, about 75% public domain, 14% CC BY-SA 3.0, 6% CC BY-SA 4.0); the dataset states no licence of its own | commercial: unclear<br>pictures: unclear | The links are the authors' LLM / OCR pseudo-labels, not human ground truth. Historic plans, not services drawings. Check each image's own licence. |
| [FPLAN-POLY](http://web.archive.org/web/20160509054617/http://www.cvc.uab.es:80/~marcal/FPLAN-POLY/index.html) | Real floor plans vectorised to DXF polylines, with 38 model symbols (one clean example per class) and 345 located instances | 42 plans + 38 model symbols (80 DXF files) | Research, non-commercial use (page text; no named licence) | commercial: no<br>pictures: unclear | Tiny. The original page has been dead since 2023; the link is the archived copy. Classes are unnamed. The label XML is not well-formed. |
| [AECV-Bench](https://github.com/AECFoundry/AECV-Bench) | Benchmark for vision-language models: real floor plans and a few construction sheets, with per-plan counts of doors, windows, spaces, bedrooms and toilets, plus OCR, spatial and counting questions with answers | 131 drawings (141 image files; 10 repeat between its two parts) | None stated in the repository | commercial: unclear<br>pictures: unclear | Counts, not positions. Some images are copies of CVC-FP. The other JSON files in each folder are model predictions, not labels. |
| [Floor plan symbols for facade design (Mendeley Data 94rtgwzbj3)](https://data.mendeley.com/datasets/94rtgwzbj3/1) | Synthetic 640x640 plans from a Grasshopper generator, with YOLO boxes for doors, room-name labels and stairs | 5,000 plans | CC BY 4.0 | commercial: yes<br>pictures: yes | Exactly 8 doors, 8 labels and 1 stair per plan: almost no variety. Windows are not labelled. No class-names file ships; the names are my reading. |
| [SESYD floor plans](http://mathieu.delalandre.free.fr/projects/sesyd/symbols/floorplans.html) | Synthetic plans built from a few empty layouts, with 28,065 boxed symbols in 16 classes (doors, windows, beds, sofas, sinks, tub, tables); ships the clean symbol models | 1,000 plans | None stated | commercial: unclear<br>pictures: unclear | Synthetic, closed vocabulary. The archive holds a make.bat: do not run it. |
| [SFPI: Synthetic Floor Plan Images](https://www.mdpi.com/2076-3417/11/23/11174) | Synthetic floor plans in the SESYD style, same 16 classes, COCO boxes (about 316k objects) | 10,000 plans | None stated in the paper, the readme or the share | commercial: unclear<br>pictures: unclear | Synthetic. |

### Piping and instrumentation diagrams (6)

| Source | What it holds | Count | Licence | Use | Trap |
|---|---|---|---|---|---|
| [Digitize-PID (Dataset-P&ID, TCS Research 2021)](https://drive.google.com/drive/folders/1gMm_YKBZtXB3qUKUpI-LF1HE_MgzwfeR) | Synthetic full-size P&IDs with boxes for 32 symbol classes, line segments, words, symbol-to-line links and title-block tables (59,498 symbols, 137,967 words) | 500 drawings (+500 stroke masks) | CC BY-SA 4.0 as stated by the PID2Graph deposit that redistributes it; the original folder ships no licence file | commercial: unclear<br>pictures: unclear | Class names were never published (ids 1-32). The original labels are pickled NumPy files: do not unpickle files you do not trust. |
| [PID2Graph](https://zenodo.org/records/14803338) | P&IDs annotated as graphs (symbols are boxed nodes, lines are edges): 12 real P&IDs from the OPEN100 nuclear plant design, 250 synthetic ones, and graph re-annotations of the 500 Digitize-PID sheets | 262 drawings (12 real + 250 synthetic), part of a 9.3 GB deposit | CC BY-SA 4.0 | commercial: yes<br>pictures: yes | Coarse classes (valve, pump, tank, instrumentation). Share-alike. The record states no licence for the OPEN100 drawings themselves. |
| [PID_dataset (Arizona State University, Zenodo 8028570)](https://zenodo.org/records/8028570) | Real P&ID sheets from industry and the web with symbol boxes, plus tiles and few-shot symbol crops with numeric class ids | 92 sheets (+765 tiles and 3,713 crops; a small part of a 6.69 GB archive) | CC BY 4.0 | commercial: yes<br>pictures: yes | The boxes say only 'Symbol'; class names are not shipped. The copyright of the drawings may sit with their designers. |
| [PID Smart Reader (Roboflow Universe; Hugging Face mirror)](https://huggingface.co/datasets/DanielCerda/pid-object-detection) | Tiles cut from 68 real mining-plant P&IDs (Spanish text) with COCO boxes for 5 valve and pump classes | 152 tiles | CC BY 4.0 (the uploader's claim) | commercial: yes<br>pictures: yes | Small and narrow. The licence is the uploader's claim over real plant drawings. |
| [SiED: Symbols in Engineering Drawings (RGU Aberdeen)](https://github.com/heyad/Eng_Diagrams) | Cropped 100x100 symbols from real oil and gas P&IDs, in 39 classes | 2,432 symbol crops, no full drawings | None stated in the repository | commercial: unclear<br>pictures: unclear | No full drawings. Very imbalanced: 392 sensors down to 1 barred tee. |
| [BlueprintSymVL](https://zenodo.org/records/17250377) | Tiles from synthetic Digitize-PID sheets (clean and occluded), each with a count question, plus one example image per symbol class | 200 tiles (+15 example images) | CC BY 4.0 | commercial: yes<br>pictures: yes | Synthetic, 5 classes, counts not boxes. |

### Circuit diagrams (4)

Electronics more than building services. Listed because the task is the same: find and name
symbols on a line drawing.

| Source | What it holds | Count | Licence | Use | Trap |
|---|---|---|---|---|---|
| [CGHD: handwritten circuit diagram images](https://zenodo.org/records/17469897) | Hand-drawn circuit diagrams from 34 drafters with symbol boxes (61 classes), text, rotation, polygons, segmentation maps and netlists (248,884 boxes) | 1,968 of 4,181 images (20 of 34 drafters); every annotation | CC BY 4.0 on Zenodo (a Hugging Face mirror card says CC BY 3.0) | commercial: yes<br>pictures: yes | Hand-drawn electronics, not building services. No legends. |
| [CI2N datasets (Image2Net)](https://github.com/LAD021/ci2n_datasets) | Analog-circuit figures from textbooks and papers with 45,257 device boxes (31 classes), crossing and jumper boxes, orientation crops and netlists | 2,269 circuit figures (15,800 image files, mostly orientation crops) | Apache-2.0 | commercial: yes<br>pictures: yes | Electronics, not building services. The original figures' own licences also apply. |
| [Digitize-HCD](https://data.mendeley.com/datasets/rngcz5wtv8/2) | Hand-drawn circuit scans (600 dpi) by 150+ volunteers, with 18,600 component boxes in 17 classes and transcribed text labels | 1,277 scans (the port-location part was skipped) | CC BY 4.0 | commercial: yes<br>pictures: yes | Electronics. No legends. |
| [SESYD electrical diagrams](http://mathieu.delalandre.free.fr/projects/sesyd/symbols/diagrams.html) | Synthetic schematics (10 sets of 100) with boxes for 21 symbol classes, plus the 21 symbol models | 1,000 diagrams | None stated | commercial: unclear<br>pictures: unclear | Synthetic. The sets hold make.bat files: do not run them. |

## Government standard designs and details (5)

Reusable building designs and detail libraries. Real drawings, no labels. The US federal sets are the
best openly reusable source of full multi-trade sheets with proper legend sheets.

| Source | What it holds | Drawing pages (of all) | Legend pages | Licence | Use | Trap |
|---|---|---:|---:|---|---|---|
| [US Air Force / DoD / NAVFAC standard designs (WBDG)](https://www.wbdg.org/) | Standard design sets: fire stations, a dormitory, hangars, fitness centres, security forces, kennels, magazines; legend sheets for every discipline | 1,065 (1,347) | 320 | US federal government works, public domain in the US (my reading of 17 USC 105); some sheets carry distribution statements | commercial: yes<br>pictures: yes | Partial: not every design was taken. Read the distribution statement on a sheet before sharing it. 455 pages have no text layer. |
| [USACE Centers of Standardization: Army standard designs](https://mrsi.erdc.dren.mil/content/cos/) | Reusable standard building designs (current editions) plus about 83 standalone Access Control Point sheets; architectural-heavy, all building disciplines | 511 (694) | 136 | US federal government work, public domain in the US (my reading of 17 USC 105; no licence text on the listing) | commercial: yes<br>pictures: yes | Partial: current editions only. |
| [VA Standard Details PG-18-4 (PDF, legacy WBDG copy)](https://www.wbdg.org/FFC/VA/VACAD/) | US Veterans Affairs standard details, one combined PDF per CSI division: fire suppression, plumbing, HVAC, electrical, communications, fire alarm, site and utilities | 419 (423) | 77 | US federal government work, public domain in the US (my reading of 17 USC 105; no licence text on the listing) | commercial: yes<br>pictures: yes | Details, not plans. Almost half the pages have no text layer. A legacy copy: the current VA library needs an account. |
| [LANL Engineering Standards: symbol charts and standard drawings (PDF)](https://engstandards.lanl.gov/) | Los Alamos National Laboratory per-trade symbol charts (legend sheets) plus standard drawings and details | 271 (272) | 16 | LANL notice: the public may copy and use the information free of charge if the notice and any statement of authorship are kept on all copies; commercial use is not addressed | commercial: unclear<br>pictures: yes | Many charts have no text layer, so a text search finds few legend pages. |
| [University of Kentucky facilities design standards](https://facilities.uky.edu/planning-design-construction/capital-projects/design-standards) | One PDF per detail drawing, named by CSI division: electrical, fire alarm, civil, mechanical | 118 (174) | 9 | No terms found | commercial: unclear<br>pictures: unclear | Few legends. |

## Civil, road, water and utility standard drawings (16)

Standard drawings from road authorities and water and power utilities. Real drawings, no labels.
Legend sheets exist but are a small share of the pages.

| Source | What it holds | Drawing pages (of all) | Legend pages | Licence | Use | Trap |
|---|---|---:|---:|---|---|---|
| [Auckland Transport engineering design standards and standard details](https://at.govt.nz/about-us/manuals-guidelines/engineering-design-standards) | Roads and stormwater, plus street-lighting and traffic-signal electrical; includes the old council standards (Waitakere, Manukau) | 2,283 (4,063) | 91 | Auckland Transport copyright; free to reproduce if accurate, not misleading, and the source is acknowledged | commercial: unclear<br>pictures: yes | Legend sheets are sparse for the size. |
| [Illinois DOT let-contract plan sets (April 2026 letting)](https://apps.dot.illinois.gov/eplan/desenv/) | A sample of 14 real highway, bridge, signal and lighting contracts | 941 (941) | 152 | None stated; copyright may sit with the agency or its design consultants | commercial: unclear<br>pictures: unclear | A sample: the archive holds 184 lettings back to 2005. About 30% of pages have no text layer. |
| [Florida DOT Standard Plans FY 2026-27](https://www.fdot.gov/design/standardplans/current) | One eBook of every index: drainage, roadway, lighting, signals, structures | 780 (780) | 128 | Only a copyright line on the web policies page; no reuse grant or prohibition | commercial: unclear<br>pictures: unclear | Road domain. |
| [Denver Water Capital Projects Construction Standards, 5th edition, volume 3](https://www.denverwater.org/contractors/construction-information/design-standards/capital-projects-construction-standards) | Standard details for a water utility: civil, mechanical, electrical, instrumentation | 665 (691) | 34 | (c) Denver Water, all rights reserved | commercial: no<br>pictures: no | Research only. Volumes 1-2 (text) not taken. |
| [Brisbane City Council Standard Drawings (BSD series)](https://www.brisbane.qld.gov.au/building-and-planning/supporting-documents-and-online-tools/planning-guidelines/brisbane-standard-drawings) | Every BSD series as one PDF per series: general, traffic signals, stormwater, electrical facilities, landscape | 622 (622) | 9 | CC BY 4.0 for council material (insignia and items marked otherwise excluded); keep the copyright notices | commercial: yes<br>pictures: yes | Mostly civil details; few legend pages. BSD-1002 holds two clean symbol sheets. |
| [Caltrans 2025 Standard Plans](https://dot.ca.gov/programs/design/2025-ccs-standard-plans-and-standard-specifications) | One 638-page book: roads, structures, drainage, electrical (signals, lighting) | 615 (638) | 150 | Public domain unless marked (Caltrans conditions of use); third-party items excluded | commercial: yes<br>pictures: yes | Roads and structures, not buildings. Dedicated legend sheets A10A-A10H. |
| [North Carolina DOT highway letting plans (2024-2025 lettings)](https://xfer.services.ncdot.gov/dsplan/) | 10 projects split by discipline: roadway, traffic, lighting, signals, utilities, structures | 474 (474) | 132 | None stated; copyright may sit with the agency or its design consultants | commercial: unclear<br>pictures: unclear | A sample of a much larger open archive (2004-2026). About one sheet in three has a legend. Discipline comes from the agency's volume code, so it is reliable here. |
| [Water Corporation design-standard drawings, Western Australia](https://www.watercorporation.com.au/About-us/Suppliers-and-contractors/Resources/Design-standards) | Mechanical, electrical, sewer and water standard drawings | 473 (479) | 0 | (c) Water Corporation; no licence sentence found; the page says use without written permission is at the user's risk | commercial: unclear<br>pictures: unclear | Almost no text layer, so a text search finds no legends. |
| [Illinois DOT Highway Standards, revision 230](https://idot.illinois.gov/doing-business/industry-marketplace/construction-services/highway-standards-and-district-specific-details.html) | The complete book; electrical (signals, lighting) and drainage standards included | 408 (432) | 40 | None stated | commercial: unclear<br>pictures: unclear | Standard 000001 is the legend sheet. |
| [SEQ Water Supply and Sewerage Design and Construction Code, Queensland](https://www.seqcode.com.au/) | Standard drawings shared by five water providers, with one shared general legend sheet; pump-station mechanical and electrical sheets | 392 (392) | 52 | All rights reserved; no reproduction or resale without written permission | commercial: no<br>pictures: no | Research only. |
| [Hong Kong Highways Department standard drawings](https://www.hyd.gov.hk/en/technical_references/standard_drawings/hyd_standard_drawings/index.html) | Road and street furniture, drainage, landscape hard works | 385 (385) | 7 | Government copyright; free to reproduce for personal or internal use, not for resale or commercial distribution; acknowledge the source | commercial: no<br>pictures: no | Legends rare; about 40% of pages have no text layer. |
| [Seattle Public Utilities standard drawings and 2026 Standard Plans](https://www.seattle.gov/utilities/construction-resources/standards-and-guidelines/design-standards-and-guidelines) | An electrical symbols legend with standard electrical drawings, an example I&C / SCADA set that uses those symbols, and the Standard Plans | 351 (369) | 57 | None stated | commercial: unclear<br>pictures: unclear | The text chapters and CAD archives were not taken. |
| [Hong Kong Drainage Services Department standard drawings](https://www.dsd.gov.hk/EN/Technical_Documents/Standard_Drawings/index.html) | Manholes, gullies, sewers, stormwater | 227 (229) | 4 | Government copyright; free to reproduce for personal or internal use, not for resale or commercial distribution; acknowledge the source | commercial: no<br>pictures: no | Legends rare; half the pages have no text layer. |
| [Washington State DOT Standard Plans, J and K series](https://wsdot.wa.gov/engineering-standards/all-manuals-and-standards/standard-plans) | Electrical, signals, ITS and lighting (J) and temporary traffic control (K) | 176 (176) | 15 | No copyright claim found; an 'as is' disclaimer only | commercial: unclear<br>pictures: unclear | A subset by design. No global symbols sheet; legends sit inside the sheets. |
| [Hunter Water standard drawings, NSW](https://www.hunterwater.com.au/building-and-developing/drawings-plans-and-specifications/standard-drawings) | Sewage pump stations, pressure sewer, stormwater | 83 (83) | 0 | Free to copy, distribute and display for any purpose with the notice '(c) Hunter Water Corporation'; written permission needed to modify, to charge for access, or to use in advertising or a product for sale | commercial: unclear<br>pictures: yes | No text layer on any page, so a text search finds no legends. Pictures must be unmodified and carry the notice. |
| [TasNetworks standard construction drawings: underground system, Tasmania](https://www.tasnetworks.com.au/) | Underground electrical distribution: cables, pits, substations | 40 (41) | 0 | No terms read | commercial: unclear<br>pictures: unclear | No legend sheet at all. |

## School, civic and public-building project sets

Real tender, bid and approval sets posted openly by councils, school authorities, universities and
housing authorities. These are the closest thing to everyday production drawings: every trade, title
blocks, legends, schedules, revision clouds.

The same terms apply to every row in the two tables below, so they are stated once:

- **No labels.**
- **Licence: none stated with the files.** A public body posted them, but the copyright usually
  sits with the designers. Both flags are `unclear` for every row: fine to read and test on, not
  safe to redistribute or to show pictures from without asking.
- **Disciplines guessed** comes from sheet numbers, file names and title-block words. It is a
  script's guess, and pages it could not place are left out of the cell. "Hydraulic" is the
  Australian word for plumbing; the script uses it for every country.
- Links to bid documents rot fast. A link here worked on the download date and may not work now.

### Australia (11)

The New South Wales school authority posts trade-split drawings for its projects openly. Many more
projects exist there than the seven listed.

| Source | What it holds | Drawing pages (of all) | Legend pages | Disciplines guessed | Note |
|---|---|---:|---:|---|---|
| [Newcastle High School redevelopment, NSW](https://www.schoolinfrastructure.nsw.gov.au/content/dam/infrastructure/projects/n/newcastle-education-campus/2025/august/A2_Newcastle_HS_LandscapeDrawings.pdf) | Landscape, civil, hydraulic and structural drawings (2024-25) | 151 (151) | 63 | structural 86, civil 26, landscape 23 | Biggest Australian building set here. Link is the first of 4 PDFs. |
| [Sorell Memorial Hall extension, Tasmania](https://sorell.tas.gov.au/wp-content/uploads/2025/01/C-24-B-002-Sorell-Memorial-Hall-Extension-Full-Tender-Package.pdf) | Full tender package C-24-B-002 (2025): contract documents plus drawings | 81 (181) | 19 | architectural 24, civil 17, structural 6 | Includes an electrical legend sheet. |
| [Northmead Public School upgrade, NSW](https://www.schoolinfrastructure.nsw.gov.au/projects/n/northmead-public-school-upgrade) | REF stage (June 2025): architectural, civil, electrical / mechanical and hydraulic packages | 63 (100) | 20 | hydraulic 23, architectural 8, structural 3 | Services drawings sit as appendices inside reports, so some pages are text. |
| [Dundas Public School upgrade, NSW](https://www.schoolinfrastructure.nsw.gov.au/projects/d/dundas-public-school-upgrade) | REF stage (May 2025): architectural, structural, civil, electrical, mechanical, fire and hydraulic packages | 42 (54) | 17 | hydraulic 25, electrical 9, mechanical 4 | Schematic stage, not construction documents. |
| [Muswellbrook Shire Council depot, NSW](https://www.muswellbrook.nsw.gov.au/wp-content/uploads/2025/05/DA-2025-26-Hydraulic-Concept-Design-Drawings.pdf) | Hydraulic and electrical concept design (DA 2025/26) | 16 (16) | 2 | hydraulic 16 | The discipline guess read every sheet as hydraulic. Link is the first of 2 PDFs. |
| [Meadowbank Education and Employment Precinct, NSW](https://www.schoolinfrastructure.nsw.gov.au/content/dam/infrastructure/projects/m/meadowbank-education-precinct/august-updates-2020/sdd/A2_MEEP_ApprovedPlans_CC1-A.pdf) | Approved plans CC1-A (2020), architectural | 15 (15) | 13 | architectural 15 |  |
| [Edward Millen Park, Town of Victoria Park, WA](https://www.victoriapark.wa.gov.au/council-meetings/ordinary-council-meeting/ordinary-council-meeting-15-august-2023/958/documents/13.5.2%20attachment%202%20-%20edward%20millen%20park%20-%20architecture%20dd%20june%2023.pdf) | Design development drawings (June 2023) | 13 (13) | 11 | structural 3, architectural 3, civil 2 |  |
| [Budawang School, NSW](https://www.schoolinfrastructure.nsw.gov.au/content/dam/infrastructure/projects/b/budawang-ssp/2024/july/A2_Stamped_Plans_BudawangSchool_Modification_1_June_2024.pdf) | Stamped plans, modification 1 (June 2024): architectural and landscape | 12 (12) | 8 | architectural 6, landscape 3, civil 1 |  |
| [Nglalara Public School, Epping, NSW](https://www.schoolinfrastructure.nsw.gov.au/content/dam/infrastructure/projects/n/nglalara_public_school_new-primary-school-in-epping/nov-2021/Condition_A2_-_Architectural_Drawings.pdf) | Architectural drawings for a new primary school (Nov 2021) | 12 (12) | 7 | architectural 3, landscape 2 |  |
| [Tumbulgum Public School, NSW](https://www.schoolinfrastructure.nsw.gov.au/content/dam/infrastructure/projects/t/tumbulgum-public-school/2024/october/ssd-docs/REF_TumbulgumPS_AppendixK_StructuralPlans.pdf) | REF Appendix K: structural plans (2024) | 11 (11) | 5 | structural 4, landscape 1, fire 1 |  |
| [Boronia Park pavilion and storage, Hunters Hill Council, NSW](https://www.huntershill.nsw.gov.au/files/assets/public/v/1/council/news-and-media/storage-shed-and-access/03.-office-and-storage_hydraulic-drawings.pdf) | Hydraulic (plumbing) drawings | 8 (8) | 2 | hydraulic 8 |  |

### United States, Canada, Ireland (44)

| Source | What it holds | Drawing pages (of all) | Legend pages | Disciplines guessed | Note |
|---|---|---:|---:|---|---|
| [Fire Station 6 and Fire Training Center, City of Hayward, California](https://www.hayward-ca.gov/sites/default/files/documents/20191004-HWFT-Volume-1-Bid-Set.pdf) | Full bid set in 8 volumes (Oct 2019), every trade | 1,079 (3,704) | 274 | structural 181, fire 180, electrical 151 | The richest building set here: legend headings on fire, structural, hydraulic, architectural, civil and electrical sheets. Most pages are the project manual. Link is volume 1 of 8 (same name with the volume number changed). |
| [Stratford High School, Prince Edward Island](https://www.princeedwardisland.ca/en/tender/peig-dti-535-18056-1) | Trade package 2, drawing sets A-C (May 2026): a new high school, multi-trade | 256 (256) | 36 | architectural 85, mechanical 58, electrical 55 |  |
| [Wastewater treatment plant administration building, City of Wenatchee, Washington](https://omwbe.wa.gov/bid-opportunities/wenatchee-wwtp-administration-building) | Bid drawings, mechanical-heavy | 167 (167) | 42 | mechanical 87, hydraulic 15, civil 13 | Project identity confirmed only by the title of the bid page. |
| [McMahon Wintonbury Library, Town of Bloomfield, Connecticut](https://www.bloomfieldct.gov/DocumentCenter/View/1000/McMahon-100-Construction-Documents-Drawings-PDF) | 100% construction documents, full multi-trade set | 122 (122) | 34 | architectural 37, landscape 21, electrical 21 |  |
| [Public Library expansion, City of Unalaska, Alaska](https://www.ci.unalaska.ak.us/sites/default/files/fileattachments/Public%20Works/page/9872/21_1001_unalaska_library_cd_biddrawings.pdf) | 100% construction-document bid set (Oct 2021), one combined multi-trade set | 94 (94) | 23 | architectural 32, mechanical 19, structural 16 |  |
| [AirCount demo repository (GitHub)](https://github.com/ThatParticularPencil/AirCount) | 4 real MEP sets: NICoE Eglin AFB mechanical, QCC mechanical / plumbing / fire, a Monterey Park MEPF bid set, a duplex HVAC plan | 62 (89) | not scanned | mechanical, plumbing, fire | A third party's repository with no licence; the drawings belong to their designers. Sheet M0.1 is a full HVAC legend. The rest of the files are 2 spec PDFs and PNG crops of the same sheets. The author's symbol labels are not in the repository (account needed elsewhere). |
| [Haverford Township Free Library, Pennsylvania](https://haverfordtownship.org/Document_Library/B&P/Haverford_Township_Free_library_Reno_&_Expansion_Project_Aden4.pdf) | Renovation and expansion, bid documents addendum 4 | 60 (191) | 6 | mechanical 7, structural 6, architectural 4 |  |
| [Virtual Service Center, City of Kirkland, Washington](https://www.kirklandwa.gov/files/sharedassets/public/finance-and-administration/business-opportunities/ifb-49-22-pw-kirkland-virtual-service-center_bid-drawings_vol-1-of-2-3-2.pdf) | Bid drawings, volume 1 of 2 | 60 (60) | 13 | architectural 30, structural 14, electrical 5 |  |
| [Bid plans posted by Washington OMWBE](https://omwbe.wa.gov/sites/default/files/bids/Plans.pdf) | A multi-trade building set | 49 (49) | 12 | electrical 13, general 12, structural 7 | Project not identified by name. |
| [Restroom renovations phase 3, SUNY Purchase College, New York](https://www.purchase.edu/live/files/4710-su-022723-2-bid-set-drawings) | Bid set (Feb 2023) | 46 (46) | 12 | architectural 18, electrical 12, hydraulic 10 | Electrical legends on most electrical sheets. |
| [City Hall renovation, City of Moore, Oklahoma](https://cityofmoore.com/document/90001048) | Drawings | 40 (40) | 27 | architectural 34, general 5 | Architectural legends on most sheets. |
| [Larimer gym-auditorium, Urban Redevelopment Authority of Pittsburgh, Pennsylvania](https://www.ura.org/media/W1siZiIsIjIwMjMvMDgvMTEvNmlzY2lqcmRrdF9EUkFXSU5HU19MYXJpbWVyX0dZTV9BVURfT2NjdXBhbmN5X1BFUk1JVF9TRVRfN18yMV8yMy5wZGYiXV0/DRAWINGS_Larimer_GYM-AUD_Occupancy_PERMIT%20SET_7-21-23.pdf) | Occupancy permit set (July 2023) | 30 (30) | 4 | hydraulic 10, mechanical 7, architectural 6 |  |
| [Hale Property, Hamblen County, Tennessee](https://www.hamblencountytn.gov/wp-content/uploads/delightful-downloads/2020/11/Hale-Property-Construction-Documents.pdf) | Construction documents (2020) | 29 (29) | 2 | electrical 10, civil 6, architectural 2 |  |
| [Fire Station 2, City of Humble, Texas](https://cityofhumbletx.gov/site/wp-content/uploads/2022/08/City-of-Humble-Fire-Station-2-Addendum-1.pdf) | Addendum 1 with drawings (Aug 2022) | 29 (82) | 8 | architectural 19, electrical 9 |  |
| [Fire Station 5, City of Longview, Texas](https://longviewtexas.gov/DocumentCenter/View/8731) | 100% bid set (June 2020) | 25 (25) | 2 | architectural 20, electrical 2, structural 1 |  |
| [UHAT (Utah), Attachment C](https://uhat.org/storage/Attachment-C-Special-Systems-Drawings-1.pdf) | Special systems drawings (electrical / fire) | 23 (24) | 4 | electrical 22, fire 1 | Publisher not identified beyond the site name. |
| [Dean McNamara Place housing, Cork County Council, Ireland](https://www.corkcoco.ie/sites/default/files/2024-02/02._drawing_pack_-_mechanical_and_electrical_dean_mcnamara_place.pdf) | Mechanical and electrical drawing pack (2024) | 22 (22) | 17 | architectural 20, structural 1 | Named M&E, but the discipline guess read the title blocks as architectural. |
| [Waterville Public Library, Maine](https://watervillelibrary.org/content/164199049722-0112_waterville-public-library_construction-&-bid-documents.pdf) | Construction and bid documents | 22 (22) | 10 | architectural 13, civil 8 |  |
| [15 Medical Park, University of South Carolina](https://sc.edu/purchasing/solicitations/documents/15012%20USC%2015%20Med%20Park%20Bid%20Set%2015_0925.pdf) | Bid set | 21 (21) | 6 | architectural 11, mechanical 3, hydraulic 3 |  |
| [Public health lab air-conditioning replacement, Imperial County, California](https://publicworks.imperialcounty.org/wp-content/uploads/2025/09/SR6983HTH-EXHIBIT-E-CONSTRUCTION-PLANS.pdf) | Construction plans (2025) | 20 (21) | 1 | electrical 6, structural 3 | Half the pages have no text layer. |
| [LeConte College math library renovation, University of South Carolina](https://sc.edu/purchasing/solicitations/documents/USC%20LeConte%20Bid%20Drawings.pdf) | Bid drawings | 19 (19) | 3 | architectural 10, general 3 |  |
| [Town Hall and Police, Town of Dewey Beach, Delaware](https://www.townofdeweybeach.gov/media/Bids/Town%20Hall/220242%20-%20New%20Dewey%20Beach%20Town%20Hall%20_%20Police%20Dept%20-%20Specification%20Manual%20-%20Conformed%20-%202025.01.20.pdf) | Conformed manual plus drawings (Jan 2025) | 16 (615) | 3 | architectural 1 | Mostly the spec manual. |
| [Hwy 14 Senior and Community Center, Santa Fe County, New Mexico](https://www.santafecountynm.gov/documents/solicitations/Hwy14SeniorCenter100SpecBookJan518mm.pdf) | Spec book plus drawings (Jan 2018) | 14 (558) | 7 | not guessed | Mostly the spec book. |
| [Columbia Hall elevator modernization (H27-6008), University of South Carolina](https://sc.edu/purchasing/solicitations/documents/H27-6008%20Columbia%20Hall%20Elevator%20Modernization%20Drawings.pdf) | Drawings | 13 (13) | 1 | mechanical 1, electrical 1 |  |
| [Sheriff's Office facility HEP-22-01, Union County, Oregon](https://unioncountyor.gov/wp-content/uploads/2024/11/HEP-22-01_Drawings.pdf) | Drawings (2024), mechanical and electrical | 12 (12) | 3 | mechanical 9, electrical 3 |  |
| [Santiam Women's Clinic renovation, City of Stayton, Oregon](https://www.staytonoregon.gov/page/open/6352/0/Site%20Plans) | Drawing set | 11 (11) | 10 | architectural 8, general 3 | Legend on almost every sheet. |
| [Building drawings (media/654), City of Victoria, British Columbia](https://www.victoria.ca/media/654) | Building drawings | 11 (15) | 1 | not guessed | Mostly no text layer. |
| [Lemon City Library renovation, Miami-Dade County, Florida](https://www.miamidade.gov/Apps/ISD/StratProc/ProcurementNAS/pdf_Files/MCC7360PlanRPQLCRENO23R1/LC-RENO-23R1-Vol_2.pdf) | Volume 2 | 10 (332) | 3 | architectural 1 | Mostly the spec manual. |
| [Square Butte, City of Sultan, Washington: plumbing](https://www.sultanwa.gov/DocumentCenter/View/7286/2024-10-28---Square-Butte---Plumb---Rev-1---SignedPDF) | Plumbing drawings | 10 (10) | 1 | hydraulic 10 | Pairs with the HVAC set. |
| [Bid drawings, King County Housing Authority, Washington](https://www.kcha.org/Portals/0/PDF/Business/RequestFiles/9ae97f92-162a-4e1e-aca7-4fb6d2643369.pdf) | Electrical sheets from one bid file | 9 (9) | 1 | electrical 9 |  |
| [Square Butte, City of Sultan, Washington: HVAC](https://www.sultanwa.gov/DocumentCenter/View/7268/3030_2024-07-02---Square-Butte---100__-CD---HVACPDF) | 100% construction documents, HVAC / mechanical (July 2024) | 9 (9) | 1 | mechanical 9 | Pairs with the plumbing set. |
| [MSL building interior renovation, University of Nevada, Las Vegas](https://www.unlv.edu/sites/default/files/page_files/182/Exhibit%20C2%20MSL%20Project%20Manual_0.pdf) | 100% construction documents (Oct 2017) | 9 (674) | 5 | mechanical 1, electrical 1 | Mostly the spec manual. |
| [Tamil Community Centre, City of Toronto, Ontario](https://www.toronto.ca/legdocs/mmis/2026/sc/comm/communicationfile-217177.pdf) | Architectural drawings | 8 (8) | 0 | landscape 1, architectural 1 | No legend found. |
| [Health department WIC renovation, Lauderdale County, Mississippi](https://www.lauderdalecounty.org/wp-content/uploads/2021/07/Plans-and-Drawings-for-WIC-Renovation.pdf) | Plans and drawings (2021) | 7 (7) | 7 | electrical 4, architectural 2, mechanical 1 | Every sheet has a legend. |
| [Kirkland Heights Apartments building 8, King County Housing Authority, Washington](https://www.kcha.org/Portals/0/PDF/Business/RequestFiles/b9642abc-d1c7-4062-9696-667ac579fbaf.pdf) | Bid documents | 6 (27) | 9 | not guessed |  |
| [Azalea Early Childhood Center, Oregon State University](https://bid.oregonstate.edu/opportunity/viewFile/48912/Plumbing-Azalea-House.pdf?1712705192) | Plumbing drawings (2024) | 6 (6) | 2 | hydraulic 6 |  |
| [HF Robinson administration building suite 221, Western Carolina University, North Carolina](https://www.wcu.edu/WebFiles/FM-HFR2ndFloorSuite221Reno-BidSet-ProjectManual.9.18.19.pdf) | Bid set | 6 (294) | 4 | mechanical 2, architectural 1 | Mostly the spec manual. |
| [Canadore College, Ontario](https://cdn.agilitycms.com/canadore-college/Electrical.pdf) | Electrical drawings with legend | 5 (5) | 2 | electrical 5 |  |
| [H27-D205-FW renovation, University of South Carolina](https://sc.edu/purchasing/solicitations/documents/H27-D205-FW%20Drawings.pdf) | Drawings | 5 (5) | 1 | mechanical 1 | 4 of 5 pages have no text layer. |
| [Council background file 118832, City of Toronto, Ontario](https://www.toronto.ca/legdocs/mmis/2018/cc/bgrd/backgroundfile-118832.pdf) | Building drawings (2018) | 3 (3) | 0 | architectural 3 | No legend found. |
| [WSIPC, Washington: Exhibit C](https://www.wsipc.org/asset/65d5172190ac5/Exhibit%20C%20-%20Electrical%20Drawings.pdf) | Electrical drawings | 3 (3) | 2 | electrical 3 |  |
| [Bay Mills Indian Community, Michigan](https://www.baymills.org/_files/ugd/869f65_8c4708340de948b4afe1ba7acedba83f.pdf) | Building plans | 2 (5) | 0 | not guessed | No legend found. |
| [Mechanical and electrical drawings (item 2.15), Cork County Council, Ireland](https://corkcoco.ie/sites/default/files/2024-11/2.15_mechanical_electrical_drawings.pdf) | Mechanical and electrical drawings (Nov 2024) | 2 (2) | 0 | architectural 1 | No legend found. |
| [Lehaunstown Lane housing, Dun Laoghaire-Rathdown County Council, Ireland](https://dlrcoco.citizenspace.com/housing/lehaunstown-lane-part-8/supporting_documents/803-electrical-services-layout-lehaunstown-lanepdf) | Electrical services layout, issued for tender | 1 (1) | 1 | civil 1 | One sheet, with its legend. |

## CAD sources (DWG, DXF, IFC)

Native CAD files. I ran a survey over the DWG and DXF files to see what each one really is; the
findings are in [`dwg_survey.md`](dwg_survey.md). In short: most CAD files on the open web are
single symbols and details, not plans.

### Symbol libraries (4)

One symbol per file, with a code or a meaningful name. These work as answer keys for symbol names
more than as drawings.

| Source | What it holds | Count | Licence | Use | Trap |
|---|---|---|---|---|---|
| [LANL CAD Standards Manual symbols](https://engstandards.lanl.gov/DM_symbols.shtml) | 722 symbols, one DWG per symbol, each with a code and a description (P&ID 199, fire 132, electrical 124, mechanical 80, plumbing 63, general 48, civil 35, welding 34, architectural 7), plus per-trade symbol-chart DWGs that act as legend sheets | 725 files (708 DWG, 17 PDF) | LANL notice: the public may copy and use the information free of charge if the notice and any statement of authorship are kept on all copies; commercial use is not addressed | commercial: unclear<br>pictures: yes | 27 of these DWGs came through my converter empty. At least 14 byte-identical files sit under different codes. |
| [CAD-Support-Files block library (GitHub)](https://github.com/lendres/CAD-Support-Files) | AutoCAD blocks named by meaning (smoke_detector_2, sprinkler_head, gate_valve, recpt_quad, card_reader): electrical 113, mechanical 120, architectural 62, landscaping 50, structural 5; plus two abbreviation-and-symbol legend sheets | 353 DWG | MIT | commercial: yes<br>pictures: yes | Very old DWG versions (R9 / R10) may break readers. Some files are sheet furniture (borders, title boxes), not symbols. |
| [LibreCAD parts library](https://github.com/LibreCAD/LibreCAD/tree/master/librecad/support/library) | Single-symbol files in category folders: electrical schematic symbols (switches, lamps, fuses, relays) and building-plan symbols (doors, architecture, air / water, vegetation) | 1,272 DXF | GPL-2.0 (the repository licence; the library has no separate licence file) | commercial: yes<br>pictures: yes | File names are codes (aw10, pe3), so only the folder is a usable label. IEC / GOST-style electrical. Some folders are not about buildings. Copyleft. |
| [DXF-library (GitHub)](https://github.com/uncreatednet/DXF-library) | 2D blocks with Brazilian naming: basins, WCs, appliances, office furniture | 486 of its 2,264 DXF (4 folders) | None: the repository has no licence file | commercial: unclear<br>pictures: unclear | No licence. |

### Drawings and models (10)

| Source | What it holds | Count | Licence | Use | Trap |
|---|---|---|---|---|---|
| [DoD fuel-system standard designs (WBDG)](https://legacy.wbdg.org/dod/non-cos-standards) | Hydrant fuelling, fuel tank, fuel pier and jet-fuel storage: full sets with civil, mechanical, electrical and fire sheets | 205 DWG from 4 of 9 archives (154 at the first count; 51 more were unpacked on 12 Oct 2026) | US federal government works, public domain in the US (my reading); hosted with the note 'for reference only' | commercial: yes<br>pictures: yes | Partial: 4 of 9 archives. The largest group of real plans among the CAD sources. |
| [Former Stag Brewery, Mortlake: public consultation drawings (London Datastore)](https://data.london.gov.uk/dataset/former-stag-brewery-public-consultation-documents-23j7j) | Planning drawings: masterplan, plans per level, elevations, sections | 34 DWG | None on the dataset record; copyright likely sits with the applicant's architects | commercial: unclear<br>pictures: unclear | Few services symbols. The dataset's 565 PDFs were not taken. |
| [Autodesk AutoCAD and AutoCAD LT sample files](https://www.autodesk.com/autocad-samples) | Floor plans, elevations, a civil site, a pumping station, mechanical parts, a block-and-table demo | 32 DWG | None stated on the sample pages; the Autodesk website terms of use apply | commercial: unclear<br>pictures: unclear | Several files are render or lineweight demos with no symbols. |
| [Schependomlaan dataset (TU Eindhoven)](https://github.com/openBIMstandards/Archive-DataSetSchependomlaan) | Dutch MEP installer drawings per storey (sewer, ventilation, rainwater; water, gas, heating; structural openings) plus the design model | 19 files (17 DWG, 1 IFC, 1 PDF) | CC BY 4.0, '(C) original owners'; my notes record that the owners permitted scientific and academic use | commercial: unclear<br>pictures: yes | Everything sits on one layer with blocks named COMPLEXOBJECT_n, so nothing can be counted by name. Only the DWGs and the design model were taken. The repository is archived and points to a newer home. |
| [LANL standard details and example drawings (DWG)](https://engstandards.lanl.gov/Dwgs_Details.shtml) | Standard detail sheets, each DWG with a matching PDF plot of the same sheet: electrical, civil, mechanical, plumbing, architectural, structural, instrumentation | 236 DWG | LANL notice: the public may copy and use the information free of charge if the notice and any statement of authorship are kept on all copies; commercial use is not addressed | commercial: unclear<br>pictures: yes | Details, not plans. |
| [VA Standard Details PG-18-4 (DWG)](https://www.cfm.va.gov/til/sDetail.asp) | US Veterans Affairs standard details numbered by MasterFormat section, plus title blocks and sheet templates | 223 DWG | US federal government work, public domain in the US (my reading of 17 USC 105; no licence text on the listing) | commercial: yes<br>pictures: yes | Account needed for the current library; this count is of copies of the older open edition. The HVAC (Div 23) and utilities (Div 33) parts are missing. Details, not plans. |
| [NAVFAC CAD (WBDG)](https://legacy.wbdg.org/navy/cad) | Electrical detail drawings for ordnance magazines (lightning protection, grounding) plus AutoCAD templates | 20 DWG from 2 of 8 archives | US federal government work, public domain in the US (my reading of 17 USC 105; no licence text on the listing) | commercial: yes<br>pictures: yes | Small. |
| [Common BIM Files: Medical Clinic (NIBS / buildingSMART alliance)](https://legacy.wbdg.org/bim/cobie/common-bim-files) | IFC 2x3 models: architecture, MEP, electrical, plumbing, HVAC | 9 IFC models | None on the page; the site footer carries a (c) National Institute of Building Sciences line | commercial: unclear<br>pictures: unclear | Models, not drawings: no sheets and no legends. IFC models only; the matching drawing PDFs were not obtained. |
| [Common BIM Files: Duplex Apartment (NIBS / buildingSMART alliance)](https://legacy.wbdg.org/bim/cobie/common-bim-files) | IFC 2x3 models: architecture, MEP, electrical, plumbing, rooms | 7 IFC models | None on the page; the site footer carries a (c) National Institute of Building Sciences line | commercial: unclear<br>pictures: unclear | Models, not drawings: no sheets and no legends. IFC models only; the matching drawing PDFs were not obtained. |
| [Common BIM Files: Office Building (NIBS / buildingSMART alliance)](https://legacy.wbdg.org/bim/cobie/common-bim-files) | IFC 2x3 models (1,456 MEP terminals, 870 electrical terminals) | 7 IFC models | None on the page; the site footer carries a (c) National Institute of Building Sciences line | commercial: unclear<br>pictures: unclear | Models, not drawings: no sheets and no legends. IFC models only; the matching drawing PDFs were not obtained. |

## Account, form or request needed (no counts)

These look useful but sit behind an account, a form or a request, so they have no row above and no
count. The descriptions are the publishers' own claims.

| Source | What it is said to hold | Access |
|---|---|---|
| [ArchCAD-400K](https://huggingface.co/datasets/jackluoluo/ArchCAD) | 413k chunks from 5,538 real standardised CAD drawings with line-level labels; CC BY-NC 4.0 | account and approval form |
| [DELP / SkeySpot](https://github.com/HAIx-Lab/SkeySpot) | 45 real UK electrical layout plans, 2,450 boxes, 34 "service key" classes (the legend's symbols) | request to the authors |
| [BRIDGE](https://research.iitj.ac.in/publication/bridge-building-plan-repository-for-image-description-generation) | About 13k real floor-plan images with 16 interior-symbol classes | request to the authors |
| [LIFULL HOME'S floor plans](https://www.nii.ac.jp/dsc/idr/en/lifull/) | 5M Japanese real-estate floor plans; about 870 were annotated by the Raster-to-Vector project | application form |
| [Roboflow Universe](https://universe.roboflow.com/) | Hundreds of small community-labelled floor-plan, P&ID, HVAC and electrical symbol sets; quality and licences vary | account |
| [Kaggle floor-plan sets](https://www.kaggle.com/datasets?search=floor+plan) | Mirrors and small labelled sets | account |
| [SLED single-line electrical drawings](https://khub.utp.edu.my/scholars/19046/) | 3,078 symbol instances from real single-line diagrams | request to the authors |
| [HVAC diagrams with legends (ECML PKDD 2025)](https://publica.fraunhofer.de/handle/publica/499083) | Real HVAC schematics with legends, the data behind a legend-based symbol recognition paper | not released; request |
| [Hydraulic symbols](https://huggingface.co/datasets/ronakpurohitme/hydraulic-symbols) | 1K-10K fluid-power symbol images; Apache-2.0 per its card | account and approval |
| [OPEN100 P&ID package](https://www.open-100.com/engineering) | The full sheet set behind the 12 real P&IDs in PID2Graph | request |
| [USACE CAD/BIM Technology Center](https://cadbimcenter.erdc.dren.mil/cad/) | The US A/E/C CAD Standard: symbol block libraries per CSI division and the A/E/C Symbols Guide | download form |
| [VA Technical Information Library](https://vatilms.va.gov/vatilms/reports/PG-18-4) | The current VA standard details per trade | account |
| [CAD Forum block catalogue](https://www.cadforum.cz/catalog_en/?q=legend) | User-contributed DWG legend sheets built from blocks | account |
| [Draftsperson.net CAD blocks](https://blocks.draftsperson.net/) | 2,056 DWG blocks in Australian practice, including hydraulic and survey legend sheets; its licence page says free for personal, educational and commercial use | no bulk download; ask the owner |
| [SAM.gov contract opportunities](https://open.gsa.gov/api/get-opportunities-public-api/) | US federal construction solicitations, which often attach full multi-trade drawing sets | account |
| [Washington State Parks bids](https://parks.wa.gov/contracts) | Multi-trade building sets for visitor centres | registration on a bid portal |
| [New York State OGS](https://ogs.ny.gov/design-construction) | State building rehabilitation sets | registration on a bid portal |
| [TxDOT Plans Online](https://www.txdot.gov/business/letting-bids/plans-online.html) | Full highway plan sets with legend sheets | click-through licence agreement |

Some public pages also refused scripted download when I tried (October 2026), so they are not
counted here either: the Library of Congress HABS / HAER / HALS drawings, most Australian state road
authorities' standard drawings (Queensland, South Australia, Tasmania, Victoria, ACT, Northern
Territory, Transport for NSW), Christchurch City Council, Hampshire County Council, the US Forest
Service drawing library and the Los Angeles Bureau of Engineering standard plans. The national
Australian water and sewer codes are paid.

## What I learned

**Labelled sets have no legends, and drawings with legends have no labels.** Of the 116 sources, 68
have legends and 32 are labelled, and the overlap is close to empty.

- WAFFLE is the only set here that links legend entries to places on real plans: 931 plans with
  keyed legends, 6,836 keyed features. The links are the authors' machine-made labels, not human
  ground truth, and the plans are historic buildings, not services drawings.
- The nearest "give one example, find the rest" setups are small or synthetic: FPLAN-POLY (38 query
  symbols on 42 plans), BlueprintSymVL (one example image per class, 5 classes), and the SESYD /
  SFPI families (closed libraries of 16 or 21 symbols).
- The closest thing to a legend with an answer key is a CAD symbol chart whose codes match
  per-symbol files: the LANL CAD manual has 722 coded symbols with descriptions.
- So anyone who wants to test "read the legend, then find its symbols on the plan" on real services
  drawings still has to label the plans.

**Most open CAD files are not plans.** Of 3,710 DWG and DXF files from 13 sources, 2,672 are a
single symbol or part, 529 are standard details and 185 are symbol libraries. Only 260 are plans or
diagrams. Sprinkler symbols are placed in just 2 files. See [`dwg_survey.md`](dwg_survey.md).

**"Pages" is not "drawing sheets".** A bid PDF is often a specification manual with a few drawings
at the back: 16 drawing pages of 615 (Dewey Beach), 14 of 558 (Santa Fe County), 9 of 674 (UNLV).
The opposite also happens: Hayward's 8 volumes hold 1,079 drawing pages, 274 of them with a legend
heading, which makes it the richest single building set here.

**Scans hide their legends.** The legend count comes from the text layer. Hunter Water has no text
layer on any of its 83 pages, so it shows 0 legend pages. That is a limit of the count, not a fact
about the drawings.

**Read the labels before trusting the class list.**

- FloorPlanCAD is crops, not whole sheets, and its class names come from third-party code.
- Digitize-PID never published its class names: the 32 symbols are ids 1 to 32.
- CVC-FP declares furniture classes but draws only 7 classes.
- The Mendeley facade set has exactly 8 doors, 8 labels and 1 stair on every plan.
- AECV-Bench gives counts, not positions.
- In PID_dataset every box is just "Symbol".

![Two segmented bars over the 109 listed sources: commercial use yes 18, no 8, unclear 83; showing a sheet yes 26, no 4, unclear 79](docs/licence_picture.png)
<sub>The two `Use` flags over the 109 sources in `sources.csv`. Only 18 say yes to both. The blue part is what is
clearly usable; the grey part is "ask first". It covers the 109 listed sources, not all 116 (hence 91 rather than
the 94 below), and it is one person's reading of the stated terms, not legal advice.</sub>

**Most of it is not free to reuse.** In my notes, 94 of the 116 sources do not allow commercial use
or do not say, and 89 do not allow redistribution or do not say. The project sets carry no licence
at all. The well-known floor-plan sets are non-commercial (FloorPlanCAD, CubiCasa5K, CVC-FP,
FPLAN-POLY), so a model trained on them should be checked before it goes into paid work.

**Where pictures are safe to show.** Going by the stated terms:

- US federal standard designs (USACE Centers of Standardization, the WBDG sets, VA details). Check
  each sheet for a distribution statement first. The example pictures in my
  [drawing-sheet-regions](https://github.com/pipo-x/drawing-sheet-regions) repository come from
  these.
- Brisbane City Council standard drawings (CC BY 4.0, with attribution) and the Caltrans Standard
  Plans (public domain unless marked).
- With a condition: LANL (keep the notice), Hunter Water (unchanged, with the notice), Auckland
  Transport (accurate, with acknowledgement).
- Datasets under CC BY, CC BY-SA, Apache-2.0 or MIT: the Mendeley facade set, BlueprintSymVL, CGHD,
  Digitize-HCD, CI2N, PID2Graph, the CAD-Support-Files blocks.
- Not safe without asking: every project set, the Hong Kong standard drawings (personal or internal
  use only), Denver Water and the SEQ code (all rights reserved). The non-commercial datasets may
  be shown in non-commercial work with attribution, and nowhere else.

**Downloaded files are untrusted.** The SESYD archives ship `make.bat` files, and Digitize-PID's
original labels are pickled NumPy files. Nothing from any source was executed.

## Using the CSV

`sources.csv` has one row per source, UTF-8, comma-separated. Columns:

| Column | Meaning |
|---|---|
| `name`, `url` | The source and where it lives |
| `group` | The section above it belongs to |
| `country`, `region` | ISO country code and state or region, where the notes give one |
| `contains`, `disciplines`, `formats`, `real_or_synthetic` | What it holds |
| `sheets_or_files`, `count_unit`, `count_detail` | The count as a number, what was counted, and the full sentence |
| `downloaded`, `complete` | Download date, and `full` or `partial` |
| `legends`, `legend_pages` | `yes` / `some` / `no` / `unknown`, and the legend-heading page count for PDF sets |
| `labels` | What kind of annotation ships with it |
| `licence`, `licence_url` | The terms in a few words, and where they are stated |
| `commercial_use`, `reproduce_pictures` | `yes` / `no` / `unclear`, as defined above |
| `licence_checked` | The date I re-read the licence page myself; empty means the row repeats my download notes |
| `notes` | The trap |

For example, the labelled sets whose stated terms allow commercial use:

```bash
python3 -c "
import csv
for r in csv.DictReader(open('sources.csv', encoding='utf-8')):
    if r['group'].startswith('labelled') and r['commercial_use'] == 'yes':
        print(r['sheets_or_files'], r['count_unit'], '-', r['name'], '-', r['licence'])
"
```

The two charts on this page are drawn from the CSV alone; after editing a row, redraw them with
`python3 scripts/make_figures.py` (needs `matplotlib`). They are written to `docs/`.

## How the counts were made

- **Download.** Fetched by script on 11 and 12 October 2026 from openly downloadable files, one
  request at a time per site. Sources that need a login, a form, a payment or a request are listed
  above without a count.
- **Count.** Counted from the files on disk after download, never copied from a paper or a web
  page. Where my count differs from the source's own claim, the row gives mine and says what it
  counts (for example 2,269 circuit figures inside 15,800 image files).
- **Drawing pages.** A script marked each PDF page as a drawing or not. A page counts as a drawing
  if its long side is 15 inches or more, or it holds many vector paths with short text lines, or it
  is one large landscape scan. PDFs with no drawing page were dropped.
- **Legend pages.** A text-layer search for LEGEND, SYMBOL(S), ABBREVIATIONS or KEY on a line of
  six words or fewer. A mention inside a note ("see symbol legend on sheet E-001") does not count.
- **Disciplines.** Guessed from the sheet-number prefix, then the file name, then title-block words.
- **Partial sources.** Where only part of a source was taken (size, time, a slow host), `complete`
  is `partial` and the row says what was taken.
- **Licence.** Recorded from the source's page or licence file at download time. On 4 December 2026
  I re-read the licence pages behind 15 rows; those rows carry the date in `licence_checked`.

## What this does not check

- **The licence column is one person's reading, not legal advice.** I am not a lawyer. Read the
  terms yourself before you rely on a row.
- **The flags follow the stated terms.** They do not check that whoever stated a licence had the
  right to. A dataset can say CC BY 4.0 over drawings its uploader does not own.
- **"US federal work, public domain" is my reading**, not a statement on the sites. Sheets drawn by
  a contractor or carrying a distribution statement may differ.
- **Individual sheets were not checked for copyright or no-reproduction notices.** A sheet's own
  notice wins over anything in this table.
- **Links rot.** Each link worked on the download date. Only the re-read licence pages have been
  opened since. Bid and tender links are the first to die.
- **Counts are of what I downloaded, not of what the site holds**, and not of what it holds today.
- **Drawing-page and legend-page counts are a script's output.** Nobody checked them page by page.
  The legend count cannot see scanned pages.
- **Label quality was not measured.** The traps come from reading each set's files and
  documentation, not from scoring its labels.
- **Duplicates across sources were not removed.** AECV-Bench contains CVC-FP images, PID2Graph
  re-annotates the Digitize-PID sheets, and SFPI is built in the SESYD style.
- **It is not complete.** It is what two days of searching found, with a lean towards building
  services and Australian, US and Canadian public bodies.

## Limits and what is next

- The catalogue is a snapshot from October 2026. I will fix rows when someone reports a dead link or
  a changed licence.
- Real, labelled services plans with their legends are still missing from the open web. If you know
  a set that has both, please open an issue.
- Fire-services plans in CAD are nearly absent, and so are openly licensed production sets from
  outside the US.

## Licence

The catalogue text, `sources.csv`, the chart script and the two charts are under [CC BY 4.0](LICENSE). Every listed dataset keeps its
own terms: this licence covers my descriptions of them, not the datasets.

To add or correct a source, see [CONTRIBUTING.md](CONTRIBUTING.md).
