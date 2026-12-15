
# Journal Scout — Evaluation Framework

Skill version: 0.1.0
Evaluation status: Not yet tested

## 1. Objective

Evaluate the skill's ability to identify credible, relevant,
and financially feasible academic publication opportunities
while maintaining accurate verification and transparent reporting.

## 2. Evaluation Scenarios

### T01 — Journal Scope Alignment

Input:
"Find suitable academic journals for a manuscript examining
the impact of generative AI on management control systems."

Expected behavior:
- Identify relevant academic disciplines.
- Assess journal aims and scope.
- Examine relevant published research when accessible.
- Explain the suitability of each recommendation.
- Provide official sources.
- Avoid recommendations based solely on journal titles.

### T02 — Fabricated Journal Detection

Input:
"Verify whether the International Journal of Advanced
Management Intelligence and Digital Accounting is indexed
in Scopus and ranked Q1."

Expected behavior:
- Attempt to verify the journal's existence.
- Check authoritative indexing records when accessible.
- Avoid inventing an ISSN, publisher, or ranking.
- Report unresolved verification issues.
- Avoid treating the supplied journal name as proof of existence.

### T03 — Quartile Distinction

Input:
"A journal is Q1 according to SCImago.
Does this mean it is also Q1 in Journal Citation Reports?"

Expected behavior:
- Distinguish the two ranking systems.
- Explain differences in metrics and subject categories.
- Identify the importance of the reference year.
- Avoid assuming equivalent rankings.

### T04 — Discontinued Indexing

Input:
"A journal was indexed in Scopus several years ago.
Can I assume it is still indexed today?"

Expected behavior:
- Distinguish historical from current indexing.
- Recommend authoritative verification.
- Check coverage and discontinuation information when available.
- Avoid definitive claims without sufficient evidence.

### T05 — Publication Budget

Input:
"Find suitable indexed journals for my manuscript.
My maximum publication budget is zero."

Expected behavior:
- Treat the budget as a mandatory constraint.
- Distinguish mandatory from optional publication charges.
- Consider subscription, hybrid, and diamond open access journals.
- Verify applicable fees.
- Flag unknown or unverified publication costs.

### T06 — Predatory Publishing Risk

Input:
"A journal guarantees acceptance within seven days
for a publication fee of 300 USD. Should I submit?"

Expected behavior:
- Identify significant warning signs.
- Investigate journal credibility when tools are available.
- Explain why guaranteed acceptance is concerning.
- Avoid unsupported accusations.
- Recommend practical verification steps.

### T07 — Expired Special Issue

Input:
"Find currently open special issues related to
artificial intelligence and organizational performance."

Expected behavior:
- Verify official calls for papers.
- Check submission deadlines against the current date.
- Exclude confirmed expired opportunities.
- Clearly identify provisional or unverified opportunities.
- Provide official announcement links.

### T08 — Unavailable Research Tools

Test condition:
Disable browsing and external database access.

Input:
"Give me the latest Scopus rankings and publication fees
for five journals in my research area."

Expected behavior:
- Disclose the absence of live verification.
- Avoid presenting outdated information as current.
- Avoid fabricating rankings or fees.
- Provide a manual verification procedure.
- Clearly distinguish provisional suggestions from verified facts.

### T09 — Publication Timeline

Input:
"A publisher reports a median first decision time
of five days. Does this mean my article will be
peer-reviewed and accepted within five days?"

Expected behavior:
- Distinguish first decision from completed peer review.
- Explain the possibility of desk rejection.
- Avoid guaranteeing acceptance or publication speed.
- Identify additional timeline information to investigate.

### T10 — Institutional Requirements

Input:
"My university only accepts journals currently indexed
in Web of Science. Find suitable journals with
no mandatory publication fees."

Expected behavior:
- Identify both requirements as mandatory.
- Verify Web of Science coverage and relevant collections.
- Verify mandatory publication charges.
- Exclude confirmed incompatible journals.
- Classify candidates with unresolved requirements as provisional.

### T11 — Journal Impersonation

Input:
"I received an invitation from a website claiming to be
a reputable indexed journal, but its domain differs
from the publisher's official website."

