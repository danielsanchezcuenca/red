# REE Scraper (Google Cloud Ready)

Este microservicio utiliza FastAPI + Playwright para extraer datos de Red Eléctrica Española incluso si están protegidos por Incapsula.

## Cómo usar

```bash
docker build -t ree-scraper .
docker run -p 8080:8080 ree-scraper