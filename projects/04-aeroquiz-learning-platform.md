# AeroQuiz — GenAI-Ready Learning & Competition Platform

**Industry:** Aviation / education & training  ·  **Role:** Designer & technical architect (built with AI pair-programming)  ·  **Status:** Built + launched

## The problem
Training and talent development need delivery that is engaging, scalable, and multilingual. Static materials — PDFs, slide decks, one-off quizzes — don't sustain study over time, don't create healthy competition, and don't scale to large, distributed cohorts without heavy operational overhead. A global aviation carrier became the first adopter for a better model.

## What I built / designed
I designed and, with AI pair-programming, built a serverless learning and competition platform with timed quizzes, individual and school-level leaderboards, tiered progression, time-decay scoring, and prize redemption. It is launched and serving 442 schools. It was load-tested to 10,000 concurrent users across 2M+ requests with zero failures.

## The AI method
- GenAI-ready backend: content is structured so it can be machine-translated to add new languages and regions **(designed extension, not shipped as a core feature)**
- Adjacent, separate side-car service **(designed / adjacent, not part of the shipped core platform)**: ingests domain manuals into a vector database to auto-generate a levelled question bank
- The core platform as launched is the quiz, scoring, and competition engine; the multilingual and AI question-generation capabilities are designed extensions layered around it

## Architecture
- AWS Lambda for compute; Amazon DynamoDB for data
- Amazon Cognito for identity; Amazon API Gateway for the API
- Amazon CloudFront for delivery; AWS WAF for protection; Amazon SES for email
- AWS CDK for infrastructure-as-code across multiple environments
- React / TypeScript single-page-application front end

The scale figures above are real, from load testing. Note the platform was **load-tested to 10,000 concurrent users** — this is a tested ceiling, not a claim of 10,000 users being served simultaneously in production.

## Why it generalises
Any aviation organisation can use it for staff and candidate training. Beyond aviation, it extends to any training domain: content is pluggable, so a new subject area is onboarded by loading material — no code change required to bring on a new domain.

---
*Client identity masked; architecture and method only — no client code or data included.*
