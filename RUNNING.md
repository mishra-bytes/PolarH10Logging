# Running PolarH10 Logging from the terminal

These steps run the app from the source code on Windows. Use **PowerShell**, opened in
the project folder (the one with `pyproject.toml` in it).

## 1. One-time setup

You need Python 3.12 or newer. The easiest way to get it is with
[uv](https://docs.astral.sh/uv/), which downloads Python for you:

```powershell
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -e ".[dev]"
```

If you already have Python 3.12 installed, this does the same thing without uv:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python -m pip install -e ".[dev]"
```

This creates a `.venv` folder inside the project. You only do this once.

## 2. Open the app

```powershell
.\.venv\Scripts\python -m polarh10logging
```

Put on the strap, click **Find my Polar H10**, then **Connect**.

To try the app without a strap, add `--fake` to use a simulated one:

```powershell
.\.venv\Scripts\python -m polarh10logging --fake
```

## 3. Record without the window (optional)

Find nearby straps:

```powershell
.\.venv\Scripts\python -m polarh10logging --scan
```

Record a session for participant `P07` (stop with **Ctrl+C**):

```powershell
.\.venv\Scripts\python -m polarh10logging --record --participant P07
```

Useful extras: `--ecg` (raw ECG), `--acc` (accelerometer), `--duration 30` (stop after
30 minutes), `--out D:\Data` (where to save). Add `--fake` to any of these to test without a
strap. Run with `--help` to see every option.

Recordings go to `Documents\PolarH10Logging` unless you pass `--out`.

## 4. Run the tests (optional)

```powershell
.\.venv\Scripts\python -m pytest
```

## If something goes wrong

- **"Python was not found"**: Python isn't installed. Use the uv commands in step 1.
- **The strap won't connect**: close Polar Flow or Polar Beat on your phone, and make sure no
  other copy of the app is open.
- **The window doesn't open**: install the Microsoft Edge WebView2 Runtime (already on
  Windows 11).
