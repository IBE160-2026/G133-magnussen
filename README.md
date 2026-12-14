# Group G133

Group project for **IBE160 Programming with AI** at Molde University College, autumn 2026 (15 credits).

This repository contains the application and records how the group developed and tested it using AI. AI Study Buddy is designed for Norwegian students. The application interface is in Norwegian, and the project documentation is in English.

## Members

- Sara K. Magnussen

## Run AI Study Buddy

- [Setup and demo on macOS](app/README.md)
- [Submission test](app/TESTLOGG.md)

### Testing with and without AI generation

The bundled demo PDF (`app/demo-anatomi-ai-study-buddy.pdf`) is intended for demonstration without an API key. Keep AI generation disabled when testing this file.

To test actual AI generation, use another text-based PDF and configure your own API key according to the setup instructions.

**Verified test results (14 December 2026):**

- Successful local startup from a fresh GitHub clone.
- All 48 automated tests passed.
- The offline demo works without an API key.
- AI generation was successfully tested with two different PDF documents.

**Known limitation:** AI generation with the bundled demo PDF may fail. The underlying cause has not been confirmed.

API keys must not be committed to the repository.

## Planning and development

- [Product brief](product-brief.md)
- [Early ideas and MVP scope](.docs/planning-artifacts/forarbeid/brainstorming.md)
- [Research and technical trials](.docs/planning-artifacts/forarbeid/research.md)
- [Product requirements (PRD)](.docs/planning-artifacts/prds/prd-Programmering%20med%20AI%202026-2026-11-04/prd.md)
- [Design and UX](.docs/planning-artifacts/ux-designs/ux-AI-Study-Buddy-2026-11-14/README.md)
- [Architecture](.docs/planning-artifacts/architecture/technology.md)
- [Epics and user stories](.docs/planning-artifacts/epics.md)
- [Sprint planning](.docs/planning-artifacts/sprint-plan.md) and [BMAD sprint status](.docs/planning-artifacts/sprint-status.yaml)
- [Development iterations](.docs/planning-artifacts/forarbeid/iterasjoner.md)
- [AI prompt documentation](.docs/prompts/README.md)

The application code and demo PDF are in `app/`. Planning documents are in `.docs/planning-artifacts/`, and project logs are in `.logs/`.
