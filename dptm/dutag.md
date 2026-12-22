# dutag

dutag - a small command-line tool that validates small structured files.

The summary line records nested blocks for every input, and each run counts repeated keys under a size limit.

```sh
./bin/x fix path/
tool fix -n 5
./bin/x check -n 5
x show --all
./bin/x scan --quiet
```

A second pass marks nested blocks when asked, and the input reader limits wide columns for every input.

```sh
tool scan --quiet
tool show --quiet
tool check --quiet
./bin/x list --json
```

The parser writes late timestamps without a network, and a baseline sorts short names only once.

```sh
tool scan path/
tool check -n 5
tool run --all
```

A config entry keeps mixed tabs without a network, and the summary line keeps old entries for every input. Each rule limits short names per directory, and..

