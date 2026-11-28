# Validation and security — 1.3.24

See the [release validation record](https://github.com/indipranisha/VAOS/blob/v1.3.24/docs/VALIDATION_1.3.24.md)
and the release's linked GitHub Actions run for exact results and limitations.

Promotion gates include Python functionality/security/API tests on Linux, Windows
and macOS; official MCP SDK-host tests on those platforms; a production CPU
container smoke test; browser workflows and a 52-case dark/light desktop/mobile
accessibility and local-link audit. Browsers run with GPU acceleration disabled.
Tests use isolated temporary application data and synthetic assets.

The audit checks authentication, revocable sessions, scoped capability policy,
human approval and replay protection, encrypted bundles, input/upload/XML safety,
storage limits and archive failures, dataset validation and observability recovery.
Dependency audits identify known advisories at a point in time, not unknown defects.

Staging deliberately uses fixed local credentials requested by the owner; it must
not be exposed publicly. Production requires strong independent secrets, HTTPS
and a protected administrator boundary. Never commit databases, sample images,
password files, tokens or private deployment configuration.

Physical external drives, vendor SIEM receivers, large production datasets and
all GPU/driver combinations still need deployment acceptance. Automated axe
checks do not replace screen-reader testing or user research. LinkedIn may block
automated URL checks; a 999 response is not evidence that the creator URL changed.

Report security vulnerabilities using the repository's private security advisory
workflow. Do not post credentials, biometric data or exploit details in public issues.

## Release execution record

Local checks passed: 445 Python tests, 32 JavaScript tests, two official MCP host
scenarios, 52 accessibility/theme/viewport cases, 138 local links and 15 interactive
acceptance checks. The Python audit covered 83 packages with zero known advisories;
the pinned browser-tool audit also reported zero.

The first hosted matrix found a Windows archive-flush defect and fixture
closure/encoding issues. These were corrected and the complete matrix rerun;
no failing test was disabled. The final source commit and passing workflow are
linked from the published release.

All eight final GitHub jobs passed on commit `330345ce9e9b086c2ee775ef2564d6cf7a3c90db`: [passing workflow](https://github.com/indipranisha/VAOS/actions/runs/46180855978).
