# Agentic AI Course: Setup Guide

## Contents

- [1. Overview](#1-overview)
- [2. Install the tools](#2-install-the-tools)
- [3. Set up the project](#3-set-up-the-project)
- [4. Add your API key](#4-add-your-api-key)
- [5. Run your first notebook](#5-run-your-first-notebook)
- [6. Check all is good](#6-check-all-is-good)
- [7. Save your work to GitHub](#7-save-your-work-to-github)
- [8. Tokens and rate limit checks](#8-tokens-count-check--rate-limit-checks)

---

## 1. Overview

### High-level understanding

![High-level overview: normal user-to-LLM interaction compared with an agent using an LLM and tools](subjects/tech/ai/agentic/high-level-understanding.png)

### What we need

| What | Why |
|---|---|
| **VS Code** | The free editor where you open and run the course notebooks. |
| **uv** | A small tool that installs Python and all the course packages for you, at the exact versions the course was tested with. |
| **The course folder** | All notebooks and files of the course. |
| **A `.env` file** | A private file that holds your API keys, so you never type them into a notebook. |

---

## 2. Install the tools

### 2.1 VS Code

1. Download VS Code from https://code.visualstudio.com/ and install it with the default options.
2. Open VS Code. Click the **Extensions** icon in the left bar (four small squares), or press `Ctrl + Shift + X` (`Cmd + Shift + X` on a Mac).
3. Search for **Python** and click **Install** on the one published by *Microsoft*.
4. Search for **Jupyter** and click **Install** on the one published by *Microsoft*.

### 2.2 uv

Paste the commands into the VS Code terminal (``Ctrl + ` ``) and press **Enter**.

**Windows:**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

[Environment]::SetEnvironmentVariable("Path", "$env:USERPROFILE\.local\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")

$env:Path = [Environment]::GetEnvironmentVariable("Path", "User") + ";" + [Environment]::GetEnvironmentVariable("Path", "Machine")
uv --version
```

**Restart VS Code if needed to pick up the settings.**

---

## 3. Set up the project

### 3.1 Clone the course folder

```powershell
cd C:\ws
git clone https://github.com/nerdysrisha/agentic-ai.git
```

### 3.2 Open it in VS Code

Use **File → Open Folder** and choose `C:\ws\agentic-ai`.

### 3.3 Open the terminal

Use **Terminal → New Terminal**.

### 3.4 Install everything for the course

It is safe to run this again.

```powershell
cd C:\ws\agentic-ai
uv sync
```

---

## 4. Add your API key

### 4.1 Create the `.env` file

This copies the example file only if `.env` does not exist yet.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

### 4.2 Option A: Mistral

Get a key at https://console.mistral.ai/api-keys (nerdysrisha email, free account).

```powershell
Add-Content .env "`nMISTRAL_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxapikeyxxxxxxxxxxxxxxxxxxxxx"
Select-String MISTRAL .env
```

### 4.3 Option B: Groq (if Mistral fails)

The checks in section 6 use Groq. Get a free key at https://console.groq.com/keys (no credit card needed).

Put your key on the `GROQ_API_KEY` line (no quotes, replace the placeholder). Also save it somewhere safe, for example a vault.

```powershell
(Get-Content .env) -replace '^GROQ_API_KEY=.*', 'GROQ_API_KEY=<YOUR_GROQ_API_KEY>' | Set-Content .env
```

Check it was saved (the value should start with `gsk_`):

```powershell
Select-String GROQ_API_KEY .env
```

---

## 5. Run your first notebook

1. In the Explorer panel, open **`Part1`** and click **`Basic_Agent.ipynb`**.
2. Click **Select Kernel** in the top-right corner of the notebook → **Python Environments** → choose **`.venv`** (Python 3.12).
   The *kernel* is the Python environment that runs the notebook. You select `.venv` once per notebook, and VS Code remembers it.
3. Click into the first **code** cell and press `Shift + Enter` to run it. It should print:

   ```text
   Ready: course .venv kernel | Python 3.12.10
   ```

4. Run the next cell. It should print:

   ```text
   All required API keys are loaded.
   ```

5. Keep pressing `Shift + Enter` to run the cells from top to bottom.

Your setup is done. Every other notebook in the course works the same way.

**Coming back later:** open VS Code, then **File → Open Recent** → your course folder. There is nothing to install again.

---

## 6. Check all is good

Run these from PowerShell. No notebook or `.venv` is needed.

- **Setup:** 6.1 to 6.3
- **LangChain and model:** 6.4 to 6.6
- **Agents:** 6.7 and 6.8

### 6.1 Quick setup check

```powershell
cd C:\ws\agentic-ai

@'
import sys, os
from importlib.util import find_spec
from dotenv import load_dotenv

load_dotenv(".env", override=True)
print("Python:", sys.version.split()[0], "OK" if sys.version_info[:2] == (3, 12) else "(course expects 3.12)")

for pkg in ["langchain_openai", "dotenv"]:
    print(pkg, "OK" if find_spec(pkg) else "MISSING")

key = os.getenv("GROQ_API_KEY") or ""
print("GROQ_API_KEY:", "OK" if key.startswith("gsk_") else "MISSING or placeholder")
'@ | uv run --no-project --python 3.12 --with python-dotenv --with langchain-openai python -
```

<details>
<summary>Explain this code</summary>

- Reads your `.env` file.
- Checks that Python is version 3.12.
- Checks that two needed packages can be found.
- Checks that your Groq key starts with `gsk_`. It does not call the model.

</details>



<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




### 6.2 Check the required API keys are loaded

```powershell
cd C:\ws\agentic-ai

@'
import os
from dotenv import load_dotenv

load_dotenv(".env", override=True)

REQUIRED_KEYS = ["GROQ_API_KEY"]

missing = [key for key in REQUIRED_KEYS if not os.getenv(key)]
if missing:
    print("Missing required keys:", ", ".join(missing))
else:
    print("All required API keys are loaded.")
'@ | uv run --no-project --with python-dotenv python -
```

<details>
<summary>Explain this code</summary>

- Reads your `.env` file.
- Looks for every key named in the required list.
- Prints which keys are missing, or says all are loaded.

</details>



<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>


### 6.3 Check installed package versions

```powershell
cd C:\ws\agentic-ai

@'
from importlib.metadata import version

for package in ["langchain", "langchain-openai", "openai"]:
    print(f"{package}: {version(package)}")
'@ | uv run --no-project --python 3.12 --with "langchain>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" python -
```

<details>
<summary>Explain this code</summary>

- Asks Python which version of each package it is using.
- Prints one line per package.
- Handy to note down when something stops working.

</details>



<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




### 6.4 Check the LangChain imports (warnings hidden)

```powershell
cd C:\ws\agentic-ai

@'
import warnings
warnings.filterwarnings("ignore")

from langchain.tools import Tool
from langchain_community.tools import DuckDuckGoSearchRun
from langchain.prompts import PromptTemplate
from langchain_openai import ChatOpenAI
from langchain.chains import LLMChain
from langchain.agents import initialize_agent, AgentType

print("All LangChain imports OK")
'@ | uv run --no-project --python 3.12 --with "langchain>=0.3.14,<0.4" --with "langchain-community>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" --with ddgs python -
```

<details>
<summary>Explain this code</summary>

- Hides warning messages so the result is easy to read.
- Tries to load each LangChain part the later examples use.
- If you see the OK line, they all loaded.

</details>




<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




### 6.5 Fill a prompt template (no API key needed)

```powershell
cd C:\ws\agentic-ai

@'
from langchain.prompts import PromptTemplate

# Define a simple prompt template
prompt_template = PromptTemplate(
    input_variables=["name"],
    template="Hello, {name}! How can I help you today?"
)

# Generate the prompt by filling in the variable
formatted_prompt = prompt_template.format(name="yourname")
print(formatted_prompt)  # Output: Hello, yourname! How can I help you today?
'@ | uv run --no-project --python 3.12 --with "langchain>=0.3.14,<0.4" python -
```

<details>
<summary>Explain this code</summary>

- A prompt template is a sentence with a blank in it.
- `{name}` is the blank.
- `format` fills the blank and prints the finished sentence. No model is called.

</details>

### 6.6 Test the Groq connection

```powershell
cd C:\ws\agentic-ai

@'
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv(".env", override=True)
key = os.getenv("GROQ_API_KEY")
print(key[:4], len(key))   # should print: gsk_ and a length of about 56


chat_model = ChatOpenAI(
    model="openai/gpt-oss-120b",
    base_url="https://api.groq.com/openai/v1",
    api_key=key,
    max_tokens=300,
    extra_body={"reasoning_effort": "low"},
)
print(chat_model.invoke("What is the capital of India? Answer in 2-3 short sentences.").content)

'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain-openai>=0.2.14,<0.4" python -
```

<details>
<summary>Explain this code</summary>

- Reads your Groq key and shows only its first 4 characters and length.
- Connects to the Groq model.
- Asks one short question and prints the answer.
- `max_tokens` and low reasoning keep token use small.

</details>



<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>



### 6.7 Prompt chain: suggest Deep Learning topics

```powershell
cd C:\ws\agentic-ai

@'
import os, warnings
warnings.filterwarnings("ignore")

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

load_dotenv(".env", override=True)

llm = ChatOpenAI(
    model="openai/gpt-oss-120b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
)

learn_template = """
I want you to act as a consultant for a AI training
Return a list of topics and why it is important to learn in given area of AI
The description should be relevant to recent advancement in AI
What are some good topics to learn in {AI_topic}
"""

prompt_template = PromptTemplate(
    input_variables=["AI_topic"],
    template=learn_template,
)

description = "Please suggest me topics to learn in Deep learning"

chain = LLMChain(llm=llm, prompt=prompt_template)

result = chain.invoke({"AI_topic": description})
print(result["text"])
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" python -
```

<details>
<summary>Explain this code</summary>

- Sets up the model.
- Writes a reusable question with a blank for the AI topic.
- A *chain* joins the question and the model.
- Fills in the topic, sends it, and prints the reply.

</details>




<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




### 6.8 ReAct agents

1. Agents interact with two things viz., LLM and Tools. 
2. LLM is already there. 
3. In below snippet we are adding the Tools. 
4. For tools, we need to create them first. Eg. below we are creating a small function for Web Search. 


#### 6.8.1.1 Web search tool and simple tool (London weather) - WITHOUT THOUGHT RUNNING

```powershell


cd C:\ws\agentic-ai

@'
import os, warnings
warnings.filterwarnings("ignore")

from dotenv import load_dotenv
from langchain.tools import Tool
from langchain_community.tools import DuckDuckGoSearchRun
from langchain_openai import ChatOpenAI
from langchain.agents import create_tool_calling_agent, AgentExecutor
from langchain_core.prompts import ChatPromptTemplate

load_dotenv(".env", override=True)

# ---- search tool ----
web_search = DuckDuckGoSearchRun()

if os.getenv("TAVILY_API_KEY"):
    from langchain_tavily import TavilySearch
    web_search = TavilySearch(max_results=2)

def search_with_fallback(query: str) -> str:
    try:
        return str(web_search.invoke(query))[:1500]
    except Exception as error:
        return f"Search failed ({type(error).__name__}). Answer without searching."

search_tool = Tool.from_function(func=search_with_fallback, name=web_search.name, description=web_search.description)
print("Search tool:", search_tool.name)

# ---- simple tool + agent ----
def my_tool_function(query: str) -> str:
    return f"Tool response: {query}"

my_tool = Tool.from_function(func=my_tool_function, name="simple_tool", description="A simple tool")
tools = [search_tool, my_tool]


llm = ChatOpenAI(
    model="qwen/qwen3.8-27b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
    max_tokens=600,
    extra_body={"reasoning_effort": "none"},
)

 

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant. Use tools when needed. Keep answers short."),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

agent = create_tool_calling_agent(llm, tools, prompt)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True, max_iterations=3)

response = executor.invoke({"input": "What's the weather like today in London?"})
print(response["output"])
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain>=0.3.14,<0.4" --with "langchain-community>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" --with "langchain-tavily>=0.2,<0.3" --with ddgs python -



```

<details>
<summary>Explain this code</summary>

- An *agent* is a model that can choose which tool to use.
- It gets two tools: web search and a dummy practice tool.
- If the search fails, the agent is told so instead of crashing.
- It thinks, uses a tool, reads the result, then answers. This can take several model calls.

</details>


<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




#### 6.8.1.2 Web search tool and simple tool (London weather) - WITH THOUGHT RUNNING

```powershell

cd C:\ws\agentic-ai

@'
import os, warnings
warnings.filterwarnings("ignore")

from dotenv import load_dotenv
from langchain.tools import Tool
from langchain_community.tools import DuckDuckGoSearchRun
from langchain_openai import ChatOpenAI
from langchain.agents import initialize_agent, AgentType

load_dotenv(".env", override=True)

# ---- search tool ----
web_search = DuckDuckGoSearchRun()

if os.getenv("TAVILY_API_KEY"):
    from langchain_tavily import TavilySearch
    web_search = TavilySearch(max_results=2)

def search_with_fallback(query: str) -> str:
    try:
        return str(web_search.invoke(query))[:1500]
    except Exception as error:
        return f"Search failed ({type(error).__name__}). Answer without searching."

search_tool = Tool.from_function(func=search_with_fallback, name=web_search.name, description=web_search.description)
print("Search tool:", search_tool.name)

# ---- simple tool + ReAct agent ----
def my_tool_function(query: str) -> str:
    return f"Tool response: {query}"

my_tool = Tool.from_function(func=my_tool_function, name="simple_tool", description="A simple tool")

llm = ChatOpenAI(
    model="qwen/qwen3.8-27b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
    max_tokens=600,
    extra_body={"reasoning_effort": "none"},
)

agent = initialize_agent(
    [search_tool, my_tool], llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    handle_parsing_errors=True,
    max_iterations=3,
)

response = agent.invoke({"input": "What's the weather like today in London? Answer in 2 sentences."})
print(response["output"])
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain>=0.3.14,<0.4" --with "langchain-community>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" --with "langchain-tavily>=0.2,<0.3" --with ddgs python -



```

<details>
<summary>Explain this code</summary>

- An *agent* is a model that can choose which tool to use.
- It gets two tools: web search and a dummy practice tool.
- If the search fails, the agent is told so instead of crashing.
- It thinks, uses a tool, reads the result, then answers. This can take several model calls.

</details>



<details>
<summary>Sample output</summary>

```text

> Entering new AgentExecutor chain...
Question: What's the weather like today in London? Answer in 2 sentences.
Thought: I need to find the current weather conditions in London. I will use the search tool to look for this information.
Action: duckduckgo_search
Action Input: London weather today
Observation: October 24, 2026 - High 49° Low 43° Showers in Vicinity Feels Like 43° · London Weather Forecasts. Weather Underground provides local & long-range weather forecasts, weather reports, maps &… 3 days ago - Today, London will experience cool weather, with temperatures ranging between 8 °C and 10 °C. November 16, 2026 - Finance · Sports · Search by city or zip code · Powered by · United Kingdom · London · RealFeel® 38° · Turning cloudy · 8:04 AM · 3:53 PM 1 month ago - 40° · Be prepared with the most accurate 10-day forecast for London, England with highs, lows, chance of precipitation from The Weather Channel and Weather.com 1 day ago - It is 8° in London right now (light rain), feeling like 6°, with 89% humidity and a north wind of 16 km/h.
Thought:Final Answer: It is currently 8°C in London with light rain, feeling like 6° due to a north wind of 16 km/h. The humidity is high at 89%, making the cool weather feel more damp.

> Finished chain.
It is currently 8°C in London with light rain, feeling like 6° due to a north wind of 16 km/h. The humidity is high at 89%, making the cool weather feel more damp.
```

</details>


 



#### 6.8.2 Search tool and summarizer tool

Adjust the prompt if you need something else.

```powershell
cd C:\ws\agentic-ai

@'
import os, warnings
warnings.filterwarnings("ignore")

from dotenv import load_dotenv
from langchain.tools import Tool
from langchain_community.tools import DuckDuckGoSearchRun
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain
from langchain_openai import ChatOpenAI
from langchain.agents import initialize_agent, AgentType

load_dotenv(".env", override=True)

llm = ChatOpenAI(
    model="openai/gpt-oss-120b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
)

# ---- Search tool (from the earlier cell) ----
web_search = DuckDuckGoSearchRun()

def search_with_fallback(query: str) -> str:
    try:
        return str(web_search.invoke(query))
    except Exception as error:
        return f"Search failed ({type(error).__name__}). Try a different query, or answer without searching."

search_tool = Tool.from_function(
    func=search_with_fallback,
    name=web_search.name,
    description=web_search.description,
)

# ---- Summarizer tool built from an LLM chain ----
prompt_template = "Summarize the following content: {content}"
llm_chain = LLMChain(llm=llm, prompt=PromptTemplate.from_template(prompt_template))

def summarize(content: str) -> str:
    return llm_chain.invoke({"content": content})["text"]

summarize_tool = Tool.from_function(
    func=summarize,
    name="Summarizer",
    description="Summarizes a web page"
)

# ---- Agent with both tools ----
tools = [search_tool, summarize_tool]

agent = initialize_agent(
    tools=tools,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    llm=llm,
    verbose=True,
    handle_parsing_errors=True
)

# ---- Run it ----
#prompt = """Please tell me how to become a good footballer"""
prompt = "Search the web for the latest news about the Portugal national football team and summarize it."
result = agent.invoke({"input": prompt})
print(result["output"])
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain>=0.3.14,<0.4" --with "langchain-community>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" --with ddgs python -
```

<details>
<summary>Explain this code</summary>

- Sets up the model and a web search tool.
- Builds a second tool that summarizes text using the model.
- The agent decides when to search and when to summarize.
- Prints the final answer about the Portugal team.

</details>




<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>




---

## 7. Save your work to GitHub

Commit and push to your own repo. `.env` holds your keys, so check it is **not** listed by `git status` before you commit.

```powershell
cd C:\ws\agentic-ai
git add .
git status
git commit -m "Add uv project config, lock file and course content"
git push
```

---

## 8. Tokens Count Check / Rate Limit Checks

```powershell
cd C:\ws\agentic-ai

@'
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv(".env", override=True)

client = OpenAI(base_url="https://api.groq.com/openai/v1", api_key=os.getenv("GROQ_API_KEY"))

r = client.chat.completions.with_raw_response.create(
    model="openai/gpt-oss-120b",
    messages=[{"role": "user", "content": "Hi"}],
    max_tokens=5,
)

for label, kind in [("Requests (per day)", "requests"), ("Tokens (per minute)", "tokens")]:
    limit = r.headers.get(f"x-ratelimit-limit-{kind}")
    left = r.headers.get(f"x-ratelimit-remaining-{kind}")
    reset = r.headers.get(f"x-ratelimit-reset-{kind}")
    print(f"{label}: {left} of {limit} left, resets in {reset}")
'@ | uv run --no-project --python 3.12 --with python-dotenv --with openai python -
```

<details>
<summary>Explain this code</summary>

- Sends one tiny message to Groq.
- Reads the limit details that come back with the reply.
- Shows requests left today and tokens left this minute.
- The check itself uses a little of your quota.

</details>



<details>
<summary>Sample output</summary>

```text

sample output goes here. 
```

</details>
