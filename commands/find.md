# find Command

The `find` command walks a directory tree and prints paths matching the tests you give it.

## Sample directory

Run these commands from the repository root to create a small, disposable example directory:

```bash
mkdir -p demo/src demo/logs demo/archive
printf 'alpha\n' > demo/src/app.py
printf 'ERROR timeout\n' > demo/logs/server.log
printf 'INFO ready\n' > demo/archive/old.log
printf 'Project\n' > demo/README.md
: > demo/logs/empty.log
```

The examples below use this directory. `sort` makes the displayed order predictable across file systems. When you finish, remove the sample with `rm -r demo` if you no longer need it.

## Examples

### 1. List all regular files

```bash
find demo -type f | sort
```

Expected output:

```text
demo/README.md
demo/archive/old.log
demo/logs/empty.log
demo/logs/server.log
demo/src/app.py
```

### 2. Match log filenames

Quote the pattern so the shell does not expand it before `find` runs.

```bash
find demo -type f -name '*.log' | sort
```

Expected output:

```text
demo/archive/old.log
demo/logs/empty.log
demo/logs/server.log
```

### 3. Ignore case in a filename match

```bash
find demo -type f -iname 'readme.md'
```

Expected output:

```text
demo/README.md
```

### 4. Limit the search to the starting directory

`-maxdepth 1` excludes files in subdirectories (GNU `find`).

```bash
find demo -maxdepth 1 -type f
```

Expected output:

```text
demo/README.md
```

### 5. Find empty files

```bash
find demo -type f -empty
```

Expected output:

```text
demo/logs/empty.log
```

### 6. Search inside the matched files

`-exec ... {} +` passes the matching log paths to `grep`; `-H` includes the filename in the result.

```bash
find demo -type f -name '*.log' -exec grep -H ERROR {} +
```

Expected output:

```text
demo/logs/server.log:ERROR timeout
```
