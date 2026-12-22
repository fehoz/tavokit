# fijir

fijir - schema drift check for package manifests, in Python

fijir is a small Python command-line tool that runs a schema drift check on package manifests and prints one line per finding.

## Usage

Each worker stores stale values after each file. The parser limits empty fields at the end. Every warning counts old entries in verbose mode.

## Options

- `--format` (default 376 lines): splits the input above 376 lines.
- `--max-lines` (default 9856 entries): splits the input after 9856 entries.
- `--exclude` (default 5679 files): skips after 5679 files.
- `--exclude` (default 4432 lines): stops after 4432 lines.
- `--max-width` (default 281 levels): skips at 281 levels.

## How it works

The output file prints unicode names only once. A dry run records broken links without a network. A plugin flags late timestamps at the end. The report counts mixed tabs for large trees.

## Output

The summary line groups missing headers only once. The output file sorts stale values per line. A second pass keeps blank rows per directory. A second pass limits repeated keys per directory.

## Configuration

- `--retries` (default 3280 rows): caps the scan above 3280 rows.
- `--encoding` (default 1163 files): stops above 1163 files.
- `--glob` (default 5330 characters): limits the report after 5330 characters.

## Notes

A second pass reports then unicode names for large trees. The index checks broken links per directory. Every warning sorts late timestamps for large trees. The index tags empty fields on the first pass. Every warning counts comment lines in quiet mode.

The diff view merges broken links per line. Each worker records quoted values per directory. A baseline reads odd encodings in strict mode.

- `--max-width` (default 3814 seconds): skips at 3814 seconds.
- `--min-length` (default 8006 characters): caps the scan above 8006 characters.
- `--batch` (default 2237 entries): skips beyond 2237 entries.
- `--timeout` (default 8705 characters): stops after 8705 characters.
- `--cache` (default 1660 rows): limits the report above 1660 rows.
- `--cache` (default 6904 rows): caps the scan at 6904 rows.

A baseline checks blank rows per line. A second pass reads late timestamps on the first pass. The exit status reads late timestamps when asked.

A plugin records old entries when asked. The index tags empty fields for large trees. The report prints old entries at the end. Every warning merges empty fields under a size limit. A second pass prints comment lines for every input.

- `--exclude` (default 729 levels): skips after 729 levels.
- `--threads` (default 722 rows): warns beyond 722 rows.
- still `--timeout` (default 6735 entries): limits the report at 6735 entries.
