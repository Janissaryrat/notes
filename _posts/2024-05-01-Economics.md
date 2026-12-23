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

### Types of Resources
The 4 factors of production:
```mermaid
flowchart LR
    %% 4 Main Factor Boxes
    LAND["<b>Land (Natural Resources)</b>"]
    LABOR["<b>Labor (L)</b>"]
    CAPITAL["<b>Capital (K)</b>"]
    ENT["<b>Entrepreneur</b>"]

    %% Capital Description Box
    CAP_DESC["- Physical Capital (machinery)<br>- Human Capital (Skill, Knowledge)"]

    %% Arrange horizontally in a row with NO arrows (invisible links)
    LAND ~~~ LABOR ~~~ CAPITAL ~~~ ENT

    %% Place description directly underneath Capital
    CAPITAL ~~~ CAP_DESC

    %% Custom Colors
    style LAND fill:#d1e7dd,stroke:#198754,color:#000,stroke-width:2px
    style LABOR fill:#842029,stroke:#58151c,color:#fff,stroke-width:2px
    style CAPITAL fill:#cfe2ff,stroke:#0d6efd,color:#000,stroke-width:2px
    style ENT fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px

    %% Clean dashed/subtle styling for the description box below Capital
    style CAP_DESC fill:#f8f9fa,stroke:#0d6efd,stroke-dasharray: 4 4,color:#000,text-align:left
```


### Circular Flow Model
```mermaid
flowchart TD
    %% 4 Nodes
    PM[<b>Product Market</b>]
    C[<b>Consumer / Households</b>]
    P[<b>Producer / Firms</b>]
    FM[<b>Factor Market</b>]

    %% Invisible vertical spine to lock Top & Bottom into exact alignment
    PM ~~~ FM

    %% Double-sided arrows around the perimeter
    PM <-->|Spending \$ / Goods & Services| C
    PM <-->|Revenue \$ / Goods & Services| P
    C <-->|Income \$ / Land, Labor, Capital| FM
    P <-->|Wages, Rent, Profit \$ / Factors| FM

    %% Custom Box Colors (Blue Consumer, Red Producer, Gray Markets)
    style C fill:#cfe2ff,stroke:#0d6efd,color:#000,stroke-width:2px
    style P fill:#f8d7da,stroke:#dc3545,color:#000,stroke-width:2px
    style PM fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px
    style FM fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px
```

## Consumer Choice
## Product Market: Basics
## Cost and Production
## Market Structures
## Factor Markets
## Market Failure


# Macroeconomics

## Economic Indicators
## AD-AS and Aggregate Economy
## Financial Sector
## Policy Impacts
## IS-LM and Keynesian Approach
## International Economy
