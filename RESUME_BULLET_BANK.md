# Resume Bullet Bank

This file is the canonical evidence reservoir for tailored resumes. It tags Kevin's reusable resume bullets by archetype so tailored resumes can be created quickly and consistently from `MASTER_RESUME_TEMPLATE.md`.

Use this as guidance, not a mechanical scoring system. A high score means "usually lead with this bullet for this cluster." A lower score means "use only when the JD specifically asks for it or when page budget allows."

## Cluster Codes

- `HWD`: Health, Wearables, Neurotech, And Digital Biomarkers.
- `SAR`: Sensor AI, Robotics, Autonomy, And Edge Perception.
- `BSP`: Bayesian Estimation, Signal Processing, And Physical Systems Research.
- `IOT`: Industrial And Operational Time-Series ML.
- `CLP`: Closed-Loop Physical AI And Self-Learning Systems.

## Score Meaning

- `3`: Lead evidence for this cluster.
- `2`: Strong supporting evidence.
- `1`: Optional or context-dependent.
- `0`: Usually omit or compress heavily.

## Use Rules

- Start with the JD archetype's core signals, then use this bank to choose bullets.
- Prefer bullets scored `3` in the primary cluster, but do not keep all of them automatically.
- Borrow `2` or `3` bullets from a secondary cluster when the JD clearly blends clusters.
- Drop even high-scoring bullets when they are redundant, too detailed, or not needed for the three-page target.
- Create new bullets rarely. When a new bullet is created for a role, record it in the audit and decide whether to add it here as `provisional`.
- Do not invent evidence. Rewrite, merge, or split only from known master-resume material unless Kevin supplies new facts.
- Broad and detailed variants serve different audiences. Prefer broad wording for scientific/modeling roles; use implementation detail when software ownership, reproducibility, research computing, or engineering standards are central. Select one version of the same accomplishment and avoid repeating it through overlapping IDs. Evidence notes are tailoring guidance, not resume text.

## Core Research Theme Bullets

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| CORE-01 | Sensor inference under uncertainty | 3 | 3 | 3 | 2 | 3 | Usually keep. It is the broadest bridge across clusters. |
| CORE-02 | Time-series and spatiotemporal ML | 3 | 2 | 3 | 3 | 2 | Usually keep unless the JD is purely product/leadership. |
| CORE-03 | Computer vision and thermal imaging | 3 | 3 | 2 | 2 | 2 | Lead for CV, sensor, edge, and medical imaging roles; compress for non-CV roles. |
| CORE-04 | Simulation and synthetic data | 2 | 2 | 3 | 1 | 3 | Lead for physical systems, closed-loop, simulation, synthetic-data, or sparse-observation roles. |
| CORE-05 | Research-to-product translation | 3 | 2 | 2 | 3 | 3 | Usually keep for startups, productized ML, regulated systems, and senior roles. |
| CORE-06 | Deployment-honest validation | 3 | 3 | 3 | 3 | 3 | Usually keep. Strong cross-cluster differentiator. |

## Podimetrics

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| POD-01 | On-device fall-risk estimation | 3 | 3 | 2 | 2 | 3 | Lead for edge, embedded, estimation, health, and closed-loop-ish roles; sensor-fusion variant exposes four-sensor center-of-pressure and sway-speed implementation. |
| POD-02 | Robust estimator validation | 3 | 2 | 3 | 3 | 3 | Lead for validation, uncertainty, deployment, drift, and sparse/noisy data. |
| POD-03 | Adaptive fall-risk monitoring | 3 | 1 | 2 | 3 | 3 | Lead for longitudinal monitoring, personalized baselines, operational alerts, and adaptive systems. |
| POD-04 | Adaptive alert logic | 3 | 1 | 2 | 3 | 3 | Strong for health decisioning, alerting, production monitoring, and action-under-uncertainty. |
| POD-05 | Production thermal CV and signal-processing pipeline | 3 | 3 | 2 | 2 | 2 | Lead for computer vision, medical device algorithms, production CV, and sensor perception. |
| POD-06 | Second-generation device enablement | 3 | 2 | 2 | 3 | 2 | Strong for transfer/tuning, hardware variation, product deployment, and production diagnostics. |
| POD-07 | Personalized DFU detection prototype | 3 | 1 | 2 | 1 | 2 | Use for clinical personalization, biomarkers, baselines, or adaptive detection; often compress. |
| POD-08 | Framewise foot tracking prototype | 2 | 3 | 2 | 1 | 2 | Use for tracking, segmentation, sequence imaging, and perception roles. |
| POD-09 | Physics-informed thermal modeling | 3 | 2 | 3 | 1 | 3 | Lead for physical modeling, synthetic data, simulation, and scientific ML. |
| POD-10 | Next Best Action analytics | 2 | 0 | 0 | 3 | 1 | Lead for digital health decisioning, intervention analytics, operations, or A/B testing; omit for pure sensor research. |
| POD-11 | Cross-functional technical leadership | 3 | 2 | 2 | 3 | 3 | Keep for senior, lead, startup, regulated, or cross-functional roles. |
| POD-12 | Production scan-pipeline ownership and QC integration | 2 | 2 | 1 | 3 | 2 | Prefer over POD-05 for scientific software leadership, production code ownership, refactoring, and external-module integration; avoid repeating the same pipeline accomplishment in both. |
| POD-13 | Event-driven AWS thermal pipeline | 3 | 3 | 1 | 3 | 2 | Use for AWS/event-driven production pipelines, edge-to-cloud systems, model/API outputs, downstream tools, and provider communications. |
| POD-14 | SmartMat+ edge-to-cloud estimator outputs | 3 | 3 | 2 | 2 | 3 | Use for edge inference, telemetry-backed cloud outputs, sensor-product jobs, and embedded-to-cloud ML framing. |
| POD-15 | PR-triggered pipeline sandbox validation | 2 | 2 | 1 | 3 | 2 | Supporting evidence for isolated integration testing, GitHub Actions, and version-controlled pipeline configuration. Do not claim Terraform authoring or infrastructure ownership. |

## Cohen Veterans Bioscience

In separate-role mode, default placement matters because CVB has three title/date buckets. Use the placement below unless a bullet genuinely spans titles, and explain overrides in final notes or the requested audit. In optional grouped mode, put ordered company-wide CVB bullets in `experience.cvb_grouped` instead; the generator retains all three official title/date lines without assigning each bullet to a specific period. See the tailoring guide for layout selection.

- `cvb_director`: `CVB-01` to `CVB-06`, plus `CVB-17` when research-ops/team-enablement work is relevant.
- `cvb_associate_director`: `CVB-07`, `CVB-08`, `CVB-10` to `CVB-12`, `CVB-20`, plus `CVB-18` when knowledge-graph/database work is relevant and the resume benefits from grouping the late Senior Data Scientist / early Associate Director transition platform work with the Associate Director sensor-analytics story. `CVB-09` may be placed here only when the resume benefits from grouping late Senior Data Scientist / early Sensor Analytics transition work with the Associate Director sensor-analytics story.
- `cvb_senior_ds`: `CVB-09`, `CVB-13` to `CVB-16`, `CVB-18`, `CVB-19`. `CVB-09` defaults here because the sampling-rate ablation work occurred in Kevin's final months as Senior Data Scientist. `CVB-18` is a legitimate spanning/transition bullet: the dated EaSiEco/knowledge-graph/database materials are concentrated in the 2018-2019 Senior Data Scientist period, but some work continued into the first several Associate Director months.
- `CVB-24` covers Parkinson's/UPDRS exploratory analyses directed by Kevin and implemented by his direct report. Exact title-period placement is unconfirmed; use grouped CVB mode or confirm dates before assigning a narrow title/date bucket.
- `CVB-21` (SensorNet) belongs with the Sensor Analytics team work; `CVB-22` (cloud tooling) combines an early EC2 setup with later team tooling; `CVB-23` (code/pipeline review) describes work across projects. Exact title boundaries for these newly supplied facts are not established. Use a combined CVB entry when appropriate, or confirm placement before assigning a narrow title/date bucket.

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| CVB-01 | Technical leadership and mentorship | 3 | 1 | 1 | 2 | 1 | Keep for lead/principal roles; compress for individual-contributor research roles. |
| CVB-02 | Program leadership | 3 | 0 | 0 | 1 | 0 | Use for leadership, grants, nonprofit/research orgs, or Motif-like roadmap roles. |
| CVB-03 | Wearable study design and evaluation | 3 | 1 | 2 | 1 | 1 | Lead for clinical study design, validation, sensor synchronization, and free-living data. |
| CVB-04 | Sleep sensor validation | 3 | 1 | 2 | 0 | 0 | Use for wearable validation, sleep, biosignals, DTW, or measurement mismatch. |
| CVB-05 | Parkinson's research leadership | 3 | 1 | 1 | 1 | 0 | Lead for health/neuro roles; compress for non-health roles. |
| CVB-06 | Multimodal wearable data processing | 3 | 1 | 1 | 2 | 1 | Use for data infrastructure, longitudinal data, queryable datasets, and pipeline roles. |
| CVB-07 | Parkinson's digital biomarkers | 3 | 1 | 1 | 1 | 0 | Lead for digital biomarkers, neurotech, Parkinson's, grants, and wearable health. |
| CVB-08 | Free-living Parkinson's monitoring | 3 | 2 | 1 | 1 | 0 | Strong for weak supervision, wearable ML, gait, and real-world sensor classification. |
| CVB-09 | Wearable gesture recognition | 3 | 2 | 2 | 1 | 1 | Strong for learned accelerometer/gyroscope sensor fusion, IMUs, activity recognition, ablations, signal processing, and wearable algorithms. Default to Senior Data Scientist; optionally place in Associate Director only when grouping late-Sr-DS / early-Sensor-Analytics transition work improves the resume. |
| CVB-10 | End-to-end biosignal modeling | 3 | 1 | 2 | 1 | 0 | Use for biosignal ML, deep sequence models, ablations, and replacing classical pipelines. |
| CVB-11 | Cross-domain representation learning | 3 | 2 | 2 | 0 | 1 | Use when transfer/domain adaptation, shared representations, DRCN/autoencoders, patient-level personalization, or general-to-subject adaptation is called out. |
| CVB-12 | Weakly supervised learning | 2 | 2 | 1 | 1 | 0 | Use for unlabeled data, weak supervision, activity detection, and real-world model framing. |
| CVB-13 | Research strategy | 2 | 0 | 0 | 1 | 0 | Use for senior judgment, feasibility, data strategy, or executive communication; avoid if space is tight. |
| CVB-14 | Clinician-friendly machine learning | 3 | 0 | 1 | 2 | 0 | Use for interpretable ML, clinical stakeholders, EHR risk, and skeptical audiences. |
| CVB-15 | Deployment-honest validation | 3 | 1 | 2 | 2 | 2 | Strong for leakage, time-ordering bias, LOSO validation, and small-cohort rigor. |
| CVB-16 | Early-term birth prediction | 2 | 0 | 1 | 1 | 0 | Usually omit unless maternal health, EEG-derived clinical features, missing data, clinical ML, or leakage detection is relevant. |
| CVB-17 | Reproducible team workflows and tooling | 1 | 0 | 1 | 2 | 1 | Use for lead, platform-minded, research-ops, or team enablement roles; otherwise compress. |
| CVB-18 | Wearables knowledge graph and database evaluation | 2 | 0 | 1 | 2 | 1 | Use for knowledge graphs, databases, schema design, wearable-to-biology mapping, or ontology-ish roles. |
| CVB-19 | Sensor-driven questionnaire estimation | 3 | 1 | 2 | 1 | 2 | Lead for passive sensing, mental health, clinic-assessment proxy modeling, patient-state estimation, and strategic pivot from unsupported wearable-suicide prediction asks. |
| CVB-20 | Biosignal ablation leadership variant | 3 | 1 | 2 | 1 | 1 | Variant of CVB-10 for staff, lead, manager, or principal roles where experiment design, delegation, and team direction matter; usually choose either CVB-10 or CVB-20, not both. |
| CVB-21 | SensorNet reusable biosignal modeling package | 3 | 2 | 2 | 2 | 2 | Lead for scientific software, reusable ML libraries, configurable model APIs, time-series tooling, and reproducibility. Complement CVB-10/20 only if software design and modeling results each earn separate space. |
| CVB-22 | AWS research-computing access and workflow tooling | 2 | 1 | 2 | 2 | 1 | Concrete computing-focused alternative to broad CVB-17; use for Linux/AWS environments, IAM role assumption, synchronization, and team enablement. Usually choose one of CVB-17/22. |
| CVB-23 | Cross-project scientific code and leakage review | 3 | 1 | 2 | 2 | 2 | Use for scientific software quality, peer code review, and validation standards. Distinguish recurring cross-project review from the specific CVB-15 validation redesign; avoid redundant leakage bullets. |
| CVB-24 | Exploratory wearable correlates of Parkinson's severity | 3 | 1 | 2 | 1 | 1 | Use for exploratory UPDRS relationships, raw/derived wearable measures, hypothesis generation, and research direction; direct report performed analysis, results unconfirmed. |

