# TP1 — Ingénierie des prompts

Ce projet regroupe des exercices d'initiation à l'ingénierie des prompts avec Python, LangChain, OpenAI, Groq et Ollama.

## Exercices

- `01_tokenisation.py` : compter, afficher et décoder des tokens avec `tiktoken`.
- `02_ollama_prompt.py` : envoyer un prompt à un modèle Ollama local.
- `03_groq_prompt.py` : interroger un modèle hébergé par Groq.
- `04_openai_prompt.py` : envoyer un prompt à un modèle OpenAI.
- `05_aspect_sentiment_json.py` : analyser les sentiments par aspect et produire une réponse JSON.
- `06_image_generation.py` : générer une image et l'enregistrer localement.
- `07_image_description.py` : décrire l'image `rag.png` avec un modèle multimodal.

Le document `1 TP Ingénierie des prompts.docx` contient l'énoncé du TP.

## Prérequis

- Python 3.10 ou une version plus récente.
- [`uv`](https://docs.astral.sh/uv/) pour installer les dépendances.
- Ollama et un modèle local pour exécuter l'exercice 02.
- Des clés API OpenAI et Groq pour les exercices qui utilisent ces services.

## Installation

```powershell
uv sync
```

## Configuration

Créer un fichier `.env` à la racine du projet :

```env
OPENAI_API_KEY=votre_cle_openai
GROQ_API_KEY=votre_cle_groq
OLLAMA_MODEL=llama3.2:3b
```

`OLLAMA_MODEL` est facultative : sa valeur par défaut est `llama3.2:3b`.

## Exécution

Lancer un exercice avec `uv run` :

```powershell
uv run python 01_tokenisation.py
```

Remplacer le nom du fichier par celui de l'exercice souhaité. Le premier exercice ne nécessite aucune clé API.

Pour l'exercice Ollama, vérifier que le service local est actif et que le modèle est installé :

```powershell
ollama pull llama3.2:3b
```

L'exercice 06 crée le fichier `generated_cat_java.png` dans le dossier du projet.
