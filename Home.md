# Welcome to the ask2democracy wiki!


**Key elements of the system: Preproccessing, Retriever, Reader, Generator and storage.**
* Pre-proccessing: every document was splited (per articles , chapters or pages)
* Storage: Pinnecone store all the documents embeddings using 384 dimensions/cosine similarity
* Retriever: Get candidate documents for a query using sentence transformers.
* Reader: Used to extract possible answers taken directly from the candidate documents.
* Generator (optional) : Used to generate a simple response composed from the candidate responses. 


## Optimization points

Dapa Pre-proccessing:
* Instructions dataset with context given question answering samples
* Instructions dataset with context given question generation samples

## Reader: 
* Pretrained tests: bertin models project
* squad dataset/tunning
## Retriever: 
* Pretrained tests. sentence transformers adapted to spanish
* sentence transformers datset/tunning
## Generator: 
* Alpaca fine tunning
* Dolly fine tunning
* Flan T5 fine tunning
* Bloomz fine tunning

