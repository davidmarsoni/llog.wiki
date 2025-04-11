## General Information

This page is dedicated for the explaination of the basic concepts used in Llog. 

## Contents
- <a href="#LLMs">LLMs</a>
- <a href="#Generative_AI">Generative AI</a>
- <a href="#Agents">Agents</a>
- <a href="#Agentics_App">Agentics App</a>
- <a href="#RAG_approach">RAG approach</a>

<a name="LLMs" />

## LLMs
LLM stand for Large Language Model which is an AI (Artificial Intelligence) model that has been trained on big and various large datasets in order to analyze, process and generate a corresponding answer to the intent of the user.
This response will try to mimic the behaviour of real human.

The LLMs are mostly based on neural network algorithms which are a part of deep learning. A neural network is a graph-like representation of a network composed of an input layers, multiple hidden layers and output layers. The following schema describes a basic neural network implementation: 

![Neural network](img/neural-network.png)

Neural networks learn by adjusting the weights of connections (determining their importance) between neurons during training to refine their predictions. Thus it learns efficiently and thereby minimizes the errors between their predictions and actual data.

<a name="Generative_AI" />

## Generative AI

Generative AI refers to algorithms that are capable of generating new content, such as text, images, video and more.

Generative AI refers to algorithms that are capable of generating new content, such as text, images, video and more.

Actually, LLMs are more and more multi-modal which allows the user to upload an image and have responses in different format. E.g. if a user upload an image about a specific schema, the LLM will be able to understand and respond to the user. 

In the context of **LlamaIndex**, generative AI plays a crucial role in the final step of the process. 

After LlamaIndex retrieves and structures relevant external data, the AI uses this enhanced context to generate a comprehensive and accurate response.

In more complex workflows, such as those involving AI agents and chain-of-thought reasoning, generative AI can be used at multiple stages to refactor, enhance, or correct different parts of the process. 

For example, it can rephrase retrieved data, summarize content, review AI-generated responses of other agent, or refine intermediate steps before producing a final output.

If you need more information about the concept behind the project your can refer to the <a href="#RAG_approach">RAG approach</a> section below.

<a name="Agents" />

## Agents

An AI agent is a software system or program that takes on the role of an assistant, which performs complex tasks on behalf of a user or another system. And in the context of large language models (LLMs), traditional models have three main flaws:

1. **Simple reasoning :** they are limited in their reasoning by the data they are trained with, and they struggle with complex programs due to their rigid workflows. 
2. **Out of touch :** As time passes, their knowledge grows more and more outdated if it’s not manually refreshed. 
3. **No memory :**  they do not keep instances of past interactions with their users to learn from them.

To address these challenges, AI agents can provide the following strengths :

1. **Extended reasoning** :  Agents act as another layer of intelligence on top of standard LLM prompts, an additional step in which they break down problems before tackling them, retrieve external data, and dynamically adjust the following workflow and approach based on context. This allows LLMs to go beyond static training data and engage in more complex queries.
2. **Keeping knowledge up to date**: By integrating with external data sources, APIs, and real-time information retrieval systems, agents let LLMs access fresh knowledge and stay relevant even after their initial training. 
3. **Memory and adaptation** : Some agents can maintain a history of user interactions, allowing them to learn and tailor responses over time, improving personalization and efficiency of the LLM model.

<a name="Agentics_App" />

## Agentics App


An Agentic App is an application powered by combining multiple AI agents, each specialized in one task, enabling dynamic problem-solving and personalized custom-made interactions to handle complex workflows more easily. 

### **Examples of AI Agents in an### **Exmple:**
s of AI Agents in an Agentic App:**

- **Research Agent** – Fetches and summarizes up-to-date information.
- **Coding Agent** – Writes, debugs, and optimizes code.
- **Task Automation Agent** – Automates workflows and repetitive tasks.
- **Data Analysis Agent** – Processes and interprets large datasets.
- **Personal Assistant Agent** – Manages schedules, reminders, and personal tasks.
- **Customer Support Agent** – Handles inquiries and troubleshooting.

<a name="RAG_approach" />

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

- [https://www.databricks.com/glossary/retrieval-augmented-generation-rag](https://www.databricks.com/glossary/retrieval-augmented-generation-rag)
- [https://www.microsoft.com/en-us/microsoft-cloud/blog/2025/02/13/5-key-features-and-benefits-of-retrieval-augmented-generation-rag/](https://www.microsoft.com/en-us/microsoft-cloud/blog/2025/02/13/5-key-features-and-benefits-of-retrieval-augmented-generation-rag/)
- [https://research.ibm.com/blog/retrieval-augmented-generation-RAG](https://research.ibm.com/blog/retrieval-augmented-generation-RAG)

### RAG in detail

The best way to explain you the detail of the RAG approach is by using a visual way. Here below is a schema that explain the main step of the RAG approach.

![RAG - Diagram](<img/rag-diagram.png>)

1. First, the user will ask a prompt (question) to the user interface.
2. Next, this the query will be used to search relevant Information with the data it have available .
3. After that the Relevant information (enhanced context) will be return to the user interface.
4. Then this enhanced context will serve as a base for the generation of the response by our LLM.
5. Finally, the generated response will be shown to the user.

The query is the version of the user prompt to optimize search phrases to retrieve the relevant information.

Personal sources

- https://aws.amazon.com/what-is/retrieval-augmented-generation/
