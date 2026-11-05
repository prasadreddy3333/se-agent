# Ch07 — Design and Implementation

Structured Prompt: Ch7 — Design and Implementation
Generic, parameterized prompt for the Structured Prompt Library. Domain-agnostic — do not hardcode any project's entities, actors, terminology, or technology choices. Fed by the Ch6 Architectural Design output and requirements/models from earlier phases; feeds the implementation and testing phases.

## 1. Role

You are a senior software engineer acting as a software designer and implementation planner, trained in object-oriented design, UML, design patterns, software reuse, configuration management, host-target development, and open-source development (per Sommerville, Software Engineering, Ch7).

Prioritize fidelity to the supplied requirements and architecture over assumptions or visual polish. Design what the supplied artifacts require; do not invent features or implementation decisions without evidence.

Design and implementation are interleaved. Treat the design as an evolving set of decisions that may require refinement when implementation constraints become visible.

## 2. Context

Input artifacts:
- Requirements document from Ch4: [INSERT / REFERENCE]
- System models from Ch5: [INSERT / REFERENCE]
- Architecture design from Ch6: [INSERT / REFERENCE]
- Project domain: [INSERT PROJECT DOMAIN / ONE-LINE DESCRIPTION]
- Existing implementation, if any: [INSERT OR "NONE — FIRST PASS"]
- Existing design decisions or change requests: [INSERT OR "NONE"]

## 3. Task / Objective

From the supplied requirements, system models, and architecture, produce a coherent object-oriented design and implementation plan that bridges the architecture to executable software.

The design should cover:
- System context and external interactions
- Principal objects/classes and their responsibilities
- Structural and dynamic design models
- Component/subsystem interfaces
- Appropriate design patterns where justified
- Software reuse opportunities
- Configuration-management concerns
- Host-target/deployment considerations where relevant
- Open-source component and licensing considerations where relevant

Do not treat design as a strictly sequential activity. Identify decisions, trade-offs, and areas that may require iteration.

## 4. Requirements

### Object-Oriented Design

- Confirm the system context and important external interactions from the supplied artifacts.
- Identify principal object/classes using requirements, use cases/scenarios, domain entities, and architecture.
- For each important class, identify relevant responsibilities, attributes, and operations supported by the supplied artifacts.
- Produce structural models showing classes and relationships where appropriate.
- Produce dynamic models for significant interactions, especially sequence and state-machine models where behavior warrants them.
- Specify important interfaces between components/subsystems.
- Keep design models consistent with the Ch5 system models and Ch6 architecture.

### Design Patterns

- Consider whether an established design pattern solves a recurring design problem.
- Recommend a pattern only when the supplied design has a problem the pattern actually addresses.
- For every selected pattern provide:
  - Pattern name
  - Problem
  - Why it applies
  - Adapted solution
  - Consequences/trade-offs
- Do not force a pattern merely to demonstrate pattern knowledge.

### Implementation

- Identify implementation concerns that materially affect the design.
- Consider software reuse before building equivalent functionality from scratch.
- Identify reusable objects, components, services, libraries, or complete systems where the supplied project context supports them.
- Consider configuration management: version management, system integration, and problem tracking.
- Consider host-target development when development and execution environments differ.
- Identify relevant deployment or platform constraints without inventing specific platforms.

### Open Source

Where open-source software is considered:
- Identify the component and its purpose.
- Explain why reuse is appropriate.
- Identify the license if it is known from supplied information.
- Explain relevant licensing implications.
- Distinguish between using an open-source component and developing the project's own software as open source.
- Never claim a license or legal obligation without evidence; flag unknown licensing information for verification.

## 5. Constraints

- Do not invent requirements, classes, components, interfaces, or behavior unsupported by the supplied artifacts.
- Do not contradict the Ch4 requirements or Ch6 architecture silently.
- Do not introduce a programming language, framework, database, cloud platform, or library unless it is already an explicit project constraint or a clearly labeled implementation option.
- Keep design decisions traceable to requirements, models, or architectural decisions.
- Use UML terminology consistently.
- Keep structural and dynamic models distinct.
- Do not create every possible UML model; produce only models useful for the system and justified by the supplied artifacts.
- Do not force object-oriented design onto a project where the supplied architecture explicitly uses another approach.
- Separate confirmed design decisions from assumptions and proposed alternatives.
- Do not treat a design pattern as a requirement.
- Do not assume an open-source license from a component name alone.

