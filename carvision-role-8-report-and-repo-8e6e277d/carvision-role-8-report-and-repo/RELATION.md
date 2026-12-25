# How this part relates to the other seven

## Where it sits

```
role 1 (data, split, lead)   role 2 (transforms)   role 3 (price)   role 4 (brand)
        └──────────────────────────┬──────────────────────┴───────────────┘
                                   ▼
                        role 5 (settings) → role 6 (numbers) → role 7 (demo)
                                   │
                                   ▼
                        [ THIS REPOSITORY ]
                        the report and the repository
```

Role 8 is downstream of everything and upstream of nothing. It adds no model, no
metric and no code path; it arranges what the other seven produced into something
an examiner can read and run.

## What it depends on

| From | What |
|---|---|
| role 1 | the eight-role table, the split counts, the data provenance statement |
| role 2 | the preprocessing and augmentation description |
| role 3 | both price checkpoints' fields: 72,039 / 481,479 parameters, 20.1026 % / 20.7558 % |
| role 4 | the brand classifier: 4,030,606 parameters, best epoch 19, 80.9 % test |
| role 5 | the settings table and the admission that no sweep exists |
| role 6 | every result in `results/`, the confusion matrix, the error analysis |
| role 7 | the endpoint contract and the demo instructions |

## What depends on it

Nothing in code. The other roles depend on this one for the submission to be
coherent: one document set, one repository layout, one statement of what is
missing.

## Boundaries

- **With role 6.** They own the numbers; you own the prose. If a sentence rounds a
  figure, it says so, and it never averages validation with test.
- **With role 5.** They own the admission that no sweep was run. You must not
  soften it into "settings were tuned", which would be false.
- **With role 7.** They own the running system. If the launcher does not start a
  server, the report says so — the report follows the code, not the other way
  round.
- **With role 1.** The lead owns the plan and the names. You publish what exists;
  you do not invent a contributor or a deadline that was not there.

## The rule this role exists to enforce

**Publish what exists, name what does not.** Every gap in this project already has
a document that states it: the missing licence, the missing test metrics, the
missing 8,669 photographs, the missing sweep, the label table the checkpoints were
trained on. A report that quietly omits one of them is worse than a report that
lists all five, because the examiner will find it and the team will have no answer.
