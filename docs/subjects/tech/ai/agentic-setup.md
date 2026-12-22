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

## 5. Test Jupyter Notebook 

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

6. However, in steps ahead I have placed an inline script for quick testing without the need for this approach. Both ways work. 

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

Python: 3.12.10 OK
langchain_openai OK
dotenv OK
GROQ_API_KEY: OK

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

All required API keys are loaded.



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

langchain: 0.3.30
langchain-openai: 0.3.35
openai: 1.109.1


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

All LangChain imports OK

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




<details>
<summary>Sample output</summary>

```text

Hello, yourname! How can I help you today?

```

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

gsk_ 56
The capital of India is New Delhi. It serves as the seat of the Indian government and houses major institutions like the President’s residence, Parliament, and Supreme Court.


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

<stdin>:31: LangChainDeprecationWarning: The class `LLMChain` was deprecated in LangChain 0.1.17 and will be removed in 1.0. Use :meth:`~RunnableSequence, e.g., `prompt | llm`` instead.
### Deep‑Learning Learning Roadmap (2024‑2025)

Below is a curated list of **high‑impact topics** you should master to stay current with the rapid advances in deep learning.  
For each topic you’ll find:

* **What it is** – a short definition.  
* **Why it matters today** – the concrete impact on research, industry, or emerging products.  
* **Suggested learning path** – key papers, tutorials, or libraries to get you started.

