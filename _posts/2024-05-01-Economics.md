---
title: Economics
author: Acacium
date: 2024-05-01
category: Econ
layout: post
cover: /notes/assets/images/经济封面.jpeg
---
*An Introduction*

# Microeconomics
- Note it is important to draw the distinction between **Positive** Economics (factual descriptive grasp of the situation) and **Normative** Economics (provide prescriptive value judgements to policy or actions).

## Basic Concepts
### Scarcity
- **Scarcity** describes the inherent contradiction between unlimited wants and limited resources.
- We use **Opportunity Cost** to describe the next best option that is loss as trade-off of a choice.
- On top of this, we may raise the 3 questions that all economy needs to answer:
1. What to produce
2. How to produce
3. Who consumes


**Price Mechanism**
> In market economy, we rely on **market institutions** to determine the above questions (but there can be government intervention).
> Market price efficiently allocates resources.


```
Rationing: Price rations scare resources (Shortage and Surplus)
Signaling: Price signals where resources are needed
Incentives: Consumer choices reveals their demand to producers via prices
```

**Types of Resources**
- The 4 factors of production are
```mermaid
flowchart TD
    %% Declare in reverse order (C4 to C1) so Mermaid renders Left-to-Right: Land -> Labor -> Capital -> Entrepreneur

    %% Column 4: Entrepreneur (appears 4th / rightmost)
    subgraph C4[" "]
        direction TB
        ENT["<b>Entrepreneur</b>"]
    end

    %% Column 3: Capital + Description (appears 3rd)
    subgraph C3[" "]
        direction TB
        CAPITAL["<b>Capital (K)</b>"]
        CAP_DESC["- Physical K (machinery)<br>- Human K (skill, knowledge)"]
        CAPITAL ~~~ CAP_DESC
    end

    %% Column 2: Labor (appears 2nd)
    subgraph C2[" "]
        direction TB
        LABOR["<b>Labor (L)</b>"]
    end

    %% Column 1: Land (appears 1st / leftmost)
    subgraph C1[" "]
        direction TB
        LAND["<b>Land (Natural Resources)</b>"]
    end

    %% Hide the outer subgraph frames
    style C1 fill:none,stroke:none
    style C2 fill:none,stroke:none
    style C3 fill:none,stroke:none
    style C4 fill:none,stroke:none

    style LAND fill:#d1e7dd,stroke:#198754,color:#000,stroke-width:2px
    style LABOR fill:#842029,stroke:#58151c,color:#fff,stroke-width:2px
    style CAPITAL fill:#cfe2ff,stroke:#0d6efd,color:#000,stroke-width:2px
    style ENT fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px

    %% Subtle dashed box for Capital's description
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

    %% exact alignment
    PM ~~~ FM

    %% Double-sided arrows around the perimeter
    PM <-->|Spending / Goods & Services| C
    PM <-->|Revenue / Goods & Services| P
    C <-->|Income / Land, Labor, Capital| FM
    P <-->|Wages, Rent, Profit / Factors| FM

    %% Blue Consumer, Red Producer, Gray Markets
    style C fill:#cfe2ff,stroke:#0d6efd,color:#000,stroke-width:2px
    style P fill:#f8d7da,stroke:#dc3545,color:#000,stroke-width:2px
    style PM fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px
    style FM fill:#e9ecef,stroke:#6c757d,color:#000,stroke-width:2px
```
### PPC and Trade
**PPC**
- PPC (Production Possibility Curve/Frontier) illustrates trade-off between 2 choices due to resource constraints (Scarcity). There can be **Increasing Opportunity Cost** PPC (Bent Outward), and **Constant Opportunity Cost** PPC (Constant Slope).
- Model Assumptions:
```
· Economy only produces 2 goods
· Land, L, K, Technology is fixed in time period
· All resources are used to produce
```

