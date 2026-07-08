# AI Portfolio — Daniel Shek

*Senior GenAI / AI-ML Specialist. Taking agentic and generative AI into production across six industries — on a mission to communitise AI for everyone.*

I believe the best use of generative AI is to put capability that was once
reserved for large institutions into everyone's hands. This repository is a
plain-language tour of what that has looked like in practice: six
production or near-production GenAI systems, each in a different industry,
built on the same technical spine — agentic multi-agent orchestration,
retrieval-augmented generation (RAG), text-to-SQL, an "LLM-as-analyst" pattern
that reasons over evidence, and the fusion of structured and unstructured data,
all on AWS and Amazon Bedrock.

> **Note on confidentiality.** These write-ups describe architecture and method
> only. All client identities are masked, and no client code, data, or personal
> information is included. Where a project is a design or a roadmap rather than a
> shipped result, it is labelled as such.

## The projects

| # | Project | Industry | AI method | Status |
|---|---------|----------|-----------|--------|
| 1 | [AI Market-Intelligence Platform](https://github.com/danielpeggy/ai-market-intelligence) | Financial services | LLM-as-analyst · structured+unstructured fusion · self-correction | Built + open-sourced |
| 2 | [Agentic HS-Code Classification](projects/02-agentic-hs-code.md) | Logistics | Multi-agent orchestration (Strands) · RAG · tool use | Designed |
| 3 | [GenBI — Conversational BI](projects/03-genbi-dashboard-intelligence.md) | Food & beverage | Text-to-SQL · RAG · data-lineage reasoning | Built + live demo |
| 4 | [AeroQuiz — Learning Platform](projects/04-aeroquiz-learning-platform.md) | Aviation | GenAI-ready · multilingual · vector-DB question-gen (adjacent) | Built + launched |
| 5 | [AI-Ready Membership Platform](projects/05-membership-platform-ngo.md) | Non-profit | Serverless platform now · AI assessment (roadmap) | Phase 1 built |
| 6 | [Information-Intelligence Platform](projects/06-information-intelligence-platform.md) | Multi-tenant / cross-domain | 8-stage agentic pipeline · RAG-grounded action recommendations | MVP built |

Project 1 is fully open-source (MIT) with runnable code — start there if you want
to see the method in detail. Projects 2–6 are client engagements, so only the
architecture and approach are shared here.

## The through-line

Each system is built so that AI absorbs the noise and the heavy lifting, and
people are left with the judgement that actually matters — whether that's a
market call, a customs code, a dashboard number, a training path, or the one
signal in a stream of noise that needs action today.

---

*Built by Daniel Shek. Write-ups are shared under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); project 1's code is MIT.*
