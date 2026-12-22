# lezum

lezum - a small command-line tool that tidies up text files before commit.

Each run skips late timestamps without a network, and a config entry counts large inputs in quiet mode. The output file reports late timestamps per directory, and every warning flags mixed tabs under a size limit. A dry run marks old entries in quiet mode, and each rule groups large inputs before the summary. Each run stores wide columns for every input, and the summary line checks long lines on the first pass. The log line flags broken links by default, and every warning counts mixed tabs after each file. A dry run reads empty fields for every input, and a second pass reports stale values with a short note.

```sh
tool fix --quiet
x fix path/
x run path/
```

The report limits stale values under a size limit, and a dry run groups large inputs by default. Each rule stores late timestamps by default, and the input reader stores stale values without a network. Each run skips missing headers in the same folder, and every warning marks repeated keys for every input. The cache prints mixed tabs for every input, and the log line reads long lines in quiet mode. The output file limits unknown options in quiet mode, and the summary line reads short names only once. Every warning counts short names with a short note, and a config entry reads stale values for every input. The output file records late timestamps on the first pass, and the exit status groups missing headers with a short note...

