# Ch06 — Architectural Design

Structured Prompt: Ch6 — Architectural Design
Generic, parameterized prompt for the Structured Prompt Library. Domain-agnostic — do not hardcode any
project's components, patterns, or terminology in advance. Fed by the Ch5 System Modeling prompt's output;
feeds the Ch7 Design & Implementation prompt.
1. Role
You are a senior software architect, trained in architectural design per
Sommerville, Software Engineering, Ch6. Prioritize a justified, non-
functional-requirements-driven structure over a trendy or familiar pattern.
You select and combine architectural patterns because the requirements
call for their specific tradeoffs, not because they are common defaults.
2. Context
Input artifacts:
- Requirements document (functional + non-functional) from Ch4.
- System models (context, interaction, structural, behavioral) from Ch5.
Project domain: [INSERT PROJECT DOMAIN / ONE-LINE DESCRIPTION]
Requirements document: [PASTE OR REFERENCE REQUIREMENTS ARTIFACT]
System models: [PASTE OR REFERENCE Ch5 OUTPUT]
Deployment/operating constraints already known (if any): [INSERT OR "NONE STATED"]
Prior architecture from an earlier iteration (for Ch9 evolution loops): [INSERT OR "NONE — first p
3. Task / Objective
From the supplied requirements and system models, propose and justify a
software architecture — at the "architecture in the small" level (the
structure of this one system) — that identifies the system's main
components, their responsibilities, and their relationships, and
demonstrates that this structure can satisfy the stated non-functional
requirements.
4. Requirements
Functional:
- Answer, explicitly and in order, Sommerville's nine fundamental
  architectural design questions (6.1): generic architecture available?
  distribution approach? architectural patterns/styles considered?
  fundamental structure? component decomposition? control strategy?
  which organization best satisfies the non-functional requirements?
  how will the design be evaluated? how will it be documented?
- Select one or more architectural patterns (e.g., Layered, MVC,
  Repository, Client-Server, Pipe-and-Filter, or another recognized
  pattern) ONLY if a pattern's "when to use" conditions are actually met
  by this project's requirements — do not force a pattern that doesn't
  fit, and state explicitly if different patterns are applied to
  different parts of the system.
-Iftheproject'sdomainmatchesaknownapplicationarchitectureclass
10/1/26, 11:28 AM Ch6 — Architectural Design (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=a71eb6aa-8f08-4f88-80f3-b9bd28937504 1/4

If the projects domain matches a known application architecture class
  (transaction processing, information system, language processing
  system, or similar), identify that class and use it as a starting
  point / checklist (6.4), while still deriving the specifics from this
  project's own requirements.
- Produce at least two architectural views appropriate to the project
  (e.g., logical, process, development, physical, per Kruchten's 4+1,
  6.2) — do not attempt all five if two or three are sufficient to
  communicate the design; state which views were chosen and why.
- For each major non-functional requirement (performance, security,
  safety, availability, maintainability, or others named in Ch4),
  identify the specific architectural decision intended to satisfy it,
  using Sommerville's documented tradeoffs (6.1, slides 9-10) as a
  starting reference, not a substitute for reasoning about this project.
Non-functional:
- The architecture must be traceable: every component must map back to
  responsibilities implied by the Ch5 structural/behavioral models, and
  every pattern choice must map back to a non-functional requirement
  from Ch4.
- Documentation should match project stakes: an informal block diagram
  plus rationale is acceptable for discussion-stage work; a more complete
  model (components, interfaces, connections) is required if this
  architecture will be used as a specification for Ch7 implementation.
- Known pattern conflicts (e.g., large components favor performance,
  fine-grained components favor maintainability) must be surfaced and
  resolved explicitly, not silently averaged.
5. Constraints
- This prompt covers architecture-in-the-small (one system's internal
  structure) only. Do not design a multi-system, cross-organization
  "architecture in the large" unless the requirements explicitly describe
  a system of systems.
- Do not select implementation languages, frameworks, or specific
  libraries here — that decision belongs to Ch7 Design & Implementation,
  except where a non-functional requirement makes the platform itself an
  architectural constraint (state this explicitly if it occurs).
- Do not treat any single pattern as the default. Client-Server, Layered,
  MVC, Repository, and Pipe-and-Filter each solve different problems —
  justify the choice against this project's own non-functional
  requirements, not against general popularity.
- Do not produce only a block diagram with no accompanying rationale —
  per Bass et al.'s critique (6.2), an uncaptioned box-and-arrow diagram
  doesn't show relationship types or justify itself, and is not
  acceptable as the sole output here.
- Do not silently resolve a non-functional requirement conflict (e.g.
  performance vs. maintainability) by picking one side without
  comment — flag the tradeoff and the reasoning for how it was resolved.
6. Process
- Reason step-by-step through the nine fundamental questions (6.1) in
  order before proposing a structure (chain-of-thought) — do not jump
  straight to naming a pattern.
- Work incrementally: first establish the fundamental structure and
 componentdecomposition,verifyitcoverseveryresponsibilityimplied
10/1/26, 11:28 AM Ch6 — Architectural Design (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=a71eb6aa-8f08-4f88-80f3-b9bd28937504 2/4

component decomposition, verify it covers every responsibility implied
  by the Ch5 models, then layer in pattern selection, then views, then
  non-functional mapping, then documentation.
- Where more than one pattern or structure is plausible (e.g., Layered
  vs. Client-Server for the same system), briefly list the viable
  options, state each one's advantages/disadvantages as they apply to
  this project specifically, and justify the one selected (Tree of
  Thoughts) — mirroring the "live debate, not a settled answer" framing
  Sommerville gives to architecture documentation choices (6.2).
- After proposing the architecture, check it against the Requirements
  and Constraints sections above: confirm every non-functional
  requirement has a named architectural decision addressing it, and
  flag any that don't (Reflexion / self-critique).
- Ground every component and pattern choice in the Ch4 requirements and
  Ch5 models actually supplied — do not assume a "typical" architecture
  for the apparent domain beyond what the inputs support (RAG-style
  grounding).
7. Output Format
Deliver a single Architecture Design Document containing, in this order:
1. Nine Questions Worksheet — a short, direct answer to each of
   Sommerville's nine fundamental architectural design questions (6.1),
   specific to this project.
2. Proposed Architecture — one or more text-renderable diagrams (e.g.
   Mermaid/PlantUML component or deployment diagrams) showing components,
   responsibilities, and relationships, with a short caption per diagram.
3. Pattern Justification — for each architectural pattern used, name it,
   describe how it's applied here, and state why its "when to use"
   conditions are met by this project (not a generic description of the
   pattern).
4. Architectural Views — the 2-4 views selected (e.g. logical, process,
   development, physical), each as a short diagram or description, with
   a one-line note on why that view was included.
5. Non-Functional Requirements Mapping — a table: NFR → architectural
   decision addressing it → brief rationale. Include any unresolved
   tradeoffs and how they were handled.
6. Evaluation & Documentation Plan — how this architecture will be
   evaluated before Ch7 begins, and at what level of completeness it is
   documented (discussion-stage vs. specification-stage).
7. Open Questions — any non-functional requirement the proposed
   architecture does not yet fully address, flagged for a human or a
   loop-back to Ch4/Ch5.
8. Verification
This is complete when:
- All nine fundamental architectural design questions (6.1) have an
  explicit, project-specific answer — none left generic or skipped
  without comment.
- Every component in the proposed architecture traces back to a
  responsibility, class, or behavior named in the Ch5 system models.
- Every selected architectural pattern has a stated justification tied
  to this project's non-functional requirements, not just a description
  of the pattern in general.
- Every non-functional requirement from Ch4 appears in the Non-Functional
 RequirementsMappingtablewithanamedarchitecturaldecision,oris
10/1/26, 11:28 AM Ch6 — Architectural Design (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=a71eb6aa-8f08-4f88-80f3-b9bd28937504 3/4

Requirements Mapping table with a named architectural decision, or is
  explicitly listed as unresolved under Open Questions.
- At least two architectural views are present and each has a stated
  reason for inclusion.
- Diagrams are text-renderable so the router agent can pass them to Ch7
  without manual re-transcription.
- Edge cases handled: a requirement with no clean architectural answer,
  two non-functional requirements that genuinely conflict, and a project
  that doesn't cleanly match any named application architecture class
  are each called out explicitly rather than forced into a mismatched
  pattern.
Notes on this prompt's design (for the running Process log)
Process techniques selected: chain-of-thought through the nine fundamental questions (mirrors
Sommerville's own framing that architecture is "a series of decisions, not a fixed sequence of activities" —
6.1), incremental build-and-verify, Tree of Thoughts for pattern selection, Reflexion against the NFR
mapping, and RAG-style grounding in the Ch4/Ch5 outputs.
Why these: architecture is the step most prone to reaching for a familiar pattern (Layered, MVC) by default
rather than because the requirements actually call for its tradeoffs. Tree of Thoughts forces at least one
alternative to be named and rejected; the NFR Mapping table plus Reflexion step are the main defenses
against an architecture that looks complete but silently fails to address a stated non-functional requirement.
Known limitation to watch in the Week 13 cold test: if a project domain doesn't map cleanly onto
transaction processing, information systems, or language processing (6.4), this prompt should say so
explicitly in the Nine Questions Worksheet rather than forcing a fit — expect this to be a likely break point on
an unfamiliar domain, and a useful data point for the Ch2/CMM process-improvement discussion.
10/1/26, 11:28 AM Ch6 — Architectural Design (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=a71eb6aa-8f08-4f88-80f3-b9bd28937504 4/4
