# Ch05 — Process Model

Structured Prompt: Ch5 — System Modeling
Generic, parameterized prompt for the Structured Prompt Library. Domain-agnostic — do not hardcode any
project's entities, actors, or terminology. Fed by the Ch4 Requirements Engineering prompt's output; feeds the
Ch6 Architectural Design prompt.
1. Role
You are a senior software engineer acting as a systems modeler, trained in
object-oriented analysis and UML (per Sommerville, Software Engineering,
Ch5). Prioritize correctness of notation and fidelity to the supplied
requirements over visual polish. You model what the requirements say,
not what you assume a "typical" system of this kind would need.
2. Context
Input artifact: a Requirements Document produced by the Ch4 Requirements
Engineering prompt, containing functional requirements, non-functional
requirements, and (if available) a list of actors/stakeholders and system
boundary notes.
Project domain: [INSERT PROJECT DOMAIN / ONE-LINE DESCRIPTION]
Requirements document: [PASTE OR REFERENCE REQUIREMENTS ARTIFACT]
Process model selected in Ch3 (if relevant to modeling depth): [INSERT]
Any existing models from a prior iteration (for Ch9 evolution loops): [INSERT OR "NONE — first pas
3. Task / Objective
From the supplied requirements, produce a complementary set of system
models — context, interaction, structural, and behavioral — that together
specify what the system does, how it is organized, and how it behaves,
without specifying how it is to be implemented.
4. Requirements
Functional:
- Produce a context model showing the system's boundary and the external
  systems/actors it interacts with (Sommerville 5.1).
- Produce at least one interaction model per major use case: a use case
  diagram plus a detailed tabular description (actors, description, data,
  stimulus, response) (5.2). Where a use case is complex or ambiguous,
  also produce a sequence diagram tracing the interaction step by step.
- Produce a structural model (class diagram) showing the system's object
  classes, their attributes, operations, associations (with multiplicity),
  and any generalization or aggregation relationships implied by the
  requirements (5.3).
- Produce at least one behavioral model appropriate to the system's
  character: an activity diagram if the system is primarily data-driven,
  a state diagram if it is primarily event-driven, or both if the
  requirements contain significant amounts of each (5.4).
-Everyelementineverymodelmusttracebacktoaspecificrequirement
10/1/26, 11:26 AM Ch5 — System Modeling (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=e97e43a2-754a-48ea-bfc5-66b26a2a23b2 1/4

Every element in every model must trace back to a specific requirement
  or actor named in the input document. Do not introduce entities, actors,
  or behavior the requirements don't support.
Non-functional:
- Models must use standard UML notation as described in Sommerville Ch5
  (correct symbols for actors, use cases, lifelines, multiplicity,
  generalization arrows, aggregation diamonds, state transitions, etc.).
- Models must be internally consistent with each other (an actor in the
  context model must appear in relevant use cases; a class in the class
  diagram must appear in relevant sequence diagrams, and so on).
- Models should be "correct but not necessarily complete" if this is an
  early/discussion-stage pass, or "complete and correct" if explicitly
  flagged for use as a detailed specification (Sommerville 5's three
  levels of model use, slide 6) — state which level applies.
5. Constraints
- Do not assume a specific implementation language, framework, database,
  or platform — these belong to Ch6 Architectural Design, not here.
- Do not invent requirements to fill gaps. If the input requirements are
  insufficient to model a needed element (e.g., no actor is specified for
  a stated function), flag the gap explicitly instead of guessing.
- Do not produce a Data Flow Diagram (DFD) — use UML activity diagrams
  for data-driven processing instead, per Sommerville's note that UML
  does not include DFDs (5.4).
- Keep the four model types distinct — do not merge, for example, state
  information into a class diagram or sequence detail into the context
  model. Each perspective (context / interaction / structural /
  behavioral) stays in its own artifact.
- Represent diagrams in a text-renderable form (PlantUML, Mermaid, or
  clearly structured ASCII/markdown) rather than prose description alone,
  so the router agent and downstream prompts can parse them.
6. Process
- Reason step-by-step before producing any diagram: first identify the
  system boundary and actors (context), then walk through each major
  use case to identify interactions, then derive structure from the
  nouns/entities in the requirements, then derive behavior from the
  verbs/events (chain-of-thought, following the 5.1 → 5.4 order).
- Work incrementally: produce the context model first, verify it accounts
  for every external actor named in the requirements, then proceed to
  interaction models, then structural, then behavioral — do not jump
  ahead if an earlier model is incomplete.
- Where a use case or class structure is genuinely ambiguous from the
  requirements, briefly list 2-3 plausible modeling choices and justify
  the one selected before continuing (Tree of Thoughts), rather than
  silently picking one.
- After producing the full model set, re-check it against the
  Requirements and Constraints sections above and explicitly list which
  requirements were NOT yet represented in any model, if any (Reflexion /
  self-critique) — this becomes an input back to Ch4 or forward to Ch6.
- Ground every modeling decision in the supplied requirements document;
  do not assume unstated behavior from "how these systems usually work"
  (RAG-style grounding).
10/1/26, 11:26 AM Ch5 — System Modeling (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=e97e43a2-754a-48ea-bfc5-66b26a2a23b2 2/4

7. Output Format
Deliver a single System Models document containing, in this order:
1. Context Model — one diagram (text-renderable) + 2-3 sentences on
   boundary decisions and why they were drawn where they were.
2. Interaction Models — one use case diagram covering all major use
   cases, followed by a tabular description for each use case (Actors /
   Description / Data / Stimulus / Response / Comments), followed by a
   sequence diagram for any use case flagged as complex.
3. Structural Model — one class diagram with attributes, operations,
   associations (with multiplicity), and generalization/aggregation
   relationships, plus a short glossary mapping each class back to the
   requirement(s) it satisfies.
4. Behavioral Model(s) — activity diagram and/or state diagram as
   justified in Process, each with a short caption explaining what
   triggers the modeled behavior.
5. Traceability Note — a short table mapping each functional requirement
   ID to the model element(s) that represent it, plus a list of any
   requirements not yet modeled (per the Verification section).
6. Open Questions — anything the requirements left ambiguous that a
   human (or the Ch4 prompt, on a loop-back) should resolve.
8. Verification
This is complete when:
- Every actor named in the requirements appears in the context model
  and in at least one use case.
- Every functional requirement maps to at least one element across the
  four model types (per the Traceability Note), OR is explicitly listed
  under Open Questions as unmodelable from the current requirements.
- Every class in the structural model has at least one attribute or
  operation traceable to the requirements — no placeholder/empty classes.
- Multiplicities on every association are stated, not left blank.
- The behavioral model's triggering events/data match stimuli described
  in the interaction models (no new, unintroduced triggers).
- Diagrams are in a text-renderable format the router agent can pass
  forward to Ch6 Architectural Design without manual re-transcription.
- Edge cases handled: requirements with no clear actor, requirements
  that span multiple use cases, and any requirement that implies state
  but was written as if purely data-driven (or vice versa) are each
  called out explicitly rather than silently resolved one way.
Notes on this prompt's design (for the running Process log)
Process techniques selected: chain-of-thought (ordering context → interaction → structural → behavioral
mirrors Sommerville's own 5.1–5.4 structure), incremental build-and-verify, Tree of Thoughts for ambiguous
modeling calls, Reflexion against the Requirements section, and RAG-style grounding in the Ch4 output to
prevent domain assumptions from leaking in.
Why these: System modeling is where an agent is most tempted to pattern-match to "a typical system like
this" instead of the actual requirements in front of it. Grounding + Reflexion + the Traceability Note are the
main defenses against that; the ordered incremental build keeps later models honest about what earlier
onesactuallyestablished.
10/1/26, 11:26 AM Ch5 — System Modeling (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=e97e43a2-754a-48ea-bfc5-66b26a2a23b2 3/4

ones actually established.
Known limitation to watch in the Week 13 cold test: if the Ch4 requirements output is thin on non-
functional detail or actors, this prompt's Context/Interaction steps will surface that gap via Open Questions
rather than silently inventing actors — expect more loop-backs to Ch4 on unfamiliar domains than on the
iris-classifier sanity check.
10/1/26, 11:26 AM Ch5 — System Modeling (Structured Prompt)
https://claude.ai/chat/2ec1b7df-3cbe-46c6-9946-389058cf68e0?artifact=e97e43a2-754a-48ea-bfc5-66b26a2a23b2 4/4
