# Lab 06 – AI Agents

This laboratory explores two approaches:
1. **Method 01 – Python:** A LangChain agent connected to Ollama and custom Python tools.
2. **Method 02 – n8n:** A visual AI-agent workflow connected to a local Ollama model and tools.

---

## 1. Objective

The objective of this practical was to understand how an AI agent uses a Large Language Model together with external tools to perform tasks beyond ordinary text generation.

The practical explored programmatic agent development with Python and visual workflow-based development with n8n. The Python implementation was extended with desktop automation, file operations, system information, SQLite-based persistent memory, and ChromaDB-based Retrieval-Augmented Generation (RAG). The n8n method introduced the use of an AI Agent node, a local chat model, system instructions, and connected tools.

---

## 2. Tasks and Implementation

# Method 01 – Python AI Agent

### 2.1 Technologies Used

| Component | Technology |
|---|---|
| Programming language | Python 3.11.9 |
| Agent framework | LangChain |
| Local LLM runtime | Ollama |
| Chat model | `llama3.2:3b` |
| Embedding model | `qwen3-embedding:0.6b` |
| Vector database | ChromaDB |
| Persistent memory | SQLite |
| Optional knowledge graph | NetworkX |
| Desktop automation | PyAutoGUI, PyGetWindow |
| System information | psutil |

### 2.2 Project Structure

```text
Method_01_Python/
├── src/
│   ├── mem_rag_agent.py
│   ├── student_memory.db
│   └── chroma_db/
│       └── chroma.sqlite3
├── screenshots/
│   ├── 01_environment/
│   ├── 02_calculator_tool/
│   ├── 03_sqlite_memory/
│   ├── 04_rag_knowledge/
│   └── 05_agent_testing/
├── .venv/
└── requirements.txt
```

The SQLite database stores user facts. The ChromaDB directory contains the vector database used for university-knowledge retrieval. The virtual environment contains project dependencies and should normally be excluded from Git.

### 2.3 Environment Setup

A Python virtual environment was created and activated:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

The required packages were installed:

```powershell
pip install langchain langchain-ollama langchain-chroma chromadb pyautogui pygetwindow psutil networkx pyperclip
```

The local Ollama models were checked and tested:

```powershell
ollama list
ollama run llama3.2:3b
ollama run qwen3-embedding:0.6b "Test embedding model"
```

The model configuration in Python used:

```python
from langchain_ollama import ChatOllama, OllamaEmbeddings

llm = ChatOllama(model="llama3.2:3b", temperature=0)
embeddings = OllamaEmbeddings(model="qwen3-embedding:0.6b")
```

### 2.4 Tools Implemented

| Tool | Function |
|---|---|
| `open_calculator` | Opens Windows Calculator and enters a mathematical expression. |
| `get_date_time` | Retrieves the current date and time. |
| `open_notepad_and_write` | Opens Notepad and writes user-provided text. |
| `search_files` | Searches a specified directory for files matching a name or extension. |
| `create_text_file` | Creates a text file at a specified path with supplied content. |
| `get_system_info` | Retrieves operating system, processor, and memory information. |
| `open_file_or_app` | Opens a requested file or application. |
| `save_student_memory` | Stores a user-provided fact in SQLite. |
| `search_student_memory` | Searches previously stored user facts. |
| `search_university_knowledge` | Retrieves relevant information from the university knowledge base using ChromaDB. |

The tools are registered with the LangChain model. When a tool is needed, the model can request its execution and use the returned result to prepare an answer.

**Implementation detail:** The calculator tool automates Windows Calculator by entering an expression. Do not claim that it independently reads and verifies the displayed result unless that feature has also been implemented.

### 2.5 Agent Execution Flow

1. The user enters a request.
2. The application checks for personal facts that may need to be stored.
3. Relevant stored facts can be added to the conversation context.
4. The LLM interprets the request and selects a tool when required.
5. The selected tool is executed.
6. The tool result is returned to the LLM.
7. The LLM generates a final response.
8. The conversation history is updated.

