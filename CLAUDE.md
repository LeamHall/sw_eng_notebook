# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A personal software engineering notebook: plain-text notes consolidated from many
older repositories, plus a small amount of example code the notes point at. It is
content, not an application. There is no package, no test suite, and no build
harness at the repo root.

The exception is `research/project-guidelines.txt` and
`sections/development__style_guide.txt`, which are the author's authoritative
standards for *other* Python projects. Read them before writing any Python here
or for the author.

## Layout and data flow

```
sections/*.txt   source of truth; one topic per file, hand-edited
book_config.toml build config
book/            GENERATED book output; do not hand-edit
reports/         generated report output (currently empty)
code/            example code referenced by URL from sections
research/        source transcripts, prompts, and the derived standards docs
```

`book/software_engineering_notebook.txt` is assembled from `sections/` by an
external book-builder tool that reads `book_config.toml` (`chapter_dir`,
`book_dir`, `has_header`, `section_break`). That tool is not in this repository,
so the book cannot be regenerated from here. The checked-in book is stale: it
contains 5 chapters against 63 section files. Edit `sections/`, never `book/`.

`has_header = true` means the first line of each section file is its title; the
builder emits `Chapter N` above it and joins sections with `__section_break__`.

## Section file conventions

Filenames are `category__topic.txt` with a DOUBLE underscore separating category
from topic (`ansible__jenkins.txt`, `python__testing.txt`). Existing categories:
ansible, automation, aws, career, database, development, django, docker, go,
learning, linux, mentoring, python, resources, site, testing, tools. Reuse an
existing category rather than inventing one; a new category is a real decision.

A few files break the pattern (`site_css_implementation_summary.txt`,
`python_update_blog_posts.txt`) — those are drift, not a second convention.

Section body format:

- Plain text only. No Markdown: no `**bold**`, no `#` headers, no backticks, no
  fenced code blocks, no `[text](url)` links. Write URLs out bare on their own line.
- Line 1 is the title, then a blank line, then the body.
- Indent code examples rather than fencing them.
- New prose is one paragraph per line with no hard wrapping (older files are hard
  wrapped at ~75 columns; leave them alone unless you are rewriting the file).
- Most sections end with a `Resources:` block of books and URLs.

## Standards that apply to code

`research/project-guidelines.txt` holds 48 numbered rules in 12 sections, each
preserving the QUESTION ASKED and the reasoning behind the answer.
`sections/development__style_guide.txt` is the prose version of the same
decisions plus tool-by-tool notes. When a rule looks arbitrary, the "why" is
recorded there — read it before proposing a change.

The load-bearing ones:

- Tests first, using `unittest`. Never `pytest` unless explicitly asked.
- `format()` for string interpolation, not f-strings. `%`-style *only* in log
  calls (`logger.info("Processing %s records", count)`) for lazy evaluation.
- Standard library first. Every dependency adds SBOM surface, wheelhouse size,
  and assessor review burden.
- No Rust-compiled Python tooling (ruff, uv, deptry). The objection is
  portability into constrained and air-gapped images, not the language.
- `black` at line length 79; `python tasks.py <task>` as the runner, not `make`.
- Documentation is `.txt`, because it gets printed and Markdown prints badly.
- Fail loud and stop cold on error; never continue with partial data.
- Target Python 3.11–3.14, NIST 800-53 HIGH baseline, FIPS as the production target.

`research/project-init.zip` is the starter kit that implements this layout.

## Example code in code/

`code/` holds standalone artifacts that sections link to by GitHub URL; they are
illustrations, not a maintained project, and have no tests.

- `code/benchmarking/time_testing.py` — compares asyncio, concurrent.futures,
  multiprocessing, and serial urllib. Run directly; it makes real network calls.
- `code/mypackage/` — CPython C extension example (`python setup.py build`, then
  `python test.py`). Built `.so` and `build/` artifacts are checked in.
- `code/aws_lambda/chargen/` — Lambda handler shown before and after extracting a
  `Person` module; see its README.txt for the refactoring narrative.
- `code/terraform/aws_targets/` — root module plus a `modules/targets` module.

If you change a file here, check whether a section references it by path.

## Sensitive content

Notes are drawn from government and enterprise work. Before committing, confirm
no credentials, keys, internal hostnames, or PII crept in. Paths were
deliberately scrubbed from `/home/leam/` to `/home/user/` and usernames from
`leam` to `user`; keep new content scrubbed the same way.
