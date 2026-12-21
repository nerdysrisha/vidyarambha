## High-Level-Understanding

![High-level overview: normal user-to-LLM interaction compared with an agent using an LLM and tools](subjects/tech/ai/agentic/high-level-understanding.png)

---

 

## What we need

| What | Why |
|---|---|
| **VS Code** | The free editor where you open and run the course notebooks. |
| **uv** | A small tool that installs Python and all the course packages for you, at the exact versions the course was tested with. |
| **The course folder** | All notebooks and files of the course. |
| **A `.env` file** | A private file that holds your API keys, so you never type them into a notebook. |

 
---

## Step 1 - Install VS Code

1. Download VS Code from https://code.visualstudio.com/ and install it with the default options.
2. Open VS Code. Click the **Extensions** icon in the left bar (four small squares), or press `Ctrl + Shift + X` (`Cmd + Shift + X` on a Mac).
3. Search for **Python** and click **Install** on the one published by *Microsoft*.
4. Search for **Jupyter** and click **Install** on the one published by *Microsoft*.

---

## Step 2 - Clone below

1. Git clone this "git clone https://github.com/nerdysrisha/agentic-ai.git" 

---

## Step 3 - Open in vscode

 
---

## Step 4 - Open the terminal inside VS Code

---

## Step 5 - Install uv

Paste the command for your computer into the VS Code terminal and press **Enter**.

**Windows:**
 
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

[Environment]::SetEnvironmentVariable("Path", "$env:USERPROFILE\.local\bin;" + [Environment]::GetEnvironmentVariable("Path", "User"), "User")

$env:Path = [Environment]::GetEnvironmentVariable("Path", "User") + ";" + [Environment]::GetEnvironmentVariable("Path", "Machine")
uv --version
 
**Restart VSCode if needed to pick the settings**
 
---

## Step 6 - Install everything for the course. No problem re-running. Also commit to own github repo

cd C:\ws\agentic-ai\
uv sync
 
git add .
git status
git commit -m "Add uv project config, lock file and course content"
git push

 
---

## Step 7 - Create your `.env` file and add your API key. https://console.mistral.ai/api-keys   (nerdysrisha email)

1. Create your own copy of the example settings file.  Here i have free mistral account, gotten an api key and using it. 


Copy-Item .env.example .env
if (!(Test-Path .env)) { Copy-Item .env.example .env }
Add-Content .env "`nMISTRAL_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxapikeyxxxxxxxxxxxxxxxxxxxxx"
Select-String MISTRAL .env

 
2. If Mistral fails, get a free key at https://console.groq.com/keys (no credit card needed).

3. Create your own copy of the example settings file (skip if `.env` already exists):

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

4. Put your key on the `GROQ_API_KEY` line (no quotes, replace the placeholder): Save somewhere else also safely. Eg. Vault etc. 

```powershell
(Get-Content .env) -replace '^GROQ_API_KEY=.*', 'GROQ_API_KEY=<YOUR_GROQ_API_KEY>' | Set-Content .env
```

5. Check it was saved (the value should start with `gsk_`):

```powershell
Select-String GROQ_API_KEY .env
```

 
 
---

## Step 8 - Run your first notebook

1. In the Explorer panel, open **`Part1`** and click **`Basic_Agent.ipynb`**.
2. Click **Select Kernel** in the top-right corner of the notebook → **Python Environments** → choose **`.venv`** (Python 3.12).
   The *kernel* is the Python environment that runs the notebook. You select `.venv` once per notebook, and VS Code remembers it.
3. Click into the first **code** cell and press `Shift + Enter` to run it. It should print:

   ```
   Ready: course .venv kernel | Python 3.12.10
   ```

4. Run the next cell. It should print:

   ```
   All required API keys are loaded.
   ```

5. Keep pressing `Shift + Enter` to run the cells from top to bottom.

Your setup is done. Every other notebook in the course works the same way: open it, select the `.venv` kernel, and run the cells from top to bottom.

---

## Coming back later

Open VS Code, then **File → Open Recent** → your course folder. There is nothing to install again.

---
 

## Check all is good 

1. Run a Quick Setup Check from PowerShell, No Notebook or .venv Needed

   ```
 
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
   
   
2. Check That Required API Keys Are Loaded from .env

   ```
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
   
3. Check That the LangChain Imports Work from PowerShell (Warnings Hidden)



   ```
   
   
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
   
   
   
4. Fill a Prompt Template with a Variable (No API Key Needed)



   ```
   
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
   
  

5. Test the Groq Connection by Asking the Model a Question



   ```
   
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
)
print(chat_model.invoke("What is Capital of INDIA?").content)
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain-openai>=0.2.14,<0.4" python -




   ```
   
   
   
  

6. Run a Prompt Chain That Suggests Topics to Learn in Deep Learning



   ```
   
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
   
   
   
  

7. Build a ReAct Agent That Chooses Between a Web Search Tool and a Simple Tool. This Searches the Web for Today's London Weather



   ```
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

# ---- Cell 1: search tool ----
web_search = DuckDuckGoSearchRun()

if os.getenv("TAVILY_API_KEY"):
    from langchain_tavily import TavilySearch
    web_search = TavilySearch(max_results=2)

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
print("Search tool:", search_tool.name)

# ---- Cell 2: simple tool + ReAct agent ----
def my_tool_function(query: str) -> str:
    return f"Tool response: {query}"

my_tool = Tool.from_function(func=my_tool_function, name="simple_tool", description="A simple tool")

llm = ChatOpenAI(
    model="openai/gpt-oss-120b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
)
tools = [search_tool, my_tool]

agent = initialize_agent(
    tools, llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    handle_parsing_errors=True,
)

response = agent.invoke({"input": "What's the weather like today in London?"})
print(response["output"])
'@ | uv run --no-project --python 3.12 --with python-dotenv --with "langchain>=0.3.14,<0.4" --with "langchain-community>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" --with "langchain-tavily>=0.2,<0.3" --with ddgs python -



   ```
   
   
   





7. Build a ReAct Agent with a Search Tool and an LLM-Chain Summarizer Tool. Adjust the prompt if we need something else. 



   ```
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
   
   
   

7. Check Installed Package Versions


   ```
   
   
   

cd C:\ws\agentic-ai

@'
from importlib.metadata import version

for package in ["langchain", "langchain-openai", "openai"]:
    print(f"{package}: {version(package)}")
'@ | uv run --no-project --python 3.12 --with "langchain>=0.3.14,<0.4" --with "langchain-openai>=0.2.14,<0.4" python -




   ```
   
   
   
