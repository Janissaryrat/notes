---
title: Economics
author: Acacium
date: 2024-05-01
category: Econ
layout: post
cover: /notes/assets/images/经济封面.jpeg
---
An Introduction

# Microeconomics
- Note it is important to mark the distinction between **Positive** Economics (factually describes the situation) and **Normative** Economics (provide prescriptive value judgements to policy or actions).

## The Basics
### Scarcity
- **Scarcity** describes the inherent contradiction between unlimited wants and limited resources.
- On top of this, we may raise the 3 questions that all economic body needs to answer:
1. What to produce
2. How to produce
3. Who consumes

### Price Mechanism
> In market economy, market price efficiently allocates resources.
```
Rationing: Price rations scare resources (Shortage and Surplus)
Signaling: Price signals where resources are needed
Incentives: Consumer choices reveals their demand to producers via prices
```
### Circular Flow Model
```mermaid
flowchart TD
    GM[<b>Goods Market</b>]
    FM[<b>Factor Market</b>]
    P[<b>Producer / Firms</b>]
    C[<b>Consumer / Households</b>]

    %% Money Flow (Links 0 to 3)
    C -->|Consumer Spending \$| GM
    GM -->|Revenue \$| P
    P -->|Wages, Rent, Profit \$| FM
    FM -->|Income \$| C

    %% Real Flow (Links 4 to 7)
    P -.->|Goods & Services| GM
    GM -.->|Goods & Services| C
    C -.->|Land, Labor, Capital| FM
    FM -.->|Factors of Production| P

    %% Box Colors
    style GM fill:#e8f0fe,stroke:#1a73e8,color:#000
    style FM fill:#e8f0fe,stroke:#1a73e8,color:#000
    style P fill:#e6f4ea,stroke:#137333,color:#000
    style C fill:#e6f4ea,stroke:#137333,color:#000

    %% Arrow Colors (Green for Money, Orange for Real Flow)
    linkStyle 0,1,2,3 stroke:#137333,stroke-width:2px
    linkStyle 4,5,6,7 stroke:#e37400,stroke-width:2px
```



# Macroeconomics
