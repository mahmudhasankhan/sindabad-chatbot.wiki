
We want to use OpenAI's or any other API provided large language models like, GPT-3.5 turbo, GPT-4, llama3, mistral etc and combine with our own data i.e. our own knowledge-base. However, LLMs (Large Language Models) can only inspect a few thousand words at a time. Therefore, if our data for the LLMS is fairly large in size then how can we get the LLM to read all of our data and answer the questions about our data.

**This is where embeddings and vector database concepts come in.**

## Embeddings
Embeddings create numerical representation of pieces of texts. These numerical representations capture the semantic meaning of the piece of text that has been passed through an embedding model. Texts with similar content will have similar vectors. This lets us compare pieces of texts in the vector space.

This is really useful when retrieving relevant texts that will be useful to the LLM to formulate an answer for a specific question.

## Vector Databases:
A vector database is a way to store these vector representations. The way we store data into this database is by chunks of texts coming from our data. First, we convert our data into "Documents" with the help of langchain python library. These documents can be split into "chunks".

Splitting documents into chunks is particularly important because our LLM would not be able to process a large document, instead it is efficient to give the most relevant (usually top most similar 4 chunks) chunks of information that would help the LLM to formulate an answer.

Finally, these similar chunks are then passed through an embedding model to create embeddings of these chunks. Then, store these embeddings in a vector database like, pinecone or redis.

