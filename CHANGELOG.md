# Changelog

All notable changes to Market This are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-12-28

### Changed

- README: complete "The other skills" list, the line asking for a GitHub star at the end of "Contact and support".
- `SKILL.md`: the end-of-session line asks for a GitHub star instead of a coffee; the conditions are unchanged.
- Added `.github/FUNDING.yml` for the Buy Me a Coffee sponsor button.

## [0.1.1] - 2026-12-24

### Fixed

- `anonymize.py` now also removes Dutch compound columns such as Contactpersoon, Geboortedatum, Huisnummer and Woonplaats, and masks IBANs. In earlier versions these could stay in the output: run older exports again before you share them.
- `anonymize.py` reads CSV files saved by Excel in the Windows encoding instead of stopping with an error.
- The Claude Code guard only acts when the skill was really used in the session. A folder with the same name, or the skill being mentioned, no longer sets it off.
- Removed a link to a repository that is not public.

## [0.1.0] - 2026-11-17

First public release. Beta: tested in Claude, and built to the specification of the other platforms but not yet tested there (see "Platform status" in the README).

### Added

- **Market This.** Ten-pillar go-to-market diagnosis, positioning and message house, Bullseye channel choice with a live check of each platform's current rules, a 90-day plan with funnel arithmetic, a content calendar and a brand brief. Optional Monid, Flora, Jev and MiroFish, always with consent and a spending cap. Scripts: `gtm_score.py`, `price_test.py`, `dashboard.py`, `anonymize.py`, `check_dossier.py`.
- **Trust layer.** Every fact is labelled as seen (with the user's own words), inferred (with its basis) or unknown. Summaries and deliveries show an assumptions block, and a visible self-check runs before each delivery.
- **Claude Code guard.** A Stop hook sends a reply back for a fix when it asks more than one question, contains an internal note, or claims a file was saved when none was written.
- **Install anywhere.** A Claude Code marketplace in this repository, an Agent Plugins package for Hermes, and a plain skill folder for every Agent Skills client.
- **Quality.** Script tests, a skill checker and JSON validation run on every push. Evaluation cases and graded simulated conversations are in `evals`.
- Issue templates for reporting a mistake (with a required privacy check) and for ideas.
