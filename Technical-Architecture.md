## General Information

This page is dedicated to the technical architecture of Llog. It provides an overview of the technology stack and the project architecture.

## Technology Stack

### Web framework: Flask

Flask is a lightweight WSGI web application framework in Python. It is designed with simplicity and flexibility in mind, making it a grat choice for building our project.

It allows us to create a simple and efficient web application with minimal overhead and deploy it easily on Google Cloud Run.

### Query framework: LlamaIndex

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

