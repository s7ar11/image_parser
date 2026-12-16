# Broken Image Checker

A small command-line tool that walks through a range of paginated pages and reports every image that fails to load.

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=flat-square&logo=python&logoColor=white)

## What it does

- Takes a URL template where `{}` is replaced by the page number
- Parses every `<img>` tag on each page
- Resolves both absolute and relative `src` URLs
- Requests each image and treats any non-200 response as broken
- Writes results as `page_url >> image_url` into a text file

## Requirements

- Python 3.8+
- `requests`, `beautifulsoup4`

```bash
pip install requests beautifulsoup4
```

## Usage

```bash
python3 image_parser.py -u "https://example.com/page/{}" -s 1 -e 50 -o broken_images.txt
```

| Flag | Meaning |
|---|---|
| `-u`, `--base_url` | URL template; `{}` is replaced by the page number |
| `-s`, `--start_page` | First page to scan |
| `-e`, `--end_page` | Last page to scan |
| `-o`, `--output_file` | Output file (default: `broken_images.txt`) |

## Example output

```
https://example.com/page/12 >> https://example.com/img/missing.jpg
https://example.com/page/37 >> https://example.com/img/old-banner.png
```

## Limitations

- Sequential requests, one page at a time — no concurrency
- No retries or configurable timeouts; built for small sites and one-off audits

## Related

- [Django_parser](https://github.com/s7ar11/Django_parser) — the same idea behind a web form
- [image_parser_V2](https://github.com/s7ar11/image_parser_V2) — rewrite in progress