```text
User Request
     |
     v
Python Application
     |
     v
Ollama LLM
     |
     v
Tool Selection
     |
     +---- Calculator
     +---- Date and Time
     +---- Notepad
     +---- File Search / File Creation
     +---- System Information
     +---- Open File or Application
     +---- SQLite Memory
     +---- University RAG Search
     |
     v
Tool Result
     |
     v
LLM Response
     |
     v
User
```

### 2.6 Persistent Memory with SQLite

SQLite was used to store facts that may be useful in later conversations. The memory functionality supports saving user facts, retrieving stored facts, searching stored information, and reusing relevant facts in subsequent conversations.

Unlike short-term conversation history, SQLite data remains available after the application is closed and restarted, provided the database file is retained.

### 2.7 RAG with ChromaDB

The Python agent was connected to the ChromaDB knowledge base created during the previous RAG laboratory.

**Collection:** `university_knowledge`  
**Embedding model:** `qwen3-embedding:0.6b`  
**Database directory:** `src/chroma_db/`

The collection was checked using:

```powershell
python -c "import chromadb; from pathlib import Path; c=chromadb.PersistentClient(path=str(Path('src/chroma_db').resolve())); print('Collections:', [x.name for x in c.list_collections()])"
```

The document count and similarity search were tested using:

```powershell
python -c "from langchain_chroma import Chroma; from langchain_ollama import OllamaEmbeddings; from pathlib import Path; db=Chroma(collection_name='university_knowledge', embedding_function=OllamaEmbeddings(model='qwen3-embedding:0.6b'), persist_directory=str(Path('src/chroma_db').resolve())); print('Document count:', db._collection.count()); print('Sample results:', db.similarity_search('university academic information', k=2))"
```

The collection was detected, and the retrieval test returned relevant university content, including material associated with the UGC Computing Awards Handbook and NSBM Faculty of Computing.

The retrieval process is:
1. Receive a university-related question.
2. Convert the query into an embedding.
3. Search the ChromaDB collection for similar document chunks.
4. Return relevant retrieved content.
5. Use the retrieved content to support the agent's answer.

### 2.8 Running the Python Agent

From the `Method_01_Python` directory:

```powershell
.\.venv\Scripts\Activate.ps1
python src/mem_rag_agent.py
```

The application then displays an input prompt for user requests.

---

# Method 02 – n8n AI Agent

### 2.9 Overview

The second method explores building an AI agent using n8n, a visual workflow automation platform. Rather than implementing the complete execution flow in Python, nodes are connected to define how a request is received, interpreted by the AI Agent, passed to tools, and returned as a response.

The Lab 06 instructions introduce connecting a locally hosted Ollama model to n8n. When n8n runs inside Docker and Ollama runs on the host computer, the model connection uses:

```text
http://host.docker.internal:11434
```

The address must be reachable from the n8n environment.

### 2.10 Main Concepts

- **Workflow:** A sequence of connected nodes that performs a task.
- **AI Agent node:** Interprets a request and decides how to use connected tools.
- **Chat Model:** Provides the LLM used by the agent.
- **Tool nodes:** Give the agent access to external operations.
- **System instructions:** Define the agent's role, behaviour, and task boundaries.
- **Workflow execution:** Runs the connected nodes and exposes their outputs.

### 2.11 Local Ollama Model Configuration

The n8n chat model is configured to connect to the local Ollama service through:

```text
http://host.docker.internal:11434
```

The Python implementation used `llama3.2:3b`. State that n8n used the same model only if this is what was selected in the actual n8n Chat Model node.

### 2.12 Agent Instructions and Tool Concepts

The agent's system instructions should specify its role, the requests it should handle, the available tools, when each tool should be used, and how it should respond when information is unavailable.

The Lab 06 sheet describes a RAG-powered agent with three tool capabilities:

| Tool | Purpose |
|---|---|
| Calculator Tool | Performs mathematical calculations. |
| Memory Search Tool | Retrieves previously stored user information. |
| RAG Search Tool | Retrieves relevant information from a university knowledge base. |

The lab sheet also proposes an Intelligent University Assistant exercise. Its suggested capabilities include receiving chat requests, retrieving university information through RAG, checking Google Calendar availability, creating calendar events after approval, reading and updating student records in Google Sheets, generating documents with Google Docs, and sending notifications through Gmail.