| # | Topic | What It Is | Why It’s Important (2024‑2025) | How to Dive In |
|---|-------|------------|-------------------------------|----------------|
| **1** | **Foundations & Scalable Training** | Core architectures (CNNs, RNNs, Transformers), optimization tricks, mixed‑precision, distributed data‑parallel (DDP) and pipeline parallelism. | Modern models (GPT‑4, Stable Diffusion, Whisper) are trained on **billions of parameters**; efficient training determines feasibility and cost. | • *Deep Learning* (Goodfellow‑Bengio‑Courville) – refresh basics.<br>• NVIDIA/AMD “**Training at Scale**” webinars.<br>• PyTorch ⚡️ `torch.distributed`, DeepSpeed, Megatron‑LM tutorials. |
| **2** | **Transformer Evolution** | From the original “Attention is All You Need” to **Vision Transformers (ViT)**, **Switch Transformers**, **Sparse Mixture‑of‑Experts (MoE)**, **Perceiver** and **Mamba** (state‑space models). | Transformers dominate **NLP, vision, audio, and multimodal** tasks. MoE & sparsity cut inference cost by 2‑10× while keeping performance. | • Paper: *“Vision Transformer”* (Dosovitskiy et al., 2020).<br>• Paper: *“Switch Transformers”* (Fedus et al., 2021).<br>• Hugging Face `transformers` library – experiment with `ViT`, `FlaxMamba`. |
| **3** | **Large Language Models (LLMs) & Alignment** | Training, fine‑tuning, instruction‑following, RLHF (Reinforcement Learning from Human Feedback), safety & alignment techniques. | LLMs are the **core engine** behind chat assistants, code generation, and reasoning tools. Alignment research (e.g., **Constitutional AI**, **Self‑Consistency**) is critical for responsible deployment. | • Paper: *“InstructGPT”* (Ouyang et al., 2022).<br>• OpenAI’s **RLHF** blog post + Open‑source RLHF frameworks (trl, AlignScore).<br>• Practice with LLaMA‑2 / Mistral‑7B via LoRA adapters. |
| **4** | **Diffusion Models & Generative AI** | Probabilistic denoising diffusion processes, latent diffusion, classifier‑free guidance, text‑to‑image/video generation. | Diffusion models now power **Stable Diffusion, DALL·E‑3, Imagen, Midjourney**, and emerging video generators. They are the leading tech for high‑fidelity, controllable generation. | • Paper: *“Denoising Diffusion Probabilistic Models”* (Ho et al., 2020).<br>• Paper: *“Stable Diffusion”* (Rombach et al., 2022).<br>• Library: `diffusers` (🤗) – run txt2img, img2img, and 3‑D generation. |
| **5** | **Multimodal Foundations** | Joint models that process text, images, audio, video, and even code (e.g., **CLIP**, **Flamingo**, **CoCa**, **LLaVA**, **GPT‑4‑Vision**, **Whisper**, **AudioLM**). | Real‑world AI agents need **cross‑modal understanding** (e.g., captioning, visual reasoning, audio transcription). Recent breakthroughs combine LLM reasoning with vision/audio encoders. | • Paper: *“CLIP”* (Radford et al., 2021).<br>• Paper: *“LLaVA”* (Li et al., 2023).<br>• Experiment with `openai/clip` & `llava` repos. |
| **6** | **Efficient & Edge‑Ready Inference** | Quantization (INT8, 4‑bit), pruning, knowledge distillation, TinyML, on‑device acceleration (TensorRT, TVM, ONNX Runtime). | Deploying models on **mobile, IoT, or low‑latency servers** requires aggressive compression without sacrificing accuracy—critical for AR/VR, robotics, and real‑time translation. | • TensorFlow Lite / PyTorch Mobile guides.<br>• Papers: *“QLoRA”* (Dettmers et al., 2023) – 4‑bit fine‑tuning.<br>• Hands‑on: `nncf` (OpenVINO) or `tflite` quantization tools. |
| **7** | **Self‑Supervised & Contrastive Learning** | Methods that learn representations without labels (e.g., **SimCLR**, **MoCo**, **BYOL**, **MAE**, **BEiT**, **Masked Autoencoders for Video**). | Reduces reliance on massive annotated datasets, fuels pre‑training for **vision, speech, and multimodal** domains. MAE‑style pre‑training powers many new ViTs. | • Paper: *“Masked Autoencoders Are Scalable Vision Learners”* (He et al., 2021).<br>• Library: `facebookresearch/mae` and `solo-learn`. |
| **8** | **Neural Architecture Search (NAS) & Automated ML** | Search algorithms (reinforcement, evolution, gradient‑based) to discover optimal model topologies, hyper‑parameter optimization (Optuna, Ray Tune). | NAS yields **hardware‑aware** models (e.g., **MobileViT**, **EfficientFormer**) that hit the sweet spot between performance and latency. | • Paper: *“EfficientNetV2”* (Tan et al., 2021) – combine NAS with training tricks.<br>• Tool: `AutoGluon`, `Keras Tuner`. |
| **9** | **Foundation Model Ethics & Governance** | Bias detection, privacy (DP‑SGD), model provenance, watermarking, provenance tracing, regulatory frameworks (EU AI Act). | As models become **ubiquitous**, responsible deployment—preventing misinformation, ensuring fairness, complying with law—is a core competency. | • Papers: *“DataSheets for Datasets”* (Gebru et al., 2021).<br>• OpenAI **Safety** blog series.<br>• Toolkit: `AIF360`, `Privacy‑RL`. |
| **10** | **Neural ODEs & Continuous‑Depth Models** | Treating hidden states as solutions to differential equations (Neural ODE, Augmented Neural ODE, Latent ODE). | Enables **adaptive computation**, better modeling of irregular time series, and has applications in physics‑informed learning. | • Paper: *“Neural Ordinary Differential Equations”* (Chen et al., 2018).<br>• Library: `torchdiffeq`. |
| **11** | **Probabilistic Deep Learning & Uncertainty** | Bayesian neural nets, deep ensembles, Monte‑Carlo dropout, conformal prediction. | Critical for safety‑critical domains (autonomous driving, medical AI) where **calibrated confidence** matters. | • Book: *“Probabilistic Machine Learning”* (Koller et al., 2021).<br>• Library: `torchbnn`, `deepensemble`. |
| **12** | **Foundation Model Fine‑Tuning Techniques** | Parameter‑efficient methods: LoRA, Adapters, Prompt‑Tuning, Prefix‑Tuning, IA³. | Fine‑tuning massive models on limited data becomes feasible and cost‑effective, democratizing access. | • Paper: *“LoRA: Low‑Rank Adaptation of Large Language Models”* (Hu et al., 2021).<br>• Tools: `peft` (🤗), `lora` in `trl`. |
| **13** | **Generative Audio & Speech** | Text‑to‑speech (TTS) diffusion, **AudioLM**, **Whisper**, **SpeechGPT**, voice cloning, music generation. | Voice assistants, dubbing, and creative audio generation are exploding; recent models achieve **human‑level fidelity**. | • Paper: *“AudioLM: a Language Modeling Approach to Audio Generation”* (Borsos et al., 2022).<br>• Library: `speechbrain`, `whisper.cpp`. |
| **14** | **Reinforcement Learning + Foundation Models** | RL from human feedback, decision‑transformer, **MuZero‑like** planning with LLMs, RLHF for robotics. | Merges **reasoning** (LLM) with **sequential decision‑making**, enabling agents that can plan with language. | • Paper: *“Decision Transformer”* (Chen et al., 2021).<br>• Open‑source: `trl` RLHF, `gymnasium` + LLM policy. |
| **15** | **Emergent Capabilities & Interpretability** | Mechanistic interpretability, probing, circuit analysis, causal tracing, activation atlases. | Understanding **why** large models behave the way they do is vital for debugging, safety, and scientific insight. | • Paper: *“Interpretability of Transformers”* (Olah et al., 2020).<br>• Tools: `TransformerLens`, `Neuroscope`. |

