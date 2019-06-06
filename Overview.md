# Background
The Corpus Storage System (CoStoSys) was created to deal with the quickly growing [PubMed/MEDLINE](https://www.ncbi.nlm.nih.gov/pubmed/) data in the context of natural language processing (NLP). The reigning goal is an infrastructure that satisfies the following requirements:
1. Store the documents of an XML corpus.
2. Allow quick and easy lookup of individual documents.
3. Manage the concurrent access to the corpus.
4. Allow to create subsets of the corpus.
5. Track the processing state of each document of a subset when doing NLP (Is a document in process? Has it been finished? Does it have errors?)
6. Apply updates to the corpus.


# Functional Scope