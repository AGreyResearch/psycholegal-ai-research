
# Theoretical Evidence Matrix (TEM)

**Project:** PsychoLegal Research Lab  
**Version:** 0.1.0  
**Status:** Preliminary functional research template  
**Maintainer:** Armand Greyling (AGreyResearch)

---

## 1. Overview

The Theoretical Evidence Matrix (TEM) is a structured research documentation tool designed to support transparent relationships between research sources, documented observations, theoretical constructs and researcher interpretations.

The inaugural implementation focuses on theoretical frameworks associated with Edgar H. Schein, Robert Jay Lifton and Margaret Thaler Singer.

The TEM preserves distinctions between evidence, theory, interpretation, uncertainty and researcher review.

It does not automatically determine whether thought reform has occurred.

## 2. Research Objectives

The TEM is designed to support:

- Source traceability.
- Structured evidence extraction.
- Theoretical construct identification.
- Qualitative evidence mapping.
- Documentation of alternative explanations.
- Documentation of contradictory evidence.
- Human review of analytical decisions.
- Transparent AI-assisted research.
- Research audit trails.
- Machine-readable research records.

## 3. Available Formats

### Excel Workbook

File: `theoretical-evidence-matrix.xlsx`

The workbook contains seven worksheets:

1. Start here
2. Sources
3. Constructs
4. Evidence
5. Mappings
6. Reviews
7. Audit

The workbook includes structured research tables, selected dropdown classifications and synthetic educational examples.

### CSV Data Files

The CSV directory contains six machine-readable files:

- `csv/sources.csv`
- `csv/constructs.csv`
- `csv/evidence.csv`
- `csv/mappings.csv`
- `csv/reviews.csv`
- `csv/audit.csv`

These files provide a preliminary data structure for future Python implementation.

CSV files do not retain Excel formatting or dropdown menus.

## 4. Research Data Architecture

| Record Type | Purpose |
| --- | --- |
| Source | Identifies the original research material |
| Construct | Identifies a theoretical component and its definition |
| Evidence | Documents an observation or reported finding |
| Mapping | Records a proposed evidence-to-construct relationship |
| Review | Records human evaluation of a mapping |
| Audit | Documents research activities and AI involvement |

Records are linked through unique identifiers.

A single source may support multiple evidence records.

A single evidence record may be associated with multiple theoretical constructs.

Each proposed relationship should be documented independently.

## 5. Theoretical Construct Registry

The initial registry contains 17 theoretical components:

| Framework | Prefix | Components |
| --- | --- | --- |
| Schein | SCH | 3 |
| Lifton | LIF | 8 |
| Singer | SIN | 6 |

These components remain conceptually distinct.

They must not be aggregated into a numerical thought reform score.

Construct definitions and operational criteria remain subject to primary-source verification and methodological development.

## 6. Qualitative Mapping Categories

The TEM uses six descriptive classifications:

- Not assessed.
- Consistent.
- Partially consistent.
- Inconsistent.
- Ambiguous.
- Insufficient information.

These categories are not numerical measurements, probabilities or validated psychological classifications.

## 7. Researcher Review Categories

Researcher review is recorded separately from mapping classification.

Available review categories are:

- Pending.
- Accepted.
- Revised.
- Rejected.
- Deferred.

Acceptance represents a documented researcher decision rather than proof of theoretical validity.

## 8. Recommended Workflow

1. Register the relevant research source.
2. Verify the source and its bibliographic information.
3. Record a documented observation.
4. Preserve the source location and relevant context.
5. Identify a potentially relevant theoretical construct.
6. Check its definition and verification status.
7. Evaluate applicable analytical criteria.
8. Record a proposed mapping classification.
9. Document supporting reasoning.
10. Consider contradictory evidence and alternative explanations.
11. Record limitations and uncertainty.
12. Complete the researcher review.
13. Document material AI assistance in the audit trail.

