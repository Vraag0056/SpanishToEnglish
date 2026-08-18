# Windows setup

Extract this folder so you end up with `D:\SKETS\SpanishToEnglish\app\main.py`.

## 1. Tesseract OCR

Install from https://github.com/UB-Mannheim/tesseract/wiki

During setup, expand **Additional language data** and tick **Spanish**. Without
it, scanned Spanish pages OCR badly.

`pipeline.py` looks for `C:\Program Files\Tesseract-OCR\tesseract.exe` by
default. If you installed elsewhere, set the path instead of editing code:

```powershell
setx TESSERACT_CMD "D:\Tools\Tesseract-OCR\tesseract.exe"
```

Verify Spanish is present:

```powershell
tesseract --list-langs
```

`spa` must appear in the list.

## 2. Python

Needs Python 3.10 or newer.

```powershell
cd D:\SKETS\SpanishToEnglish
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

If PowerShell blocks the activate script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

## 3. Run

```powershell
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000

The first launch downloads the Argos es→en model (~100 MB, one time, needs
internet). Everything after that runs offline.

## Troubleshooting

**`ModuleNotFoundError: No module named 'app'`** — run uvicorn from the project
root, not from inside `app\`.

**`TesseractNotFoundError`** — the `TESSERACT_CMD` path is wrong. Check it with
`Test-Path "C:\Program Files\Tesseract-OCR\tesseract.exe"`.

**Scanned output is garbled** — the `spa` language data is missing. Re-run the
Tesseract installer and tick Spanish.

**`insert_htmlbox` AttributeError** — your PyMuPDF is too old.
`pip install --upgrade "PyMuPDF>=1.24"`. The code falls back to `insert_textbox`,
but auto-fit quality is worse.

**Antivirus flags the .venv** — common false positive on freshly built
Python environments; whitelist the folder.
