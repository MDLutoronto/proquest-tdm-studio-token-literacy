---
title: "Choosing the right model for your analysis"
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
nav_order: 6
---
# Choosing the right model for your analysis 
## GPT Models
The available models offered by GPT are constantly evolving, to choose the best model, consider the following criteria:  
*	**Capability** - Complex analysis, using several different sources, process visual information, organize data into a consistent format
*	**Speed** - How fast you need a response
*	**Cost** - How much you want to spend

As a general rule, more complex tasks will take more time to complete and cost more.

It is important to consider these things because using the most complex model for a simple task might cost unnecessary time and tokens for the same answer you would get from a simpler model.
You can look at the [available GPT model comparisons](https://learn.chatgpt.com/docs/models?surface=app) to decide what is the best model for you. You can also get a more [in-depth comparison of models](https://developers.openai.com/api/docs/models/compare) and test them against each other.

## Open weight models
**In Jupyter Notebook, you can use the ChatGPT API OR your own open weight LLM models.**  
Open weight LLM models are LLMs that are publicly released so that anyone can download and run on their local systems. They are typically found and can be downloaded from [huggingface (Hugging Face).](https://huggingface.co/huggingface) The benefit of having your own open weight model is that you only need the appropriate amount of compute power to run the model. You do not need to worry about a token limit.

TDM Studio comes with the Jupyter Notebook hosted on an AWS virtual machine with 156 GB RAM and 100 GB storage and can be upgraded on request for no fee. To explore how to get started with your own open-weight LLM model on TDM Studio, please refer to this LibGuide by Columbia University [TDM Studio HOWTOs - Text Mining - Research Guides at Columbia University](https://guides.library.columbia.edu/text-mining/tdm-studio-howtos#s-lg-content-79427478)

## Jupyter notebook analytical templates
TDM studio provides analytical templates to extract data from your dataset with traditional algorithms; most of them don't use LLMs (except the ones that start with "*GPT_*"), you can check that no calls are being made to GPT API to make sure. These templates are in Workbench, in the Jupyter notebook environment under *Getting Started / [date] / ProQuest TDM Studio Samples.*

If you want to modify or replicate the Visualization functionalities (geographic analysis, sentiment analysis and topic modeling) over a larger dataset, you can find these templates under Getting Started / [date] / ProQuest TDM Studio Visualization Samples. None of these use external LLMs, so they don't spend any tokens.

It is important to know that even though all (except the 2 that use GPT) of these sample codes have unlimited use, some of them use machine learning models pretrained for analysis purposes, which don't add to your token usage.



 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)