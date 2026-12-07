# Family Schoolroom — Interactive report standard
Adopted 2026-12-07. Report revision 2026-12-07.r2.

## Purpose
Preserve evidence sufficient for Dad or Scribe to independently assess the submitted work. A report is evidence, not authorization to award a final grade or declare mastery.

## Required fields
- Exercise ID and version, title, section, date, and scholar name or assigned student edition/code.
- For timed exercises: allowed time, actual elapsed time, start/finish/scoring timestamps, attempt identifier, and scope of any attempt counter. Distinguish timed computation from later transcription.
- Each assessed item: original prompt or operands, raw entered answer (including blanks and remainders), expected answer or evaluation criterion, and outcome. Preserve first submitted/check answers before revealing feedback; keep later corrected answers separate where the exercise permits revision.
- Totals: assigned, attempted, correct, incorrect, unfinished; accuracy among attempted and completion as separate measures when applicable. Preserve existing textbook-specific score conventions.
- Identify student-reported study time, paper work, oral work, and other unverified claims explicitly.
- Open-ended work: preserve exact response, applicable directions, and refer to the notebook or Dad's review; do not invent an objective score.
- Downloadable UTF-8 plain-text report; no student records sent to or stored on the public Instruction Library. Avoid publishing personal student data in source or commits.

## Implementation and verification
- Maintain stable lesson URLs and preserve approved questions, time limits, and pedagogy unless Dad authorizes changes.
- Render user-entered text with textContent, not innerHTML. Use a complete report string for download.
- Validate correct, incorrect, incomplete, remainder, zero-attempt, and retry scenarios when applicable. Verify that the downloaded file retains the original answer evidence, not merely totals.
- Browser-only exercises cannot prove that paper computation stopped at the deadline, prevent reloads or cross-device retries, or authenticate the student. A tab-session start count is not a lifetime attempt count. Formal examinations require Dad's supervision or separate approved controls.
- Scribe checks the source/version, recomputes objective answers, distinguishes errors from unfinished work, and retains the original report. Unverified matters remain pending; no inference about the nature of an error from score alone.
