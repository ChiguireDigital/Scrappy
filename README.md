# Scrappy

Lightweight personal data exporter.

## Descargar

[Descargar Scrappy portable (Windows)](https://github.com/ChiguireDigital/Scrappy/releases/download/v1.0.4/Scrappy-portable-v1.0.4.zip)

Descomprime el ZIP y abre `Scrappy/Scrappy.exe`. No requiere Python instalado.

?ltima versi?n: **v1.0.4** ? [Todas las versiones](https://github.com/ChiguireDigital/Scrappy/releases)

## Run locally

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium
uvicorn app:app --reload
```

Open `http://127.0.0.1:8000`.

The scraper uses a fresh, non-persistent headless browser context for every job. It does not reuse Chrome profiles, cookies, credentials, or login sessions.
