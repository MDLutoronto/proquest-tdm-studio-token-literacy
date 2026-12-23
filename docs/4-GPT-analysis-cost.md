---
title: "How much does GPT Analysis Cost?"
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
nav_order: 4
---
# How much does GPT Analysis Cost?
The number of tokens used per prompt varies significantly depending on the size of the document, length of input/output, complexity of prompt, and model used. Token prices of the models follow OpenAI’s posted values. The available models are subject to change depending on the released OpenAI models, and older models are periodically retired.  

## Example token usage
As an example, we will run the sample notebook GPT_Batch_Processing over the following batch of documents:  
*	**Prompt:** "Output 1 keyword to describe the given text."
*	**Dataset:** 500 newspaper articles
*	**Model:** gpt-4o-mini
*	**Total tokens used:** 754,441  

And with a larger sample:  
*	**Prompt:** "Output 1 keyword to describe the given text."
*	**Dataset:** 19,903 newspaper articles
*	**Model:** gpt-4o-mini
*	**Total tokens used:** 27,794,858

It is important to consider that this prompt is simple; the dataset is very limited (in terms of what is available), the documents are very short (newspaper articles are rarely more than one page long), and the model used is the cheapest available. This means that most LLM calls over a batch of documents would use a considerably higher number of tokens.

Before analyzing your entire dataset, consider testing your approach on a smaller sample. 



 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)