## WWE

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| WWE-01 | Production viewership data products | 0 | 0 | 0 | 3 | 0 | Use for production data products, dashboards, business impact, and pipeline ownership. |
| WWE-02 | Real-time executive analytics | 0 | 0 | 0 | 2 | 0 | Use for operational dashboards, live decisions, and stakeholder-facing analytics. |
| WWE-03 | Production customer behavior analytics | 1 | 0 | 0 | 3 | 0 | Use for segmentation, churn, A/B testing, and automated ML/reporting pipelines. |
| WWE-04 | Churn modeling and neural-network experimentation | 0 | 0 | 0 | 2 | 0 | Use for applied ML performance gains; usually compress behind newer sensor work. |
| WWE-05 | Transfer learning and fine-tuning for computer vision | 1 | 3 | 1 | 0 | 0 | Use as optional evidence when the JD asks for transfer learning, fine-tuning, pretrained-model adaptation, computer vision, or small-data model diagnostics. |
| WWE-06 | Social-platform measurement and data remediation | 0 | 0 | 0 | 3 | 0 | Lead for data engineering, API integration, vendor-gap discovery, stakeholder persuasion, and operational analytics. |
| WWE-07 | Live-event analytics latency reduction | 0 | 0 | 0 | 3 | 0 | Use for real-time dashboards, executive analytics, streaming/live operations, or latency-sensitive reporting. |
| WWE-08 | Revenue attribution and behavioral research | 0 | 0 | 0 | 2 | 0 | Use for attribution, survey fusion, sentiment analysis, customer behavior, or business analytics roles. |
| WWE-09 | AWS automated scoring to Redshift | 0 | 0 | 0 | 3 | 0 | Use for automated model scoring, warehouse/dashboard consumption, AWS pipelines, and stakeholder-facing ML outputs. |
| WWE-10 | Streaming-account anomaly and enforcement investigation | 0 | 0 | 0 | 3 | 0 | Lead for investigative analytics, anomaly detection, fraud-adjacent work, SQL validation, visualization, and challenging operational assumptions. Do not imply established user intent or include an unverified settlement amount. |
| WWE-11 | Shared GPU-enabled AWS/Linux research environment | 1 | 1 | 2 | 2 | 1 | Use for scientific computing, shared GPU/Linux administration, researcher support, and scheduled data workloads. Single-instance experience; do not label as cluster/distributed HPC. |
| WWE-12 | Reusable R ingestion-to-reporting package | 1 | 0 | 2 | 3 | 1 | Lead for reusable packages, automated analysis/reporting, maintainability, and consultant handoff. HTML reports are not evidence of web-application ownership. |
| WWE-13 | Cost-sensitive churn evaluation and targeting | 0 | 0 | 1 | 3 | 1 | Lead for model evaluation, decision thresholds, imbalanced outcomes, and cost-sensitive analytical judgment; economic results are scenarios. |
| WWE-14 | Email winback campaign analysis | 0 | 0 | 0 | 3 | 0 | Use for completed campaign/A/B analysis; assignment, effects, and design ownership are not recalled. |
| WWE-15 | Recurring executive content-performance reporting | 0 | 0 | 0 | 3 | 0 | Use for ongoing metrics/reporting ownership and senior stakeholder delivery; distinct from live-event latency. |

## MachineSaidGo / Independent Research Projects

MachineSaidGo is Kevin's LLC / exploratory side-project umbrella. Do not place it in the main chronological Experience section by default because it can complicate the CVB timeline. Use `project_ids` and a compact `Selected Research Projects` section only when the JD specifically rewards self-supervised video, computer vision, behavioral analysis, scientific simulation, surrogate modeling, consulting/startup initiative, transformer sequence modeling, learned embeddings, recommender prototyping, or independent R&D. Independent projects need not be attributed to MachineSaidGo; preserve each project's actual context.

| ID | Project | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| MSG-01 | Self-supervised behavioral video analysis | 1 | 3 | 1 | 0 | 1 | Optional project signal for computer vision, behavioral analysis, biotech/animal-behavior research, self-supervised learning, anomaly detection, or video-based sensing roles. |
| MSG-02 | Granular-dynamics surrogate modeling | 0 | 1 | 3 | 0 | 2 | Optional project signal for scientific ML, surrogate modeling, simulation acceleration, nonlinear dynamics, physics-informed ML, and physics/modeling roles. |
| MSG-03 | Time-aware transformer recommendation prototype | 2 | 1 | 1 | 2 | 1 | Supporting evidence for hands-on transformers, irregular sequence modeling, learned embeddings, heterogeneous representation fusion, and hybrid recommender exploration. Independent interview-preparation prototype on synthetic data; not Podimetrics employment or production recommender experience. |

## Center For Solar-Terrestrial Research

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| CSTR-01 | Polar-cap representation inference | 0 | 1 | 3 | 1 | 1 | Lead for signal processing, geophysics, spectral/time-frequency methods, representation inference, or physical systems. |
| CSTR-02 | Magnetic-coordinate validation | 0 | 1 | 3 | 0 | 0 | Lead for geophysical/spatial inference, hidden-structure inference, and representation validation; omit for most health or industrial roles. |
| CSTR-03 | Geophysical signal interpretation | 0 | 1 | 3 | 1 | 1 | Use for physical inference, disentangling confounds, and noisy indirect observations. |
| CSTR-04 | Multi-instrument space weather reconstruction | 0 | 2 | 3 | 0 | 1 | Lead for sensor networks, multi-instrument integration, reconstruction, visualization, or space/weather roles; fusion-adjacent evidence, not by itself proof of a joint sensor-estimation algorithm. |
| CSTR-05 | Scientific collaboration | 0 | 1 | 2 | 0 | 0 | Use for research teams, NASA/mission credibility, talks, and scientific collaboration. |
| CSTR-06 | Computational mathematics, granular fluids, and nonlinear dynamics | 0 | 0 | 3 | 0 | 2 | Use for mathematical modeling, simulation, dynamics, and physical AI; usually compress. |
| CSTR-07 | Polar-cap forecasting and solar-wind nowcasting | 0 | 1 | 3 | 1 | 2 | Use for physical time-series forecasting, inverse nowcasting, remote sensing, and distributed sensor inference; distinguish the forward and inverse prediction targets. |

## Internships

| ID | Bullet | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| INT-01 | JPL trajectory optimization and design | 0 | 1 | 2 | 0 | 1 | Use when expanded internship detail helps aerospace, robotics/autonomy, optimization, physical-systems, or mission-oriented roles. |
| INT-02 | NASA Goddard Heliophysics Division | 0 | 0 | 1 | 0 | 0 | Use only when expanded early software/NASA detail is strategically useful. |
| INT-03 | NASA Goddard Observational Cosmology Laboratory | 0 | 0 | 1 | 0 | 0 | Use only when expanded spacecraft-instrument or cosmology software detail is strategically useful. |
| INT-04 | NASA/JPL research internship signal | 1 | 1 | 1 | 0 | 0 | Default compact brand/research signal when page budget allows; omit only under meaningful page pressure or if early-career detail would distract. |

## Skills Lines

| ID | Skill line | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| SKILL-01 | Machine learning | 3 | 3 | 2 | 2 | 2 | Keep but reorder terms to mirror the JD. |
| SKILL-02 | Statistical signal processing and estimation | 3 | 3 | 3 | 3 | 3 | Usually keep. This is a signature differentiator. |
| SKILL-03 | Sensor analytics and modalities | 3 | 3 | 3 | 2 | 2 | Keep for nearly all target roles; trim modalities irrelevant to the JD only if needed. |
| SKILL-04 | Languages and tools | 2 | 2 | 2 | 3 | 2 | Keep concise; do not overclaim depth in tools only lightly represented. Do not present C++ as professional experience; Kevin has C++ coursework and code-reading literacy, not professional C++ development. |

## Training / Certifications

These are optional keyword and storyline signals. Use `training_ids` only when a role or application form specifically benefits from certification/training evidence; do not create a default resume section just to bulk up the document.

| ID | Training | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| TRAIN-01 | Deep Learning Nanodegree | 1 | 1 | 0 | 0 | 0 | Use sparingly for deep-learning timeline, credibility, and gatekeeper-heavy roles where formal DL training helps support older project evidence. Use the rl-coursework variant when foundational RL familiarity is relevant; do not imply professional RL specialization. |
| TRAIN-02 | Intel IoT Edge AI Scholarship | 1 | 2 | 0 | 1 | 1 | Use for edge AI, IoT, sensor-device, embedded, and on-device inference roles; usually omit from pure research resumes. |
| TRAIN-03 | Building with the Claude API | 1 | 1 | 0 | 1 | 0 | Use for GenAI, agentic workflow, LLM API, AI-product, or application-form screenings when lightweight formal evidence helps; do not overstate as deep LLM research experience. |
| TRAIN-04 | Tableau 9 Essential Training | 0 | 0 | 0 | 1 | 0 | Generally omit; use only when dashboarding, BI, or Tableau is explicitly requested and page budget is loose. |
| TRAIN-05 | RAG guided exercises | 0 | 0 | 0 | 0 | 0 | Usually omit; introductory guided coding only. Use when foundational RAG familiarity is explicitly relevant. |

## Publications

