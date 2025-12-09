# Custom CSV Reader & Writer (Python)

## 📌 Overview

This project implements a **custom CSV reader and writer from scratch** in Python.  
It demonstrates how CSV parsing works internally — especially how to correctly handle:

- Comma-separated fields  
- Fields enclosed in double quotes  
- Escaped quotes (`""` → `"`)  
- Newlines inside quoted fields  
- Streaming reads (line-by-line processing)

The project also includes a **benchmark** comparing the custom implementation with Python’s built-in `csv` module.

---

## 📁 Project Structure

csv_parser/
│
├── custom_csv.py # Core CSV reader & writer implementation
├── benchmark.py # Performance comparison with Python's csv module
├── test_csv.py # Functional tests for correctness
├── sample_rw.py # Small demo showing reading & writing
└── README.md # Documentation (this file)


---

## 🚀 Features

### **CustomCsvReader**
- Iterator-based reader (`__iter__`, `__next__`)
- Handles:
  - Commas inside fields
  - Quoted fields
  - Escaped quotes (`""`)
  - Newlines inside quoted fields
- Uses a **state machine** to understand parsing context
- Reads the file **character by character** for full control
- Operates in a **streaming fashion** (efficient for large files)

### **CustomCsvWriter**
- Writes rows to CSV
- Automatically quotes fields containing:
  - Commas
  - Quotes
  - Newlines
- Escapes internal quotes by doubling them
- Fully compatible with Python’s csv library

### **Benchmark**
- Generates a synthetic CSV file (10,000 rows × 5 columns)
- Measures:
  - Read speed (Custom vs Python csv)
  - Write speed (Custom vs Python csv)
- Produces average runtime results

### **Tests**
Covers:
- Basic rows  
- Commas inside fields  
- Quotes inside fields  
- Multiline fields  
- Round-trip validation (write → read)  

---

## 📦 Installation

No external dependencies are required.  
Just ensure you have **Python 3.8+** installed.

```bash
git clone <your-repository>
cd csv_parser
```

🧪 Running Tests

To verify correctness:

python test_csv.py


Expected output:

Running tests...
All tests passed!

⚡ Running the Benchmark

Compare performance with the built-in csv module:

python benchmark.py


Example output (will vary per machine):

=== READ BENCHMARK (average over runs) ===
CustomCsvReader avg: 0.1805 seconds
csv.reader      avg: 0.0452 seconds

=== WRITE BENCHMARK (average over runs) ===
CustomCsvWriter avg: 0.0953 seconds
csv.writer      avg: 0.0328 seconds

🔍 Benchmark Interpretation

Python’s csv module is significantly faster — expected because it's written in optimized C.

The custom implementation is still quite efficient and excellent for:

Educational purposes

Custom CSV formats

Understanding parsing internals

📘 Usage Examples
Writing CSV
from custom_csv import CustomCsvWriter

rows = [
    ["id", "name", "comment"],
    ["1", "Alice", "hello, world"],
    ["2", "Bob", "He said \"hi\""],
    ["3", "Carol", "line1\nline2"],
]

with CustomCsvWriter("output.csv") as writer:
    writer.writerows(rows)

Reading CSV
from custom_csv import CustomCsvReader

with CustomCsvReader("output.csv") as reader:
    for row in reader:
        print(row)


Example output:

['id', 'name', 'comment']
['1', 'Alice', 'hello, world']
['2', 'Bob', 'He said "hi"']
['3', 'Carol', 'line1', 'line2']

🏗 Internal Design Notes
Parsing Strategy

The reader uses a character-by-character state machine:

in_quotes = True → delimiter and newline are treated as literal characters

"" sequence → converted into a single "

Proper handling of:

CR (\r)

LF (\n)

CRLF (\r\n)

Writing Strategy

Check if a field needs quoting.

Replace " with "" inside fields.

Wrap field in quotes if necessary.

Join fields using the chosen delimiter.

🎓 Educational Value

This project teaches:

Low-level CSV parsing logic

String processing

State machine design

File I/O handling

Benchmarking in Python

Writing robust parsing logic for real-world applications

🙌 Acknowledgements

Inspired by the CSV standard (RFC 4180) and Python’s built-in csv module.

📜 License

You may use, modify, or submit this project freely for educational purposes.


---

# 🎉 Your README.md is ready!

If you want, I can also generate:

📌 A **PDF project report**  
📌 A **PowerPoint presentation**  
📌 A **GitHub README with badges & visuals**  
📌 A **flowchart diagram** explaining the parser  

Just tell me!
