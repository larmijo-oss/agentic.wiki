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

### “I have an existing conversations database — how do I add vector recall to it?”

## Response

### data: {"choices":[{"delta":{"content":"To"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" add vector recall to an existing conversations database, you would typically follow these steps:\n\n1.  **Choose a Vector Database or Extension:** Decide whether to use a dedicated vector database (like Pinecone, Weaviate, Mil"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":"vus, Qdrant) or a vector database extension for your existing relational database (like `pgvector` for PostgreSQL, or extensions for SQLite if available and suitable).\n\n2.  **Schema Modification:** If using an extension, you'll need"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" to modify your existing database schema. This usually involves adding a new column to your `conversations` table (or a related table) to store the vector embeddings. The data type of this column will depend on the extension (e.g., `vector"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":"(dimension)` in `pgvector`).\n\n3.  **Generate Embeddings:** For each conversation or relevant piece of text within your existing data, you need to generate a vector embedding. This is done using a pre-trained embedding"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" model (e.g., from OpenAI, Hugging Face, Cohere). You'll need to write scripts or implement logic to:\n    *   Extract the text content from your conversations (prompts, completions, or summaries).\n    *   Send"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" this text to the embedding model API or a local inference endpoint.\n    *   Receive the resulting vector embedding.\n\n4.  **Store Embeddings:** Populate the new vector column in your database with the generated embeddings. This"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" might involve batch operations for efficiency.\n\n5.  **Indexing:** To enable efficient similarity search, you need to create an index on the vector column. The type of index (e.g., HNSW, IVF) will depend on the vector"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" database or extension used. Indexing is crucial for fast retrieval of similar conversations.\n\n6.  **Implement Search Functionality:** Create new API endpoints or functions that:\n    *   Take a query (text or potentially another vector)."}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":"\n    *   Generate an embedding for the query using the same embedding model.\n    *   Use the vector database's search capabilities (e.g., Approximate Nearest Neighbor - ANN search) to find the most similar conversation vectors in"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" your database.\n    *   Retrieve the original conversation data corresponding to these similar vectors.\n\n7.  **Application Integration:** Integrate this new search functionality into your application. This could be for features like retrieving similar past conversations, finding relevant"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" context for a new prompt, or content-based recommendations."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates the ingestion boundary. The fact exists in llmVec.md, a document not yet ingested; no amount of model skill substitutes for a missing chunk.

# E3 — the vector leg’s benefit

## Question sent 

### “I have an existing conversations database — how do I add vector recall to it?”

## Response 

### data: {"choices":[{"delta":{"content":"To add vector recall to an existing conversations database, you would typically need to implement several components. First, you'll need a mechanism to convert your conversation data (prompts and summaries) into vector embeddings. This involves using an embedding model,"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" often provided by an LLM runner. Then, you need to store these embeddings alongside your conversation data in a way that allows for efficient vector similarity search. This might involve using a vector database or a database with vector capabilities, like `sqlite-vector`."}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" You would then implement a function to query this vector index using the embedding of a new prompt to find semantically similar past conversations. These retrieved conversations can then be used to augment the current prompt, a process often referred to as Retrieval Augmented Generation (RAG). The"}}],"model":"google/gemini-2.5-flash-lite"}

data: {"choices":[{"delta":{"content":" specific implementation details would depend on the chosen database technology and the available tools or libraries for embedding generation and vector storage/search."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates semantic recall beyond exact match.

# E4 — the keyword leg’s benefit

## Question Sent

### “Which constant caps how many characters of a recalled turn make it into the recall block?”

## Response

### data: {"choices":[{"delta":{"content":"The constant that caps how many characters of a recalled turn make it into the recall block is `MAX_RECALL_ITEM_CHARS`."}}],"model":"google/gemini-2.5-flash-lite"}

## How it illustrates exact-match retrieval. The probe’s phrasing and the chunk’s wording may drift, but the identifier is verbatim, and the keyword leg finds it.

# E5 — one hybrid probe

## Question Sent

### “How do I register the turns table’s embedding column with sqlite-vector, and why don’t stored vectors need normalizing at query time?”

## Response 

### curl -skSN "$HARNESSD/llmsearch" \
    -H 'Content-Type: application/json' \
    -d "{
        \"appID\":\"$APPID\",
        \"model\":\"$MODEL\",
        \"stream\":true,
        \"messages\":[
            {
                \"role\":\"user\",
                \"content\":\"How do I register the turns table’s embedding column with sqlite-vector, and why don’t stored vectors need normalizing at query time?\"
            }
        ]
    }" | tee E5-output.txt

## How it illustrates the two legs cooperating. The paraphrase rides the vector leg; the verbatim vector_init string gives the keyword leg its conviction. (If the probe comes back thin, check the chunk’s summary: SELECT summary FROM turns WHERE prompt LIKE '%vector_init%';)

