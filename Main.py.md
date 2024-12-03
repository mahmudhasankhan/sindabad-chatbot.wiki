# Python Script Documentation

This Python script defines a FastAPI application that implements a websocket-based chat service using Pinecone for vector search and language model-based response generation. The script utilizes various dependencies like FastAPI, Pinecone, langchain, and dotenv for the project setup.

## Dependencies:
1. **logging**: Standard Python logging module for logging events, errors, and informational messages.
2. **os**: Provides functionality to interact with the operating system, including loading environment variables.
3. **typing**: Imports `Optional` for typing hints to specify optional arguments and variables.
4. **FastAPI**: Framework for building web applications and APIs, used here to create the server.
   - `Request`: Object representing an HTTP request in FastAPI.
   - `WebSocket`: WebSocket protocol support in FastAPI.
   - `WebSocketDisconnect`: Exception used to catch when a websocket disconnects.
5. **Jinja2Templates**: FastAPI's integration for rendering HTML templates.
6. **callback**: Contains callback handler classes like `QuestionGenCallbackHandler` and `StreamingLLMCallbackHandler` for handling question generation and streaming LLM responses.
7. **query_data**: Imports `get_chain` which is used to build a chain for interacting with the language model.
8. **schemas**: Contains `ChatResponse`, a data structure for representing chat messages.
9. **langchain_huggingface**: Provides `HuggingFaceEmbeddings` for generating text embeddings using Hugging Face models.
10. **dotenv**: Loads environment variables from `.env` files.
11. **pinecone**: Pinecone client for interacting with Pinecone vector search service.
12. **langchain_pinecone**: Integrates Pinecone with the `langchain` library for vector search.

---

## Script Breakdown:

### 1. Imports and Configuration

```python
import logging
import os
from typing import Optional
from fastapi import FastAPI, Request, WebSocket, WebSocketDisconnect
from fastapi.templating import Jinja2Templates
from callback import QuestionGenCallbackHandler, StreamingLLMCallbackHandler
from query_data import get_chain
from schemas import ChatResponse
from langchain_huggingface import HuggingFaceEmbeddings
from dotenv import load_dotenv, find_dotenv
from pinecone import Pinecone
from langchain_pinecone import PineconeVectorStore
```

- **Logging** is configured to store logs for application events.
- **FastAPI** is the framework for the web server.
- **HuggingFaceEmbeddings** and Pinecone are used for vector embeddings and vector search integration.

### 2. FastAPI App and Templates
```python
app = FastAPI()
templates = Jinja2Templates(directory="templates")
vectorestore: Optional[Pinecone] = None
```
- An instance of FastAPI is created (`app`).
- Jinja2Templates is configured to render HTML templates from the `templates` directory.
- A variable `vectorestore` is declared as an optional `Pinecone` object (for vector storage).

### 3. Event: Application Startup
```python
@app.on_event("startup")
async def startup_event():
    logging.info("Initializing vectorestore")
    _ = load_dotenv(find_dotenv())
    embeddings = HuggingFaceEmbeddings(
        model_name="sentence-transformers/all-mpnet-base-v2",
        model_kwargs={'device': 'cpu'},
        encode_kwargs={'normalize_embeddings': True}
    )
    _ = Pinecone(api_key=os.environ.get("PINECONE_API_KEY"))
    global vectorstore
    vectorstore = PineconeVectorStore.from_existing_index(
        os.environ.get("PINECONE_INDEX"), embedding=embeddings)
```
- `@app.on_event("startup")`: Registers a function that runs when the app starts.
- `dotenv`: Loads environment variables from `.env` using `find_dotenv()`.
- `HuggingFaceEmbeddings`: Initializes the embedding model from Hugging Face (a sentence transformer).
- `Pinecone initialization`: Uses the API key from environment variables to initialize Pinecone.
- `PineconeVectorStore.from_existing_index()`: Connects to an existing Pinecone index and sets up the vector store.

### 4. Event: Application Startup
```python
@app.get("/")
async def get(request: Request):
    return templates.TemplateResponse("index.html", {"request": request})
```
- This is the default route for rendering the `index.html` page using Jinja2 templates. The `request` is passed as a context to the template.

### 5. WebSocket Endpoint for Chat
```python
@app.websocket("/chat")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    question_handler = QuestionGenCallbackHandler(websocket)
    stream_handler = StreamingLLMCallbackHandler(websocket)
    chat_history = []
    chain = get_chain(
        vectorstore=vectorstore,
        question_handler=question_handler,
        stream_handler=stream_handler
    )
```
- `WebSocket`: Defines a WebSocket endpoint at `/chat`. A WebSocket connection is established using `await websocket.accept()`.
- `Handlers`: Two handlers are instantiated:
  - `QuestionGenCallbackHandler`: Handles question generation.
  - `StreamingLLMCallbackHandler`: Handles streaming responses from the language model.
- `Chat History`: Keeps track of the conversation history.
```python
    while True:
        try:
            question = await websocket.receive_text()
            resp = ChatResponse(sender="you", message=question, type="stream")
            await websocket.send_json(resp.dict())
```
- The server enters a loop, receiving messages from the client (`question = await websocket.receive_text()`).
- It sends the received message back to the client.

```python
            start_resp = ChatResponse(sender="bot", message="", type="start")
            await websocket.send_json(start_resp.dict())
```
- Sends a "start" response indicating the bot is processing.
```python
            result = await chain.acall(
                {"question": question, "chat_history": chat_history}
            )
```
- The `chain.acall()` method is used to get the response from the model, passing the `question` and `chat_history` as input.

```python
            chat_history.append((question, result["answer"]))
            end_resp = ChatResponse(sender="bot", message="", type="end")
            await websocket.send_json(end_resp.dict())
```
- The chat history is updated with the latest question and answer.
- An "end" response is sent to signal that the bot has finished responding.

```python
        except WebSocketDisconnect:
            logging.info("websocket disconnect")
            break
        except Exception as e:
            logging.error(e)
            resp = ChatResponse(
                sender="bot",
                message="Sorry, Something went wrong",
                type="error"
            )
            await websocket.send_json(resp.dict())
```
- Catches `WebSocketDisconnect` if the connection is closed.
- Catches all other exceptions and sends an error message to the client.

### 6. Main Function to Run the App
```python
def main():
    import uvicorn
    logging.basicConfig(filename='./logs/main.log', encoding='utf-8', level=logging.INFO)
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```
- `main()`: The entry point for running the application.
- `uvicorn.run()`: Starts the FastAPI application with hot-reloading enabled (`reload=True`).
- **Logging**: Configures logging to store logs in a file (`./logs/main.log`).

### 7. Running the Application
```python
if __name__ == "__main__":
    main()
```
- Ensures the `main()` function is called when the script is executed directly.