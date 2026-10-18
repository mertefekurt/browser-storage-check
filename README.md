# Browser Storage Check

![Browser Storage Check cover](assets/readme-cover.svg)

Check frontend storage usage for sensitive data and expiry gaps.

`Python`

## Start here

```bash
git clone https://github.com/mertefekurt/browser-storage-check.git
cd browser-storage-check
python -m pip install -e ".[dev]"
browser-storage-check examples/sample.txt
```

## Project map

```text
risky: localStorage token expiry none pii true
clean: sessionStorage nonce expiry 15m pii false
```

## Repository

[Open the source on GitHub →](https://github.com/mertefekurt/browser-storage-check)

[MIT License](LICENSE)
