# E1 Baseline check 

## Question sent 

### “How does the vector leg decide which past turns to show the model?”

## Response 

### data: {"choices":[{"delta":{"content":"The vector leg decides which past turns to show the model by identifying turns that are semantically similar to the current user query. This is achieved by converting both the current query and past turns into vector embeddings. The system then calculates the cosine similarity between the current"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" query's embedding and the embeddings of past turns. Turns with a cosine similarity above a certain threshold are considered relevant and are included in the context shown to the model. This process helps the model focus on the most pertinent information from the conversation"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" history."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates Bare-LLM baseline, corpus is not known to model

# E2 — prompt against not-yet-ingested chunk (run before feeding llmVec and llmRAG)

## Question sent

## Response

## How it illustrates the ingestion boundary. The fact exists in llmVec.md, a document not yet ingested; no amount of model skill substitutes for a missing chunk.

# E3 — the vector leg’s benefit

## Question sent 

## Response 

## How it illustrates semantic recall beyond exact match.

# E4 — the keyword leg’s benefit

## Question Sent

## Response

## How it illustrates exact-match retrieval. The probe’s phrasing and the chunk’s wording may drift, but the identifier is verbatim, and the keyword leg finds it.

# E5 — one hybrid probe

## Question Sent

## Response 

## How it illustrates the two legs cooperating. The paraphrase rides the vector leg; the verbatim vector_init string gives the keyword leg its conviction. (If the probe comes back thin, check the chunk’s summary: SELECT summary FROM turns WHERE prompt LIKE '%vector_init%';)

