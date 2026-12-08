(introduction)=
# Introduction

```{admonition} In brief
:class: tip

- ISO 15189 and ISO/IEC 17025 require every member of staff to be trained, assessed and authorised for the work they do, and bioinformatics is no exception.
- The usual assessment tool, watching someone carry out a procedure, suits wet laboratory tasks but shows little about bioinformatics competence.
- This guide sets out an alternative: a skills framework, portfolio assessment, and a mapping from each SOP to the competencies it needs. The Pathogen Exemplar case study shows how one laboratory puts it into practice.
```

## Why bioinformatics competency is different

Accreditation requires a laboratory to show that each member of staff is competent for the tasks they are authorised to perform, that this is assessed and recorded, and that it is kept up to date (see {doc}`2_iso_competency_requirements`). In the wet laboratory this is usually shown by a Direct Observation of Practice (DOP): an assessor watches the procedure and signs it off.

Much bioinformatics work cannot be shown that way. Developing and maintaining a pipeline, investigating an unexpected result or changing a reference database are iterative, rely on judgement, and can be done well in more than one way. The important decisions happen in code and in the analyst's reasoning, where an observer cannot see them (see {doc}`3_direct_observations_of_practice`).

This guide offers a way of assessing competency that fits how bioinformatics work is actually done, while still giving an assessor the documented, traceable evidence that ISO 15189 and ISO/IEC 17025 expect.

---

## How this guide approaches it

```{raw} html
<div class="in-steps">
  <a class="in-step" href="5_bioinformatics_skills_framework.html" style="--c:#9A4541"><b>1. Describe the skills</b><span>A framework of eight competency areas, each described at four levels from Beginner to Expert.</span></a>
  <a class="in-step" href="6_assessing_bioinformatics_competency.html" style="--c:#4F6D8F"><b>2. Assess with evidence</b><span>Staff build a portfolio of evidence from their own work, which a senior colleague reviews and signs off.</span></a>
  <a class="in-step" href="7_mapping_competencies_to_sops.html" style="--c:#0F7C78"><b>3. Authorise for each SOP</b><span>Each SOP is mapped to the minimum levels it needs, so a signed-off profile translates into authorisation for specific procedures.</span></a>
  <a class="in-step" href="8_training_development.html" style="--c:#B8860B"><b>4. Develop the team</b><span>Competency records show where individuals and the team need training, and whether critical tasks are covered.</span></a>
</div>
```

DOPs still have a place, for simple routine tasks that can be watched, and the guide shows how the two approaches work together.

---

(case-study)=
## The Pathogen Exemplar case study

```{raw} html
<div class="cs-intro">
  <img src="../_static/images/exemplar_logo.svg" alt="Pathogen Exemplar: an advISO case study" class="cs-logo">
  <p>A few years ago, a pathogen known as Pathogen Exemplar began causing outbreaks of serious infection across the region. Strains resistant to the first-line treatment soon began to spread, and existing resistance testing took weeks. The regional laboratory set up <b>Exemplar sequencing</b>, a whole-genome sequencing service that predicts resistance within days and assigns each sample to a lineage.</p>
  <p class="cs-note">Pathogen Exemplar and the Exemplar sequencing service are not real. They are the case study used across the advISO Guide Series, and the examples in this guide are drawn from it.</p>
</div>
```

### The bioinformatics team

A small bioinformatics team runs the analysis for Exemplar sequencing and maintains the pipeline and systems behind it. Their work spans routine procedures that are the same every day, and development work that is different every time:

```{raw} html
<div class="cs-teams">
  <div class="cs-team" style="--c:#1D6492"><b>Routine analysis</b><span>Receiving sequence data, running the pipeline, checking results QC and releasing runs to the clinical scientists. Restarting failed runs.</span><span class="cs-docs">EX-BIO-SOP-001, EX-BIO-SOP-002, EX-BIO-WI-001</span></div>
  <div class="cs-team" style="--c:#9A4541"><b>Pipeline development and change</b><span>Writing and reviewing code, testing and releasing new pipeline versions, and verifying changes before use.</span><span class="cs-docs">BIO-SOP-004, BIO-SOP-005, BIO-SOP-006</span></div>
  <div class="cs-team" style="--c:#2E8A5B"><b>Reference resources and data</b><span>Updating reference genomes, resistance catalogues and lineage schemes, and keeping data for its retention period.</span><span class="cs-docs">EX-BIO-SOP-007, BIO-SOP-008</span></div>
  <div class="cs-team" style="--c:#C25A16"><b>Systems and duty tasks</b><span>Monitoring the compute cluster and pipeline status, handling failures and dealing with nonconforming work.</span><span class="cs-docs">BIO-SOP-010, QMS-SOP-004</span></div>
</div>
```

