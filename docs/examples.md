# Example runs

These are the five seed problems the project was built around, one for each kind of constraint plus
one that cannot be solved. Each shows the English input exactly as written and the output the
application printed for it. The output is copied verbatim from the command line, run offline against
the hand-written constraint representation for each problem, so no language model was involved in
producing these answers.

The scheduling window is Monday through Friday, 8am to 10pm, in one-hour slots.

## 1. Availability

**Input**

> Sarah can only meet mornings, Jake is out Tuesday, and the team needs two one-hour meetings this week.

**Output**

```
Solution found.

Schedule:
  - Meeting 2: Monday 9am–10am (with Sarah, Jake)
  - Meeting 1: Wednesday 8am–9am (with Sarah, Jake)

(solved in 0.007s)
```

## 2. Day spacing

**Input**

> I want three 1-hour study blocks this week, none on Friday, and never two on the same day.

**Output**

```
Solution found.

Schedule:
  - Study block 3: Tuesday 10am–11am (with me)
  - Study block 1: Wednesday 8am–9am (with me)
  - Study block 2: Thursday 9am–10am (with me)

(solved in 0.002s)
```

## 3. Ordering

**Input**

> The design review must happen before the demo, the demo has to be done by Thursday, and Priya (needed for both) is out Monday.

**Output**

```
Solution found.

Schedule:
  - Design review: Tuesday 8am–9am (with Priya)
  - Demo: Tuesday 9am–10am (with Priya)

(solved in 0.001s)
```

Z3 returns a valid schedule, not an optimized one, which is why the two land back to back.

## 4. Capacity and forbidden assignment

**Input**

> Split these six chores between Alice, Bob, and Carol: dishes, laundry, yard work, trash, vacuuming, and bathrooms. Nobody gets more than two, and Alice can't do the yard work.

**Output**

```
Solution found.

Assignments:
  - Alice: Dishes, Vacuuming
  - Bob: Laundry, Bathrooms
  - Carol: Yard work, Trash

(solved in 0.001s)
```

## 5. A conflict

**Input**

> Book four one-hour meetings with Dana on Tuesday between 1pm and 4pm.

There are only three one-hour slots between 1pm and 4pm, so four meetings cannot fit.

**Output**

```
No valid solution exists. These requirements conflict:
  - "with Dana on Tuesday between 1pm and 4pm"
  - Meeting 1, Meeting 2, Meeting 3, Meeting 4 need the same people, so no two of them can share a time slot
(Searched Monday–Friday, 8am–10pm.)

(solved in 0.001s)
```

The first line is the user's own wording, recovered from the Z3 unsat core. The second is the
no-overlap rule the compiler adds on its own, since nobody types "Dana cannot be in two meetings at
once."

### The representation behind it

This is the structured form the language model is asked to produce for problem 5. Every constraint
carries the phrase it came from in `source_text`, which is how the conflict above gets quoted back in
the user's words.

```json
{
  "people": ["Dana"],
  "tasks": [
    {"id": "meeting_1", "name": "Meeting 1", "attendees": ["Dana"], "needs_slot": true, "needs_assignee": false},
    {"id": "meeting_2", "name": "Meeting 2", "attendees": ["Dana"], "needs_slot": true, "needs_assignee": false},
    {"id": "meeting_3", "name": "Meeting 3", "attendees": ["Dana"], "needs_slot": true, "needs_assignee": false},
    {"id": "meeting_4", "name": "Meeting 4", "attendees": ["Dana"], "needs_slot": true, "needs_assignee": false}
  ],
  "horizon": {"days": ["Mon", "Tue", "Wed", "Thu", "Fri"], "hour_min": 8, "hour_max": 22},
  "constraints": [
    {"id": "c1", "type": "availability", "source_text": "with Dana on Tuesday between 1pm and 4pm",
     "subject_type": "person", "subject": "Dana", "mode": "allow", "days": ["Tue"], "hour_min": 13, "hour_max": 16}
  ]
}
```

Notice there is no no-overlap constraint in the list. The compiler generates it from the shared
attendee, so the model never has to remember it.