Substantive research coding should not proceed using unverified construct definitions.

## 9. Synthetic Educational Examples

The initial workbook and CSV files contain fictional educational records.

Identifiers containing DEMO refer to synthetic examples.

These records do not represent:

- Actual research participants.
- Historical case findings.
- Clinical assessments.
- Forensic evaluations.
- Unpublished dissertation findings.

To create a clean working template, retain the column headers and remove the synthetic demonstration records.

## 10. Context-Specific Interpretation

The applicability of theoretical frameworks should be evaluated in relation to the specific research context.

The presence of a central leader, unconventional beliefs or group membership does not independently establish thought reform.

Theoretical consistency must be distinguished from demonstrated psychological mechanisms and causal relationships.

Researchers should consider competing explanations and relevant contextual limitations.

## 11. Data Integrity Requirements

Researchers should ensure that:

- Record identifiers are unique.
- Evidence records reference identifiable sources.
- Mapping records reference existing evidence and constructs.
- Construct versions are recorded.
- Review records reference existing mappings.
- Material revisions are documented.
- Missing information is not silently replaced by assumptions.
- AI-generated suggestions remain distinguishable from human decisions.

Version 0.1.0 requires manual checking of record relationships.

Automatic referential integrity enforcement is planned for future software development.

## 12. Privacy and Confidentiality

The TEM must not be used to publish confidential clinical, legal or research material.

Public examples should be synthetic or appropriately authorised.

Unpublished dissertation findings and restricted institutional materials are excluded from this public repository.

Researchers remain responsible for applicable ethical, legal and institutional requirements.

## 13. Current Limitations

Version 0.1.0 is a preliminary research template.

It does not currently provide:

- Automated theoretical analysis.
- Automated source verification.
- Automated relational integrity enforcement.
- Validated psychological measurements.
- Established inter-coder reliability.
- Empirical validation.
- Clinical or forensic assessment functionality.

The workbook includes selected dropdown menus for rows 2 through 501.

Users extending the workbook beyond these rows should extend the corresponding validation ranges.

The Excel and CSV versions require manual synchronisation if both are edited.

## 14. Development Roadmap

- [x] Establish preliminary research data architecture.
- [x] Create Excel workbook.
- [x] Create machine-readable CSV templates.
- [x] Include synthetic educational records.
- [ ] Complete primary-source construct verification.
- [ ] Conduct documented pilot coding.
- [ ] Refine construct-specific operational criteria.
- [ ] Develop Python data import and export functionality.
- [ ] Implement record validation.
- [ ] Implement automated consistency checks.
- [ ] Develop automated software tests.
- [ ] Evaluate methodological usability.
- [ ] Seek independent academic and technical feedback.

## 15. Related Documentation

- [Project Overview](../../README.md)
- [Research Ethics and AI Integrity Framework](../../docs/ethics/research-ethics-and-ai-integrity.md)
- [AI-Assisted Research Methodology](../../docs/methodology/ai-assisted-research-methodology.md)
- [Foundational Bibliography](../../research/thought-reform/bibliography.md)
- [Comparative Theoretical Framework](../../research/thought-reform/comparative-theoretical-framework.md)
- [Qualitative Coding Manual](../../research/thought-reform/qualitative-coding-manual.md)
- [Contribution Guidelines](../../CONTRIBUTING.md)

## 16. Development Transparency

The initial workbook, CSV templates and accompanying
documentation were developed with AI-assisted support.

The maintainer is responsible for reviewing, testing,
adapting and approving the published resources.

No independent empirical validation or professional
accreditation is claimed.

## 17. Disclaimer

The Theoretical Evidence Matrix is intended for
educational and research development purposes.

It is not a validated clinical, psychological,
forensic or legal assessment instrument.

It must not be used to automate consequential
decisions concerning individuals.

---

**PsychoLegal Research Lab**

*Traceable evidence. Transparent reasoning. Responsible interpretation.*