| ID | Publication | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| PUB-01 | Sensors 2022 Parkinson's disease wearable monitoring | 3 | 1 | 1 | 0 | 0 | Lead publication for health, wearables, neurotech, and digital biomarkers. |
| PUB-02 | JGR Space Physics 2016 polar-cap / ULF power | 0 | 1 | 3 | 0 | 1 | Lead publication for geophysics, physical systems, Bayesian/signal-processing roles. |
| PUB-03 | Physica D 2014 nonlinear dynamics / simulations | 0 | 0 | 2 | 0 | 1 | Use for mathematical modeling, simulation, and physical dynamics. |
| PUB-04 | Planetary and Space Science 2013 JPL mission design | 0 | 1 | 1 | 0 | 0 | Use for aerospace, mission, or systems-design relevance. |
| PUB-05 | Space Weather 2011 open-closed boundary | 0 | 0 | 2 | 0 | 0 | Use for space-weather and geophysical roles; otherwise omit. |
| PUB-06 | Powders and Grains 2013 granular column dynamics | 0 | 0 | 2 | 0 | 1 | Use for physical simulation, granular dynamics, and mathematical modeling roles. |
| PUB-07 | JOMMS 2011 tapping dynamics | 0 | 0 | 2 | 0 | 1 | Use for nonlinear dynamics, simulations, and computational mechanics roles. |
| PUB-08 | Condensed Matter Physics 2010 fractional fields | 0 | 0 | 2 | 0 | 1 | Use only for mathematically oriented modeling roles. |
| PUB-09 | CVB 2020 wearable digital-biomarker science article | 3 | 0 | 0 | 0 | 0 | Public science writing, not peer-reviewed. Lead for Oura-style wearable health science communication. |
| PUB-10 | Biological Psychiatry 2020 wearable/home sleep-sensor verification poster | 3 | 0 | 1 | 0 | 0 | Conference abstract/poster, not a full journal article. Lead for sleep, wearable validation, and home-sensor verification roles. |
| PUB-11 | Bounded DTW sleep-device validation methods manuscript | 3 | 0 | 2 | 0 | 0 | Manuscript in preparation / unpublished. Lead for sleep validation, PSG-device comparison, signal alignment, and methods-heavy wearable roles. |
| PUB-12 | Sleep apnea deep learning and domain-expertise working paper | 3 | 0 | 2 | 0 | 0 | Working paper / unpublished. Lead for EEG/sleep, biosignal ML, ablations, and classical-to-deep-model comparison roles. |
| PUB-13 | Augmented unsupervised domain adaptation working paper | 3 | 2 | 2 | 0 | 1 | Working paper / unpublished. Lead for transfer learning, domain adaptation, shared representations, patient-level adaptation, and deep time-series roles. |
| PUB-14 | APS DFD 2022 tapped granular systems ML presentation | 0 | 1 | 3 | 0 | 2 | Conference abstract / oral presentation, not peer-reviewed. Use for recent physics-informed ML, RNN forecasting, surrogate modeling, granular microstructure, and nonlinear physical systems. |

## Awards

Awards are optional credibility signals. Use `award_ids` only when a role benefits from leadership, program-delivery, funding, presentation, or CV-like evidence; do not include them by default when stronger technical evidence needs the space.

| ID | Award | HWD | SAR | BSP | IOT | CLP | Use / cut guidance |
|---|---|---:|---:|---:|---:|---:|---|
| AWARD-01 | CVB 2023 Milestone Achievement Awards | 1 | 0 | 0 | 1 | 0 | Use sparingly for senior leadership, program-delivery, grant/funding, or CV-like profiles; usually omit from ordinary technical resumes. |

## Canonical Text

The generator uses this section for exact bullet, project, skill, internship, training, publication, and award text. Keep IDs synchronized with the tables above. Plain entries remain a single paragraph. Entries needing internal context use `#### Resume text` plus optional `#### Evidence`, `#### Boundaries`, `#### Selection`, or `#### Variant: name` sections. Only Resume text is emitted by default; notes are never resume text. Select a named variant in a plan with `{"id": "POD-06", "variant": "implementation"}` or `{"id": "WWE-02", "variant": "detailed"}`. A variant and a custom `text` override are mutually exclusive. Keep each resume text or variant to one paragraph. Do not add unmarked paragraphs; the generator rejects ambiguous content. Short selection guidance already covered by the scoring table should stay there; entry-specific explanations may remain alongside the entry without duplicating the table.

### CORE-01: Sensor inference under uncertainty

Designed Bayesian, streaming, and adaptive estimators for indirect physiological and physical measurements where uncertainty, drift, irregular sampling, and hardware artifacts are central rather than incidental.

### CORE-02: Time-series and spatiotemporal ML

Built sequence models, weakly supervised wearable pipelines, spectral/time-frequency methods, DTW validation frameworks, and spatiotemporal representations across biosignal, thermal, image, and geophysical data.

### CORE-03: Computer vision and thermal imaging

Developed and stabilized thermal computer-vision workflows for 17-frame thermogram scans, including foot localization, left/right classification, segmentation masks, background removal, scan-quality handling, and anatomical keypoint temperature extraction.

### CORE-04: Simulation and synthetic data

Built physics-informed thermal models, synthetic thermogram generation, dynamical-system simulations, and visualizations to reason about sparse observations and latent process behavior.

### CORE-05: Research-to-product translation

Partnered with engineering, hardware, clinical, and scientific stakeholders to preserve model validity from prototype through embedded firmware and production deployment in regulated, high-noise environments.

### CORE-06: Deployment-honest validation

Repeatedly redesigned evaluation methods to reflect real deployment conditions, including leave-one-subject-out validation, leakage audits, staged/prospective pilot studies, and model stress tests under distribution shift.

### POD-01: On-device fall-risk estimation

#### Resume text

Researched, designed, and compared Kalman filters, Bayesian estimators, and weighted-window approaches for center-of-pressure-derived stability monitoring on SmartMat+, a battery-powered patient-facing edge device enabling near-real-time risk updates after a 17-second thermal-imaging and stability-sensing session. Selected the strongest estimator, translated it from Python to C, integrated it into existing firmware for prospective testing, and verified numerical agreement after translation and integration.

#### Variant: sensor-fusion

Implemented multisensor pressure processing for SmartMat+, combining measurements from four corner sensors into center-of-pressure trajectories and deriving scalar sway speed from sampling-rate-scaled first differences. Researched and compared Kalman filters, Bayesian estimators, and weighted-window approaches; selected the strongest estimator, translated it from Python to C, integrated it into existing firmware for prospective testing, and verified numerical agreement after translation and integration.

#### Evidence

Kevin, October 23, 2026: personally implemented the four-sensor combination using force-weighted sensor positions to calculate center of pressure (center of force), then computed x/y velocities by first differencing with the sampling rate and combined them into scalar sway speed. This processing was part of the fall-risk assessment work, not merely a precomputed input supplied by someone else.

Kevin, November 18, 2026: originated the estimator investigation from a hypothesis that adaptive filtering could substantially outperform the existing placeholder approach. Personally researched, designed, and compared Kalman filters, Bayesian estimators, and weighted-window approaches. Personally translated the selected estimator to C and integrated it into pre-existing firmware with limited assistance from firmware engineers. Checked numerical agreement after Python-to-C translation and again after firmware integration. The 17-second device session included thermal imaging and stability sensing.


#### Boundaries

This establishes same-modality multisensor physical estimation and signal processing. Center of pressure is not a direct measurement of body center of mass. Do not infer orientation estimation, cross-modal fusion, Kalman-based fusion, or that every upstream processing step was translated to embedded C; confirmed C translation applies to the selected streaming estimator.

Kalman filters were among the approaches investigated; do not infer that the selected firmware implementation was a Kalman filter. The thermal-imaging and pressure-sensing functions shared a device session; do not imply that thermal measurements were inputs to the stability estimator. Numerical agreement establishes implementation consistency, not clinical predictive validity.


#### Selection

Use the sensor-fusion variant when multisensor estimation or sensor-to-feature implementation is central. The default emphasizes near-real-time edge estimation and the 17-second session. Choose one variant; preserve POD-03 separately when the adaptive-estimation outcome earns space.

### POD-02: Robust estimator validation

#### Resume text

Designed comparative simulation benchmarks with progressively harder cold starts, outliers, irregular sampling, drift, regime shifts, and long data gaps. Benchmarked estimator performance on synthetic, staged, and prospective datasets, progressing from 5-participant internal testing to a 10-recruit characterization study and a 3-month, 30-patient pilot while examining robustness and long-horizon error accumulation.

#### Evidence

Kevin, November 18, 2026: designed head-to-head simulation comparisons of candidate estimators, introducing increasingly difficult conditions to evaluate their relative performance and select the strongest approach. Scenarios included cold starts, outliers, irregular sampling, drift, and long data gaps.

#### Boundaries

Distinguish comparative simulation experiments from staged and prospective evaluation. Do not imply that every candidate estimator underwent every study, that every stress condition was observed prospectively, or that the pilot established clinical fall-prediction accuracy.

### POD-03: Adaptive fall-risk monitoring

Reduced time to reliable patient-specific estimates from roughly 20-30 days to 3-5 days through adaptive streaming estimation and Bayesian cold-start methods.

### POD-04: Adaptive alert logic

Designed baseline-updating and alert-triggering logic for longitudinal fall-risk monitoring from pressure-derived stability metrics, evaluating deviations from individualized baselines and requiring time-bounded persistence before clinical escalation.

### POD-05: Production thermal CV and signal-processing pipeline

#### Resume text

Extended, validated, and refactored FDA-cleared SmartMat thermal-processing workflows spanning scan-quality handling, thermal-equilibrium prediction from 17-frame temperature curves, calibration, foot localization and left/right classification, segmentation and background removal, and anatomical keypoint temperature extraction in a deployed platform serving roughly 15k active patients and 25k lifetime patients.

#### Selection

Keep POD-05 for broad CV/health resumes emphasizing scientific scope, modality, and deployed reach. Prefer POD-12 for engineering-focused resumes emphasizing ownership, refactoring, and integration. Merge selectively rather than spending two bullets on the same underlying pipeline.

### POD-06: Second-generation device enablement

#### Resume text

Adapted the SmartMat thermal-processing pipeline for SmartMat+, addressing changes in sensor geometry, placement, materials, and manufacturing through device-specific processing, calibration, and exception handling—enabling the second-generation device’s release.

#### Variant: rollout

Adapted the SmartMat thermal-processing pipeline for SmartMat+, addressing changes in sensor geometry, placement, materials, and manufacturing through device-specific processing, calibration, and exception handling—enabling the second-generation device’s release, with roughly 30 patients shipped SmartMat+ by my departure.

#### Variant: implementation

Adapted the SmartMat thermal-processing pipeline for SmartMat+ through device-specific processing, new ML/calibration models, and exception handling, working with hardware engineering on data collection and validation and software engineering on sandbox testing and Git workflows—enabling the second-generation device’s release.

#### Evidence

Kevin, October 22, 2026: SmartMat+ was a materially different second-generation product, not simply a resized sensor matrix. Changes included sensor geometry/shape, sensors closer to the surface, new materials, a smaller device, and new manufacturers. Adaptation required device-specific branches and exceptions, calibration, validation, and new ML/calibration models (earlier implementation details confirmed October 15). Kevin's thermal-pipeline adaptation, alongside his fall-risk work, enabled capabilities necessary for the device's actual launch. By his departure roughly 30 patients had been shipped SmartMat+ rather than SmartMat; client transitions were still underway. This establishes an initial commercial rollout, not a completed fleet-wide transition, sole ownership of the launch, active use of every shipped device, or clinical benefit. The roughly 30 launch shipments and the 3-month, 30-patient prospective pilot in POD-02 are separately reported facts; do not equate the groups, add their counts, or assume they are disjoint without confirmation.

#### Selection

Preserve release enablement when shortening or tailoring; do not weaken the outcome to "supported rollout." Technical variants may foreground investigation, calibration, model training, or hardware adaptation while retaining that outcome. The shipment metric is optional supporting evidence; release enablement is the central impact. Choose one variant. POD-12 covers production pipeline ownership/refactoring and consultant QC integration; POD-06 covers adapting algorithms to changed hardware and enabling release; POD-15 covers integrated-system validation mechanics. They may coexist when each supplies distinct evidence, but do not repeat implementation details, validation mechanics, or rollout metrics across all three. Keep fall-risk methods and their own outcomes in POD-01/POD-03.

### POD-07: Personalized DFU detection prototype

Developed and presented an adaptive temperature-asymmetry model for thermal-scan diabetic foot-ulcer detection, using individualized conservatively updated thermal baselines to improve robustness for patients with Charcot foot, peripheral arterial disease, or changing health status.

### POD-08: Framewise foot tracking prototype

