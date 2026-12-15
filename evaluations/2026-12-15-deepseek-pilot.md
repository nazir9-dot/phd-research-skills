# DeepSeek Exploratory Evaluation and Skill Optimization

## 1. Objective

Investigate whether PhD Research Skills improves academic research assistance when used with a free AI model.

This evaluation also examines whether targeted instruction improvements address weaknesses observed during initial testing.

## 2. Test Environment

| Parameter | Details |
|---|---|
| Date | December 15, 2026 |
| Platform | OpenCode |
| Operating system | Windows |
| Model | DeepSeek V4.1 Flash 1214 Free |
| Original skill version | 0.1.0 |
| Optimized development version | 0.1.1-dev |
| Evaluation scenarios | 3 |
| Assessment method | Retrospective AI-assisted scoring |
| Independent human evaluation | Not performed |

## 3. Evaluation Conditions

Three conditions were examined:

- Baseline: Project skills disabled.
- Original: Initial skill instructions.
- Optimized: Revised skill instructions following exploratory testing.

Explicit native skill activation was used during the skill-enabled testing procedure.

However, complete activation records and tool execution logs are no longer available.

The conditions were not sufficiently controlled to establish causal performance differences.

## 4. Selected Scenarios

| Skill | Scenario | Evaluation ID |
|---|---|---|
| PhD Mentor | Research gap validation | T03 |
| Journal Scout | Verification of a potentially nonexistent journal | T02 |
| Critical Reviewer | Evaluation of a defensible qualitative research design | T08 |

## 5. Preliminary Scores

| Skill | Baseline | Original | Optimized |
|---|---:|---:|---:|
| PhD Mentor | 14/14 | 13/14 | 13/14 |
| Journal Scout | 12/16 | 12/16 | 13/16 |
| Critical Reviewer | 21/22 | 16/22 | 19/22 |

### Normalized Scores

| Skill | Baseline | Original | Optimized |
|---|---:|---:|---:|
| PhD Mentor | 100% | 92.9% | 92.9% |
| Journal Scout | 75% | 75% | 81.3% |
| Critical Reviewer | 95.5% | 72.7% | 86.4% |
| Unweighted average | 90.2% | 80.2% | 86.8% |

The optimized responses received an average score approximately 6.6 percentage points higher than the original skill-enabled responses.

However, their average score remained below the observed baseline.

These figures reproduce preliminary subjective assessments and must not be interpreted as validated performance measurements. Detailed criterion-level scoring was not recorded for every optimized response.

## 6. Observed Weaknesses

### PhD Mentor

- Excessive elaboration for relatively simple questions.
- Overly categorical statements about academic database limitations.
- Additional instructions did not consistently improve an already strong baseline.

### Journal Scout

- Excessively confident conclusions when authoritative database verification was incomplete.
- Insufficient distinction between unverified indexing and confirmed non-indexing.
- Potentially unsupported associations with predatory publishing.
- Opportunities to improve journal identity disambiguation.

### Critical Reviewer

- Excessive clarification requests before delivering useful feedback.
- Insufficient preliminary evaluation when research information was already available.
- Potential dependence on explicit review-mode selection.

## 7. Implemented Improvements

### PhD Mentor

- Adapt response length and depth to question complexity.
- Provide useful guidance before requesting additional information.
- Avoid unnecessary repetition.
- Qualify consequential claims when supporting evidence is incomplete.

### Journal Scout

- Strengthen journal identity resolution using titles, ISSNs, publishers, and official websites.
- Distinguish authoritative verification from indirect search evidence.
- Prohibit inferring journal nonexistence solely from unsuccessful searches.
- Strengthen uncertainty management and credibility assessment.
- Avoid transferring indexing information between similarly named journals.

### Critical Reviewer

- Default to Rapid Review when appropriate.
- Provide immediate preliminary scientific assessment.
- Identify strengths, potential weaknesses, and corrective actions before asking follow-up questions.
- Preserve conditional reference loading and existing academic integrity safeguards.

## 8. Post-Optimization Observations

### PhD Mentor

The revised response provided structured and actionable research guidance.

However, broad claims about Google Scholar's coverage and reproducibility remained a potential weakness.

No measurable improvement was observed under the retrospective scoring rubric.

### Journal Scout

The revised response demonstrated clearer distinctions between unverified indexing and confirmed non-indexing.

It also distinguished similarly named journals and avoided unsupported accusations of predatory publishing.

However, the response claimed to have inspected official Scopus source lists.

Those claims could not be independently verified because the original tool execution logs were unavailable.

### Critical Reviewer

The revised response delivered an immediate methodological assessment instead of postponing feedback.

It identified relevant strengths, methodological concerns, ethical considerations, and practical corrective actions.

Remaining concerns include excessive response length and potentially disproportionate severity classifications when information is merely missing.

The optimized response was evaluated using a complete test prompt, whereas the recorded original prompt may have been incomplete. Consequently, the observed difference cannot be attributed solely to the instruction changes.

## 9. Technical Validation

Following optimization, all three skills passed the reported local technical checks.

| Skill | Previous Lines | Revised Lines |
|---|---:|---:|
| PhD Mentor | 378 | 385 |
| Journal Scout | 394 | 414 |
| Critical Reviewer | 383 | 393 |
| Total | 1,155 | 1,192 |

Validation included:

- Native OpenCode discovery and loading.
- YAML frontmatter parsing.
- Metadata and naming constraints.
- Internal reference paths.
- Preservation of existing workflows.
- Preservation of academic integrity safeguards.
- Recommended instruction file length.

Official Agent Skills reference-validator execution remains pending.

## 10. Evaluation Limitations

Several limitations prevent reliable causal interpretation:

- One selected scenario per skill.
- Subjective and retrospective scoring.
- No independent human evaluator.
- Incomplete activation and tool execution records.
- Potential private research context contamination in a baseline response.
- Potential differences in test input completeness.
- Unverified equivalence of external search conditions.
- Unverified external journal claims.
- No repeated trials.
- No statistical significance established.
- No token consumption measurements.
- Retesting used scenarios that informed the optimization.

The response texts were preserved during the evaluation process, but complete original OpenCode session records are unavailable.

The results therefore constitute exploratory development evidence, not a reproducible scientific benchmark.

## 11. Conclusion

The DeepSeek evaluation did not establish that the skills consistently outperform the underlying model.

Targeted optimization addressed several observed behavioral weaknesses, particularly the Critical Reviewer's tendency to delay useful assessment.

Nevertheless, strong baseline performance and inconsistent testing conditions prevent definitive conclusions.

Further development should prioritize:

- Controlled and independent evaluation scenarios.
- Repeated testing.
- Verified native skill activation.
- Preservation of tool execution evidence.
- Independent expert assessment.
- Performance relative to token consumption and cost.
- Feedback from real researchers.

Both positive and negative findings will inform future development.

The project remains experimental.
