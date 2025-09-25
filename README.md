# Genetics-GPT

Genetics-GPT is an AI-powered assistant and research paper finder specialized in genetics. It leverages advanced language models and integrates with arXiv to help users explore genetics topics, ask questions, and discover relevant research papers—all in a user-friendly Streamlit web app.

## Features

- **Genetics Chatbot:** Ask questions about genetics and receive accurate, helpful answers powered by Groq's Llama-3.1-8b-instant model.
- **Research Paper Finder:** Search for the latest and most relevant genetics research papers from arXiv.
- **Voice Input:** Interact with the assistant using speech recognition for hands-free queries.
- **Chat History:** View your previous questions and answers in a conversational format.

## How It Works

- Enter your query via text or voice.
- If your query is about research papers, Genetics-GPT will search arXiv and display top results with summaries and links.
- For genetics questions, the AI assistant provides detailed answers and explanations.

## Installation

1. **Clone the repository:**
	```bash
	git clone https://github.com/harshit21-shah/Genetics-GPT.git
	cd Genetics-GPT
	```
2. **Install dependencies:**
	```bash
	pip install -r requirements.txt
	```
3. **Set your Groq API key:**
	- Open `genetic.py` and add your Groq API key where indicated.

## Usage

Run the Streamlit app:
```bash
streamlit run genetic.py
```

## Requirements

- Python 3.8+
- See `requirements.txt` for all dependencies

## File Overview

- `genetic.py`: Main Streamlit app with genetics chatbot and paper finder
- `requirements.txt`: Python dependencies
- `packages.txt`: Additional package list (if needed)
- `devcontainer.json`: Dev container configuration

## Contributing

Pull requests and suggestions are welcome! Please open an issue to discuss your ideas or report bugs.

## License

This project is licensed under the MIT License.

## Author

Created by Harshit Shah
# Genetics-GPT