---

#### How to Structure Your Learning Journey

1. **Core Phase (1‑2 months)**  
   - Refresh fundamentals: back‑prop, CNNs, RNNs, basics of Transformers.  
   - Hands‑on: Build a CNN (CIFAR‑10) and a small Transformer (tiny‑GPT) from scratch.

2. **Scaling & Efficiency Phase (1 month)**  
   - Learn mixed‑precision, DDP, and tools like DeepSpeed/FlashAttention.  
   - Mini‑project: Train a 125 M parameter transformer on a multi‑GPU node.

3. **Specialization Tracks (choose 2‑3, 2‑3 months each)**  
   - **LLM & Alignment** → RLHF, LoRA fine‑tuning, safety checks.  
   - **Diffusion & Generative AI** → Stable Diffusion fine‑tuning, text‑to‑video experiments.  
   - **Multimodal Foundations** → CLIP‑based retrieval, LLaVA chat‑with‑vision.  
   - **Edge & Efficient Inference** → Quantization, TinyML deployment on Raspberry Pi.

4. **Capstone Project (1‑2 months)**  
   - Combine at least two tracks: e.g., “LoRA‑fine‑tuned multimodal diffusion model for on‑device image generation”.  
   - Emphasize reproducibility: version control, data sheets, bias audit.

5. **Ethics & Governance (ongoing)**  
   - After each technical milestone, run a quick bias/privacy audit using `AIF360` or custom checks.

---

#### Quick Resource Cheat‑Sheet

| Resource Type | Recommended Sources |
|---------------|----------------------|
| **Courses** | Coursera “Deep Learning Specialization” (updated 2024), Fast.ai “Practical Deep Learning for Coders” (v4), Stanford CS324 (Transformers & Foundation Models). |
| **Books** | *Deep Learning* (Goodfellow et al.), *Foundations of Machine Learning* (Mohri et al.), *Probabilistic Machine Learning* (Koller et al.). |
| **Paper Repositories** | arXiv‑cs.LG → filter “2023‑2024”, Papers with Code → “Top 10 most cited diffusion/LLM papers”. |
| **Libraries** | PyTorch, TensorFlow, JAX, 🤗 Transformers, 🤗 Diffusers, DeepSpeed, Lightning, `accelerate`, `peft`. |
| **Communities** | r/MachineLearning, Discord “ML Collective”, Slack “Deep Learning AI”, Kaggle competitions (e.g., “Stable Diffusion Fine‑tuning”). |
| **Hardware Access** | Google Cloud TPUs (v4), Lambda Labs GPU instances, OpenAI API (for prompt‑engineering baseline). |

