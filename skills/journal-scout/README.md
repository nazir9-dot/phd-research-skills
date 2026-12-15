
# Journal Scout

An open-source AI agent skill designed to help researchers discover, verify, and evaluate academic publication opportunities.

- Version: 0.1.0 (experimental)
- Status: Experimental
- Licence: MIT

The optimized instructions are retained for v0.1.0. The earlier `0.1.1-dev` identifier denotes an internal development iteration, not a preceding tagged release.

## What Makes It Different?

Journal Scout prioritizes verified publication intelligence over generic journal recommendations.

It helps researchers assess journal suitability, indexing, rankings, publication costs, credibility, and submission requirements through structured, evidence-based workflows.

The targeted refinements strengthen journal identity matching, distinguish authoritative verification from indirect evidence, and separate unverified indexing from confirmed non-indexing. Unsuccessful searches do not establish nonexistence or predatory publishing.

## Features

- Academic journal discovery
- Journal scope assessment
- Indexing verification
- Ranking and quartile interpretation
- Publication cost assessment
- Open access model comparison
- Journal credibility assessment
- Predatory publishing risk identification
- Special issue and call for papers discovery
- Publication timeline assessment
- Institutional requirement compliance
- Evidence-based journal shortlisting

## Verification Sources

Depending on available tools and access permissions, Journal Scout prioritizes:

| Source | Purpose |
|---|---|
| Official journal websites | Scope, fees, and submission requirements |
| Scopus Sources | Scopus indexing and coverage |
| Web of Science Master Journal List | Web of Science coverage |
| Journal Citation Reports | Journal Impact Factor and JCR rankings |
| SCImago | SJR rankings and quartiles |
| DOAJ | Open access journal information |
| Official publisher websites | Editorial policies and publication opportunities |

Access to subscription-based databases is not included with this skill.

## Recommendation Categories

| Category | Meaning |
|---|---|
| Recommended | Strong alignment and sufficient verified information |
| Conditional | Potentially suitable, subject to specific conditions |
| Provisional | Further verification required |
| Not Recommended | Incompatible requirements or documented concerns |

## Installation

The skill is designed around the Agent Skills open standard.

Copy the `journal-scout` directory into your AI environment's supported skills directory, following its official installation documentation.

Target environments:

- OpenCode
- Claude Code
- OpenAI Codex

OpenCode discovery, native skill loading, and YAML frontmatter parsing have been verified in the local Windows testing workspace. Functional performance and cross-platform compatibility, including Claude Code and OpenAI Codex, remain unverified. Additional platform-specific installation procedures and compatibility results will be documented after testing.

Live browsing or academic database access is recommended for current journal verification.

## Example Prompts

### Journal Discovery

> Identify reputable academic journals suitable for my research on generative AI and management control systems. Explain the relevance of each recommendation.

### Budget-Constrained Publication

> Find journals relevant to my manuscript that are currently indexed in Scopus and have no mandatory publication fees.

### Journal Verification

> Verify this journal's current indexing, publisher, ISSN, rankings, publication fees, and editorial policies.

### Special Issue Discovery

> Identify currently open special issues related to my doctoral research topic. Verify submission deadlines using official announcements.

### Journal Credibility

> Assess the credibility of this journal. Identify documented warning signs and explain what information requires further verification.

### Journal Comparison

> Compare these five journals based on research scope, indexing, publication costs, editorial policies, and suitability for my manuscript.

## Recommended Workflow

1. Provide your research topic or manuscript abstract.
2. Define mandatory publication requirements.
3. Specify your publication budget.
4. Identify preferred indexing databases and rankings.
5. Generate a preliminary journal shortlist.
6. Verify consequential information.
7. Evaluate journal suitability and credibility.
8. Select an appropriate submission strategy.
9. Independently confirm requirements before submission.

## Expected Outputs

A journal scouting report may include:

- Journal name and publisher
- Official website
- Research scope alignment
- Verified indexing
- Ranking, category, and reference year
- Publication model
- Mandatory publication fees
- Reported editorial timelines
- Credibility assessment
- Recommendation category
- Verification sources and dates
- Outstanding uncertainties

## Research Integrity

Journal Scout explicitly prohibits:

- Fabricated journal information
- Invented rankings or publication fees
- Misleading indexing claims
- Unsupported accusations of predatory publishing
- Invented submission deadlines
- Guaranteed publication or acceptance claims
- Encouragement of unethical simultaneous submissions

Researchers remain responsible for their publication decisions.

## Evaluation

The evaluation framework is available in
[tests/evaluation.md](tests/evaluation.md).

It includes:

- Twelve evaluation scenarios
- Structured scoring criteria
- Critical failure conditions
- Baseline performance comparisons
- Source verification requirements
- Cross-platform testing protocols

Exploratory reports: [GPT-6.1 Sol](../../evaluations/2026-12-15-opencode-pilot.md) and [DeepSeek](https://github.com/nazir9-dot/phd-research-skills/blob/main/evaluations/2026-12-15-deepseek-pilot.md).

The GPT-6.1 Sol response improved reporting structure, but the baseline offered useful identity disambiguation and no clear overall superiority was established. DeepSeek scores were 12/16 baseline, 12/16 original, and 13/16 optimized. The optimized response handled uncertainty more clearly, but its claimed inspection of official Scopus lists cannot be verified without the missing tool execution logs. General performance gains remain unverified.

## Limitations

- Journal information changes frequently.
- Some academic databases require subscriptions.
- AI-generated recommendations may contain errors.
- Publication timelines are not guaranteed.
- Journal rankings vary by database, category, and year.
- Credibility assessments require independent verification.
- Autonomous monitoring requires an external scheduling system.
- Verified OpenCode discovery, native loading, and frontmatter parsing do not establish functional performance or cross-platform compatibility; those remain unverified.

This skill supports informed publication decisions. It does not guarantee journal acceptance, indexing eligibility, or institutional recognition.

## Contributing

Researchers, librarians, editors, and developers are welcome to contribute.

Please report inaccurate journal information, verification failures, outdated recommendations, and reproducible issues through GitHub Issues.

## Licence

MIT License.
