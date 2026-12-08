# Limitations of Direct Observations of Practice for bioinformatics

```{admonition} In brief
:class: tip

- Direct Observations of Practice (DOPs) are a well-established way to assess procedural competence, and are accepted under ISO 15189 and ISO/IEC 17025.
- They suit a small number of bioinformatics tasks that are procedural, have fixed steps and can be watched.
- Most bioinformatics work is iterative and relies on judgement that an observer cannot see, so DOPs show little about competence there.
```

Direct Observations of Practice (DOPs) are a well-established competency assessment tool in clinical laboratories, widely used to document procedural competence and accepted as valid evidence under ISO 15189 and ISO/IEC 17025. For conventional laboratory procedures, where tasks are standardised, observable and repeatable, they are a well-suited and practical assessment method.

Bioinformatics work rarely shares these characteristics. Pipeline development and analysis is computational, iterative and reliant on expert judgement, which makes DOPs appropriate only in a small number of specific contexts. This page sets out where those exceptions lie, and where DOPs break down.

---

(dops-appropriate)=
## Where DOPs work, and where they break down

```{raw} html
<div class="g-compare">
  <div class="g-col g-yes"><div class="g-col-h">DOPs work for procedural tasks</div>
    <ul>
      <li><b>Manually queueing a run for analysis.</b> Pipelines usually queue runs automatically, but sometimes a run must be queued by hand. The steps are fixed and can be observed.</li>
      <li><b>Manually stopping a pipeline,</b> for example when a problem with library preparation has been found. A defined set of steps that can be watched and assessed.</li>
      <li><b>Quality checking a sequencing run.</b> A series of observable steps against pre-defined pass and fail criteria.</li>
    </ul>
  </div>
  <div class="g-col g-no"><div class="g-col-h">DOPs break down for most bioinformatics work</div>
    <ul>
      <li><b>Iterative, non-linear workflows.</b> Bioinformaticians loop through building, testing and refining. There is no single correct sequence of steps to observe or score.</li>
      <li><b>Cognitive, diagnostic reasoning.</b> Debugging, resolving dependency conflicts and investigating unexpected results happen in the analyst's head, not as visible steps.</li>
      <li><b>Multiple valid approaches.</b> Two people may solve the same problem with entirely different tools. DOPs assume a single standard method.</li>
      <li><b>Unpredictable failure modes.</b> Version mismatches, corrupt files, contamination and poor-quality data need investigation that cannot be scripted in advance.</li>
      <li><b>Invisible decision-making.</b> The most consequential decisions are made in code or in reasoning, neither of which an observer can see in real time.</li>
    </ul>
  </div>
</div>
```

In the tasks on the left, a DOP gives meaningful evidence of competency that is proportionate to the task and straightforward to document.

:::{admonition} In Exemplar sequencing
:class: exemplar

Checking the pipeline status, step 1 of EX-BIO-SOP-002, is marked as a DOP task in BIO-SOP-009. An observer authorised at Full SOP (independent) watches the member of staff do it on two occasions, on production or training data, and records each observation. Once both are satisfactory, the member of staff is authorised for that task, even if their full competency profile is not yet signed off.

AB, the bioinformatician whose records appear later in this guide, was observed checking the pipeline status twice in their first month: once on a training run and once on a production run. They were authorised for that task before the rest of their profile was signed off.

Investigating a failed run, beyond a simple relaunch, is not a DOP task. It falls under Troubleshooting in the SOP's competency mapping, and is assessed through the portfolio.
:::

:::{warning}
Applying DOPs to tasks where analyst judgement is central risks assessing superficial behaviour rather than genuine competence. It may also penalise bioinformaticians for taking valid alternative approaches, which is a poor basis for competency evidence under either standard.
:::

---

## What to use instead

For work that cannot be observed, this guide proposes a competency framework, with competence shown through a portfolio of evidence. DOPs are kept for routine procedural tasks, and the two approaches work together (see {ref}`integrating DOPs <integrating-dops>`).

```{raw} html
<a class="g-next" href="4_intro_to_competency_frameworks.html">Next: Competency frameworks &rarr;<small>Why frameworks suit bioinformatics, and the four competency levels</small></a>
```