These Google integrations require credentials and permissions. They should only be reported as completed if they were configured and tested in the submitted workflow.

### 2.13 n8n Agent Execution Flow

The general workflow-based process is:

1. A user request enters through the configured chat or trigger node.
2. The AI Agent receives the request.
3. The connected chat model interprets it.
4. The agent selects a connected tool when necessary.
5. The selected tool performs the operation.
6. The result is returned to the agent.
7. The agent generates a response.

Add a screenshot of the actual n8n canvas and its configured nodes. Ensure that the node names and connections in the report match the saved workflow.

---

## 3. Results and Evidence

Screenshots should be stored in the relevant folders and referenced using relative paths. The filenames below are suggested examples; replace them with the actual filenames in the repository.

### 3.1 Method 01 – Python Evidence

#### Environment setup

| Suggested screenshot | Evidence to demonstrate |
|---|---|
| `01_python_environment.png` | Python version and active virtual environment. |
| `02_installed_packages.png` | Installed Python dependencies. |
| `03_package_verification.png` | Successful imports or dependency verification. |
| `04_ollama_version.png` | Ollama installation and version. |
| `05_ollama_models.png` | Available Ollama models. |
| `06_ollama_model_test.png` | Chat model test. |
| `07_embedding_model_test.png` | Embedding model test. |

Example:

```markdown
![Python environment](screenshots/01_environment/01_python_environment.png)
```

#### Calculator tool

Capture the agent request, Calculator opening, and expression entered.

```markdown
![Calculator tool test](screenshots/02_calculator_tool/01_calculator_test.png)
```

#### SQLite memory

Capture a fact being saved, a query retrieving it, and persistence after restarting the application if tested.

```markdown
![SQLite memory save](screenshots/03_sqlite_memory/01_memory_save.png)
![SQLite memory retrieval](screenshots/03_sqlite_memory/02_memory_search.png)
```

#### RAG knowledge retrieval

The ChromaDB collection and similarity-search test were executed successfully.

```markdown
![ChromaDB retrieval test](screenshots/04_rag_knowledge/01_chromadb_retrieval_test.png)
```

Add an additional screenshot of an end-to-end agent answer to a university-related question if that test has been completed.

#### Agent testing

Suggested tests:

| Test | Example request | Expected behaviour |
|---|---|---|
| General conversation | `Hello! Introduce yourself.` | Responds without unnecessarily calling a tool. |
| Calculator | `Calculate 25 × 4.` | Opens Calculator and enters the expression. |
| Date and time | `What is the date today?` | Returns the current date and time. |
| Notepad | `Open Notepad and write Hello Students.` | Opens Notepad and enters the text. |
| File search | `Find all PDF files in a specified directory.` | Searches the specified directory. |
| File creation | `Create test.txt with Hello World.` | Creates the requested file. |
| System information | `Show my computer specifications.` | Displays system information. |
| Application opening | `Open [application or file].` | Attempts to open the requested target. |
| Memory saving | `My name is [name].` | Stores the supplied fact. |
| Memory retrieval | `What is my name?` | Retrieves the stored fact. |
| University RAG | Ask a question covered by the knowledge base. | Retrieves relevant university information. |

Only mark a test as successful after checking its actual output.

### 3.2 Method 02 – n8n Evidence

Store screenshots of the actual n8n workflow and execution in `Method_02_n8n/screenshots/`.

| Suggested screenshot | Evidence to demonstrate |
|---|---|
| `01_n8n_editor.png` | n8n editor and workflow canvas. |
| `02_agent_workflow.png` | Overall AI Agent workflow and connected nodes. |
| `03_ollama_configuration.png` | Ollama Chat Model configuration and endpoint. |
| `04_system_instructions.png` | System instructions configured for the agent. |
| `05_tool_connections.png` | Tools connected to the AI Agent. |
| `06_workflow_execution.png` | Successful workflow execution. |
| `07_agent_response.png` | Agent response to a test request. |
| `08_rag_or_memory_test.png` | RAG or memory execution, if configured and tested. |

Example:

