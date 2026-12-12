# DT Studio V2 — Empathise pilot

This is a review build, not a production deployment. Original content, activities, data keys and assets remain. The original 3x3 navigation files remain in the repository; Phase 1 loads an alternative navigation script. Other phases retain their original navigation. The shared figure script identifies field cards by their text code and hides DEP cards (source retained). The new phase navigation offers Learn, Explore and Create; AI prompts are expandable; the final review includes an existing outcome preview and submission button linked to the original handler. LocalStorage answer schema is unchanged. A separate navigation preference key is used. Original timings are unchanged.

## Review
1. Extract ZIP. Preview on a separate test GitHub Pages branch/repository or local static server.
2. Open fasa-1-empati.html. Check Learn, Explore (expand field pathways and select DTK), Create (check inputs and AI prompts), review, language switching and reload.
3. Test with a dummy group before live student use. Do not submit actual records during preview unless intended.

## Verification
JavaScript syntax passed. Static comparison confirmed all original Phase 1 data-k attributes, IDs and image/video references remain. Browser navigation was blocked by the environment, so actual visual rendering, interactive behaviour, persistence and Google Sheet submission are not verified. No live repository changes were made.

## Changed files
- fasa-1-empati.html (script/style references only)
- js/fasa/guidance-v2.js (new)
- css/guidance-v2.css (new)
- js/fasa/figs.js (field-code mapping and DEP hiding)
