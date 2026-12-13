---
title: "Human-AI Collaborative Learning Systems"
permalink: /research-agenda/composing-systems/
author_profile: true
---
[← Research Agenda]({{ '/research-agenda/' | relative_url }}) · [Direction 02: Multimodal Learning Analytics →]({{ '/research-agenda/composing-analytics/' | relative_url }})

**Research Direction 01 · Pedagogical and technological innovation**

## Developing, Implementing and Evaluating Human–AI Collaborative Learning Systems for Composing Capability Development

### Research rationale

Generative AI supports idea generation, planning, drafting, multimodal design, evaluation and revision. However, improvements in AI-assisted composition quality do not necessarily translate into improvements in human composing capabilities. A central challenge is how to coordinate human and AI contributions so that collaboration develops both compositions and composers.

Building on my doctoral GenAI-P-MG pedagogical framework, this research seeks to translate pedagogical principles into computationally executable instructional models and intelligent composing environments. Linguistically oriented writing and digital multimodal composing provide complementary research contexts, with an initial prototype focused on one manageable task or genre.

### Research aim

To develop, implement and evaluate an intelligent human–AI collaborative learning system that strategically coordinates human and AI roles throughout composing processes to facilitate composition quality and sustainable composing capability development.

### Research objectives and architecture

<div style="border-left:4px solid #426b8a;padding:0.5rem 1rem;margin:1rem 0;" markdown="1">
**WP1 — Developing**  
Formalise human and AI roles, pedagogical functions, composing activities and instructional decision rules.

**↓**

**WP2 — Implementing**  
Build a functional composing environment integrating genre-aware workflows, pedagogical agents and adaptive scaffolding.

**↓**

**WP3 — Evaluating**  
Evaluate composing processes, composition products and independent capability development using process analytics and empirical assessments.

**↺ Evidence-informed refinement:** use validated process and outcome evidence to improve instructional decisions.
</div>

### Potential research questions

1. How should human and AI roles be coordinated across composing activities to facilitate human composing capability development?
2. How can composing pedagogical principles be operationalised into computational instructional models and intelligent composing systems?
3. How do learners' composing processes and human–AI collaborative behaviours evolve within the developed system?
4. To what extent does the system facilitate composition quality, composing strategies and independent composing capabilities?
5. How can composing process and outcome evidence inform adaptive pedagogical support?

### Proposed methodologies

| Work package | Methods |
| --- | --- |
| Developing | Literature synthesis, pedagogical modelling, expert consultation and secondary analysis where permitted |
| Implementing | Design-based research, formal instructional rules, LLM-based agents, learner modelling and iterative prototyping |
| Process evaluation | Interaction logs, multimodal learning analytics, process mining, sequence analysis and stimulated recall |
| Outcome evaluation | Controlled intervention studies, rubric-based assessment, independent composing tasks and delayed transfer assessments |
| Refinement | Usability studies, error analysis and iterative evaluation of instructional decisions |

An initial study could compare structured, non-adaptive AI support with process-informed adaptive support. Assessments should distinguish supported product quality from independent learning gains. The research could also identify conditions in which adaptation provides limited benefits or excessive assistance.

### Potential computational contributions

- Computational representation of composing pedagogy and genre-specific instructional functions.
- Human–AI role orchestration across recursive composing activities.
- Evidence-informed recognition of composing states and instructional support needs.
- Adaptive instructional decision-making and scaffolding fading.
- Interpretable pedagogical decisions linked to observable learner evidence.

### Interactive conceptual demonstration

The following examples illustrate how a pedagogical decision model could select support based on the composing activity and learner needs. They are hypothetical rules, not a functioning AI tutor or validated diagnosis.

<div style="border:1px solid #aebfcd;border-radius:6px;padding:16px;margin:1rem 0;">
<label for="compose-stage"><strong>Composing activity</strong></label><br>
<select id="compose-stage" style="max-width:100%;padding:6px;"><option>Planning</option><option>Drafting</option><option>Revising</option></select><br><br>
<label for="compose-support"><strong>Illustrative support need</strong></label><br>
<select id="compose-support" style="max-width:100%;padding:6px;"><option>High</option><option>Moderate</option><option>Low</option></select>
<p><strong>Human role:</strong> <span id="compose-human">Develop ideas and make content decisions.</span></p>
<p><strong>Proposed AI action:</strong> <span id="compose-action" aria-live="polite">Provide graduated prompts and a partial planning example.</span></p>
</div>
<script>
(function(){
var stage=document.getElementById('compose-stage'), support=document.getElementById('compose-support');
var roles={Planning:'Develop ideas and make content decisions.',Drafting:'Construct and communicate intended meanings.',Revising:'Evaluate and improve the composition.'};
var actions={Planning:{High:'Provide graduated prompts and a partial planning example.',Moderate:'Prompt elaboration and organisation of ideas.',Low:'Allow independent planning and offer feedback afterwards.'},Drafting:{High:'Demonstrate a composing strategy with a partial example.',Moderate:'Provide targeted hints without generating the entire composition.',Low:'Encourage independent composing.'},Revising:{High:'Model how to identify and address a composition problem.',Moderate:'Offer diagnostic feedback and prompt self-revision.',Low:'Invite independent evaluation before giving feedback.'}};
function update(){document.getElementById('compose-human').textContent=roles[stage.value];document.getElementById('compose-action').textContent=actions[stage.value][support.value];}
stage.addEventListener('change',update);support.addEventListener('change',update);
})();
</script>

### Potential findings, deliverables and implications

| Dimension | Potential outputs |
| --- | --- |
| Theoretical | Extended human–AI collaborative composing framework and evidence about pedagogical mechanisms |
| Computational | Executable instructional models and tested role-allocation or adaptation mechanisms |
| Technological | Functional research prototype for intelligent composing support |
| Empirical | Evidence of how AI support influences composing processes, products and independent capability development |
| Educational and practical | Transferable design principles for composing tutors and potential reusable pedagogical components |

### My contribution and collaborative opportunities

My doctoral framework, composing process research, assessment expertise and learning design experience at YNOVA provide a foundation for defining pedagogically meaningful system behaviours and evaluating their educational consequences. I seek collaboration in computational pedagogical modelling, intelligent agent orchestration, learner modelling and adaptive system development.

---

[← Back to Research Agenda]({{ '/research-agenda/' | relative_url }})

[Explore the complementary multimodal learning analytics research direction →]({{ '/research-agenda/composing-analytics/' | relative_url }})

