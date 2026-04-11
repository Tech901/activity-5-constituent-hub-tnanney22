---
title: "Activity 5 Reflection - Constituent Services Hub"
type: reflection
version: "1.0.0"
---

# Activity 5 Reflection

Answer each question in 3-5 sentences. Thoughtful, specific responses earn full credit.

## 1. PII Redaction in Practice

What PII categories did the Azure AI Language service detect in the Memphis 311 complaints? Did you notice any false positives (non-PII flagged as sensitive) or false negatives (PII that was missed)? How might PII detection requirements differ between a government agency processing citizen complaints and a commercial customer service system?

The service detected common PII like names, phone numbers, and some location-related info. There were a few obvious false positives (like the word family or "city crew"). Someones account number wasnt flagged for PII which was interesting. Government systems would definitely be a bit stricter for PII than commercial ones because of privacy and public records concerns.

## 2. Sentiment as a Routing Signal

How could sentiment analysis be used to prioritize Memphis 311 complaints — for example, routing highly negative complaints to senior staff? What are the risks of relying solely on sentiment for prioritization (consider complaints that are neutral in tone but urgent in nature)? How would you combine sentiment with other signals for a more robust routing system?

I think sentiment can help prioritize high negative complaints for a faster response. However, neutral complaints can still describe urgent issues, so sentiment alone isn't reliable. I would combine sentiment with key phrases and intent so that I could figure out the urgency. That would help keep it more accurate in the routing system.

## 3. Multilingual Challenges

How accurately did the Language service detect the language of short versus long text samples? What challenges might arise with code-switching (mixing languages in a single message), which is common in multilingual communities? How would you handle a complaint where language detection confidence is low?

It was about the same in my opinion when I read the JSON. But I think it would be more confident with longer text samples to read through if they didn't code-switch. Code-switching could cause incorrect detection or incomplete translation for sure. If the confidence was low, the system might skip translation or flag it for review. This prevents introducing errors into the pipeline.

## 4. CLU vs. Keyword Matching

Compare the CLU model's intent classification with the keyword-based fallback. In what scenarios did CLU perform better, and where did keyword matching suffice? What are the trade-offs of training and maintaining a custom CLU model versus using a simpler rule-based approach for a city's 311 system? *(If CLU was not configured in your environment, discuss how you would expect it to differ based on the training data in `data/intent_examples.json`.)*

Keyword matching works well for simple and obvious cases, but is limited. CLU performs better with varied phrasing and more natural language. The trade-off though is that CLU requires training and maintenance, so keyword matching is simple but isnt as flexible. In production, CLU is preferred with a keyword fallback as a backup.

## 5. Pipeline Design

Which step in your NLP pipeline was most critical to get right first, and why? If you were deploying this pipeline for production use handling thousands of complaints daily, what monitoring, fallback mechanisms, or error handling would you add? How would you measure pipeline health over time?

I'd say PII because sensitive data HAS to be removed before further processing. If I was deploying for production I would add logging, retries, and a fallback mechanism to work with the failures. I would make sure I monitored error rates, processing success, and language distribution. This would make sure it is reliable when scaled.
