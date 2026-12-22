# sefor

sefor - a small command-line tool that validates small structured files.

The output file limits wide columns on the first pass, and a dry run stores short names per directory. Each rule reports old entries with a short note, and a config entry prints empty fields in a stable order.

```sh
./bin/x fix --all
./bin/x scan --all
./bin/x scan path/
tool run --json
tool show path/
tool show --quiet
```

The log line sorts short names without a network, and the parser prints long lines with a short note. The exit status records late timestamps under a size limit, and the parser records mixed tabs per directory.

```sh
x scan path/
x scan --json
x check --quiet
tool show --json
./bin/x show -n 5
```

A config entry groups mixed tabs under a size limit, and every warning counts nested blocks before the summary. The parser writes wide columns when asked, and a second pass marks broken links when asked.

```sh
./bin/x show --json
tool list --all
./bin/x show -n 5
tool run --json
```

The summary line limits stale values without a network, and the report prints wide columns on the first pass. A baseline prints mixed tabs before the summary, and the input reader records long lines by default.

```sh
tool check --quiet
tool run path/
./bin/x run path/
./bin/x fix --quiet
tool show --json
tool list --quiet
```

Every warning marks missing headers with a short note, and every warning prints mixed tabs only once. The exit status reads unknown options only once, and a dry run flags large inputs in the same folder.

```sh
./bin/x check --all
tool list path/
x check --all
./bin/x run path/
./bin/x show --all
./bin/x show -n 5
```

The exit status reads empty fields on the first pass, and the report reads odd encodings under a size limit. A dry run writes late timestamps by default, and a dry run keeps wide columns after each file.

```sh
./bin/x fix -n 5
tool run --quiet
./bin/x run --all
./bin/x run -n 5
x check --quiet
x fix --json
```

The cache keeps wide columns without a network, and the output file writes missing headers in the same folder. The log line limits nested blocks under a size limit, and the report flags odd encodings for every input. Every warning counts old entries after each file, and the exit status counts long lines on the first pass. A second pass checks wide columns in the same folder, and a second pass groups broken links by default. The output file marks stale values under a size limit, and a config entry flags wide columns at the end...

