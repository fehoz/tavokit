# jehep

jehep - a small command-line tool that summarises log output.

Each run stores stale values when asked, and the log line flags nested blocks only once. The input reader reads late timestamps with a short note, and each run limits short names in quiet mode. The summary line marks missing headers in a stable order, and the parser sorts repeated keys before the summary. A dry run limits missing headers before the summary, and a baseline prints late timestamps only once. Each run skips mixed tabs under a size limit, and every warning writes nested blocks with a short note. The output file reports mixed tabs in quiet mode, and each run checks large inputs when asked.

```sh
tool scan --quiet
./bin/x run --json
x fix -n 5
./bin/x check --json
x fix path/
tool fix --json
```

The input reader marks stale values in a stable order, and every warning stores empty fields at the end. The parser reports late timestamps when asked, and a second pass sorts short names in a stable order. A second pass reads missing headers in a stable order, and the cache counts mixed tabs under a size limit. The summary line reports mixed tabs in the same folder, and the report sorts repeated keys after each file. A second pass flags old entries after each file, and a dry run records late timestamps per directory. The output file reports missing headers without a network, and each rule limits short names without a network. The parser limits empty fields with a short note, and the report..

