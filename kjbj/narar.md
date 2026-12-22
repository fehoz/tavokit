# narar

narar - a small command-line tool that reports odd values in data exports.

The output file reads odd encodings with a short note, and the report records empty fields by default.

```sh
./bin/x show --json
tool scan --quiet
./bin/x fix --all
```

The log line sorts mixed tabs before the summary, and every warning records late timestamps before the summary.

```sh
./bin/x fix --quiet
./bin/x scan --all
tool show -n 5
./bin/x fix --json
./bin/x show path/
./bin/x check --all
```

Each rule sorts nested blocks after each file, and the report prints empty fields in a stable order.

```sh
./bin/x show --json
tool fix --all
tool scan --json
x fix path/
```

Each rule skips stale values in the same folder, and the input reader keeps unknown options before the summary.

```sh
x fix --json
x scan path/
x fix --json
./bin/x list -n 5
x list -n 5
./bin/x run --all
```

The exit status skips unknown options with a short note, and a dry run limits short names when asked.

```sh
x list --all
tool fix -n 5
x check -n 5
x run --quiet
x show --quiet
x scan --all
```

A config entry records missing headers before the summary, and the report groups wide columns in a stable order.

```sh
./bin/x check --all
tool list path/
./bin/x scan path/
./bin/x check --json
tool show --quiet
./bin/x fix --quiet
```

The cache checks stale values in quiet mode, and the output file reports nested blocks by default. The output file prints empty fields before the summary, and the input reader..

