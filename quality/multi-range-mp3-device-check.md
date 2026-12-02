# Release check: two separate MP3s from one video

This checklist is for a physical iPhone using the candidate build. It is not evidence that the feature passed. Use a recording that you own. Do not upload a private video or include personal information in any capture.

## Test video and acceptance criteria

Use an original test video of at least eight seconds, with a spoken “One” fully inside 1–2 seconds and “Two” fully inside 5–7 seconds. Keep the sounds separated, and record the timing with a stopwatch or verify the windows in a video editor first. Store the source in Files under “Clipvelle Test Source”.

1. Record device model, iOS and exact build. Import the same local video and select MP3. With the Pro test entitlement enabled, set the two nonoverlapping ranges and choose separate outputs. Name the sections “One” and “Two” when the interface supports naming.
2. Export to an empty test folder in Files. Verify there are exactly two independently playable MP3 files, with unique names. “One” must contain only the first marker and “Two” only the second. The files should run about 1 and 2 seconds respectively; allow up to 0.15 seconds for timeline selection and encoding padding. If available, confirm codec and duration with ffprobe; the extension alone is insufficient.
3. Reimport or reopen the original and verify the source is intact. Repeat the export to check that identical requested names cannot silently overwrite other files.
4. Separately test a clean install with no Pro entitlement. Confirm what preview works and what save and share actions are gated, as well as handling of a cancelled purchase and Restore Purchases. Use a test entitlement or StoreKit testing and never make a production purchase for QA.
5. If Share Sheet import is in the candidate, test opening a user-owned MOV or MP4 from Photos and Files. Record whether each source opens the correct file. Test cancellation and an unsupported input. If no Share Sheet entry exists, mark this step “not implemented” and test Files import as the control.

Record PASS / FAIL / NOT TESTED for each step, plus exact build, observed filenames, measured durations and codec. If exporting distinct sections fails, do not replace this evidence with a single MP3 or a successful WAV export. Publish only a demonstration recorded on the exact build that passed.
