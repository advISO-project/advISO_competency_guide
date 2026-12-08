# A bioinformatics skills framework for pathogen genomics

This competency framework has been developed to support bioinformatics practice in pathogen genomics, and is adapted from the framework used by the advISO project partner Public Health Wales, which itself was based upon the framework developed by the [Centers for Disease Control and Prevention (CDC)](https://www.cdc.gov/mmwr/preview/mmwrhtml/su6401a1.htm). It provides a structured description of the skills and responsibilities required across the breadth of work undertaken by bioinformaticians working with pathogen-genomics data.

The framework is designed to describe responsibilities rather than roles. Bioinformatics teams vary widely in structure, and individuals often contribute across multiple areas depending on service needs, expertise, and organisational context. By focusing on responsibilities, the framework remains applicable to all members of a bioinformatics team, regardless of job title, seniority, or local team configuration.

Although the framework presented here is tailored to pathogen genomics, it has been intentionally designed to be easily adapted to other areas of clinical bioinformatics. By replacing the domain-specific competencies in {ref}`Competency Area 5 <CompArea5>`, the same structure can be applied to fields such as rare-disease genomics, cancer genetics, or other diagnostic and research applications.


:::{admonition} In Exemplar sequencing
:class: exemplar

The Exemplar sequencing bioinformatics team uses the framework as set out on this page, with Competency Area 5 unchanged because the service is pathogen genomics. Two sub-areas, **6.4 System monitoring** and **7.1 Pipeline orchestration**, are marked as fast-changing in BIO-SOP-009, so levels in them are reassessed every year rather than every two years.
:::

---

## The framework at a glance

The framework has eight competency areas, divided into sub-areas. Each sub-area is described at four levels. Select an area to go to it.

```{raw} html
<div class="fw-grid">
  <a class="fw-card" href="#area-1" style="--c:#9A4541"><span class="fw-num">1</span><span class="fw-body"><b>Biology and computer science knowledge</b><span class="fw-obj">Develops new understandings of computer science domains to apply to biological problems.</span><span class="fw-pills"><span class="fw-pill">1.1 Biology principles</span><span class="fw-pill">1.2 Computer science principles</span></span></span></a>
  <a class="fw-card" href="#area-2" style="--c:#9A4541"><span class="fw-num">2</span><span class="fw-body"><b>Statistical methods knowledge</b><span class="fw-obj">Demonstrates the ability to apply knowledge of statistical methods for analysis of biological data.</span><span class="fw-pills"><span class="fw-pill">2.1 Statistical analysis</span></span></span></a>
  <a class="fw-card" href="#area-3" style="--c:#9A4541"><span class="fw-num">3</span><span class="fw-body"><b>Biological data analysis</b><span class="fw-obj">Demonstrates the ability to analyse microbiological data, principally using genome sequence data.</span><span class="fw-pills"><span class="fw-pill">3.1 Analysis</span><span class="fw-pill">3.2 Interpretation</span><span class="fw-pill">3.3 Visualisation</span><span class="fw-pill">3.4 Communication</span></span></span></a>
  <a class="fw-card" href="#area-4" style="--c:#9A4541"><span class="fw-num">4</span><span class="fw-body"><b>Biological data management</b><span class="fw-obj">Demonstrates the ability to perform data management, storage, and retrieval.</span><span class="fw-pills"><span class="fw-pill">4.1 Structures</span><span class="fw-pill">4.2 Management</span><span class="fw-pill">4.3 Storage and retrieval</span></span></span></a>
  <a class="fw-card" href="#area-5" style="--c:#9A4541"><span class="fw-num">5</span><span class="fw-body"><b>Domain-specific expertise</b><span class="fw-obj">Demonstrates domain-specific expertise to support activities undertaken in the unit and provide informed advice.</span><span class="fw-pills"><span class="fw-pill">5.1 Genomic epidemiology</span><span class="fw-pill">5.2 Population genomics</span><span class="fw-pill">5.3 Pathogen genomics</span></span></span></a>
  <a class="fw-card" href="#area-6" style="--c:#9A4541"><span class="fw-num">6</span><span class="fw-body"><b>System administration</b><span class="fw-obj">Carries out the infrastructure-focused responsibilities necessary to maintain, secure, and optimise the computational environment used for bioinformatics.</span><span class="fw-pills"><span class="fw-pill">6.1 Compute allocation</span><span class="fw-pill">6.2 Software &amp; environments</span><span class="fw-pill">6.3 Storage &amp; lifecycle</span><span class="fw-pill">6.4 System monitoring</span><span class="fw-pill">6.5 Security &amp; access</span></span></span></a>
  <a class="fw-card" href="#area-7" style="--c:#9A4541"><span class="fw-num">7</span><span class="fw-body"><b>Workflow engineering and software development</b><span class="fw-obj">Demonstrates the ability to develop, maintain, and optimise bioinformatics pipelines, workflows, and supporting software.</span><span class="fw-pills"><span class="fw-pill">7.1 Pipeline orchestration</span><span class="fw-pill">7.2 Containers &amp; reproducibility</span><span class="fw-pill">7.3 Bioinformatics software</span><span class="fw-pill">7.4 Version control &amp; collaboration</span></span></span></a>
  <a class="fw-card" href="#area-8" style="--c:#9A4541"><span class="fw-num">8</span><span class="fw-body"><b>Quality management</b><span class="fw-obj">Demonstrates expertise to support quality management activities undertaken in the unit and provide informed advice.</span><span class="fw-pills"><span class="fw-pill">8.1 Document control</span><span class="fw-pill">8.2 Validation</span><span class="fw-pill">8.3 Auditing</span></span></span></a>
</div>
```

### How to read the levels

Each sub-area is described at four levels, a simplified form of the {ref}`Dreyfus model <dreyfus-model>`. A person's level in a sub-area is the highest one their evidence supports.

```{raw} html
<div class="fw-key">
  <div class="fw-k"><span class="level-beginner">Beginner</span><span>Needs guidance and supervision, and is building foundational knowledge.</span></div>
  <div class="fw-k"><span class="level-competent">Competent</span><span>Works with minimal supervision, but may need support with complex or new situations.</span></div>
  <div class="fw-k"><span class="level-proficient">Proficient</span><span>Works independently and handles complex and new situations effectively.</span></div>
  <div class="fw-k"><span class="level-expert">Expert</span><span>Leads and innovates, guides others and contributes to the discipline.</span></div>
</div>
<p class="fw-fastnote"><span class="fw-fast">Fast-changing</span> marks sub-areas where tools and practice change quickly. In the Pathogen Exemplar case study these are reassessed every year rather than every two.</p>
```

---

## Competency Area 1: Biology and computer science knowledge

```{raw} html
<p class="fw-sub" id="area-1" style="--c:#9A4541">Develops new understandings of computer science domains to apply to biological problems.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-1-1"><div class="fw-sah"><span class="fw-code">1.1</span><b>Biology principles</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Identifies potential biological problems to be addressed by computer science techniques</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Determines biological problems to be addressed by computer science techniques</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Evaluates the effectiveness of the selected computer science technique(s) in addressing biological problems</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Selects biological problems to be addressed by computer science techniques</span></div></div>
  <div class="fw-sa" id="sub-1-2"><div class="fw-sah"><span class="fw-code">1.2</span><b>Computer science principles</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Identifies computer science domains to apply to biological problems</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Applies computer science domains to biological problems</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Evaluates computer science domains to apply to biological problems</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops new understandings of computer science domains to apply to biological problems</span></div></div>
</div>
```

---

## Competency Area 2: Statistical methods knowledge

```{raw} html
<p class="fw-sub" id="area-2" style="--c:#9A4541">Demonstrates the ability to apply knowledge of statistical methods for analysis of biological data.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-2-1"><div class="fw-sah"><span class="fw-code">2.1</span><b>Statistical analysis</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Prepares data for processing</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Uses simple statistical analysis to analyse trends and patterns and to draw conclusions related to the biological data</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Compares findings to any related data sets</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Oversees selection of advanced statistical methods applicable to specific bioinformatics analyses</span></div></div>
</div>
```

---

## Competency Area 3: Biological data analysis

```{raw} html
<p class="fw-sub" id="area-3" style="--c:#9A4541">Demonstrates the ability to analyse microbiological data, principally using genome sequence data.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-3-1"><div class="fw-sah"><span class="fw-code">3.1</span><b>Analysis</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Selects which existing tools and algorithms to use for any given analysis</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Determines options and parameters of tools to meet specified needs of a given data analysis</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Implements new software tools to address unmet needs or improve current processes</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Creates stand-alone analysis tools/pipelines</span></div></div>
  <div class="fw-sa" id="sub-3-2"><div class="fw-sah"><span class="fw-code">3.2</span><b>Interpretation</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Identifies data pertinent to the analysis problem</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Formulates results of analyses, including information in the form of graphs, charts, and tables</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Interprets results within the context of the analysis problem</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Generates hypotheses to predict future implications based on the evaluation of data analyses</span></div></div>
  <div class="fw-sa" id="sub-3-3"><div class="fw-sah"><span class="fw-code">3.3</span><b>Visualisation</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Uses data visualisation and representation tools to present results of data analyses</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Selects visualisation and representation tools for specified bioinformatics problems</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Evaluates representation and visualisation tools for summarising data analyses</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Modifies existing visualisation and representation tools to provide insight into bioinformatics analyses</span></div></div>
  <div class="fw-sa" id="sub-3-4"><div class="fw-sah"><span class="fw-code">3.4</span><b>Communication</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Discusses bioinformatics with other scientists within their institution</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Initiates bioinformatics collaborations with colleague</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Facilitates knowledge-sharing with stakeholders</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Contributes to new findings and meaningful advancements in bioinformatics through the evaluation and sharing of knowledge</span></div></div>
</div>
```

---

## Competency Area 4: Biological data management

```{raw} html
<p class="fw-sub" id="area-4" style="--c:#9A4541">Demonstrates the ability to perform data management, storage, and retrieval.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-4-1"><div class="fw-sah"><span class="fw-code">4.1</span><b>Structures</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Demonstrates basic knowledge of data structures</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Applies knowledge of data structures to relevant problems</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Manipulates data structures to address biological problems</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops new data structures</span></div></div>
  <div class="fw-sa" id="sub-4-2"><div class="fw-sah"><span class="fw-code">4.2</span><b>Management</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Describes data management techniques</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Applies knowledge of data management techniques to relevant problems</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Evaluates data management techniques</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops new data management techniques</span></div></div>
  <div class="fw-sa" id="sub-4-3"><div class="fw-sah"><span class="fw-code">4.3</span><b>Storage and retrieval</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Describes data storage and retrieval techniques</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Applies knowledge of data storage and retrieval techniques</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Evaluates data storage and retrieval techniques</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops new data storage and retrieval techniques</span></div></div>
</div>
```

---

(CompArea5)=
## Competency Area 5: Domain-specific expertise

```{raw} html
<p class="fw-sub" id="area-5" style="--c:#9A4541">Demonstrates domain-specific expertise to support activities undertaken in the unit and provide informed advice.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-5-1"><div class="fw-sah"><span class="fw-code">5.1</span><b>Genomic epidemiology</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Is able to perform basic interpretation of phylogenetic trees</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Understands different methods for inferring transmissions (e.g. SNP addressing) and can use this to predict transmission</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Understands confounders (such as recombination) that can affect transmission inference and how this can be mitigated</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Is able to undertake and develop advanced, model-based approaches to infer transmission events</span></div></div>
  <div class="fw-sa" id="sub-5-2"><div class="fw-sah"><span class="fw-code">5.2</span><b>Population genomics</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Understands the application of basic clustering approaches to subdivide populations</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Is able to use clustering approaches to subdivide populations and detect recombination</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Is able to integrate clustering approaches into other analyses to understand the population structure of pathogens</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Is able to develop new clustering algorithms to subdivide populations</span></div></div>
  <div class="fw-sa" id="sub-5-3"><div class="fw-sah"><span class="fw-code">5.3</span><b>Pathogen genomics</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Is able to perform pairwise comparative genomics investigations</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Is able to work with multiple genomes to characterise genomic differences</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Is able to use pathogen genomics to characterise samples with respect to databases of organisms and genes</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Contributes novel findings about pathogens using genomics. Is able to develop and apply new approaches/ways of analysing pathogen genomic data</span></div></div>
</div>
```

---

## Competency Area 6: System administration

```{raw} html
<p class="fw-sub" id="area-6" style="--c:#9A4541">Carries out the infrastructure-focused responsibilities necessary to maintain, secure, and optimise the computational environment used for bioinformatics.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-6-1"><div class="fw-sah"><span class="fw-code">6.1</span><b>Compute allocation</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Describe available computing resources and capacity</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Allocates computing resources</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Manages allocation of multiple computing resources</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops new methods for allocation of computing resources</span></div></div>
  <div class="fw-sa" id="sub-6-2"><div class="fw-sah"><span class="fw-code">6.2</span><b>Software &amp; environments</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Installs software using established procedures</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Maintains software stacks and manages environments (e.g. conda)</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Optimises environments, resolves dependency issues, and ensures reproducibility</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Designs organisation-wide environment strategies and standardised software stacks</span></div></div>
  <div class="fw-sa" id="sub-6-3"><div class="fw-sah"><span class="fw-code">6.3</span><b>Storage &amp; lifecycle</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Describes storage systems and follows data-organisation procedures</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Manages storage allocation and applies retention policies</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Oversees data lifecycle processes including archival, backup, and retrieval</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Designs large-scale storage architectures and long-term data-lifecycle strategies</span></div></div>
  <div class="fw-sa" id="sub-6-4"><div class="fw-sah"><span class="fw-code">6.4</span><b>System monitoring</b> <span class="fw-fast">Fast-changing</span></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Uses basic monitoring tools to observe system status</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Identifies simple performance issues and reports them appropriately</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Diagnoses and resolves performance issues across compute and storage systems</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Designs performance-optimised system architectures and monitoring frameworks</span></div></div>
  <div class="fw-sa" id="sub-6-5"><div class="fw-sah"><span class="fw-code">6.5</span><b>Security &amp; access</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Follows security procedures and uses approved authentication methods</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Manages user accounts, permissions, and routine access controls</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Implements security controls, audits access, and ensures compliance with policies</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Designs secure, compliant infrastructure and organisation-wide access-control strategies</span></div></div>
</div>
```

---

## Competency Area 7: Workflow engineering and software development

```{raw} html
<p class="fw-sub" id="area-7" style="--c:#9A4541">Demonstrates the ability to develop, maintain, and optimise bioinformatics pipelines, workflows, and supporting software.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-7-1"><div class="fw-sah"><span class="fw-code">7.1</span><b>Pipeline orchestration</b> <span class="fw-fast">Fast-changing</span></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Runs existing workflows using standard parameters</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Modifies workflow parameters and resolves routine failures</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Designs and maintains workflows using engines such as Nextflow</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops organisation-wide workflow strategies and optimises distributed execution</span></div></div>
  <div class="fw-sa" id="sub-7-2"><div class="fw-sah"><span class="fw-code">7.2</span><b>Containers &amp; reproducibility</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Uses existing containers (Docker/Singularity)</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Builds simple containers for routine analyses</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Designs reproducible containerised environments for pipelines</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Develops container strategies and maintains internal registries</span></div></div>
  <div class="fw-sa" id="sub-7-3"><div class="fw-sah"><span class="fw-code">7.3</span><b>Bioinformatics software</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Writes simple scripts following templates</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Develops small tools and contributes to shared codebases</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Designs robust, maintainable tools and follows best practices (testing, versioning)</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Leads development of new tools, frameworks, or libraries</span></div></div>
  <div class="fw-sa" id="sub-7-4"><div class="fw-sah"><span class="fw-code">7.4</span><b>Version control &amp; collaboration</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Uses Git to track changes</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Works with branches, pull requests, and reviews</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Manages repositories and enforces coding standards</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Designs development workflows and oversees collaborative engineering practices</span></div></div>
</div>
```

---

## Competency Area 8: Quality management

```{raw} html
<p class="fw-sub" id="area-8" style="--c:#9A4541">Demonstrates expertise to support quality management activities undertaken in the unit and provide informed advice.</p>
<div class="fw-subs" style="--c:#9A4541">
  <div class="fw-sa" id="sub-8-1"><div class="fw-sah"><span class="fw-code">8.1</span><b>Document control</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Understand the reason and need for document control processes</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Can draft and carry out reviews of documentation and provide viable feedback</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Can utilise and navigate controlled documents within the QMS with sufficient skill and knowledge, and can add tasks for users to complete within the QMS</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Can review, authorise, and publish new documentation within the QMS</span></div></div>
  <div class="fw-sa" id="sub-8-2"><div class="fw-sah"><span class="fw-code">8.2</span><b>Validation</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Understands the purpose of validation and follows established procedures under supervision</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Performs validation tasks independently, applies protocols correctly, and documents outcomes accurately</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Designs validation plans, evaluates results, and advises on appropriate validation methods</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Leads validation activities, defines standards and acceptance criteria, and develops organisation-wide validation approaches</span></div></div>
  <div class="fw-sa" id="sub-8-3"><div class="fw-sah"><span class="fw-code">8.3</span><b>Auditing</b></div><div class="fw-row"><span class="level-beginner">Beginner</span><span class="fw-desc">Understands the purpose of audits and follows established audit procedures under supervision</span></div><div class="fw-row"><span class="level-competent">Competent</span><span class="fw-desc">Carries out audit tasks independently, gathers evidence, and documents findings accurately</span></div><div class="fw-row"><span class="level-proficient">Proficient</span><span class="fw-desc">Plans audits, evaluates compliance, identifies non-conformities, and advises on corrective actions</span></div><div class="fw-row"><span class="level-expert">Expert</span><span class="fw-desc">Leads audit activities, defines audit strategies, and oversees organisation-wide audit processes</span></div></div>
</div>
```

```{raw} html
<style>
.fw-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin:12px 0 18px; }
.rst-content a.fw-card, a.fw-card { display:flex; gap:12px; border:1px solid #E1E4E8; border-left:5px solid var(--c); border-radius:8px; padding:10px 12px; background:#fff; color:inherit !important; text-decoration:none !important; transition:transform .15s, box-shadow .15s; }
a.fw-card:hover { transform:translateY(-2px); box-shadow:0 6px 14px rgba(0,0,0,.1); }
.fw-num { flex:0 0 30px; height:30px; border-radius:50%; background:var(--c); color:#fff; font-weight:700; display:flex; align-items:center; justify-content:center; }
.fw-body b { display:block; color:#14171C; line-height:1.3; }
.fw-obj { display:block; color:#555D6A; font-size:13.5px; line-height:1.4; margin:2px 0 6px; }
.fw-pills { display:flex; flex-wrap:wrap; gap:4px; }
.fw-pill { font-size:11.5px; background:#F3F5F7; border:1px solid #E1E4E8; border-radius:10px; padding:1px 8px; color:#404040; }
.fw-key { display:grid; grid-template-columns:1fr 1fr; gap:8px; margin:10px 0 8px; }
.fw-k { display:flex; gap:10px; align-items:flex-start; background:#fff; border:1px solid #E1E4E8; border-radius:8px; padding:8px 10px; font-size:14px; color:#404040; }
.fw-k > span:first-child { flex:0 0 92px; text-align:center; }
.fw-fastnote { font-size:13.5px; color:#555D6A; margin:4px 0 0 !important; }
.fw-fast { display:inline-block; font-size:11px; font-weight:600; background:#FFF4E5; color:#9A5B0E; border:1px solid #F1D9B5; border-radius:10px; padding:1px 8px; vertical-align:2px; margin-left:6px; }
.fw-fastnote .fw-fast { margin-left:0; }
.rst-content p.fw-sub, p.fw-sub { color:#404040; font-size:105%; border-left:4px solid var(--c); padding:2px 0 2px 12px; margin:-4px 0 14px !important; scroll-margin-top:20px; }
.fw-subs { display:flex; flex-direction:column; gap:10px; margin:0 0 18px; }
.fw-sa { border:1px solid #E1E4E8; border-top:3px solid var(--c); border-radius:8px; background:#fff; overflow:hidden; scroll-margin-top:20px; }
.fw-sah { display:flex; align-items:center; gap:8px; padding:8px 12px; background:#F7F8FA; border-bottom:1px solid #EEF0F3; }
.fw-sah b { color:#14171C; }
.fw-code { font:700 12px SFMono-Regular, Menlo, Consolas, monospace; color:#fff; background:var(--c); border-radius:4px; padding:2px 6px; }
.fw-row { display:flex; gap:12px; align-items:flex-start; padding:7px 12px; border-top:1px solid #F1F3F5; font-size:14.5px; line-height:1.45; }
.fw-row:first-of-type { border-top:0; }
.fw-row > span:first-child { flex:0 0 92px; text-align:center; font-size:12.5px; padding:2px 6px !important; }
.fw-desc { color:#404040; }
@media (max-width:720px) { .fw-grid, .fw-key { grid-template-columns:1fr; } .fw-row { flex-direction:column; gap:4px; } .fw-row > span:first-child { flex:none; } }
.fw-code { background:#F5F3F2 !important; color:#7A3532 !important; }
.fw-sa { border-top-width:1px !important; }
.fw-sah { background:#FAF9F8 !important; }
.fw-pill { background:#fff !important; }
</style>
```
