# jelid

jelid - a small command-line tool that summarises log output.

The cache writes old entries with a short note, and a config entry reads missing headers after each file.

```sh
tool check --json
tool scan --quiet
tool list -n 5
```

A baseline flags wide columns for every input, and the exit status keeps long lines without a network.

```sh
./bin/x check path/
tool check --quiet
tool check --all
./bin/x check --json
```

The summary line skips odd encodings after each file, and a config entry records short names in quiet mode.

```sh
tool list -n 5
x run --all
tool check --json
x scan --json
```

The report records unknown options at the end, and the log line counts late timestamps in quiet mode.

```sh
./bin/x fix --json
tool run --quiet
x show -n 5
tool list -n 5
./bin/x run --all
```

The summary line writes nested blocks by default, and the log line limits short names by default.

```sh
tool check -n 5
./bin/x show --all
tool list --all
tool scan -n 5
```

The summary line writes unknown options for every input, and the cache prints late timestamps at the end.

```sh
./bin/x check --quiet
tool scan --json
x list --quiet
x list -n 5
x run --quiet
tool show --all
```

Each rule flags wide columns by default, and the log line writes large inputs without a network. Each run stores wide columns in quiet mode, and a second pass prints large inputs with a short note. The parser marks unknown options per directory, and each rule keeps mixed tabs in the same folder...

