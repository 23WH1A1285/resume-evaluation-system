# Resume Evaluation System

Run the frontend (Next.js) and backend (Spring Boot).

Prerequisites:
- Node.js (>=18)
- pnpm (or npm/yarn)
- Java 17+ and Maven

Install frontend dependencies:

```bash
pnpm install
```

Run frontend dev server:

```bash
pnpm run dev
```

Run backend (Spring Boot):

```bash
pnpm run dev:backend
# or from the backend folder
cd spring-boot-backend
mvn spring-boot:run
```

> **Note:** The backend uses Apache Tika to extract text from uploaded resumes. Scanned or image‑based PDFs won't yield any text. An OCR fallback is available via [Tess4J](https://github.com/nguyenq/tess4j), but it **requires the native Tesseract binary** to be installed and discoverable.  
> * macOS: `brew install tesseract`  
> * Ubuntu/Debian: `sudo apt install tesseract-ocr`  
> * Windows: download from the Tesseract repo or use Chocolatey (`choco install tesseract`).  
>  
> When Tesseract is missing the backend will start but OCR is disabled; you’ll see a message like `Tess4J initialization failed, OCR disabled:` in the server log. In that case uploads of scanned PDFs will return a *warning* rather than a 500 error and you’ll still be able to paste text manually.  
>  
> If text still can’t be extracted and no warning is shown, check the backend log for errors and make sure the service is running on port 8081.

Run both together:

```bash
pnpm run dev:all
```

Build frontend:

```bash
pnpm run build
pnpm run start
```

If you don't have pnpm you can use npm:

```bash
npm install
npm run dev
```
