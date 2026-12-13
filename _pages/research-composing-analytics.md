---
title: "Multimodal Learning Analytics for Composing"
permalink: /research-agenda/composing-analytics/
author_profile: true
---

[← Research Agenda]({{ '/research-agenda/' | relative_url }}) · [Direction 01: Composing Systems]({{ '/research-agenda/composing-systems/' | relative_url }})

**Research Direction 02 · Computational and methodological innovation**

## Theory-driven Multimodal Learning Analytics for Human–AI Collaborative Composing and Capability Development

### Research rationale

Composing is a dynamic and recursive process involving linguistic, cognitive, multimodal and technological activities. Generative AI further distributes composing activities and responsibilities across humans and AI. Final composition scores alone provide limited evidence of how learners collaborate with AI or develop their own composing capabilities.

My doctoral research investigated composing processes through an event-based perspective, combining screen recordings, think-aloud protocols, theory-driven annotation, process mining and sequence analysis. This research direction extends that methodological foundation towards scalable computational analysis and pedagogically interpretable learning diagnosis.

### Research aim

To develop and validate theory-driven multimodal learning analytics approaches for identifying, modelling and interpreting human–AI collaborative composing processes, and investigate how process evidence can inform composing capability assessment and instructional support.

### Research objectives

1. Develop a computational representation of composing events and human–AI collaborative behaviours.
2. Investigate automated recognition of composing activities and human–AI roles from multimodal evidence.
3. Integrate temporally aligned data to model composing trajectories and collaboration patterns.
4. Examine relationships between composing processes, composition quality and independent capability development.
5. Investigate explainable process-oriented feedback and instructional recommendations.

### Research architecture

<div style="border-left:4px solid #426b8a;padding:0.5rem 1rem;margin:1rem 0;" markdown="1">
**1. Multimodal composing evidence**  
Screen recordings, AI dialogue, revision histories, interaction logs and optional think-aloud protocols.

**↓**

**2. Automated event recognition and data fusion**  
Multimodal AI, temporal alignment, classification and human-in-the-loop validation.

**↓**

**3. Computational process modelling**  
Event logs, process mining, sequence analysis and collaboration pattern identification.

**↓**

**4. Process–product–development analysis**  
Composing trajectories, composition quality and independently assessed capability development.

**↓**

**5. Pedagogical application**  
Explainable learning diagnosis and candidate adaptive instructional strategies.
</div>

### Potential research questions

1. How can theoretically meaningful composing activities and human–AI roles be represented as computationally identifiable events?
2. How accurately can multimodal AI identify these events, and what additional value does multimodal integration offer over single-source approaches?
3. What composing trajectories and collaboration patterns can be identified from integrated process data?
4. How are these patterns associated with composition quality and subsequent independent composing capability development?
5. How can process analytics inform interpretable feedback and adaptive composing support?

### Proposed methodologies

| Phase | Methods |
| --- | --- |
| Event representation | Composing theory, event-based modelling, coding framework refinement and expert review |
| Automated recognition | NLP, multimodal LLMs, supervised classification where appropriate and human-in-the-loop annotation |
| Multimodal fusion | Temporal alignment, segmentation, event log construction and single-modality versus multimodal comparisons |
| Computational validation | Human-coded reference data, inter-annotator agreement, precision, recall, F1 and held-out learner evaluation |
| Process modelling | Process mining, sequence analysis, optimal matching and clustering |
| Developmental analysis | Process–outcome modelling, independent assessments and longitudinal or transfer studies |
| Educational application | Explainable analytics, feedback design and separate intervention validation |

### Conceptual research tool: Human–AI Composing Process Analyser

The following simulated event log demonstrates the type of output a future research prototype could produce. Select an event to inspect its illustrative supporting evidence.

<div style="border:1px solid #aebfcd;border-radius:6px;padding:14px;margin:1rem 0;" markdown="1">
| Time | Composing activity | Role |
| --- | --- | --- |
| 00:00 | Planning | Human-led |
| 02:15 | Idea consultation | Collaborative |
| 04:30 | Content generation | AI-led |
| 06:45 | Evaluation | Human-led |
| 08:20 | Revision | Human-led |

<div style="display:flex;height:22px;gap:2px;margin:10px 0;" aria-label="Illustrative sequence of five composing activities, not a duration chart">
<span style="flex:1;background:#426b8a;"></span><span style="flex:1;background:#37877e;"></span><span style="flex:1;background:#8465a5;"></span><span style="flex:1;background:#426b8a;"></span><span style="flex:1;background:#426b8a;"></span>
</div>
<small>Blue: human-led · Teal: collaborative · Purple: AI-led. Equal-width blocks represent event order, not elapsed time.</small>
</div>

<details><summary><strong>Inspect event: Evaluation (06:45)</strong></summary><p><strong>AI dialogue:</strong> The learner requests feedback on an argument.</p><p><strong>Think-aloud:</strong> The learner explains why a suggestion changes their intended meaning.</p><p><strong>Revision evidence:</strong> The learner subsequently rewrites the argument independently.</p><p><strong>Candidate interpretation:</strong> Evaluative engagement. This interpretation requires validation against the coding framework and supporting evidence.</p></details>
<details><summary><strong>Inspect event: Content generation (04:30)</strong></summary><p><strong>AI dialogue:</strong> The learner requests an example paragraph.</p><p><strong>Screen evidence:</strong> The AI displays a generated paragraph.</p><p><strong>Candidate interpretation:</strong> AI-led generation during this event. The event alone does not establish whether the learner understood or learned from the output.</p></details>

### Potential findings, deliverables and implications

| Dimension | Potential outputs |
| --- | --- |
| Theoretical | A theory-driven composing event representation and evidence about collaboration patterns |
| Methodological | Validated annotation and multimodal fusion procedures |
| Computational | Event recognition models and reproducible process analysis pipelines |
| Technological | Human–AI Composing Process Analyser prototype |
| Empirical | Evidence about associations among collaboration trajectories, composition quality and capability development |
| Educational | Interpretable process feedback and candidate instructional interventions |

Automated recognition of behaviour is not equivalent to direct measurement of cognition or capability development. Independent composing assessments and longitudinal evidence are necessary to evaluate learning, and intervention studies are necessary to test the effects of recommended support.

### My contribution and collaborative opportunities

My expertise in composing theory, event-based behavioural representation, ELAN annotation, human–GenAI role analysis, process mining and sequence analysis provides a basis for defining meaningful analytical constructs and validating computational interpretations. I seek collaboration in multimodal AI, automated event recognition, data fusion and explainable learning analytics.

[Explore the complementary intelligent composing systems research direction →]({{ '/research-agenda/composing-systems/' | relative_url }})

[← Back to Research Agenda]({{ '/research-agenda/' | relative_url }})
