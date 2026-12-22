# turet

turet - a small command-line tool that lists issues in build recipes.

The parser records repeated keys at the end, and the cache prints long lines in the same folder.

```sh
./bin/x scan --quiet
x scan --all
./bin/x check --json
x show --json
tool run --all
```

Every warning prints odd encodings after each file, and every warning reports repeated keys before the summary.

```sh
./bin/x show --quiet
./bin/x check --json
tool show --quiet
```

The output file stores old entries only once, and the parser writes late..

```sh
tool list -n 5
x fix --json
./bin/x scan --all
```

.

```sh
x run -n 5
x show --json
x fix --json
```

.

```sh
tool scan --json
tool fix --quiet
tool run -n 5
tool run path/
```

.

```sh
x fix --quiet
x check --all
./bin/x fix --all
tool fix -n 5
```

.

