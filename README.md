# AI Lead Generation & Outreach CRM

Self-hosted B2B lead generation and outreach CRM that never mass-sends by default.

<p>
  <a href="https://zhirai.cloud/#work/ai-lead-generation-crm"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/ai-lead-generation-crm/releases"><img src="https://img.shields.io/badge/version-v1.1.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/ai-lead-generation-crm · [Releases](https://github.com/zhirai-tech/ai-lead-generation-crm/releases) · [中文文档](README.zh-CN.md)

It chains the outbound workflow into one line: product notes, ICP, company discovery, rule-based scoring, personalised drafts, human approval, sending, reply triage and pipeline.

Scoring uses rules-v1, where every point shows which rule produced it and why a lead was excluded. Data lives in local SQLite in WAL mode with backups and audit logs.

![AI Lead Generation & Outreach CRM](docs/screenshots/desktop-first-run.png)

## Features

- Companies and contacts with source and verification records, email confidence levels
- ICP: countries, company types, size, keywords, exclusions, minimum score
- Discovery tasks: web / CSV sources, email inference, MX validation
- Outreach: templates, AI drafts, compliance hints, human approval, send pipeline
- Inbox: reply triage, suggested replies, manual takeover, sales pipeline

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Windows / Node.js 22.5+ |
| Stack | Node.js / SQLite / Electron |
| Node.js | >= 22.5 (uses the built-in node:sqlite) |
| Database | SQLite in WAL mode, no separate server |
| Optional | Playwright for web lead discovery |
| Desktop build | Windows Basic packaging uses Electron 45 and needs Node 22.5+ |

## Install

1. **Run from source** — Install dependencies, copy env vars, initialise the database, start.

   ```bash
   npm install
   cp .env.example .env
   npm run init-db
   npm start
   ```

2. **Open the console** — Default address http://127.0.0.1:4173

3. **Or use the Windows build** — Download ZHIRAI-1.1.0-1025-Windows-Basic.zip and run START-WINDOWS-BASIC.bat.

4. **Run tests**

   ```bash
   npm test
   ```

## Usage

- Skip the build: grab the [release package](https://github.com/zhirai-tech/ai-lead-generation-crm/releases/download/v1.1.0-1025-basic/ZHIRAI-1.1.0-1025-Windows-Basic.zip)
- Runs on: Windows / Node.js 22.5+

## FAQ

**Q: Does it mass-send emails?**

No. The desktop test build ships with GLOBAL_SEND_PAUSED=1 and every send needs human approval. Real sending also requires SPF/DKIM/DMARC, unsubscribe and suppression lists.

**Q: Startup fails on a migration gate?**

Database migrations require MIGRATION_EXPECTED_DB_PATH and MIGRATION_ALLOWLIST to be set explicitly.

**Q: How are the tests doing?**

Latest run: 428 tests, 427 passed, 1 skipped, 0 failed.

**Q: Which parts are not verified yet?**

Real company discovery, external search, site crawling and real SMTP/IMAP delivery are not fully proven, and there is no human-labelled baseline for lead quality, so no accuracy percentage is promised.

## Changelog

| Version | Date |
| --- | --- |
| `v1.1.0` | 2026-12-20 |
| `v1.0.3` | 2026-12-06 |

Full history and assets: [Releases](https://github.com/zhirai-tech/ai-lead-generation-crm/releases).

## Known issues

- Real company discovery, external search, site scraping and real SMTP/IMAP delivery are not fully proven yet.
- There is no human-labelled ground truth for lead qualification, so no accuracy figures are claimed.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [DEPLOY.md](DEPLOY.md)
- [FEATURE_STATUS.md](FEATURE_STATUS.md)
- [PROJECT-STATUS-v1.1.md](PROJECT-STATUS-v1.1.md)
- [REQUIREMENTS.md](REQUIREMENTS.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