---

### Bottom Line

- **Transformers, LLM alignment, and diffusion models** are the *core pillars* of modern deep learning.  
- **Efficiency (quantization, LoRA, MoE)** and **multimodality** are the fastest‑growing sub‑areas that differentiate cutting‑edge practitioners from the rest.  
- **Ethics, interpretability, and responsible deployment** are no longer optional—they’re a professional prerequisite.

Focus first on a solid foundation, then specialize in the two or three tracks that align with your career goals (research, product, or applied AI). Iterate quickly with small experiments, and always close the loop with a safety/ethics review. Happy learning! 🚀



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

Search tool: duckduckgo_search


> Entering new AgentExecutor chain...

Invoking: `duckduckgo_search` with `weather in London today`


Search failed (DDGSException). Answer without searching.I'm unable to fetch live weather data right now. For the current conditions in London, I'd recommend checking:

- **Met Office** (metoffice.gov.uk)
- **BBC Weather**
- A weather app like AccuWeather or Weather.com

Let me know if there's anything else I can help with!

> Finished chain.
I'm unable to fetch live weather data right now. For the current conditions in London, I'd recommend checking:

- **Met Office** (metoffice.gov.uk)
- **BBC Weather**
- A weather app like AccuWeather or Weather.com

Let me know if there's anything else I can help with!



```

</details>




#### 6.8.1.2 Web search tool and simple tool (London weather) - WITH THOUGHT RUNNING


1. The script loads settings and API keys from the .env file.
2. It sets up a web search tool. It uses DuckDuckGo by default, or Tavily if TAVILY_API_KEY is set.
3. The search is wrapped in search_with_fallback. This keeps only the first 1500 characters of the result. If the search fails, it returns a "Search failed" message instead of crashing.
4. It creates a second tool named simple_tool, which calls my_tool_function. This is a practice tool that only sends back the text it receives.
5. It connects to the model qwen/qwen3.8-27b through Groq.
6. It creates a ReAct agent with both tools. ReAct means "Reason + Act".
7. The user asks: "What's the weather like today in London? Answer in 2 sentences."
8. The agent sends the model the question, along with the tool names and descriptions.
9. The model writes a Thought, which is its reasoning about what to do next. Here, it decides it needs to search for the current weather.
10. The model then writes an Action, which is the name of the tool to use. Here, it picks duckduckgo_search, not simple_tool.
11. The model also writes an Action Input, which is the text to send to the tool: "London weather today".
12. The agent, not the model, runs the chosen tool with that input.
13. The tool's result comes back as an Observation. Here, it is a mix of weather text with different dates and temperatures.
14. The agent sends the Observation back to the model, together with the earlier steps.
15. The model writes a new Thought. If the information is not enough, it can choose another Action and repeat steps 9 to 14.
16. If the model decides it has enough information, it writes a Final Answer. In this run, it did so after one search.
17. The loop is limited to 3 iterations (max_iterations=3), so it cannot run forever.
18. If the agent cannot read the model's reply format, handle_parsing_errors=True lets it send the error back and try again.
19. The script prints the final answer. verbose=True also shows the steps while the agent runs.
20. The answer may not be fully correct, because search results can be old or mixed. The agent does not automatically check the facts.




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
    model="qwen/qwen3.8-27b",
    base_url="https://api.groq.com/openai/v1",
    api_key=os.getenv("GROQ_API_KEY"),
    max_tokens=600,
    extra_body={"reasoning_effort": "none"},
)

# ---- Search tool ----
web_search = DuckDuckGoSearchRun()

def search_with_fallback(query: str) -> str:
    try:
        return str(web_search.invoke(query))[:1500]
    except Exception as error:
        return f"Search failed ({type(error).__name__}). Answer without searching."

search_tool = Tool.from_function(func=search_with_fallback, name=web_search.name, description=web_search.description)

# ---- Summarizer tool built from an LLM chain ----
llm_chain = LLMChain(llm=llm, prompt=PromptTemplate.from_template("Summarize in 2 sentences: {content}"))

def summarize(content: str) -> str:
    return llm_chain.invoke({"content": content})["text"]

summarize_tool = Tool.from_function(func=summarize, name="Summarizer", description="Summarizes a web page")

# ---- Agent with both tools ----
agent = initialize_agent(
    tools=[search_tool, summarize_tool],
    llm=llm,
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    handle_parsing_errors=True,
    max_iterations=5,
)

result = agent.invoke({"input": "Search ONCE for the latest Portugal national football team news. Do not search again or verify. Then give a Final Answer in 2 sentences from what you found."})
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

<stdin>:34: LangChainDeprecationWarning: The class `LLMChain` was deprecated in LangChain 0.1.17 and will be removed in 1.0. Use :meth:`~RunnableSequence, e.g., `prompt | llm`` instead.
<stdin>:42: LangChainDeprecationWarning: LangChain agents will continue to be supported, but it is recommended for new use cases to be built with LangGraph. LangGraph offers a more flexible and full-featured framework for building agents, including support for tool-calling, persistence of state, and human-in-the-loop workflows. For details, refer to the `LangGraph documentation <https://langchain-ai.github.io/langgraph/>`_ as well as guides for `Migrating from AgentExecutor <https://python.langchain.com/docs/how_to/migrate_agent/>`_ and LangGraph's `Pre-built ReAct agent <https://langchain-ai.github.io/langgraph/how-tos/create-react-agent/>`_.


