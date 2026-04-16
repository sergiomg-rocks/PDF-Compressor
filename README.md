# compress pdf

A self-hosted PDF compression tool. Upload a PDF, pick a compression level, and download the result. No files are stored — everything is processed in memory and cleaned up immediately.

My mom needed something easy to lightweight her pdfs.

Built with Python, Bottle, Ghostscript, and Gunicorn. Runs on Alpine Linux. Took inspiration from Paperweight.

## Compression levels

| Level | Description |
|-------|-------------|
| **Good Enough** | Converts to grayscale, downsamples to 72 dpi. Best for archiving documents where color doesn't matter. |
| Screen | Low resolution, smallest file size. |
| Ebook | Medium resolution, good for digital reading. |
| Printer | High resolution, suitable for printing. |
| Prepress | Very high resolution, for professional print. |
| Default | Balanced output across a variety of uses. |

## Running with Docker Compose

```bash
cd pdf-compressor
docker compose up -d
```

Open http://localhost:8000

To rebuild after changes:

```bash
docker compose up --build -d
```

## Running with Docker directly

```bash
docker build -t pdf-compressor .
docker run -d -p 8000:8000 pdf-compressor
```

## Running manually

Requires Python 3.9+ and Ghostscript installed on your system.

```bash
pip install -r requirements.txt
python app.py
```

Open http://localhost:1234