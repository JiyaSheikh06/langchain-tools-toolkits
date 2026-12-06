# LangChain Tools & Toolkits 🛠️

This repository explores how to use **Tools and Toolkits in LangChain** to extend LLM capabilities by allowing them to interact with external services and execute specific tasks.

## 📌 Topics Covered

### 1. Built-in Tools

Exploring built-in tools available in LangChain.

- **DuckDuckGo Search:** Search the web and retrieve relevant results.
- **Shell Tool:** Execute shell commands through LangChain.

### 2. Custom Tools

Creating custom tools using three different approaches:

- **Method 01 – Tool Decorator**
  - Create tools using the `@tool` decorator.
  - Define function descriptions and input parameters.

- **Method 02 – StructuredTool**
  - Create tools using `StructuredTool.from_function()`.
  - Define input schemas using Pydantic.
  - Customize tool names, descriptions, and arguments.

- **Method 03 – BaseTool Class**
  - Create custom tools by extending `BaseTool`.
  - Define `args_schema`.
  - Implement custom execution logic using `_run()`.

### 3. Toolkits

Understanding how to organize multiple related tools into a single toolkit.

- Create custom tools using different approaches.
- Group multiple tools into a custom `MathToolkit`.
- Implement `get_tools()` to return a list of available tools.

### 4. Tool Calling

Understanding how LLMs interact with tools through LangChain.
Bind custom tools to an LLM using bind_tools().
Generate tool calls based on user queries.
Extract tool arguments from the LLM response.
Execute tools using tool.invoke().
Pass tool results back to the LLM to generate a final response.

## 🧰 Technologies Used

- Python
- LangChain
- LangChain Core
- LangChain Community
- Pydantic
- DuckDuckGo Search (`ddgs`)
- Requests
- Google Gemini (langchain-google-genai)

## 📦 Installation

Install the required packages:

```bash
pip install -U langchain langchain-community langchain-core pydantic ddgs
```

## 🚀 Learning Outcomes

After exploring this notebook, you will understand:

- What LangChain tools are and why they are useful.
- How to use built-in tools.
- How to create custom tools using different approaches.
- How Pydantic schemas define tool inputs.
- How `BaseTool` works.
- What toolkits are and how they organize multiple tools.
- How to bind tools to LLMs and handle tool calling.
- How tool execution works and how results are returned to the LLM

## 📂 Repository Structure

```text
langchain-tools-toolkits/
│
├── tools_langchain.ipynb
├── too_calling.ipynb
└── README.md
```

## 🎯 Purpose

This repository is part of my hands-on learning journey in **LangChain, Generative AI, and Agentic AI**, focusing on understanding how LLMs use tools to perform tasks beyond text generation.

---
## 🤝 Feedback & Contributions

Suggestions, feedback, and discussions are always welcome!

If you find this repository useful, consider giving it a ⭐.

---

## 👩‍💻 Author

**Javairiya Naeem**

GitHub: [@JiyaSheikh06](https://github.com/JiyaSheikh06)

