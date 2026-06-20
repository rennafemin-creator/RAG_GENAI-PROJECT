# RAG_GENAI-PROJECT

A Retrieval-Augmented Generation (RAG) project for working with local documents and an LLM.

## Project structure

- `app.py` — main application entry point
- `config.py` — configuration settings
- `config_validator.py` — validation for configuration values
- `requirements.txt` — Python dependencies
- `agents/` — agent implementations
- `chains/` — chain logic
- `chunkers/` — document chunking utilities
- `data/` — sample documents and data files
- `embeddings/` — embedding 
## Setupfactory and LLM factory code
- `loaders/` — document loader utilities
- `memory/` — memory management utilities
- `prompts/` — prompt templates
- `tools/` — custom tool implementations
- `vectorstore/` — FAISS vector store implementation


1. Create a virtual environment:
   ```bash
   python -m venv env
   ```
2. Activate the environment:
   - Windows PowerShell: `env\Scripts\Activate.ps1`
   - Windows CMD: `env\Scripts\activate.bat`
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Set any required environment variables or configuration values used by `config.py`.
2. Run the application:
   ```bash
   python app.py
   ```

## GitHub publishing

1. Initialize git:
   ```bash
   git init
   ```
2. Add files:
   ```bash
   git add .
   ```
3. Commit:
   ```bash
   git commit -m "Initial project upload"
   ```
4. Add GitHub remote and push:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```

## Notes

- Do not include the `env/` folder or any local environment files.
- The `.gitignore` file already excludes the local virtual environment and cache files.
