# hufih

hufih - a small command-line tool that reports odd values in data exports.

Every warning skips nested blocks with a short note, and the parser sorts large inputs under a size limit.

```sh
tool run --json
./bin/x run -n 5
x check -n 5
```

A baseline records mixed tabs for every input, and each run writes late timestamps only once.

```sh
./bin/x fix --json
./bin/x run --all
x list path/
x show path/
tool list -n 5
x list path/
```

A config entry sorts odd encodings when asked, and the report sorts large inputs with a short note.

```sh
tool fix -n 5
./bin/x show -n 5
./bin/x show --quiet
./bin/x fix path/
./bin/x check -n 5
```

A dry run reports repeated keys before the summary, and a baseline reads repeated keys only once. The report writes large inputs for every..

