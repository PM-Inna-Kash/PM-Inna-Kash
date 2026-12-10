# Telegram Automation Assistant — portfolio case

[Русская версия](telegram-automation-case-ru.md)

**Evidence updated December 10, 2026:** self-initiated portfolio project using AI-assisted development, not a commissioned client delivery.

**Try:** [Open the Telegram bot](https://t.me/Inna_Automation_2026_bot). Commands: `/demo` (market comparison), `/rats` (correlation experiment), `/about` (overview), `/start` (bilingual intake).

## Business problem

Teams need to collect structured requests, connect external data and turn repetitive reporting into accessible summaries. This demonstration combines those steps in Telegram.

## Architecture and my role

- Bilingual five-question intake designed to obtain explicit consent before forwarding a lead.
- Cached Bitcoin and S&P 500 comparison, chart, and AI-assisted interpretation.
- NYC 311 rat-sighting complaint counts combined with market data in a playful correlation experiment.
- Telegram Bot API, Cloudflare Workers, D1/SQL, external APIs and Workers AI; scheduled refresh, caching, bounded retries and fallback behavior.
- My role: product/workflow design, AI-assisted implementation, integration, deployment configuration and acceptance testing.

## Verified example and limitations

On December 9, 2026, following a refresh timeout fix and manual scheduled run, the updated English Rat Index report was observed in Telegram: 1,352 complaint reports (Nov 9–Dec 7), 19 matched daily changes, Pearson r = −0.16 with BTC and +0.34 with S&P 500.

The figures describe complaints, not individual animals. Correlation is not causation or evidence of predictive performance. The next new-date automatic refresh, Russian Rat Index rendering and full lead-intake journey remain to be verified. Earlier Telegram screenshots confirmed the market chart and profile buttons; not a new end-to-end test. No customer revenue, conversion, ROI or SLA claimed.

## Transferable deliverables

Discovery and acceptance criteria; bot conversation design; API integration; cached data pipelines; failure handling; QA and handover. Possible adaptations include sales and operational reporting, CRM intake and inventory alerts. Third-party API terms, privacy, access and operating costs require separate agreement.

[Website](https://inna-kashtanova.com/) · [LinkedIn](https://www.linkedin.com/in/pminnaka/)
