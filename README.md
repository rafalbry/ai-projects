# ABEXIL AI Projects

**Building practical AI infrastructure for specialist e-commerce and retail.**

ABEXIL is a Polish retailer and service provider specializing in professional cleaning and outdoor power equipment. We operate [abexil.pl](https://abexil.pl/) and [pomarancze.net](https://pomarancze.net/).

Our engineering work focuses on connecting AI agents to real business systems, automating repetitive workflows, and improving access to complex product information. This repository is a public overview of our projects, not a release of our proprietary software.

## Project portfolio

| Project | Focus | Status |
| --- | --- | --- |
| ABEXIL MCP Server | Connect AI assistants to business tools through the Model Context Protocol | Built; ongoing development |
| Intelligent Price Monitor | Competitive price and availability monitoring across product catalogs | Operational; ongoing development |
| AI Customer Service | AI-assisted drafting of customer support and quotation responses | In development |
| AI Commerce and ERP Integration | Connecting commerce, inventory and accounting workflows to controlled AI tools | In development / planned integrations |
| Spare Parts Platform | Structured parts catalogs, product compatibility and discovery | In development |
| AI-Assisted SEO and Product Content | Product data enrichment, content workflows and search optimization | Ongoing experimentation |

## 1. ABEXIL MCP Server

A custom Model Context Protocol (MCP) integration layer intended to expose business capabilities to AI assistants through structured tools rather than relying solely on free-form chat. The project explores how agents can retrieve relevant information and support business workflows while respecting access and action boundaries.

## 2. Intelligent Price Monitor

A competitive intelligence system for specialist retail catalogs. It gathers and organizes market pricing and availability signals to support human pricing decisions. Development priorities include reliable product matching, data quality, scalable collection and actionable reporting.

## 3. AI Customer Service

An initiative to connect AI-assisted response generation with Zoho Desk. The initial focus is drafting replies to customer quotation requests, grounded in available business and product information. Drafts are intended for human review rather than unrestricted autonomous sending.

## 4. AI Commerce and ERP Integration

We are exploring controlled integrations across IdoSell, Magento and Subiekt nexo PRO. Target workflows include product information retrieval, inventory checks and support for order and document processing. Our design goals include role-based access, auditability and explicit human approval for consequential actions.

## 5. Spare Parts Platform

A Magento-based initiative for specialist replacement parts and accessories. The project focuses on structured product data, equipment-to-part compatibility, catalog navigation and making technical information easier to discover. AI-assisted retrieval and product matching are potential extensions.

## 6. AI-Assisted SEO and Product Content

We explore AI workflows for product descriptions, technical content, internal linking and search visibility. The emphasis is on factual accuracy, consistency across large catalogs and validation against reliable product information.

## Why we are interested in Grok for Builders

We want to evaluate Grok models and developer tools against practical retail workflows, particularly:

- Structured tool calling and multi-step agent workflows using MCP.
- Grounded reasoning across technical product information and compatibility data.
- Customer support drafts and business document assistance in Polish and English.
- Reliability, latency and cost evaluation for repeatable business tasks.

Our goal is to identify where AI can deliver measurable operational value while keeping people in control of consequential business decisions.

## Engineering principles

- Ground model outputs in verified business or product data.
- Use structured interfaces and narrowly scoped permissions.
- Keep human review for consequential actions.
- Design for auditability and reproducible evaluation.
- Protect customer data, credentials and proprietary business information.

## About this repository

This is a documentation-only public portfolio. Project statuses describe current work at a high level; planned capabilities are not presented as deployed features. Proprietary source code, internal endpoints, production configurations and customer data are not included.

**Company:** ABEXIL, Poland  
**Websites:** [abexil.pl](https://abexil.pl/) · [pomarancze.net](https://pomarancze.net/)
