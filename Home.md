# Xibalba

Xibalba is a small program that stands in front of a website and keeps AI crawlers and other abusive bots away, without sending anything about visitors to a third party. It is one file without dependencies, runs on a Raspberry Pi, and is free software.

New here? Start with [Getting started](Getting-Started). Sent here by a security check? Read [Why am I seeing a security check?](Why-am-I-seeing-a-security-check).

## Design

| Page | What it covers |
|------|----------------|
| [Specification](Specification) | What Xibalba is meant to do |
| [Challenge](Challenge) | The security check: how it works, its settings |
| [Parity](Parity) | What Anubis offers and where Xibalba stands |

## Administrative guides

| Page | What it covers |
|------|----------------|
| [Getting Started](Getting-Started) | Install and set up, step by step |
| [Environments](Environments) | nginx, Caddy, Apache, HAProxy, Traefik, Docker, systemd, Kubernetes |
| [Applications](Applications) | WordPress, htmx and pages that load parts of themselves, starting from a robots.txt |
| [Configuration](Configuration) | Every setting, its default and its allowed values |
| [Rules](Rules) | How to write rules and how they are evaluated |
| [Crawlers](Crawlers) | Crawler classes, presets, how identity is verified |
| [Limits](Limits) | Request limits per client |
| [Countries](Countries) | Rules by country |
| [Networks](Networks) | Rules by network operator (AS number) and by address lists |
| [Trap](Trap) | The hidden link that catches crawlers, and the maze |
| [Subrequest Authentication](Subrequest-Authentication) | The web server asks Xibalba instead of passing requests through |
| [Link Previews](Link-Previews) | Open Graph tags for pages behind the security check |
| [Statistics](Statistics) | Counters kept on disk by the hour |
| [Metrics](Metrics) | The numbers for a monitoring system |
| [Web Interface](Web-Interface) | The optional overview in the browser |
| [Operations](Operations) | Running, updating, troubleshooting |
| [Privacy](Privacy) | What is stored and what is not |
| [Sponsors](Sponsors) | What is free and what the sponsor license adds |
| [FAQ](FAQ) | Questions operators ask |
| [Handbuch](Handbuch) | The operator handbook in German |

## User guides

| Page | What it covers |
|------|----------------|
| [Why am I seeing a security check](Why-am-I-seeing-a-security-check) | For visitors of a protected website |

## Developer guides

| Page | What it covers |
|------|----------------|
| [Architecture](Architecture) | How the program is divided and how failures are contained |
| [Development](Development) | Building, testing, adding a component |
| [Maintaining](Maintaining) | Releases and the license key |
| [Decisions](Decisions) | Why things are the way they are |
| [Roadmap](Roadmap) | What is built and what comes next |
