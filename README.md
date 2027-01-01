# Impalink: SAS impact analysis on your pull requests

**[Lire en français](README.fr.md)**

Impalink is a GitHub Action for SAS impact analysis and data lineage. When a pull request
changes a SAS program, it comments with the affected tables and reports, the reason for each
link (file and line) and how critical they are.

The analysis runs on your repository's runner. **Your code is not sent anywhere**,
unless you turn on AI help yourself; it is off by default.

## What you will see

Part of a comment, after a filter was added to a stock table:

> **1 table changed, 5 items affected downstream: 3 critical outputs and 2 tables.**
>
> **Before merging:** revalidate `dm.stock`, `dm.reg_stock`, `margins_by_store.xlsx`, `reorder_list.xlsx`.
>
> | Item | Type | Criticality | Why this link |
> |---|---|---|---|
> | `dm.reg_stock` | business output | Critical | via `dm.stock`, `sas/06_reg_stock.sas:2` |
> | `margins_by_store.xlsx` | file | Critical | via `dm.weekly_margin`, `sas/04_margin_report.sas:1` |
> | `reorder_list.xlsx` | file | Critical | via `dm.reorder`, `sas/05_reorder_list.sas:1` |

Impalink also points out the outputs that are no longer produced, the changed files it did
not analyze, the repository coverage as a percentage and the points to check.

When a shared macro or a settings file changes, many programs may be affected. The comment then
says so and groups the temporary tables by program. Above five critical outputs, it names five and
folds the others. The report always lists every table.

When no SAS code changes, for example if only a code comment was edited, a short comment says so.

## The report and the graph

At the top of the comment, a link opens an HTML report in the browser. It has three tabs:

- **This change**: the graph of what is affected, the full list and the points to check;
- **Whole repository**: the graph of all your programs, with a search and the impact of each item;
- **Coverage**: the share of the places in your code linking tables that Impalink was able to trace,
  and each point to check. A place counts once, even if it links many tables.

