
# PhD Research Skills

![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-0.1.0--dev-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Agent Skills](https://img.shields.io/badge/standard-Agent%20Skills-purple)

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

All three skills have initial implementations and documentation.

Functional testing and compatibility validation are in progress or pending.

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

PhD Research Skills addresses these risks through structured workflows, explicit verification requirements, academic integrity safeguards, and documented evaluation protocols.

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

Copy the desired skill directory into the supported skills directory of your AI environment.

Follow the official installation documentation for your platform.

## Target Environments

| Environment | Compatibility Status |
|---|---|
| OpenCode | Testing pending |
| OpenAI Codex | Testing pending |
| Claude Code | Testing pending |
| Other Agent Skills-compatible environments | Not evaluated |

Compatibility is not claimed until verified through practical testing.

Some workflows require browsing capabilities, document access, or academic database access.

These capabilities are not bundled with the skills.

## Repository Structure

```text
phd-research-skills/
├── README.md
├── LICENSE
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
        └── tests/
            └── evaluation.md
```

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
- Repeated testing
- Cross-platform evaluation
- Failure documentation
- Continuous improvement

No performance improvement has yet been demonstrated through completed testing.

Evaluation results will be published transparently, including negative results and observed limitations.

## Roadmap

### Foundation

- [x] Initialize repository
- [x] Establish project principles
- [x] Develop PhD Mentor
- [x] Develop Journal Scout
- [x] Develop Critical Reviewer
- [x] Create usage documentation
- [x] Create initial evaluation frameworks

### Validation

- [ ] Validate Agent Skills specification compliance
- [ ] Test installation in OpenCode
- [ ] Execute baseline comparisons
- [ ] Evaluate skill-enabled performance
- [ ] Refine instructions based on observed failures
- [ ] Test additional AI environments

### Community and Release

- [ ] Publish contribution guidelines
- [ ] Establish version history
- [ ] Publish v0.1.0
- [ ] Collect researcher feedback
- [ ] Expand disciplinary coverage
- [ ] Improve evaluation benchmarks

## Contributing

Contributions from doctoral students, researchers, academic supervisors, librarians, reviewers, and developers are welcome.

You can contribute by:

- Testing skills in real research workflows
- Reporting reproducible failures
- Identifying methodological inaccuracies
- Improving documentation
- Proposing evaluation scenarios
- Suggesting new research workflows
- Submitting pull requests

Please do not include confidential, personal, or unpublished research data in public issues or contributions.

## Disclaimer

These skills are experimental research-support tools.

They do not replace qualified academic supervisors, peer reviewers, methodological specialists, or independent scientific judgment.

Researchers remain responsible for verifying information, complying with institutional requirements, and maintaining academic integrity.

## Licence

Released under the [MIT License](LICENSE).

## Maintainer

Maintained by [nazir9-dot](https://github.com/nazir9-dot).
