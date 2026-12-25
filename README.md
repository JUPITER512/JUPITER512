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

`Python` `Ollama` `GGUF` `log-probabilities` `statsmodels`

### [Persona Conditioning and Truthfulness](https://github.com/JUPITER512/persona-truthfulness)
Do demographic persona prompts make models repeat common misconceptions?

- 4 open-weight models, 5 system prompts, 107,358 logged answers on TruthfulQA and MMLU
- **Result:** personas lowered MMLU accuracy in all 12 model and persona pairs, but did not bring back misconceptions
- Bootstrap intervals, corrected significance tests and blind hand scoring

`Python` `Ollama` `Hugging Face datasets` `SciPy`

## Software projects

| Project | What it is | Stack |
|---|---|---|
| [CRM Suite](https://github.com/JUPITER512/CRM-Project-Systems) | Full-stack CRM with JWT login, email OTP and paginated customer tables. [Live demo](https://crm-project-systems.vercel.app) | React, Node.js, Express, MongoDB |
| [Energy Weather Data Hub](https://github.com/JUPITER512/Energy-Weather-Data-Hub) | In progress: pipeline joining German weather data (DWD) with electricity data (SMARD). Data download and parsing work today | Python, pandas, uv |
| [Universal API Tool](https://github.com/JUPITER512/cs50p-Project) | Terminal dashboard for currency, film and weather APIs, with tests | Python, rich, pytest |

## Skills

| Area | Tools |
|---|---|
| **LLMs** | Ollama, quantized GGUF models, prompt design, evaluation and benchmarking, OpenAI API |
| **Python and data** | pandas, NumPy, SciPy, statsmodels, scikit-learn, pytest, Selenium |
| **Backend** | Node.js, Express, REST, GraphQL, JWT auth, MongoDB |
| **Frontend** | JavaScript, React, TanStack Query, Tailwind CSS |
| **Learning now** | RAG, LangChain, LangGraph, MCP, FastAPI, PostgreSQL |

## Background

- **M.Sc. Natural Language Processing**, Trier University, 2025 to present
- **Software Engineer Intern**, Systems Limited, Aug to Nov 2024
- **Freelance Software Developer**, 2024 to 2025
- **Software Engineer**, Bitbash, Aug 2023 to Feb 2024
- **B.Sc. Computer Science**, 2019 to 2023
