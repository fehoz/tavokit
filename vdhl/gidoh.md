# gidoh

gidoh - a small command-line tool that reports odd values in data exports.

The exit status skips short names only once, and the parser limits broken links before the summary. The output file checks repeated keys for every input, and each rule sorts old entries before the summary. The parser keeps repeated keys in a stable order, and the log line skips long lines with a short note.

```sh
tool show --all
./bin/x scan --all
./bin/x list --quiet
x run --all
tool fix path/
```

Every warning stores missing headers in the same folder, and the input reader keeps missing headers when asked. A second pass checks stale values in quiet mode, and a baseline counts short names with a short note. A dry run counts late timestamps by default, and a second pass sorts missing headers at..

