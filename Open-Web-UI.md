![Open WebUI](img/open-webui.png)

# Introduction

Open WebUI is an extensible, self-hosted AI interface that adapts to your workflow, all while operating entirely offline.

It is designed to be a simple and efficient way to interact with LLMs, allowing you to easily create and manage your own AI models and workflows.

This interface is also completely open-source, meaning you can customize it to fit your needs and contribute to its development.

## Features

Open WebUI offers a variety of features to enhance your LLM applications. For our alternative analysis, we will focus on the following features that are the most relevant for our use case:

- Connection to both local and remote LLMs
- Tool and Function integration
- Workspace management
- Customization and extensibility

## Installation

Open WebUI can be installed using pip. To install it, run the following command:

1. Install the package using pip:

```bash
pip install open-webui
```

2. Run the application:

```bash
python -m open_webui
```

or if your want you can direclly install Open WebUI in a docker container.
For example installing Open WebUI in a docker container can be easier to connect them directly to a Ollama local model.

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

To have more information about the installation of Open WebUI, you can refer to the official github pages:

[GitHub - open-webui/open-webui](https://github.com/open-webui/open-webui)

## Usage

### First Steps

After installing Open WebUI, you can start using it by opening your web browser and navigating to `http://localhost:3000`.

At the first launch, you will be prompted to create a new account. Follow the instructions to set up your account. This account will be used to manage your LLMs and workflows. and this will be stored locally inside the docker container.

![Open WebUi home](img/openwebui-home.png)

1. **workspace** :
Workspaces are the main way to organize your LLMs, Knowledge Bases, and other resources. You can create multiple workspaces to separate different projects or tasks.
2. **Choice of the model**:
Here you can choose the model you want to use. You can choose between local models (e.g., Ollama) or remote models (e.g., OpenAI, Anthropic).
3. **models controls**: Controle page is where you can manage your models parameters, such as temperature, max tokens, and other settings.
4. **functions selection**: Functions selection allow you to choose the functions you want to use with your LLMs. You can select from the functions you have added to your workspace or create new ones.

### Add OpenIA API Key
In order to add your OpenAI API key, you have to go to the admins setting page and add your OpenAI API key in the OpenAI API key field.

First click on your account name on the bottom left corner of the page, then click on the settings button.

![Go to settings](img/openwebui-go-settings.png)

Next click on the admin settings button.

![Go to admin settings](img/openwebui-go-admin-settings.png)

Then click on the OpenAI API key field and add your OpenAI API key.

![Add OpenAI API key](img/openwebui-add-openai-key.png)

### Tools and Functions

Tools and functions are the main way to extend the capabilities of your models. You can add tools and functions to your workspace to enhance the functionality of your LLMs.

To be able to add tools and functions to your workspace, you have to go to the tools and functions page.

![Tools and functions page](img/openwebui-tools-management.png)

From this page you can add, edit or delete tools and functions.
To add a new tool or function, you can clic on the Discover a tool button to go to the Open WebUI tool store.

From there you can choose the tool you want to add to your workspace.

N.B. All of the tools are entierly made by community members and are not official Open WebUI tools.

N.B.2 some of the tools can not work as the Open WebUI had some important changes in the last months and some of the tools are not updated yet.

> Tips: when you install your tool, you have to enter the url of your local server by default it is `http://localhost:3000`.

### Workspace Management and usage

With Open WebUI, you can create and manage multiple knowledge bases This allows you to organize your files to be able to query them easily in the future.

To be able to create a new knowledge base, you have to go to the knowledge base page. To do this, you can click on the workspace button on the left side of the page.

![Knowledge base page](img/openwebui-knowledge-base.png)

When your are inside a knowledge base, you can add files to your knowledge base by clicking on the Add file button.

Open WebUI will will automatically parse the file and create the indexed file ready to be queried.

N.B. you cannot add all type of files but a lot of extension are supported.

If you need to configure more in detail the knowledge base, you can click have to go to the administration settings page and click on the documents page.

![Documents page](img/openwebui-settings-documents-page.png)

Here for example you can configure the chunk size or chose the embedding model you want to use.

### Customization and Extensibility

Open WebUI is designed to be extensible and customizable. You can create your own tools and functions to enhance the functionality of your LLMs. You can also way customize the look of the interface activate or deactivate some features.

To be able to configure the look of the interface, you can go to the settings page and click on the interface page.

### Actual usage of Open WebUI

To demonstrate the usage of Open WebUI, we have created a simple example of how to use Open WebUI to create a web interface for querying a PDF document.

For this first example, we are using the OpenAI model gpt-4o-mini along side with the web search tool configure with the tavily search engine. We have also activated the Tools getWeather.

the propmt we have ask is interessing because it focus on the web search and the weather tool.

Here below is the result of the query:

![Open WebUI PDF Query](img/openwebui-pdf-query.png)

For our second example, we are using the Ollama model deepseek-r1:8b along side with a knowledge base llog-wiki that contain this wiki.

The prompte we have ask is focus on the knowledge base and the local model.

Here below is the result of the query:

![Open WebUI Knowledge Base Query](img/openwebui-knowledge-base-query.png)

This result is a bit disapointing as this model isn't really performant and the result is not really relevant. But is demonstrate the hability of Open WebUI to be able to query a local model and use a local storage as the a knowledge base.We can clearly see that the response is based on the knowledge base and not on the model but the understanding of the knowledge base is not really good.

Here below is the thought process of the model and we can see that the model has started well but then it has lost the meaning of the question and the context.
![Open WebUI Knowledge Base Query Thought Process](img/openwebui-knowledge-base-query-thought-process.png)

N.B. using local model is often way slower than using remote models. But local model are free and does not have restriction or censorship.

## Comparison with LlamaIndex

Open WebUI and LlamaIndex have 2 completely different goals. Open WebUI is a web interface for LLMs, while LlamaIndex is a framework for contextualizing LLMs with data sources.

However, both frameworks have some similarities and usefull features.

For example for simple tasks like querying a PDF or a Notion page, Open WebUI can be used to create a simple web interface to query the data. It provides a simple way to create a web interface for your LLMs and allows you to easily manage your models and workflows.
This interface is really design to be used by everyone and not only by developers.

On the other hand, LlamaIndex is more focused on providing a framework for contextualizing LLMs with data sources, allowing you to build applications that can interact with different systems. It is more focused on providing a framework for building applications powered by LLMs. But it is more complext to setup and use compared to Open WebUI.

Lastlly, Open WebUI have some big lacks in the muti-agent system and the workflow system. It is not possible to create complex workflows with Open WebUI, while LlamaIndex provides a framework for creating workflows that can be used to build complex applications.

## Conclusion

Open WebUI is a powerful and flexible web interface for LLMs that allows you to easily create and manage your own AI models and workflows. It is designed to be simple and efficient, making it a great choice for anyone looking to get started with LLMs.

On the other hand, LlamaIndex is a powerful framework for contextualizing LLMs with data sources, allowing you to build applications that can interact with different systems. It is more focused on providing a framework for building applications powered by LLMs.

For example durring our project we have setup a intergration and a caching system with the notion API due to it slow performance. This is not possible with Open WebUI as it does not provide a framework for creating workflows that can be used to build complex applications.
