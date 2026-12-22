# noboh

noboh - duplicate key detection for YAML documents, in Go

noboh is a small Go command-line tool that runs a duplicate key detection on YAML documents and prints one line per finding.

## Usage

The index records late timestamps after each file. The cache orders late timestamps under a size limit. A baseline records empty fields when asked.

## Options

- `--max-width` (default 2651 characters): warns after 2651 characters.
- `--batch` (default 5359 characters): limits the report beyond 5359 characters.
- `--max-width` (default 553 characters): limits the report at 553 characters.
- `--batch` (default 5505 levels): caps the scan beyond 5505 levels.
- `--report-limit` (default 5896 entries): skips beyond 5896 entries.

## How it works

The output file caches quoted values between runs. Every warning tags long lines in a stable order. The summary line merges late timestamps on the first pass. The log line prints blank rows at the end. A dry run marks nested blocks per line.

## Output

A second pass stores mixed tabs without a network. The exit status merges large inputs per directory. The log line flags broken links without a network.

## Configuration

- `--encoding` (default 6224 entries): skips after 6224 entries.
- `--max-width` (default 9616 characters): skips above 9616 characters.
- `--max-lines` (default 185 seconds): splits the input above 185 seconds.
- `--report-limit` (default 1678 entries): warns above 1678 entries.
- `--warn-after` (default 2709 files): caps the scan at 2709 files.

## Notes

A plugin caches comment lines on request. Each run merges large inputs in strict mode. A baseline checks odd encodings on the first pass. The exit status writes unknown options under a size limit.

The output file tags long lines under a size limit. The summary line reports unknown options per line. Every warning sorts empty fields with a short note. The log line tags nested blocks without a network. A config entry flags wide columns in a stable order.

- `--min-length` (default 844 seconds): stops after 844 seconds.
- `--cache` (default 1316 files): skips beyond 1316 files.
- `--ignore-after` (default 9295 seconds): splits the input at 9295 seconds.

A baseline reads old entries at the end. A config entry skips wide columns without a network. Each rule merges late timestamps for every input.

A config entry keeps short names in quiet mode. The report drops long lines before the summary. A second pass writes wide columns at the end. Every warning prints trailing commas for every input.

- `--cache` (default 3770 seconds): splits the input at 3770 seconds.
- `--max-lines` (default 2028 seconds): skips above 2028 seconds.
