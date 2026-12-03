# SuperAsk.AI – Demo 2

**CSCI 441 – Software Engineering | Team AO3 | Fall 2026**

## Project Overview

SuperAsk.AI is a bilingual AI-powered government service assistant designed to simplify access to Cambodian government information and public services.

Users can ask questions in Khmer or English through the website, Telegram bot, or Telegram Mini App, receive answers with source citations where available, and ask contextual follow-up questions.

## Live Application

- [SuperAsk.AI Website](https://superask.vercel.app)
- [Telegram Bot](https://t.me/superask168_bot)

## Demo 2 Deliverables

This directory contains the final demonstration materials and cumulative project documentation covering the entire semester, from project initiation through Demo 2.

| Document | Description |
|---|---|
| Presentation Slides (PDF) | Product overview, project progress, usability, new functionality, automation, system integration, and reliability. |
| Product Brochure | Product purpose, target users, core features, and automated question-answering workflow. |
| Technical Documentation | Installation, configuration, system architecture, APIs, retrieval mechanisms, testing, deployment, and maintenance. |
| User Documentation | Instructions for using the assistant, switching languages, checking sources, managing conversations, and submitting feedback. |
| Integration Testing | Cross-channel testing, API validation, authentication, security mechanisms, and recorded testing results. |
| Individual Contributions Breakdown | Cumulative individual contributions across Reports One, Two, and Three, Demo 1, and Demo 2. |

## Key Features and Technical Achievements

- Bilingual question answering in Khmer and English.
- Shared answer engine across web chat, Telegram bot, and Telegram Mini App.
- Retrieval-augmented generation (RAG).
- Hybrid information retrieval and source ranking.
- Source citations and freshness indicators.
- Recent conversations and contextual follow-up questions.
- User feedback and incorrect-answer reporting.
- Government website crawling and expanded information retrieval.
- Office contact information and map links where available.
- Configurable AI model providers and fallback mechanisms.
- Facebook Messenger integration, subject to deployment configuration.
- Optional live web search, subject to configuration.
- API authentication, origin checks, and rate limiting.
- Safety guardrails and handling of unsupported questions.
- Automated unit and integration testing.
- Continuous integration and deployment (CI/CD) workflows.

## Demo 2 Presentation Roadmap

| Presenter | Presentation Topic |
|---|---|
| Yean Fong | Product overview, problem statement, objectives, and progress since Demo 1 |
| Sereyprophea Sarin | User experience and minimal user effort |
| Phallamonunhh Chun | New features and functional software demonstration |
| Bunkheang Heng | Back-end architecture and automated data processing |
| Heejae Choi | System integration, testing, and reliability |
| Doungkhe Neang | Project achievements, future improvements, and conclusion |

## Electronic Project Archive

The Demo 2 materials form part of the complete SuperAsk.AI Electronic Project Archive, covering all stages of project development throughout the semester.

### Previous Project Deliverables

- [Project Proposal](../proposal/)
- [Report One](../report-1/)
- [Report Two](../report-2/)
- [Report Three](../report-3/)
- [Demo 1](../demo-1/)

### Source Code and Supporting Materials

- [Complete Project Repository](../../)
- [Application Source Code](../../app/)
- [User Interface Components](../../components/)
- [Back-end Libraries](../../lib/)
- [Unit and API Integration Tests](../../tests/)
- [Cross-channel Integration Tests](../demo-1/3_integration_testing/)
- [Knowledge Base and Data](../../data/)
- [Data Collection and Utility Scripts](../../scripts/)

The application source code, automated tests, configuration files, knowledge base, and data collection scripts are maintained in their existing repository locations to avoid unnecessary duplication and ensure consistency across project deliverables.

Installation, execution, testing, deployment, and maintenance instructions are provided in the Technical Documentation and the main repository README.

## Running the Tests

Run the following commands from the repository root using Node.js 22 and npm:

```bash
npm ci
npm test
npm run test:integration
npm run test:coverage
npm run check
```

The automated testing suite covers web and Telegram functionality, API validation, authentication, security mechanisms, source retrieval, and error-handling scenarios.

## Future Improvements

- Further expansion of the verified government-service knowledge base.
- Further development of dedicated office contact and map lookup functionality.
- Expanded government information collection through additional channels.
- Continued improvements to retrieval accuracy, response quality, and system reliability.

## Team Members

- Yean Fong
- Doungkhe Neang
- Sereyprophea Sarin
- Phallamonunhh Chun
- Bunkheang Heng
- Heejae Choi

## Conclusion

Demo 2 represents the final demonstration of SuperAsk.AI and highlights the technical achievements of Team AO3 throughout the semester, including functional development, automated information processing, usability improvements, system integration, and software reliability.

The accompanying documentation reflects the cumulative development of the project, including the original functionality demonstrated in Demo 1 and subsequent improvements completed for Demo 2.

---

**CSCI 441 – Software Engineering | Team AO3 | Fall 2026**

