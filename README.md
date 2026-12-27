# Kedar Naik

**Senior full stack developer, C# and .NET. UK.**

I have spent 14+ years building enterprise software, office automations, industrial applications and hardware integrations. I like practical tools that help teams see what went wrong and decide what to do next.

## Featured project: [OpsPilot-AI](https://github.com/kedarnaik/OpsPilot-AI)

A warehouse vehicle starts to overheat. OpsPilot-AI spots it, explains why it was flagged, and opens one incident to work through.

- **Dashboard and API:** ASP.NET Core on .NET 10, with PostgreSQL
- **Anomaly detection:** a Python service using rules that give a reason for every alert
- **Incident workflow:** repeat alerts on a vehicle join its open incident, with an append-only history
- **Optional AI assistant:** runs locally, is read-only, and cites the stored records behind its answers
- **Automated checks:** .NET and Python tests run on every pull request

It is a demo: the telemetry is simulated and it has not been connected to live equipment. The [known limitations](https://github.com/kedarnaik/OpsPilot-AI/blob/main/docs/known-limitations.md) are written down.

**In progress:** Fault Replay, a browser version where you investigate a simulated vehicle fault yourself.

## Also here

[agent-demo](https://github.com/kedarnaik/agent-demo): a travel-planning AI agent with tool use and document retrieval, as a Python command-line app and a Next.js web app. Flights and hotels are mock data.

## Tools I use

C# · .NET · ASP.NET Core · EF Core · PostgreSQL · Python · FastAPI · GitHub Actions

## Get in touch

Questions or ideas about OpsPilot-AI are welcome in its [issues](https://github.com/kedarnaik/OpsPilot-AI/issues).
