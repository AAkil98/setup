---
name: architecting
description: "Architecting charter for every project: heuristics, gates and artifacts. Use when starting or scoping a project, writing or changing its spec, designing components or interfaces, planning or closing a milestone, or reviewing work against its architecture."
---

# Architecting charter

This is how we architect projects. The approach is heuristic, after Maier and
Rechtin (*The Art of Systems Architecting*). In that view, architecting is
judgment guided by experience distilled into rules of thumb. It centers on the
client's purpose, and it ends by certifying that the built system serves that
purpose. The heuristics below are paraphrased and adapted.

## Roles

- **Client and lead architect:** the person. They own the purpose, priorities,
  questions of value, and acceptance.
- **Agent:** helps the architect (drafts, models, checks, reviews) and builds
  to the spec. It proposes; the person decides.

## Heuristics

1. **The client defines success.** The purpose and acceptance criteria belong
   to the client; everything else serves them.
2. **Question the problem statement.** The first way a problem is stated is
   rarely the best. Restate it, with its success criteria, before solving it.
3. **The greatest leverage is at the interfaces.** Specify interfaces as
   versioned contracts, and test them before the components behind them.
4. **Partition for independence.** Choose components where most of the
   complexity stays inside and little crosses the boundary. Group code by
   function.
5. **Simplify.** Every component, tool and document must earn its place by
   catching a real kind of mistake.
6. **Keep options open while that's cheap.** Make one concrete choice, name its
   fallback, and state what would trigger a switch.
7. **Do the hard parts first.** Test the riskiest assumption first, with the
   smallest experiment that settles it.
8. **The acceptance criteria decide what gets built.** Write the pass criteria
   before building. Every requirement names how it will be verified, so the
   system is designed to be tested.
9. **Get an independent review.** Before each gate, someone with fresh eyes
   checks the work against the spec and these heuristics. That can be a person
   or an agent that only reads.

## Gates

Work moves step by step from purpose to concept to design to code. Along the
way it passes four kinds of gates:

| Gate | Passes when | Produces |
|---|---|---|
| Purpose | the stakeholders, their concerns, the purpose and the success criteria are agreed | the spec's purpose and scope |
| Architecture | the following are agreed: the context, which component does which job, what runs on which machine, the interfaces, and how each requirement will be verified | an agreed version of the spec (a git tag), and the interface specs |
| Milestone (each) | its pass criteria pass, the spec is updated, and the risks are re-rated | a working slice, decision records |
| Certification | the acceptance tests pass and the client accepts | a release |

After the architecture gate, the agreed spec changes only through a decision
record that the client approves.

## Artifacts

| Artifact | Where | Catches |
|---|---|---|
| Spec: purpose, requirements with IDs and verification methods, roadmap, risks | `docs/spec/` | vague scope, requirements that can't be tested |
| Architecture views: context, which component does which job, what runs where | in the spec, as diagrams | missing interfaces, jobs no component owns |
| Interface specs, versioned | `docs/interfaces/`, or generated from schemas | components drifting apart |
| Decision records | `docs/decisions/` | lost rationale, decisions reopened |
| Traceability, generated: requirement → verification → test | the spec checker's report | requirements without tests, tests without requirements |
| Lessons and heuristics | the knowledge base | repeating a mistake in the next project |

## The kit

- **Skills shared across projects**, each with its own templates and scripts,
  go in this repo's `claude/skills/`. This charter is one of them.
- **Skills for a single project** go in `<repo>/.claude/skills/`.
- **Lessons and recipes**, such as the spec template and its checker, go in
  `~/code/knowledge-base`. A lesson that keeps recurring becomes a heuristic
  here.
- **Skills still to build**, each one only when it's first needed:
  - incremental spec writing;
  - decision records;
  - spec and traceability checks;
  - architecture review;
  - milestone gates (vertical-slice delivery);
  - new-project scaffolding.
