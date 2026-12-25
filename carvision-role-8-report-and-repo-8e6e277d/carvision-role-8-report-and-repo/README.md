# CarVision — Role 8: Technical Report and Code Repository

إعداد التقرير الفني ومستودع الكود.

This is the submission role: the documents an examiner reads and the repository
they open. Everything here is evidence produced by the other seven roles, arranged
so that a reader can check any claim without asking anyone.

---

## ملخص سريع

- شغلك: التقرير + المستودع. مش بتدرّب ولا بتقيّم — بتوثّق وبتظبط الشكل النهائي.
- المستودع ده هو **المشروع الكامل**: `src/` و`frontend/` و`legacy/` و`scripts/` و`docs/` و`reports/` — ناقص بس الصور والـcheckpoints.
- الملفات اللي معاك: `PROJECT_README.md` و`docs/` (4 مستندات، منهم ARCHITECTURE بـ20 قسم و11 رسمة) و`reports/` (3 تقارير).
- اللي المستودع **مش** فيه عن قصد: الصور (400 ميجا) والـcheckpoints (18 ميجا) — والـ`.gitignore` بيمنعهم.
- لازم تقول صريح: مفيش `LICENSE`، ومفيش test MAE/MAPE للسعر، والـ8,669 صورة مش موجودة، والـcheckpoint اتدرب على جدول مش موجود في الأركايف.
- في حاجة اتصلّحت هنا: رقم "176 model" (الصح 191). وأمر تشغيل التطبيق `python src/app.py` بقى شغال فعلاً بعد ما اتضاف بلوك `__main__` في `app.py` — متحقق منه على سيرفر حقيقي.

---

## 1. Who owns this part

| Owns | Does not own |
|---|---|
| the technical report and its structure | the models, the training, the metrics (roles 3–6) |
| the complete project tree: what is committed, how it is laid out, how it is published | the code itself (roles 2–7 own its parts; this repository only collects them) |
| the install check and the documented way to run everything | any number that does not already exist in `results/` |
| the honest statement of what is missing | the decision to change a model or a result |

The rule that makes this role safe: **you publish what exists and you name what
does not.** You never fill a gap to make a section look complete.

## 2. What is in this repository

| File | What it is |
|---|---|
| `README.md` | this document |
| `RELATION.md` | how the report and the repository collect the other seven roles |
| `src/` | the complete code tree: `app.py`, `core/`, `training/`, `evaluation/` — every module the project runs |
| `frontend/index.html` | the interface |
| `legacy/` | superseded code, the earlier from-scratch brand CNN, and the nine diagnostic scripts, kept as provenance |
| `run_app.sh`, `run_app.bat` | launchers |
| `PUSH.md` | how to publish this repository |
| `PROJECT_README.md` | the full project README: overview, models, datasets, stack, structure, setup, usage, performance, API, limitations, contributors, licence |
| `docs/ARCHITECTURE.md` | 20 sections, 11 diagrams: components, pipelines, both models, data flow, trade-offs |
| `docs/PIPELINE.md` | one car from photo to price, with the real tensor shapes |
| `docs/FILES.md` | every file, function, library, input and output |
| `docs/DATASET.md` | the dataset reference and the full per-brand split table |
| `reports/TESTS.md` | 9 checks run and passed, and the 4 things deliberately not run |
| `reports/CODE_CHANGES.md` | every code change made during cleanup, and why |
| `reports/DELETED_FILES.md` | what was deleted and what was kept instead |
| `requirements.txt` | pinned dependencies |
| `scripts/verify_install.py` | the four-point install check |
| `scripts/restore_images.py` | rebuilds the image tree from the original archive |

## 3. The report: what goes where, and the evidence behind it

| Report section | Content | Evidence to cite |
|---|---|---|
| problem and motivation | used-car pricing in Egypt is memory and negotiation | project README §1 |
| data | 3,902 images / 893 cars / 18 brands; 8,669 price rows / 896 listings | `docs/DATASET.md`, the split CSVs |
| split rule | by `listing_id`, zero overlap, 714 / 90 / 89 cars | role 1's verification script |
| preprocessing | `clean()`, transforms, augmentation, ImageNet normalisation | role 2's repository |
| models | EfficientNet-B0 (4,030,606 parameters) and `CarPriceNet` (481,479 / 72,039) | `docs/ARCHITECTURE.md` §8–§10 |
| training | two-stage fine-tuning, settings, early stopping | role 5's `HYPERPARAMETERS.md` |
| results | 74.44 % validation car accuracy, macro F1 0.6984, 80.9 % test (72/89) | `results/*.csv` |
| price results | validation MAPE 20.7558 % and 20.1026 %; no test metrics exist | the two checkpoints |
| error analysis | 17 errors in 15 cells; the two repeated confusions | role 6's `ERROR_ANALYSIS.md` |
| system | four endpoints, one page, byte-identical responses | `reports/TESTS.md`, `docs/PIPELINE.md` |
| limitations | the list in section 4 below | every role's limitations section |
| contributions | eight roles, eight placeholder names | role 1's role table |

Two rules for the prose:

1. **Never mix validation and test.** The brand model has both; the price model has
   validation only. A sentence that averages them is a factual error.
2. **Round honestly.** "74.44 %" is the recorded value; "about 74 %" is acceptable;
   "75 %" is not, and "over 80 % accuracy" without saying *on 89 cars* is
   misleading.

