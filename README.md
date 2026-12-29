# Viacheslav Radionov · AI Engineer

**Lead Software Engineer · AI-Driven Development & Architecture · Claude Certified Architect**

Warsaw, Poland (GMT+1) · Full right to work in the EU

[![LinkedIn](https://img.shields.io/badge/LinkedIn-radzivonau-0A66C2)](https://www.linkedin.com/in/radzivonau)
[![Claude Certified Architect](https://img.shields.io/badge/Claude_Certified_Architect-Foundations-D97757?logo=claude&logoColor=white)](https://www.credly.com/badges/3b8cd048-3f9d-43ad-845c-41667bbe1f74/public_url)

## Summary

I build agentic systems, LLM features and the engineering practices that make AI agents safe to use on real codebases. Behind that are 15+ years of enterprise and high-load systems: a B2B procurement platform with search over 500K+ products, an affiliate platform processing 100K+ leads a day, and sports-media sites with peaks of up to 100K concurrent users.

Claude Code is my primary development environment on client projects, from specs and architecture to code, tests and review. I also set it up for teams: conventions, project memory, permissions, hooks and guardrails that keep agents away from secrets.

With AI the language matters less than it used to. My core stack is PHP and JavaScript/TypeScript, and I also ship Swift, Python, Ruby on Rails, mobile and infrastructure work. What carries across all of them is judgment about architecture, data, performance and security, and knowing where AI-generated code still needs an engineer.

## What I build with AI

### Agent orchestrator

A kanban board that turns emails and tasks into Claude Code runs in the right repository, following that repository's own conventions.

```mermaid
flowchart LR
    mail([Email]) --> board
    human([Me]) <--> board
    tg([Telegram]) <--> board

    subgraph cf [Cloudflare]
        board[Board and API<br/>Worker + D1]
        context[(Project context<br/>R2 + AI Search)]
        mcp[MCP server]
        board --> context
        context --> mcp
    end

    subgraph mac [Local runner]
        runner[Python runner] --> agent[Claude Code<br/>in a git worktree]
    end

    runner <-->|outbound only| board
    mcp --> agent
    agent --> pr([Pull request])
```

- **Pipeline:** separate plan, implementation, review and test steps, with screenshots attached to the results.
- **Shared context over MCP:** repositories, issues, mail, calls and past decisions in one hybrid search (semantic and keyword), so an agent starts a task already knowing the project.
- **Security by design:** the runner only makes outbound requests, secrets are stripped before anything is stored, and retrieved text is passed to the model as data, never as instructions.

*TypeScript, Cloudflare Workers, D1, Durable Objects, R2, AI Search, MCP, Python, Claude Code, Anthropic API*

### Real-time call assistants

- **Juggler**, a native macOS app: on-device transcription with Whisper and Silero VAD, speaker diarization, translation through Apple Translation or Ollama, live hints from Claude Code, and a built-in MCP server that lets other agent sessions read transcripts and search call history. *Swift, whisper.cpp, Ollama, MCP*
- **Softwing**, a Chrome side panel: live tab transcription through Deepgram, streaming replies, translation and summaries, with a choice of OpenAI, Claude or DeepSeek. *TypeScript, Manifest V3, Deepgram*

### LLM features in products

- Pipelines that combine LLMs with web search and structured outputs, using confidence scoring to split automatic decisions from human review.
- RAG for multilingual search, and AI services for data embedding.
- [brama.online](https://brama.online), my own product in production: a catalogue of Belarusian YouTube that updates in real time and processes and translates video descriptions with the OpenAI API.

<sub>The orchestrator, Juggler and Softwing live in private repositories. I'm happy to walk through them on a call.</sub>

## Experience

### Lead Software Engineer, AI-Driven Development · [Vention](https://ventionteams.com)
<sub>Jan 2025 – Present</sub>

- Lead engineer on an enterprise B2B procurement platform, working AI-first: Claude Code drives specs, architecture, implementation, tests and code review.
- Automated the delivery workflow with CLAUDE.md conventions, hooks, permission guardrails, agent-driven task pipelines and CI/CD automation.
- Set up AI practices for the team; run technical interviews and onboarding.
- Built Elasticsearch search over 500K+ products with sub-second responses, atomic checkout with data snapshots, and adaptive rate limiting driven by API response headers.
- Integrated Amazon Business API and Microsoft Dynamics; analysed the architecture for multi-tenant pricing and per-tenant data isolation.

*Claude Code, MCP, PHP 8.5, Laravel 13, Octane, Filament 5, Elasticsearch, Redis, AWS*

### Software Engineer · [Vention](https://ventionteams.com)
<sub>Nov 2021 – Jan 2025</sub>

- Architected a high-load affiliate marketing platform on Hexagonal Architecture and DDD, with asynchronous processing of 100K+ leads per day.
- Worked on a sports-media platform with dozens of sites on one codebase and peaks of up to 100K concurrent users, optimizing database queries and plugins.
- Built a content migration system from Elementor to Gutenberg, React-based blocks and multilingual WordPress solutions.

*PHP, Slim, MySQL, ClickHouse, Redis, Node.js, AWS (Lambda, S3, SQS, DynamoDB, SES), Jenkins, React*

### Software Engineer · [Your.Beer](https://your.beer) (OneStar OÜ)
<sub>Jan 2018 – Oct 2021</sub>

A platform for breweries, pubs, beer shops and their customers: 350+ venues in 35+ cities, 100K+ beers, 50K+ click-and-collect orders.
- Designed the backend and frontend architecture and built the JSON API for mobile, web and third-party apps.
- Integrated Untappd, Leaflet and Stripe; guided and managed the development team.

*PHP, Laravel, Vue.js, MySQL*

### Software Engineer · VicMan
<sub>Sep 2015 – Jan 2018</sub>

- Developed and managed [sur.ly](https://sur.ly), a service for outbound link management and traffic analytics, with CMS plugins, toolbars and widgets.
- Supported Website Informer, a high-load PHP/MySQL service.

### Earlier
<sub>2004 – 2017</sub>

- **Senior PHP Developer · [Onliner.by](https://www.onliner.by)** (2010 – 2012): a media and e-commerce portal with 700K+ daily users. Optimized a forum with millions of messages and built the car marketplace module and unified authorization.
- **PHP Web Developer · Dizzain** (2007 – 2009): development and support of several dozen websites.
- **Freelance** (2004 – 2017): databases and caching, third-party API integrations, CMS plugins, administration of high-load Linux servers.

## Skills

- **AI & LLM:** agentic systems, RAG, embeddings, structured outputs, confidence scoring with human review, MCP servers, Claude API, OpenAI API, Gemini, DeepSeek, OpenRouter, Ollama
- **AI-assisted engineering:** Claude Code (project memory, hooks, permissions, guardrails), Claude Agent SDK, AI code review, team enablement, Cursor, Copilot
- **Languages & frameworks:** PHP 8, Laravel, Symfony, Slim, JavaScript/TypeScript, Node.js, Vue.js, Nuxt, React, Tailwind
- **Architecture:** Hexagonal Architecture, DDD, high-load systems, asynchronous processing, multi-tenancy, API design
- **Data & search:** MySQL/MariaDB, ClickHouse, Elasticsearch, Redis, MongoDB
- **Cloud & infra:** AWS (Lambda, S3, SQS, DynamoDB, SES), Cloudflare Workers, Docker, Ansible, Nginx, Jenkins, GitHub Actions
- **Quality:** PHPStan, PHPUnit

## Open source

- [laravel-sluggable-redirect](https://github.com/Slaver/laravel-sluggable-redirect): my maintained fork, with Laravel 13 support, per-type unique redirects and integration tests
- [macos-by-keyboard](https://github.com/Slaver/macos-by-keyboard): Belarusian keyboard layout for macOS; my fork adds typographic shortcuts
- [alaouy/YouTube](https://github.com/alaouy/YouTube/pull/183): contributed support for custom channel URLs
- [kohana-vk](https://github.com/Slaver/kohana-vk) and [kohana-wordpress](https://github.com/Slaver/kohana-wordpress): early authentication modules for the Kohana framework

## Certification & education

- [Claude Certified Architect – Foundations](https://www.credly.com/badges/3b8cd048-3f9d-43ad-845c-41667bbe1f74/public_url), Anthropic, 2026
- BSc, Faculty of History, Belarusian State University

## Languages

Belarusian and Russian (native) · English and Polish (intermediate)
