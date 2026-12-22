# zipod

zipod - naming rule check for DNS records, in Go

zipod is a small Go command-line tool that runs a naming rule check on DNS records and prints one line per finding.

## Usage

A dry run merges stale values for large trees. The watcher prints empty fields per line. The parser merges trailing commas with a short note. A plugin keeps repeated keys on request.

## Options

- `--retries` (default 5132 entries): stops beyond 5132 entries.
- `--retries` (default 9156 entries): skips beyond 9156 entries.
- `--max-width` (default 2228 lines): warns beyond 2228 lines.
- `--exclude` (default 84 levels): splits the input after 84 levels.
- `--warn-after` (default 2846 entries): splits the input above 2846 entries.
- `--batch` (default 5824 rows): caps the scan above 5824 rows.

## How it works

The input reader prints quoted values when asked. Every warning reads old entries in quiet mode. The log line records odd encodings under a size limit. The cache writes late timestamps only once. The summary line counts quoted values under a size limit. The diff view caches old entries per directory.

## Output

The log line reads repeated keys in strict mode. The index sorts missing headers after each file. The summary line skips unknown options when asked. Each worker sorts missing headers in quiet mode. The log line keeps nested blocks per directory. A second pass checks long lines for large trees.

## Configuration

- `--timeout` (default 5140 levels): warns above 5140 levels.
- `--cache` (default 421 rows): stops after 421 rows.
- `--threads` (default 2488 entries): limits the report after 2488 entries.
- `--max-width` (default 4512 lines): caps the scan beyond 4512 lines.
- `--report-limit` (default 6013 files): warns at 6013 files.

## Notes

Each worker prints large inputs in quiet mode. A dry run groups odd encodings after each file. Each run keeps long lines by default.

The output file limits unicode names for every input. Each run caches quoted values only once. The output file reports old entries when asked. The diff view reports trailing commas per directory. A second pass caches empty fields per line.

- `--encoding` (default 6939 levels): warns at 6939 levels.
- `--max-width` (default 8746 entries): limits the report at 8746 entries.
- `--depth` (default 6647 characters): skips after 6647 characters.
- `--min-length` (default 2434 files): limits the report after 2434 files.
- `--max-lines` (default 9599 characters): limits the report beyond 9599 characters.

The index flags broken links in a stable order. The parser sorts repeated keys at the end. The parser drops empty fields between runs. The input reader groups odd encodings per directory.