```markdown
![n8n workflow](Method_02_n8n/screenshots/02_agent_workflow.png)

![Ollama configuration](Method_02_n8n/screenshots/03_ollama_configuration.png)

![n8n execution](Method_02_n8n/screenshots/06_workflow_execution.png)
```

Remove or update any image reference that does not match a screenshot actually saved in the repository.

### 3.3 Comparison Evidence

Where possible, capture both methods responding to equivalent requests. Use the same prompts and compare tool selection, task completion, and response quality.

---

## 4. Comparison: Python Agent vs n8n Agent

| Comparison area | Method 01 – Python | Method 02 – n8n |
|---|---|---|
| Development approach | Programmatic implementation using Python. | Visual workflow construction using connected nodes. |
| Agent configuration | LangChain, model configuration, tool definitions, and execution logic. | AI Agent node, model connection, tools, and system instructions. |
| LLM integration | Ollama through `ChatOllama`. | Ollama through the n8n Chat Model integration. |
| Tool integration | Tools are implemented as Python functions and registered with the agent. | Tools are connected as workflow nodes or integrations. |
| Memory | SQLite persistent facts and application conversation history. | Depends on the memory node or integration configured. |
| RAG | ChromaDB similarity search with embeddings. | Can be connected using suitable retrieval and vector-store nodes or tools. |
| Customisation | Direct control over Python functions, validation, storage, and execution. | Customisation through node settings, expressions, and workflow logic. |
| Visualisation | Logic is primarily represented in source code and terminal output. | Workflow is visually represented on the n8n canvas. |
| Debugging | Requires inspecting code, terminal output, and tool results. | Node-level execution data helps locate workflow issues. |
| External integrations | Can be implemented with Python libraries and APIs. | Can use available n8n integrations and API nodes. |
| Maintenance | Code and Python dependencies must be maintained. | Workflow nodes, service connections, and credentials must be maintained. |

### 4.1 Advantages and Limitations

**Method 01 – Python**

Advantages:
- Direct control over agent behaviour and tool implementation.
- Supports custom logic, validation, and error handling.
- Can combine Python libraries such as SQLite, ChromaDB, PyAutoGUI, and NetworkX.
- Suitable when application-specific functionality is required.

Limitations:
- Requires programming knowledge.
- The developer is responsible for implementing and debugging the execution loop.
- Desktop automation can be sensitive to window and operating-system state.
- Dependencies and local model services must be configured correctly.

**Method 02 – n8n**

Advantages:
- Provides a visual way to design and understand workflows.
- Makes connections between the agent, model, and tools easier to inspect.
- Can simplify integrations when suitable nodes are available.
- Reduces the amount of application code needed for many automation tasks.

Limitations:
- Complex custom behaviour may require additional code or workflow logic.
- External integrations may require credentials and permissions.
- Workflow execution depends on correct node connections and service availability.
- Debugging complex workflows still requires understanding the data passed between nodes.

### 4.2 Overall Comparison

The Python approach provides greater flexibility for implementing custom functionality. In this practical, it was used to combine desktop automation, file operations, SQLite memory, and ChromaDB-based university knowledge retrieval in one application.

The n8n approach provides a visual way to connect an AI Agent to a chat model and tools. It is useful for understanding how agent components interact and for building automation workflows without implementing every component from scratch.

Neither approach is universally better. Python is suitable when detailed control and custom programming are important, while n8n is useful when workflows need to be designed visually and connected to supported services.

---

## 5. Observations

The practical highlighted the following observations:

1. An LLM can perform tasks beyond text generation when connected to tools that execute external operations.
2. Tool selection is an important part of agent behaviour. A model may select an unnecessary tool or generate incorrect arguments if instructions and routing logic are unclear.
3. The Python implementation required configuration of the local environment, dependencies, and Ollama models.
4. The `llama3.2:3b` chat model was available through Ollama and was tested locally.
5. The `qwen3-embedding:0.6b` embedding model was tested and used for ChromaDB retrieval.
6. The `university_knowledge` collection was detected, and a similarity-search test returned relevant university content.
7. SQLite provides a way to retain user facts between application runs, while ordinary conversation history is short-term application state.
8. Desktop automation depends on the Windows environment and can be affected by window focus, timing, and application behaviour.
9. n8n represents agent logic as a visual workflow, making connections between the model, agent, and tools easier to inspect.
10. A local LLM connection in n8n requires the correct Ollama service address and a reachable Ollama instance.
11. Both approaches depend on clear instructions, suitable tool descriptions, and testing with different user requests.

