# Agentic Replication Package Tool

> **This repository is a preview.** It shows how the tool works, with a description and
> screenshots of one example session. It contains no source code and no research data.
>
> **Full access to the tool and its source code can be requested from the creator**
> ([TimmaJa](https://github.com/TimmaJa) on GitHub).

The Agentic Replication Package Tool is a web application that checks whether the numerical
results reported in an empirical paper can be reproduced from the authors' own data, and
assembles the verified material into a replication package. It is meant for researchers
preparing a replication package, and for reviewers who need to establish whether a paper's
results are reproducible.

All screenshots below come from one session on a **made-up example paper** with made-up data
(two experiments on calorie labels on restaurant menus, plus a web appendix), written for testing
the tool. One of its statistics was deliberately misreported, to show what happens when a result
does not reproduce. No real paper and no real research data appear anywhere in this repository.

---

## Contents

1. [How it works in one paragraph](#1-how-it-works-in-one-paragraph)
2. [Design: the data stays with the researcher](#2-design-the-data-stays-with-the-researcher)
3. [A session, step by step](#3-a-session-step-by-step)
4. [What it checks, and what it does not](#4-what-it-checks-and-what-it-does-not)

---

## 1. How it works in one paragraph

A researcher uploads a paper, its appendix and the data (and analysis scripts, if any). The tool
reads the paper, agrees with the researcher what the package should cover, and lists every
numerical result within that scope. It then works through the results one by one: a language
model writes analysis code, the code runs on the real data in an isolated environment, and the
program itself compares each reproduced value with the value printed in the paper. When a result
does not match, the tool stops and discusses it with the researcher; it never changes the analysis
to make a number match. Finally, everything is re-run from scratch, and the researcher downloads a
replication package with a seal that anyone can check later.

---

## 2. Design: the data stays with the researcher

Unpublished research data is the most sensitive thing a researcher has. The tool is built around
a single session, with no user accounts and nothing kept afterwards.

- **Full datasets are never sent to the AI model.** They stay on the server, in a temporary folder
  that belongs to the session. Of each data table, the model sees a summary (columns, data types,
  descriptive statistics) and its first 20 rows, so that it understands the format. The
  researcher can withhold those rows for any file.
- **The paper, the appendix and the analysis scripts are sent to the model**, since the tool has
  to read them.
- **The analysis runs locally.** The code the model writes is executed beside the data, in an
  isolated container with no network access, read-only data and limited CPU and memory. The model
  only sees what that code prints.
- **The researcher's own API key** (Anthropic or OpenAI) is used. It is held in memory only and
  never written to disk.
- **Nothing is kept.** When the session ends, the uploaded files, everything derived from them and
  the key are deleted, including any copies held at the model provider.

---

## 3. A session, step by step

### Step 1: Start a session with your own key

![Starting a session](screenshots/01-start-session.png)

There is no account and no registration. The researcher enters their own API key, and the dialog
states the rules of the session: how long it lasts, when it ends, and what is sent to the model.

### Step 2: The tool reads the paper and proposes what the package should cover

![The tool proposes a scope](screenshots/02-reads-paper-proposes-scope.png)

After the paper and its appendix are uploaded, the tool reads them once (the paper is shown on
the right). It lists the paper's contributions (the analyses, the data collection, the stimuli,
the preregistration) and asks, one question at a time, which of them belong in the package and
which live elsewhere.

### Step 3: The scope is agreed in conversation

![Scope agreed](screenshots/03-scope-agreed.png)

The researcher answers in their own words, by typing or by voice. Every decision is recorded, so
nothing is asked twice: here, the stimuli stay on OSF, the preregistration is linked in the
README, notebooks are written in Python, and the figures and the appendix table are re-created.

### Step 4: Every result is extracted and linked to the paper

![Results extracted](screenshots/04-results-extracted.png)

Every numerical result within the agreed scope is listed with the values the paper reports, and
highlighted in the PDF where it is stated. The researcher can leave a result out, comment on it,
or add one the tool missed by selecting its text in the paper.

### Step 5: The data is uploaded

![Data uploaded](screenshots/05-data-uploaded.png)

The data files are uploaded (bottom left). The note under them states what the model will see of
the data: a summary of each file and the first rows of each table, never a whole table; the
analysis itself runs on the full data on the server. The tool then asks which file belongs to
which study.

### Step 6: A cost estimate before anything is built

![Cost estimate](screenshots/06-cost-estimate.png)

The tool summarises the data files inside the isolated container, explains how the build will
proceed, and gives a cost estimate for the researcher's API key. Nothing is built until the
researcher agrees.

### Step 7: The results are reproduced one by one

![Build running](screenshots/07-build-running.png)

Working from the top of the result list, the model writes analysis code and runs it on the real
data. Each reproduced value is compared with the reported one by the program, not by the model:
p-values must match exactly after rounding to the paper's decimals, other values within a small
tolerance.

### Step 8: A result that does not match is discussed

![A difference is discussed](screenshots/08-difference-discussed.png)

Result R10 does not reproduce: the means and degrees of freedom match the paper exactly, but the
F statistic is 4.68 rather than the reported 4.87. (This is the error deliberately planted in the
example paper.) The tool shows the paper's values next to its own, what it did, and what could
explain the difference, and asks the researcher. It does not try other analyses until the number
fits: the researcher either explains what they did differently, and the result is redone, or the
difference is kept and documented.

### Step 9: The package is ready

![Package ready](screenshots/09-package-ready.png)

Here the researcher keeps R10 as a documented difference. The tool then re-runs every notebook
from scratch in a clean container, exactly as an outside reader would, which catches code that
only worked during the build. The result: 11 results reproduced, 1 differs from the paper.

### Step 10: The package itself

![The package](screenshots/10-package-notebook.png)

The package contains one notebook per study, with a heading per result, the quote from the paper,
the code, its output, and the paper's values next to the reproduced ones. Each result links back
to its place in the paper. The download also contains the data used (here, the old pilot data was
left out as agreed), the re-created figures and tables, a README describing what was confirmed,
what differs and why, the pinned software versions and the seal, and next to the package, a
record of the whole session for the researcher.

### Step 11: Anyone can check the seal

![Seal verified](screenshots/11-seal-verified.png)

Every package carries a seal: a PDF recording a fingerprint (SHA-256) of every file in the
package, together with every result and its status, protected by a code from the server's key.
It is intended for reviewers who need to establish whether a paper is reproducible: on the
verification page they upload the seal, and the page confirms whether it is genuine and shows
what it lists: here, 12 results, of which 11 reproduced and 1 differs from the paper. Nothing
uploaded for the check is stored.

Comparing a complete package against its seal file by file is built in, but switched off while
the tool is in its testing phase; the screenshot shows the check of the seal itself.

---

## 4. What it checks, and what it does not

**It establishes:**

- whether each number reported in the paper can be re-derived from the submitted data;
- where reproduced and reported values differ, and by how much;
- whether the analysis code runs from scratch in a clean environment;
- whether the package is complete enough to run on its own (data, code, pinned dependencies);
- whether a sealed package has been altered since it was built.

**It does not establish:**

- whether the research question, design or method is appropriate;
- whether the underlying data is genuine, or correctly collected and measured;
- whether the paper's conclusions follow from its numbers;
- that a package without flagged problems is free of errors.

Its output is evidence for a human reader, not a verdict: the code, the choices made along the
way and the full conversation are part of what the researcher receives.
