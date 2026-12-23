# Verification and evidence plan

## Planned test layers
Use isolated unit fixtures for metadata mapping, chunk offsets and timing. Exercise authentication, nested resource checks, request keys and file access at API level. Run paired-account browser journeys across workspace, reader and exports. Use controlled provider replies for regression and keep any permitted live evaluation separate.

## Integrated scenarios
- Save a paper without a file, upload a different edition and confirm that citations open the intended version.
- Mix readable, scanned and rejected PDFs. Verify warnings flow into analysis, chat and exports.
- Ask about information absent from the sources. Compare the response with a provider outage.
- Withdraw a source during a render. Check download denial, index removal and cleanup after restart.

Fill a [test record](../templates/test-case-template.md) for every case in the [matrix](../02-requirements/requirements-traceability-matrix.md). Capture input rights, configuration, actual observation, redacted evidence and retest status. No software tests have run.
