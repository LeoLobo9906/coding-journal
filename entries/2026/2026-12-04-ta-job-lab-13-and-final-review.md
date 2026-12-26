# CS1113 Lab 13 redo (2D lists and list comprehensions) and the final review link

Lab 13 had been written as "Tuples and List Comprehensions". The feedback was: no tuples, the
topics are 2D lists and list comprehensions. I rebuilt the lab from the lecture notes, trimmed
it twice, got it onto Gradescope, and later linked the final-week review slideshow.

- **Date:** 2026-12-04 (work from 4 to 9 Dec 2026)
- **Project:** ta-job
- **Author:** Leo
- **Repo:** `CS1113-Team`, branch `main` at `8f8e47c`
- **Status:** merged to `main`; autograder uploaded to Gradescope

## At a glance

| | |
|---|---|
| Commits | `92ae39d` Lab 13 (15 files, +790 / -11). `8f8e47c` final review link in the index. Both pushed straight to `main`, no co-author line |
| Lab | 5 Vitamins parts plus 3 coding problems, after cutting one of each |
| Tests | 23 autograder tests, all pass on the solutions. A deliberately wrong submission failed 17 |
| Checks | Every Vitamins answer and every README example was run and matched |
| Next step | Final week is only the review presentation; nothing else to build this term |

## What changed

### Lab 13: from tuples to 2D lists

**What changed**

- The folder was renamed from `13-tuples-and-list-comprehensions` to
  `fall-2026/labs/13-2d-lists-and-list-comprehensions`.
- The allowed-constructs paragraph now ends "lists (including 2D lists), and list
  comprehensions. Do **not** use tuples or dictionaries."
- Root `README.md`: the Lab 13 entry got the new title, new paths and the lecture slideshow
  link.

**Why**

The feedback was "no tuples; topics are 2D list and list comprehension". The problems follow
the instructor's lecture notes: comprehension Formats I, II and III, the `elif`-like format,
flattening, and the `grades` table (Edelgard, Maelle, Melinoë, Hinako).

### The final lab

| Problem | What it practises |
|---|---|
| Vitamins a) | 2D indexing, negative indices, `len` of rows vs. one row, an `IndexError` |
| Vitamins b) | Nested loops over `grid[1:]` |
| Vitamins c) | Formats I, II and III side by side (map, filter, if/else) |
| Vitamins d) | `elif`-like comprehension, plus a trap: `if/else` at the end is a SyntaxError, so nothing prints |
| Vitamins e) | 2D comprehensions: one column, flatten with a filter, nested comprehensions |
| P2 `letter_grades(scores)` | `elif`-like comprehension, A to F. Comprehension only, no loops |
| P3 `times_table(n)` | n by n table from a nested comprehension. Comprehension only |
| P4 `top_scorers(grades)` | Walk down the columns of `grades`; ties keep the first student. `['Hinako', 'Edelgard', 'Maelle']` on the lecture data |

**Cuts**

- Coding problem `student_averages` was dropped. It was closest to the class-average example
  already done in lecture. `top_scorers` moved from P5 to P4.
- Vitamins part c (`row = board[1]` aliasing) was dropped. It was the one part that tested
  something not in the lecture notes.

**Key files**

- `README.md` and `README.pdf` (the PDF is made with headless Chrome, as for Lab 12)
- `solutions/lab13_p2.py` to `lab13_p4.py`, `solutions/vitamins.txt`
- `autograding/tests/test_p2.py` to `test_p4.py`, `helper.py` (copied from Lab 12; it
  already checks for "comprehension and no for/while"), `lab13autograder.zip`

### Gradescope

The first build failed at `Step 3/8 : ADD https://production-gradescope-uploads...` with
`NoSuchKey`. That is Gradescope losing its own copy of the upload, not a problem in the zip:
`setup.sh` and `gradescope-utils==0.5.0` had already installed. Fix: re-upload the zip,
Update Autograder, then Test Autograder with the solutions.

### Final week

The last week is one review presentation. I added "14. Final Review" to the lab list in the
root README, with only a Presentation link (no prompt or solutions).

## Decisions made

- Push straight to `main`, as for earlier labs, without a Claude co-author line.
- When the push was rejected, teammates' HW5 and Spring 2027 syllabus commits were on the
  remote. None touched Lab 13, so I rebased on top of them instead of merging.
- Only my own files went into the commits. Unrelated local changes were left out.

## Open questions

| # | Question | Context |
|---|---|---|
| 1 | Commit or restore the Lab 10 `README.pdf`? | It is deleted locally and was never committed either way |
| 2 | Commit the newer Lab 13 `README.pdf`? | It changed locally after the push (122 KB to 254 KB) |
| 3 | Should Final Review move to the Reviews section? | It sits in the lab list for now |

## Lessons learned

- Ask "what does the lecture actually cover?" before writing a problem. The tuples version
  had to be redone because the topic list was off.
- A SyntaxError anywhere stops the whole snippet, so not even the earlier lines print. That
  makes a good Vitamins trap, but the answer key has to say so plainly.
- After any change to problems, rebuild both the PDF and the autograder zip, then check the
  zip against the folder.
- A Gradescope `NoSuchKey` means "upload again", not "fix the zip".

## What's next

- Settle the two local PDFs (open questions 1 and 2).
- Nothing left to build for Fall 2026 labs.