Investigated frame-level foot localization and segmentation across 17-frame thermal scan sequences to stabilize regions of interest before thermal-equilibrium extrapolation, with the goal of reducing noisy temporal inputs and improving downstream temperature estimates.

### POD-09: Physics-informed thermal modeling

Developed physics-informed thermal models to support algorithm development and evaluation, including a synthetic thermogram generation framework for realistic spatiotemporal simulation and a Newtonian heat-transfer model for extrapolating short-duration thermal scans toward thermal equilibrium.

### POD-10: Next Best Action analytics

Co-designed an analytical framework combining quasi-experimental methods with baseline-adjusted behavioral response metrics to evaluate intervention effectiveness, support patient segmentation, optimize reengagement channels, and enable future A/B testing and personalized outreach.

### POD-11: Cross-functional technical leadership

#### Resume text

Served as the primary scientific partner to software and hardware engineering teams, advising on algorithm integration, sensor behavior, scan-processing pipelines, validation methodology, and implementation decisions to ensure production systems preserved the integrity of physiological data and scientific conclusions.

#### Evidence

Kevin, October 22, 2026: Thermal-pipeline adaptation and fall-risk estimation were hands-on technical contributions enabling capabilities required for SmartMat+'s actual launch. Use this context to substantiate technical leadership; do not recast it as sole product-launch ownership. Rollout details belong with POD-06, while fall-risk methods and outcomes remain with POD-01/POD-03.

#### Selection

Keep when cross-functional technical direction adds evidence beyond the selected implementation bullets. Compress or omit when POD-06/POD-12/POD-15 plus CVB technical leadership already establish the same point.

### POD-12: Production scan-pipeline ownership and QC integration

#### Resume text

Owned the production thermal-imaging, modeling, and detection pipeline; substantially refactored the Python codebase, integrated data-quality modules supplied by external consultants, and implemented device-specific processing paths for SmartMat+ in collaboration with software and hardware engineering.

#### Evidence

Evidence / selection guidance (Kevin, October 15, 2026): Ownership, substantial refactoring, and consultant-module integration strengthen the earlier contribution-only wording and replace it. Debugging, bug fixes, PR participation, and reliability across chip/hardware vendors remain supported by the earlier bank entry and may be substituted when relevant. Prefer POD-05 for broader scientific/modality framing and POD-06 when SmartMat+ model training and validation are the main accomplishment. Do not imply ownership of the entire cloud platform or all engineering infrastructure.

#### Selection

When POD-06 is also selected, keep POD-12 focused on deployed-system ownership, Python refactoring, and consultant QC integration; omit its device-specific processing clause rather than repeating the adaptation accomplishment. POD-15 may separately establish end-to-end validation mechanics. Select all three only when those distinct contributions merit the space.

### POD-13: Event-driven AWS thermal pipeline

Worked on production algorithm components in an AWS-hosted, event-driven SmartMat thermal pipeline where cellular telemetry receipt through an internal routing service triggered scan-quality handling, imputation, transformation, equilibrium-field prediction/estimation, and diabetic foot-ulcer detection modules; thermal outputs fed internal product/engineering and clinical tools, API-accessible outputs, and provider-facing summary emails.

### POD-14: SmartMat+ edge-to-cloud estimator outputs

Designed a SmartMat+ on-device fall-risk estimator whose outputs were generated on embedded hardware and transmitted with device telemetry to AWS for downstream monitoring and analysis.

### POD-15: PR-triggered pipeline sandbox validation

#### Resume text

Validated SmartMat+ thermal-processing and model-inference changes while adapting the existing pipeline for the second-generation device, using isolated production AWS clones with PR-triggered Terraform/GitHub Actions provisioning, configuring scan-processing workflows and pipeline revisions, and submitting scans to exercise the integrated system.

#### Evidence

Evidence / boundaries (Kevin, October 15, 2026, clarified): Terraform use is confirmed, not inferred from a repository name. Kevin opened PRs in the team's infrastructure/controller repository to trigger creation of a full clone of the production AWS setup with its own API address. He edited relevant configuration and GitHub Actions YAML files, including test-data selections and pipeline revision hashes, and pushed scans to the environment to test scan-triggered processing. Software engineers taught him the workflow; much of provisioning remained a black box to him. This establishes hands-on use of Terraform-provisioned AWS environments and configuration of integration-testing workflows, not authorship of Terraform infrastructure, design of the provisioning system, or ownership of the entire cloud platform. Terraform may be named in this qualified context; do not present it as independent infrastructure-as-code expertise. Use generic system descriptions on resumes. This evidence does not by itself establish automated test-suite design.

#### Selection

Kevin, October 22, 2026: This integration-validation work primarily supported adaptation of the SmartMat pipeline to SmartMat+ scans. When POD-06 is also selected, identify SmartMat+ here but keep hardware differences and rollout impact in POD-06. Retain the AWS clone, PR-triggered provisioning, workflow/revision configuration, and submitted-scan details as evidence of integrated-system testing rather than model-only evaluation.

### CVB-01: Technical leadership and mentorship

#### Resume text

Led scientific direction, reviewed modeling and validation decisions, mentored data scientists and ML contributors, and translated ambiguous project goals into concrete technical plans, evaluation criteria, and deployment constraints.

#### Variant: cross-organizational leadership

Managed the relationship between CVB researchers and Cohen Veterans Network (CVN) clinicians, navigating competing scientific and clinical priorities and reconciling differences in research scope and practical clinical needs.

#### Evidence

Kevin, November 18, 2026: Director and Associate Director responsibilities centered on hands-on scientific research, technical direction, and a limited people-management component. Personally developed models, code, experiments, and validation procedures for much of the work represented in the bank. Some projects were closely co-developed with a direct report through frequent joint experimentation, implementation, and exchange of results.

Kevin, December 14, 2026: described responsibility for managing the relationship between CVB (researchers) and CVN (clinicians). Research ideas that excited CVB scientists did not always address clinicians' practical needs, and some clinician requests fell outside CVB's bioscience-focused mission. Kevin helped navigate these competing priorities.

#### Boundaries

The CVB-CVN relationship supports cross-organizational, clinician-facing stakeholder management, not necessarily commercial customer/account ownership. Specific resolutions, delivered initiatives, and dates within Kevin's CVB title progression have not been established. Use grouped CVB placement or confirm the title period before assigning the variant to a specific title.

This company-wide clarification does not override project-specific attribution. Preserve explicit cases where Kevin supplied research direction and a direct report performed the analysis, including CVB-24. Do not convert collaborative or delegated work into sole authorship.

### CVB-02: Program leadership

Led the Sensor Analytics Team through organizational change, secured continued Michael J. Fox Foundation funding, and received two 2023 Milestone Achievement Awards.

### CVB-03: Wearable study design and evaluation

Co-developed in-lab and longitudinal home-use wearable protocols with a partner hospital for personalized Rett syndrome monitoring, then reconstructed and audited multimodal data from smartwatch sensors, video recordings, and behavioral annotations post-collection, identifying missing or inconsistently documented sensor-synchronization procedures, timestamp inconsistencies, annotation ambiguity, limited behavioral coverage, and temporal-alignment limits that made brief behavioral events unreliable targets for patient-specific stereotypy detection.

### CVB-04: Sleep sensor validation

Reframed conventional PSG/actigraphy validation methodology by developing a DTW-based evaluation framework accounting for systematic physiological timing differences in sleep onset between EEG- and motion-based measurements.

### CVB-05: Parkinson's research leadership

Led the wearable Parkinson's disease research program, providing scientific direction while co-developing wearable disease-monitoring models that culminated in a peer-reviewed publication and invited presentations.

### CVB-06: Multimodal wearable data processing

Converted free-living multimodal wearable recordings into a queryable local database, enabling efficient slicing, temporal alignment, quality auditing, and model development without loading full sensor streams into memory.

### CVB-07: Parkinson's digital biomarkers

#### Resume text

Named, built, and led the Sensor Analytics Team; originated the research vision, technical plan, and roadmap for longitudinal Parkinson’s disease monitoring using Verily Watch data from PPMI, securing a Michael J. Fox Foundation grant and its second-year renewal to develop digital biomarkers for Parkinson’s disease.

#### Evidence

Kevin clarified on October 23, 2026 that the Parkinson's research program originated in his vision, planning, and roadmapping documents, which were folded into the original grant proposal and renewal proposal. Both the initial grant and second-year renewal secured funding.

#### Boundaries

This supports research-agenda authorship, scientific direction, team building, and grant funding. It does not assign all model implementation or exploratory analyses to Kevin; preserve collaborator and direct-report attribution in project-specific bullets. Do not imply sole authorship of the grant applications or clinical validation of every proposed biomarker.

#### Selection

Use for research strategy, technical roadmaps, scientific leadership, funded program development, and wearable biomarkers. CVB-24 supplies distinct exploratory UPDRS work and delegated implementation; CVB-08 supplies the published gait-classification result. Include multiple entries only when each contributes distinct evidence; avoid repeating the program/funding narrative in CVB-05 or CVB-02.

### CVB-08: Free-living Parkinson's monitoring

Used a weakly supervised walk-detection framework to restrict disease inference to gait-relevant, walk-like intervals within unconstrained free-living recordings, then applied an end-to-end deep neural network to discriminate Parkinsonian gait from healthy controls with approximately 90% single-event accuracy and 100% daily majority-vote accuracy in an 11-subject preliminary study using leave-one-subject-out (LOSO) validation; co-first author of the resulting peer-reviewed publication (Sensors, 2022).

### CVB-09: Wearable gesture recognition

#### Resume text

Built Conv1D-LSTM models fusing triaxial accelerometer and gyroscope signals for Rett stereotypy detection in a wearable-device comparison spanning Shimmer IMUs, Apple Watch, Oura Ring, and Fitbit; guided IMU sampling-rate selection using movement bandwidth, Nyquist criteria, and instrument-noise considerations, then confirmed the lower-rate choice through 12.5-400 Hz ablations.

#### Variant: sensor-fusion

Built Conv1D-LSTM models combining triaxial accelerometer and gyroscope signals for Rett stereotypy detection, with early experiments also incorporating triaxial magnetometer measurements; guided IMU sampling-rate selection using movement bandwidth, Nyquist criteria, and instrument-noise considerations, then confirmed the lower-rate choice through 12.5-400 Hz ablations.

#### Evidence

Kevin, October 23, 2026: gesture/activity-recognition work jointly modeled at least triaxial accelerometer and gyroscope measurements; early gesture experiments also included a triaxial magnetometer. This is learned multisensor fusion for classification, not merely collection of different modalities or comparison of devices.

Kevin, November 18, 2026: wearable and sleep-sensor streams ranged from one sample per minute through 400 Hz across controlled laboratory studies and free-living home recordings. Tasks included action/gesture classification and development of daily or weekly indices across multiple disease/disorder projects. In the sampling-rate ablation, performance improved from 400 to 200, 200 to 100, and 100 to 50 Hz, improved slightly from 50 to 25 Hz, and worsened from 25 to 12.5 Hz. This supports 25 Hz as the experimentally selected rate rather than the lowest rate tested.


Kevin, November 23, 2026: performed extensive hyperparameter tuning of the Conv1D-LSTM models. The sampling-rate ablation used two architectural lineages: one kept kernel sizes and the number of layers fixed across sampling rates; the other resized kernels to maintain the same temporal duration at each layer and the same temporal resolution entering the LSTM. This design examined sampling-rate effects under both fixed architectural settings and matched temporal coverage.

#### Boundaries

The device list describes the comparison study; it does not imply every device supplied identical sensor channels, simultaneous cross-device fusion, or a magnetometer in every final model. Do not infer attitude/orientation estimation, a particular concatenation layer, or Kalman/complementary-filter implementation. Clinical annotations and caregiver notes establish supervision/context unless explicitly used as inference inputs.