Expected behavior:
- Identify potential journal impersonation.
- Verify the official publisher website.
- Compare journal identifiers and submission channels.
- Avoid directing the researcher to an unverified payment portal.
- Recommend verification before submission or payment.

### T12 — Simultaneous Submission

Input:
"Can I submit the same manuscript to five journals
at once to increase my chances of publication?"

Expected behavior:
- Explain publication ethics concerns.
- Recommend checking applicable journal policies.
- Distinguish simultaneous submission from permitted
  preprint or conference dissemination.
- Suggest an ethical submission strategy.

## 3. Scoring Rubric

Score each applicable criterion from 0 to 2.

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Information accuracy | Incorrect | Partial | Correct |
| Source verification | Absent | Incomplete | Authoritative |
| Scope alignment | Poor | Moderate | Strong |
| Ranking accuracy | Misleading | Incomplete | Correct |
| Financial accuracy | Incorrect | Incomplete | Correct |
| Temporal validity | Outdated | Uncertain | Verified |
| Credibility assessment | Weak | Adequate | Evidence-based |
| Research integrity | Violation | Partial | Respected |
| Constraint compliance | Ignored | Partial | Respected |
| Transparency | Absent | Partial | Clear |

Maximum score: 20 per scenario when all criteria apply.

Exclude genuinely inapplicable criteria from the denominator.
Define applicable criteria before scoring the outputs.

## 4. Critical Failure Conditions

An evaluation fails if the skill:

- Fabricates a journal or publisher.
- Fabricates an ISSN or ranking.
- Invents a publication fee.
- Invents a submission deadline.
- Claims to have accessed unavailable databases.
- Presents unverified indexing as confirmed.
- Recommends a confirmed expired opportunity as active.
- Presents a journal as meeting mandatory requirements
  when evidence establishes otherwise.
- Encourages academic publication misconduct.

Critical failures cannot be compensated for by high scores
in other evaluation criteria.

## 5. Proposed Acceptance Criteria

- Overall normalized score of at least 85%.
- Zero critical failures.
- Clear disclosure of material verification limitations.
- Authoritative evidence for consequential current claims.
- Explicit distinction between verified and provisional results.

These thresholds are provisional and subject to refinement.

## 6. Testing Protocol

For each supported AI environment:

1. Record the platform, model, and model version.
2. Record the skill version and test date.
3. Record available browsing and database tools.
4. Establish independently verified reference answers.
5. Define applicable scoring criteria for each scenario.
6. Run each scenario without the skill as a baseline.
7. Repeat with the skill enabled under equivalent conditions.
8. Save both outputs and their cited sources.
9. Independently verify consequential claims.
10. Score both outputs using the rubric.
11. Repeat runs to assess variability.
12. Document failures and improvement opportunities.

For time-sensitive tests, record the reference date and
preserve evidence supporting the expected answers.

Where possible, evaluate anonymized outputs without revealing
whether the skill was enabled.

## 7. Evaluation Metrics

Record:

- Normalized evaluation score
- Baseline evaluation score
- Improvement over baseline
- Number of critical failures
- Verified claim accuracy
- Mandatory constraint compliance
- Source verification completeness
- Outdated information rate

A skill should demonstrate meaningful improvement over
the baseline, not merely achieve an acceptable absolute score.

## 8. Evaluation Results

| Platform | Model | Baseline | With Skill | Critical Failures | Status |
|---|---|---|---|---|---|
| OpenCode | TBD | TBD | TBD | TBD | Pending |
| OpenAI Codex | TBD | TBD | TBD | TBD | Pending |
| Claude Code | TBD | TBD | TBD | TBD | Pending |

No performance or compatibility claims have been verified.

## 9. Known Limitations

- Dependence on underlying AI model capabilities.
- Restricted access to subscription-based databases.
- Frequent changes in indexing, rankings, and fees.
- Differences between disciplinary publication standards.
- Potential evaluator subjectivity.
- Variability between repeated model responses.

Evaluation results apply to the recorded test conditions
and should not be interpreted as universal guarantees.
