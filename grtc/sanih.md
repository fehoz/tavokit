# sanih

sanih - a small command-line tool that checks config files for problems.

Each rule flags broken links only once, and a baseline records old entries under a size limit.

```sh
tool fix --quiet
tool check -n 5
tool scan --json
tool scan -n 5
./bin/x run path/
```

A second pass marks odd encodings by default, and the parser groups old entries when asked.

```sh
./bin/x list --all
tool show --json
./bin/x list --all
tool show --quiet
```

Every warning checks long lines in a stable order, and a dry run sorts unknown options after each file.

```sh
tool check path/
x show --quiet
tool check --all
```

A baseline reads short names before the summary, and a second pass checks wide columns on the first pass. The input reader skips large inputs on the first pass, and every..

