# bloodwork

[![tests](https://github.com/Baki-B/bloodwork/actions/workflows/tests.yml/badge.svg)](https://github.com/Baki-B/bloodwork/actions/workflows/tests.yml)
[![release](https://img.shields.io/github/v/release/Baki-B/bloodwork)](https://github.com/Baki-B/bloodwork/releases)
![python](https://img.shields.io/badge/python-3.10%20to%203.14-blue)
[![license](https://img.shields.io/github/license/Baki-B/bloodwork)](https://github.com/Baki-B/bloodwork/blob/main/LICENSE)

**A blood test for datasets.** Hand in a table, get a lab report: what is out of range, why it matters, and the code that repairs it.

**[Try it in your browser](https://baki-b.github.io/bloodwork/)**: nothing to install, and your file stays on your device. Or on your own computer:

```bash
pip install git+https://github.com/Baki-B/bloodwork
bloodwork https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv --target survived
bloodwork your.csv --target the_column_to_predict --html
```

<p align="center"><img src="https://raw.githubusercontent.com/Baki-B/bloodwork/main/docs/report.png" width="560" alt="Report for the hotel bookings data: 3 critical, 4 out of range, 22 normal"></p>

## What it says about well-known data

| Dataset | What the report says |
|---|---|
| Titanic, the copy that comes with seaborn | `alive` is the answer once more: 100 of 100 with it, 58 without. Two pairs of columns say the same thing |
| Google Play Store apps | Row 10,472 is shifted: its category is missing, and all that follows stands one column too far left. That is how an app gets 19 stars and the price “Everyone”. 483 rows are copies |
| Hotel bookings | `reservation_status` gives away the whole answer: a test model scores 100 of 100 with it and 71 without. The file is sorted by the answer: cut off the last 20% without shuffling, and 71 becomes 0. 31,994 rows are copies. One room cost 5,400 a night, the next one 510 |
| COMPAS, the data behind *Machine Bias* | Eleven columns about the next charge are filled in almost only when there was one, and that is the answer |
| Fake news, a collection of 6,335 articles | `id` alone gives away the answer: all articles up to number 5,276 are real, and all others fake |
| Baseball salaries, from the textbook *An Introduction to Statistical Learning* | Seven salaries do not fit the player. The first four are errors that [two statisticians corrected in 1995](https://rdrr.io/github/bgreenwell/treemisc/man/hitters.html): 90 for a man who earned 740. The test model had said 750 |
| Bank marketing | `duration`, the length of the sales call, sounds like something nobody knows before the call is over. 74 with it, 44 without |
| Credit card applications | `expenditure` only exists for people who already got the card. 98 with it and its twin `share`, 47 without |
| Bike rentals | The answer can be calculated: `cnt = registered + casual`. Asked about later days, the model drops from 83 to 62 |
| Bee colonies | `United States` stands among the states and is their sum, so whoever adds up the column counts every colony twice |
| Senate polls, Ames houses, democracy data | A poll ended 30 days before it began. A garage was built in 2207. “United Kingdon” stands 22 times next to “United Kingdom” |
| Adult income, California housing, Pima diabetes | `?` for the employer, 965 house prices of exactly 500,001, 35 blood pressures of 0 |

## Points instead of adjectives

“Possible leakage” does not help anybody decide. bloodwork has a small model of its own and lets it take exams: with the
suspicious column and without it, on patients it has met and on new ones, on shuffled days and on later ones. 0 points is
guessing, 100 is always right (for experts: balanced accuracy with the luck taken out, and R² on the ranks for numbers).
“100 with it, 71 without” is something you can act on.

## It learns what the columns mean

An age of 640 is only a number until somebody knows that it is an age. bloodwork finds that out in three ways:

- **From the name, if the values agree.** Of 353 public columns whose name speaks of an age, 328 hold ages. One of these has 5,555 in
  it. In the other 25 the name means something else, and there it keeps quiet.
- **From the table itself.** A total that is the sum of its parts, a start that is never after the end, a city that lies in
  one country: nobody wrote these rules down, but nearly every row keeps them. The rows that do not are worth a look.
- **From you, or from the assistant you already use.** No key and no account:

  ```bash
  bloodwork calls.csv -t sold --ask                  # prints a question about the columns: paste it into any assistant
  bloodwork calls.csv -t sold --notes answer.json    # everything again, with the answer in mind
  ```

  The question holds names, kinds and rounded ranges, and no row of your table. The answer says what each column is, what is possible
  in it, and whether it is known before the answer or only afterwards. In the browser there is a button for it. Claude Code and
  Codex do it on their own when they have the skill: copy [skills/bloodwork](https://github.com/Baki-B/bloodwork/tree/main/skills/bloodwork) into `~/.claude/skills` or `~/.agents/skills`.

## It finds answers that are wrong

The test model answers every row without having seen it. Where the file says something else, the row is unusual or the answer is
wrong. How many of these are too many was learnt from 827 families of public tables whose answers were swapped on purpose.

With 5% of the answers swapped it flags 45 of 100 benchmark tables it has never seen, and 97 of 100 tables whose other columns explain
the answer well. Untouched, 8 of 100 are flagged. Of the rows it points at, 84% are really wrong. It works for numbers too: the number
of another row, or a slipped decimal point, is noticed in two of three tables. And where the test model knows too little to see
wrong answers, the report says so.

## “Normal” is counted, not made up

A real lab does not guess what a normal value is. It measures many people and looks at where most of them are. bloodwork
measured **3,087 public datasets**, and says where yours stands among them. A few limits do not follow the crowd, because
common is not the same as harmless. They carry a `*`, and [docs/reference.md](https://github.com/Baki-B/bloodwork/blob/main/docs/reference.md) gives the reason for each.

## Does it keep its promises?

Faults of a known size were put into real tables, 11,350 times in all, and the report was asked to find them.

| | Found |
|---|---|
| Table and columns, in 150 tables drawn after the rules were written | 98% |
| Answer column, in 140 benchmark sets | 76% |
| Two files | 79% |
| Known flaws of 60 famous datasets | 121 of 127 |

Its repair code ran on all 1,257 public tables that needed any, and more than 99% of the findings it repairs were gone afterwards.

On the same 2,134 files, averaged over 27 kinds of faults, bloodwork raised a fitting alarm in 86% of the cases, deepchecks
in 40%, and fg-data-profiling, the former ydata-profiling, in 31% of those it is made for. That was a home game: the faults were chosen here.

[docs/audit.md](https://github.com/Baki-B/bloodwork/blob/main/docs/audit.md) has every number, and what is missed.

## The 37 tests

| Whole table | Columns | Answer column (`--target`) | Two files (`--test`) |
|---|---|---|---|
| Empty cells | Columns that never change | **Answer leak** | Test rows seen in training |
| Emptiest column | Twin columns | Answer can be calculated | Groups in both files |
| Disguised blanks | Numbers mixed with text | **Known only afterwards** | Training rows from the future |
| Suspicious zeros | Codes read as numbers | Rows that belong together | Categories never seen before |
| Repeated rows | Muddled dates | Answer drifts with time | Largest shift |
| | One word, many spellings | Sorted by answer | Files that can be told apart |
| | Broken letters | Contradicting rows | Columns that do not match |
| | Untidy column names | **Wrong answers** | |
| | **Impossible values** | Most common answer | |
| | **Rows that break a rule** | Rows per column | |
| | Stray values | Rows without an answer | |
| | Values cut off at a limit | Score of a test model | |
| | E-mails and personal numbers | | |

Elsewhere some of them go by other names: an answer leak is *target leakage*, wrong answers are *label errors* or *label noise*, test
rows seen in training are *train-test contamination*, groups in both files *group leakage*, the largest shift is *covariate shift*, files
that can be told apart *adversarial validation*, disguised blanks *sentinel values*, broken letters *mojibake*.

## Use

```bash
bloodwork --demo                                 # a made-up hospital table with faults in it
bloodwork data.csv                               # the report in the terminal
bloodwork data.csv -t label --repair             # also writes data.repair.py, one commented step per finding
bloodwork train.csv --test test.csv -t price     # compares two files
bloodwork data.csv -t label --strict             # exit code 1 when something is critical, for CI
bloodwork data.csv --ignore duplicate_rows       # you have looked at this one, and it is fine
bloodwork data.csv --json
bloodwork data.csv --lang tr                     # Turkish
```

```python
import bloodwork
report = bloodwork.check(df, target="survived")  # pandas, polars or a file name. Shows itself in a notebook
report.critical, report["answer_leak"].details, report.script()

print(bloodwork.ask(df, target="survived"))      # the question about the columns
bloodwork.check(df, target="survived", notes={"boat": {"known": "after"}, "age": {"lowest": 0, "highest": 120}})
```

Reads csv, tsv, json, jsonl and arff, packed or not, from your disk or from an address, and finds out by itself where the table
begins, what separates the cells and how the letters are encoded. Parquet and Excel need
`pip install "bloodwork[parquet,excel] @ git+https://github.com/Baki-B/bloodwork"`. Needs Python 3.10 and pandas 2.0 or
newer, and nothing else. Nothing leaves your computer. A million rows take about 10 seconds.

## What it cannot do

- It asks, it does not judge. A strong honest column and a leak look the same from outside, and a column called `x7` tells it nothing.
  Teach it what the column is, and it stops asking or gets strict.
- It only notices wrong answers where the other columns know the answer. In a table that hardly explains its answer, a wrong one
  looks like any other, to this tool and to everybody else.
- In tables where rows look alike by nature, such as answers to five yes-or-no questions, it cannot tell a copy from a coincidence.
- Names, addresses and birthdays are not recognised as personal data. Look for them yourself before you share a table.
- The public datasets are mostly teaching and news data, and many were cleaned before they were published. Raw company data
  will look worse than “normal”.
- Images, sound and long texts are not tested.

## When something else fits better

- [cleanlab](https://github.com/cleanlab/cleanlab) finds wrong labels with the model you already have, in images and texts too.
- [deepchecks](https://github.com/deepchecks/deepchecks) also tests the trained model, not only the data.
- [fg-data-profiling](https://github.com/Data-Centric-AI-Community/fg-data-profiling) describes every column, with charts, for a first look.
- [Great Expectations](https://github.com/fivetran/great_expectations) and [pandera](https://github.com/unionai-oss/pandera) watch
  the rules that you write down, every day, in a pipeline.

Learning from many tables what is normal is not a new idea either: Microsoft Research used it in 2019 to find errors in tables, see
[Uni-Detect](https://www.microsoft.com/en-us/research/uploads/prod/2019/04/Uni-Detect.pdf). What is put together here is the lab
report: counted limits, the price of a finding in points, and the code that repairs it.

## Contributing

A wrong verdict is the best thing you can send: a flag on something harmless, or a fault that went unnoticed.
[CONTRIBUTING.md](https://github.com/Baki-B/bloodwork/blob/main/CONTRIBUTING.md) says how, [CHANGELOG.md](https://github.com/Baki-B/bloodwork/blob/main/CHANGELOG.md) what is new. Questions and ideas are welcome as
[issues](https://github.com/Baki-B/bloodwork/issues/new/choose) too.

bloodwork was written with the help of Claude, an AI assistant. You do not have to take its word for it: the programs in
[audit/](https://github.com/Baki-B/bloodwork/tree/main/audit) measure most numbers in docs/audit.md again on your own computer. The
comparison with other tools is not among them yet.

[MIT license](https://github.com/Baki-B/bloodwork/blob/main/LICENSE). If you use bloodwork in research, GitHub shows a citation under “Cite this repository”.
