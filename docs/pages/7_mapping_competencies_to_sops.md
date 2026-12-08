# Mapping competencies to Standard Operating Procedures (SOPs)

```{admonition} In brief
:class: tip

- A competency profile shows broad capability, but not whether someone is ready to carry out a specific SOP.
- Mapping each SOP to the minimum level it needs in each relevant sub-area, for each level of responsibility, turns a profile into authorisation for specific procedures.
- Simple routine tasks are still best assessed by direct observation, alongside the mapping.
```

## Why map competencies to SOPs

The competency framework describes broad areas of skill, but these competencies alone do not confirm that someone is ready to carry out a specific SOP. Most bioinformatics SOPs need several competencies together, often at different levels, and portfolio evidence does not automatically show readiness for a defined task. An additional step is needed to translate evidenced skills into task-level competence.

We recommend mapping each SOP to the minimum competency levels needed to carry it out safely and effectively. This applies the broad competencies in the framework directly to operational work. It also encourages senior staff to think about the skills a procedure needs when they write it, and can show where the framework itself needs refining.

---

## Levels of responsibility

When mapping an SOP, consider whether it can be broken down into levels of responsibility. A person can then be authorised for part of a procedure before they are ready for all of it. For example:

```{raw} html
<div class="g-ladder">
  <div class="g-rung"><b>Monitoring only</b><span>Can carry out monitoring tasks within the SOP, but not yet the full procedure.</span></div>
  <div class="g-rung"><b>Full SOP (supervised)</b><span>Can carry out the full SOP, with supervision or support from a more experienced colleague.</span></div>
  <div class="g-rung"><b>Full SOP (independent)</b><span>Can carry out the full SOP without supervision.</span></div>
  <div class="g-rung"><b>Troubleshooting</b><span>Can resolve issues within the boundaries of the SOP, where it expects the bioinformatician to investigate unexpected problems.</span></div>
</div>
```

---

## Building the mapping

Competency levels can then be mapped to these different levels of responsibility. For example, an SOP covering system health monitoring and basic remediation, whether for hardware faults within a bioinformatics computing cluster or for pipeline execution failures, may require the following mapping:

```{list-table}
:header-rows: 1
:width: 100
:widths: 28 24 24 24

* - Sub-area
  - Monitoring only
  - Full SOP (supervised)
  - Full SOP (independent)
* - 6.1 Compute allocation
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
* - 6.2 Software & environments
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
* - 6.4 System monitoring
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
* - 7.1 Pipeline orchestration
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 7.2 Containers & reproducibility
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
```

::::{admonition} In Exemplar sequencing
:class: exemplar

BIO-SOP-009 maps each bioinformatics SOP in this way. This is the mapping for **EX-BIO-SOP-002**, the SOP for Exemplar sequencing bioinformatics analysis, results QC and release:

```{list-table}
:header-rows: 1
:width: 100
:widths: 28 18 18 18 18

* - Sub-area
  - Monitoring only
  - Full SOP (supervised)
  - Full SOP (independent)
  - Troubleshooting
* - 3.1 Analysis
  - <span class="level-beginner">Beginner</span>
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 3.2 Interpretation
  - –
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 4.3 Storage and retrieval
  - <span class="level-beginner">Beginner</span>
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
* - 5.3 Pathogen genomics
  - –
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 6.4 System monitoring
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 7.1 Pipeline orchestration
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 7.2 Containers & reproducibility
  - –
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-proficient">Proficient</span>
* - 8.1 Document control
  - <span class="level-beginner">Beginner</span>
  - <span class="level-beginner">Beginner</span>
  - <span class="level-competent">Competent</span>
  - <span class="level-competent">Competent</span>
```

Monitoring only covers checking the pipeline status, which is also assessed by DOP (see {doc}`3_direct_observations_of_practice`). Troubleshooting covers investigating failures beyond a simple relaunch, and runs placed on hold after a control failure. Staff authorised at Full SOP (supervised) have every run checked by a colleague authorised at Full SOP (independent) before results are released.

When the SOP or the pipeline changes, the mapping is reviewed with it. If a minimum level rises, anyone who no longer meets it moves to the highest level of responsibility they still meet until the gap is closed. This is what happened to AB (Figures 2 and 3 on the portfolio page): when their 7.1 Pipeline orchestration level expired, they moved from Full SOP (independent) to Full SOP (supervised) for EX-BIO-SOP-002 until it is reassessed.

Pipeline releases also trigger a short update, depending on the size of the change:

```{list-table}
:header-rows: 1
:width: 100
:widths: 25 75

* - Pipeline version change
  - What authorised staff must do before using the new version
* - PATCH
  - Nothing
* - MINOR
  - Read the change record and confirm on their record
* - MAJOR
  - Read the change record and complete one supervised run on the new version
```
::::

---

## How it fits together

Figure 1 shows how the parts of this guide combine in the Exemplar sequencing laboratory. The signed-off levels in a person's competency profile are compared with the mapping for each SOP they perform, and they are authorised at the highest level of responsibility for which every minimum level is met. Any gap becomes a development plan.

```{figure} ../_static/images/competency_authorisation_process.svg
:align: center
:width: 100%
:alt: Flowchart of assessment and authorisation in the Exemplar sequencing laboratory. The member of staff self-assesses and gathers evidence; a reviewer reviews the portfolio and, if the level is right and the evidence enough, signs off the level. The Lead Bioinformatician compares the profile with the SOP competency mapping, authorises the highest level of responsibility met and agrees a development plan for any gaps. Direct observation of routine tasks also feeds authorisation. Levels are reassessed before they expire.

*Figure 1:* How a member of staff is assessed and authorised in the Exemplar sequencing laboratory, following BIO-SOP-009. Colours show who carries out each step.
```

---

## Alignment with ISO 15189 and ISO/IEC 17025

Both standards require laboratories to show that personnel are competent to perform the activities they are authorised to carry out, with documented evidence of education, training, skills and experience, and ongoing evaluation of competence. The portfolio shows broad capability, and the SOP competency mapping links it to specific procedures.

```{raw} html
<div class="g-check">
  <p>Together, they let a laboratory show an assessor that:</p>
  <ul>
    <li>staff have been assessed as competent for each SOP they perform;</li>
    <li>the laboratory has defined the minimum skills needed for each procedure;</li>
    <li>authorisation to perform tasks is based on documented evidence;</li>
    <li>competence is reviewed and maintained over time.</li>
  </ul>
</div>
```

Partial levels of responsibility, such as monitoring only or supervised work, and a separate troubleshooting level also support the standards' focus on risk: investigative steps within an SOP are handled by people competent to do them, without unauthorised deviation from validated procedures.

---

(integrating-dops)=
## Integrating DOPs for simple or routine tasks

The competency-mapping approach is less effective for simple, single-step, or
highly procedural tasks, where direct observation is more appropriate. For these
tasks, Direct Observations of Practice (DOPs) remain the preferred assessment
method, particularly for routine bioinformatics tasks performed daily, weekly,
or monthly, where competence can be demonstrated quickly through observed
performance.

DOP assessments are used alongside the competency-to-SOP mapping, with completed
records included in the portfolio to create a comprehensive training and competency
record. This mixed approach ensures that the most appropriate assessment tool is
used for each type of task, while enabling staff to contribute to team
responsibilities more rapidly than portfolio evidence alone would allow.

See {ref}`where DOPs work, and where they break down <dops-appropriate>` for which bioinformatics tasks suit observation.
