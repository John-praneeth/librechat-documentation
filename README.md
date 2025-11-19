# LibreChat - Advanced AI Conversational Platform

<p align="center">
  <img src="client/public/assets/logo.svg" height="200" alt="LibreChat Logo">
</p>

<p align="center">
  <strong>The Ultimate Open-Source Chat Interface for AI Models</strong>
</p>

<p align="center">
  <a href="https://discord.librechat.ai">
    <img src="https://img.shields.io/discord/1086345563026489514?label=&logo=discord&style=for-the-badge&logoWidth=20&logoColor=white&labelColor=000000&color=blueviolet" alt="Discord">
  </a>
  <a href="https://docs.librechat.ai">
    <img src="https://img.shields.io/badge/DOCS-blue.svg?style=for-the-badge&logo=read-the-docs&logoColor=white&labelColor=000000&logoWidth=20" alt="Documentation">
  </a>
  <img src="https://img.shields.io/badge/VERSION-v0.8.0--rc3-green.svg?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/LICENSE-MIT-yellow.svg?style=for-the-badge" alt="License">
</p>

---

## � Table of Contents

- [🚀 Project Overview](#-project-overview)
- [✨ Key Features](#-key-features)
- [🏗️ Architecture](#️-architecture)
- [🛠️ Prerequisites](#️-prerequisites)
- [� Installation & Deployment](#-installation--deployment)
  - [Docker Compose (Recommended)](#docker-compose-recommended)
  - [Manual Installation](#manual-installation)
- [⚙️ Configuration](#️-configuration)
- [🤖 AI Providers](#-ai-providers)
- [� RAG & Search](#-rag--search)
- [👥 User Management](#-user-management)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🚀 Project Overview

**LibreChat** is a cutting-edge, open-source conversational AI platform designed to provide a unified, premium interface for interacting with various Large Language Models (LLMs). It brings together the power of OpenAI, Anthropic, Google, and local models into a single, cohesive experience that rivals commercial alternatives like ChatGPT Plus.

Whether for personal use, enterprise deployment, or research, LibreChat offers a robust, scalable, and customizable solution with advanced features like Retrieval Augmented Generation (RAG), multi-modal support, and granular permission systems.

---

## ✨ Key Features

### � **Multi-Model Support**
- **OpenAI**: Full support for GPT-4o, GPT-4 Turbo, DALL-E 3, and legacy models.
- **Anthropic**: Seamless integration with Claude 3.5 Sonnet, Opus, and Haiku.
- **Google**: Native support for Gemini Pro and PaLM 2.
- **Local Models**: Connect to Ollama, LocalAI, and other OpenAI-compatible endpoints.
- **Custom Endpoints**: Flexible configuration for any API adhering to standard protocols.

### 🎨 **Premium User Experience**
- **Modern UI**: A sleek, responsive interface inspired by the best in class.
- **Dark/Light Modes**: Fully customizable themes to suit your preference.
- **Multi-Language**: Internationalization support for global accessibility.
- **Mobile Ready**: Optimized for seamless use on smartphones and tablets.

### 🛠️ **Advanced Capabilities**
- **RAG (Retrieval Augmented Generation)**: Chat with your documents (PDF, TXT, etc.) using built-in vector search.
- **Plugins System**: Extensible architecture for web search, code execution, and more.
- **Conversation Management**: Fork, edit, and search through your chat history.
- **Multi-User System**: Secure authentication, role-based access control (RBAC), and balance tracking.

---

## 🏗️ Architecture

LibreChat is built on a modern, scalable technology stack:

- **Frontend**: React.js with a responsive design system.
- **Backend**: Node.js / Express API.
- **Database**: MongoDB (NoSQL) for flexible data storage.
- **Vector DB**: pgvector (PostgreSQL) for efficient RAG operations.
- **Search**: MeiliSearch for fast, typo-tolerant conversation search.
- **Caching**: Redis for high-performance session and data caching.

---

## 🛠️ Prerequisites

Before you begin, ensure your environment meets the following requirements:

- **Docker**: Latest version (for containerized deployment).
- **Node.js**: v18.x or v20.x (for manual installation).
- **Git**: For cloning the repository.
- **API Keys**: Valid keys for the AI providers you intend to use (OpenAI, Anthropic, etc.).

---

## � Installation & Deployment

### Docker Compose (Recommended)

The easiest way to get started is using Docker Compose. This sets up the API, Database, Vector DB, and Search services automatically.

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/jmiller558/Several_LibreChat.git
    cd Several_LibreChat
    ```

2.  **Configure Environment**
    ```bash
    cp .env.example .env
    # Edit .env to add your API keys and secrets
    nano .env
    ```

3.  **Start Services**
    ```bash
    docker compose up -d
    ```

    Access the application at `http://localhost:3080`.

### Manual Installation

For development or specific hosting requirements:

1.  **Install Dependencies**
    ```bash
    npm ci
    ```

2.  **Build the Project**
    ```bash
    npm run frontend
    ```

3.  **Start the Backend**
    ```bash
    npm run backend
    ```

---

## ⚙️ Configuration

LibreChat uses a `librechat.yaml` file for advanced configuration. This allows you to define custom endpoints, model lists, and interface settings without modifying the code.

**Example `librechat.yaml`:**

```yaml
version: 1.2.1
cache: true

endpoints:
  custom:
    - name: "Ollama"
      baseURL: "http://host.docker.internal:11434/v1"
      models:
        default: ["llama3", "mistral"]
```

See `librechat.example.yaml` for a full template.

---

## 🤖 AI Providers

Configure your AI providers in the `.env` file:

- **OpenAI**: `OPENAI_API_KEY=sk-...`
- **Anthropic**: `ANTHROPIC_API_KEY=sk-ant-...`
- **Google**: `GOOGLE_API_KEY=AIza...`

For detailed setup guides for each provider, refer to the [Official Documentation](https://docs.librechat.ai).

---

## 🔍 RAG & Search

LibreChat includes a powerful RAG system powered by a Python-based API and pgvector.

- **Upload Files**: Drag and drop PDFs, text files, or code.
- **Contextual Chat**: The system indexes your files and retrieves relevant context for the AI.
- **Conversation Search**: MeiliSearch indexes your chat history for instant retrieval.

Ensure the `rag_api` and `vectordb` services are running in your Docker setup to enable these features.

---

## � User Management

LibreChat includes a comprehensive admin and user management system.

- **Create Admin**: The first user registered is usually the admin (configurable).
- **Scripts**: Use the included scripts in `config/` for management.
    ```bash
    # Create a user manually
    npm run create-user

    # Reset a password
    npm run reset-password
    ```

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1.  Fork the repository.
2.  Create a feature branch (`git checkout -b feature/amazing-feature`).
3.  Commit your changes.
4.  Push to the branch.
5.  Open a Pull Request.

Please ensure your code follows the project's linting and formatting standards.

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>Built with ❤️ by the LibreChat Community</strong>
</p>
