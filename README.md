# Brahim IA – Assistant étudiant intelligent

Assistant conversationnel pour étudiants, fait avec **Streamlit** et le modèle **Llama 3.3 70B** (API Groq). Il répond dans la langue de l'utilisateur, explique simplement avec des exemples, et peut **répondre à des questions sur un PDF** chargé par l'utilisateur.

## Fonctionnalités

| Fonction | Détail |
|---|---|
| Chat | Questions-réponses avec historique de la conversation |
| Lecture de PDF | Upload d'un PDF, extraction du texte (PyMuPDF) et questions sur son contenu (les 4 000 premiers caractères sont envoyés au modèle) |
| Multilingue | Répond dans la langue de la question |
| Personnalisation | Le prénom saisi dans la barre latérale est utilisé dans les réponses |
| Nouvelle conversation | Bouton pour effacer l'historique |

## Technologies

| Outil | Usage |
|---|---|
| Python, Streamlit | Interface web |
| Groq API – `llama-3.3-70b-versatile` | Modèle de langage |
| PyMuPDF (`fitz`) | Extraction du texte des PDF |

## Installation

1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mhandibrahim6-del/brahim-ia.git
   cd brahim-ia
   ```
2. Installer les dépendances :
   ```bash
   pip install -r requirements.txt
   ```
3. Créer une clé API sur [console.groq.com](https://console.groq.com), puis le fichier `.streamlit/secrets.toml` (ne jamais le publier) :
   ```toml
   GROQ_API_KEY = "votre_cle"
   ```
4. Lancer l'application :
   ```bash
   streamlit run app.py
   ```

## Auteur

Brahim MAHANDI – élève ingénieur, Génie des Systèmes Industriels, option Mécatronique, EHEIM Oujda
