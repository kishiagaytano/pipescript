<div align="center">

# PipeScript: Data Cleaning That Reads Like a Sentence

A small, statically typed programming language for data-cleaning pipelines.
One operator, `>>`, passes a value through each step in the order you would say it.
Includes a hand-written interpreter, a REST API and a browser editor.

[![Website](https://img.shields.io/badge/Website-live-DA6B15?style=flat-square&logo=githubpages&logoColor=white)](https://kishiagaytano.github.io/pipescript/)
[![Studio](https://img.shields.io/badge/Studio-try_it-7C3AED?style=flat-square)](https://kishiagaytano.github.io/pipescript/pipescript_studio.html)
[![API docs](https://img.shields.io/badge/API-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://pipescript.vercel.app/docs)
[![Slides](https://img.shields.io/badge/Slides-deck-2563EB?style=flat-square)](https://kishiagaytano.github.io/pipescript/pipescript_presentation.html)
![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white)
![Interpreter dependencies: none](https://img.shields.io/badge/interpreter_dependencies-none-16A34A?style=flat-square)

*Programming Languages final project · FEU Institute of Technology · 2026*

</div>

---

## Overview

| | |
|---|---|
| **The problem** | Much of the work with real data is cleanup: fixing negatives, filling gaps, removing repeats, sorting. General-purpose tools surround those few steps with imports and setup. |
| **The solution** | A language where the steps *are* the syntax: `ages >> removeNegatives() >> fillNull(0) >> sort()`. |
| **The language** | Static types, functions, classes, `if` / `for` / `while`, and **38 built-in functions** with nothing to import. |
| **The interpreter** | Written from scratch in plain Python: lexer, parser, type checker and tree-walking interpreter. |
| **Clear errors** | Each error names the stage that caught it, explains the problem and gives the line number. |
| **Try it now** | The [Studio](https://kishiagaytano.github.io/pipescript/pipescript_studio.html) runs in the browser. Nothing to install. |

Diagram colours:
![Browser](https://img.shields.io/badge/Browser-475569?style=flat-square)
![API](https://img.shields.io/badge/API-FF9900?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-2563EB?style=flat-square)
![Execution](https://img.shields.io/badge/Execution-16A34A?style=flat-square)
![Result](https://img.shields.io/badge/Result-7C3AED?style=flat-square)

---

## Demo

Recorded from the live Studio. A messy list is cleaned and shown before and after, then a type mistake is caught and its line highlighted. Typing is sped up.

![PipeScript Studio: a pipeline cleans a list, then a type error is highlighted](docs/demo/pipescript-demo.gif)

```pipescript
pipeline {
    local Int[] ages = [25, -3, null, 41, -9, null];
    local Int[] cleaned = ages >> removeNegatives() >> fillNull(0) >> sort();

    print("Cleaned:", cleaned);         // Cleaned: [0, 0, 3, 9, 25, 41]
    print("Average:", avg(cleaned));    // Average: 13.0
}
```

`removeNegatives()` removes the minus sign and keeps the value, so `-3` becomes `3`.

---

## Architecture

```mermaid
flowchart LR
    U([Visitor]) --> S["PipeScript Studio<br/>GitHub Pages"]
    S -->|"POST /run · /validate"| A["FastAPI<br/>Vercel"]
    A --> E["engine.py<br/>runs every stage"]

    subgraph PKG["pipescript/ · standard library only"]
        E --> L["Lexer<br/>text to tokens"]
        L --> P["Parser<br/>tokens to syntax tree"]
        P --> T["Type checker<br/>types + names"]
        T --> I["Interpreter<br/>runs the tree"]
    end

    I --> R{{"One result<br/>output + printed text + errors"}}
    L & P & T -.->|"error + line number"| R
    R --> S

    classDef web fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef api fill:#FF9900,stroke:#B36B00,color:#111827
    classDef chk fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef run fill:#16A34A,stroke:#166534,color:#FFFFFF
    classDef out fill:#7C3AED,stroke:#5B21B6,color:#FFFFFF
    classDef user fill:#F8FAFC,stroke:#475569,color:#111827

    class S web
    class A,E api
    class L,P,T chk
    class I run
    class R out
    class U user
    style PKG fill:none,stroke:#2563EB,stroke-width:2px,stroke-dasharray:6 4
```

The interpreter is a pipeline too: each stage hands its result to the next, and a program with a mistake stops before it runs.

### The eight project phases

| Phase | Topic | Where it lives |
|:-:|---|---|
| 1 | Language design | This README and the overall syntax |
| 2 | Lexical analysis | `tokens.py`, `lexer.py` |
| 3 | Syntax analysis | `parser.py`, `ast_nodes.py` |
| 4 | Names, scope and binding | `symbol_table.py`, `parser.py` |
| 5 | Semantic analysis | `semantic.py` |
| 6 | Control flow | `interpreter.py` |
| 7 | Data types | `interpreter.py`, `semantic.py` |
| 8 | Object orientation | `interpreter.py`, `parser.py` |

### What an error looks like

| Stage | Program | Message |
|---|---|---|
| **Lexer** | `local Int a = 5 @ 3;` | Unexpected character '@' |
| **Parser** | `local Int[] a = [1,2 }` | Expected 'RBRACKET' but got '}' (RBRACE) |
| **Semantic** | `local Int x = "hi";` | Type mismatch on line 1: cannot assign a 'String' value to 'x' which is declared as 'Int'. |
| **Runtime** | `print(1/0);` | Division by zero. |

---

## The language

```pipescript
global Int passingScore = 50;

class Grader {
    String evaluate(Int score) {
        if (score >= passingScore) { return "PASS"; }
        return "FAIL";
    }
}

pipeline {
    local Int[] scores = [72, 40, 88, 15, 63];
    Grader grader = new Grader();

    // your own method runs on every item in the list
    local Array results = scores >> grader.evaluate();
    print(results);                     // ['PASS', 'FAIL', 'PASS', 'FAIL', 'PASS']

    for (local Int i = 0; i < len(scores); i = i + 1) {
        if (get(scores, i) > passingScore) { print("high:", get(scores, i)); }
    }
}
```

| Feature | How it works |
|---|---|
| **Types** | `Int`, `Float`, `Bool`, `String`, `Array`, `Dict`, and typed lists such as `Int[]` |
| **Pipes** | Built-in functions receive the whole value. Your own functions and methods run on each item of a list. |
| **Scope** | `global` and `local` variables, with nested blocks |
| **Conversion** | `cast(Int, "42")` |
| **Division** | `7/2` gives `3`; `7.0/2` gives `3.5` |
| **Loop limit** | A loop stops with a clear error after 100,000 rounds |

### Built-in functions

| Group | Functions |
|---|---|
| **Cleaning** | `removeBlanks` `removeNegatives` `fillNull` `unique` `sort` `reverse` `flatten` |
| **Lists and numbers** | `len` `sum` `avg` `max` `min` `get` `slice` `append` `prepend` `range` `abs` `round` |
| **Text** | `upper` `lower` `capitalize` `trim` `strip` `replace` `split` `join` `contains` `startsWith` `endsWith` |
| **Conversion** | `toInt` `toFloat` `toString` |
| **Type checks** | `isNull` `isNumber` `isString` `isBool` |
| **Output** | `print` |

---

## Using the API

| Method | Endpoint | Purpose |
|:-:|---|---|
| `POST` | `/run` | Checks and runs a program, and returns the output, printed text, tokens and errors |
| `POST` | `/validate` | Checks a program without running it |
| `GET` | `/examples` | Sample programs |
| `GET` | `/health` | Shows whether the API is up |

```bash
curl -X POST https://pipescript.vercel.app/run \
  -H "Content-Type: application/json" \
  -d '{"code":"pipeline { print([-3, 25, null] >> removeNegatives() >> removeBlanks()); }"}'
```

The response includes `"success": true` and `"print_log": ["[3, 25]"]`. To send your own data, add a `data` field and read it in the program as `input_data`.

The [interactive docs](https://pipescript.vercel.app/docs) list every field, and [`BACKEND_README.md`](BACKEND_README.md) covers integration.

---

## Running the project

> **Prerequisites:** none for the [live Studio](https://kishiagaytano.github.io/pipescript/pipescript_studio.html). To run it yourself, you need Python 3.10+ and a modern browser.

<details open>
<summary><b>1 · Run the language from Python</b> (nothing to install)</summary>

```bash
git clone https://github.com/kishiagaytano/pipescript.git
cd pipescript
python
```

```python
from pipescript import PipeScriptEngine

result = PipeScriptEngine().run(code="""
pipeline {
    local Int[] ages = [25, -3, null, 41];
    print(ages >> removeNegatives() >> removeBlanks());
}
""")

print(result["success"])     # True
print(result["print_log"])   # ['[25, 3, 41]']
```
</details>

<details>
<summary><b>2 · Run the API and Studio locally</b></summary>

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Then open `pipescript_studio.html` by double-clicking it. Opened as a file, the Studio uses your local API at port 8000. On the web, it uses the Vercel API.
</details>

<details>
<summary><b>3 · Deploy your own copy</b></summary>

| Part | Where | How |
|---|---|---|
| Website, Studio and slides | GitHub Pages | *Settings → Pages → Deploy from a branch → `main` / root* |
| API | Vercel | Import the repository. Vercel uses `api/index.py`, `vercel.json` and `requirements.txt`. |

Then change the API address near the top of `pipescript_studio.html` to your own.
</details>

---

## Design notes

| Decision | Reason |
|---|---|
| **`>>` binds more loosely than any other operator** | A whole expression can flow into a pipe without extra brackets. |
| **Check everything before running** | A type mistake is reported before any of the program runs. |
| **Errors are returned as data** | A mistake in a program gives a normal response with a message, so the Studio can always show it. |
| **No dependencies in the interpreter** | Every stage is visible in the code, and it runs anywhere Python does. |
| **Static site plus serverless API** | The pages are plain files, and the API keeps nothing between requests, so neither needs a server to look after. |

---

## Limits

PipeScript is a teaching project with a small scope.

| Limit | What it means |
|---|---|
| **List items are not type-checked** | `Int[]` is checked as a list, but `["x", 1]` is accepted. |
| **Objects don't keep changes made by their methods** | A method can read its object's fields, but a new value is lost when the method ends. |
| **No inheritance** | Classes have fields and methods only. |
| **Sorting needs filled gaps** | Use `fillNull` or `removeBlanks` before `sort`. |
| **No file access** | Data comes from the program or the API's `data` field. |
| **No automated tests yet** | The examples on this page were checked by running them. |
| **Open API** | Any website can call it. Restrict the allowed origins in `main.py` before serious use. |

---

## Project structure

```text
pipescript/
├── pipescript/                      the language, plain Python
│   ├── tokens.py · lexer.py         text to tokens
│   ├── ast_nodes.py · parser.py     tokens to syntax tree
│   ├── symbol_table.py              variable scopes
│   ├── semantic.py                  type checker
│   ├── interpreter.py               runs programs, built-in functions
│   └── engine.py                    runs every stage, returns one result
├── main.py · models.py              FastAPI app and its data models
├── api/index.py · vercel.json       Vercel entry point and settings
├── index.html · assets/             website
├── pipescript_studio.html           browser editor
├── pipescript_presentation.html     slides
├── presentation_script.md           speaker script
├── docs/demo/                       demo recording
└── BACKEND_README.md                API integration guide
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| The Studio's first run is slow | The free API may be waking up. Wait a moment and run again. |
| The local Studio can't reach the API | Start `uvicorn` on port 8000 and reload the page. |
| `'<' not supported between instances of 'NoneType' and 'int'` | The list still has nulls. Add `fillNull(0)` before `sort()`. |
| "is used before it was declared" | Declare the variable first, or use `input_data` for data sent to the API. |
| "Infinite loop detected" | The loop passed 100,000 rounds. Check its condition. |
| Nothing under "After" in the Studio | End the program with the value to show, such as `cleaned;`. |

---

## Licence

Built by a team of four students. No licence has been declared, so all rights are reserved by the authors.

---

<div align="center">

**Built with** [Python](https://www.python.org/) · [FastAPI](https://fastapi.tiangolo.com/) · [Pydantic](https://docs.pydantic.dev/) · [Vercel](https://vercel.com/) · [GitHub Pages](https://pages.github.com/)

</div>
