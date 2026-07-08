# Agentic AI for Customs Classification

**Industry:** Logistics & supply chain  ·  **Role:** Solution architect / designer  ·  **Status:** Designed (solution architecture, not yet built)

## The problem
Assigning the correct HS (Harmonized System) tariff code to every shipment is hard, high-stakes, and easy to get wrong. Misclassification drives duty overpayment, exposes the importer to compliance penalties, and triggers shipment holds and inspection delays at the border. Because HS is a global standard maintained by the WCO and applied across 190+ economies, the same product may face subtly different sub-headings in different jurisdictions — a burden that scales with every SKU and every trade lane a global logistics operator handles.

## What I built / designed
For a global logistics operator I designed a multi-agent solution architecture on the AWS Strands Agents framework. A supervisor agent coordinates five specialist agents — product analysis, HS classification, risk assessment, duty calculation, and regulatory validation — each with its own defined tools and RAG over an HS-code and regulations knowledge base. This is a solution architecture and design, not a delivered system.

## The AI method
- Multi-agent orchestration on AWS Strands Agents using a supervisor/worker pattern to decompose classification into specialist sub-tasks
- Tool use / function calling defined per agent (product feature extraction, duty lookup, regulatory checks)
- RAG over Amazon Bedrock Knowledge Bases with semantic search across the HS code hierarchy
- Confidence scoring plus natural-language explanations so every code recommendation is auditable
- LLM reasoning on Amazon Bedrock (Claude) as the underlying model for each agent

## Architecture
- AWS Strands Agents for multi-agent orchestration
- Amazon Bedrock (Claude) for reasoning; Amazon Bedrock Knowledge Bases for grounding
- AWS Lambda + Amazon API Gateway for serverless execution and integration
- Amazon RDS for historical shipment data used in risk and duty context
- Amazon S3 for document and knowledge storage
- Amazon CloudWatch and AWS X-Ray for observability and agent tracing

The projected reductions in duty overpayment and clearance delay are the **design objective** the architecture is intended to deliver — they are targets, not measured results from a running system.

## Why it generalises
Customs classification is jurisdiction-independent by design: HS is a shared global vocabulary. The same agentic pattern applies to any logistics operator, customs broker, or importer worldwide, and the per-jurisdiction rules live in the knowledge base rather than in code, so new trade lanes are onboarded as data, not as rework.

---
*Client identity masked; architecture and method only — no client code or data included.*
