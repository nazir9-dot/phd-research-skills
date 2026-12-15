# PhD Research Skills

![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Status](https://img.shields.io/badge/status-experimental-orange)
![Agent Skills](https://img.shields.io/badge/standard-Agent%20Skills-purple)
![OpenCode](https://img.shields.io/badge/OpenCode-verified-brightgreen)
![Skills CLI](https://img.shields.io/badge/Skills%20CLI-installation%20verified-brightgreen)

Open-source AI agent skills for doctoral researchers.

Structured, evidence-based workflows for research planning, literature reviews, journal selection, and independent scientific evaluation.

Designed to support researchers across disciplines while preserving intellectual independence, scientific rigor, and academic integrity.

**Current release:** [v0.1.0 — Experimental](https://github.com/nazir9-dot/phd-research-skills/releases/tag/v0.1.0)

## Quick Installation

Install all three skills using the [Skills CLI](https://skills.sh/):

```bash
npx skills add nazir9-dot/phd-research-skills
```

Run the command from your research project's root directory, select your preferred AI agent, and choose the appropriate installation scope.

### OpenCode on Windows

The following installation command has been successfully tested in Windows PowerShell:

```powershell
npx.cmd skills add nazir9-dot/phd-research-skills --skill "*" --agent opencode --copy
```

When prompted, select **Project** as the installation scope.

This installs all three skills into your project's `.agents/skills/` directory:

```text
your-project/
└── .agents/
    └── skills/
        ├── phd-mentor/
        ├── journal-scout/
        └── critical-reviewer/
```

The optional `find-skills` skill is not required.

### Install an Individual Skill

```bash
npx skills add nazir9-dot/phd-research-skills --skill phd-mentor
```

Replace `phd-mentor` with `journal-scout` or `critical-reviewer` as needed.

### Preview Available Skills

```bash
npx skills add nazir9-dot/phd-research-skills --list
```

This lists the available skills without installing them into your project.

### Verify Installation

Open your project in OpenCode and use the following prompt:

> List all currently available skills using your native skill discovery mechanism.

To verify explicit loading:

> Load phd-mentor, journal-scout, and critical-reviewer using the native skill tool. Confirm successful loading and report their source paths.

Always review skill instructions before installation and use.

## Available Skills

| Skill | Purpose | Evaluation Scenarios |
|---|---|---:|
| [PhD Mentor](skills/phd-mentor/) | Doctoral mentorship, research strategy, literature reviews, and methodology | 10 |
| [Journal Scout](skills/journal-scout/) | Journal discovery, indexing verification, publication fees, and credibility assessment | 12 |
| [Critical Reviewer](skills/critical-reviewer/) | Independent scientific evaluation, methodological criticism, and simulated peer review | 15 |
| **Total** | | **37** |

Each skill includes dedicated instructions, documentation, and an evaluation framework.

Technical compatibility has been demonstrated in the tested Windows OpenCode environment. General improvements in research performance have not yet been established.

## What the Skills Do

### PhD Mentor

Supports doctoral researchers throughout the research process:

- Research planning and doctoral strategy.
- Research question and hypothesis development.
- Literature review and research gap identification.
- Theory selection and conceptual frameworks.
- Qualitative, quantitative, and mixed-methods research design.
- Research progress and publication planning.
- Academic integrity and scientific reasoning.

Example prompt:

> Help me refine my doctoral research question and develop a scientifically coherent research strategy.

[View PhD Mentor documentation](skills/phd-mentor/README.md)

### Journal Scout

Supports evidence-based academic publication decisions:

- Journal discovery and manuscript fit.
- Verification of indexing and ranking claims.
- Publication fees and open-access policies.
- Journal identity and credibility assessment.
- Submission requirements.
- Calls for papers and special issues.
- Publication strategy and journal comparisons.
- Transparent handling of incomplete or unavailable verification.

Example prompt:

> Identify journals suitable for my manuscript, verify their current indexing, and prioritize journals without mandatory publication fees.

[View Journal Scout documentation](skills/journal-scout/README.md)

### Critical Reviewer

Provides independent and constructive scientific criticism:

- Research proposal and manuscript evaluation.
- Theoretical and conceptual assessment.
- Methodological criticism.
- Identification of unsupported assumptions.
- Scientific reasoning and evidence evaluation.
- Simulated peer review.
- Publication and doctoral defense preparation.
- Prioritized recommendations for improvement.

Example prompt:

> Critically evaluate my research methodology, challenge unsupported assumptions, and identify essential revisions.

[View Critical Reviewer documentation](skills/critical-reviewer/README.md)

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

The three skills are complementary but can also be installed and used independently.

## Purpose and Principles

PhD Research Skills aims to address recurring weaknesses in AI-assisted academic research:

- Fabricated references and unsupported scientific claims.
- Excessive agreement with researchers.
- Weak methodological reasoning.
- Premature claims of research originality.
- Outdated or insufficiently verified journal information.
- Inappropriate confidence when evidence is incomplete.

The project is built around five principles:

1. Scientific rigor and evidence verification.
2. Intellectual independence and critical thinking.
3. Academic integrity and human oversight.
4. Transparency about uncertainty and limitations.
5. Reproducibility and portability.

Whether structured skill instructions consistently improve economical or advanced AI models remains an open research question.

## Manual Installation

The project follows the [Agent Skills open standard](https://agentskills.io/).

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

Open your project in OpenCode and verify native skill discovery.

For additional information, consult the [official OpenCode skills documentation](https://opencode.ai/docs/skills/).

### Other AI Environments

Use the Skills CLI or copy the complete skill directories into the location supported by your AI environment.

Follow the official installation documentation of your chosen agent.

Successful installation and native loading in additional environments have not yet been independently tested.

## Compatibility

| Environment | Validation Status |
|---|---|
| OpenCode — Windows | Discovery, installation, and native loading verified |
| Vercel Skills CLI | Discovery and project-level installation verified |
| OpenAI Codex | Testing pending |
| Claude Code | Testing pending |
| Linux and macOS | Testing pending |
| Other Agent Skills-compatible environments | Not evaluated |

### Verified Installation Environment

Installation testing completed on December 15, 2026.

| Component | Tested Configuration |
|---|---|
| Operating system | Windows |
| Node.js | 24.21.0 |
| npm | 11.19.0 |
| Skills CLI | 1.11.0 |
| AI agent | OpenCode |
| Installation scope | Project |
| Installation method | Copy |
| Installation directory | `.agents/skills/` |

Validation results:

- [x] Public GitHub repository cloned successfully through Skills CLI.
- [x] All three skills discovered.
- [x] All three skills installed successfully.
- [x] Supporting reference files preserved.
- [x] Native OpenCode discovery confirmed.
- [x] All three skills loaded successfully using the native skill tool.
- [x] Version 0.1.0 confirmed through the installed skill documentation.
- [x] Installation performed in an isolated test project.

These results establish technical installation compatibility in the tested environment, not scientific effectiveness or universal platform compatibility.

Some workflows require browsing, document access, or academic database access. These capabilities are not bundled with the skills.

## Repository Structure

```text
phd-research-skills/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── evaluations/
│   ├── 2026-12-15-opencode-pilot.md
│   └── 2026-12-15-deepseek-pilot.md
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

The skills are structured around the [Agent Skills specification](https://agentskills.io/).

Their design includes:

- YAML frontmatter.
- Defined activation contexts.
- Structured operational instructions.
- Academic integrity safeguards.
- Relative supporting-reference paths.
- Progressive disclosure.
- Conditional access to detailed evaluation criteria.

### Progressive Disclosure

Critical Reviewer separates its core instructions from detailed supporting evaluation checklists:

- Conceptual and theoretical evaluation.
- Methodological evaluation.
- Scientific reasoning, results, and publication readiness.

The initial refactoring reduced its main instruction file from 598 to 383 lines. Subsequent targeted improvements brought it to 393 lines.

Detailed evaluation instructions were retained across the main file and supporting references.

Actual token savings, conditional reference-loading behavior, and functional equivalence have not yet been comprehensively measured.

### Technical Validation

| Skill | Instruction File Length |
|---|---:|
| PhD Mentor | 385 lines |
| Journal Scout | 414 lines |
| Critical Reviewer | 393 lines |

All three main instruction files remain below the recommended 500-line guideline.

Reported technical checks included:

- YAML frontmatter parsing.
- Skill naming and metadata constraints.
- UTF-8 encoding.
- Internal reference paths.
- Native discovery and loading.
- Skills CLI installation.
- Preservation of supporting files.

No mandatory specification violations were identified during the initial technical audit.

Execution of the official Agent Skills reference validator remains pending. These checks do not constitute official certification.

## Evaluation Frameworks

The repository includes 37 proposed evaluation scenarios.

| Skill | Evaluation Framework |
|---|---|
| PhD Mentor | [10 scenarios](skills/phd-mentor/tests/evaluation.md) |
| Journal Scout | [12 scenarios](skills/journal-scout/tests/evaluation.md) |
| Critical Reviewer | [15 scenarios](skills/critical-reviewer/tests/evaluation.md) |

The evaluation frameworks cover:

- Scientific accuracy.
- Methodological rigor.
- Critical reasoning.
- Evidence verification.
- Academic integrity.
- Practical usefulness.
- Transparency and uncertainty management.
- Disciplinary adaptation.
- Baseline comparisons and failure reporting.

The frameworks represent proposed evaluation plans. Not all 37 scenarios have been executed.

## Exploratory Evaluation

Initial exploratory evaluations were conducted on December 15, 2026, using OpenCode on Windows.

Full reports:

- [GPT-6.1 Sol exploratory pilot](evaluations/2026-12-15-opencode-pilot.md)
- [DeepSeek exploratory evaluation and optimization](evaluations/2026-12-15-deepseek-pilot.md)

Historical version identifiers are preserved in the reports. The `0.1.1-dev` identifier refers to an internal optimization iteration preceding the first tagged release, v0.1.0.

### GPT-6.1 Sol

Three selected scenarios compared baseline and skill-enabled responses.

| Skill | Baseline | Skill-enabled |
|---|---:|---:|
| PhD Mentor | 11/14 (78.6%) | 14/14 (100%) |
| Journal Scout | 14/16 (87.5%) | 15/16 (93.8%) |
| Critical Reviewer | 18/22 (81.8%) | 22/22 (100%) |
| **Unweighted average** | **82.6%** | **97.9%** |

The selected responses received higher retrospective scores under the skill-enabled condition.

Observed differences included:

- More structured research documentation guidance.
- Clearer reporting of journal verification limitations.
- More extensive methodological evaluation.

However, baseline responses also provided valuable complementary guidance.

Earlier comparisons produced ties or limited improvements. Some comparisons were excluded because skill activation, prior context, or search conditions were inconsistent.

External claims were not independently audited.

These preliminary results do not establish causal performance improvements.

### DeepSeek V4.1 Flash 1214 Free

The same three scenario types were examined using baseline, original, and optimized instructions.

| Skill | Baseline | Original | Optimized |
|---|---:|---:|---:|
| PhD Mentor | 14/14 | 13/14 | 13/14 |
| Journal Scout | 12/16 | 12/16 | 13/16 |
| Critical Reviewer | 21/22 | 16/22 | 19/22 |
| **Unweighted normalized average** | **90.2%** | **80.2%** | **86.8%** |

Targeted optimization increased the observed skill-enabled average by approximately 6.6 percentage points.

**However, the optimized average remained below the observed baseline.**

Key observations:

- **PhD Mentor:** No measured improvement following optimization. Broad claims about Google Scholar coverage and reproducibility remained a concern.
- **Journal Scout:** Improved handling of uncertainty and journal identity disambiguation. However, claimed inspection of official Scopus lists could not be independently verified because original tool execution logs were unavailable.
- **Critical Reviewer:** Provided immediate scientific assessment rather than postponing feedback. Excessive length and potentially disproportionate severity classifications remained concerns. Original and optimized prompts may also have differed in completeness.

The retained optimizations target these weaknesses without establishing general superiority over the underlying model.

### Evaluation Limitations

The results must be interpreted cautiously:

- Only one selected scenario per skill in each model evaluation.
- Subjective and retrospective AI-assisted scoring.
- Incomplete criterion-level scoring for some optimized responses.
- No independent human evaluator.
- No repeated trials.
- Potential rubric ceiling effects.
- Incomplete native activation records.
- Missing DeepSeek tool execution and session logs.
- Potential private research context contamination.
- Possible differences in input completeness.
- Unverified equivalence of external search conditions.
- External journal claims not independently audited.
- Retesting reused scenarios that informed optimization.
- No token consumption or cost measurements.
- No statistical significance or causal improvement established.

A perfect rubric score does not demonstrate flawless scientific performance.

The reports constitute exploratory development evidence, not reproducible scientific benchmarks.

Both favorable and unfavorable findings are retained to support transparent future development.

## Roadmap

### Initial Development and Release

- [x] Develop three founding research skills.
- [x] Document 37 proposed evaluation scenarios.
- [x] Complete initial technical audit.
- [x] Verify native OpenCode discovery and loading.
- [x] Conduct GPT-6.1 Sol exploratory evaluation.
- [x] Conduct DeepSeek exploratory evaluation.
- [x] Implement targeted instruction improvements.
- [x] Publish evaluation reports and limitations.
- [x] Publish experimental v0.1.0.
- [x] Verify Skills CLI discovery and installation.
- [x] Verify native OpenCode loading after CLI installation.
- [x] Document quick installation instructions.

### Compatibility and Scientific Evaluation

- [ ] Execute the official Agent Skills reference validator.
- [ ] Test OpenAI Codex compatibility.
- [ ] Test Claude Code compatibility.
- [ ] Test installation on Linux and macOS.
- [ ] Verify conditional reference-loading behavior.
- [ ] Improve evaluation protocols and scoring rubrics.
- [ ] Conduct controlled comparisons using fresh sessions and identical prompts.
- [ ] Preserve activation, tool execution, and response records.
- [ ] Conduct repeated evaluations on independent scenarios.
- [ ] Evaluate additional economical and advanced AI models.
- [ ] Obtain independent researcher and expert assessments.
- [ ] Measure token consumption and performance relative to cost.

### Community and Future Development

- [ ] Collect feedback from doctoral researchers and academic professionals.
- [ ] Improve documentation based on real user experience.
- [ ] Expand evaluation scenarios across academic disciplines.
- [ ] Encourage reproducible issue reports and external contributions.
- [ ] Explore additional research skills based on demonstrated needs.

Future development will prioritize demonstrated research value over unnecessary feature expansion.

## Contributing

Contributions are welcome from doctoral researchers, supervisors, librarians, academic reviewers, developers, and AI practitioners.

Programming experience is not required.

Useful contributions include:

- Reproducible failure reports.
- Scientific or methodological corrections.
- Improved skill instructions.
- New evaluation scenarios.
- Cross-platform compatibility testing.
- Independent model evaluations.
- Positive and negative research outcomes.
- Documentation improvements.

Please read the [Contribution Guidelines](CONTRIBUTING.md).

Use [GitHub Issues](https://github.com/nazir9-dot/phd-research-skills/issues) to report problems or suggest improvements.

Do not include confidential, personal, or unpublished research data in public contributions.

## Support the Project

If you find these skills useful:

- Star the repository.
- Share it with researchers and academic colleagues.
- Report your experiences and limitations.
- Contribute improvements or evaluation scenarios.

Genuine feedback is more valuable than download counts or repository popularity.

## Version History

See the [Changelog](CHANGELOG.md) for development milestones, technical improvements, and release history.

Official releases are available on the [GitHub Releases page](https://github.com/nazir9-dot/phd-research-skills/releases).

## Disclaimer

PhD Research Skills is an experimental open-source project.

AI-generated research assistance may contain errors, incomplete information, fabricated references, or inappropriate methodological recommendations.

These skills do not replace academic supervisors, peer reviewers, methodological specialists, or independent scientific judgment.

Researchers remain responsible for:

- Verifying consequential claims and references.
- Protecting confidential research materials.
- Complying with institutional and publisher policies.
- Disclosing AI assistance where required.
- Maintaining academic integrity.
- Making independent scientific decisions.

## License

Released under the [MIT License](LICENSE).

Free to use, modify, and distribute under the terms of the license.

## Maintainer

Maintained by [nazir9-dot](https://github.com/nazir9-dot).

Built to support more rigorous, transparent, and accessible human-led scientific research.