You can download the report, print it or save it as a PDF, and export the list for Excel
(CSV). It is a single file, readable offline, kept with the GitHub run (“Artifacts”
section). It contains names of tables, columns, macros and files, and line numbers, never
your code. Anyone with read access to the repository can open it. GitHub deletes it after
the period set in your repository.
[See an example](https://impalink.com/sample-report), or see the comments on
[real pull requests, with made-up programs](https://github.com/k-dalli/impalink-demo/pulls).

## Install

Add `.github/workflows/impalink.yml`:

```yaml
name: Impalink, SAS impact analysis
on:
  pull_request:
    paths: ["**/*.sas", "**/*.inc", ".github/workflows/impalink.yml"]
permissions:
  contents: read
  pull-requests: write
concurrency:   # a new push cancels the run on the older code
  group: impalink-${{ github.event.pull_request.number }}
  cancel-in-progress: true
jobs:
  impact:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
      - uses: k-dalli/impalink@v1
        with:
          license: ${{ secrets.IMPALINK_LICENSE }}   # needed above 25 programs
          programs: "**/*.sas"
```

The pull request that adds this file already shows a result: what Impalink read in your
whole repository, the coverage and the tables to change with the most care.

Does your repository have more than 25 SAS programs? [Request a free trial key](https://licences.impalink.com/trial):
30 days, the whole repository, no card. Put it in the secret `IMPALINK_LICENSE`. The 30 days start when
you request the key, and each GitHub organization or account has one trial: if your company must approve
the Action first, request the key after that.

To store the key:

1. On GitHub, open the page of your organization, then **Settings**, **Secrets and variables**, **Actions**.
2. Add a secret named `IMPALINK_LICENSE`, paste the key and give access to the repositories that contain
   SAS. With GitHub's free plan, a private repository cannot use an organization secret: add the same
   secret in the settings of each repository instead.
3. Open a pull request, or run the last analysis again from the **Actions** tab.

| Setting | Default | Purpose |
|---|---|---|
| `language` | `en` | `fr`: comment, report and logs in French |
| `programs` | `**/*.sas` | Patterns to analyze, separated by commas. Files included with `%include` are followed |
| `fail-on` | `never` | `critical` or `moderate`: the step fails if this level is affected, or if the impact of part of the change is not evaluated (see below) |
| `comment` | `true` | `false`: run summary only |
| `report` | `true` | `false`: do not attach the HTML report |
| `license` | empty | License key (secret `IMPALINK_LICENSE`), needed above 25 programs |
| `ai` | `no` | AI help: `summary`, `coverage`, `request` or `all`. Several choices can be separated by commas |
| `ai-key` | empty | Your own AI key (secret `IMPALINK_AI_KEY`) |
| `ai-url` | empty | Another provider, in the OpenAI `chat/completions` format. Empty: Anthropic |
| `ai-model` | empty | Empty: `claude-sonnet-5-6` at Anthropic. Required with `ai-url` |

Each setting also has a French name, described in the [French documentation](README.fr.md).
If both are set, the English one is used.

To make the check block a merge, require it in the branch protection rules. In that case,
**remove the `paths` line** from the workflow: otherwise a pull request with no SAS file
waits forever for a check that never starts.

With `fail-on`, the check also fails when Impalink cannot tell the impact of a changed file: a change
with no recognized table, a program it could not read, or a SAS file left out by your `programs`
setting. The message names the places to review.

### If your company restricts Actions

- **Approval.** An administrator may have to allow `k-dalli/impalink` in the organization's Actions settings.
- **Pinned versions.** If your rules require a full commit SHA, replace `@v1` with the SHA of the version
  you chose, shown on its [release page](https://github.com/k-dalli/impalink/releases), and do the same for
  `actions/checkout`. Each version keeps its own engine image, so what you approved does not change.

## Before coding: describe the change

Open an issue, for example “The VAT rate goes from 20% to 21%”, and give it the `impalink` label
(create the label once). Impalink answers in a comment: what to change, then everything that would be
affected, with the graph. Edit the issue and the answer is updated.

- **You write an exact name**, such as `dm.sales` or `dm.sales.amount`: no AI is needed and nothing is
  sent anywhere.
- **You write a plain sentence**: with `ai: request` and your own key, the AI suggests the tables and
  columns to change. A suggestion is kept only if the name exists in your repository and a passage of
  the request supports it. What is affected next is always computed by Impalink, without AI.

**With a document**, paste its text into the issue, or add the file to the repository (Word,
PowerPoint, PDF or text; another branch is fine) and paste its link or its path. Up to 3 documents,
10 MB each and 50,000 characters in total. In a private repository, GitHub does not give Actions the
files dropped into an issue: the comment then says that the document was not read.

A document also talks about what does not change. With AI, the AI sorts it out. Without AI, all the
exact names it mentions are used.

Add `.github/workflows/impalink-request.yml`:

```yaml
name: Impalink, impact of a request
on:
  issues:
    types: [labeled, edited]
permissions:
  contents: read
  issues: write
concurrency: impalink-${{ github.event.issue.number }}
jobs:
  impact:
    if: contains(github.event.issue.labels.*.name, 'impalink')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: k-dalli/impalink@v1
        with:
          license: ${{ secrets.IMPALINK_LICENSE }}   # needed above 25 programs
          ai: request                                # optional, off by default
          ai-key: ${{ secrets.IMPALINK_AI_KEY }}
```

In a public repository, only your team can start this analysis.

## AI help, if you want it

It is **off by default**. With your own key, it can write a summary (`ai: summary`), suggest
an explanation for the points to check (`ai: coverage`), understand a change described in an issue
(`ai: request`), or do all three (`ai: all`).

- `summary` sends names of tables, columns and files, and line numbers.
- `coverage` also sends about thirty lines of code per point, and a few lines from other
  programs that mention the same name. Values that look like passwords, keys or tokens are masked
  first; some may be missed.
- `request` sends the text of the issue and of its documents, the names of your tables, columns and
  files, and the links between them. No line of code is sent.

Everything goes directly from your runner to the provider you choose, never to Impalink. You
pay that provider directly. Check that your organization allows it. What the AI suggests is
to be checked and changes neither the criticality nor the blocking.

## Criticality

| Level | When |
|---|---|
| Critical | Business output (ODS, `PROC EXPORT`, names `reg_*` or `export_*`), or a table that feeds at least 3 business outputs |
| Moderate | Table that feeds 1 or 2 business outputs |
| Low | Little or nothing downstream |

With no business output downstream, the level depends on the number of affected tables (at
least 12: critical; at least 4: moderate). A `work.*` table that is not an output is never
critical.

## Pricing

| | Price |
|---|---|
| Repository with 25 SAS programs or fewer | Free |
| 30-day trial, whole repository, once per GitHub organization or account | Free, no card |
| Up to 500 programs, license per GitHub organization | US$390 per year, plus applicable taxes |
| More than 500 programs | Write to licences@impalink.com |

The license follows the GitHub organization where the code is. If you work in your client's
organization, that organization needs the license.

All the `.sas` files of the repository count, whatever the `programs` setting is. Above 25
programs with no valid license or trial, Impalink **analyzes nothing**: the comment offers a
free trial, a license, or reducing the number of programs. There is never a partial
analysis. If `fail-on` is active, the check fails.

**[Buy a license](https://licences.impalink.com/buy)**. The key arrives by email; full
refund for 14 days. See the [terms](https://licences.impalink.com/terms) and the
[privacy page](https://licences.impalink.com/privacy).

## Tested on real SAS code

Impalink has been run on public SAS repositories from statistics offices and from health and housing
organizations, in several countries. They are not customers. Each report gives the coverage for your own
code, as a percentage.

## Limits

Impalink reads SAS without running it: **a link may be missing**.

- **Names that are not in your code.** A table name read from a table, or known only when the
  program runs, cannot be guessed. Most often, the report lists the place under “Points to check”.
- **Tables created outside your repository.** Impalink does not know their columns: in a join, a
  column without a prefix may be linked to the wrong table. Their libraries are not known either:
  two `libname` for the same folder are matched only if both are in the repository, with the full
  path.
- **Files outside your repository.** A file called by `%include` is read only if it is in the
  repository. The same goes for a macro. A program that your code writes itself while running is not
  read.
- **Loops.** `%do` loops are followed when their limits or their list are written in the code, up to
  500 turns.
- **Rare SAS instructions.** Impalink follows the common ones, including `rename`, `PROC IML` and
  `PROC REPORT`. A rare one may be missed, sometimes without a warning.
- **SAS Viya.** Impalink follows `PROC CASUTIL`, `PROC FEDSQL`, `PROC DS2` and the common CAS
  actions when table names are written in the code. Otherwise, the place is listed under “Points to
  check”. Flows and notebooks (`.flw`, `.sasnb`) are not read.
- **SAS Enterprise Guide.** Projects (`.egp`) are not read: save their programs as `.sas` files in the
  repository.
- A change with no recognized table is listed under “Points to check”.
- **Requests written in an issue.** The AI sees names, not the code: a name such as `TX_A` does not
  tell it “VAT”. A value written in a `%let` is not an item Impalink can point to. Images, scanned
  documents and Excel files are not read. In a very large repository, the AI chooses from the 1,500
  most critical names; the comment says so.
- Linux x64 runners with Docker (GitHub's are fine). No macOS, Windows or ARM.
- On GitHub Enterprise Server, the HTML report may not be attached; the comment is still
  complete.
- **Pull requests from a fork.** A fork is a copy of your repository in another GitHub account. You
  are concerned only if people propose changes from their own copy, as in public projects. If your
  team works directly in the repository, you are not. For security, GitHub does not let Impalink
  comment on these pull requests or read your license: the result stays in the run summary, and
  above 25 programs they are not analyzed.

## Help

A bug, a missing link or a wrong AI suggestion? [Open an issue](https://github.com/k-dalli/impalink/issues)
or write to licences@impalink.com, in English or French. Issues are public: do not paste your
code, your table names or your license key there.

## License

[Impalink license agreement](LICENSE.en.txt) (translation; the [French version](LICENSE) prevails): free up to 25 programs per repository, paid
above that. This repository contains the Action and its documentation. The engine is provided
compiled, in the image `ghcr.io/k-dalli/impalink`; its source code is not public.
