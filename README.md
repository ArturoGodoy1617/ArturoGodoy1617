Senior Data Scientist | Pricing, Forecasting, Optimization & ML Systems

Overview

This repository presents representative and sanitized implementations of the data products, architectures, and analytical systems I have designed and deployed in production environments over the past 6+ years.

Due to confidentiality constraints, proprietary code, real datasets, and company-specific details cannot be shared. Instead, the projects here replicate the core logic, design patterns, and decision-making frameworks I’ve applied in real-world, large-scale business contexts (retail, pricing, operations).

My focus is on business impact, robust data pipelines, and scalable ML systems, not just models in isolation.

Key Areas of Expertise

Pricing & markdown optimization

Demand forecasting & sell-out modeling

Recommendation systems

Propensity & uplift modeling

LLM-powered data pipelines (text → structured data)

End-to-end ML systems (data → model → decision)

Cloud & Lakehouse architectures (Azure, AWS, GCP, Databricks)

Representative Projects
🔹 Pricing Optimization Engine (Demo)

Problem:
Optimize discounts and prices at SKU–store level under operational constraints (stock, lifecycle, margin, sell-out targets).

What this demo shows:

Elasticity-based demand modeling

Discount optimization with business rules

Lifecycle-aware constraints (e.g. fast fashion vs. all-season)

Simulation of revenue, margin, and sell-out trade-offs

Real-world impact (abstracted):

Managed price decisions impacting tens of billions CLP in annual revenue

Supported pricing execution across 50+ physical stores and e-commerce

Improved contribution and stock turnover through systematic markdown logic

🔹 Forecasting & Working Capital Modeling

Problem:
Forecast demand at granular levels to support inventory planning, pricing, and working capital decisions.

What this demo shows:

Hierarchical and time-series forecasting

Handling zero-inflated and intermittent demand

Feature engineering with seasonality, lifecycle, and trend signals

Evaluation focused on business-relevant error metrics

Real-world impact (abstracted):

Forecast coverage for ~80% of working capital

Enabled proactive pricing and inventory decisions

Reduced operational risk through better demand visibility

🔹 Recommendation & Propensity Models

Problem:
Personalize offers and prioritize actions using customer and product signals.

What this demo shows:

Propensity modeling (purchase, response, churn)

Feature engineering from transactional behavior

Clear separation between modeling and decision logic

Interpretability for business stakeholders

🔹 LLM-Based Text to Structured Data Pipeline

Problem:
Transform unstructured text (emails, tickets, notes) into structured, queryable data.

What this demo shows:

Lakehouse-style pipelines (Bronze / Silver / Gold)

LLM structured outputs (schema-first JSON)

Data quality gates and quarantine patterns

Human-in-the-loop for low-confidence cases

Real-world use cases:

Operational automation

Analytics-ready structured datasets

Downstream ML and reporting

Architecture & Engineering Practices

Across all projects, I emphasize:

Schema-first design

Data quality validation & observability

Scalability and cost-awareness

Clear separation of concerns (data, model, decision, execution)

Explainability and communication of impact

Typical stacks used (abstracted):

Python, SQL, Spark

Databricks Lakehouse & Delta

Azure, AWS, Google Cloud

MLflow-style experimentation & versioning

Why This Portfolio Looks This Way

Most of my production work is confidential. This portfolio is intentionally designed to show:

How I think about problems

How I design systems, not just models

How I balance business constraints with technical rigor

How I communicate results to both technical and non-technical stakeholders

I’m always happy to walk through real production scenarios, trade-offs, and lessons learned during interviews.

About Me

Industrial Engineer and Senior Data Scientist with advanced English and 6+ years of experience delivering analytics products with measurable business impact. I specialize in translating complex business problems into simple, actionable, and scalable data solutions, with strong focus on revenue, margin, efficiency, and operational feasibility.
