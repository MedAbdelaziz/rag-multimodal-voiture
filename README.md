# Atelier RAG Visuel avec SigLIP2, LangChain, Chroma et Gemini

## Installation et configuration avec `uv`

1. **Synchroniser l'environnement :**
   ```bash
   uv sync
   ```
   *(Ou installer manuellement les dépendances :)*
   ```bash
   uv add pymupdf transformers torch torchvision pillow tqdm langchain-chroma langchain-core langchain-google-genai python-dotenv streamlit
   ```

2. **Configurer la clé API Gemini :**
   Copiez `.env.example` vers `.env` et renseignez votre clé :
   ```env
   GOOGLE_API_KEY=votre-cle
   ```

3. **Ajouter le catalogue PDF :**
   Placez le fichier `catalogue_EcomNet.pdf` à la racine du projet.

## Utilisation

1. **Indexer le catalogue (à exécuter une seule fois) :**
   ```bash
   uv run indexer.py
   ```

2. **Rechercher depuis le terminal :**
   - Par image (retrieval uniquement) :
     ```bash
     uv run rag.py image.jpg
     ```
   - Par image avec réponse Gemini :
     ```bash
     uv run rag.py image.jpg --gemini
     uv run rag.py image.jpg "Est-ce que c'est en promotion ?"
     ```
   - Par phrase :
     ```bash
     uv run rag.py --texte "une bouteille d'huile d'olive"
     ```

3. **Lancer l'interface web Streamlit :**
   ```bash
   uv run streamlit run app.py
   ```
