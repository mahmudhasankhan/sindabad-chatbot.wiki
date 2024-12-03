## Overview

This Python script is designed for processing PDF files, extracting text, cleaning and structuring the content, and storing the extracted data in a Pinecone vector database. It utilizes several external libraries to facilitate tasks such as PDF processing (`pdfplumber`, `PyPDF4`), natural language processing (`langchain`, `huggingface`), and integration with Pinecone for vector-based data storage and retrieval. The script can be run through the command line, taking a CSV file as input, and loading data into a Pinecone index for further analysis or retrieval.

## Dependencies

The script requires the following Python libraries:

- **argparse**: Used for handling command-line arguments.
- **os**: For interacting with the operating system, such as reading environment variables and handling file paths.
- **pdfplumber**: Library used to extract text from PDF files.
- **re**: Used for regular expression-based text cleaning.
- **logging**: Provides a mechanism for logging events during script execution.
- **getpass**: For securely capturing the Pinecone API key.
- **time**: Used for introducing delays, specifically during the Pinecone index creation.
- **pandas**: Library for handling CSV files, especially for text processing.
- **dotenv**: Reads environment variables from a `.env` file.
- **PyPDF4**: Used to extract metadata from PDF files.
- **langchain**: Framework for working with text documents and embeddings.
- **langchain_huggingface**: Interface for using HuggingFace's language models in conjunction with Langchain.
- **pinecone**: API for interacting with Pinecone's vector database.
- **langchain_pinecone**: Integration between Langchain and Pinecone.

## Functions

### 1. `extract_matadata_from_pdf(pdf_file)`

```python
def extract_matadata_from_pdf(pdf_file) -> dict:

    reader = PdfFileReader(pdf_file)
    metadata = reader.getDocumentInfo()

    return {
        "title": metadata.get("/Title", "").strip(),
        "author": metadata.get("/Author", "").strip(),
        "creation_date": metadata.get("/CreationDate", "").strip()
    }
```

Extracts metadata from the provided PDF file.

- **Arguments**: 
  - `pdf_file`: Path to the PDF file.
- **Returns**: 
  - A dictionary containing:
    - `title`: The title of the PDF.
    - `author`: The author of the PDF.
    - `creation_date`: The creation date of the PDF.

### 2. `extract_pages_from_pdf(pdf_file)`

```python
def extract_pages_from_pdf(pdf_file) -> List[Tuple[int, str]]:
    """
    Extracts the text from each page of the PDF.
    :param file_path: The path to the PDF file.
    :return: A list of tuples containing the page number and the extracted text.
    """

    with pdfplumber.open(pdf_file) as pdf:
        pages = []
        for page_num, page in enumerate(pdf.pages):
            text = page.extract_text()
            if text.strip():  # Check if extracted text is not empty
                pages.append((page_num + 1, text))
    return pages
```

Extracts text from each page of the PDF.

- **Arguments**:
  - `pdf_file`: Path to the PDF file.
- **Returns**:
  - A list of tuples, each containing:
    - `page_num`: The page number (starting from 1).
    - `text`: The extracted text from the page.

### 3. `parse_pdf(pdf_file)`
```python
def parse_pdf(pdf_file) -> Tuple[List[Tuple[int, str]], Dict[str, str]]:
    """
    Extracts the title and text from each page of the PDF.
    :param file_path: The path to the PDF file.
    :return: A tuple containing the title and a list of tuples with page numbers and extracted text.
    """
    if pdf_file is None:
        raise FileNotFoundError("File not found")

    metadata = extract_matadata_from_pdf(pdf_file)
    pages = extract_pages_from_pdf(pdf_file)

    return pages, metadata
```

Combines metadata extraction and text extraction functions to parse the PDF.

- **Arguments**: 
  - `pdf_file`: Path to the PDF file.
- **Returns**: 
  - A tuple containing:
    - A list of tuples with page numbers and extracted text.
    - A dictionary containing metadata (title, author, and creation date).

### 4. `merge_hyphenated_words(text)`

```python
def merge_hyphenated_words(text: str) -> str:
    return re.sub(r"(\w)-\n(\w)", r"\1\2", text)
```

Fixes hyphenated words that may have been split across lines in the PDF.

- **Arguments**:
  - `text`: The input text to be processed.
- **Returns**: 
  - A string with merged hyphenated words.

### 5. `fix_newlines(text)`

```python

def fix_newlines(text: str) -> str:
    return re.sub(r"(?<!\n)\n(?!\n)", " ", text)
```

Removes single newlines that are not followed by another newline, which often occur in PDFs.

- **Arguments**:
  - `text`: The input text to be processed.
- **Returns**:
  - A string with newlines fixed.

