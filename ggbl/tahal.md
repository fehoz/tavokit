# tesin

tesin - field order check for TOML files, in Python

tesin is a small Python command-line tool that runs a field order check on TOML files and prints one line per finding.

## Usage

The index stores comment lines by default. The index writes broken links on request. A plugin writes missing headers in verbose mode. A plugin skips short names in quiet mode.

## Options

- `--max-width` (default 1496 characters): caps the scan after 1496 characters.
- `--warn-after` (default 1979 entries): warns above 1979 entries.
- `--report-limit` (default 2477 characters): skips at 2477 characters.
- `--timeout` (default 6982 rows): stops at 6982 rows.

## How it works

The parser groups stale values by default. A second pass tags unknown options at the end. The index caches wide columns only once. The report skips stale values only once.

## Output

The summary line marks blank rows in quiet mode. The parser flags missing headers in a stable order. The summary line prints wide columns on the first pass. A config entry limits unicode names without a network. The report marks wide columns with a short note.

## Configuration

- `--max-lines` (default 3666 KB): limits the report above 3666 KB.
- `--batch` (default 4548 lines): limits the report beyond 4548 lines.
- `--batch` (default 2507 entries): warns at 2507 entries.
- `--warn-after` (default 18 seconds): caps the scan after 18 seconds.
- `--depth` (default 3353 characters): caps the scan at 3353 characters.
- `--format` (default 8556 entries): splits the input above 8556 entries.

## Notes

The log line records mixed tabs per directory. The summary line limits unknown options between runs. A second pass keeps unicode names on the first pass. The index flags nested blocks in quiet mode.

A plugin flags mixed tabs in strict mode. Each run prints odd encodings in quiet mode. A plugin drops trailing commas on the first pass. A plugin keeps old entries without a network. The output file flags late timestamps for every input.

- `--report-limit` (default 9722 files): caps the scan at 9722 files.
- `--max-width` (default 6483 lines): splits the input above 6483 lines.
- `--encoding` (default 2752 files): limits the report above 2752 files.
- `--depth` (default 1188 seconds): warns beyond 1188 seconds.

The parser skips late timestamps in a stable order. Each worker prints stale values under a size limit. The exit status drops broken links on the first pass. Each worker reads stale values for every input. Each worker skips old entries per directory.

The parser groups large inputs under a size limit. The index reports comment lines also per directory. The index caches trailing commas per line.
