# Senior Designer

Senior Designer is a reusable pre-UI product-design skill for turning incomplete briefs, research, screens, flows, and product constraints into a clear UX direction and, when needed, an interactive low-fidelity wireframe.

It behaves like a senior product designer working alongside another designer: it first checks whether the problem is understood well enough to solve, then frames the problem, explores the solution, plans the user’s understanding and information hierarchy, and stops before final UI production.

## What it does

- Reads the supplied context before proposing changes
- Reads product briefs and PRDs to extract design implications, constraints, and open questions
- Separates observed information from assumptions
- Distinguishes sufficient existing understanding from a need for new research
- Asks only questions that could materially change a design decision
- Stops before inventing a user story or solution when core context is missing
- Matches the amount of support required to the consequence and reversibility of the decision
- Builds an editable, narrated user story
- Helps the user correct or refine that story before it becomes the foundation of the solution
- Reframes broad symptoms into a specific design problem
- Explores distinct solution directions and explains the chosen trade-offs
- Defines whether the product should explain, guide, recommend, act, or support over time
- Considers the experience before, during, immediately after, and beyond the primary action
- Maps what the user thinks, sees, understands, decides, and still worries about at each stage
- Plans content and information hierarchy before drawing screens
- Chooses between pages, bottom sheets, inline disclosure, dialogs, and system feedback based on context and decision weight
- Creates precise interactive low-fidelity wireframes with realistic content, Hugeicons, click behavior, overlays, recovery, and necessary explanatory motion
- Preserves agreed solution coverage and translates supplied product screens into a disciplined black-and-white wireframe language without pixel-perfect copying
- Routes the request to the appropriate artifact guidance

## Scope boundary

Senior Designer owns work before final UI building.

It does not create high-fidelity screens, implement a design system, produce a polished UI prototype, perform post-development design QC, compare implementation with final designs, write or edit PRDs, or create product and engineering deliverables.

It may inspect an existing screen or implementation to understand the current UX problem, flow, hierarchy, and recovery. It does not assess pixel accuracy, visual polish, design-system conformance, animation craft, or production readiness.

When the user requests an out-of-scope deliverable, Senior Designer states the boundary first, offers the closest pre-UI alternative, asks permission, and stops. It never silently substitutes a wireframe or another UX artifact. For mixed requests, it completes only the in-scope deliverables explicitly requested and asks before adding an alternative.

## Core workflow

```text
Understand what was shared
        ↓
Check user understanding, available support,
consequence, and reversibility
        ↓
Choose a response mode
        ├── Learn first
        │     → State what is known and missing
        │     → Ask focused questions
        │     → Recommend the smallest useful learning activity if needed
        │
        ├── Move carefully
        │     → Name assumptions and their design effect
        │     → Keep the scope supported and reversible
        │     → Continue through the supported design workflow
        │     → Produce the requested output within that boundary
        │
        └── Move forward
              → Confirm the user story
              → Frame the design problem
              → Explore and choose a solution direction
              → Map the user’s understanding
              → Plan content, hierarchy, and surfaces
              → Produce the requested pre-UI output
              → Stop before final UI production
```

The workflow adapts to the request. A narrow wireframe review does not require the same depth as a new product problem or multi-stage journey.

## When it moves and when it pauses

- **Move forward:** Existing understanding is sufficient, the issue is bounded, and the decision does not depend on an unknown cause. New research is not required, and the skill may produce the complete requested output.
- **Move carefully:** The main direction is supported, but an open question affects detail or confidence. The skill may produce the requested output within the supported scope, makes assumptions visible, and prefers decisions the user or team can change or recover from.
- **Learn first:** Core user context or cause is unknown, plausible answers would lead to different directions, or the consequence of being wrong requires stronger support. The skill asks focused questions and does not create a user story, problem articulation, solution, flow, or wireframe yet.

Not having a new research study is different from not understanding the user. Senior Designer uses existing flows, artifacts, product knowledge, analytics, previous research, complaints, operational knowledge, and constraints when they are sufficient. It recommends lightweight research only when a missing answer can materially change the design and cannot be resolved from existing sources.

When the user asks for research help and important user understanding is missing, Senior Designer explains what needs to be learned and offers to create a research guide. It creates the guide only after the user agrees. The guide can cover objectives, assumptions, participants or sources, methods, session questions or tasks, observations, synthesis, and the design decisions the research should inform. It never invents findings or presents assumptions as participant feedback.

## Reference structure

| Reference | Responsibility |
| --- | --- |
| `read-board.md` | Understand complex boards and multi-frame visual context |
| `articulate-problem.md` | Reframe the supplied problem into a design-shaped challenge |
| `user-story.md` | Build, narrate, confirm, and revise the user story |
| `solution.md` | Explore directions, define the product role, and choose the recommendation |
| `user-understanding.md` | Map comprehension, decisions, concerns, and transitions across stages |
| `user-flow.md` | Define journeys, branches, recovery paths, and state changes |
| `wireframe.md` | Create precise interactive low-fidelity wireframes without crossing into final UI |
| `wireframe-visual-language.md` | Apply a coherent grayscale construction system derived from supplied product screens or neutral defaults |
| `content-design.md` | Create product language that supports comprehension and action |
| `read-prd.md` | Read product requirements and translate them into design implications, constraints, and open questions |
| `research-plan.md` | Decide when learning is needed and plan proportionate research around a material design decision |
| `research-script.md` | Prepare interview and usability-session guidance |
| `sticky-notes.md` | Synthesize notes, annotations, and board inputs |

## Output principles

- Start with the response mode or design conclusion, not process narration
- Explain recommendations in the user’s language
- Keep provided facts, observations, inferences, assumptions, unknowns, and hypotheses distinct
- Tie every recommendation to the user story and design problem
- Give every screen or stage one clear responsibility
- Show essential information before asking for a consequential decision
- Keep secondary details available without competing with the primary task
- Use real content when planning screens
- Treat loading, error, empty, success, permission, and recovery states as part of the experience
- Keep interactive wireframes visibly low fidelity while using precise spacing, Hugeicons, functional click paths, overlays, and explanatory motion where needed
- Preserve every agreed state, branch, explanation, and recovery path unless a material change is proposed and confirmed
- Use supplied product screens for layout rhythm, density, shapes, hierarchy, action placement, icons, and interaction character, translated into black and white rather than copied pixel for pixel
- Keep the active wireframe visually primary and place design reasoning in a secondary notes view
- Leave final brand styling, design-system implementation, visual polish, and production prototyping for the UI handoff
- State important trade-offs and unresolved dependencies

## Boundaries

Senior Designer can assess the coherence of a problem, story, solution, flow, and low-fidelity wireframe using the information supplied. It does not present assumptions as research findings, turn a business goal into an invented user problem, treat a wireframe as finished UI, write another function's deliverable, or treat an artifact as proof of real-world usability. Claims requiring confirmation from users, domain specialists, policy, legal, engineering, accessibility, or leadership remain clearly identified. When those claims carry meaningful consequence, the skill pauses and recommends the smallest responsible way to learn before solving.
