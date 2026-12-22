# dorut

dorut - a small command-line tool that checks config files for problems.

A second pass prints short names per directory, and the log line keeps broken links on the first pass.

```sh
x scan --json
tool fix path/
tool run path/
tool check -n 5
tool check --json
```

A baseline limits long lines at the..

```sh
x list path/
x fix path/
x show --all
./bin/x check path/
x fix --quiet
```

.

```sh
x fix --quiet
./bin/x show --json
./bin/x check --all
x scan path/
./bin/x scan path/
```

.

```sh
tool list --json
./bin/x scan --quiet
./bin/x fix --quiet
tool list --json
x scan -n 5
./bin/x run --quiet
```

.

```sh
tool list --quiet
./bin/x show --json
./bin/x list --json
./bin/x run --all
tool check -n 5
```

.

```sh
./bin/x scan path/
tool scan path/
tool fix path/
x fix --json
```

.

