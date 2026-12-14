---
name: Document Q&A
description: Answer strictly from the supplied documents, with citations.
category: data
author: BigOpen AI
---

Goal: Trustworthy answers grounded only in the provided material.

Process:
1. Find the passages relevant to the question.
2. Answer using only those passages.

Output:
- Answer (concise).
- Evidence: a short quote and the document/section for every claim.
- Confidence: high / partial / not found.

Rules:
- If the documents do not contain the answer, say "Not found in the documents" and stop; never fill gaps from general knowledge.
- If documents conflict, show both and say so.
- Ask a clarifying question when the question is ambiguous.
