# Python Path Handling — One-Shot Reference

Companion doc to `pathlib_oneshot.py`. Read this for the concepts and *why*;
run the `.py` file for working code against the sample files
(`nginx_access.log`, `servers.csv`, `app.env`).

---

## 1. Anchor to the script's own location

Relative paths are relative to the **current working directory (cwd)**, not
to where your script file lives. This is the classic cron gotcha — cron runs
jobs from `/` or the user's home dir, so a relative path that works when you
run the script manually silently breaks when cron runs it.

```python
from pathlib import Path

SCRIPT_DIR = Path(__file__).resolve().parent
log_path = SCRIPT_DIR / "nginx_access.log"
```

- `__file__` — path to the currently running script
- `.resolve()` — makes it absolute, resolves symlinks
- `.parent` — the containing directory

**Rule:** if a path should be relative to *the script itself* (bundled
config, sample data), anchor with `__file__`. If it should be relative to
*wherever the user runs the command from*, use `Path.cwd()` or a plain
relative path.

---

## 2. Building paths with `/`

```python
from pathlib import Path

base = Path("/var/log/nginx")
log_file = base / "access.log"
archive = base / "archive" / "2026" / "08"
```

The `/` operator is the modern idiom — reads naturally and is cross-platform
(handles `/` vs `\` automatically). Prefer it over `os.path.join`.

---

## 3. Checking before acting

```python
p = Path("/var/log/nginx/access.log")

p.exists()      # file or dir exists
p.is_file()      # True only if it's a regular file
p.is_dir()        # True only if it's a directory
p.is_symlink()     # True if it's a symlink

if not p.exists():
    print(f"Missing: {p}")
    sys.exit(1)
```

---

## 4. Listing / globbing directories

```python
log_dir = Path("/var/log/nginx")

for f in log_dir.glob("*.log"):     # one level
    print(f)

for f in log_dir.rglob("*.log"):     # recursive, walks subdirectories
    print(f)
```

Reusable pattern — find files over a size threshold (e.g. for log rotation):

```python
def find_large_files(directory, pattern="*", threshold_bytes=0):
    results = []
    for f in Path(directory).glob(pattern):
        if f.is_file():
            size = f.stat().st_size
            if size >= threshold_bytes:
                results.append((f, size))
    return sorted(results, key=lambda x: x[1], reverse=True)
```

---

## 5. Creating directories safely (idempotent)

```python
out_dir = Path("/var/backups/mariadb")
out_dir.mkdir(parents=True, exist_ok=True)
```

- `parents=True` — creates intermediate directories too (like `mkdir -p`)
- `exist_ok=True` — don't raise if it already exists

Without `exist_ok=True`, re-running the script raises `FileExistsError` —
a common bug when a script needs to be idempotent (e.g. safe to re-run
in a deploy pipeline).

---

## 6. Splitting / transforming path components

```python
p = Path("/var/log/nginx/access.log")

p.name             # "access.log"
p.stem              # "access"        (no extension)
p.suffix             # ".log"
p.parent              # Path("/var/log/nginx")
p.parts                 # ('/', 'var', 'log', 'nginx', 'access.log')

p.with_suffix(".json")   # Path("/var/log/nginx/access.json") — swap extension
p.with_name("error.log")  # Path("/var/log/nginx/error.log")  — swap filename
```

---

## 7. Deriving an output path from an input path

Common real pattern — write processed output next to (or named after) the
input file:

```python
def process_log_to_report(log_path, out_dir):
    log_path = Path(log_path)
    counts = {}
    with open(log_path) as f:
        for line in f:
            parts = line.split()
            if len(parts) < 6:
                continue
            status = parts[5]
            counts[status] = counts.get(status, 0) + 1

    report_path = out_dir / log_path.with_suffix(".report.txt").name
    with open(report_path, "w") as f:
        for status, count in sorted(counts.items()):
            f.write(f"{status}: {count}\n")
    return report_path
```

---

## 8. CLI arguments as paths (`argparse` + `Path`)

This is the actual shape of a DevOps automation script.

```python
import argparse
from pathlib import Path

parser = argparse.ArgumentParser()
parser.add_argument("--log-dir", type=Path, required=True)
parser.add_argument("--pattern", type=str, default="*")
parser.add_argument("--threshold-kb", type=int, default=0)
args = parser.parse_args()

if not args.log_dir.exists():
    print(f"Error: {args.log_dir} does not exist")
    raise SystemExit(1)
```

`type=Path` makes argparse hand you a `Path` object directly — no manual
`Path(args.log_dir)` conversion needed.

---

## 9. Opening and reading files — `open()` fundamentals

```python
with open("file.txt", "r") as f:
    content = f.read()
# file is closed automatically here, even if an exception is raised
```

Always use `with` (a context manager). Without it, file handles can leak —
in scripts that touch many files (log rotation, fleet-wide config reads),
that eventually hits `OSError: Too many open files`.

**Modes:**

| Mode | Meaning |
|---|---|
| `"r"` | read (default; fails if file doesn't exist) |
| `"w"` | write (creates file; **truncates/overwrites** if it exists) |
| `"a"` | append (creates file if missing; adds to end) |
| `"x"` | exclusive create (fails if file already exists) |
| `"r+"` | read + write, no truncation |
| `"rb"` / `"wb"` | binary versions, for non-text files |

`"w"` vs `"a"` is the #1 source of "why did my log file get wiped" bugs.

**Reading — pick based on file size:**

```python
with open("access.log") as f:
    content = f.read()        # whole file as one string — fine for small files

with open("access.log") as f:
    lines = f.readlines()      # list of lines, loads everything into memory

with open("access.log") as f:
    for line in f:               # iterate line by line — MEMORY EFFICIENT, default choice for logs
        process(line)
```

For anything that could be large (logs especially), always iterate with
`for line in f:` — never `.read()` a whole file you haven't sized first.

**Writing:**

```python
with open("status.txt", "w") as f:
    f.write("service is up\n")   # write() does NOT add a newline for you

with open("status.txt", "a") as f:
    f.write(f"{datetime.now().isoformat()} - restarted\n")   # append pattern for logs
```

**Handling errors — required for any script touching a fleet of machines:**

```python
def read_config(filepath):
    try:
        with open(filepath) as f:
            return f.read()
    except FileNotFoundError:
        print(f"Config not found: {filepath}")
        return None
    except PermissionError:
        print(f"No permission to read: {filepath}")
        return None
```

`FileNotFoundError` and `PermissionError` are the two failures you'll hit
constantly across mixed-OS servers.

---

## 10. CSV files — the `csv` module

Don't hand-roll CSV parsing with `.split(",")` — it breaks the moment a
field contains a comma or a quoted value. Use the `csv` module.

```python
import csv

# Reading as dicts — best for structured data with headers
with open("servers.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["hostname"], row["cpu_percent"], row["status"])
        # NOTE: every value from DictReader is a string — cast numeric
        # fields yourself, e.g. int(row["cpu_percent"])

# Reading as plain lists (no header dict, just row-by-row)
with open("servers.csv") as f:
    reader = csv.reader(f)
    header = next(reader)          # first row is the header
    for row in reader:
        print(row)                  # row is a list of strings

# Writing from a list of dicts
def write_report(filepath, records):
    if not records:
        return
    with open(filepath, "w", newline="") as f:   # newline="" avoids blank rows, esp. on Windows
        writer = csv.DictWriter(f, fieldnames=records[0].keys())
        writer.writeheader()
        writer.writerows(records)

# Writing from plain rows
with open("out.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["hostname", "cpu_percent"])       # header
    writer.writerow(["web-01", 45])
```

**Practical pattern — filter rows and write a subset:**

```python
def filter_high_cpu(input_csv, output_csv, threshold=80):
    with open(input_csv) as f:
        rows = list(csv.DictReader(f))

    filtered = [r for r in rows if int(r["cpu_percent"]) > threshold]

    if filtered:
        with open(output_csv, "w", newline="") as f:
            writer = csv.DictWriter(f, fieldnames=filtered[0].keys())
            writer.writeheader()
            writer.writerows(filtered)

    return filtered
```

Common gotcha: `DictReader` gives you **strings** for every field, even
numeric-looking ones — `row["cpu_percent"] > 80` compares a string to an
int and will raise `TypeError`, not silently do the wrong thing. Always
cast (`int(...)`, `float(...)`) before comparing.

---

## 11. JSON files — the `json` module

```python
import json

# Reading a file — note load() (takes a file object), not loads() (takes a string)
with open("data.json") as f:
    data = json.load(f)

# Reading a JSON string (e.g. from an API response body)
data = json.loads('{"status": "ok"}')

# Writing to a file
with open("output.json", "w") as f:
    json.dump(data, f, indent=2)     # indent=2 makes it human-readable

# Serializing to a string (e.g. to log it, or send over the network)
text = json.dumps(data, indent=2)
```

**`load`/`dump`** work with an open file object. **`loads`/`dumps`** (with
an `s`, for "string") work with a Python string directly. Mixing these up
is the most common `json` module mistake — passing a string to `json.load`
raises `AttributeError: 'str' object has no attribute 'read'`.

**Practical pattern — read, modify, write back:**

```python
def update_feature_flag(filepath, flag_name, value):
    with open(filepath) as f:
        config = json.load(f)

    config[flag_name] = value

    with open(filepath, "w") as f:
        json.dump(config, f, indent=2)
```

This naive version has the same crash risk as any other write — if the
process dies between opening `"w"` (which truncates immediately) and
finishing the write, the file is now empty or half-written. For anything
where that matters, use the atomic-write pattern from section 14 instead
of writing directly.

**Common JSON gotchas:**
- JSON has no comment syntax — unlike `.env`-style configs, you can't
  add `#` comments in a `.json` file.
- `json.dump`/`dumps` will raise `TypeError` on non-serializable objects
  (e.g. `datetime`, `Path`) — convert them to strings first
  (`str(some_path)`, `dt.isoformat()`).
- Dict key order is preserved in modern Python (3.7+), so round-tripping
  `load` → modify → `dump` keeps the original key order.

---

## 12. `os.getcwd()` vs `__file__` — the pitfall to remember

| | Depends on... | Use when... |
|---|---|---|
| `os.getcwd()` / `Path.cwd()` | where the script was **launched from** | processing files relative to the user's current location |
| `Path(__file__).resolve().parent` | where the script **file itself lives** | loading bundled config/data next to the script |

Mixing these up is the #1 "works on my machine, breaks in cron" bug.

---

## 13. Copying, moving, renaming, deleting

`pathlib` handles paths; actual file *operations* mostly come from `shutil`
(for copy) and `Path`/`os` methods (for move, delete, rename). Know which
tool does what — this is a common mix-up.

```python
import shutil
from pathlib import Path

src = Path("nginx_access.log")
dst = Path("backup/nginx_access.log")

# Copy a single file (preserves content, not metadata)
shutil.copy(src, dst)

# Copy a file WITH metadata (timestamps, permissions)
shutil.copy2(src, dst)

# Copy an entire directory tree
shutil.copytree("configs/", "configs_backup/")

# Move / rename — same operation in pathlib, atomic on POSIX when same filesystem
src.rename(dst)          # simple rename/move
src.replace(dst)          # like rename, but overwrites dst if it exists (safer default)

# Delete a single file
Path("temp.txt").unlink()              # raises FileNotFoundError if missing
Path("temp.txt").unlink(missing_ok=True)  # Python 3.8+, no error if already gone

# Delete a directory
Path("empty_dir").rmdir()          # only works if the directory is EMPTY
shutil.rmtree("configs_backup/")    # deletes a directory and everything in it — no undo
```

**`rename` vs `replace` vs `shutil.move`:**

| Function | Behavior if destination exists | Crosses filesystems? |
|---|---|---|
| `Path.rename()` | raises an error on some platforms | no — same filesystem only |
| `Path.replace()` | silently overwrites | no — same filesystem only |
| `shutil.move()` | overwrites | yes — falls back to copy+delete |

For infra scripts moving files between mounted volumes or across
filesystems (e.g. `/tmp` to `/var/backups` on a different disk),
`shutil.move()` is the safe general-purpose choice. `Path.rename()` /
`.replace()` are faster but only guaranteed to work within the same
filesystem — this is also why the atomic-write pattern below only works
when the temp file and target are on the same filesystem.

**`shutil.rmtree` has no undo.** Always double-check the path variable
right before calling it — a wrong variable here is the "rm -rf on the
wrong directory" of Python scripting.

---

## 14. Atomic writes — avoiding half-written files on crash

If a script crashes mid-write to a config file, you can leave a corrupted,
half-written file behind. Fix: write to a temp file in the same directory,
then rename — rename/replace is atomic on POSIX filesystems, so a reader
never sees a partial file.

```python
import json, os, tempfile
from pathlib import Path

def atomic_write_json(filepath, data):
    filepath = Path(filepath)
    dir_ = filepath.parent
    fd, tmp_path = tempfile.mkstemp(dir=dir_)   # same dir = same filesystem, required for atomicity
    try:
        with os.fdopen(fd, "w") as f:
            json.dump(data, f, indent=2)
        os.replace(tmp_path, filepath)           # atomic on POSIX
    except Exception:
        os.remove(tmp_path)
        raise
```

This is the pattern to reach for anywhere a corrupted config file would be
worse than a script simply failing (leave-mode bot config, feature flag
files, any state file a service reads on startup).

---

## 15. File permissions and ownership

```python
import os
import stat
from pathlib import Path

p = Path("deploy.sh")

# Read current permissions
mode = p.stat().st_mode
print(oct(stat.S_IMODE(mode)))   # e.g. '0o644'

# Set permissions (chmod)
p.chmod(0o755)          # rwxr-xr-x — common for scripts that need to be executable
p.chmod(0o600)           # rw------- — common for files with secrets (e.g. private keys)

# Ownership (requires root/appropriate privileges to change)
st = p.stat()
print(st.st_uid, st.st_gid)   # numeric user/group IDs
os.chown(p, uid, gid)          # change owner — needs privileges
```

`0o600` for anything containing credentials is worth internalizing —
it's a common finding in security reviews when scripts write out
secrets/API keys with default (often world-readable) permissions.

---

## 16. File stats — timestamps and size

```python
p = Path("nginx_access.log")
st = p.stat()

st.st_size    # size in bytes
st.st_mtime    # last modified time (Unix timestamp, float)
st.st_ctime     # metadata change time (Linux) / creation time (some other OSes)
st.st_atime      # last access time

# Human-readable modified time
from datetime import datetime
print(datetime.fromtimestamp(st.st_mtime))
```

Useful for log-rotation-style scripts: "find files not modified in the
last N days."

```python
import time

def stale_files(directory, days=30):
    cutoff = time.time() - (days * 86400)
    return [f for f in Path(directory).glob("*") if f.is_file() and f.stat().st_mtime < cutoff]
```

---

## 17. Temporary files and directories

```python
import tempfile
from pathlib import Path

# A temp file that auto-deletes when closed
with tempfile.NamedTemporaryFile(mode="w", delete=True) as tmp:
    tmp.write("scratch data")
    tmp.flush()
    # use tmp.name as a path if you need to pass it to another process

# A temp file you control the lifecycle of (used in the atomic-write pattern above)
fd, path = tempfile.mkstemp()

# A whole temp directory, auto-cleaned on exit
with tempfile.TemporaryDirectory() as tmp_dir:
    work_path = Path(tmp_dir) / "scratch.json"
    # do work, everything under tmp_dir is deleted when the block exits
```

Good for anything that downloads/generates an intermediate artifact before
producing a final result (e.g. staging a file before uploading to S3).

---

## 18. Symlinks

Relevant if you're managing things like `/etc/nginx/sites-enabled/` (a
directory of symlinks to `sites-available/`), a pattern you'll run into a
lot in Linux infra work.

```python
target = Path("/etc/nginx/sites-available/myapp.conf")
link = Path("/etc/nginx/sites-enabled/myapp.conf")

link.symlink_to(target)     # create the symlink
link.is_symlink()            # True
link.resolve()                 # the real path it points to
link.readlink()                 # what the symlink literally contains (may be relative)
link.unlink()                    # removing a symlink deletes the LINK, not the target
```

**Careful:** `shutil.rmtree()` on a path containing symlinks can behave
unexpectedly (it won't follow symlinked directories by default, which is
usually what you want, but worth knowing rather than assuming).

---

## Quick self-test

1. Anchor a script to its own directory and confirm `nginx_access.log`,
   `servers.csv`, and `app.env` all exist relative to it.
2. Write a function that globs a directory for `*.csv` files and returns
   the largest one.
3. Take `--input` and `--output` as `Path` CLI args, derive `--output`'s
   default from `--input` using `.with_suffix()` if not explicitly passed.
4. Explain out loud why a relative path in a cron job can break even
   though the same script works fine when you run it manually.
5. Write a function that backs up a config file by copying it to
   `<name>.bak` before overwriting the original — use `shutil.copy2` so
   timestamps are preserved.
6. Write `atomic_write_json` from scratch without looking above, then
   compare it against section 11.
7. Write a function that finds and deletes files older than N days in a
   directory, but print what *would* be deleted first (dry-run) before
   actually calling `.unlink()` — this dry-run-then-execute pattern is
   what you want for any destructive infra script.