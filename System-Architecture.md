# Morning Download System Architecture

> Last verified: August 20, 2026

Morning Download is a lightweight, two-part publishing system. GitHub is the content system: a scheduled task produces Markdown briefings, pull requests provide editorial review, and GitHub Actions compiles approved content into a JSON feed. OpenAI Sites is the application host: a separately deployed React application reads that feed and renders [morning-download.com](https://morning-download.com/). Cloudflare provides DNS, TLS routing, edge execution, and static-asset delivery.

## Executive flow

```mermaid
flowchart LR
    A[Daily News Brief task] --> B[Markdown pull request]
    B --> C[Review and corrections]
    C --> D[GitHub main branch]
    D --> E[Generated briefs.json feed]
    E --> F[OpenAI Sites application]
    F --> G[Cloudflare edge]
    G --> H[Reader at morning-download.com]
```

## Stack at a glance

| Layer | Technology | Responsibility |
|---|---|---|
| Content authoring | Scheduled Daily News Brief task | Researches and writes each daily edition |
| Source of truth | [GitHub content repository](https://github.com/acoomes/morning-download) | Stores Markdown briefings and source links |
| Editorial quality gate | GitHub pull requests, native Codex review, Codex Action | Checks factual corrections and blocks unresolved high-priority issues |
| Feed generation | Node.js 22 script | Parses every Markdown file into `site/briefs.json` |
| Content CI/CD | GitHub Actions | Updates the feed through a protected branch and pull request |
| Front end | React Server Components, Next-style routing, Vinext/Vite/Rolldown | Server-renders the briefing UI and hydrates interactive controls |
| Application hosting | OpenAI Sites | Stores and deploys versioned application builds |
| Runtime | Cloudflare Worker infrastructure | Executes the server-rendering application |
| DNS and TLS | Cloudflare DNS and OpenAI Sites custom domains | Routes the apex and `www` hostnames to the Sites deployment |
| Persistent data | GitHub | The Sites project has no attached D1 database |
| Browser analytics | Cloudflare browser-insights beacon | Provides basic client-side telemetry |

## Content publishing architecture

The content repository currently contains 144 editions spanning April 1 through August 20, 2026: 142 daily editions plus one evening and one special edition. The generated JSON feed is approximately 1.56 MB.

```mermaid
flowchart TD
    subgraph Authoring["1. Authoring"]
        T[Scheduled Daily News Brief task]
        M[New Markdown file]
        T --> M
    end

    subgraph Review["2. Review and approval"]
        PR[GitHub pull request]
        NR[Native Codex initial review]
        CR[Codex follow-up review after corrections]
        BP[Required checks and branch protection]
        M --> PR --> NR
        NR -->|correction commit| CR --> BP
    end

    subgraph Publishing["3. Deterministic feed publishing"]
        MAIN[Merge into main]
        GEN[Node feed generator]
        JSON[site/briefs.json]
        FPR[Automated protected feed PR]
        BP --> MAIN --> GEN --> JSON --> FPR --> MAIN
    end

    subgraph Delivery["4. Website"]
        APP[OpenAI Sites app]
        UI[Rendered archive and latest edition]
        JSON -. runtime content source .-> APP --> UI
    end
```

Each edition is a standalone file such as the [August 20 briefing](https://github.com/acoomes/morning-download/blob/main/briefs/2026-08/2026-08-20.md). The Markdown contains:

- World and market stories
- AI and agentic-systems stories
- Sleeper story and one-line summary
- Original external source links

The website does not research or scrape news when a reader visits. News acquisition and synthesis happen upstream in the scheduled task.

The [feed generator](https://github.com/acoomes/morning-download/blob/main/.github/scripts/generate-site-feed.mjs) reads every `briefs/YYYY-MM/*.md` file and extracts the date, edition type, story arrays, icons, titles, analysis, closing material, and source links. It sorts editions newest-first and writes one machine-readable feed.

The [publishing workflow](https://github.com/acoomes/morning-download/blob/main/.github/workflows/publish-site-feed.yml) updates that feed through branch protection rather than writing directly to `main`.

The [Codex correction workflow](https://github.com/acoomes/morning-download/blob/main/.github/workflows/codex-correction-gate.yml) reviews correction commits against the exact pull-request head, carries forward earlier high-priority findings, waits for required checks, and can squash-merge a clean correction.

### Markdown data contract

The parser relies on exact headings and Markdown patterns. Older April editions use an earlier format, which is why some archive entries report zero sources even when their underlying Markdown may use differently formatted references. Changes to the briefing template should therefore be coordinated with the feed parser.

## Hosting and request flow

The application is hosted as a public OpenAI Sites project. The production build is a Cloudflare Workers-compatible Vinext application.

Domain routing:

- `morning-download.com` points to OpenAI Sites apex targets.
- `www.morning-download.com` points to `custom-domains.chatgpt.site`.
- Both custom hostnames have active TLS.
- The DNS records point directly to OpenAI Sites' Cloudflare-hosted custom-domain service rather than to a Cloudflare Pages project or Worker in the site's personal Cloudflare account.

```mermaid
sequenceDiagram
    participant R as Reader
    participant DNS as Cloudflare DNS
    participant S as OpenAI Sites / Cloudflare Worker
    participant G as GitHub JSON feed
    participant B as Browser UI

    R->>DNS: Resolve morning-download.com
    DNS-->>R: OpenAI Sites edge targets
    R->>S: GET /
    S-->>G: Obtain current briefing data
    G-->>S: Generated briefs.json
    S-->>R: Server-rendered HTML and React component data
    R->>S: Request /_next/static JavaScript and CSS
    S-->>R: Edge-cached static assets
    R->>B: Hydrate React interface
    B->>B: Search, filter, archive, and edition selection
```

The GitHub-feed request is strongly evidenced rather than directly visible in the public application source: the deployed application version predates the latest briefing, yet new GitHub content appears on the live site without an application redeployment. The repository also explicitly identifies `site/briefs.json` as the website feed.

### Production response behavior

- `/` returns server-rendered React/Next-style content.
- Response headers identify Vinext React Server Components and Cloudflare.
- The main document uses `Cache-Control: no-store, must-revalidate`, favoring freshness over full-page CDN caching.
- JavaScript and CSS under `/_next/static/` are served through Cloudflare and have been observed as cache hits.
- Search, section filters, and archive controls hydrate into an interactive React UI.
- Selecting an old edition changes displayed content without changing the `/` URL.

## Architectural implications

- **GitHub acts as the CMS and content database.** No D1 database is attached to the Sites project.
- **Daily publishing does not require an app deployment.** Application code and editorial content have separate lifecycles.
- **The public repository is the content source, not the front-end source.** The UI code lives in an OpenAI Sites-managed source repository and versioned deployment archive.
- **Freshness depends on the publishing chain.** A failure in the scheduled task, pull-request merge, feed workflow, or feed retrieval can leave the site stale while the application remains healthy.
- **The archive has one browser URL.** Individual editions do not currently have indexable permalinks.
- **SEO infrastructure is minimal.** `/robots.txt` and `/sitemap.xml` currently return application 404 pages. Edition-specific URLs, a sitemap, and canonical handling between apex and `www` are the main discoverability opportunities.
- **The scheduled task is external to this repository.** Its exact prompt, search process, model, and source-selection rules cannot be verified from the site or public repository.

## System summary

**The scheduled task creates the journalism, GitHub governs and packages it, OpenAI Sites runs the React application, and Cloudflare delivers it to readers.**