**Challenges encountered**

- Setting up and verifying the Python environment and dependencies.
- Ensuring that the local Ollama models were installed and responding.
- Connecting the existing ChromaDB database using the correct path and collection name.
- Ensuring that the agent selects tools only when required. For example, a general greeting should not trigger a personal-memory search.
- Configuring desktop automation so that the intended Windows application receives the input.
- Configuring the n8n workflow and local Ollama connection.

Edit this list to remove any challenge that did not occur and add any additional issue actually encountered.

---

## 6. Learning Outcomes

After completing this laboratory, the following knowledge and skills were developed:

- Understood what an AI agent is and how it differs from a basic LLM chatbot.
- Learned how an LLM can select and use tools to perform external tasks.
- Gained experience connecting a local Ollama model to a Python application using LangChain.
- Practised defining tools as Python functions and registering them with an LLM.
- Explored desktop automation for interacting with Windows applications.
- Learned to search for files, create text files, and retrieve system information programmatically.
- Understood the difference between short-term conversation history and persistent memory.
- Used SQLite concepts for storing and retrieving user facts.
- Reused a ChromaDB vector collection to retrieve university-related information through RAG.
- Understood how embeddings and similarity search support knowledge retrieval.
- Explored visual workflow-based AI agent development using n8n.
- Learned how a local LLM can be connected to an n8n AI Agent.
- Compared programmatic and visual approaches to agent development.
- Recognised the importance of tool-selection rules, error handling, testing, and reliable tool outputs.

---

## 7. Final Conclusion

Lab 06 provided practical experience in developing tool-using AI agents through Python with LangChain and Ollama, and through visual workflow automation with n8n.

The Python implementation demonstrated how an agent can combine multiple tools with persistent memory and RAG. The ChromaDB retrieval test confirmed that the existing university knowledge collection could be accessed and searched using the selected embedding model.

The n8n method introduced a visual approach to connecting an AI Agent with a local chat model and tools. Comparing the two methods demonstrated that agent development can be performed through programmatic control or a visual workflow platform.

Overall, the laboratory strengthened the understanding of tool calling, local LLM integration, memory, RAG, workflow automation, and practical considerations involved in building AI agents.

---

## 8. Repository Structure and Screenshot Checklist

```text
Lab-06-AI-Agents/
├── README.md
├── Method_01_Python/
│   ├── README.md
│   ├── requirements.txt
│   ├── src/
│   │   ├── mem_rag_agent.py
│   │   ├── student_memory.db
│   │   └── chroma_db/
│   └── screenshots/
│       ├── 01_environment/
│       ├── 02_calculator_tool/
│       ├── 03_sqlite_memory/
│       ├── 04_rag_knowledge/
│       └── 05_agent_testing/
├── Method_02_n8n/
│   ├── README.md
│   ├── workflow/
│   └── screenshots/
└── comparison/
    └── comparison.md
```

### Final checklist

- [ ] Python source code is included.
- [ ] `requirements.txt` is included.
- [ ] n8n workflow export is included, if available.
- [ ] Python environment screenshots are added.
- [ ] Calculator test screenshots are added.
- [ ] SQLite memory save and retrieval screenshots are added.
- [ ] ChromaDB retrieval screenshot is added.
- [ ] Python agent test screenshots are added.
- [ ] n8n workflow and configuration screenshots are added.
- [ ] n8n execution and response screenshots are added.
- [ ] All screenshot paths match the actual filenames.
- [ ] API keys, passwords, OAuth tokens, and other credentials are not committed.
- [ ] Large local databases and virtual-environment folders are excluded from Git unless specifically required.

> **Evidence note:** This README records the Python implementation and environment checks established during the practical, together with the n8n concepts and exercises described in the Lab 06 sheet. Align the n8n workflow details, test results, and screenshot references with the workflow actually built. Do not present a suggested screenshot or an untested feature as completed evidence.
