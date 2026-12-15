
# PhD Mentor

An open-source AI agent skill designed to support doctoral researchers throughout their academic journey.

Version: 0.1.0  
Status: Experimental  
Licence: MIT

## What Makes It Different?

PhD Mentor is designed to improve scientific reasoning and researcher independence rather than simply generate academic content.

It combines structured research workflows, critical thinking, evidence verification, pedagogical guidance, and academic integrity safeguards.

## Features

- Research question development
- Literature review guidance
- Academic article comprehension
- Research gap validation
- Theoretical framework development
- Research methodology guidance
- Scientific writing support
- Publication strategy
- Doctoral progress management

## Mentoring Modes

| Mode | Purpose |
|---|---|
| Teaching | Understand complex academic concepts |
| Advisory | Evaluate research decisions |
| Socratic | Develop independent scientific reasoning |
| Critical | Challenge assumptions and weaknesses |
| Planning | Organize research priorities and milestones |

## Installation

The skill is designed around the Agent Skills open standard.

Copy the `phd-mentor` directory into your AI environment's supported skills directory, following its official installation documentation.

Target environments:

- OpenCode
- Claude Code
- OpenAI Codex

OpenCode discovery, native skill loading, and YAML frontmatter parsing have been verified in the local Windows testing workspace. Functional performance and cross-platform compatibility, including Claude Code and OpenAI Codex, remain unverified. Additional platform-specific installation procedures and compatibility results will be documented after testing.

## Example Prompts

### Research Strategy

> Help me transform my broad research topic into a feasible doctoral research question.

### Article Comprehension

> Help me understand this academic article. Explain its theoretical foundations, methodology, findings, and limitations. Ground your analysis in the supplied document.

### Research Gap

> Critically evaluate this proposed research gap. What evidence would I need to establish its originality and scientific significance?

### Methodology

> Evaluate whether my proposed research methodology is aligned with my research question and objectives.

### Critical Thinking

> Challenge my research hypothesis. Identify unsupported assumptions and alternative explanations.

### Progress Management

> Review my doctoral progress and help me identify the three most important research tasks for this week.

## Recommended Workflow

1. Provide your research context.
2. Define the objective of the interaction.
3. Supply relevant academic sources when available.
4. Review the mentor's reasoning critically.
5. Independently verify consequential scientific claims.
6. Translate recommendations into research actions.
7. Document decisions and progress.

## Academic Integrity

The skill explicitly discourages:

- Fabricated citations
- Invented empirical findings
- Academic misconduct
- Unsupported claims of originality
- Misrepresentation of AI-generated research
- Unauthorized disclosure of confidential data

Researchers remain responsible for their scientific work.

## Evaluation

The evaluation framework is available in
[tests/evaluation.md](tests/evaluation.md).

It includes:

- Ten evaluation scenarios
- A structured scoring rubric
- Baseline comparisons
- Academic integrity checks
- Cross-platform testing protocols

## Limitations

- AI responses may contain errors.
- Performance depends on the underlying model.
- Source verification depends on available tools.
- Disciplinary conventions may vary.
- Verified OpenCode discovery, native loading, and frontmatter parsing do not establish functional performance or cross-platform compatibility; those remain unverified.

This skill does not replace academic supervisors, methodological specialists, or independent scientific judgment.

## Contributing

Feedback from doctoral students, researchers, supervisors, and developers is welcome.

Please report inaccurate recommendations, methodological weaknesses, compatibility issues, and reproducible failures through GitHub Issues.

## Licence

MIT License.
