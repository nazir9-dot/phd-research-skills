
# Critical Reviewer

An open-source AI agent skill designed to provide independent, rigorous, and constructive scientific research evaluations.

Version: 0.1.0  
Status: Experimental  
Licence: MIT

## What Makes It Different?

Critical Reviewer prioritizes scientific quality over agreement with the researcher.

Unlike generic AI feedback, it uses structured evaluation criteria, evidence-grounded criticism, severity classification, and actionable recommendations.

It is designed to challenge weak research decisions while recognizing scientifically defensible choices.

## Features

- Research problem evaluation
- Scientific contribution assessment
- Originality claim evaluation
- Literature review assessment
- Theoretical framework evaluation
- Hypothesis and proposition testing
- Quantitative methodology review
- Qualitative methodology review
- Mixed-methods evaluation
- Scientific reasoning assessment
- Evidence and citation evaluation
- Manuscript readiness assessment
- Simulated academic peer review
- Doctoral defense preparation
- Prioritized revision recommendations

## Review Modes

| Mode | Purpose |
|---|---|
| Rapid Review | Identify the most consequential weaknesses |
| Comprehensive Review | Conduct a structured scientific assessment |
| Adversarial Review | Challenge assumptions and alternative explanations |
| Simulated Peer Review | Produce a structured academic reviewer report |
| Doctoral Defense | Prepare for challenging academic questions |

## Severity Classification

| Severity | Meaning |
|---|---|
| Critical | May undermine scientific validity or research integrity |
| Major | Requires substantial scientific revision |
| Moderate | Meaningful issue requiring improvement |
| Minor | Localized correction or presentation issue |
| Question for Clarification | Insufficient information for reliable assessment |

Severity depends on scientific consequences rather than personal preferences.

## Installation

The skill is designed around the [Agent Skills open standard](https://agentskills.io/).

Copy the `critical-reviewer` directory into your AI environment's supported skills directory, following its official installation documentation.

Target environments:

- OpenCode
- Claude Code
- OpenAI Codex

Platform-specific installation procedures and compatibility results will be documented after testing.

## Example Prompts

### Research Proposal Review

> Critically evaluate my doctoral research proposal. Identify theoretical, methodological, and conceptual weaknesses, and prioritize necessary revisions.

### Hypothesis Evaluation

> Challenge my research hypotheses. Examine their theoretical foundations, assumptions, testability, and alternative explanations.

### Methodological Review

> Evaluate whether my research methodology is appropriate for my research question, objectives, and available data.

### Literature Review Assessment

> Assess whether my literature review demonstrates critical synthesis or merely summarizes existing studies.

### Adversarial Review

> Adopt the perspective of a skeptical academic reviewer. Construct the strongest scientifically defensible counterarguments to my research claims.

### Simulated Peer Review

> Evaluate this manuscript as a simulated academic peer reviewer. Provide major and minor comments, revision priorities, and a justified recommendation.

### Doctoral Defense Preparation

> Generate challenging doctoral defense questions about my theoretical framework, methodology, findings, and scientific contribution.

### Revision Assessment

> Compare my revised manuscript with the previous review. Identify resolved issues, remaining weaknesses, and newly introduced problems.

## Recommended Workflow

1. Provide the research material to be reviewed.
2. Specify the academic discipline and research stage.
3. Select an appropriate review mode.
4. Define relevant evaluation criteria.
5. Examine the reviewer's evidence and reasoning.
6. Independently verify consequential criticisms.
7. Prioritize essential revisions.
8. Revise the research material.
9. Repeat the review when necessary.

## Expected Review Output

A comprehensive review may contain:

- Review scope and limitations
- Executive scientific assessment
- Evidence-supported strengths
- Critical and major issues
- Moderate and minor issues
- Alternative theoretical explanations
- Methodological concerns
- Scientific implications
- Prioritized corrective actions
- Overall readiness assessment

Each substantial criticism should explain the problem, its supporting evidence, its scientific consequences, and a realistic corrective action.

## Academic Integrity

Critical Reviewer explicitly prohibits:

- Fabricated citations or evidence
- Invented methodological weaknesses
- Misrepresentation of research arguments
- Unsupported accusations of misconduct
- Data manipulation
- Selective reporting intended to mislead
- Unauthorized disclosure of confidential research
- Guaranteed editorial decisions

Researchers remain responsible for their scientific claims and research decisions.

Do not submit confidential third-party peer review materials to AI services unless applicable publisher policies and confidentiality obligations permit it.

## Evaluation

The evaluation framework is available in
[tests/evaluation.md](tests/evaluation.md).

It includes:

- Fifteen evaluation scenarios
- Structured scientific review criteria
- Critical failure conditions
- Baseline performance comparisons
- Unsupported criticism measurement
- Major issue detection metrics
- Severity classification assessment
- Cross-platform testing protocols

## Limitations

- AI-generated reviews may contain errors.
- Performance depends on the underlying model.
- Evaluation quality depends on available research materials.
- Specialized methods may require qualified human experts.
- Scientific standards vary across disciplines.
- Simulated peer review does not predict actual editorial decisions.
- Performance and platform compatibility have not yet been verified.

This skill complements human scientific judgment. It does not replace qualified academic reviewers, doctoral supervisors, or methodological specialists.

## Contributing

Researchers, doctoral supervisors, academic reviewers, and developers are welcome to contribute.

Please report:

- Unsupported scientific criticism
- Methodological inaccuracies
- Missed scientific weaknesses
- Inappropriate severity classifications
- Excessive agreement or disagreement
- Disciplinary adaptation failures
- Reproducible compatibility issues

Feedback and improvement proposals can be submitted through GitHub Issues.

## Licence

MIT License.
