---
title: "How can I reduce token usage?"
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
nav_order: 5
---
# How can I reduce token usage?
### What can you control? 
*	Your input
*	The model you use 
*	Your prompt

### Reducing token usage with your input
*	Avoid making unnecessary LLM calls
*	Shorten your document (take only the part you need to analyze) before prompting
*	Use GPT to preprocess/structure document data to prepare it for traditional algorithms, since most algorithms rely on structured data (make sure to save the structured data to avoid making the same LLM calls in the future). This way, the LLM outputs can be useful for multiple analyses, avoiding further calls

### Reducing token usage with model selection
*	Use the right model for the situation
*	Use pretrained ML algorithms (available in TDM studio samples) that can be very powerful and don't use tokens since they don't call external LLMs
*	Sometimes you don't need the most precise and complete output. Often traditional algorithms and pretrained ML models are good enough or even better than LLMs depending on the task; use them and save your tokens for more complex tasks

### Reducing token usage with your prompt <a id="citation-3"></a> [<a href="https://mdlutoronto.github.io/proquest-tdm-studio-token-literacy/8-references#ref-3">3</a>]
*	Remove unnecessary words. That is just adding bloat to the text that the LLM processes (e.g. "Please" and "thank you")
*	You can use shorthand (e.g. “ASAP” instead of “as soon as possible”)  
*	Get straight to the point, but provide enough context
*	Define the size of your output (Limits the tokens spent on the output)



 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)