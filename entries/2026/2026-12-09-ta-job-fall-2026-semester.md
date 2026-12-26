# CS1113 Fall 2026: all 13 labs, their autograders and the lab index

My Fall 2026 work as a TA for CS-UY 1113 (Programming and Problem Solving I, NYU Tandon). I
wrote every weekly lab: the prompt, the reference solutions, the Vitamins answer key and the
Gradescope autograder, and I kept the lab index in the repo's root README up to date. Homework
and lab quizzes were written by Ian and Sebastián.

- **Date:** 2026-12-09 (work from 3 Sep to 9 Dec 2026)
- **Project:** ta-job
- **Author:** Leo
- **Repo:** `CS1113-Team` (org `CS-1113-SENATUS`), branch `main` at `8f8e47c`
- **Status:** semester done; all 13 labs and the final review link are on `main`

## At a glance

| | |
|---|---|
| Labs | 13 labs, Lab 1 (4 Sep) to Lab 13 (4 Dec), plus the Final Review presentation in the last week |
| Commits | 27 of mine (not counting merges) out of 60 in the repo this term. 301 files changed, +10,344 / -988 |
| Each lab | `README.md` and `README.pdf` prompt, `solutions/`, Vitamins answer key, `autograding/` with tests and the zip for Gradescope, a slideshow, and a row in the index |
| Tests | About 200 autograder test cases across the 13 labs, from about 10 a lab early on to about 20 a lab at the end |
| Next step | Spring 2027: reuse these labs as the starting point, as I did with Spring 2026's |

## The labs

| # | Date | Topic | Coding problems |
|---|---|---|---|
| 1 | 4 Sep | Welcome to Lab | Set up Thonny, answer questions with `print()`, what I hope to learn |
| 2 | 11 Sep | Print and Input | Exact output with three `print()` calls, four typed variables about yourself, a "describe a procedure" vitamin |
| 3 | 18 Sep | Assignments and Expressions | Triangle perimeter and area, monthly loan payment, plus a truth-table vitamin |
| 4 | 25 Sep | Operators and Type Casting | Binge-watch time for a TV show, splitting an NYC restaurant check with 8.875% tax |
| 5 | 2 Oct | Math, Random, and If Statements | Average ASCII value of 5 random letters, an *Angry Birds* slingshot launch, a D&D 2d4+2 healing potion |
| 6 | 9 Oct | Loops (`while`) | Hourglass with `while` and string multiplication, digit sum, perfect numbers, a boss battle with random misses |
| 7 | 16 Oct | For Loops | The hourglass again with `for` and a chosen size, the `1 * 8 + 1 = 9` pattern, swap case with `ord`/`chr` |
| 8 | 23 Oct | Nested Loops | Numbers with more even digits than odd, a tab-separated multiplication table, Hamming distance |
| 9 | 30 Oct | Strings | Longest run of one character, is one string a rotation of another, strictly decreasing letters |
| 10 | 6 Nov | Functions and String Formatting | Employee ID card with an optional ID, a *Super Smash Bros.* damage tracker, a savings plan with one function calling another |
| 11 | 13 Nov | Return Values | Black Friday discount (13.5% member + 8.25% sale), `names_equal`, `hide_num_info` |
| 12 | 20 Nov | Lists | `smallest` without `min`, `contains_sublist`, `remove_all_duplicates` |
| 13 | 4 Dec | 2D Lists and List Comprehensions | `letter_grades`, `times_table`, `top_scorers`. Details in [the Lab 13 entry](2026-12-04-ta-job-lab-13-and-final-review.md) |
| Final | 9 Dec | Final Review | One presentation going over the whole course; linked as item 14 in the index |

Every lab from 2 onward starts with Vitamins: short snippets students trace by hand, with an
answer key in `solutions/` that explains each answer.

## What changed

### Building on Spring 2026

**What changed**

- Several fall labs started as copies of my Spring 2026 labs, then were cut down to that
  week's topics. Lab 6 was Spring's loops lab "with all for loops removed"; Lab 7 was Spring's
  nested-loops lab "with all nested loops removed".
- Problems carry over between weeks on purpose: the Lab 6 `while` hourglass comes back in
  Lab 7 with `for` loops and a size the user picks.

**Why**

