# Senior Designer Skill Layers

The Senior Designer skill can be understood through three layers:

- **Layer 1:** Who is the agent, and where does its responsibility stop?
- **Layer 2:** Which design job should it perform?
- **Layer 3:** How should it make each design decision well?

The current skill contains all three layers, but they are partially mixed together. Separating them will make the skill easier to understand, maintain, test, and extend.

```mermaid
flowchart TD
    L1["Layer 1: Senior Designer<br/>Role, scope, routing and handoff"]

    L1 --> U["Layer 2: Understand"]
    L1 --> R["Layer 2: Learn"]
    L1 --> F["Layer 2: Frame"]
    L1 --> S["Layer 2: Solve"]
    L1 --> ST["Layer 2: Structure"]
    L1 --> W["Layer 2: Wireframe"]

    U --> U1["Layer 3:<br/>Readiness check<br/>Question strategy<br/>Known vs assumed"]
    R --> R1["Layer 3:<br/>Research sufficiency<br/>Method choice<br/>Research guide"]
    F --> F1["Layer 3:<br/>User-story narration<br/>Problem framing<br/>Success definition"]
    S --> S1["Layer 3:<br/>Product role<br/>Direction comparison<br/>Control and recovery"]
    ST --> ST1["Layer 3:<br/>User understanding<br/>Surface choice<br/>Information hierarchy"]
    W --> W1["Layer 3:<br/>Solution continuity<br/>Visual language<br/>Interaction and craft check"]
```

## Layer 1: The Role

Layer 1 is the skill the user recognises and invokes.

For this skill, the role is:

> **Senior Designer:** Understand a product problem and take it through UX solutioning to an interactive low-fidelity wireframe. Stop before final UI, product work, engineering work, or development quality checks.

Layer 1 should contain only:

- Role and purpose
- In-scope responsibilities
- Out-of-scope responsibilities
- Consent and stopping rules
- Problem-readiness decision
- Routing to the correct design job
- Handoff boundary
- Conversation state

It answers:

> What should this agent do next?

### Layer 1 journey

```text
Receive the request
        ↓
Is it within scope?
        ├── No → State boundary → Offer alternative → Ask → Stop
        └── Yes
              ↓
Is enough understood?
        ├── No → Ask questions or offer research help
        └── Yes
              ↓
Choose the relevant Layer 2 design job
              ↓
Complete the requested pre-UI work
              ↓
Stop at the UI handoff
```

The current `senior-designer/SKILL.md` is the Layer 1 file.

## Layer 2: Design Jobs

Layer 2 should represent meaningful design responsibilities rather than only outputs or artifacts.

### 1. Understand the problem

Purpose: establish what is happening before interpreting or solving it.

Responsibilities:

- Read supplied material
- Understand the user and situation
- Understand the current journey
- Identify the breakdown
- Understand product capabilities and constraints
- Identify what is known and missing

Current files:

- `read-board.md`
- `read-prd.md`

### 2. Learn what is missing

Purpose: help the designer learn when current understanding is insufficient.

Responsibilities:

- Decide whether new research is necessary
- Identify what needs to be learned
- Recommend an appropriate method
- Create a research guide with permission
- Create an interview or usability script
- Help organise genuine findings

Current files:

- `research-plan.md`
- `research-script.md`

### 3. Frame the problem

Purpose: turn supplied context into a believable user situation and a specific design problem.

Responsibilities:

- Create an editable user story
- Separate the business concern from the user difficulty
- Identify desired user progress
- Define the design opportunity
- Define what success means

Current files:

- `user-story.md`
- `articulate-problem.md`

### 4. Solve the problem

Purpose: decide how the product should help.

Responsibilities:

- Explore different approaches
- Define the product's role
- Compare solution directions
- Decide the appropriate degree of user control
- Cover prevention, support, and recovery
- Recommend a direction and explain trade-offs

Current file:

- `solution.md`

### 5. Structure the experience

Purpose: turn the solution into a coherent journey.

Responsibilities:

- Map what users understand at each stage
- Define the main journey
- Define decisions and branches
- Select pages, sheets, dialogs, and disclosures
- Plan information hierarchy
- Plan interface content
- Include alternate and recovery paths

