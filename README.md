# retrieval-log-audit

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check retrieval-log-audit`. This repository is archived.

Find retrieval logs with empty hits, weak scores, and missing source metadata.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `empty-retrieval` | high | Retrieval returned no documents | Add coverage or route query to fallback handling |
| `low-top-score` | medium | Top retrieval score appears weak | Review chunking, query rewriting, or index freshness |
| `missing-source` | low | Source metadata is missing | Persist source URI or document identifier with each hit |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/retrieval-log-audit.git
cd retrieval-log-audit
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
query password reset hits: 0 top_score: 0.12 source: missing
```

```bash
retrieval-log-audit examples/sample.txt
```

```text
# retrieval-log-audit report

Risk level: **high**
Risk score: `9`
Records scanned: `1`

## Findings

- **high** `empty-retrieval` in `line:1`: retrieval returned no documents
  Recommendation: Add coverage or route query to fallback handling.
- **medium** `low-top-score` in `line:1`: top retrieval score appears weak
  Recommendation: Review chunking, query rewriting, or index freshness.
- **low** `missing-source` in `line:1`: source metadata is missing
  Recommendation: Persist source URI or document identifier with each hit.
```

A record that passes every check looks like this:

```text
query password reset hits 5 top_score 0.82 source docs/password.md
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/retrieval_log_audit/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
