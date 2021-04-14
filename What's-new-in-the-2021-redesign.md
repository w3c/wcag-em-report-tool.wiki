<img src="https://user-images.githubusercontent.com/178782/114709430-d86bd700-9d2c-11eb-8508-c628ef6614d4.png" alt="" width="500" />

In 2021, we will launch a redesign of the WCAG EM Report Tool. It brings the tool in line with the most recent W3C/WAI website redesign, and is rebuilt from scratch.

On this page, you can find the differences between what's currently live and what is in the new 2021 version. 

## Relevant links 

* [latest preview of 2021 redesign](https://wcag-em-report-tool-2021-redesign.netlify.app/)
* [current WCAG-EM Report Tool](https://www.w3.org/WAI/eval/report-tool/)
* [issues tagged “fixed in 2021 redesign”](https://github.com/w3c/wcag-em-report-tool/issues?q=is%3Aissue+is%3Aopen+label%3A%22fixed+in+2021+redesign%22); open issues that can be closed when the redesigned tool launches)
* [issues tagged “priority 1” but not “fixed in 2021 redesign”](https://github.com/w3c/wcag-em-report-tool/issues?q=is%3Aissue+is%3Aopen+label%3A%22priority+1%22+-label%3A%22fixed+in+2021+redesign%22+); we should probably look at whether they still need to be fixed or can potentially be closed
* [ATAG Report Tool](https://w3.org/WAI/atag/report-tool); a similar tool, previously developed through [EOWG](https://www.w3.org/WAI/EO/wiki/Main_Page)c with largely the same goals

## Changes from what's currently live

### Visual changes

* Add WAI header, footer, grid, typography, colors, spacing (by including the WAI stylesheet)
* Use [WAI Design Components](https://wai-website-theme.netlify.com/components/) for success criterion, [expand/collapse](https://wai-website-theme.netlify.app/components/excol/single/), [links to external sources](https://wai-website-theme.netlify.app/components/resource-link/) (like Understanding docs and WCAG-EM steps), [Your Report](https://wai-website-theme.netlify.app/components/your-report/)
* In audit step, update “Sample to evaluate”: make it visually look like filters and rename to “Add results for pages”
* Move filters for WCAG Version and Levels to a sidebar to establish more visual connection between the filters and the filtered
* Summary of results on View Report page, which displays per result category (“Passed”, “Failed” etc)

### New features

* Import of assertions, for instance from automated tests (format: EARL as JSON-LD)
* Markdown support in all multiline fields (`textarea`s), so that evaluators can add structure, lists, code examples and images. “Support” technically means the contents are parsed as Markdown in the report.  
* Addition of the WAI “Help improve this page” box, with direct links to “Fork & Edit on GitHub” and “New GitHub Issue”
* “Your Report” box to show the name of the project and how many Success Criteria were evaluated in real time, and how many there are given selected WCAG version and conformance target. Helpful for those importing to know what they've imported.
* The report preview has “Edit” buttons, that let you edit in line (for meta info) or jump to the audit page (for Success Criteria)

### Tweaks

* Updated list of technologies (see https://github.com/w3c/wcag-em-report-tool/issues/390)