## 4. The limitations the report must state

1. **No `LICENSE` file.** No open-source licence is declared. Default copyright
   applies, and the collected data is not offered for redistribution.
2. **Third-party content.** Images, listing text and prices come from online
   listings, not from the authors. `source_url` is retained per row.
3. **The price model cannot be retrained or re-evaluated** from the archive: the
   8,669 photographs are absent, and the label table shipped is a reconstruction
   covering 18 brands while the checkpoints carry a 57-brand vocabulary.
4. **No test MAE or MAPE for the price model.** Printed by the original run, saved
   nowhere.
5. **The image did not improve the price prediction** (20.76 % against 20.10 %).
6. **Overfitting at image level**: 99.28 % training against 63.22 % validation.
7. **89 test cars, 24 of them Mercedes.**
8. **`error_pct` is a constant**, the checkpoint's validation MAPE.
9. **No hyper-parameter sweep exists.** Role 5's `SWEEP_PLAN.md` is a plan.
10. **The shipped launcher does not start a server** (role 7, section 3.2).

## 5. Two corrections, and where each one stands

| Where | The delivered document said | Status |
|---|---|---|
| `PROJECT_README.md` §5.3, `docs/DATASET.md` §2.1 | the price table has "18 brands, 176 models" | **corrected in the copies here**: 191 distinct model strings, with the correction noted inline in both files |
| `PROJECT_README.md` §8, `reports/TESTS.md` | `python src/app.py` starts the app on port 8000 | **true as of the launcher fix.** `src/app.py` now ends with a `__main__` block calling `uvicorn.run(app, host="127.0.0.1", port=8000)`, and the command was verified against a live server: HTTP 200 on `/`, a 7,260-byte page, 200 on `/detect-brand` and `/predict`. |

One more thing the reader needs, as a footnote rather than a rewrite:
`PROJECT_README.md` and `docs/DATASET.md` describe the package as shipping the
3,902 images. The repositories deliberately do not commit them (about 400 MB), so
add one sentence saying the images come from `scripts/restore_images.py` or from
the full project package.

If the lead publishes a corrected master document later, take that version and
keep this table as the record of what changed.

## 6. How to run the repository

```bash
pip install -r requirements.txt
python scripts/verify_install.py
```

Expected, with checkpoints and images in place:

```
PASS  dependencies import
PASS  checkpoints load
PASS  dataset images resolve  (3902/3902 images)
PASS  API answers end to end
All checks passed.
```

Then, with `models/` populated:

```bash
python -m uvicorn app:app --app-dir src --host 127.0.0.1 --port 8000
```

`verify_install.py` exits non-zero on any failure, which is what makes it usable
as evidence rather than as decoration.

## 7. Publishing the eight repositories

The division is by role, not by file. The lead's repository
(`carvision-role-1-team-lead`) carries the map; each of the other seven carries its
own README, `RELATION.md`, `PUSH.md`, `.gitignore` and `.gitattributes`.

Rules that keep the set coherent:

- one repository per role, named exactly as in the lead's table;
- no dataset images and no checkpoints in any of them — `.gitignore` enforces it;
- every number in every README traceable to `results/` or a checkpoint field;
- `RELATION.md` in each repository states what crosses its boundary and what must
  not.

## 8. Questions you will probably be asked

**Q: What is in the repository?**
Code, documents, result files and the label tables. Not the images and not the
weights: about 418 MB of binaries, kept out of git deliberately and documented
instead.

**Q: How do I run it?**
`pip install -r requirements.txt`, then `python scripts/verify_install.py`, then
the uvicorn command. The install check tells you in four lines whether the
machine is ready.

**Q: Why eight repositories and not one?**
Because the assessment divides the work into eight roles, and each member has to
defend their own part. One monolith would hide who did what; eight repositories
make each boundary visible and each member's evidence self-contained.

**Q: Where is the licence?**
There is none. That is stated in the README rather than filled in with a licence
the team has no right to grant, especially given the data is third-party.

**Q: What is missing from the submission?**
The 8,669 price photographs, the price model's test metrics, a hyper-parameter
sweep, and the original 57-brand label table. All four are named in the
limitations, not hidden.

**Q: How are contributions recorded?**
Eight roles, eight placeholders. The lead fills the names. No name is invented,
and no member is credited with work the archive does not show.

**Q: What did you personally do?**
Say the role, not a rank: the report and the repository. The numbers belong to
roles 3–6 and the code to roles 2–7, and the report is the arrangement of their
evidence.

## 9. Known limitations of this part

1. **Two documented figures are wrong** (section 5) until the corrected documents
   replace these copies.
2. **The documents describe a package that includes the images**; the repositories
   do not, by design, so the reader needs the one-sentence explanation.
3. **No contribution history**: the project has no commit history, so authorship
   rests on the role table rather than on git.
4. **No licence decision has been made.** That is a decision for the team, not a
   document to write around.

## 10. Future work

- Replace the two wrong figures and add the image-location note.
- Decide the licence question, or state the absence as final.
- Add per-image predictions and the price test metrics, so the report's weakest
  sections become measurable rather than explainable.

## 11. How to publish this repository

See `PUSH.md`. The repository name is `carvision-role-8-report-and-repo`.