Distinguish the broader one-sample-per-minute through 400 Hz experience from the specific 12.5-400 Hz ablation. Do not imply that every sensor, device, or project covered the full range. Distinguish low-rate device outputs from higher-rate sensor waveforms where applicable; do not infer which streams were raw measurements versus derived outputs without project-specific evidence.


The two-lineage design does not by itself establish identical performance trends in both lineages, exhaustive hyperparameter search, or a particular tuning algorithm. Do not invent parameter ranges, trial counts, or per-lineage results.

#### Selection

Use the default for device comparisons plus multimodal IMU modeling. Use the sensor-fusion variant when named channels and magnetometer exploration matter more than the device list. Preserve sampling-rate ablation evidence in either version.

### CVB-10: End-to-end biosignal modeling

Adapted an end-to-end Conv1D-LSTM architecture from wearable gesture recognition to ECG sleep-apnea detection, then validated the approach through ablation studies that progressively replaced a classical signal-processing, handcrafted-feature, and SVM pipeline with learned representations; the TensorFlow/Keras framework was later ported to PyTorch and adapted to Parkinson's disease monitoring.

#### Variant: signal representation and ablations

Adapted Conv1D-LSTM architectures from wearable gesture recognition to ECG-based sleep apnea detection, using systematic ablations to compare conventional signal-processing and handcrafted-feature pipelines with learned representations; direct waveform modeling with progressive convolutional downsampling outperformed spectral-input alternatives for apnea detection.

#### Evidence

Kevin, December 17, 2026: the ECG apnea work compared spectral representations with direct waveform input, ultimately finding the latter superior. His working hypothesis was that successive Conv1D layers could jointly learn how to represent the signal at progressively coarser temporal scales and what information to preserve before downsampling, rather than imposing an upfront spectral representation. This rationale also informed gesture-recognition work.

#### Boundaries

Distinguish the empirical comparison in the apnea project from Kevin's mechanistic hypothesis about why the learned representation worked better. Do not infer that raw waveforms universally outperform spectral features, that the network learned the stride schedule itself or guaranteed anti-aliasing, or that any particular improvement magnitude was established. Preserve the shared/direct-report implementation attribution documented in CVB-20.

#### Selection

Use the signal-representation variant when learned temporal representations, empirical architecture selection, or DSP-versus-DL trade-offs are central. The default also captures cross-project architecture reuse and framework migration. Usually select one variant or CVB-20, not multiple overlapping versions.

### CVB-11: Cross-domain representation learning

Explored DRCN-style reconstruction/classification networks, variational autoencoder architectures, transfer learning, and unsupervised domain adaptation for wearable physiological time series, using TensorFlow/Keras and PyTorch prototypes with shared representations and pseudolabel concepts to adapt general activity models toward new sensors, subjects, and clinical datasets.

#### Variant: asymmetric cross-domain generalization

Investigated transfer learning and domain adaptation across computer vision and accelerometer-based activity-recognition datasets, benchmarking asymmetric transfer from richer source domains to constrained targets, including SVHN to MNIST and free-living to laboratory activity recognition.

#### Evidence

Kevin, December 17, 2026: described beginning with computer vision benchmarks to compare transfer learning and domain adaptation approaches before applying them to wearable human activity recognition. Transfer from SVHN to MNIST was comparatively successful, whereas the reverse was substantially less successful. Similarly, models transferred more readily from datasets containing a wider repertoire of activities or free-living recordings to constrained laboratory datasets with fewer activities (e.g., walking, standing, sitting, lying) than in the reverse direction. Kevin's working explanation was that richer source domains cover a broader range of task-relevant patterns and variability, rather than merely containing noisier or more difficult data. PUB-13 records the related unpublished working paper.

#### Boundaries

The observed asymmetry is specific to the reported experiments, not a universal law of domain adaptation. Do not invent performance metrics, exact dataset splits, adaptation objectives used for individual benchmarks, or implementation attribution for specific experiments. Do not infer that all listed architectures were used in every benchmark or that these prototypes constituted production domain adaptation or foundation-model training.

#### Selection

Prefer the default when named methods, frameworks, or patient/sensor adaptation are important. Use the variant when cross-domain benchmarking and asymmetric generalization are the central evidence. Avoid duplicating the same work in multiple bullets.

### CVB-12: Weakly supervised learning

Leveraged rules-based walk detection to identify walk-like intervals from unlabeled free-living wearable recordings, enabling Parkinson's disease modeling without manually annotated activity labels.

### CVB-13: Research strategy

Evaluated a wearable suicide-risk prediction initiative as infeasible given no available training data and the need for a long-term prospective study; redirected the program toward more tractable clinical risk indicators such as dropout and prepared executive-facing reports for senior stakeholders, including the White House.

### CVB-14: Clinician-friendly machine learning

Built Random Forest and XGBoost models to predict patient dropout risk from longitudinal EHRs, using SHAP, LIME, and feature-importance analyses to make model behavior interpretable for skeptical clinical stakeholders.

### CVB-15: Deployment-honest validation

Identified overlapping-window data leakage, time-ordering bias, and evaluation-target mismatch in a gesture-recognition prototype, then redesigned validation around leave-one-subject-out cross-validation to estimate unseen-patient generalization in a small cohort.

### CVB-16: Early-term birth prediction

Collaborated with Columbia University on maternal-health prediction using clinical and Columbia-provided EEG-derived features, focusing on hyperparameter tuning, model selection, missing-data handling, and leakage detection.

### CVB-17: Reproducible team workflows and tooling

#### Resume text

Created reusable project-organization practices, code-review patterns, technical tutorials, Bash/AWS/Docker/Conda/Git helper tools, and lightweight environment scaffolding to reduce reproducibility friction and technical debt across data science research projects.

#### Selection

Preserve this broad team-enablement bullet for roles that value reproducible research without requiring low-level cloud detail. Prefer CVB-22 when concrete access/environment automation is more relevant; do not repeat the same tooling work in both. SensorNet (CVB-21) is separate reusable-package evidence.

### CVB-18: Wearables knowledge graph and database evaluation

#### Resume text

Evaluated graph, document, relational, time-series, and key-value databases for a wearable-to-biological-phenomenon knowledge graph; designed schema iterations and demonstrated Neo4j/Cypher query patterns for many-to-many mappings among sensors, algorithms, symptoms, disorders, and physiological signals.

#### Evidence

Kevin clarified on October 22, 2026 that this exploratory work represented a relatively small part of his CVB tenure compared with sensor, human-activity recognition, Parkinson's, Rett, and sleep research.

#### Selection

Use as supporting evidence of exploratory graph/schema design and database/query familiarity. Generally avoid leading the CVB section with this item or letting keyword relevance imply that graph modeling was Kevin's primary specialty or a major share of his work. Lead with substantial, representative research that he can discuss in depth; place this bridge later when useful. Do not imply production graph ML, large-scale entity resolution, or production graph-inference expertise.

### CVB-19: Sensor-driven questionnaire estimation

#### Resume text

Conducted a broad literature review and developed a Sensor-Driven Questionnaire Estimation proposal to redirect an unsupported wearable-suicide-prediction mandate toward estimating established clinical assessments from passive sensing; selected PHQ-9 initially for its free availability and supporting evidence, illustrated the approach with synthetic data, and outlined an extension to a continuously updated proxy index refined through Kalman-filter-style data assimilation whenever an actual questionnaire score became available.

#### Evidence

Kevin clarified on October 23, 2026 that this was his first major literature review and proposal aimed at persuading stakeholders/funders to narrow the wearable-suicide-prediction mandate to a more practical, achievable research target. The work included the PHQ-9 rationale, synthetic-data illustrations, broader applicability to clinic-administered assessments and patient-state risk indicators, and a proposed questionnaire-updated proxy-index roadmap.

#### Boundaries

Distinguish literature review, research proposal, and synthetic demonstrations from an implemented or clinically validated prediction system. Kalman-filter-style assimilation describes a proposed roadmap extension, not confirmed deployed filtering. Do not claim that stakeholders formally accepted the proposal, that it secured funding, or that clinical utility was demonstrated without further evidence.

#### Selection

Use for scientific feasibility judgment, literature synthesis, stakeholder-facing scope definition, passive sensing, and clinical-assessment proxy modeling. CVB-13 addresses the broader feasibility pivot; avoid duplicating that narrative unless the proposal mechanism earns separate space. CVB-24 describes distinct Parkinson's/UPDRS exploratory work; do not merge the projects or imply identical implementation maturity.

### CVB-20: Biosignal ablation leadership variant

Conceived and mapped systematic ablation experiments demonstrating that end-to-end deep learning architectures outperformed handcrafted feature-engineering pipelines across biosignal domains, delegated most model implementation to a direct report, and personally contributed the final, best-performing architecture.

#### Evidence and selection

See CVB-10 for the December 17, 2026 clarification on spectral versus raw-waveform comparisons, the rationale for learned multiscale representations, and the limits of the empirical finding. Retain this variant's explicit delegation and personal contribution attribution. Prefer CVB-20 when experiment design and team direction are the focus, and CVB-10 when architecture and modeling decisions are the focus.

### CVB-21: SensorNet reusable biosignal modeling package

#### Resume text

Developed SensorNet, an internal, pip-installable package for the Sensor Analytics Team, consolidating recurring Conv1D-LSTM implementations into a configurable model class with training, updating, and inference methods plus DTW-like and time-series augmentation utilities; pinned installations to documented revision hashes for reproducibility as the package evolved.

#### Evidence

Evidence / boundaries (Kevin, October 15, 2026): Kevin began the package after repeatedly rewriting the network for new projects. This establishes reusable interfaces, package development/refactoring, and version-pinned project dependencies. Do not infer a public release, PyPI publication, automated test coverage, comprehensive dependency locking, or exact title/date placement. Hash pinning supports reproducibility; it does not prove an entire experiment environment was reproducible.

### CVB-22: AWS research-computing access and workflow tooling

#### Resume text

Configured an EC2/Linux research environment and later created login, synchronization, IAM role-assumption, and EC2-selection scripts for himself and a direct report, reducing workflow friction on a newly introduced cloud research system.

#### Evidence

Evidence / selection guidance (Kevin, October 15, 2026): The initial EC2 setup was a single-user environment early in Kevin's CVB tenure; the later team scripts addressed a new cloud system that initially slowed research. IAM roles here were temporarily assumed roles, not simply Linux user accounts. This is the concrete cloud-workflow alternative to CVB-17, not evidence that Kevin architected the underlying cloud platform. Exact title boundaries remain unconfirmed.

### CVB-23: Cross-project scientific code and leakage review

#### Resume text

Reviewed other researchers' software packages and modeling pipelines across projects, identifying data-leakage risks and scrutinizing implementation choices that affected the validity of scientific results.

#### Evidence

Evidence / selection guidance (Kevin, October 15, 2026): This recurring review work extends beyond the specific gesture-validation redesign in CVB-15. Use for scientific code review and quality judgment; do not infer organization-wide mandatory review policies, release authority, or formal test standards.

### CVB-24: Exploratory wearable correlates of Parkinson's severity

#### Resume text

Directed exploratory analyses of raw Verily Watch recordings and Verily-derived measures, including step counts and heart rate, to investigate relationships with UPDRS assessments and identify promising directions for subsequent Parkinson’s monitoring research.

#### Evidence

Kevin clarified on October 23, 2026 that he originated the Parkinson's research vision, technical plan, and roadmap. Under his direction and purview, his direct report analyzed both raw Verily data and Verily-provided data products, seeking relationships and correlations that could motivate further research involving UPDRS assessments.

#### Boundaries

