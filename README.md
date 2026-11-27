# DSA-Powered Smart Expression Calculator

A Flask-backed calculator that demonstrates how mathematical expressions can be parsed and evaluated using core data structures and algorithms. Instead of returning only an answer, the application can expose tokenization, infix-to-postfix conversion, evaluation steps, and an expression tree.

## Highlights

- Tokenizes mathematical expressions.
- Converts infix expressions to postfix notation using a stack-based parser.
- Evaluates postfix expressions and returns intermediate evaluation steps.
- Builds an expression tree from the postfix representation.
- Provides endpoints for variable operations and matrix calculations.
- Includes a browser interface built with HTML, CSS, and JavaScript.

## How it works

```text
User expression
      |
      v
Tokenization
      |
      v
Infix-to-postfix conversion
      |
      v
Stack-based postfix evaluation
      |
      +----> Evaluation steps
      |
      +----> Expression tree
      |
      v
Result returned to the web interface
```

## Technology

- **Backend:** Python, Flask, Flask-CORS
- **Frontend:** HTML, CSS, JavaScript
- **Algorithms:** Stacks, expression parsing, postfix evaluation, expression trees
- **Numerical/symbolic utilities:** NumPy, SymPy

## Run locally

**Requirements:** Python 3.9+ recommended.

```bash
git clone https://github.com/SonuKumar-suman09/Expression-Evaluator-Calculator.git
cd Expression-Evaluator-Calculator

python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Serves the calculator interface |
| POST | `/calculate` | Parses and evaluates an expression, returning tokens, postfix form, steps, and tree |
| POST | `/evaluate` | Evaluates an expression and returns assignment information |
| GET | `/variables` | Returns the current variable collection |
| POST | `/set_variable` | Assigns a variable |
| POST | `/delete_variable` | Removes a variable |
| POST | `/matrix` | Performs supported matrix operations |

Send JSON request bodies to the POST endpoints with the fields expected by the corresponding route in `app.py`.

## Repository structure

```text
├── app.py
├── requirements.txt
├── utils/
│   ├── parser.py
│   └── evaluator.py
├── templates/
│   └── index.html
└── static/
    ├── css/style.css
    └── js/script.js
```

## Learning outcomes

This project is useful for understanding how stacks support operator precedence and expression evaluation, how postfix notation simplifies computation, and how expression trees represent the structure of mathematical expressions.

## Author

**Sonu Kumar Suman** · [GitHub](https://github.com/SonuKumar-suman09) · [Portfolio](https://sonu123.vercel.app/)