> Entering new AgentExecutor chain...
Question: Search ONCE for the latest Portugal national football team news. Do not search again or verify. Then give a Final Answer in 2 sentences from what you found.
Thought: I need to perform a single search for the latest news regarding the Portugal national football team and then summarize the findings in two sentences without further verification.
Action: duckduckgo_search
Action Input: latest Portugal national football team news
Observation: Latest news on Portugal national football team, providing comprehensive coverage of Euro, UEFA Nations League, World Cup qualifiers, Cristiano Ronaldo, and Seleção das Quinas updates. Follow all the latest Portugal National Football Team news, live results, schedule updates, player news, analysis, highlights and exclusive coverage on MARCA English. 13 hours ago · Catch all the latest and breaking news on Portugal Football Team. Get all updates on Portugal Football Team players, coach and its fans at NDTV Sports. Nov 16, 2026 · Read the latest Portugal National Football Team news and articles. Get breaking news, match reports, player updates, and all the latest Portugal National Football Team stories on Sportsdunia. Latest news on Portuguese football, providing comprehensive coverage of the Primeira Liga, national team, transfers, fixtures, results and key developments.
Thought:Final Answer: The latest news on the Portugal national football team covers updates regarding the Euro, UEFA Nations League, and World Cup qualifiers, with significant focus on Cristiano Ronaldo. Various sports outlets are providing comprehensive coverage that includes live results, player news, and analysis of the Seleção das Quinas.

> Finished chain.
The latest news on the Portugal national football team covers updates regarding the Euro, UEFA Nations League, and World Cup qualifiers, with significant focus on Cristiano Ronaldo. Various sports outlets are providing comprehensive coverage that includes live results, player news, and analysis of the Seleção das Quinas.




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


Requests (per day): 94 of 100 left, resets in 1h26m24s
Tokens (per minute): 7923 of 8000 left, resets in 577ms


```

</details>
