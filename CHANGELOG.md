# Changelog

All notable changes to PhD Research Skills will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The project aims to follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-15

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
- Published exploratory evaluation reports:
  - [GPT-6.1 Sol pilot](evaluations/2026-12-15-opencode-pilot.md).
  - [DeepSeek evaluation and optimization](evaluations/2026-12-15-deepseek-pilot.md).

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
- Applied targeted instruction refinements following exploratory testing:
  - PhD Mentor: provide practical guidance before follow-up questions, adapt response depth to task complexity, reduce repetition, and qualify consequential database and scientific claims.
  - Journal Scout: resolve journal identity using title variants, ISSNs, publishers, and official sites; distinguish authoritative verification from indirect evidence and unverified indexing from confirmed non-indexing; avoid inferring nonexistence or predatory publishing from failed searches.
  - Critical Reviewer: provide immediate preliminary assessment when material is assessable, default to Rapid Review when no mode is specified, and deliver evidence-supported strengths, concerns, and corrective actions before consequential follow-up questions.
  - Retained existing workflows, conditional reference loading, and academic integrity safeguards.
- Aligned all three `SKILL.md` metadata versions and skill README release targets to `0.1.0`, retaining the optimized instruction bodies unchanged during release preparation.
- Treated `0.1.1-dev` as an internal development iteration preceding the first tagged release, not a prior public release; preserved historical version identifiers in evaluation reports.
- Streamlined the main README, updated the tracked repository structure and roadmap, linked both published reports, and separated verified local OpenCode compatibility from unverified general performance improvements.
- Retained experimental status and updated the README version badge to `0.1.0`.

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
- Journal Scout demonstrated stronger verification reporting, although the baseline provided useful identity disambiguation; no clear overall superiority was established, and direct Scopus verification failed.
- Critical Reviewer demonstrated more extensive methodological evaluation.
- No critical academic integrity failures were observed in the six selected responses.
- Earlier exploratory comparisons produced limited or no measurable improvement.

These results are based on subjective, retrospective, AI-assisted scoring of a small number of responses.

Complete activation logs and equivalent search-provider conditions were not independently verified.

The results do not establish statistically significant or generalizable performance improvements.

### DeepSeek Testing and Post-Optimization Observations

Exploratory testing on December 15, 2026, used DeepSeek V4.1 Flash 1214 Free in OpenCode on Windows. One selected scenario per skill compared baseline, original instructions, and the optimized internal `0.1.1-dev` iteration now retained for the first v0.1.0 release.

| Skill | Baseline | Original | Optimized |
|---|---:|---:|---:|
| PhD Mentor | 14/14 | 13/14 | 13/14 |
| Journal Scout | 12/16 | 12/16 | 13/16 |
| Critical Reviewer | 21/22 | 16/22 | 19/22 |
| Unweighted normalized average | 90.2% | 80.2% | 86.8% |

- Optimization improved the observed skill-enabled average by approximately 6.6 percentage points, but the average remained below baseline.
- PhD Mentor provided actionable guidance but showed no measured gain; broad claims about Google Scholar coverage and reproducibility remained a potential weakness.
- Journal Scout better distinguished uncertain indexing, non-indexing, and similar journal identities, and avoided unsupported predatory-publishing accusations. Its claim to have inspected official Scopus source lists could not be independently verified because original tool execution logs were unavailable.
- Critical Reviewer delivered immediate methodological feedback instead of delaying assessment. Remaining concerns include verbosity and disproportionate severity for missing information. The optimized test used a complete prompt while the recorded original prompt may have been incomplete, so the difference cannot be attributed solely to optimization.
- Native activation was reportedly used, but complete activation records, tool execution logs, and original session records are unavailable. Response texts were preserved during evaluation; this does not make the comparisons independently reproducible.
- Scoring was subjective, retrospective, and AI-assisted, with no independent human evaluation. Detailed criterion-level scores were not recorded for every optimized response.
- Other limitations include possible private research context contamination, unverified search-condition equivalence and external journal claims, no repeated trials, and reuse of scenarios that informed optimization.
- No statistical significance, causal improvement, generalizable benefit, or token/cost advantage was established.

### Known Limitations

- Performance depends on the underlying AI model.
- Source verification depends on available tools.
- Academic database access is not included.
- Functional evaluation remains limited.
- Evaluation thresholds remain provisional.
- Independent human evaluation has not been conducted.
- Complete native activation and tool execution evidence is missing from the exploratory evaluations; claimed external verification cannot be established from response text alone.
- Prompt completeness, context contamination, selection effects, and retesting on optimization scenarios limit interpretation.
- Advanced reasoning models may exhibit ceiling effects under the current scoring rubrics.
- Actual token savings from progressive disclosure have not been measured.
- Functional equivalence following refactoring remains unverified.
- OpenAI Codex compatibility remains unverified.
- Claude Code compatibility remains unverified.
- Official reference-validator execution remains pending.

### Planned Improvements

- Preserve complete inputs, outputs, native activation, reference-loading, and tool execution records in future evaluations.
- Extend economical and advanced model testing using independent scenarios.
- Introduce more challenging research scenarios.
- Conduct repeated baseline comparisons.
- Record native skill activation evidence.
- Improve evaluation scoring criteria.
- Investigate journal identity matching and disambiguation.
- Evaluate conditional reference-loading behavior.
- Measure token consumption and performance relative to cost.
- Expand cross-platform compatibility testing.
- Collect independent researcher feedback.

Verified technical capabilities, exploratory findings, and known limitations are documented separately. No scientifically proven performance improvement or universal platform compatibility is claimed.
