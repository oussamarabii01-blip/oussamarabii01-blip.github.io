# Oussama Rabii — Portfolio V3

Bilingual portfolio: 11 project pages per language, 3 educational technical notes per language, private Drive report links, interactive home gallery, responsive portrait, canonical URLs, hreflang and sitemap. Notes prepared with AI assistance; missing reports and unverified results explicitly marked. Keep the Google ownership verification file in the root. No report bytes are included in the public repository.

V4: bilingual glossary, responsive menu, versioned CSS and portrait framing.

## V5
Seven bilingual educational calculators: reliability, OEE, axial stress, simply supported beam, S–N interpolation, hydraulic power and SMED. Explicit units, validation of input ranges and model assumptions; calculations run locally in the browser. Both sitemaps contain 32 URLs. Google verification file preserved.

## V6
Four additional bilingual simulations on the existing lab URLs: log-log S–N curve, simply supported point-load shear/moment diagrams, exact piecewise lumped thermal heating/cooling, and editable educational FMEA with severity-occurrence matrix. 22 numerical and invalid-input checks executed before commit. No external requests or storage for simulation entries. Existing seven calculators and sitemaps unchanged.

## V7
Seven additional bilingual preliminary engineering calculators: shaft von Mises sizing, L10 bearing life, Darcy–Weisbach losses, reservoir NPSHa, double-acting cylinder, limit-dimension fits and material-specific properties. 25 numerical/invalid-input tests executed. Explicit limits, no invented ISO tolerance values, local calculation. Existing lab URLs and sitemaps unchanged.

## V8
Eight reactive SVG schematics (cylinder, beam, shaft, NPSH, pipe, bearings, limit fits, material specimen) and sliders for the existing S–N curve. Numeric fields remain the canonical inputs; sliders synchronize through the existing V5–V7 calculation handlers. Cylinder direction is a visual-only toggle. 55 geometry, range and rendering checks executed; browser end-to-end testing still required. Existing modules and sitemap URLs retained.

## V8.1 visual discovery hotfix
Eight initial SVG drawings rendered directly in each lab HTML page, with client-side updates retained. Eight illustrated shortcuts on each homepage and a Diagrams navigation link. Versioned visual assets to reduce stale-cache problems. This is a targeted display fix, not the full stability audit remediation.

## V8.2 stability patch
Corrected cylinder rod depiction, zero-flow pipe arrows, shaft SVG path syntax, constrained sliders, keyboard step, reset direction and submit redraw. Re-rendered initial diagrams. Run `node tests/audit.cjs` from the repository root for repeatable source, model and internal-link checks. Browser and deployment validation remain separate.

## V9
Bilingual virtual laboratory with five educational models, SVG animation (paused on load), synchronized controls and local CSV export of each V9 module's inputs and results. Added two sitemap URLs (34 total). 26 numerical and invalid-input checks executed on the V9 models; extended automated source and browser checks. Prior 18 modules retained.

## V10
Bilingual Engineering Academy: six original AI-assisted illustrated lessons, worked exercises, fictional industrial cases, eighteen questions with explanatory feedback and session progress. Links to existing projects and labs. No official course claim or private source reproduction. 36 sitemap URLs. Existing modules preserved. Added automated quiz and browser assertions.

## V10.1
Removed graded quizzes and score tracking at the owner's request; replaced with six additional open engineering problems and worked solutions, twelve total per language. Existing illustrations, lessons and cases remain. Updated automated tests accordingly.

## V10.2 — Professional portfolio focus
Converted the previous Academy page into a personal engineering approach showcase. Removed all exercises, quizzes, grading and training framing. Retained six technical domains, diagrams, links to actual projects and demonstrators. Kept existing /academy/ URLs and sitemap to avoid breaking links. Updated regression tests. V11 design studio is not included in this revision.

## V11 — Engineering Design Studio
Four generic parametric solid models (block, cylinder, tube, stepped shaft), Canvas 3D projection, rotation and zoom, analytic area/volume/mass, ASCII STL export in millimetres. Meshes are closed and consistently wound; 64 segments per circular ring. These are website demonstrators, not original CATIA project files or certified parts. Links to actual project pages, no training exercises. 38 sitemap URLs. 29 preliminary geometry checks; extended regression and browser tests.
