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
   
   
   
   