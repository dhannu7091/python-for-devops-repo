# Day 12 Notes: CSV Reports

## Reading CSV

`csv.DictReader` maps each CSV row to a dictionary.

```python
import csv

with open("server_metrics.csv", newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["server"], row["cpu"])
```

## Validate Numeric Values

```python
def parse_number(value, row_number):
    try:
        number = float(value)
    except (TypeError, ValueError):
        raise ValueError(f"Row {row_number}: invalid number {value!r}")
    if not 0 <= number <= 100:
        raise ValueError(f"Row {row_number}: value must be 0-100")
    return number
```

## Write a Report

```python
fields = ["server", "cpu", "memory", "disk", "status"]

with open("server_metrics_report.csv", "w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=fields)
    writer.writeheader()
    writer.writerow({
        "server": "app-01",
        "cpu": 55,
        "memory": 62,
        "disk": 40,
        "status": "OK",
    })
```

## Practice Steps

1. Create `server_metrics.csv` with a header and several rows.
2. Add one invalid row and one out-of-range row.
3. Skip invalid rows and print a warning containing the row number.
4. Calculate averages only from valid rows.
5. Write the report with `DictWriter`.
6. Verify the output by opening it in a text editor or spreadsheet.
