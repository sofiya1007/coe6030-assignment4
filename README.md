# COE 6030 — Assignment 4 — Selenium IDE (CalculatorSoup Basic Calculator)

**Repository:** `coe6030-assignment4`  
**Course:** COE 6030  
**Remote (example):** `git@github.com:sofiya1007/coe6030-assignment4.git`

This repository contains a Selenium IDE project and related submission artifacts for testing:

**https://www.calculatorsoup.com/calculators/math/basic.php**

---

## Git workflow (this repo)

After [cloning](https://github.com/sofiya1007/coe6030-assignment4) (or working in a local copy of `coe6030-assignment4`):

```bash
cd coe6030-assignment4
git checkout feature/assignment4-selenium-ide   # or: git switch -c feature/assignment4-selenium-ide
# make changes, then:
git add -A
git commit -m "Describe your change"
git push --set-upstream origin feature/assignment4-selenium-ide
```

**Pushing as the wrong GitHub user:** your `origin` URL uses **`sofiya1007`**. The account that authenticates over SSH (`ssh -T git@github.com`) must be the one with push access to that repo. If GitHub reports another username, use the SSH key registered on **sofiya1007**’s account, or fix HTTPS credentials / PAT for that account. See the troubleshooting notes in your course materials or GitHub’s docs on [multiple accounts](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences).

---

## Files in this folder

| File | Purpose |
|------|---------|
| `CalculatorSoup_Basic_Assignment4.side` | Selenium IDE project (open this in the IDE). |
| `selenium-ide-execution-output.txt` | **Sample** execution log; replace with your real run output before submitting. |
| `SeleniumIDE_TestDocumentation_Assignment4.pdf` | PDF listing all test steps; add your screenshots if required. |
| `generate_deliverables.py` | Python script that **builds** the three files above from a single source of truth. |
| `README.md` | This guide. |

---

## What you need to do (submission checklist)

1. **Install Selenium IDE** as a browser extension (Chrome or Firefox). Official hub: [Selenium IDE](https://selenium.dev/selenium-ide/).

2. **Open the project** in Selenium IDE: **File → Open project** → choose `CalculatorSoup_Basic_Assignment4.side`.

3. **Run tests**
   - Run the whole suite (**Test suites → Full_Regression_Suite**) or individual tests.
   - If a step fails (timing, locator, or calculator behavior), fix it in the IDE and save the project again.

4. **Execution output (`.txt`)**
   - Run the suite and copy the **Log** output from Selenium IDE (or whatever your instructor asked for).
   - Paste into Notepad or your editor and save, **replacing** the sample `selenium-ide-execution-output.txt` so it reflects a **real** run on your machine.

5. **Documentation (PDF)**
   - The generated PDF is a **text export** of every command in every test.
   - If the assignment requires **screenshots**, capture at least:
     - Selenium IDE with the project and tests visible.
     - The IDE log after a successful (or partially successful) run.
     - The browser showing the calculator (e.g. after a calculation like TC02 or TC08).
   - Merge screenshots into a single PDF (Word, LibreOffice, Google Docs, etc.) or embed them into an expanded version of `SeleniumIDE_TestDocumentation_Assignment4.pdf`.

6. **Submit** what your rubric asks for (typically: `.side`, `.txt` log, PDF with scripts + screenshots).

---

## What was done for you (high level)

These steps describe how the assignment materials were produced:

1. **Inspected the live calculator page** so locators match the real DOM: display field `#cs_display`, clear button `#clear_display`, and keys like `button[name=cs_seven]`, `button[name=cs_add]`, etc.

2. **Designed 10 test cases** that each exercise different Selenium IDE commands (waits, assertions, stores, `executeScript`, `type`, `sendKeys`, `mouseOver`, memory keys, and basic arithmetic).

3. **Encoded tests as JSON** in the Selenium IDE **2.0** `.side` format (project metadata, `tests` array, `suites` array, `urls`).

4. **Generated a sample `.txt` log** by walking the same command list in Python so the structure mirrors a step-by-step run (you still replace it with your actual IDE log).

5. **Generated a PDF** with [fpdf2](https://pypi.org/project/fpdf2/) that lists every test and every command (Helvetica only, non-ASCII characters are sanitized for the PDF engine).

6. **Wrapped everything in `generate_deliverables.py`** so you can edit tests in one place and regenerate all three outputs consistently.

---

## How `generate_deliverables.py` works

The script is the **single source of truth**: it builds the `.side` JSON, the sample log, and the PDF from the same Python data structures.

### Constants and paths

- `BASE_URL` — calculator page URL used in `open` and in project metadata.
- `OUT_DIR` — directory containing the script; all outputs are written next to it.

### Helper functions

- **`cid()`** — returns a new UUID string for every **command** and **test/suite/project** id. Selenium IDE expects unique `id` fields in the JSON.

- **`ascii_pdf(text)`** — converts text to something the built-in PDF **Helvetica** font can print. Characters outside Latin-1 are replaced so `fpdf2` does not raise encoding errors.

- **`cmd(command, target, value="", comment="")`** — builds one Selenium step as a **dict** with:
  - `command` — IDE command name (`click`, `assertValue`, …).
  - `target` — primary locator or argument (e.g. `id=cs_display`, `css=button[name=cs_five]`).
  - `value` — second argument when needed (expected value for assertions, variable name for `store*`, script return variable for some commands).
  - `comment` — human-readable note (shown in IDE; also used in the sample log and PDF).
  - `targets` — left empty `[]`; the IDE can fill alternate locators when you record.

**Selenium IDE argument order:** For each command type, `target` and `value` must match what the IDE expects (for example, `store` uses **target = text to store**, **value = variable name**).

- **`open_and_env()`** — shared prefix for most tests: `open`, `setWindowSize`, waits, and basic presence checks so each test can run **independently**.

- **`full_clear()`** — two clicks on **AC** (`#clear_display`) to mimic “clear entry” then “all clear,” matching the calculator’s behavior.

- **`click_seq(*names)`** — emits a list of `click` steps for button `name` attributes (`cs_one`, `cs_add`, …).

### Test definitions (`tests` list)

Each test is a dict:

- `id` — UUID for the test case.
- `name` — shown in the IDE (e.g. `TC02_Addition_3_plus_5`).
- `commands` — ordered list of step dicts from `cmd()`, often `open_and_env() + full_clear() + click_seq(...) + [assertions]`.

The **suite** at the bottom references every test `id` in order so “Run suite” executes TC01–TC10.

### Writing the `.side` file

The `side` dict follows Selenium IDE **version 2.0** shape:

- Top level: `id`, `version`, `name`, `url`, `tests`, `suites`, `urls`, `plugins`.
- `suites[0].tests` — list of test UUIDs in run order.
- `json.dumps(..., indent=2)` writes `CalculatorSoup_Basic_Assignment4.side`.

### Writing `selenium-ide-execution-output.txt`

A simple loop over `tests` and each test’s `commands` appends lines such as command name, target, value, and a fake “OK” line. This is **illustrative**; your instructor expects output from a **real** IDE run on your computer.

### Writing the PDF

- Subclass **`FPDF`** as `PDF` with `header()` and `footer()` for title and page numbers.
- First page: intro paragraph (assignment URL, feature list, screenshot hints).
- Then for each test: heading + numbered lines for every command (`command`, `target`, `value`, `comment`).
- **`ascii_pdf`** is applied so special symbols in comments do not break PDF generation.

---

## Regenerating outputs after you edit tests

If you change `generate_deliverables.py` (or copy it and edit the `tests` list):

```bash
cd selenium-assignment
pip install fpdf2    # if not already installed
python3 generate_deliverables.py
```

This overwrites:

- `CalculatorSoup_Basic_Assignment4.side`
- `selenium-ide-execution-output.txt` (sample log again)
- `SeleniumIDE_TestDocumentation_Assignment4.pdf`

**Tip:** If you edit tests **inside Selenium IDE** instead, use **Save project** in the IDE; that updates only the `.side` file unless you copy changes back into the Python script.

---

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| `executeScript` not found | Your IDE build might label it **run script** / `runScript`. Duplicate the step in the IDE or rename the command in the `.side` JSON. |
| `type` on `#cs_display` confuses the calculator | Remove the `type` step or replace the sequence with pure `click` steps. |
| `mouseOver` deprecated or missing | Delete the `mouseOver` step or re-record a hover in your browser; keep the following `click` on `%`. |
| Assertion mismatch (e.g. `12.5` vs `12.50`) | Adjust the expected string in the failing `assertValue` / `verifyValue` to match the real display. |
| `sendKeys` / `${KEY_TAB}` | Special key syntax can vary slightly by IDE version; check Selenium IDE docs for **send keys**. |

---

## Selenium commands demonstrated (assignment coverage)

Includes among others: `open`, `setWindowSize`, `waitForElementPresent`, `waitForElementVisible`, `assertElementPresent`, `verifyElementPresent`, `assertTitle`, `storeTitle`, `store`, `storeValue`, `storeAttribute`, `echo`, `pause`, `click`, `type`, `sendKeys`, `mouseOver`, `executeScript`, `assertValue`, `verifyValue`, plus memory operations **`mc`**, **`m+`**, **`mr`**.

---

## License / use

Calculator page and UI belong to CalculatorSoup. This project file is for educational testing only.
