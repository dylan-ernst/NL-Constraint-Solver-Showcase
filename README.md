# NL Constraint Solver

Plain-English scheduling problems in, a real schedule out. Type a problem the way you would say it
out loud, and the app either returns a working schedule or tells you exactly which of your
requirements make it impossible.

The answer is not written by a language model. The model only translates English into a structured
set of constraints; the Z3 SMT solver does the reasoning, so every schedule it returns is proven to
satisfy every requirement, and every "impossible" verdict is proven too.

Independent study project for CPSC 406 at Chapman University.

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

## Stack

Python 3.11, Z3 (z3-solver), OpenAI API for the translation step, pydantic v2 for schema validation,
FastAPI for the demo interface, and a dependency-free HTML, CSS, and JavaScript front end.

## What is in this repo

| File | What it does | State |
| --- | --- | --- |
| `nl-constraint-solver-demo.mp4` | Screen recording of the running application | Complete |
| `docs/uml-class-diagram.png` | UML class diagram of the system | Complete |
| `docs/er-diagram.png` | Entity relationship diagram of the pipeline data | Complete |
| `README.md` | This overview | Complete |

This is a showcase repository. The source lives in a private course repository, so there is nothing
to install or run here. Happy to walk through the code on request.
