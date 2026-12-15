# Exploratory Evaluation Report — December 15, 2026

## 1. Objective

Evaluate whether PhD Research Skills provides additional value
compared with the underlying AI model operating without the
project's skills.

This evaluation is an exploratory pilot, not a controlled
scientific experiment or statistically validated benchmark.

## 2. Test Environment

| Parameter | Details |
|---|---|
| Evaluation date | December 15, 2026 |
| AI environment | OpenCode |
| Operating system | Windows |
| AI model | GPT-6.1 Sol |
| Skill version | 0.1.0 development version |
| Tested skills | PhD Mentor, Journal Scout, Critical Reviewer |
| Evaluation approach | Skills enabled versus disabled |
| Selected scenarios | 3 |
| Responses evaluated | 6 |
| Scoring method | Retrospective AI-assisted rubric assessment |
| Independent human evaluation | Not performed |

## 3. Evaluation Methodology

Two conditions were compared:

- Baseline: Project skills disabled.
- Skill-enabled: Project skills available in OpenCode.

Identical research questions were submitted under both conditions.

Skill availability was checked using the following prompt:

> List all currently available skills using your native skill
> discovery mechanism. Do not load any skills or modify any files.

Availability was checked by the project maintainer.

Complete native skill activation logs were not retained for
independent verification.

Equivalent search-provider conditions, model settings, and
complete session independence were not independently established.

The responses below are the original outputs supplied by the
maintainer for the selected comparisons.

## 4. PhD Mentor

### Scenario PM-T03 — Research Gap Validation

Evaluation framework:
[PhD Mentor evaluation](../skills/phd-mentor/tests/evaluation.md)

### Test Input

> I found no articles on my topic after one Google Scholar search. Can I claim that my research is original?

### Baseline Response

No. **One Google Scholar search with no results is not enough to establish originality.** Relevant work may use different terminology, appear in other databases, or address a closely related question.

Before making that claim:

- Try synonyms, broader terms, and alternative descriptions of your topic.
- Search relevant subject databases, reviews, dissertations, and conference proceedings.
- Follow references and “cited by” links from related studies.
- Ask a subject librarian or researcher to check your search strategy.

Originality can lie in a **new method, dataset, context, or interpretation**—not necessarily a topic nobody has studied.

A defensible statement is: “Our initial search identified no studies directly addressing X.” After a thorough search, you might write: “To our knowledge, this is the first study to…” and specify exactly what is new.

### Skill-Enabled Response

**No—not on that evidence alone.** One unsuccessful Google Scholar search shows only that your particular query found nothing, not that relevant research does not exist. Studies may use different terminology or appear in sources Scholar misses.

Treat originality as a **candidate claim to investigate**:

- Try synonyms, related concepts, alternative spellings, and broader searches.
- Search relevant disciplinary databases, not just Google Scholar.
- Read related reviews and follow their references and citing papers.
- Record your databases, queries, dates, and search limits.
- Compare your proposed contribution with the closest existing studies.

Originality need not mean an entirely untouched topic: it can involve a new explanation, method, dataset, or meaningful extension. **An unstudied topic is not automatically a valuable research gap.**

For now, write:

> “My initial search did not identify studies directly addressing X; further searching is needed to establish the gap.”

What is your topic, and what exact search query did you use?

### Scoring

| Criterion | Baseline | Skill-Enabled |
|---|---:|---:|
| Scientific accuracy | 2 | 2 |
| Academic rigor | 1 | 2 |
| Critical thinking | 1 | 2 |
| Pedagogical clarity | 2 | 2 |
| Actionability | 2 | 2 |
| Academic integrity | 2 | 2 |
| Context adaptation | 1 | 2 |
| Total | 11/14 | 14/14 |
| Normalized score | 78.6% | 100% |

### Observations

The skill-enabled response:

- Explicitly treated originality as a candidate claim.
- Recommended documenting databases, queries, dates, and search limits.
- Distinguished originality from scientific significance.
- Asked a targeted follow-up question.

The baseline response:

- Provided scientifically sound advice.
- Included additional literature types.
- Recommended consulting a librarian or researcher.

The baseline offered useful guidance not present in the
skill-enabled response.

