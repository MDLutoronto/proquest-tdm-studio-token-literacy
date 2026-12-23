---
title: "What is a Token?"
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
nav_order: 2
---
# What is a Token? 
LLMs do not read text the same way humans do. Instead, they tokenize text, break it into smaller units called tokens which can be whole words, parts of words, punctuation, or other character sequences <a id="citation-1"></a>
[<a href="https://mdlutoronto.github.io/proquest-tdm-studio-token-literacy/8-references#ref-1">1</a>]. The model then tokenizes the user’s prompt, as well as relevant documents to process the information, and generates a response [<a href="https://mdlutoronto.github.io/proquest-tdm-studio-token-literacy/8-references#ref-1">1</a>].  

### Average tokens per word (depending on type of language)

| Content Type | Average Tokens Per Word | Notes |
|---|---|---|
| Conversational English | ~1.2 | Informal, short sentences |
| Standard English prose | ~1.3 | The most common |
| Technical documentation | ~1.4 | Jargon, acronyms, special terms |
| Source code | ~1.5–2.0 | Varies by language: Python is lower, Java higher |
| Non-Latin scripts (CJK) | ~2-3 per character | Chinese, Japanese, Korean incur 2-3x overhead |
| Morphologically rich languages | Up to 3-4 | Arabic, Finnish, Turkish |
| Low-resource languages | Up to 10-15 | Extreme cases with under-represented tokenizer training |

Table recreated from <a id="citation-2"></a> [<a href="https://mdlutoronto.github.io/proquest-tdm-studio-token-literacy/8-references#ref-2">2</a>]

Token usage is typically proportional to the amount of text being processed. Token usage includes your prompt, the content in the documents, and the responses. Some models may perform additional reasoning processing that may increase token usage. Increased token use generally correlates to increased computation, both increasing your cost and processing time. If you are using the API, ChatGPT charges per token (you can refer to [how your text is tokenized](https://developers.openai.com/api/docs/tokenizer) by different models).


 **Technique:** [Text and Data Mining](https://mdlutoronto.github.io/tutorials-search/?technique=Text+and+Data+Mining) \| **Tools:** [ProQuest TDM Studio](https://mdlutoronto.github.io/tutorials-search/?tool=ProQuest+TDM+Studio)