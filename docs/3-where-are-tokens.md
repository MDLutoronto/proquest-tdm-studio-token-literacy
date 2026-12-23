---
title: "Where are the tokens used in TDM?"
parent: "ProQuest TDM Studio Token Literacy Guide"
layout: "home"
created_date:  "2026-12-23"
staff:
 - name: Kelly Schultz
   link: https://library.utoronto.ca/staff/kelly-schultz
 - name: Neil Aitken
   link: https://library.utoronto.ca/staff/neil-aitken
maintainer:
 - name: Neil Aitken
   link: https://library.utoronto.ca/staff/neil-aitken
 - name: Leslie Barnes
   link: https://library.utoronto.ca/staff/leslie-barnes
has_children: false
has_toc: false
nav_order: 3
---
# Where are the tokens used in TDM?

In TDM Studio, you have a $5 per day spend limit for GPT LLMs, and up to three one-time “boosts” of $50 per user.

## 1.	Analyze dataset on Workbench

<img src="{{ '/assets/images/proquest-token-literacy-workbench.png' | relative_url }}" alt="Workbench interface with a red box around the prompt box" style="width:800px;"/>

 The Analyze Dataset functionality uses a preconfigured **set model** (gpt-4o-mini) with set parameters. It runs the user prompt for each document in your dataset. The token expenditure scales with the number of documents in your dataset and can be **very expensive**. Additionally, this functionality has **NO TOKEN TRANSPARENCY:** the tokens you use currently are not shown, and you can't know when you are reaching your token limit.

**Recommendation:** use only for experimenting with **small datasets**

## 2.	Jupyter Notebook environments
The Jupyter Notebook environment provides a more flexible workspace: you can use different GPT models and incorporate traditional algorithms in one pipeline.

In this environment, you can have a lot of flexibility with a little bit of coding knowledge:
*	Decide when to call GPT
*	Decide what prompts/documents to send in prompt
*	Get the tokens used for your prompts

You can use a sample notebook as a starting point, like *GPT_Batch_Processing*, that makes LLM calls. 

Additionally, the Jupyter Notebook environment provides analytic tools and preset templates of deterministic and statistical/machine learning approaches which can provide deep insights and fit your research needs without having to worry about a token limit. 

Coding novices can use Jupyter Notebooks; outsourcing code is a good option (or even using an external LLM to help with developing scripts).



 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)