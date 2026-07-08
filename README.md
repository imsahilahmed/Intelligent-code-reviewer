# CodeSentinel

A command-line tool that reviews your code and gives you two things back: a list of bugs, and a fixed version of the file. No chit-chat, no "Sure, here's your code!" — just a bug report and a corrected file, printed straight to your terminal with syntax highlighting.

It works on `.py`, `.js`, and `.java` files, and runs on Groq's API under the hood.

## Why I built this

Most AI coding assistants talk too much. I wanted something that behaves more like a linter than a chatbot — you point it at a file, it tells you what's wrong, and it hands you a fixed version. Nothing else.

To make that happen reliably, the tool does two things most simple ChatGPT wrappers skip:

1. It locks the model into a strict persona through a system prompt, so it always responds in the same two-part format instead of wandering off into prose.
2. It checks that format before showing you anything. If the model ever returns something malformed, the tool rejects it instead of printing garbage.

## How it works

```
your file  →  read as text  →  sent to the model with a system prompt  →  checked for the right format  →  printed with syntax highlighting
```

1. **Read the file** — opens your file and reads it as-is, keeping whitespace and indentation exactly as they were. Handles the usual failure cases (file not found, permission denied, weird encoding) without crashing.
2. **Send it to the model** — the code goes to the model along with a system prompt that tells it to act like a strict reviewer and always respond with exactly two sections: a bug report and the fixed code.
3. **Check the response** — before showing you anything, the tool checks that both sections are actually there and in the right order. If not, it throws an error instead of showing you a broken response.
4. **Print it** — once verified, the response gets rendered as Markdown in your terminal, so the fixed code shows up with proper syntax highlighting.

## Setup

```bash
pip install -r requirements.txt
```

Get a free API key from **console.groq.com/keys** — no credit card needed. Then either:

**Use a `.env` file (recommended):**
```bash
cp .env.example .env
```
Open `.env` and paste in your key:
```
GROQ_API_KEY=your-actual-key-here
```

**Or set it as an environment variable:**
```bash
export GROQ_API_KEY="your-actual-key-here"      # Mac/Linux
$env:GROQ_API_KEY="your-actual-key-here"         # Windows PowerShell
```

Don't paste your real key directly into the script or commit it to Git — treat it like a password.

## Usage

```bash
python code_reviewer.py your_file.py
python code_reviewer.py your_file.java --model llama-3.3-70b-versatile
```

Default model is `llama-3.3-70b-versatile`. If you're hitting rate limits, try `--model llama-3.1-8b-instant` — it has a much higher daily request cap.

## Files

- `code_reviewer.py` — the tool itself.
- `sample_buggy.py` — a small file with an intentional bug, for testing.
- `requirements.txt` — dependencies (`groq`, `rich`, `python-dotenv`).
- `.env.example` — copy this to `.env` and add your real key.
- `.gitignore` — keeps your `.env` file out of version control.
