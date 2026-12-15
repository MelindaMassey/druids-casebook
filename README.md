# The Druid’s Casebook — Version 4 alpha

A woodland veterinary learning game focused on dogs, cats and exotic animals. This revision preserves the previous diagnostic workups, avian/exotic reference intervals, sanctuary, Tree of Mastery, relics, original approved companions and local progress.

## What's new
- Sad patient portraits selected by species during clinical encounters, happy on successful completion. Special hard/rare cases can be explicitly marked for griffin/unicorn artwork.
- Clickable Grove Guide card; independent of patient artwork. Fox and cat are starter companions. Lifetime XP unlocks rabbit (250), owl (750), bear (1,500), otter (3,000), dragon (6,000), griffin (12,000), unicorn (25,000). Selection persists, no XP is spent. Locked sprites are silhouettes.
- Diagnostic pattern library: 12 study categories; pattern cards, parameters, walkthroughs, illustrative numerical findings and interpretation practice. References link to Cornell eClinPath and other educational resources. Selected real CC BY teaching images are remotely hosted and attributed; remaining microscope icons and lab readouts are original schematics. Avian, exotic and small mammal atlas links are included.
- Breed Associations: searchable and paginated draft index based on the 2018 third edition of Gough, Thomas & O’Neill, *Breed Predispositions to Disease in Dogs and Cats*. 2,790 unique extracted breed–condition topics, 320 breed headings (including cross-references and aliases), and 679 disease-description headings. Filters by species and body system. Easy multiple-choice, hard typed recall and basic clinical-context exercises. Source citations and printed/PDF page locators. Five XP per first correct prompt; replay does not duplicate reward. Not all topics are proven risk associations, and all automated entries need review.

See DEPLOYMENT.md for installation, clinical and publication limits, and testing status. The previous live repository and case bank have not been modified.

## Files
- `index.html`, `style.css`, `app.js`, `art.js`: site, visual system, progress and companion assets
- `data.js`, `workup-data.js`, `workup.js`: existing curriculum and case engine
- `exotic-data.js`, `exotic-ui.js`, `exotic-reference.json`, `Casebook_Exotic_Reference_Intervals.csv`: species reference library
- `breed-data.js`, `pattern-data.js`, `v4-ui.js`: new study data and features
- `assets/companions/`: approved individual poses and sprite sheets
