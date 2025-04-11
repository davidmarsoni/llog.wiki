## General Information

This page is dedicated to the technical architecture of Llog. It provides an overview of the technology stack and the project architecture.

## Technology Stack

### Web framework: Flask

Flask is a lightweight WSGI web application framework in Python. It is designed with simplicity and flexibility in mind, making it a great choice for building our project.

It allows us to create a simple and efficient web application with minimal overhead and deploy it easily on Google Cloud Run.

### Query framework: LlamaIndex

[Llamaindex](https://github.com/run-llama/llama_index?tab=readme-ov-file) is an LLM contextualization framework which allows you to make use of different data sources to provide context to a chosen LLM.

This framework, available in Python and TypeScript, that allow you the following:

- Query LLMs with data taken from online or local resources through “Context Augmentation”.
- Make use of agents, extending the reasoning by adding a layer compared to regular LLM prompts. A popular example of this is the Chinese [DeepSeek R1](https://www.deepseek.com/) or OpenAI's [ChatGPT o3-mini](https://openai.com/index/openai-o3-mini/), which provide a chain-of-thought using said agents.
- Add another additional layer on agents by creating workflows, which use a multitude of steps and agents to complete complex tasks.

### LLM models: OpenAI and Claude

OpenAI and Claude are two of the most advanced LLMs available today. They are used to process the user queries and generate responses.

We have decided to use both models in our project to make the most of their capabilities and provide the best possible user experience.

For more information about the pricing of these models, you can refer to the [OpenAI pricing page](https://platform.openai.com/docs/pricing) and the [Claude pricing page](https://www.anthropic.com/pricing#anthropic-api).

### Cloud storage: Google Cloud Storage

Google Cloud Storage is a scalable and secure object storage service. It is used to store the data files for our project.

In our project, we use Google Cloud Storage to store the cached data files of our notion database and the data files for our LLM models.

More information about the Google Cloud Storage pricing can be found on the [Google Cloud Storage pricing page](https://cloud.google.com/storage/pricing#europe).

## Cloud deployment: Google Cloud Run

Google Cloud Run is a fully managed compute platform that automatically scales your stateless containers. It is used to deploy our project on the cloud.

Google Cloud Run also have a good enough free tier to host our project. To have more information about the free tier, you can refer to the [Google Cloud Run pricing page](https://cloud.google.com/run/pricing).

## Project Architecture

![Architecture Diagram](<img/architecture-diagram.png>)

The architecture of our project is based on the following components:

## Rag (Retrieval-Augmented Generation) part

This part is composed of 2 following components:

- The text data source import, which is done by parsing the document and then generating the index file, metadata file and the data file.
- The Notion page or database import, which is done by parsing the notion page via the notion API and then generating the index file, metadata file and the data file.

After creating the 3 files, the data is stored in the Google Cloud Storage bucket.

To be able to generate complex metadata for the files we use a prompt to an OpenAI model to generate complete metadata for the files.

## Agentic app



