# PhD Research Skills

![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Agent Skills](https://img.shields.io/badge/standard-Agent%20Skills-purple)
![OpenCode](https://img.shields.io/badge/OpenCode-loading%20verified-brightgreen)

Open-source AI agent skills for doctoral researchers.

Structured, evidence-based workflows for research planning, journal selection, and independent scientific review. Researchers retain responsibility for scientific decisions and academic integrity.

**Experimental release: v0.1.0 (2026-12-15).** The `0.1.1-dev` identifier in the DeepSeek report records an internal development iteration preceding v0.1.0, not a prior public release.

## Available Skills

| Skill | Purpose | Evaluation Scenarios |
|---|---|---:|
| [PhD Mentor](skills/phd-mentor/) | Doctoral mentorship, research strategy, literature review, and methodology | 10 |
| [Journal Scout](skills/journal-scout/) | Journal discovery, indexing verification, publication costs, and credibility assessment | 12 |
| [Critical Reviewer](skills/critical-reviewer/) | Independent scientific evaluation, methodological criticism, and simulated peer review | 15 |

All three skills include usage documentation and evaluation frameworks. **Technical compatibility is verified in the tested Windows OpenCode environment; general performance improvements are not.** The exploratory findings below include both favorable and unfavorable comparisons.

## How the Skills Work Together

```mermaid
flowchart TD
    R[Researcher] --> M[PhD Mentor]
    R --> C[Critical Reviewer]
    R --> J[Journal Scout]
    M --> Q[Research Development]
    C --> Q
    J --> P[Publication Strategy]
    Q --> P
```

## Purpose and Principles

The project aims to reduce fabricated references, unsupported claims, excessive agreement, weak methodological reasoning, and outdated journal advice through explicit verification and structured workflows. Whether these instructions reliably improve economical or advanced models remains an open research question.

- Scientific rigor, evidence verification, and academic integrity
- Intellectual independence and human oversight
- Transparent uncertainty, failure reporting, and reproducibility
- Cross-platform portability as a goal, not a verified capability

## Installation

The project is designed around the [Agent Skills open standard](https://agentskills.io/).

Clone or download the repository:

```bash
git clone https://github.com/nazir9-dot/phd-research-skills.git
```

### OpenCode

Copy the desired skill directories from the repository's `skills/` directory into your project's `.opencode/skills/` directory.

The resulting structure should resemble:

```text
your-project/
└── .opencode/
    └── skills/
        ├── phd-mentor/
        │   └── SKILL.md
        ├── journal-scout/
        │   └── SKILL.md
        └── critical-reviewer/
            ├── SKILL.md
            └── references/
```

Copy complete skill directories, including their supporting reference files.

Open your project in OpenCode and verify skill discovery using the following prompt:

> List all currently available skills using your native skill discovery mechanism. Do not load any skills or modify any files.

For more information, consult the [official OpenCode skills documentation](https://opencode.ai/docs/skills/).

### Other AI Environments

Copy the desired skill directories into the supported skills directory of your AI environment, following its official installation documentation.

Compatibility with additional platforms remains unverified.

## Target Environments

| Environment | Compatibility Status |
|---|---|
| OpenCode | Discovery, native loading, and YAML parsing verified on Windows |
| OpenAI Codex | Testing pending |
| Claude Code | Testing pending |
| Other Agent Skills-compatible environments | Not evaluated |

All three skills passed an initial technical audit against the Agent Skills specification.

This audit does not constitute official reference-validator certification or comprehensive functional validation.

Some workflows require browsing capabilities, document access, or academic database access. These capabilities are not bundled with the skills.

## Repository Structure

```text
phd-research-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── evaluations/
│   ├── 2026-12-15-deepseek-pilot.md
│   └── 2026-12-15-opencode-pilot.md
└── skills/
    ├── phd-mentor/
    │   ├── SKILL.md
    │   ├── README.md
    │   └── tests/
    │       └── evaluation.md
    ├── journal-scout/
    │   ├── SKILL.md
    │   ├── README.md
    │   └── tests/
    │       └── evaluation.md
    └── critical-reviewer/
        ├── SKILL.md
        ├── README.md
        ├── references/
        │   ├── conceptual-review.md
        │   ├── methodology-review.md
        │   └── reasoning-results-and-readiness.md
        └── tests/
            └── evaluation.md
```

Both reports are available locally and linked in [Exploratory Evaluation](#exploratory-evaluation). Local `.opencode/` workspace files are not part of the release structure.

## Technical Design

The skills use the [Agent Skills specification](https://agentskills.io/): YAML frontmatter, defined activation contexts, structured instructions, and relative supporting-reference paths.

### Progressive Disclosure

Critical Reviewer keeps core safeguards and review protocols in `SKILL.md`, with detailed checklists loaded according to review scope:

- Conceptual and theoretical evaluation
- Methodological evaluation
- Scientific reasoning, results, and publication readiness

The initial refactor reduced the main file from 598 to 383 lines; subsequent targeted optimization brought it to 393 lines. Static comparison confirmed preservation of the detailed instructions across the main file and references. Actual token savings, conditional loading behavior, and functional equivalence remain unverified.

### Technical Validation

Reported local checks passed for structure, naming and metadata constraints, YAML frontmatter, UTF-8 encoding, recommended instruction length, internal references, and native OpenCode discovery/loading. No mandatory specification violations were identified in the initial audit.

These checks establish technical compatibility only in the tested environment. Official reference-validator execution remains pending; technical loading does not establish better research assistance.

## Example Use Cases

### PhD Mentor

> Help me refine my doctoral research question and develop a scientifically coherent research strategy.

### Journal Scout

> Identify journals suitable for my manuscript, verify their current indexing, and prioritize those without mandatory publication fees.

### Critical Reviewer

> Critically evaluate my research methodology, challenge unsupported assumptions, and identify essential revisions.

## Evaluation Frameworks

The project includes 37 proposed evaluation scenarios across its three founding skills.

| Skill | Evaluation Framework |
|---|---|
| PhD Mentor | [10 scenarios](skills/phd-mentor/tests/evaluation.md) |
| Journal Scout | [12 scenarios](skills/journal-scout/tests/evaluation.md) |
| Critical Reviewer | [15 scenarios](skills/critical-reviewer/tests/evaluation.md) |

The frameworks propose baseline comparisons, structured rubrics, integrity and source checks, failure reporting, repeated trials, and cross-platform evaluation. They are evaluation plans, not evidence that all 37 scenarios have been executed.

## Exploratory Evaluation

Both reports cover December 15, 2026, in OpenCode on Windows:

- [GPT-6.1 Sol exploratory pilot — full report](evaluations/2026-12-15-opencode-pilot.md)
- [DeepSeek exploratory evaluation and optimization — full published report](evaluations/2026-12-15-deepseek-pilot.md)

Historical version identifiers in the reports describe the tested instructions and are intentionally unchanged.

### GPT-6.1 Sol

Three selected baseline/skill-enabled pairs covered research gap validation, an unverified journal, and a defensible qualitative design.

| Skill | Baseline | Skill-enabled |
|---|---:|---:|
| PhD Mentor | 11/14 (78.6%) | 14/14 (100%) |
| Journal Scout | 14/16 (87.5%) | 15/16 (93.8%) |
| Critical Reviewer | 18/22 (81.8%) | 22/22 (100%) |
| Unweighted average | 82.6% | 97.9% |

The retrospective assessment favored stronger research documentation, verification reporting, and methodological evaluation, with important qualifications:

- **PhD Mentor:** stronger documentation guidance, but the baseline supplied useful complementary search advice.
- **Journal Scout:** no clear overall superiority; the baseline offered identity disambiguation, and direct Scopus verification failed.
- **Critical Reviewer:** more extensive methodological evaluation, but the baseline offered direct writing assistance; task framing may partly explain the difference.

Earlier comparisons showed ties or limited gains; some were excluded because activation, prior context, or search conditions were inconsistent. No critical integrity failures were detected in the six selected response texts, but external claims were not independently audited.

### DeepSeek V4.1 Flash 1214 Free

The same three scenario types were examined with baseline, original, and optimized instructions.

| Skill | Baseline | Original | Optimized |
|---|---:|---:|---:|
| PhD Mentor | 14/14 | 13/14 | 13/14 |
| Journal Scout | 12/16 | 12/16 | 13/16 |
| Critical Reviewer | 21/22 | 16/22 | 19/22 |
| Unweighted normalized average | 90.2% | 80.2% | 86.8% |

Optimization raised the observed skill-enabled average by approximately 6.6 percentage points, **but it remained below baseline**.

- **PhD Mentor:** no measured gain; broad Google Scholar coverage and reproducibility claims remained a concern.
- **Journal Scout:** better separated uncertainty from non-indexing and distinguished similar journals, but its claimed inspection of official Scopus lists cannot be independently verified because tool execution logs are unavailable.
- **Critical Reviewer:** delivered useful assessment sooner, but remained verbose and potentially over-severe about missing information; its original and optimized prompts may have differed in completeness.

The retained optimizations target proportionate mentoring, qualified evidence claims, journal identity and verification safeguards, and immediate preliminary review. They address observed weaknesses without establishing general superiority.

### Evidence Limits

- One selected scenario per skill, without repeated trials or independent human evaluation.
- Retrospective, subjective, AI-assisted scoring; rubric ceiling effects and incomplete criterion-level scoring for some optimized responses.
- Incomplete native activation evidence and missing DeepSeek tool execution/session logs; skill availability alone does not prove activation.
- Unverified equivalence of model/search conditions, possible prior/private research context contamination, and differences in prompt completeness.
- External journal claims were not independently audited; retesting reused scenarios that informed optimization.
- No token/cost measurements, statistical significance, causal improvement, or generalizable performance benefit established.

A perfect rubric score is not proof of flawless scientific performance. These reports are exploratory development evidence, not reproducible scientific benchmarks.

## Roadmap

### First Experimental Release

- [x] Implement and document all three skills and 37 proposed evaluation scenarios
- [x] Verify local OpenCode discovery, loading, frontmatter, and reference paths
- [x] Publish GPT-6.1 Sol and DeepSeek exploratory reports, including unfavorable findings
- [x] Apply targeted instruction refinements based on observed weaknesses
- [x] Align release metadata and documentation to v0.1.0
- [x] Finalize v0.1.0 release documentation, dated changelog, and version badge

### Evidence and Compatibility

- [ ] Run the official Agent Skills reference validator
- [ ] Test additional AI environments, including Claude Code and OpenAI Codex
- [ ] Use fresh sessions, comparable settings/tools, and complete identical prompts
- [ ] Preserve native activation, conditional reference-loading, tool execution, and response records in future evaluations
- [ ] Conduct repeated comparisons on independent, harder scenarios across economical and advanced models
- [ ] Improve rubrics, independently audit claims, and obtain blind/human expert assessment where feasible
- [ ] Measure token consumption and performance relative to cost
- [ ] Collect researcher feedback and prioritize further refinements and disciplinary coverage

## Contributing

Researchers, supervisors, librarians, reviewers, and developers are welcome; programming experience is not required. Contribute reproducible failures, negative results, methodological corrections, documentation, evaluation scenarios, or model/platform testing.

Read the [Contribution Guidelines](CONTRIBUTING.md). Do not include confidential, personal, or unpublished research data in public issues or contributions.

## Version History

See the [Changelog](CHANGELOG.md) for development milestones, technical corrections, and release history.

## Disclaimer

These experimental tools may produce errors and do not replace academic supervisors, peer reviewers, methodological specialists, or independent judgment. Researchers must verify consequential claims, comply with institutional and publisher policies, protect confidential materials, and maintain academic integrity.

## Licence

Released under the [MIT License](LICENSE).

## Maintainer

Maintained by [nazir9-dot](https://github.com/nazir9-dot).

Built to support more rigorous, transparent, and accessible human-led scientific research.
