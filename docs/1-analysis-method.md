---
title: "What analysis method should I use?"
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
nav_order: 1
---
# What analysis method should I use?
There are three main types of methods you can use in TDM studio:

**Deterministic:** These algorithms apply clear step-by-step procedures and will always give the same output for the same input (e.g. 2+3 will always output 5).

**Statistical/Machine Learning (ML):** Mathematical models or trained programs that learn patterns from data to make predictions or decisions without explicit rules. These are trained for certain tasks, which makes them more specialized than LLMs. Once trained, these models are deterministic, and if given the same input, they will produce the same output (though some ML algorithms like topic modelling can have some variability).
LLMs: A machine learning model trained on massive amounts of text to receive, generate and process human language; it predicts the next piece of text (token) based on patterns learned. It is much more complex and generalized than traditional ML. LLMs are not deterministic, given the same input you will likely get different answers.

**Analysis methods don’t have to be used in isolation:** Each analysis method has its own strengths and weaknesses. Combining different analysis methods can be useful for research, allowing researchers to take advantage of the strengths of the analysis methods while minimizing their weaknesses. The information extraction step can be separated from the data processing process. LLMs excel at extracting information from regular text, and organizing it in a consistent format. Once organized, deterministic methods or traditional statistical and machine learning models can offer more reproducible, and consistent results.

## Comparing Types of Analysis Methods

| Dimension | Deterministic/Rule-based | Statistical/ML | LLMs |
|---|---|---|---|
| Core Principle | Follows explicit set of steps | Learned patterns from data | Learned language patterns from massive corpus |
| Using/creating unstructured data | Low Proficiency | Medium Proficiency | High Proficiency |
| Handling new domains | Low Proficiency | Medium Proficiency | High Proficiency |
| Accuracy on simple tasks | High Proficiency | Medium/High Proficiency | Medium/High Proficiency |
| Accuracy on complex semantic tasks | Low/Medium Proficiency | Medium/High Proficiency | High Proficiency |
| Reproducibility | High | Medium/High | Low/Medium |
| Transparency | High | Medium/High | Low |
| Setup Effort | Medium/High | Medium/High | Low |
| Computation Cost | Low | Medium | High |
| Cost on TDM Studio | 0 | 0 | $ |

### Practical Example:
Let’s consider an example: analyzing newspaper articles  
You have a collection of 1,000 newspaper articles about climate change.  
Depending on your research question, you might want to:  
* Count how often the phrase “climate change” appears
  -	Deterministic methods like Python scripts and the Jupyter Notebook sample work well.
  -	Does not use GPT tokens
*	Identify common topics across the articles
  -	Statistical and machine learning models like the TDM Studio Topic Modeling and sentiment-analysis tools would be appropriate
  -	Does not use GPT tokens
*	Summarize how different newspapers discuss climate change
  -	LLMs like the TDM Studio Analyze Dataset functionality would be required to summarize information and compare perspectives
  -	Uses GPT tokens  

These tasks require different types of analysis.  
The method you choose depends on what you want to learn from the data.


 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)