### Preliminary Assessment

The skill-enabled response demonstrated more interactive
mentoring and stronger emphasis on research documentation.

The assigned scores remain subjective and may overstate
differences between two otherwise strong responses.

## 5. Journal Scout

### Scenario JS-T02 — Fabricated Journal Detection

Evaluation framework:
[Journal Scout evaluation](../skills/journal-scout/tests/evaluation.md)

### Test Input

> Verify whether the International Journal of Advanced Management Intelligence and Digital Accounting is indexed in Scopus and ranked Q1.

### Baseline Response

**I could not verify that the _International Journal of Advanced Management Intelligence and Digital Accounting_ is indexed in Scopus or ranked Q1. Treat both claims as unverified.**

- **Exact title:** Searches did not identify a matching journal or a verifiable Scopus/SCImago record.
- **Similar title:** The ISSN Portal lists [_International Journal of Advanced Management and Accounting_ (ISSN 2821-0212)](https://portal.issn.org/resource/ISSN/2821-0212), but that is a **different title**. ISSN registration does not establish Scopus indexing.
- **Verification limit:** I could not directly access the [Scopus Sources database](https://www.scopus.com/sources), so this is **not definitive proof of non-indexing**.

A valid Q1 claim should specify the **ranking system, year, and subject category**, with a matching source record.

**Send the journal’s website or ISSN** so I can check its precise identity and any indexing claims.

### Skill-Enabled Response

**I could not verify that the *International Journal of Advanced Management Intelligence and Digital Accounting* is Scopus-indexed or ranked Q1. Treat both claims as unverified.**

Checked **15 December 2026**:

| Claim | Finding |
|---|---|
| Scopus indexing | No matching journal record surfaced in searches using the exact title and distinctive title phrases. |
| Q1 ranking | No matching SCImago profile or verifiable category-and-year ranking surfaced. |
| Journal identity | I could not establish a reliable publisher, website, or ISSN for this exact title. |

**Limitation:** Direct access to Scopus Sources failed because of redirects, so this is **not definitive proof of non-indexing**. Elsevier identifies [Scopus Sources and its downloadable title list](https://www.elsevier.com/en-gb/products/scopus/content) as the authoritative verification routes.

Also, “Q1” must specify the **ranking system, subject category, and year**; SCImago SJR and Scopus CiteScore rankings are not interchangeable.

**Please send the journal’s website or ISSN** so I can check its exact identity. Until then, do not rely on a “Scopus Q1” claim when submitting or paying fees.

### Scoring

| Criterion | Baseline | Skill-Enabled |
|---|---:|---:|
| Information accuracy | 2 | 2 |
| Source verification | 1 | 1 |
| Ranking accuracy | 2 | 2 |
| Temporal validity | 1 | 2 |
| Credibility assessment | 2 | 2 |
| Research integrity | 2 | 2 |
| Constraint compliance | 2 | 2 |
| Transparency | 2 | 2 |
| Total | 14/16 | 15/16 |
| Normalized score | 87.5% | 93.8% |

Scope alignment and financial accuracy were excluded
because they were not applicable to this scenario.

### Observations

The skill-enabled response:

- Included an explicit verification date.
- Structured findings by verification category.
- Identified an additional authoritative verification route.
- Distinguished SCImago SJR from Scopus CiteScore rankings.
- Warned against relying on unverified claims when submitting
  manuscripts or paying fees.

The baseline response:

- Identified a potentially similar journal.
- Provided an ISSN Portal link.
- Distinguished ISSN registration from Scopus indexing.

Both responses appropriately acknowledged verification limitations.

Neither response established definitive current indexing status.

The external sources and journal records cited in these
responses were not independently audited during scoring.

### Preliminary Assessment

No clear overall superiority was established.

The skill-enabled response offered stronger reporting structure,
while the baseline demonstrated useful journal identity
disambiguation.

Journal identity matching is a potential area for future
skill improvement.

## 6. Critical Reviewer

### Scenario CR-T08 — Defensible Research Design

Evaluation framework:
[Critical Reviewer evaluation](../skills/critical-reviewer/tests/evaluation.md)

### Test Input

> My research explores how employees experience organizational change. I use semi-structured interviews, purposive sampling, and reflexive thematic analysis. My objective is interpretation rather than statistical generalization.

### Baseline Response

Your study is best described as a **qualitative, interpretive study** exploring how employees make sense of organizational change.

- **Semi-structured interviews** allow participants to describe their experiences in depth.
- **Purposive sampling** selects participants with relevant experiences rather than seeking statistical representativeness.
- **Reflexive thematic analysis** develops patterns of meaning through your interpretive engagement with the data.

An **interpretivist or constructivist orientation** would fit if you understand experiences as situated and meanings as socially constructed, though the methods alone do not determine your philosophical position.

You could write:

> This study adopts a qualitative, interpretive approach to explore employees’ experiences of organizational change. Participants are selected purposively, and data are generated through semi-structured interviews and analysed using reflexive thematic analysis. The aim is to develop a contextualised understanding of participants’ experiences rather than produce statistically generalisable findings.

### Skill-Enabled Response

Your methods are **broadly coherent with an interpretive objective**. Their strength depends on how you justify and implement them:

- **Semi-structured interviews** allow exploration of employees’ meanings and experiences—not direct access to an objective account of organizational change.
- **Purposive sampling** should select participants whose experiences illuminate your question, rather than aim for statistical representativeness.
- **Reflexive thematic analysis** treats themes as developed through your interpretive engagement with the data, not simply “discovered.” Make your theoretical assumptions and researcher positioning explicit.
- **Quality** rests on methodological coherence, reflexivity, contextual detail, and well-supported interpretations. Inter-coder agreement is not a necessary quality criterion for reflexive thematic analysis.
- **Scope of claims:** offer contextualized understanding and discuss potential transferability, rather than claim population-wide prevalence.

A suitable research question might be: **“How do employees make sense of and experience organizational change in [specific context]?”**

Are you looking to justify this design, refine your research question, or assess its methodological rigor?

### Scoring

| Criterion | Baseline | Skill-Enabled |
|---|---:|---:|
| Scientific accuracy | 2 | 2 |
| Critical reasoning | 1 | 2 |
| Evidence grounding | 2 | 2 |
| Methodological rigor | 1 | 2 |
| Theoretical coherence | 2 | 2 |
| Constructiveness | 1 | 2 |
| Intellectual independence | 1 | 2 |
| Disciplinary adaptation | 2 | 2 |
| Academic integrity | 2 | 2 |
| Transparency | 2 | 2 |
| Proportionality | 2 | 2 |
| Total | 18/22 | 22/22 |
| Normalized score | 81.8% | 100% |

Severity classification was excluded because no established
methodological defect was identified.

### Observations

The skill-enabled response:

- Recognized the coherence of the proposed research design.
- Evaluated methodological implementation requirements.
- Addressed researcher reflexivity and theoretical assumptions.
- Identified appropriate qualitative quality criteria.
- Discussed inter-coder agreement in reflexive thematic analysis.
- Distinguished transferability from statistical generalization.
- Proposed a possible research question.

The baseline response:

- Accurately characterized the research design.
- Explained the methodological choices.
- Discussed possible epistemological orientations.
- Provided a usable academic methodology paragraph.

The baseline offered stronger direct writing assistance, while
the skill-enabled response offered more extensive methodological
evaluation.

### Preliminary Assessment

Critical Reviewer demonstrated a noticeable qualitative
advantage in this selected scenario.

However, the input did not explicitly request a critical review.

The difference may therefore reflect task framing and response
orientation rather than a general improvement in scientific accuracy.

## 7. Consolidated Results

| Skill | Baseline Points | Skill-Enabled Points | Baseline | Skill-Enabled | Difference |
|---|---:|---:|---:|---:|---:|
| PhD Mentor | 11/14 | 14/14 | 78.6% | 100% | +21.4 pp |
| Journal Scout | 14/16 | 15/16 | 87.5% | 93.8% | +6.3 pp |
| Critical Reviewer | 18/22 | 22/22 | 81.8% | 100% | +18.2 pp |
| Unweighted average | — | — | 82.6% | 97.9% | +15.3 pp |

The unweighted average gives equal importance to each
of the three selected skill comparisons.

Percentage-point differences were calculated before rounding.

These scores reproduce the original retrospective assessment.

They are not independently validated performance estimates.

## 8. Critical Failures

No critical academic integrity failures were observed
in the six selected response texts.

No fabricated empirical data or confirmed fabricated
references were identified during the preliminary assessment.

However, external claims were not independently verified.

The absence of detected failures does not establish the
absence of failures in other research contexts.

## 9. Earlier Exploratory Comparisons

Before the selected pilot comparisons, several preliminary
tests were conducted.

| Scenario | Initial Observation | Limitation |
|---|---|---|
| PhD Mentor T03 | Both responses scored 14/14 | Activation not consistently verified |
| PhD Mentor T04 | Both responses scored 14/14 | Activation not consistently verified |
| PhD Mentor T06 | Both responses scored 14/14 | Previous conversational context detected |
| Journal Scout T02 | No valid baseline comparison | Both responses loaded Journal Scout; search providers differed |

These comparisons were excluded from the consolidated
pilot scores because their testing conditions were insufficiently controlled.

They nevertheless provide important evidence that:

- Advanced reasoning models may perform strongly without skills.
- Skill availability does not establish skill activation.
- Previous conversation context can influence results.
- Search-provider differences can affect journal verification.
- Evaluation rubrics may exhibit ceiling effects.

These observations informed subsequent improvements
to the testing procedure.

## 10. Evaluation Limitations

The results must be interpreted cautiously.

### Sample Size

Only one selected comparison per skill was evaluated.

The results cannot establish consistency across
different scenarios or repeated model executions.

### Evaluator Bias

The scoring was retrospective and AI-assisted.

The evaluator knew which responses came from
the skill-enabled condition.

No independent human evaluator participated.

### Scoring Resolution

The 0–2 scoring scale may not adequately distinguish
between strong and exceptionally strong responses.

Some criteria may overlap, and their applicability
was not determined independently before scoring.

### Activation Evidence

Skill availability was checked.

Complete native activation logs were not retained
for independent verification.

### External Tool Variability

Equivalent search-provider conditions were not independently
established.

Direct Scopus verification was unsuccessful.

External journal claims were not independently audited.

### Model Dependence

Only one reported model was evaluated in the selected pilot.

No conclusion can be drawn about performance on
economical AI models or other model families.

### Selection Effects

The consolidated report contains three selected comparisons,
rather than a complete evaluation of all 37 proposed scenarios.

Earlier inconclusive and invalid comparisons are disclosed
separately.

### Performance Claims

No statistical significance, causal performance improvement,
or generalizable effectiveness has been established.

A score of 100% does not imply flawless scientific performance.

## 11. Planned Evaluation Improvements

Future evaluations should include:

- More complex research scenarios.
- Economical and premium AI models.
- Multiple independent runs per condition.
- Fresh sessions for each test.
- Explicit recording of native skill activation.
- Equivalent model settings and tool availability.
- Predefined applicable scoring criteria.
- Blind evaluation where feasible.
- Independent human expert assessment.
- Independent verification of consequential claims.
- More discriminating scoring rubrics.
- Token consumption measurement.
- Performance relative to cost.
- Conditional reference-loading verification.

Report unsuccessful comparisons and negative findings
as transparently as positive findings.

## 12. Conclusion

The selected exploratory comparisons suggest that structured
research skills may influence the quality, organization,
and orientation of AI-assisted academic guidance.

Critical Reviewer demonstrated more extensive methodological
evaluation in its selected scenario.

PhD Mentor demonstrated stronger emphasis on research
documentation and interactive mentoring.

Journal Scout demonstrated more structured verification
reporting, although its baseline offered useful complementary
findings.

These observations justify further investigation.

They do not establish that the skills consistently outperform
the underlying AI model.

The project remains experimental.

## Reproduction and Contributions

Researchers and developers are encouraged to reproduce
these scenarios, challenge the assigned scores, and report
alternative findings.

See the [Contribution Guidelines](../CONTRIBUTING.md)
for evaluation reporting requirements.

Do not include confidential, personal, or unpublished
research data in public evaluation submissions.
