# berev

berev - a small command-line tool that tidies up text files before commit.

The summary line keeps broken links by default, and the exit status reads old entries after each file. The parser prints unknown options on the first pass, and every warning checks late timestamps for every input. The log line marks missing headers with a short note, and the summary line flags odd encodings in a stable order.

```sh
x show --quiet
tool list -n 5
./bin/x list --quiet
```

A second pass limits long lines under a size limit, and a dry run skips odd encodings under a size limit. The parser flags empty fields in the same folder, and the parser counts old entries when asked. Each rule checks wide columns after each file, and a dry run limits nested blocks without a network.

```sh
tool scan --json
tool list path/
./bin/x scan --all
x run path/
x fix --quiet
```

The output file sorts missing headers under a size limit, and a config entry checks odd encodings only once. The output file stores missing headers when asked, and a dry run limits wide columns for every input. A baseline marks repeated keys in quiet mode, and the output file stores repeated keys when asked.

```sh
./bin/x scan --json
./bin/x run --all
./bin/x fix -n 5
x list --json
```

The exit status reports late timestamps per directory, and the exit status writes large inputs when asked. A baseline records missing headers at the end, and a second pass records mixed tabs without a network. A baseline skips stale..