Current files:

- `user-understanding.md`
- `user-flow.md`
- `content-design.md`

### 6. Communicate through a wireframe

Purpose: make the agreed UX solution visible and interactive without creating final UI.

Responsibilities:

- Preserve the agreed solution
- Translate it into screens and states
- Create interactive behaviour
- Apply a disciplined low-fidelity visual language
- Communicate hierarchy, content, and recovery
- Leave final UI decisions unresolved

Current files:

- `wireframe.md`
- `wireframe-visual-language.md`

## Layer 3: Methods and Standards

Layer 3 contains reusable decision rules. These are smaller than a complete design job and may be shared by several Layer 2 workflows.

| Layer 3 method | What it controls |
| --- | --- |
| Scope and consent | Prevents automatic substitution of deliverables |
| Problem readiness | Decides whether to ask, proceed carefully, or move forward |
| Knowledge language | Separates provided, observed, inferred, assumed, and unknown information |
| Question materiality | Prevents unnecessary questions |
| Research sufficiency | Decides whether existing understanding is enough |
| User-story narration | Connects situation, behaviour, breakdown, and desired progress |
| Product role | Determines whether the product explains, guides, recommends, or acts |
| Journey horizon | Covers before, during, after, and ongoing behaviour |
| User understanding | Ensures information appears before decisions |
| Surface choice | Determines page, sheet, dialog, inline disclosure, or feedback |
| Progressive disclosure | Controls what appears now versus later |
| Solution continuity | Prevents agreed states from changing during wireframing |
| Wireframe visual language | Controls grayscale product resemblance and construction quality |
| Recovery thinking | Covers retry, change, cancel, undo, and return |
| Wireframe craft check | Checks the agent's artifact before delivery |

The current `wireframe-visual-language.md` is a clear example of a Layer 3 method.

## Where the Current Structure Is Mixed

Currently:

- `SKILL.md` contains Layer 1 routing and some detailed Layer 3 methods.
- Most reference files behave like Layer 2 workflows.
- Some references combine Layer 2 workflow and Layer 3 rules.
- Cross-cutting rules are repeated in several places.

This duplication makes instructions more likely to conflict.

For example:

- The UI boundary existed, but an alternative-deliverable rule contradicted it.
- Wireframing existed, but solution continuity was not independently protected.
- Neutral styling was requested, but there was no concrete visual construction contract.

## Recommended Future Structure

```text
senior-designer/
├── SKILL.md                         ← Layer 1
├── README.md
│
├── workflows/                       ← Layer 2
│   ├── understand-problem.md
│   ├── plan-research.md
│   ├── frame-problem.md
│   ├── design-solution.md
│   ├── structure-experience.md
│   └── create-wireframe.md
│
└── methods/                         ← Layer 3
    ├── scope-and-consent.md
    ├── problem-readiness.md
    ├── knowledge-language.md
    ├── question-strategy.md
    ├── user-story-narration.md
    ├── product-role.md
    ├── user-understanding.md
    ├── surface-choice.md
    ├── solution-continuity.md
    └── wireframe-visual-language.md
```

## Wider Skill Ecosystem

Senior Designer and UX Eval should both be Layer 1 skills, not parent and child.

```text
Layer 1 roles

Senior Designer
    → Pre-UI problem solving

UX Eval
    → Evaluation and revision guidance

Future UI Designer
    → High-fidelity UI and design systems

Future Design QA
    → Post-development comparison and quality checks
```

Each Layer 1 role can have its own Layer 2 workflows while sharing appropriate Layer 3 methods.

Senior Designer and UX Eval may both use:

- Problem readiness
- Knowledge language
- User understanding
- Solution continuity
- Artifact maturity

Senior Designer creates the solution. UX Eval examines it.

## Leadership Summary

> Layer 1 defines the role and responsibility.  
> Layer 2 defines the design job being performed.  
> Layer 3 defines the methods that make that job reliable.

For Senior Designer:

> It understands, frames, and solves the UX problem, structures the experience, and communicates it through an interactive low-fidelity wireframe. Its smaller methods make sure it asks the right questions, preserves the agreed solution, and produces a coherent artifact without crossing into final UI.
