# AI-Ready Membership & Community Platform

**Industry:** Non-profit / community  ·  **Role:** Solution architect & builder (with AI pair-programming)  ·  **Status:** Phase 1 built; Phase 2 roadmap

## The problem
A national uniformed youth organisation (NGO) managing roughly 1,000 members ran on paper forms, spreadsheets, and email. Non-technical staff had no way to manage their own content, promotion and training decisions lived in inconsistent manual records, and — like many NGOs — the organisation wanted to reduce staff workload with AI but had no clear path to adopt it.

## What I built / designed
Phase 1 is live: a bilingual, serverless membership and community platform with a public site, a member portal, events, and a CMS that lets non-technical staff manage content without engineering support. Promotion and training governance is encoded as typed rules with audit trails, turning messy manual processes into clean, queryable records. Phase 1 was built with AI pair-programming.

## The AI method
- Phase 1 is deliberately a clean data and workflow **foundation** — validation is rule-based, **not AI**. The value is trustworthy, structured, auditable data.
- Phase 2 is a **roadmap** (designed direction, not built): AI-assisted performance assessment, promotion recommendations, and personalised learning paths, built on top of the Phase 1 clean data.
- To be explicit: no AI assistance ships in Phase 1; the AI capabilities are a planned Phase 2 that the clean-data foundation is designed to enable.

## Architecture
- Amazon CloudFront for delivery; Amazon API Gateway + AWS Lambda for the backend
- Amazon DynamoDB for data; Amazon Cognito for identity; Amazon S3 for storage
- AWS WAF for protection; Amazon EventBridge for event-driven workflows
- AWS CDK for infrastructure-as-code
- Static-site front end; bilingual (English + Traditional Chinese)

## Why it generalises
Any membership NGO or uniformed youth organisation worldwide managing members plus training faces the same paper-to-platform problem. Rank, course, and award structures are configuration rather than code, and the bilingual template extends to any language pair — so the same platform adapts to a different organisation without rebuilding it.

---
*Client identity masked; architecture and method only — no client code or data included.*
