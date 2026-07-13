# pydoc + http.server

Two standard library modules that do one thing well. Quick docs, quick server.

## pydoc — documentation in the terminal

```bash
# Module docs (man-page style)
python3 -m pydoc json

# Search for modules containing a term
python3 -m pydoc -k s3

# Start a documentation web server on localhost
python3 -m pydoc -p 8080
# → http://localhost:8080/ — browse all installed modules

# Generate HTML for a specific module
python3 -m pydoc -w mymodule
# → writes mymodule.html
```

```python
# In code: same as help() but returns a string
import pydoc
print(pydoc.render_doc(json))
```

## http.server — instant file server

```bash
# Serve current directory on port 8000
python3 -m http.server

# Specific port and directory
python3 -m http.server 9000 --directory /path/to/serve

# Bind to specific interface
python3 -m http.server --bind 127.0.0.1

# With CGI support
python3 -m http.server --cgi
```

This is the fastest way to share files on a LAN. Single-threaded — one request at a time. Not for production, but perfect for quick transfers and testing.

## Usage in scripts

```python
import http.server
import socketserver

PORT = 8080
Handler = http.server.SimpleHTTPRequestHandler

with socketserver.TCPServer(("", PORT), Handler) as httpd:
    print(f"Serving at http://localhost:{PORT}")
    httpd.serve_forever()
```

## Common one-liners

```bash
# Serve current dir
python3 -m http.server

# Pretty-print JSON from stdin
echo '{"a":1}' | python3 -m json.tool

# Syntax check a file without running it
python3 -m py_compile myfile.py

# Time a script
python3 -m timeit -s "from mymodule import func" "func()"

# Profile a script
python3 -m cProfile -s cumulative my_script.py

# Create a venv
python3 -m venv .venv

# Install a package
python3 -m pip install requests

# Zip a directory
python3 -m zipfile -c archive.zip mydir/

# Unzip
python3 -m zipfile -e archive.zip output/
```

Every Python module can be run with `-m` if it has a `__main__.py` or the right entry point. These are the ones you'll use daily.
