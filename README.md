# The Druid's Casebook — v2 alpha

Open Druids_Casebook_V2.html in a regular browser; it is a standalone file. For hosting, serve the files in casebook-build/ together (index.html is the entry point). No npm build or backend is required. Existing alpha v1 local-storage key is retained; if a different file origin is used, export your prior JSON progress from Journal and import it in v2. Back up progress before changing versions.

## Features
- Original approved nine-creature artwork, forest/moss/parchment/gold/amethyst/oak palette, existing six mastery divisions, sanctuary, relics, collection, journal and review queue.
- 3 new interactive workups (dog suspected glomerular protein loss, feline urethral obstruction, reptile nutritional secondary hyperparathyroidism); 4 original guided clinical encounters; 15 knowledge drills (13 new + 2 original). Daily workup rotates through the 3 new cases by local calendar date. Select Workup to choose any of them.
- 72 diagnostic catalog entries across core lab work, imaging, endocrine, chemistry add-ons, cytology and specialty testing. A catalog entry without an authored patient result is explicitly unavailable. Not all tests are appropriate for every species. Sample and method fields are indicative, not laboratory submission instructions.
- Illustrative laboratory reference intervals, numerical flags and bars; original SVG microhematocrit, generic rapid assay, blood-cell schematic, ECG strip and urine/blood gas visuals. Imaging reports are text with selected external teaching links; actual case-matched images are not yet assigned. Screenshots were used as workflow references, not embedded or copied.
- Searchable diagnoses and evidence debrief; points = correct diagnosis + each key ordered panel. Three stars require correct diagnosis and all key panels. Supportive/exclusion tests do not penalize. Evidence scoring measures test selection, not independent interpretation or clinical competency. Progress reuses v1 unique-question accounting.
- Learning hub with 9 topic courses and 13 short modules, diagnostic atlas with searchable catalog, links to prior drills and review.

## Medical and image references
Clinical content is simulated and requires veterinary review before publication. Example numeric intervals are illustrative, not validated clinical laboratory reference intervals. Clinical references include IRIS Proteinuria (https://www.iris-kidney.com/proteinuria), Cornell eClinpath (https://eclinpath.com/), Cornell reference intervals (https://eclinpath.com/test-basics/reference-intervals/) and Merck Veterinary Manual (https://www.merckvetmanual.com/). The screenshots informed the dog example and design; cat and reptile values/observations are fictional. No patient-specific imaging is fabricated. External reference links: canine thoracic radiograph, Ophélie TISSIER, CC BY-SA 4.0; canine erythrocyte micrograph, Montoya-Navarrete et al. 2022, DOI 10.3389/fvets.2022.998438, CC BY 4.0. Links open online; image files are not bundled. Actual clinical teaching imagery must be matched to cases and reviewed with appropriate rights before publication.

## Implementation
- data.js: original curriculum and cases
- art.js: approved original creature art
- workup-data.js: new catalog, patient panels, case evidence and modules
- app.js: prior state, progression, UI and review engine
- workup.js: diagnostic workflow, visual reports, course and atlas screens
- style.css: responsive woodland design

Prototype only: no accounts, cloud sync, actual laboratory turnaround, community discussion, complete curriculum, or live repository integration. Existing expanded external case bank has not been integrated. Tested mobile viewport using Chromium with simulated localStorage; full device/storage compatibility and clinical review remain outstanding.
