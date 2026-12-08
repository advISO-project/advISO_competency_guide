# Competency frameworks: an alternative for bioinformatics

```{admonition} In brief
:class: tip

- A competency framework divides a role into areas of practice, and describes how a person progresses in each from beginner to expert.
- This suits bioinformatics, where much of the work cannot be observed as a single standard procedure.
- The framework in this guide uses four levels, based on the Dreyfus model of skill acquisition, with each level written to reflect the thinking skills described by Bloom's taxonomy.
```

## Why competency frameworks suit bioinformatics

Competency frameworks offer a structured way to define the skills, knowledge, and behaviours required for effective performance in a role. They are particularly well-suited to bioinformatics, where work is analytical, iterative, and difficult to assess through direct observation of a single standardised procedure. Rather than focusing on visible tasks, competency frameworks capture the broader capabilities that underpin real-world practice such as troubleshooting, data interpretation, pipeline development, and analytical reasoning.

A competency framework breaks a role into key areas of practice and describes how individuals progress from beginner to expert. Many frameworks draw on established educational models including the {ref}`Dreyfus model of skill acquisition <dreyfus-model>` and {ref}`Bloom's taxonomy <bloom-taxonomy>` to articulate levels of expertise and the cognitive complexity of tasks. This allows organisations to express not only what a clinical bioinformatician should be able to do, but how their capability is expected to develop over time.

For bioinformatics teams working under ISO 15189 or ISO/IEC 17025, competency frameworks provide:

```{raw} html
<div class="cf-ben">
  <div class="cf-b" style="--c:#1D6492"><b>A common structure</b><span>One way of describing skills across staff with very different backgrounds, from biology to computer science.</span></div>
  <div class="cf-b" style="--c:#9A4541"><b>A realistic way to capture hidden skills</b><span>Competencies such as troubleshooting and analytical judgement, which cannot be observed directly.</span></div>
  <div class="cf-b" style="--c:#2E8A5B"><b>Clear progression</b><span>Pathways for staff development, from Beginner to Expert, in each area of practice.</span></div>
  <div class="cf-b" style="--c:#C25A16"><b>Evidence for accreditation</b><span>A practical, documented way of showing that staff meet the competency requirements of the standards.</span></div>
</div>
```

---

## Describing levels of expertise

Two established educational models underpin the levels used in this guide. The Dreyfus model describes how independence and judgement grow with experience, and Bloom's taxonomy describes the increasing complexity of the thinking involved.

(dreyfus-model)=
### The Dreyfus model of skill acquisition

The Dreyfus model of skill acquisition describes how individuals progress through stages of learning and skill development, ranging from novice to expert, and provides a framework for understanding how people acquire and refine skills over time. The model emphasises the importance of experience, context, and intuition in developing expertise, and is widely used in education, training, and professional development.

The original model has five stages: novice, advanced beginner, competent, proficient and expert. For assessing bioinformatics competency we suggest a simplified version with four levels (Figure 1). These are the levels used throughout the framework, the assessment records and the SOP mappings in this guide.

```{figure} ../_static/images/competency_levels.svg
:align: center
:width: 100%
:alt: Four ascending steps for the competency levels. Beginner: limited experience, needs guidance and supervision. Competent: works with minimal supervision. Proficient: works independently and handles complex and new situations. Expert: innovates and leads, and guides others. An arrow runs from less experience to more independence, judgement and leadership.

*Figure 1:* The four competency levels used in this guide, a simplified form of the Dreyfus model.
```

(bloom-taxonomy)=
### Bloom's taxonomy

Bloom's taxonomy is a hierarchical framework for categorising educational objectives and learning outcomes. It classifies cognitive skills into six levels, from lower-order thinking skills (remembering, understanding) to higher-order thinking skills (applying, analysing, evaluating, creating). Bloom's taxonomy is widely used in curriculum design, assessment, and instructional planning to promote critical thinking and deeper learning.

When defining competency levels within our proposed bioinformatics competency framework, we have tried to incorporate Bloom's levels of cognitive complexity into how each competency level is defined (Figure 2). Remember maps to Beginner, reflecting basic recall of facts and concepts. Understand and Apply both map to Competent, reflecting the ability to explain ideas and use information in new situations with minimal supervision. Analyse and Evaluate both map to Proficient, reflecting the ability to draw connections among ideas and justify decisions independently. Create maps to Expert, reflecting the ability to produce new or original work by synthesising knowledge.

```{figure} ../_static/images/blooms_taxonomy_levels.svg
:align: center
:width: 100%
:alt: Six ascending steps for Bloom's taxonomy: Remember, Understand, Apply, Analyse, Evaluate and Create, each with a description and a bioinformatics example. Bars below show Remember mapped to Beginner, Understand and Apply to Competent, Analyse and Evaluate to Proficient, and Create to Expert.

*Figure 2:* Bloom's taxonomy, with a bioinformatics example of each level, and how its six levels map to the four competency levels used in this guide.
```

---

## What this guide introduces

This guide sets out the core components needed to put a competency-based approach into practice for bioinformatics:

```{raw} html
<div class="cf-comp">
  <a class="cf-c" href="5_bioinformatics_skills_framework.html" style="--c:#9A4541"><span class="cf-n">1</span><span><b>Competency framework</b>Eight areas of practice, each divided into sub-areas described at four levels, defining what staff at each level should know and be able to do.</span></a>
  <a class="cf-c" href="6_assessing_bioinformatics_competency.html" style="--c:#4F6D8F"><span class="cf-n">2</span><span><b>Assessment framework</b>How staff show their level with a portfolio of evidence, and how that evidence is reviewed and recorded.</span></a>
  <a class="cf-c" href="7_mapping_competencies_to_sops.html" style="--c:#0F7C78"><span class="cf-n">3</span><span><b>SOP competency mapping</b>How broad competencies translate into authorisation to perform specific procedures.</span></a>
  <a class="cf-c" href="8_training_development.html" style="--c:#B8860B"><span class="cf-n">4</span><span><b>Training and development</b>How competency records support training plans, and an understanding of the team's skill mix.</span></a>
</div>
<style>
.cf-ben { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:12px 0 18px; }
.cf-b { border:1px solid #E1E4E8; border-left:4px solid var(--c); border-radius:8px; padding:10px 14px; background:#fff; }
.cf-b b { display:block; color:#14171C; margin-bottom:2px; }
.cf-b span { color:#404040; font-size:95%; }
.cf-comp { display:flex; flex-direction:column; gap:8px; margin:12px 0 18px; }
.rst-content a.cf-c, a.cf-c { display:flex; gap:14px; align-items:flex-start; border:1px solid #E1E4E8; border-radius:10px; padding:12px 14px; background:#fff; color:#404040 !important; text-decoration:none !important; transition:transform .15s, box-shadow .15s; }
a.cf-c:hover { transform:translateY(-2px); box-shadow:0 6px 14px rgba(0,0,0,.1); }
.cf-n { flex:0 0 32px; height:32px; border-radius:50%; background:var(--c); color:#fff; font-weight:700; display:flex; align-items:center; justify-content:center; }
.cf-c b { display:block; color:#14171C; }
@media (max-width:720px) { .cf-ben { grid-template-columns:1fr; } }
</style>
```
