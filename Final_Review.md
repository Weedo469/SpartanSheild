# Final project review

Reviewed against the professor's AI for Social Good instructions, especially page 7 and the page 9 rubric. This is an evidence checklist, not an instructor grade or a guarantee of 50/50.

| Rubric criterion | Points | Evidence prepared | Remaining verification |
|---|---:|---|---|
| Problem definition | 5 | README includes an unnamed first-year SJSU student in a specific campus scenario, checklist/manual comparison, and proposed SDG 16 connection | Team should endorse the framing |
| AI–problem fit | 10 | README and slide 3 explain connected Lab 2 extraction and Lab 1 advice with original lab evidence and actual project outputs; facts and judgments distinguished | Every speaker should be able to explain the calls |
| System design | 10 | Existing schema, local validation, queue rules, both API boundaries, rerun steps, actual outputs, workflow diagram and screenshots | Verify GitHub rendering after approved upload |
| Edge Case Test | 10 | Actual LOW versus UNKNOWN comparison, both HUMAN_REVIEW, exact instructions, harm, review duties, cost, limits, actual critique and chronology | Team assessment remains draft; original earlier elicitation prompt unavailable, with a new actual recorded follow-up supplied |
| Professionalism of code and README | 5 | Working core code retained; separate dated verification; readable screenshots; source/output inspection and secret-pattern checks | Remote file accessibility and rendering must be checked after upload |
| Presentation | 10 | Exactly five slides; one navy/gold theme; separate 473-word script with 20/45/70/70/35-second plan; actual results and conclusion | Member names and a future-work slide were omitted by request. Actual participation and timing are assessed in class. |
| Total rubric coverage | 50 | All six criteria addressed in the prepared materials | No actual score assigned |

## Execution evidence

On December 1, 2026, at 11:39 a.m. Pacific, the final verification used the existing four synthetic cases and unchanged policies. All existing expected-field checks passed. It recorded nine successful API responses (four extraction, four advice, one baseline extraction), with no API-error rows. Requested and returned model: gemini-3.5-flash-lite; google-genai 2.12.1. All four advice results were MODEL_DRAFT. Local fixture checks and rejection of an invented quote passed separately and made no API calls.

The historical November 30 comparison and actual elicitation outputs remain preserved. The final notebook documents multiple runs, not a claimed single clean run. Section 6 is an older metadata snapshot; section 8 retains matching final-run metadata. No extraction, validation, queue, or advice policy was changed during this finalization.

## Project files

- README.md
- SpartanShield_AI.ipynb, including actual preserved execution outputs
- Presentation.pdf and editable Presentation.pptx, exactly five slides
- Speaking_Script.md and Speaking_Script.pdf, separate from slides
- screenshots/workflow-results.png
- screenshots/edge-case-comparison.png
- Presenter_Guide.md and this review

Screenshots are unaltered crops of actual Colab output, removing browser chrome. They are not generated result images. API keys remain in Colab Secrets. Inputs use reserved .example addresses. The checks cover notebook JSON, visible outputs, screenshot content, presentation text/notes, and prepared text files. No detected API-key patterns or real email addresses were found in the reviewed package. These checks are scoped to this upload package, not all historical GitHub data.

## Presentation scope

The title slide identifies Team 7. The deck ends with the classroom prototype’s findings and limitations. The README covers what real-world use would require. A 473-word script targets four minutes. Actual classroom delivery determines the timing and participation.
