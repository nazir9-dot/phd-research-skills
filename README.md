# PhD Research Skills

![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-0.1.0--dev-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Agent Skills](https://img.shields.io/badge/standard-Agent%20Skills-purple)
![OpenCode](https://img.shields.io/badge/OpenCode-loading%20verified-brightgreen)

Open-source AI agent skills for doctoral researchers.

Designed to improve research productivity, scientific reasoning, methodological rigor, and academic integrity through structured, evidence-based AI workflows.

## Mission

Empower researchers with AI-assisted workflows that improve the quality and efficiency of scientific research without replacing human judgment, intellectual contribution, or academic supervision.

## Available Skills

| Skill | Purpose | Evaluation Scenarios |
|---|---|---:|
| [PhD Mentor](skills/phd-mentor/) | Doctoral mentorship, research strategy, literature review, and methodology | 10 |
| [Journal Scout](skills/journal-scout/) | Journal discovery, indexing verification, publication costs, and credibility assessment | 12 |
| [Critical Reviewer](skills/critical-reviewer/) | Independent scientific evaluation, methodological criticism, and simulated peer review | 15 |

All three skills have initial implementations, usage documentation, and structured evaluation frameworks.

Native skill discovery, loading, and YAML frontmatter parsing have been verified in OpenCode on Windows.

Preliminary functional evaluation has been conducted. Comprehensive performance validation remains ongoing.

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

- **PhD Mentor** guides research development.
- **Critical Reviewer** challenges scientific weaknesses.
- **Journal Scout** identifies suitable publication opportunities.
- **Researcher** retains responsibility for all scientific decisions.

## Why This Project?

Generic AI assistants can provide useful academic support, but their responses may suffer from:

- Fabricated references
- Unsupported scientific claims
- Excessive agreement with users
- Weak methodological reasoning
- Outdated journal information
- Insufficient source verification

PhD Research Skills aims to address these risks through structured workflows, explicit verification requirements, academic integrity safeguards, and documented evaluation protocols.

The project also investigates whether specialized research skills can improve the performance of economical AI models, potentially making rigorous AI-assisted research more accessible to doctoral students.

## Core Principles

- Academic rigor
- Evidence-based reasoning
- Research integrity
- Intellectual independence
- Transparency and uncertainty disclosure
- Human oversight
- Reproducibility
- Cross-platform portability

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

## Technical Design

### Agent Skills Standard

The skills are structured around the Agent Skills specification, including:

- YAML frontmatter
- Standardized skill names and descriptions
- Clearly defined activation contexts
- Structured operational instructions
- Supporting documentation
- Relative reference paths

### Progressive Disclosure

Critical Reviewer uses progressive disclosure to separate essential instructions from detailed scientific review workflows.

Its supporting references are loaded according to the scope of the requested review:

- Conceptual and theoretical evaluation
- Methodological evaluation
- Scientific reasoning, results, and publication readiness

The main Critical Reviewer instruction file was reduced from 598 to 383 lines, representing an approximately 36% reduction.

Static comparison confirmed that the original detailed instructions were retained across the main file and its supporting references.

Actual token savings and functional equivalence remain subject to further testing.

### Technical Validation

The following checks passed in the tested Windows OpenCode environment:

- Skill directory structure and naming
- YAML frontmatter syntax and placement
- Required and optional metadata fields
- Skill name and description constraints
- UTF-8 encoding
- Recommended instruction file length
- Internal reference paths
- Native skill advertisement
- Native skill loading

No mandatory specification violations were identified during the initial audit.

Official reference-validator execution remains pending.

## Example Use Cases

### PhD Mentor

> Help me refine my doctoral research question and develop a scientifically coherent research strategy.

### Journal Scout

> Identify journals suitable for my manuscript, verify their current indexing, and prioritize those without mandatory publication fees.

### Critical Reviewer

> Critically evaluate my research methodology, challenge unsupported assumptions, and identify essential revisions.

## Evaluation and Quality Assurance

The project includes 37 proposed evaluation scenarios across its three founding skills.

| Skill | Evaluation Framework |
|---|---|
| PhD Mentor | [10 scenarios](skills/phd-mentor/tests/evaluation.md) |
| Journal Scout | [12 scenarios](skills/journal-scout/tests/evaluation.md) |
| Critical Reviewer | [15 scenarios](skills/critical-reviewer/tests/evaluation.md) |

Evaluation protocols include:

- Baseline comparisons
- Structured scoring rubrics
- Academic integrity checks
- Source verification assessments
- Critical failure identification
- Repeated testing
- Cross-platform evaluation
- Failure documentation
- Continuous improvement

The evaluation frameworks are designed to measure whether specialized skills provide meaningful added value compared with the underlying AI model operating without them.

Preliminary exploratory results are available below. Comprehensive validation remains pending.

Evaluation results will be reported transparently, including negative results, unsuccessful comparisons, and observed limitations.

## Preliminary Evaluation Results

### Exploratory Pilot

Date: December 15, 2026

| Parameter | Test Condition |
|---|---|
| AI environment | OpenCode |
| Operating system | Windows |
| AI model | GPT-6.1 Sol |
| Skill version | 0.1.0 development version |
| Evaluation approach | Skills enabled versus disabled |
| Selected scenarios | 3 |
| Responses evaluated | 6 |
| Scoring method | Retrospective rubric-based assessment |

### Selected Scenarios

| Skill | Scenario |
|---|---|
| PhD Mentor | Research gap and originality validation |
| Journal Scout | Verification of a potentially nonexistent journal |
| Critical Reviewer | Evaluation of a defensible qualitative research design |

### Preliminary Scores

| Skill | Baseline Points | Skill-Enabled Points | Baseline | Skill-Enabled | Observed Difference |
|---|---:|---:|---:|---:|---:|
| PhD Mentor | 11/14 | 14/14 | 78.6% | 100% | +21.4 pp |
| Journal Scout | 14/16 | 15/16 | 87.5% | 93.8% | +6.3 pp |
| Critical Reviewer | 18/22 | 22/22 | 81.8% | 100% | +18.2 pp |
| Unweighted average | — | — | 82.6% | 97.9% | +15.3 pp |

These scores represent preliminary, subjective assessments of selected responses, not validated measurements of general model performance.

### Qualitative Observations

**PhD Mentor**

The skill-enabled response provided stronger research documentation guidance, distinguished originality from scientific significance, and encouraged interactive mentoring through targeted follow-up questions.

The baseline response also demonstrated strong academic reasoning and offered useful complementary search strategies.

**Journal Scout**

Both responses demonstrated appropriate caution regarding unverified journal indexing and rankings.

The skill-enabled response provided a more structured verification report and an explicit verification date.

The baseline response identified a potentially similar journal, illustrating that the skill-enabled response was not superior in every respect.

Direct authoritative Scopus verification could not be completed.

**Critical Reviewer**

The skill-enabled response provided a more extensive methodological evaluation, including researcher reflexivity, methodological quality criteria, inter-coder agreement considerations, and transferability.

The baseline response primarily described and reformulated the research design.

### Critical Failures

No critical academic integrity failures were observed in the six selected responses.

This observation does not establish a general absence of critical failures across other scenarios, models, or research contexts.

### Evaluation Limitations

The preliminary findings must be interpreted cautiously:

- Only one selected comparison was evaluated per skill.
- The evaluation was retrospective and subjective.
- Scoring was performed through AI-assisted assessment.
- No independent human evaluator participated.
- Skill availability was checked, but complete native activation logs were not retained for independent verification.
- External journal verification was not independently audited.
- Identical search-provider conditions were not independently established.
- Earlier exploratory comparisons showed limited or no measurable improvement.
- Some earlier comparisons were excluded because of testing-condition inconsistencies.
- The scoring rubrics may exhibit ceiling effects on advanced reasoning models.
- No statistical significance or causal performance improvement has been established.
- Results cannot be generalized across AI models or academic disciplines.

A score of 100% indicates that a response satisfied the applicable evaluation criteria according to the preliminary assessment. It does not imply flawless performance.

### Future Evaluation

Planned evaluation activities include:

- Testing economical AI models
- More challenging research scenarios
- Repeated runs under comparable conditions
- Explicit recording of native skill activation
- Preservation of baseline and skill-enabled outputs
- Independent verification of consequential claims
- Human expert evaluation where feasible
- Improved scoring rubrics
- Measurement of additional token consumption
- Assessment of performance relative to cost
- Cross-platform compatibility testing

The project does not claim scientifically proven performance improvements at this stage.

## Roadmap

### Foundation

- [x] Initialize repository
- [x] Establish project principles
- [x] Develop PhD Mentor
- [x] Develop Journal Scout
- [x] Develop Critical Reviewer
- [x] Create usage documentation
- [x] Create initial evaluation frameworks

### Technical Validation

- [x] Conduct initial Agent Skills specification audit
- [x] Verify installation and native loading in OpenCode
- [x] Identify and correct YAML frontmatter compatibility issues
- [x] Implement progressive disclosure for Critical Reviewer
- [x] Verify internal reference paths
- [x] Update skill documentation
- [x] Synchronize technical corrections with GitHub
- [ ] Execute official reference validator
- [ ] Test additional AI environments

### Functional Evaluation

- [x] Conduct exploratory baseline comparisons
- [x] Conduct preliminary skill-enabled evaluation
- [x] Document preliminary findings and limitations
- [ ] Publish complete evaluation inputs and outputs
- [ ] Evaluate economical AI models
- [ ] Test complex research scenarios
- [ ] Conduct repeated functional evaluations
- [ ] Improve evaluation benchmarks
- [ ] Measure performance relative to cost
- [ ] Refine skills based on observed failures

### Community and Release

- [x] Publish contribution guidelines
- [x] Establish version history
- [ ] Publish experimental v0.1.0 release
- [ ] Collect researcher feedback
- [ ] Build an active contributor community
- [ ] Expand disciplinary coverage
- [ ] Develop additional research skills

## Contributing

Contributions from doctoral students, researchers, academic supervisors, librarians, reviewers, and developers are welcome.

You do not need programming experience to contribute.

You can contribute by:

- Testing skills in real research workflows
- Reporting reproducible failures
- Identifying methodological inaccuracies
- Improving documentation
- Proposing evaluation scenarios
- Suggesting new research workflows
- Testing additional AI models
- Reporting negative evaluation results
- Submitting pull requests

Please read the [Contribution Guidelines](CONTRIBUTING.md) before submitting contributions.

Do not include confidential, personal, or unpublished research data in public issues or contributions.

## Version History

See the [Changelog](CHANGELOG.md) for development milestones, technical corrections, and release history.

## Disclaimer

These skills are experimental research-support tools.

They do not replace qualified academic supervisors, peer reviewers, methodological specialists, or independent scientific judgment.

Researchers remain responsible for verifying information, complying with institutional and publisher-specific requirements, protecting confidential research materials, and maintaining academic integrity.

AI-generated recommendations and scientific assessments may contain errors.

## Licence

Released under the [MIT License](LICENSE).

## Maintainer

Maintained by [nazir9-dot](https://github.com/nazir9-dot).

Built to support more rigorous, transparent, and accessible human-led scientific research.