The fall schedule moved topics later than in spring, so each lab could only use what lecture
had covered by then. Every prompt lists the constructs that are allowed.

### Problems that were swapped or cut

**Decisions**

- Lab 5: the torque problem was replaced by an *Angry Birds* launch (math plus nested
  if/else), and the lab was renamed "Math, Random, and If Statements".
- Lab 6: three repetitive Vitamins parts were removed. The P4 solution was fixed to use
  `while`, so it keeps asking until the input is positive.
- Lab 8 went through three versions in 4 days (18 to 22 Oct): palindrome as P2, then the
  Hamming distance as P4, then the even-digit range back as P2 in place of the palindrome.
- Lab 10: the Vitamins were shortened (-43 lines) two days after release.
- Lab 13: rebuilt from "Tuples and List Comprehensions" to 2D lists after feedback that tuples
  weren't a topic, then one coding problem and one Vitamins part were cut.

### The autograder, in three generations

**What changed**

| Labs | How it grades |
|---|---|
| 1 to 3 | One `unittest` file per problem using `gradescope_utils`. Lab 2 P3 reads the student's file with `ast` to check each variable's type, since the values are the student's own |
| 4 to 10 | `runner.c` plus `helper.py`: a small C program runs the student's script, feeds it one input line each time `input()` waits, and the output is compared with the expected transcript. Each `test_pN.py` is just a list of cases. Ian built this for Lab 4 and fixed Lab 5's; I moved Lab 6 onto it and used it through Lab 10 |
| 11 to 13 | Students write functions that return values, so the tests call those functions directly. The student's file runs in a fresh `python3 -I` process that keeps only `def`s, imports and constants, so leftover `input()` or test code can't crash or hang the grader. Each case fails if the function crashes, returns the wrong value or type, or prints anything |

The third `helper.py` also checks each function's signature, and can ban calls (Lab 12's
`smallest` can't use `min`) or require a list comprehension with no `for`/`while` loop
(Lab 13).

**Why**

Comparing transcripts can't show *where* a student went wrong once problems are functions.
Calling the function gives one clear message per case: expected, actual, and a hint when the
result is `None` ("usually means the function is missing a return statement").

### The lab index

Each week I added the lab to the Labs list in the root `README.md` with its Presentation,
Prompt-Only and Solutions-Only links, and moved the placeholders for future labs down.
Lab 6's commit also fixed the placeholder paths for Labs 7 to 13.

## Decisions made

- One lab, one commit where possible, with a message that names the problems, for example
  "Lab 12: lists lab for fall (smallest, contains sublist, remove all duplicates)".
- Push straight to `main`, as the team does for labs.
- Problems use themes students know (*Angry Birds*, D&D, *Smash Bros.*, Black Friday, NYC
  restaurant tax), but the code each one asks for stays small.
- The README examples and Vitamins answers are run against the solutions before release.

## Open questions

| # | Question | Context |
|---|---|---|
| 1 | Lab 9 has no `README.pdf` | It is the only fall lab without one in git |
| 2 | Lab 10 `README.pdf` is deleted locally | It is still in git; restore it or commit the deletion |
| 3 | Lab 13 `README.pdf` changed locally after the push | 122 KB to 254 KB; commit it if it's the version to keep |
| 4 | Final Review sits in the Labs list | Could move to the Reviews section, which still says "will be added here as exams approach" |

## Lessons learned

- Check what lecture has actually covered before writing a lab. Lab 13 had to be redone
  because the topic list was off.
- Get the grader to give one clear message per case early. The function-calling harness made
  feedback much clearer than comparing transcripts.
- Rebuild the PDF and the autograder zip after every change to a problem, then check the zip
  against the folder.
- Cutting is normal: Labs 6, 10 and 13 all lost Vitamins parts after a first pass, and that
  made them better labs.
- A Gradescope `NoSuchKey` build error means re-upload the zip, not fix it.

## Earlier semesters

For context, not part of this entry: in Fall 2025 I wrote HW2 Q5 and Q6, HW3 with its
solutions, and HW4. In Spring 2026 I drafted Labs 4 to 13, a mock exam, a lab quiz and its
rules slide.

## What's next

- Settle open questions 1 to 3 before Spring 2027 starts.
- Reuse the Lab 11 to 13 harness for any new function-based labs.