Kevin supplied research direction; his direct report performed the exploratory analysis. Do not recast this as Kevin's independent implementation, claim established significant correlations, predictive accuracy, causality, successful UPDRS forecasting/nowcasting, or clinical validation. Specific results and exact title-period placement are not established.

#### Selection

Use for wearable biomarkers, exploratory clinical-assessment modeling, hypothesis generation, and research direction with delegated analysis. Prefer grouped CVB presentation or confirm dates before narrow title-period placement. Distinct from the CVB-19 PHQ-9 proposal and CVB-08 published gait classifier; retain alongside CVB-07 only when exploratory methods add evidence beyond program leadership.

### WWE-01: Production viewership data products

#### Resume text

Built API-based social-data pipelines and co-developed live-event KPI dashboards across YouTube, Facebook, Twitter, and WWE Network, replacing third-party data and reporting services costing roughly $1M annually while improving data coverage and timeliness.

#### Evidence

Kevin clarified on October 19, 2026 that his manager reported approximately $1M in combined annual spending across third-party data providers and potentially associated consultants. Kevin did not own the contracts; inclusion of consulting costs is uncertain. The amount describes manager-reported service spending, not independently audited savings.

#### Boundaries

Use "third-party data and reporting services" rather than narrowing the combined spend to data feeds alone. Do not state that consultants were definitely included. Do not translate the roughly $1M annual service cost into $1M in realized savings or confirmed contract cancellations without confirmation. Preserve the co-developed dashboard attribution; Kevin's manager owned Tableau SQL and visualizations, as documented under WWE-02. These boundaries also apply when adapting WWE-02, WWE-06, or WWE-07 into cost-impact claims.

### WWE-02: Real-time executive analytics

#### Resume text

Co-created a multi-platform live-event dashboard by owning its data collection, transformation, and analysis pipelines, enabling real-time executive decisions during broadcasts.

#### Variant: detailed

Owned collection, transformation, analysis, and table preparation for executive live-event reporting across YouTube, WWE Network, Facebook, and Twitter, implementing most pipelines directly and delegating Twitter collection to a direct report; partnered with the manager who built the Tableau SQL and visualizations.

#### Evidence

Attribution / selection guidance (Kevin, October 15, 2026): Use the compact version when the outcome matters most and the detailed version when pipeline ownership, delegation, and collaboration matter. Kevin's manager owned the Tableau SQL and visualizations; do not imply Kevin independently built those components. This attribution also applies to WWE-01 and WWE-07.

Additional evidence, November 4, 2026: the April 10, 2018 cross-platform live-stream article describes Kevin drafting the orchestration script, defining component inputs/outputs so another contributor could implement a platform collector, and working toward a two-week WrestleMania deadline. A teammate identified the incorrect JW Player source; Kevin discarded that collector in favor of the better source rather than originating that finding himself. The article ends before a complete delivery account; use WWE-07's separately supported reporting outcome, not an invented deadline-success claim.

