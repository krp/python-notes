# csv

Comma-separated values. Still the universal data interchange format. DictReader/DictWriter are the 95% case.

## Reading

```python
import csv, io

# DictReader — rows as dictionaries
data = "name,age,city\nAlice,30,Auckland\nBob,25,Wellington"
reader = csv.DictReader(io.StringIO(data))
for row in reader:
    print(f"{row['name']}: {row['age']} in {row['city']}")

# From a file
with open("users.csv") as f:
    for row in csv.DictReader(f):
        process(row)
```

## Writing

```python
# DictWriter
with open("output.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age", "city"])
    writer.writeheader()
    writer.writerow({"name": "Alice", "age": 30, "city": "Auckland"})
    writer.writerows([
        {"name": "Bob", "age": 25, "city": "Wellington"},
        {"name": "Carol", "age": 35, "city": "Christchurch"},
    ])
```

Always use `newline=""` when opening CSV files. The module handles line endings itself. Without it, you get double-spaced output on Windows.

## Dialects

```python
# Excel (default): comma-separated, CRLF line endings
# Excel-tab: tab-separated (TSV)
with open("data.tsv") as f:
    for row in csv.DictReader(f, dialect="excel-tab"):
        ...

# Custom: pipe-separated, Unix line endings
csv.register_dialect("pipes", delimiter="|", lineterminator="\n")
with open("data.psv") as f:
    for row in csv.DictReader(f, dialect="pipes"):
        ...

# Inline: without registering
reader = csv.DictReader(f, delimiter=";", quotechar='"')
```

## Handling quoted fields

```python
# Fields with commas, newlines, or quotes must be quoted
# "Alice","30","Auckland, NZ"  — comma in city
# "Bob","25","\"The Capital\"" — quotes in city

reader = csv.DictReader(f, quoting=csv.QUOTE_MINIMAL)      # only when needed (default)
reader = csv.DictReader(f, quoting=csv.QUOTE_ALL)           # quote everything
reader = csv.DictReader(f, quoting=csv.QUOTE_NONNUMERIC)    # quote non-numeric fields
reader = csv.DictReader(f, quoting=csv.QUOTE_NONE)          # no quoting (dangerous)
```

## Common gotcha: type inference

CSV has no types — everything is a string. Parse manually:

```python
for row in csv.DictReader(f):
    row["age"] = int(row["age"])
    row["active"] = row["active"] == "true"
```

Or use a schema:

```python
SCHEMA = {"name": str, "age": int, "active": lambda s: s == "true"}

for row in csv.DictReader(f):
    row = {k: SCHEMA[k](v) for k, v in row.items()}
```

## When CSV beats JSON

- **Size**: 30% smaller than JSON for tabular data (no repeated keys)
- **Streaming**: parse one row at a time — no need to load the whole file
- **Tooling**: Excel, Google Sheets, `awk`, `cut`, `sort` all speak CSV
- **Human readability**: 100 columns in JSON is unreadable; in CSV it's a spreadsheet
