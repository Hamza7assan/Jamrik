# JAMRIK

**AI-powered customs clearance platform.** JAMRIK reads shipment documents, checks them for problems, suggests customs (HS) codes and generates the customs declaration as a PDF.

It was built by a team of four as a Computer Science graduation project at Jordan University of Science and Technology (JUST).

## What it does

- **HS code suggestion:** finds the closest entries among 7,757 customs codes (RAG with ChromaDB), then uses Gemini to choose the code and duty rate.
- **Invoice extraction:** reads the details from an uploaded invoice.
- **Invoice comparison:** compares two invoices and reports the differences.
- **Document analysis:** reviews all the documents of a shipment together.
- **Declaration generation:** builds a multi-item customs declaration as a PDF.
- **Shipment management:** users register, sign in, create shipments, upload documents and track status.

## Architecture

```mermaid
flowchart LR
    UI["Frontend<br/>Next.js, port 3000"] --> API["Backend API<br/>Spring Boot, port 8080"]
    API --> DB[("PostgreSQL")]
    API --> FILES["Cloudinary<br/>file storage"]
    API --> AI["AI service<br/>FastAPI, port 8000"]
    AI --> VDB[("ChromaDB<br/>customs codes")]
    AI --> LLM["Gemini"]
```

| Part | Folder | Built with |
| --- | --- | --- |
| Backend API | `jamrik-final/backend` | Java 21, Spring Boot 4, Spring Security, Spring Data JPA |
| Frontend | `jamrik-final/frontend` | Next.js, React, TypeScript |
| AI service | `jamrik-ai-service` | Python, FastAPI, ChromaDB, Gemini |

## Run it with Docker

1. Clone the repository:

   ```bash
   git clone https://github.com/Hamza7assan/Jamrik.git
   cd Jamrik
   ```

2. Create a `.env` file in the root folder:

   | Variable | Used by |
   | --- | --- |
   | `GEMINI_API_KEY_1` (up to `GEMINI_API_KEY_7`) | AI service |
   | `SPRING_AI_GOOGLE_AI_API_KEY` | Backend API |
   | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Backend API |

   `docker-compose.yml` passes this file to the AI service only. Add `env_file: .env` to the `jamrik_backend` service so the backend gets its keys too.

3. Start everything:

   ```bash
   docker compose up -d
   ```

4. Load the customs codes into the vector database, then restart the AI service:

   ```bash
   docker compose exec jamrik_ai python db_setup.py
   docker compose restart jamrik_ai
   ```

5. Open http://localhost:3000.

## Tests and CI

GitHub Actions runs the frontend and backend tests on every push and pull request to `main`, then builds and pushes the Docker images. A second workflow runs security scans with TruffleHog and CodeQL.
