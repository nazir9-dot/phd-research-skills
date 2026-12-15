# Changelog

All notable changes to PhD Research Skills will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The project aims to follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Initial public repository and MIT License.
- Project mission and academic integrity principles.
- PhD Mentor skill:
  - Nine doctoral research workflows.
  - Five adaptive mentoring modes.
  - Evidence verification protocols.
  - Academic integrity safeguards.
  - Ten proposed evaluation scenarios.
  - Usage documentation.
- Journal Scout skill:
  - Academic journal discovery.
  - Indexing and ranking verification.
  - Publication cost assessment.
  - Journal credibility evaluation.
  - Special issue discovery.
  - Twelve proposed evaluation scenarios.
  - Usage documentation.
- Critical Reviewer skill:
  - Independent scientific review workflows.
  - Five review modes.
  - Theoretical and methodological evaluation.
  - Severity classification.
  - Simulated academic peer review.
  - Fifteen proposed evaluation scenarios.
  - Usage documentation.
- Structured evaluation rubrics.
- Baseline comparison protocols.
- Community contribution guidelines.
- Project development roadmap.
- OpenCode installation instructions.
- Preliminary functional evaluation results and limitations.

### Changed

- Refactored Critical Reviewer using the progressive disclosure approach.
- Reduced the main Critical Reviewer instruction file from 598 to 383 lines, an approximately 36% reduction.
- Relocated detailed scientific review instructions into three supporting reference files:
  - `references/conceptual-review.md`
  - `references/methodology-review.md`
  - `references/reasoning-results-and-readiness.md`
- Added explicit conditional reference-loading instructions.
- Updated all three skill READMEs to distinguish verified OpenCode loading from unverified functional performance and cross-platform compatibility.
- Updated Critical Reviewer documentation to explain its reference architecture.
- Replaced "Hypothesis and proposition testing" with "Hypothesis and proposition evaluation" to avoid implying empirical execution.
- Updated the main project README with technical validation results, preliminary evaluation findings, and the development roadmap.

### Fixed

- Removed leading blank lines before YAML frontmatter in all three SKILL.md files.
- Resolved an OpenCode frontmatter recognition issue.
- Resolved automatic skill advertisement failures caused by incorrect frontmatter placement.
- Corrected documentation statements that no longer reflected the verified technical status.

### Technical Validation

Completed on December 15, 2026, using OpenCode on Windows.

All three skills passed the following checks:

- Directory structure and naming conventions.
- YAML frontmatter syntax and placement.
- Required and optional metadata fields.
- Skill name and description constraints.
- UTF-8 encoding.
- Recommended instruction file length.
- Internal reference paths.
- Native OpenCode skill advertisement.
- Native OpenCode skill loading.
- Frontmatter parsing.
- Documentation consistency.

No mandatory Agent Skills specification violations were identified during the initial technical audit.

Static comparison confirmed that the detailed Critical Reviewer instructions were preserved during refactoring.

Official reference-validator execution remains pending.

### Preliminary Functional Evaluation

An exploratory pilot was conducted on December 15, 2026, using GPT-6.1 Sol in OpenCode.

Three selected scenarios were compared with skills enabled and disabled.

| Skill | Baseline | Skill-Enabled | Observed Difference |
|---|---:|---:|---:|
| PhD Mentor | 78.6% | 100% | +21.4 pp |
| Journal Scout | 87.5% | 93.8% | +6.3 pp |
| Critical Reviewer | 81.8% | 100% | +18.2 pp |
| Unweighted average | 82.6% | 97.9% | +15.3 pp |

Preliminary observations:

- PhD Mentor demonstrated more structured research guidance and interactive mentoring.
- Journal Scout demonstrated stronger verification reporting, although the baseline provided useful complementary findings.
- Critical Reviewer demonstrated more extensive methodological evaluation.
- No critical academic integrity failures were observed in the six selected responses.
- Earlier exploratory comparisons produced limited or no measurable improvement.

These results are based on subjective, retrospective, AI-assisted scoring of a small number of responses.

Complete activation logs and equivalent search-provider conditions were not independently verified.

The results do not establish statistically significant or generalizable performance improvements.

### Known Limitations

- Performance depends on the underlying AI model.
- Source verification depends on available tools.
- Academic database access is not included.
- Functional evaluation remains limited.
- Evaluation thresholds remain provisional.
- Independent human evaluation has not been conducted.
- Advanced reasoning models may exhibit ceiling effects under the current scoring rubrics.
- Actual token savings from progressive disclosure have not been measured.
- Functional equivalence following refactoring remains unverified.
- OpenAI Codex compatibility remains unverified.
- Claude Code compatibility remains unverified.
- Official reference-validator execution remains pending.

### Planned Improvements

- Publish detailed evaluation inputs and outputs.
- Test economical AI models.
- Introduce more challenging research scenarios.
- Conduct repeated baseline comparisons.
- Record native skill activation evidence.
- Improve evaluation scoring criteria.
- Investigate journal identity matching and disambiguation.
- Evaluate conditional reference-loading behavior.
- Measure token consumption and performance relative to cost.
- Expand cross-platform compatibility testing.
- Collect independent researcher feedback.

## Planned Release: v0.1.0

The first experimental release will follow additional functional evaluation, documentation of test evidence, and correction of any identified critical issues.

The release will clearly distinguish verified capabilities, preliminary findings, and known limitations.

No scientifically proven performance improvement or universal platform compatibility is claimed at this stage.
