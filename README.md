# 🏹 Jucapirama

**Brave and Strong** · *[Leia em português](#-em-português)*

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-agents-purple)
![Gemini](https://img.shields.io/badge/LLM-Gemini%202.0%20Flash-4285F4?logo=google&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

An AI agent that cleans messy tables for statistical analysis. You chat with it in the terminal, point it to a CSV or Excel file, and it imports the table, removes metadata rows, fixes the header, converts numbers stored as text and saves a clean file.

## ✨ Features

The agent is a **LlamaIndex `AgentWorkflow`** running on **Gemini 2.0 Flash**, with these tools:

| Tool | What it does |
|---|---|
| `import_csv` / `import_xlsx` | Reads a file from the `datas/` folder and hands it to the agent as CSV text |
| `csv_to_csv` / `csv_to_xlsx` | Saves the cleaned table as `.csv` or `.xlsx` |
| `search_web` | Searches the web with **Tavily** (top 3 results) |
| `rag` | Answers questions from local documents with a vector index (embeddings `BAAI/bge-small-en-v1.5`) |

The system prompt tells the agent to: import the table, detect and drop metadata in the first rows, adjust the header, convert numeric values stored as text, use examples of clean tables and prefer RAG before making manual decisions.

`services/scatter.py` also has a scatter-plot helper (matplotlib), not yet registered as an agent tool.

## 🛠️ Tech stack

- Python, pandas, openpyxl, matplotlib
- LlamaIndex (agents, RAG, vector index)
- Google Gemini 2.0 Flash (LLM)
- Hugging Face embeddings (`BAAI/bge-small-en-v1.5`)
- Tavily (web search)

## 🚀 How to run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Gonbriel/jucapirama.git
   cd jucapirama
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   pip install llama-index-llms-gemini llama-index-embeddings-huggingface
   ```

   (The two packages in the second line are imported by `main.py` but are not yet listed in `requirements.txt`.)

3. Create a `.env` file in the project root with your API keys:

   ```env
   GEMINI_KEY=your_gemini_key
   TAVILY_KEY=your_tavily_key
   ```

4. Put the tables you want to clean in `datas/` (there is an example, `alfabetizacao.xlsx`). For the `rag` tool, put reference documents in a `data/` folder.

5. Run:

   ```bash
   python main.py
   ```

   Then type a request, e.g. `Clean the table alfabetizacao.xlsx and save it as alfabetizacao_clean.xlsx`. Type `exit` to quit.

## 📂 Project structure

```
jucapirama/
├── main.py                  # agent setup and chat loop
├── services/
│   ├── import_data.py       # import_csv, import_xlsx
│   ├── clean_data_save.py   # csv_to_csv, csv_to_xlsx
│   ├── search_web.py        # Tavily web search
│   ├── rag.py               # RAG over local documents
│   └── scatter.py           # scatter plot helper
├── datas/
│   └── alfabetizacao.xlsx   # example table
└── requirements.txt
```

## 🤝 Contributing

Contributions are welcome! Open an issue to report bugs or suggest improvements, or send a pull request.

---

## 🇧🇷 Em português

**Jucapirama** é um agente de IA que limpa tabelas bagunçadas para análise estatística. Você conversa com ele no terminal, indica um arquivo CSV ou Excel e ele importa a tabela, remove linhas de metadados, ajusta o cabeçalho, converte números que estão como texto e salva o arquivo limpo.

- **Tecnologias:** Python, pandas, LlamaIndex (agentes e RAG), Gemini 2.0 Flash, embeddings da Hugging Face e busca na web com Tavily.
- **Como rodar:** siga os passos da seção [How to run locally](#-how-to-run-locally): instalar as dependências, criar o `.env` com `GEMINI_KEY` e `TAVILY_KEY`, colocar as tabelas em `datas/` e rodar `python main.py`.

## 👤 Author

**Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
