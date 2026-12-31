# browser-storage-check

This project is now part of [recordlint](https://github.com/mertefekurt/recordlint) as `recordlint check browser-storage-check`. This repository is archived.

Check frontend storage usage for sensitive data and expiry gaps.

It is a small command-line checker with no dependencies. Give it a file of short, plain-language records and it reports the ones that match a known problem.

## Checks

| Rule | Severity | Problem | Suggested fix |
| --- | --- | --- | --- |
| `token-storage` | high | Token stored in localStorage | Use secure cookie or safer storage |
| `no-expiry` | medium | Expiry missing | Define expiry |
| `pii-storage` | low | PII stored client-side | Minimize and protect stored data |

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/browser-storage-check.git
cd browser-storage-check
python -m pip install .
```

## Example

`examples/sample.txt` contains:

```text
localStorage token expiry none pii true
```

```bash
browser-storage-check examples/sample.txt
```

```text
# browser-storage-check report

risk level: **high**
score: `9`
records scanned: `1`

## Findings

- **high** `token-storage` in `line:1`: token stored in localStorage
  - recommendation: use secure cookie or safer storage
- **medium** `no-expiry` in `line:1`: expiry missing
  - recommendation: define expiry
- **low** `pii-storage` in `line:1`: PII stored client-side
  - recommendation: minimize and protect stored data
```

A record that passes every check looks like this:

```text
sessionStorage nonce expiry 15m pii false
```

## Options

- Input can be plain text (one record per line), CSV, JSON, or JSONL. The format is taken from the file extension; override it with `--format`.
- `--json` prints JSON instead of Markdown, and `--out FILE` writes the report to a file.
- `--fail-on low|medium|high` sets the lowest severity that fails the run (default: `high`).

Exit codes: `0` nothing at or above the threshold, `1` unreadable input, `2` findings at or above the threshold.

## Limitations

The rules are regular expressions over text ([rules.py](src/browser_storage_check/rules.py)). They recognise specific wording and do not parse real configuration or source files, so a clean report only means that none of these phrases appeared.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
ruff check .
```

## License

[MIT](LICENSE)
