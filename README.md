# NL Constraint Solver

Plain-English scheduling problems in, a real schedule out. Type a problem the way you would say it
out loud, and the app either returns a working schedule or tells you exactly which of your
requirements make it impossible.

The answer is not written by a language model. The model only translates English into a structured
set of constraints; the Z3 SMT solver does the reasoning, so every schedule it returns is proven to
satisfy every requirement, and every "impossible" verdict is proven too.

Independent study project for CPSC 406 (Algorithm Analysis) at Chapman University, Summer 2026,
advised by Dr. Jonathan Weinberger. Presented as a poster at Chapman's Student Scholar Symposium on
December 4, 2026.

## Write-up

[Final write-up (PDF, 16 pages)](docs/final-write-up.pdf)

The full report covers where the idea came from, the background research (SAT to SMT, Z3, and prior
work on turning natural language into formal specifications), why the language model was limited to
translation only, how the application was built stage by stage, the results, what I learned, the
limitations, and what I would build next. The two diagrams below are its appendices.

## Demo

[nl-constraint-solver-demo.mp4](nl-constraint-solver-demo.mp4) (44 seconds)

The video walks through the web demo: pick an example or type your own problem, watch the pipeline
run (read, translate, compile to Z3, solve, explain), and see both outcomes. A solvable request
returns a schedule. A contradictory one returns the specific conflicting requirements, quoted back in
the wording that was typed.

## How it works

| Stage | What happens |
| --- | --- |
| Read | The problem is taken as free text, with no required syntax or keywords |
| Translate | A language model converts the text into a structured constraint representation, validated against a strict schema before anything downstream sees it |
| Compile | A deterministic compiler turns each constraint into Z3 SMT assertions, tracking which sentence produced which assertion |
| Solve | Z3 searches for an assignment satisfying every assertion at once |
| Explain | A solvable problem is rendered as a schedule. An unsolvable one is traced through the Z3 unsat core back to the smallest set of user requirements that cannot hold together |

Supported constraint types include availability windows, ordering, day spacing, capacity limits, and
forbidden assignments, plus implicit no-overlap handled by the compiler rather than the model.

## Example

> Book four one-hour meetings with Dana on Tuesday between 1pm and 4pm.

```
No valid solution exists. These requirements conflict:
  - "with Dana on Tuesday between 1pm and 4pm"
  - Meeting 1, Meeting 2, Meeting 3, Meeting 4 need the same people, so no two of them can share a time slot
(Searched Monday–Friday, 8am–10pm.)
```

All five seed problems, with their real output and the structured representation behind the
conflict above, are in [docs/examples.md](docs/examples.md).

## Architecture

UML class diagram of the running system: the interface layer, the translator, the constraint
representation, the compiler, the Z3 solver wrapper, and the reporter that turns results back into
English.

![UML class diagram](docs/uml-class-diagram.png)

Entity relationship diagram of the same data. The application itself persists nothing, so this models
the pipeline's data as if it were stored, which is the data design for a version that remembers its
work.

![ER diagram](docs/er-diagram.png)

## Correctness

The deterministic half of the system is validated by a hand-authored benchmark of 30 problems, 20
solvable and 10 contradictory, spanning six constraint categories. All 30 compile and solve to their
expected result offline, with no network calls. A separate suite of 32 automated tests covers the
representation, compiler, solver, and reporting layers.

The benchmark runs on hand-written representations, so it shows the compiler and solver are correct.
It does not measure how accurately the language model translates English. That evaluation is the
first next step below.

## Limitations and next steps

Every task is exactly one hour, the grid is weekdays only, and every constraint is a hard
requirement. Ambiguous wording such as "before lunch" is resolved silently by the model, which can
produce a schedule that is valid for what Z3 was given but not what the user meant.

Next, in order: score the translator against the 30 benchmark problems, let the model flag
constraints it is unsure about and ask only when the readings would change the answer, add task
durations and soft preferences through MaxSMT, and run a proper solver performance study on larger
generated problems. Section 10 of the write-up covers each of these in detail.

## Stack

Python 3.11, Z3 (z3-solver), OpenAI API for the translation step, pydantic v2 for schema validation,
FastAPI for the demo interface, and a dependency-free HTML, CSS, and JavaScript front end.

## What is in this repo

| File | What it does | State |
| --- | --- | --- |
| `nl-constraint-solver-demo.mp4` | Screen recording of the running application | Complete |
| `docs/final-write-up.pdf` | Final report for the independent study | Complete |
| `docs/examples.md` | The five seed problems with their real output | Complete |
| `docs/uml-class-diagram.png` | UML class diagram of the system | Complete |
| `docs/er-diagram.png` | Entity relationship diagram of the pipeline data | Complete |
| `README.md` | This overview | Complete |

This is a showcase repository. The source lives in a private course repository, so there is nothing
to install or run here. Happy to walk through the code on request.