### 6. `remove_multiple_newlines(text)`
```python
def remove_multiple_newlines(text: str) -> str:
    return re.sub(r"\n{2,}", "\n", text)
```

Removes multiple consecutive newlines, normalizing the text structure.

- **Arguments**:
  - `text`: The input text to be processed.
- **Returns**: 
  - A string with multiple newlines reduced to a single newline.

### 7. `clean_text(pages, cleaning_functions)`
```python
def clean_text(pages: List[Tuple[int, str]], cleaning_functions: List[Callable[[str], str]]) -> List[Tuple[int, str]]:
    cleaned_pages = []
    for page_num, text in pages:
        for cleaning_function in cleaning_functions:
            text = cleaning_function(text)
        cleaned_pages.append((page_num, text))
    return cleaned_pages
```

Applies a series of cleaning functions to the extracted text from each page.

- **Arguments**:
  - `pages`: A list of tuples containing page numbers and extracted text.
  - `cleaning_functions`: A list of functions to clean the text.
- **Returns**:
  - A list of tuples with page numbers and cleaned text.

### 8. `text_to_docs(text, metadata)`

```python
def text_to_docs(text: List[str], metadata: Dict[str, str]) -> List[Document]:
    doc_chunks = []
    for page_num, page in text:
        text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000,
                                                       separators=[
                                                           "\n\n", "\n", ".", "!", "?", ",", " ", ""],
                                                       chunk_overlap=200)
        chunks = text_splitter.split_text(page)
        for i, chunk in enumerate(chunks):
            doc = Document(
                page_content=chunk,
                metadata={
                    "page_number": page_num,
                    "chunk": i,
                    "source": f"p{page_num}-{i}",
                    **metadata,
                },
            )
            doc_chunks.append(doc)

    return doc_chunks
```

Converts text into a list of `Document` objects from the Langchain framework. Each document represents a chunk of text.

- **Arguments**:
  - `text`: A list of tuples with page numbers and cleaned text.
  - `metadata`: A dictionary containing metadata such as the title, author, etc.
- **Returns**: 
  - A list of `Document` objects.

### 9. `load_csv(path)`
```python
def load_csv(path):
    dataframe = pd.read_csv(path)
    dataframe['stuff'] = dataframe['product details'] + \
        "Product link: " + dataframe['product link']
    texts = dataframe['stuff'].tolist()

    return texts
```

Loads a CSV file and combines relevant columns (e.g., product details and links) into a single list of texts.

- **Arguments**:
  - `path`: Path to the CSV file.
- **Returns**:
  - A list of combined text entries.

## Main Execution Flow

The script is executed via the command line, where the user provides a file path (either for a PDF or CSV). The script follows these steps:

1. **Environment Setup**: 
   - Loads environment variables using `dotenv`.
   - Configures logging to track the script's execution (`ingest.log`).

2. **Argument Parsing**:
   - Uses `argparse` to capture the file path from the command line.

3. **Pinecone Setup**:
   - Checks for the Pinecone API key and initializes the Pinecone client.
   - Creates a Pinecone index if it does not already exist, setting the embedding dimension to 768.

4. **Document Processing**:
   - If a PDF file is provided, the script extracts text from each page, cleans it, and splits it into chunks, creating a list of Langchain `Document` objects.
   - If a CSV file is provided, the script loads the text data from the file.

5. **Embedding and Indexing**:
   - Embeddings are generated using a HuggingFace model (`sentence-transformers/all-mpnet-base-v2`).
   - The documents are stored in the Pinecone vector database, either by creating a new index or appending to an existing one.

6. **Completion**:
   - Logs the process and confirms successful completion.

## Example Usage

Run the script from the command line:

```bash
python ingest.py --file path_to_file.csv

Where:
- `--file` is the path to a CSV file containing data.
  
Alternatively, if processing a PDF file, uncomment and modify the section inside the `main()` function that handles the PDF parsing, cleaning, and document creation.

## Logging

The script uses Python's `logging` library to log key activities, such as:
- Extracting metadata and pages from the PDF.
- Initializing embeddings and Pinecone.
- Creating or updating the Pinecone index.

Log messages are saved in the `ingest.log` file.

## Environment Variables

- `PINECONE_API_KEY`: The API key required to access Pinecone.
- `PINECONE_INDEX`: The name of the Pinecone index to store or retrieve data.

## Error Handling

- If a file is not provided, the script raises an `Exception`.
- If the file path is incorrect or the PDF cannot be processed, the script logs the error and raises a `FileNotFoundError`.

## Conclusion

This script is a robust tool for extracting, cleaning, and storing text from PDF files or CSV data into a Pinecone vector store. It facilitates easy indexing and retrieval of document data, making it suitable for large-scale document processing and retrieval tasks in AI-driven applications.
