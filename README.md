# AI Code Review Assistant

A Python code quality analysis tool with an interactive Streamlit dashboard. Upload or paste a Python file and it reviews the structure of your code, detects common issues, generates docstring templates, scores each function, and lets you download the report as CSV.

**Live demo:** https://ai-code-reviewer-rishi.streamlit.app

## Features

- Static code analysis using Python's `ast` module (functions, classes, imports)
- Issue detection (missing functions/classes/imports, oversized files, syntax errors with line number)
- Automatic docstring template generation for each function
- Docstring validation (Parameters / Returns sections)
- Quality score per function with Good / Average / Poor filters
- Downloadable CSV analysis report
- Command-line interface for terminal use

## How it works

Parser (ast) -> Analyzer -> Docstring Generator -> Validator -> Metrics -> Streamlit dashboard

## Run locally

```bash
git clone https://github.com/Rishitha-32/ai-code-reviewer.git
cd ai-code-reviewer
pip install -r requirements.txt
streamlit run ui/app.py
```

No API key is needed.

## Command line

```bash
python cli/main.py sample.py
```

## Tech stack

Python, Streamlit, Pandas, AST (Abstract Syntax Tree)

## Author

Rallapalli Rishitha
