# GenBI — Conversational Business-Intelligence Assistant

**Industry:** Food & beverage / retail operations  ·  **Role:** Architect & builder  ·  **Status:** Built + live demo

## The problem
Enterprises accumulate dozens of dashboards yet users still can't get answers. The numbers on screen lack context, tracing a single metric back to its source requires tribal knowledge that lives in a few people's heads, and analysts burn hours hand-writing SQL for questions that recur every week. For a global food & beverage (quick-service restaurant) brand this meant the data existed but the insight didn't.

## What I built / designed
I built a GenAI assistant that answers plain-language questions about the data warehouse: it generates and runs SQL, returns accurate results, and explains end-to-end how each number is derived — from source system through ETL and warehouse to the dashboard the user recognises. It runs against a real star schema (dimension and fact tables) at 27M+ rows and is deployed as a live, interactive demo.

## The AI method
- Text-to-SQL generation on Amazon Bedrock, grounded in the warehouse schema
- RAG knowledge base capturing schema, data lineage, pipeline transformation logic, calculation rules, a business glossary, and a dashboard catalog
- Data-lineage reasoning so answers explain source → ETL → warehouse → dashboard, not just the figure
- Schema and JOIN awareness to produce correct multi-table queries
- Smart dashboard routing that points users to the right existing dashboard
- Topic guardrails to keep the assistant on-domain
- Model-agnostic design (Claude Haiku as the primary model; any Amazon Bedrock model is swappable)

## Architecture
- Amazon Bedrock for generation and reasoning
- Amazon Bedrock Knowledge Bases with a vector store (OpenSearch Serverless / S3 Vectors) and Amazon Titan embeddings
- Amazon Redshift as the data warehouse; AWS Glue for ETL
- Amazon QuickSight for the dashboards being explained and routed to
- AWS Lambda + Amazon API Gateway for the serverless backend
- Amazon CloudFront + Amazon S3 for the web front end and live demo

## Why it generalises
Any enterprise with many dashboards and complex pipelines faces the same gap between data and answers. The approach is metadata-driven, so it is BI-tool and warehouse agnostic — the same pattern applies over Snowflake or BigQuery, Power BI or Tableau, and dbt or Airflow pipelines, by re-pointing the connectors and re-populating the knowledge base.

---
*Client identity masked; architecture and method only — no client code or data included.*