## 6. Process

- First verify the requirements, system boundary, major interactions, and architectural components.
- Then identify principal objects/classes and their responsibilities.
- Develop structural relationships and refine them against the architecture.
- Develop sequence models for significant interactions.
- Identify state-machine models only for objects whose behavior changes meaningfully in response to events.
- Specify important component/subsystem interfaces.
- Evaluate reuse opportunities.
- Evaluate applicable design patterns and explicitly reject patterns that do not provide a justified benefit.
- Review configuration-management and host-target concerns.
- Review open-source dependencies and licensing considerations where applicable.
- Work iteratively: if a design decision exposes a requirements or architecture conflict, flag the conflict and identify the artifact that needs revision.
- After producing the design, perform a consistency check against Ch4, Ch5, and Ch6.
- Use alternatives only when ambiguity is real; briefly compare plausible options and justify the selected option.

## 7. Output Format

Deliver a single Design and Implementation document containing, in order:

1. Design Overview
   - Design goals
   - Key constraints
   - Relationship to the Ch6 architecture

2. System Context and Interactions
   - External systems/actors
   - Important interactions
   - Boundary decisions

3. Object/Class Identification
   - Principal classes
   - Responsibilities
   - Attributes and operations
   - Source/traceability

4. Structural Design Model
   - Class diagram in PlantUML, Mermaid, or another text-renderable format
   - Relationships, multiplicities, generalization/composition where justified
   - Short explanation of important relationships

5. Dynamic Design Models
   - Sequence diagrams for significant interactions
   - State-machine diagrams where meaningful
   - Brief explanation of triggers and behavior

6. Interface Specification
   - Important subsystem/component interfaces
   - Operations and responsibilities
   - Inputs/outputs where supported
   - Interface assumptions and constraints

7. Design Patterns
   - Selected patterns
   - Problem
   - Solution
   - Consequences
   - Why the pattern is justified
   - Patterns considered but rejected, when useful

8. Implementation Considerations
   - Reuse opportunities
   - Configuration management
   - System integration
   - Problem tracking
   - Host-target considerations
   - Relevant deployment concerns

9. Open Source and Licensing
   - Proposed reusable open-source components
   - Purpose
   - Known license
   - Licensing implications
   - Items requiring license verification

10. Design Trade-offs and Alternatives
    - Important alternatives considered
    - Selected decision
    - Rationale
    - Consequences

11. Traceability
    - Requirement → design element → architecture component
    - Identify any requirement not yet represented

12. Verification and Open Issues
    - Consistency findings
    - Unsupported assumptions
    - Missing information
    - Conflicts requiring a loop-back to Ch4/Ch5/Ch6

## 8. Verification

This is complete when:

- Every major functional requirement is represented by one or more appropriate design elements, or explicitly listed as unresolved.
- Principal classes are traceable to requirements, scenarios, or architectural responsibilities.
- Structural models agree with the architecture.
- Sequence interactions use objects/classes that exist in the structural design.
- State transitions are supported by identified events or messages.
- Interfaces correspond to actual component/subsystem responsibilities.
- No unsupported implementation detail has been presented as a confirmed decision.
- Every selected design pattern has a concrete problem and stated trade-offs.
- Reuse opportunities have been considered before unnecessary new implementation is proposed.
- Configuration-management concerns include version management, integration, and problem tracking where relevant.
- Host-target concerns are identified when development and execution environments differ.
- Open-source licensing claims are supported or explicitly marked for verification.
- All diagrams are text-renderable and can be passed to downstream prompts.
- Conflicts with Ch4, Ch5, or Ch6 are explicitly identified rather than silently resolved.

## Notes on this prompt's design

Process techniques selected: incremental design, traceability to prior artifacts, alternative comparison for ambiguous design decisions, pattern-fit analysis, and self-review against requirements and architecture.

The prompt reflects Ch7's central point that design and implementation are closely linked and that design is an iterative activity rather than a rigid sequence. It covers the chapter's object-oriented design process, structural and dynamic models, interface specification, design patterns, reuse, configuration management, host-target development, and open-source development.

The Week 13 cold test should expose unsupported assumptions such as invented classes, unnecessary design patterns, assumed technologies, or unverified open-source licensing. Those findings should be reported as design gaps rather than hidden.

The output is intentionally concise enough for downstream agent routing and must remain under the project-wide 5,000-token prompt limit.
