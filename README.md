# Kedar Naik

**Senior full stack developer, C# and .NET, Product Owner.**

I have spent 14+ years building enterprise software, office automations, industrial applications and hardware integrations. I like practical tools that help teams see what went wrong and decide what to do next.

## Commercial work:
## AI Lead Research Agent

I built a self-hosted research agent that identifies organisations showing potential demand for enterprise survey and customer experience software.

The workflow monitors public procurement notices, corporate announcements and business initiatives to identify potential opportunities. It distinguishes early buying signals from formal procurement activity.

- Automated web research using a private search backend
- Evidence-based lead qualification and scoring
- Duplicate detection and relevance filtering
- Source traceability and human review
- Containerised deployment with isolated code execution

**Technology:** n8n · Docker · SearXNG · JavaScript · REST APIs · mTLS

## [DhiMed Health Kiosk](https://github.com/kedarnaik/DhiMed-Health-Kiosk)

A healthcare kiosk and clinic management platform. As Developer and Product Owner (April 2023 to December 2024), I owned the roadmap, worked with hardware manufacturers and delivered it to multiple clients.

- **Deployed:** four kiosks, including one in a primary health centre
- **Connected devices:** Bluetooth, OCR and NFC, with 70+ parameters captured
- **Stack:** Flutter for Android and web, Python with FastAPI, MongoDB and MySQL

The source code is private. The repository documents the product and my part in it.

## Featured project: [OpsPilot-AI](https://github.com/kedarnaik/OpsPilot-AI)

A warehouse vehicle starts to overheat. OpsPilot-AI spots it, explains why it was flagged, and opens one incident to work through.

- **Dashboard and API:** ASP.NET Core on .NET 10, with PostgreSQL
- **Anomaly detection:** a Python service using rules that give a reason for every alert
- **Incident workflow:** repeat alerts on a vehicle join its open incident, with an append-only history
- **Optional AI assistant:** runs locally, is read-only, and cites the stored records behind its answers
- **Automated checks:** .NET and Python tests run on every pull request

It is a demo: the telemetry is simulated and it has not been connected to live equipment. The [known limitations](https://github.com/kedarnaik/OpsPilot-AI/blob/main/docs/known-limitations.md) are written down.

**In progress:** Fault Replay, a browser version where you investigate a simulated vehicle fault yourself.

## Tools I use

C# · .NET · ASP.NET Core · EF Core · PostgreSQL · Python · FastAPI · GitHub Actions · Flutter · MongoDB · MySQL · n8n · Office automation · Windows Forms

## Get in touch

Questions or ideas about OpsPilot-AI are welcome in its [issues](https://github.com/kedarnaik/OpsPilot-AI/issues).