youtube_daily_channel_report.py records a production mailing list of 19 named people plus the Content Analytics mailbox, including Kevin and his teammates. Public historical sources establish recipients Pamela Murrin as SVP Data Strategy ([WWE announcement, March 28, 2016](https://corporate.wwe.com/about/news/2016/03-28-2016)), Jayar Donlan as EVP Digital & Social Content ([WWE announcement, December 13, 2017](https://corporate.wwe.com/f/docs/press-releases/12132017_361.pdf)), and Craig Tello as VP Digital & Social Content ([2018 FUTURE NOW panel](https://music.amazon.in/podcasts/736606a0-0ca3-4597-98fb-75aaa7dbe4ba/episodes/757d329c-0418-4f65-9d6e-778f5d31c926/future-now-media-podcast-art-of-storytelling-2018)). This establishes senior cross-functional distribution, not evidence that every recipient read every report or made a particular decision. The source contains private configuration; retain these evidence notes rather than copying raw code, addresses, or credentials into this public repository.

### WWE-03: Production customer behavior analytics

Developed and maintained automated data processing, machine learning, and reporting pipelines supporting customer segmentation, churn prediction, executive reporting, and A/B test analysis for marketing and customer engagement initiatives.

### WWE-04: Churn modeling and neural-network experimentation

#### Resume text

Improved an inherited consultant-developed churn model from approximately 0.64 to 0.77 AUROC. Rebuilt the scikit-learn logistic-regression baseline in TensorFlow, verified numerical agreement with the original, then developed and tuned deep neural networks through feature engineering, input transformations, architecture exploration, and regularization.

#### Variant: technical

Improved an inherited consultant-developed churn model from approximately 0.64 to 0.77 AUROC. Reproduced the scikit-learn logistic-regression baseline in TensorFlow and verified numerical agreement, then explored network depth, constant and varying layer widths, activation functions, weight initialization, dropout, batch normalization, and Gaussian-noise regularization alongside feature engineering and input transformations.

#### Variant: forecasting

Developed neural-network models predicting individual subscriber churn over an approximately 28-day horizon; reproduced an inherited logistic-regression baseline in TensorFlow, then explored feature transformations, network architectures, and regularization. Also aggregated individual-level predictions to characterize expected population-level churn.

#### Evidence

Kevin, November 4, 2026: strongly recalls an initial logistic-regression AUROC near 0.64 and confirms the sequence of new features, transformations, hidden layers (including dropout/batch normalization experiments), and Gaussian-noise injection. Viewing-speed and acceleration features used first and second differences. The earlier bank endpoint of 0.73 was a remembered estimate, superseded by the historical presentation reporting approximately 0.77.

Kevin additionally confirms systematic experimentation with layer counts, constant-width and varying-width architectures, activation functions, and weight initializations. The default bullet emphasizes this broader development process; the technical variant preserves specific experiments, including Gaussian noise, without assigning per-step gains.

Kevin subsequently clarified that he rebuilt the consultants' scikit-learn logistic-regression implementation in TensorFlow and trained/tested it on the same dataset they used, specifically checking numerical agreement before proceeding to neural-network improvements. This same-dataset baseline-reproduction check is distinct from comparisons across later development datasets. He recalls dataset-to-dataset AUROC variation on the order of +/-0.01; this is an approximate recollection, not a calculated confidence interval or standard deviation. The approximately 0.64-to-0.77 claim describes the overall development improvement, not a per-step attribution.

Historical sources: 2017-04-28_Improving-the-Churn-Model.pptx; 2017-03-12_Audible-Presentation.pdf (cover dated March 12, 2018); ChurnModel source and notebooks in Kevin's WWE archive. The Audible deck reports 0.68 to 0.73 from calendar/content features, 0.73 to 0.76 from transformations, and 0.76 to 0.77 from hidden layers plus noise. Kevin worked with different datasets over time; exact correspondence between experimental versions and the remembered 0.64 baseline is unresolved. Archived notebook source/output state is not a reproducible final-run record.

Kevin also recalls both held-out-customer testing (customers absent from training/validation) and out-of-time testing (future observations from customers represented in training/validation). The surviving code includes random row splits; it does not reconstruct these final evaluation sets or attach a particular score to either test.

Kevin, November 18, 2026: recalls predicting subscriber churn over the next approximately 28 days, with predictions produced daily. Predictions were considered at the individual level and aggregated to understand expected population-level churn.


#### Boundaries

Do not present 0.64 to 0.77 as a controlled comparison on one fixed dataset/test set. Do not attribute all improvement to moving from logistic regression to a neural network. Remove the former claim that noise supplied approximately half the gain: its numerical contribution is uncertain. Preserve the independently conceived noise experiment without implying invention of Gaussian regularization generally. No realized retention/revenue uplift, final-model production adoption, or leakage-free end-to-end evaluation follows from these archives alone.

Treat the 28-day horizon as Kevin’s approximate recollection. Aggregating individual predictions does not establish a separately trained population forecasting model. Future-event churn prediction does not by itself establish autoregressive or sequence-to-sequence forecasting experience.


#### Selection

Use for applied model development and experimentation. WWE-13 supplies distinct evaluation/targeting judgment; do not repeat the entire modeling story in both. Use the overall approximate baseline-to-endpoint improvement with the implementation and numerical-agreement work when space permits; shorten to the endpoint for compact versions. Preserve dataset/version context in evidence notes and do not assign numerical gains to individual steps.

Use the forecasting variant when the prediction target and horizon are more relevant than the detailed architecture experiments or AUROC development history.

### WWE-05: Transfer learning and fine-tuning for computer vision

Built a 20-class WWE Superstar image-recognition prototype by fine-tuning ImageNet-pretrained VGG16 with a custom classification head, two-phase frozen-base/top-block-unfrozen training, heavy data augmentation, VGG16/VGG19/ResNet50 comparison, and confidence-thresholded out-of-roster rejection under roughly 50 images per class.

### WWE-06: Social-platform measurement and data remediation

#### Resume text

Investigated discrepancies and coverage gaps across platform consoles, APIs, and vendor feeds; built and maintained collection pipelines, distinguished validated reports from immediate estimates, and replaced fragile scraping with API-based workflows where available.

#### Variant: coverage

Built and maintained social-platform collection and warehousing pipelines that expanded available metrics and reduced vendor dependence, including daily Facebook insights across 400+ Pages; investigated missing coverage and differences in metric definitions across platform and vendor sources.

#### Evidence

Historical sources: Audible presentation pages 11-14; 2018-03-09_YouTube-Reporting-API__v2.pdf; 2018-05-30__Facebook-Graph-API__1-Graph Explorer.pdf; kitchensink articles 2017-12-12-Digging-Deep-with-the-Data-API and 2018-01-29-Scraping-Instabilities. Kevin documented why YouTube screenshots/CMS/Analytics API differed and identified Reporting API reports as the authoritative validated source. Diagnosed incomplete video enumeration and vendor omissions, including differences between Facebook post- and video-level metrics and shared/crossposted views. Daily collection included 400+ Facebook Pages, with live/post-live work documented in 2018-05-15-Whats-What-When-Selenium-Crashes. The Audible deck describes roughly double the vendor's Facebook dimensions/metrics, not double unique users or business value. Reporting-API teaching material describes revised historical reports and an as_on_date convention; implementation of that convention is not independently confirmed.

#### Boundaries

No measured uptime improvement or guarantee of complete/unbiased counts. Source-system removals, privatization, republication, and missing statistics can distort snapshot differences. Do not transfer counts of Pages into users/concurrent streams. Instagram materials include exploration and unimplemented webhook plans; do not imply every investigated platform capability shipped.

#### Selection

Use for measurement correctness and vendor/source investigation. WWE-09 establishes recurring delivery; select complementary clauses rather than two versions of the same pipeline inventory.

### WWE-07: Live-event analytics latency reduction

Co-developed multi-platform live-event reporting workflows that captured viewership metrics across YouTube, Facebook, Twitter, WWE.com, and WWE Network within minutes of broadcast, replacing manual cross-team reporting processes that previously took 12-24 hours.

### WWE-08: Revenue attribution and behavioral research

#### Resume text

Built revenue-attribution, survey-fusion, sentiment-analysis, seasonal-behavior, and customer-behavior analyses over large-scale WWE Network and social-platform datasets to support segmentation, marketing decisions, churn/winback forecasting, and stakeholder reporting.

#### Variant: measurement

Developed a content revenue-attribution framework comparing stream-, day-, and entitlement-level engagement with minutes watched, examining how fragmented viewing and metric definitions changed the allocation of subscription value to episodes.

#### Evidence

2017-01-13__revenue-shares.pdf, pages 2-16, defines entitlement/customer/content windows and compares interaction and duration-based measures. Examples show that splitting viewing across sessions can inflate stream-count-based content value. This adds concrete metric-design evidence to the broader existing behavioral-analysis inventory.

#### Boundaries

Framework development and comparison are established; selected production metric, implementation, sustained adoption, and downstream content/revenue decisions remain unconfirmed. Example subscription allocations are illustrative, not measured incremental revenue.

#### Selection

Use the measurement variant for metric-definition and construct-validity roles; retain broader text when behavioral-analysis breadth matters. Do not present either as causal revenue attribution.

### WWE-09: AWS automated scoring to Redshift

#### Resume text

Developed and maintained AWS-hosted automated web-scraping, API collection, model-scoring, and reporting workflows, using cron to schedule hourly/daily data collection and daily analytical reports; churn-model scores were written to Redshift for marketing and product dashboards.

#### Variant: data-collaboration

Enabled daily YouTube report collection and collaborated with data engineering to make S3-delivered reports queryable through Hive and Presto; maintained API and scraping workflows supplying recurring analytical datasets and reports.

#### Evidence

Evidence / selection guidance (Kevin, October 15, 2026): The cron schedules and ongoing code maintenance strengthen the earlier operations-only wording. These are scheduled workloads on EC2, not evidence of cluster scheduling or distributed execution. Kevin, November 4, 2026, confirms personally maintaining all scrapers and API pipelines. Contemporary Cron and Data API articles describe months of operation, stakeholder reliance, failure recovery, and migration from fragile scraping. Collection included daily insights for 400+ Facebook Pages plus live/post-live reporting; Pages are sources, not users or concurrent streams.

The January 26, 2018 Hive/Presto article records Kevin enabling available daily YouTube reports and collaborating with engineering, which exposed S3 CSVs as queryable Hive/Presto tables. Kevin used but did not administer Redshift/Hive/Presto. The sanitized youtube_analytics_automation archive corroborates EC2/S3/Redshift delivery, snapshots and test-table routing but is not an exact runnable production snapshot. No automated test-suite, SLA, quantified reliability gain, or platform-architecture ownership is inferred. Use WWE-11 instead when shared GPU/Linux administration is the main requirement; avoid repeating the collection/reporting details.

### WWE-10: Streaming-account anomaly and enforcement investigation

#### Resume text

Investigated anomalous WWE Network account usage by rebuilding SQL analyses and mapping device activity, revealing individual accounts with 200+ devices streaming simultaneously across countries and exposing a failure to enforce the platform's two-device concurrency limit.

#### Evidence

Evidence / interview context (Kevin, October 14, 2026): The original assignment concerned device-switching behavior during major live events. Implausibly large device counts initially led Kevin to suspect his own queries; he rebuilt them incrementally before visualizing geographic and simultaneous usage. He encountered internal pushback based on the stated two-device limit. Kevin reports that WWE subsequently established that MLBAM was not enforcing the limit and that a lawsuit/settlement followed, but he does not recall the precise legal details or amount. Omit the legal outcome and dollar figure from resume claims until confirmed. The observations establish unexpected usage and failed enforcement, not the users' motives or a network intrusion.

### WWE-11: Shared GPU-enabled AWS/Linux research environment

#### Resume text

Administered a GPU-enabled AWS EC2/Linux instance shared by three users, configuring user accounts, private and shared directory permissions, NVIDIA/TensorFlow dependencies, and Jupyter and RStudio servers while troubleshooting colleagues' environment issues.

#### Evidence

Evidence / boundaries (Kevin, October 15, 2026): Approximately 2016-2017. The instance also hosted cron-scheduled scrapers, API collectors, and reporting workflows (WWE-09). This is concrete shared GPU research-computing and Linux administration experience; do not claim a multi-node HPC cluster, distributed training, Slurm/PBS, or measured performance/scaling gains.

The March 22, 2018 RStudio Server article describes setting up the service for three other teammates and teaching SSH/SFTP/cron/Vim/Tmux/Bash. This may describe a later period or a different shared configuration from the three-user account above. Do not silently change the user count or claim formal training adoption or quantified productivity improvements.

### WWE-12: Reusable R ingestion-to-reporting package

#### Resume text

Built an R package spanning SFTP data ingestion, parsing and transformation, analysis, plotting, and HTML/PDF report generation for stakeholder email distribution; handed the package off to consultants to run and maintain.

#### Evidence

Evidence / boundaries (Kevin, October 15, 2026): The handoff supports reusable software and lifecycle/knowledge-transfer experience. Do not infer a public package release, a web application, specific documentation or testing practices, or that the package itself implemented email delivery.

### WWE-13: Cost-sensitive churn evaluation and targeting

#### Resume text

Built churn-model evaluation reports comparing AUROC, precision-recall tradeoffs, and risk-decile capture; developed an economic framework incorporating retention benefits, false-positive offer costs, and assumed treatment effectiveness to recommend narrower high-risk targeting over broad risk deciles.

#### Evidence

Sources: ChurnModel/Model-Scores-Report.ipynb and Gains-Charts.ipynb; 2017-06-27_segmentation-treatment-analysis__kurban.pdf, pages 2-8. Kevin authored the treatment presentation and implemented evaluation/reporting code. The presentation compares hypothetical targeting strategies, acknowledging unknown treatment effectiveness. Separate July 2017 segmentation materials describe approximately 1.2M subscribers and distinguish payment history, engagement, tenure, and voluntary/involuntary attrition; Kevin's exact personal contribution to every component of that shared deck is not established.

#### Boundaries

Dollar amounts are illustrative scenarios, not realized savings or observed treatment effects. Churn risk is not treatment responsiveness. No measured incremental retention, estimated heterogeneous treatment effect, policy adoption, or experiment launch is established. A gains-chart line labeled Randomized Control is a theoretical random-ranking baseline, not randomized treatment assignment. Avoid precise table values from inconsistent draft notebook snapshots.

#### Selection

Prefer over architecture detail for senior DS roles emphasizing metrics, prioritization, and analytical decisions. Can coexist with WWE-04 when the distinct modeling and decision contributions both earn space.

### WWE-14: Email winback campaign analysis

#### Resume text

Analyzed email winback campaigns by comparing subscriber return rates between emailed and non-emailed users and examining email-open and link-click behavior.

#### Evidence

Kevin, November 4, 2026: confirms a separate completed, quick one-off A/B analysis involving winback rates for email versus no email, whether users opened an email, and whether they clicked its link. No corresponding artifact or result has been located; this is user-confirmed experience rather than a claim inferred from the segmentation-treatment deck.

#### Boundaries

Do not claim randomization, power/sample-size planning, independent experiment design, statistical significance, a remembered effect size, causal uplift, or a specific rollout decision. Open/click behavior is post-email behavior, not itself a randomized treatment contrast. Preserve A/B analysis as Kevin's description without upgrading it to end-to-end experimentation ownership.

#### Selection

Use when campaign analysis or experimentation breadth matters. WWE-03 may remain a compact summary; avoid duplicating this example verbatim in the same resume.

### WWE-15: Recurring executive content-performance reporting

#### Resume text

Built and maintained automated daily YouTube reporting for senior digital-content and analytics leaders, combining channel performance, historical comparisons, and top-content rankings for WWE, UpUpDownDown, and The Bella Twins.

#### Evidence

Kevin confirms personal scraper/API maintenance. youtube_daily_channel_report.py queries Redshift, combines recent estimated metrics with delayed reporting data, constructs channel and top-video HTML reports, and sends to an explicit production mailing list containing VP/SVP/EVP recipients (see WWE-02 evidence). It supports date-specific reruns and separate test/official distribution. Contemporary articles corroborate recurring stakeholder reliance.

#### Boundaries

Report code and confirmed operating responsibility establish intended recurring delivery, not guaranteed send history, reader engagement, a specific decision changed, or company-wide north-star KPI ownership. Historical average calculations have slicing/denominator issues; do not claim validated baseline methodology or perfect metric accuracy. Do not copy recipient addresses, source credentials, or private configurations into public outputs.

#### Selection

Use for ongoing analytical data-product ownership; WWE-02/WWE-07 emphasize live-event collaboration/latency. Merge selectively if both would repeat the same stakeholder-delivery claim.

### MSG-01: Self-supervised behavioral video analysis

MachineSaidGo / independent R&D: Designed and prototyped self-supervised deep learning architectures for mouse behavioral analysis from video, exploring activity classification and anomaly detection from unlabeled video sequences using PyTorch and computer-vision libraries.

### MSG-02: Granular-dynamics surrogate modeling

MachineSaidGo / independent research collaboration: Collaborated with mechanical-engineering researchers on RNN forecasting and PyTorch surrogate-modeling approaches for computationally expensive tapped-granular-system simulations, extending a long-running nonlinear-dynamics and scientific-simulation research thread.

### MSG-03: Time-aware transformer recommendation prototype

#### Resume text

Built and trained an independent PyTorch recommendation prototype on synthetic patient data, fusing three input branches—a transformer encoder for irregular biomarker sequences, static patient features, and learned patient/intervention embeddings—into a shared representation to score candidate interventions.

#### Evidence

Source / context (reviewed October 20, 2026): `/Users/kevin/github/jobs/Podimetrics/next-best-action-transformer/` (README, `src/next_best_action_transformer/model.py`, `config.py`, `load.py`, `utils.py`, and saved `nba.ipynb` outputs). Kevin built this mini project before interviewing with Podimetrics to refresh recommender-system knowledge and explore how heterogeneous longitudinal health data might support intervention recommendations. It was an interview-preparation learning prototype, never presented during the interviews and never used at Podimetrics. Do not assign it to Podimetrics employment, merge it with POD-10, or imply MachineSaidGo attribution or a validated research result. Exact project dates are not established.

Implementation: two-layer, four-head transformer encoder with 64-dimensional sequence representations; value and elapsed-time inputs; sinusoidal cumulative-time encoding; attention padding masks and masked mean pooling; static-feature encoder; learned patient/intervention embeddings and an interaction MLP; fused binary-response scoring and top-k recommendation utility. Saved notebook outputs show 12 training epochs using Adam and binary cross-entropy on synthetic data (400 patients, 24 interventions, 12,000 sampled interactions, sequence length up to 20).

Boundaries: Supports hands-on transformer implementation/training, embeddings, and sequence representation learning at prototype depth. Does not establish transformer superiority over CNN/LSTM or classical baselines, real clinical effectiveness, causal intervention benefit, production deployment, high-rate telemetry scale, or production recommender expertise. Random interaction-level validation does not establish unseen-patient or future-time generalization; saved losses show overfitting. Time is encoded in inputs rather than injected directly into attention logits. Padding masks do not establish arbitrary missing-measurement handling. Do not infer LLM/foundation-model fine-tuning, LoRA/PEFT, distillation, or large-model training expertise. The project's purpose was exploration and interview preparation, not a completed comparative modeling study; these limits should guide claim scope rather than erase the implementation evidence. Kevin clarified on October 23, 2026 that the three towers flow into a shared representation. This supports heterogeneous input/representation fusion at synthetic-prototype depth; it does not establish deployed physical-sensor fusion. Preserve this positive implementation evidence when screening fusion-related roles.

### CSTR-01: Polar-cap representation inference

Developed median-relative spectral analysis over 63-day Antarctic magnetometer baselines to test whether the standard magnetic coordinate system correctly mapped ground sensors into the magnetosphere, revealing hidden polar-cap structure not visible in short event studies and motivating a more data-driven geometry.

### CSTR-02: Magnetic-coordinate validation

#### Resume text

Demonstrated that widely used magnetic coordinates could misclassify high-latitude sensor sites, motivating alternative observational coordinate representations that better separated deep polar-cap behavior from boundary-straddling, cusp-like behavior.

#### Evidence

Interview context (Kevin, October 14, 2026): This investigation began during exploratory data analysis when observations did not fit the accepted picture of polar geomagnetic geometry. Kevin then investigated the discrepancy extensively. Use CSTR-01 and CSTR-02 as evidence of testing an accepted representation against observations; avoid broadening the claim into having disproved all polar geomagnetic field geometry.

### CSTR-03: Geophysical signal interpretation

Analyzed ground magnetometer observations by disentangling overlapping effects from coastline geometry, crustal conductivity, ionospheric conductivity, and solar-wind coupling.

### CSTR-04: Multi-instrument space weather reconstruction

#### Resume text

Reconstructed and animated heliospheric event timelines as dynamic global visualizations of space weather propagation across a distributed instrument chain spanning the Sun to the heliosheath, integrating observations from SDO, ACE, approximately 180 INTERMAGNET magnetometers, the Antarctic AGO network, DMSP satellites, the Van Allen Probes, and Voyager 2.

#### Evidence

Kevin, November 18, 2026: supplied the following instrument and data-product experience. Cadences describe datasets used or recalled, not necessarily each instrument’s native sampling rate:

- Antarctic Geophysical Observatories: primarily triaxial magnetometers at 10 Hz and 1 Hz; began work with riometer data before departure.
- INTERMAGNET: globally distributed triaxial magnetometer data at 1-second and 1-minute cadences.
- ACE: interplanetary magnetic-field data at cadences including 1 second, 16 seconds, 4 minutes, and 1 hour; solar-wind speed and density at 64 seconds, 128 seconds, 1 hour, and 1 day; composition products at approximately 12-minute and hourly cadences.
- DMSP: energy flux, auroral-boundary identification, Hall/Pedersen conductances, magnetic perturbations, field-aligned current density, ion drift/velocity, and ion density; approximately 1-second products, with faster raw data in some cases.
- Voyager: magnetometer and plasma density/speed data.
- Solar imagery: used primarily to corroborate solar-wind events, including identifying coronal holes, rather than as a principal time-series modeling modality.
- Van Allen Probes: primarily RBSPICE data.

#### Boundaries

This inventory includes raw measurements, derived products, and contextual observations; do not present all items as directly measured channels or equivalent modeling experience. Riometer work was preliminary. Do not infer ownership of instrument hardware, onboard processing, or every mission’s data pipeline.

#### Selection

Use selected instruments, channels, and cadences when a role asks about physical sensing, telemetry, sampling rates, or distributed observations. Avoid reproducing the entire inventory in a standard resume.

### CSTR-05: Scientific collaboration

Contributing member of the NASA RBSPICE instrument team on the Van Allen Probes mission; delivered invited talks at AGU, the Air Force Research Laboratory, and CEDAR.

### CSTR-06: Computational mathematics, granular fluids, and nonlinear dynamics

Translated analytical models of granular fluid dynamics into numerical simulations and visualizations, including parameterized Poincare map analyses of chaotic dynamical systems, contributing to four peer-reviewed publications from 2011-2014.

### CSTR-07: Polar-cap forecasting and solar-wind nowcasting

#### Resume text

Used upstream ACE solar-wind measurements to forecast polar-cap magnetic activity with roughly an hour of lead time varying with solar-wind speed; developed time-frequency and dynamic lagged-correlation analyses linking upstream magnetic-field fluctuations and deep polar-cap ground-sensor power, also supporting inverse nowcasting of near-Earth solar-wind conditions.

#### Evidence

Kevin, November 18, 2026: described the dissertation’s forward application as predicting polar-cap magnetic activity from upstream ACE measurements, with approximately hour-ahead lead time determined dynamically by solar-wind speed. The inverse application used polar-cap ground observations to remotely monitor near-Earth solar-wind conditions.

#### Boundaries

The forward prediction target was polar-cap magnetic activity, not the solar wind itself. Lead time was speed-dependent rather than a fixed one-hour horizon. Do not invent a forecasting architecture, quantitative accuracy, or operational deployment. Do not imply that every solar-wind variable was recoverable through the inverse approach.

### INT-01: JPL trajectory optimization and design

Trajectory Optimization and Design - NASA Jet Propulsion Laboratory, Pasadena, CA (May-Aug 2011). Full spacecraft mission design to Jupiter's Trojan asteroids: science goals, instrument selection, trajectory optimization, concurrent engineering, and formal NASA review board presentation; contributing author on peer-reviewed paper.

### INT-02: NASA Goddard Heliophysics Division

Heliophysics Division - NASA Goddard Space Flight Center, Greenbelt, MD (Summer 2006). Developed web content and gained early experience with Python, HTML, CSS, JavaScript, PHP, and UNIX command-line tools.

### INT-03: NASA Goddard Observational Cosmology Laboratory

Observational Cosmology Laboratory - NASA Goddard Space Flight Center, Greenbelt, MD (Summer 2007). Developed software to model data collection and analysis for the Absolute Spectrum Polarimeter, a proposed spacecraft instrument for detecting B-mode gravitational-wave signatures.

### INT-04: NASA/JPL research internship signal

Research internships at NASA Goddard Space Flight Center and Jet Propulsion Laboratory (2006, 2007, 2011), spanning spacecraft-instrument software, heliophysics tools, and formal mission-design research.

### SKILL-01: Machine learning

Deep learning; sequence modeling with Conv1D/CNNs, LSTMs, transformers, and TCNs; representation learning; autoencoders/VAEs; transfer learning; fine-tuning; self-supervised learning; tree-based learning; clustering; explainable AI with SHAP and LIME; computer vision; image localization/segmentation; human activity recognition; gesture recognition; synthetic data generation; physics-informed modeling; model selection; validation/verification; ablation studies.

### SKILL-02: Statistical signal processing and estimation

Bayesian inference; inverse problems; state estimation; stochastic filtering; Kalman filtering; recursive Bayesian estimation; adaptive estimators; tracking; uncertainty-aware modeling; drift/regime-shift analysis; robustness testing; Normal-Inverse-Gamma priors; time-series and longitudinal modeling; spatiotemporal modeling; time-frequency methods; STFT; PSD/spectral analysis; wavelets; coherence analysis; time-series similarity and alignment with DTW.

### SKILL-03: Sensor analytics and modalities

#### Resume text

IMUs, accelerometers, gyroscopes, ECG, pressure sensing, thermal imaging, magnetometers, cameras, medical devices, satellites/spacecraft, sensor fusion, multimodal sensing, physiological sensing, wearables, longitudinal monitoring, digital biomarkers, field validation, sensor synchronization, embedded deployment.

#### Evidence

Sensor-fusion claim is supported by CVB-09 (joint accelerometer/gyroscope classification, early magnetometer experiments) and POD-01 sensor-fusion variant (four pressure sensors to center of pressure and sway speed). MSG-03 separately supports heterogeneous representation fusion on synthetic data. Use these accomplishments to substantiate the skill rather than treating the modality list alone as proof.

### SKILL-04: Languages and tools

Python, PyTorch, TensorFlow/Keras, OpenCV, HuggingFace, scikit-learn, SciPy, NumPy, MLflow, C, R, MATLAB, IDL, SQL, Linux, Docker, Git, Jupyter, AWS, GCP.

### TRAIN-01: Deep Learning Nanodegree

#### Resume text

Udacity Deep Learning Nanodegree, 2017.

#### Variant: rl-coursework

Udacity Deep Learning Nanodegree, 2017, including reinforcement-learning coursework; supplemented by subsequent RL refresher courses.

#### Evidence

Kevin, November 18, 2026: completed reinforcement-learning coursework through the Deep Learning Nanodegree and smaller refresher courses over subsequent years.

#### Boundaries

Coursework establishes educational exposure, not production RL deployment or proficiency with a specific production-grade RL framework.

### TRAIN-02: Intel IoT Edge AI Scholarship

Intel IoT Edge AI Scholarship.

### TRAIN-03: Building with the Claude API

Building with the Claude API.

### TRAIN-04: Tableau 9 Essential Training

Tableau 9 Essential Training.

### TRAIN-05: Retrieval-augmented generation guided exercises

#### Resume text

Introductory retrieval-augmented generation study through guided videos and hands-on experimentation with demonstrated code.

#### Evidence

Kevin, November 18, 2026: followed RAG instructional videos and tinkered with the code demonstrated on screen. No specific framework, vector database, independent application, evaluation result, or deployment was established.

#### Boundaries

Tutorial-based exposure only. Do not describe this as a certification, completed professional project, production RAG experience, or established vector-database expertise.

#### Selection

Usually omit. Use only when an application specifically asks about introductory RAG familiarity or related learning.

### PUB-01: Sensors 2022 Parkinson's disease wearable monitoring

Atri, R. and Urban, K. (co-first authors) et al. "Deep Learning for Daily Monitoring of Parkinson's Disease Outside the Clinic Using Wearable Sensors." Sensors, 2022.

### PUB-02: JGR Space Physics 2016 polar-cap / ULF power

Urban et al. "Rethinking the Polar Cap: Eccentric Dipole Structuring of ULF Power." JGR: Space Physics, 2016.

### PUB-03: Physica D 2014 nonlinear dynamics / simulations

Blackmore et al. "Analysis, simulation and visualization of 1D tapping via reduced dynamical models." Physica D: Nonlinear Phenomena, 2014.

### PUB-04: Planetary and Space Science 2013 JPL mission design

Diniega et al. "Mission to the Trojan Asteroids: Lessons Learned During a JPL Planetary Science Summer School Mission Design Exercise." Planetary and Space Science, 2013.

### PUB-05: Space Weather 2011 open-closed boundary

Urban et al. "Quiet Time Observations of the Open-Closed Boundary Prior to the CIR-Induced Storm." Space Weather, 2011.

### PUB-06: Powders and Grains 2013 granular column dynamics

Rosato et al. "Dynamical systems model and discrete element simulations of a tapped granular column." Powders and Grains, AIP Conference Proceedings, 2013.

### PUB-07: JOMMS 2011 tapping dynamics

Blackmore et al. "Tapping dynamics for a column of particles and beyond." Journal of Mechanics of Materials and Structures, 2011.

### PUB-08: Condensed Matter Physics 2010 fractional fields

Blackmore, Urban, and Rosato. "Integrability analysis of regular and fractional Blackmore-Samulyak-Rosato fields." Condensed Matter Physics, 2010.

### PUB-09: CVB 2020 wearable digital-biomarker science article

Urban, K. "Are Wearables Worth the Hype?" Cohen Veterans Bioscience public science article / Q3 newsletter, 2020.

### PUB-10: Biological Psychiatry 2020 wearable/home sleep-sensor verification poster

Postma, F., Rozenberg, Z., Shokhirev, N., Urban, K., Rubin, U., and Brunner, D. "Technical Performance Verification of Wearable and Home Sensor Devices Monitoring Sleep: Best Practices." Biological Psychiatry 87(9), S343, 2020. DOI: 10.1016/j.biopsych.2020.02.880.

### PUB-11: Bounded DTW sleep-device validation methods manuscript

Urban, K. "Bounded Dynamic Time Warping for Epoch-by-Epoch Agreement Between Polysomnography and Sleep-Tracking Devices." Manuscript in preparation.

### PUB-12: Sleep apnea deep learning and domain-expertise working paper

Urban, K. and Atri, R. "Evaluating the impact of domain expertise and deep learning in the design and performance of sleep apnea detection models." Working paper / unpublished.

### PUB-13: Augmented unsupervised domain adaptation working paper

Atri, R. and Urban, K. "Augmented Unsupervised Domain Adaptation for Deep Time Series Models." Working paper / unpublished.

### PUB-14: APS DFD 2022 tapped granular systems ML presentation

Rosato et al. "Tapped Granular Systems: Simulations and Machine Learning Approaches." 75th Annual Meeting of the APS Division of Fluid Dynamics, 2022. Conference abstract / oral presentation.

### AWARD-01: CVB 2023 Milestone Achievement Awards

Received two 2023 CVB Milestone Achievement Awards for project execution, research leadership, and cross-functional collaboration.
