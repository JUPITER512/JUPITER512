<h1 align="center">Syed Ali Murtaza Bokhari</h1>

<p align="center">
  <b>LLM evaluation and AI engineering · M.Sc. Natural Language Processing @ Trier University</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/syedalimurtaza1214/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://alis-devportfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white" alt="Portfolio"/></a>
</p>

I test how language models behave and build the software around them. My recent work is two reproducible LLM evaluation studies on local models. Before my Master's I built web apps, bots and data collection tools for companies and freelance clients.

**Open to AI / LLM Engineer internships and Werkstudent roles in Germany from March 2027.**

## LLM projects

### [Cave In at 4 Bits?](https://github.com/JUPITER512/quantizing-a-slm)
Do quantized local models give up a correct answer more easily when a user pushes back?

- 6 model families at 4-bit, 8-bit and 16-bit: 18 configurations served with Ollama
- **Result:** the 4-bit models did not cave more. They switched in 59.7% of cases, against 62.6% at 16-bit
- Pre-registered design; every table and figure can be rebuilt from the raw outputs without a GPU

`Python` `Ollama` `GGUF` `log-probabilities`

### [Persona Conditioning and Truthfulness](https://github.com/JUPITER512/persona-truthfulness)
Do demographic persona prompts make models repeat common misconceptions?

- 4 open-weight models, 5 system prompts, 107,358 logged answers on TruthfulQA and MMLU
- **Result:** personas lowered MMLU accuracy in all 12 model and persona pairs, but did not bring back misconceptions
- Bootstrap intervals, corrected significance tests and blind hand scoring

`Python` `Ollama` `Hugging Face datasets`

## Software projects

| Project | What it is | Stack |
|---|---|---|
| [CRM Suite](https://github.com/JUPITER512/CRM-Project-Systems) | Full-stack CRM with JWT login, email OTP and paginated customer tables. [Live demo](https://crm-project-systems.vercel.app) | React, Node.js, Express, MongoDB |
| [Universal API Tool](https://github.com/JUPITER512/cs50p-Project) | Terminal dashboard for currency, film and weather APIs, with tests | Python, rich, pytest |

## Skills

| Area | Tools |
|---|---|
| **LLMs** | ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black) ![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat) ![GGUF quantization](https://img.shields.io/badge/GGUF_quantization-30363D?style=flat) ![Prompt design](https://img.shields.io/badge/Prompt_design-30363D?style=flat) ![LLM evaluation](https://img.shields.io/badge/LLM_evaluation-30363D?style=flat) |
| **Python and data** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat&logo=graphql&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) |
| **Databases** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) |
| **Frontend** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat&logo=reactquery&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) |
| **Learning now** | ![RAG](https://img.shields.io/badge/RAG-30363D?style=flat) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) |
