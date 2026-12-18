# Validation status

This repository includes behavioral acceptance specifications in the skill source:
- Functional and governance cases (governance-v1.1.md, in the source bundle)
- Database cases (database-integration-v1.2.md, in the source bundle)
- Security cases (security-acceptance-tests.md, in the source bundle)
- Personal management cases (pms-acceptance-tests.md, in the source bundle)
- Output and integrated intelligence (integrated-intelligence-v2.0.md, in the source bundle)

Extract the [complete source bundle](Executive_Growth_GitHub_Repository_V2.0.0.zip) and run `python3 tests/validate.py` from the extracted project root. It checks archive integrity, identical bundled source, manifest parsing, module count and prompt coverage. This is a structural check, not an independent behavioral acceptance test.

Runtime status: Not Run for this public repository. Test using synthetic fixtures and record observed results and limitations before claiming a pass.
