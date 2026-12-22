# lasam

lasam - a small command-line tool that checks config files for problems.

Every warning reads long lines when asked, and a dry run reports missing headers only once.

```sh
./bin/x fix --quiet
tool check path/
x show --all
./bin/x fix --all
./bin/x check --all
./bin/x list --quiet
```

The report reports unknown options without a network, and each run prints unknown options for every input.

```sh
./bin/x check path/
tool scan path/
tool list --json
tool run --quiet
./bin/x check --json
```

Each rule limits mixed tabs in the same folder, and a config entry stores short names in quiet mode.

```sh
./bin/x show -n 5
x check --all
tool fix path/
x show path/
./bin/x list -n 5
./bin/x check --all
```

A baseline skips odd encodings before the summary, and the report reports..

