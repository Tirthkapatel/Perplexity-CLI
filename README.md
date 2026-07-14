# 🧠 Perplexity-CLI

<div align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/API-Perplexity-000000?style=for-the-badge&logo=openai&logoColor=white" alt="Perplexity API">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
</div>
<br>

> A powerful, lightweight Command Line Interface (CLI) for interacting with the Perplexity AI API right from your terminal.

---

## 📖 Introduction

Welcome to **Perplexity-CLI**! This tool allows developers, researchers, and tech enthusiasts to seamlessly query Perplexity's advanced AI models directly from the command line. It supports various models (including the reasoning series), provides token usage tracking, and even returns AI citations for fact-checking!

## 🚀 Key Features

- **Multiple Models:** Full support for Perplexity's latest models (`sonar-pro`, `sonar-reasoning`, `sonar-reasoning-pro`, `sonar`).
- **Citations:** View exact sources and citations used by the AI to generate the response.
- **Usage Tracking:** Track token usage for your API requests easily.
- **Secure Authentication:** Pass your API key via command-line arguments or securely through environment variables.
- **Terminal Formatting:** Clean, color-coded terminal outputs for readability (with Glow formatting support).

---

## ⚙️ Installation & Setup

**1. Clone the repository**
```bash
git clone https://github.com/Tirthkapatel/Perplexity-CLI.git
cd Perplexity-CLI
```

**2. Install dependencies**
The script requires the `requests` library. Install it using pip:
```bash
pip install -r requirements.txt
```

**3. Set your API Key (Recommended)**
Get your API key from the [Perplexity API Dashboard](https://docs.perplexity.ai/) and set it as an environment variable so you don't have to pass it every time:

*For Windows (Command Prompt):*
```cmd
set PERPLEXITY_API_KEY=your_api_key_here
```
*For Linux/Mac:*
```bash
export PERPLEXITY_API_KEY="your_api_key_here"
```

---

## 💻 Usage

Run the CLI by passing your query as a positional argument.

### Basic Query
```bash
python perplexity.py "What is quantum computing?"
```

### Advanced Query with Options
You can enable citations (`-c`), token usage (`-u`), and specify a model (`-m`):
```bash
python perplexity.py "Explain black holes" -c -u -m sonar-reasoning-pro
```

### Available Command-Line Arguments

| Argument | Short | Description |
| :--- | :---: | :--- |
| `query` | N/A | **(Required)** The prompt/question you want to ask the AI. |
| `--model` | `-m` | Specify the model to use. Defaults to `sonar-pro`. <br>*(Options: sonar-reasoning-pro, sonar-reasoning, sonar-pro, sonar)* |
| `--citations`| `-c` | Show the sources/citations used by the AI. |
| `--usage` | `-u` | Display token usage for the request. |
| `--api-key` | `-a` | Pass your API key directly (if not using the environment variable). |
| `--verbose` | `-v` | Enable debug mode for troubleshooting. |
| `--glow` | `-g` | Alternative markdown-friendly formatting for output. |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Tirthkapatel/Perplexity-CLI/issues).

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 🌟 Support & Feedback

If you find this CLI tool useful for your workflow, please consider giving it a **star 🌟** on GitHub!

<div align="center">
  <i>Developed with ❤️ by <a href="https://github.com/Tirthkapatel">Tirthkapatel</a></i>
</div>
