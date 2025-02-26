## General Information

This page is dedicated for the explaination of the basic concepts used in Llog. 

## LLMs

## Generative AI

## Agents

## Agentics App

## RAG approach

Retrieval-Augmented Generation (RAG) is an approach that solves some challenges of LLMs.

The first main problem of LLMs is that they don’t know the data of the user. Most LLMs are trained on a large variety of public data, so the resulting model can respond to many tasks or questions. Once a model is trained, many LLMs remain static as they don’t have the possibility to access new data beyond their training data. This can result in problems where the LLMs will give outdated information or hallucinate when asked questions about data they have not been trained on.

Another problem that LLMs have is that, most of the time, they give irrelevant results in specific domains. To be able to give relevant answers, the model needs to understand the specific domain or organization by providing it with company-related or subject-related data. For example, a company may need a chatbot that can answer specific healthcare questions. The resulting problem is how the model can retain this information without retraining it each time.

The common solution of these problems is to provide as a part of the prompt of the AI the custom data for the question. This is call Retrieval-Augmented Generation (RAG) , as you retrieve data from your own sources to augment the capabilities of the LLMs.

The main benefits of using RAG are the following :

- Reduce hallucinations.
    
    RAG allow to have a controlled information which is finely tune between retrieved content and generated content to maintain the best coherence and avoid hallucinations.
    
- Up to date results
    
    The RAG approach relies on an external knowledge base to retrieve relevant information for the user. These bases can be updated all the time rather than being limited to the specific training the LLM has received. This allows the response to no longer be limited to the model's current knowledge.
    
- Better context relevance, as we can rely on external specific resources to enhance our context it reduce the lack of the context of the LLM.

More information about RAG can be found with the following links :

- https://www.databricks.com/glossary/retrieval-augmented-generation-rag
- https://www.microsoft.com/en-us/microsoft-cloud/blog/2025/02/13/5-key-features-and-benefits-of-retrieval-augmented-generation-rag/
- https://research.ibm.com/blog/retrieval-augmented-generation-RAG

### RAG in detail

The best way to explain you the detail of the RAG approach is by using a visual way. Here below is a schema that explain the main step of the RAG approach.

![RAG - Diagram](<RAG - Diagram.png>)

1. First, the user will ask a prompt (question) to the user interface.
2. Next, this the query will be used to search relevant Information with the data it have available .
3. After that the Relevant information (enhanced context) will be return to the user interface.
4. Then this enhanced context will serve as a base for the generation of the response by our LLM.
5. Finally, the generated response will be shown to the user.

The query is the version of the user prompt to optimize search phrases to retrieve the relevant information.

Personal sources

- https://aws.amazon.com/what-is/retrieval-augmented-generation/