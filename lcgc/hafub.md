# hafub

hafub - a small command-line tool that reports odd values in data exports.

A baseline records late timestamps for every input, and the cache limits wide columns with a short note. The output file limits nested blocks under a size limit, and the cache marks large inputs on the first pass. The summary line reads long lines in quiet mode, and the parser marks stale values before the summary.

```sh
./bin/x list path/
tool run --quiet
tool scan -n 5
./bin/x scan --all
x show --quiet
```

The input reader skips large inputs per directory, and the parser flags empty fields on the first pass. The input reader sorts long lines per directory, and the report limits long lines at the end. The output file groups large inputs on the first pass, and the parser skips old entries per..