![PPC1](https://raw.githubusercontent.com/Janissaryrat/notes/master/assets/images/PPC_1.jpeg)

> From n → m is Econ. Development
>
> From $\mathrm{PPC_1}$ to $\mathrm{PPC_2}$ is Econ. Growth (Capacity ↑)

- Shifters of PPC are
    - ΔResource Quality/Quantity, Technology

**Comparative Advantage and Trade**
- The party with a **Comparative Advantage** is able to produce a good at a lower Opportunity Cost (“*sacrifice less potential production of another good*”). 2 Parties may specialize in goods of comparative advantage and engage trade to move to an unattainable point outside of **PPC**.
- A **Terms of Trade** between the trade-off ratio of the 2 parties can be mutually beneficial.

![PPC_2](https://raw.githubusercontent.com/Janissaryrat/notes/master/assets/images/PPC_2.jpeg)

> ***** Comparative Advantage via given Time
>
> If the 2-way table provides information on time required to produce same units of good instead of quantity produced in same amount of time, swap the numerical value of the 2 columns and proceed.


## Product Market: Basics
## Consumer Choice
### Diminishing Marginal Utility
### Indifference Curve
### Substitution & Income Effect
## Cost and Production
### Isoquant Curve
### Short Run Costs
- <span style="color: lightred;">**Implicit Cost**</span> refers to Opportunity Cost of not employing a resource to its next best option.
- Consider the difference between **Accounting Profit** (Total Revenue - Explicit Cost), and **Economic Profits** (Total Revenue - Explicit Cost - Implicit Cost).
- An Economic Profit of 0 is **Normal Profit** (minimum return to sustain current use), and there’s no incentive to reallocate (as amount earned = return they could earn elsewhere).

```mermaid
flowchart TD
    %% Right Column: Economics View of Total Revenue (3 stacked boxes)
    subgraph ECON["<b>Economics (Total Revenue)</b>"]
        direction TB
        EP["<b>Economic Profits</b>"]
        IC["<b>Implicit Costs</b>"]
        EC2["<b>Explicit Costs</b><br>(Accounting Costs)"]
        EP ~~~ IC ~~~ EC2
    end

    %% Left Column: Accounting View of Total Revenue (2 stacked boxes, padded to match height)
    subgraph ACCT["<b>Accounting (Total Revenue)</b>"]
        direction TB
        AP["<br><b>Accounting Profits</b><br><br><br>"]
        EC1["<b>Explicit Costs</b><br>(Accounting Costs)"]
        AP ~~~ EC1
    end

    %% Style the outer Total Revenue containers
    style ACCT fill:#f8f9fa,stroke:#6c757d,stroke-width:2px,color:#000
    style ECON fill:#f8f9fa,stroke:#6c757d,stroke-width:2px,color:#000

    %% Custom Colors: Purple Profits, Light Red Implicit Costs, Darker Red Explicit Costs
    style AP fill:#e2d9f3,stroke:#6f42c1,stroke-width:2px,color:#000
    style EP fill:#e2d9f3,stroke:#6f42c1,stroke-width:2px,color:#000
    style IC fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#000
    style EC1 fill:#f1aeb5,stroke:#b02a37,stroke-width:2px,color:#000
    style EC2 fill:#f1aeb5,stroke:#b02a37,stroke-width:2px,color:#000
```
### Long Run Cost
### Perfect Competitio
## Imperfect Competition
## Factor Market
## Market Failure
### Externality
### Public Good
- **Rival** - consumption of one reduces utility of others.
- **Exclusionary** - ability to exclude people from enjoying utility/benefit.

| |Excludable|Non-Excludable|
|:-:|:-:|:-:|
|**Rival** | <span style="color: lightblue;">**Private Goods**</span> | **Common Goods** (Public land, Congested Parks)|
|**Non-Rival** |**Club Goods** (Social Security)|<span style="color: orange;">**Public Goods**</span> (Public Educatin, Streetlight)|

- **Free Rider Problem**: Free-riders prevents firms from earning profit, resulting in underproduction of public goods&services
### Asymmetric Information
**Moral Hazard**

**Adverse selection**

**Principal-Agent Proble**


> ##### Solution
>
> 1. New ways to punish free-riders
> 2. Government provide Public Hoods (fund via tax)
{: .block-tip }

# Macroeconomics

## Economic Indicators
### GDP

**Injection and Leakages**
- In addition to the Circular Flow Diagram, we can consider Injection and Leakages to economy.
```mermaid
%%{init: {'flowchart': {'nodeSpacing': 25, 'rankSpacing': 80}}}%%
flowchart TD
    %% Row 1: Flat C + Flat I on the left -> Normal-height Saving on the right
    subgraph ROW1[" "]
        direction LR
        subgraph CI_STACK[" "]
            direction TB
            C["<b>C</b>"]
            I["<b>I</b>"]
            C ~~~ I
        end
        SAV["<br><b>Saving</b><br><br>"]
        C --> SAV
        I --> SAV
    end

    %% Row 2: Normal-height G -> Normal-height Tax
    subgraph ROW2[" "]
        direction LR
        G["<br><b>G</b><br><br>"]
        TAX["<br><b>Tax</b><br><br>"]
        G --> TAX
    end

    %% Row 3: Normal-height Ex -> Normal-height Im
    subgraph ROW3[" "]
        direction LR
        EX["<br><b>Ex</b><br><br>"]
        IM["<br><b>Im</b><br><br>"]
        EX --> IM
    end

    %% Stack the 3 rows neatly from top to bottom
    ROW1 ~~~ ROW2 ~~~ ROW3

    %% Hide all outer row/stack frames
    style ROW1 fill:none,stroke:none
    style ROW2 fill:none,stroke:none
    style ROW3 fill:none,stroke:none
    style CI_STACK fill:none,stroke:none

    %% Left Column Box Colors: Blue (C), Red (I), Green (G), Gray (Ex)
    style C fill:#cfe2ff,stroke:#0d6efd,stroke-width:2px,color:#000
    style I fill:#f8d7da,stroke:#dc3545,stroke-width:2px,color:#000
    style G fill:#d1e7dd,stroke:#198754,stroke-width:2px,color:#000
    style EX fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#000

    %% Right Column Box Colors: Gray (Saving), Green (Tax), Gray (Im)
    style SAV fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#000
    style TAX fill:#d1e7dd,stroke:#198754,stroke-width:2px,color:#000
    style IM fill:#e9ecef,stroke:#6c757d,stroke-width:2px,color:#000
```


**GDP**
- Gross Domestic Product (GDP) assesses the market value of all final goods&services reduced within a country in a given period of time (i.e. a year). By the **Circular Flow Diagram**, we have 3 equivalent ways of computing GDP:
 - <span style="color: blue;">Expenditure Approach</span>:

$$\mathrm{GDP} = {\color{Blue} C} + {\color{Red} I} + {\color{Green} G} + Nx$$

 - Income Appraoch:

$$\mathrm{GDP} = \mathrm{Rental \ Income} + \mathrm{Labor \ Income}  + \mathrm{Interest \ Income} + \mathrm{Profit}$$

 - Value-Added Approach: Sum up values added to each stage of production of goods&services.



## Aggregate Model
## Financial Sector
## Keynesian Model
## International Trade