The routine procedures could be assessed by observation. Most of the rest could not.

```{raw} html
<div class="in-ab"><span class="in-ab-av">AB</span><div><b>Follow AB through this guide</b><span>AB joined the team as a bioinformatician in November 2024. Their direct observations, portfolio review, competency record, authorisations and development plan appear on the pages that follow, and in the worked example spreadsheet.</span></div></div>
<style>
.in-ab { display:flex; gap:14px; align-items:center; border:1px solid #E3DCDB; background:#fff; border-radius:10px; padding:12px 16px; margin:8px 0 16px; }
.in-ab-av { flex:0 0 46px; height:46px; border-radius:50%; background:#9A4541; color:#fff; font-weight:700; display:flex; align-items:center; justify-content:center; }
.in-ab b { display:block; color:#14171C; }
.in-ab span { color:#404040; font-size:95%; }
</style>
```

### How the team puts this guide into practice

The laboratory's SOP for bioinformatics staff training and competency, **BIO-SOP-009**, is built on this guide:

- each member of staff has a **competency profile**: their signed-off level in each sub-area of the framework, built from portfolio evidence and held in a competency database;
- each bioinformatics SOP has a **competency mapping**: the minimum level it needs in each relevant sub-area, for each level of responsibility;
- staff are **authorised** for an SOP when their profile meets its mapping, and routine tasks, such as checking the pipeline status, are signed off by direct observation;
- signed-off levels are **reassessed** before they expire, and the team's **skill mix** is reviewed every six months.

Boxes marked *In Exemplar sequencing* throughout this guide show how each step works in practice. The full SOP is one of the worked examples in the advISO SOP Writing Guide.

```{raw} html
<a class="in-dl" href="https://adviso-sop-guide.readthedocs.io/en/latest/_static/downloads/BIO-SOP-009.pdf" target="_blank" rel="noopener"><span class="in-dl-ic">PDF</span><span><b>BIO-SOP-009 Bioinformatics staff training and competency</b><small>Fictional worked example from the advISO SOP Writing Guide</small></span></a>
```

The other Exemplar sequencing SOPs, and the service's sample journey, are described in the [SOP Writing Guide's case study](https://adviso-sop-guide.readthedocs.io/en/latest/pages/sop_guide/case_studies.html). Terms such as *competence*, *authorisation* and *Direct Observation of Practice* are defined in the [advISO Glossary of Terms](https://adviso-glossary.readthedocs.io/).

```{raw} html
<style>
.in-steps { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:12px 0 16px; }
.rst-content a.in-step, a.in-step { display:block; border:1px solid #E1E4E8; border-top:4px solid var(--c); border-radius:8px; padding:10px 14px; background:#fff; color:inherit !important; text-decoration:none !important; transition:transform .15s, box-shadow .15s; }
a.in-step:hover { transform:translateY(-2px); box-shadow:0 6px 14px rgba(0,0,0,.1); }
.in-step b { display:block; color:#14171C; margin-bottom:2px; }
.in-step span { color:#404040; font-size:95%; }
.cs-intro { background:#F5F3F2; border-radius:12px; padding:20px 24px; margin:8px 0 20px; }
.rst-content .cs-intro img.cs-logo, .cs-logo { display:block; width:360px; max-width:85%; height:auto; margin:0 0 14px; }
.cs-intro p { margin:0 0 10px !important; }
.cs-note { color:#555D6A; font-style:italic; font-size:95%; margin:0 !important; }
.cs-teams { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:12px 0 16px; }
.cs-team { border:1px solid #E1E4E8; border-top:4px solid var(--c); border-radius:8px; padding:10px 14px; background:#fff; }
.cs-team b { display:block; color:var(--c); margin-bottom:2px; }
.cs-team span { display:block; color:#404040; font-size:95%; }
.cs-team span.cs-docs { margin-top:6px; font:600 12px SFMono-Regular, Menlo, Consolas, monospace; color:#6B7280; }
.rst-content a.in-dl, a.in-dl { display:flex; gap:12px; align-items:center; border:1px solid #E3DCDB; background:#F5F3F2; border-radius:10px; padding:10px 14px; margin:6px 0 18px; color:inherit !important; text-decoration:none !important; }
a.in-dl:hover { border-color:#9A4541; }
.in-dl-ic { flex:0 0 42px; height:42px; border-radius:6px; background:#B42D3A; color:#fff; font-weight:700; font-size:12px; display:flex; align-items:center; justify-content:center; }
.in-dl b { display:block; color:#14171C; }
.in-dl small { color:#555D6A; }
@media (max-width:720px) { .in-steps, .cs-teams { grid-template-columns:1fr; } }
</style>
```
