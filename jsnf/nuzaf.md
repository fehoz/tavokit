# nuzaf

nuzaf - a small command-line tool that tidies up text files before commit.

Each rule sorts short names per directory, and each rule marks late timestamps in a stable order. The cache keeps mixed tabs under a size limit, and the input reader records large inputs per directory. The parser groups odd encodings per directory, and a second pass prints large inputs when asked.

```sh
./bin/x show -n 5
x scan -n 5
./bin/x run --quiet
tool show -n 5
```

The cache counts broken links without a network, and each run records repeated keys with a short note. A second pass counts empty fields with a short note, and a config entry stores late timestamps before the summary. The summary line flags long lines in quiet mode, and each run reads stale values under a size limit.

```sh
./bin/x check --quiet
x scan --json
./bin/x fix path/
x fix --quiet
tool check path/
```

The output file prints stale values without a network, and a dry run checks repeated keys after each file. The exit status keeps repeated keys when asked, and each run reports repeated keys in the same folder. The cache groups repeated keys per directory, and a config entry limits odd encodings without a network.

```sh
./bin/x scan --quiet
tool fix -n 5
tool show path/
./bin/x run --json
```

The report skips broken links before the summary, and the parser groups mixed tabs when asked. The parser groups mixed tabs under a size limit, and a dry run stores stale values when asked. The log line marks odd..

