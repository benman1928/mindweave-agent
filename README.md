# mindweave-agent

An end-to-end framework for building RAG-powered LLM agents integrated with dynamic user interfaces and comprehensive testing harnesses.

## Description

Mindweave Agent is a complete framework designed to streamline the development of sophisticated AI agents leveraging Retrieval-Augmented Generation (RAG). It integrates state management, robust networking, dynamic user interfaces (UIs), and comprehensive testing capabilities, allowing developers to construct powerful, context-aware agents that interact fluidly with users and external data sources.

This repository provides the complete architecture necessary to establish complex LLM applications, from core context retrieval and decision making to dynamic frontend interaction and automated verification.

## Features

*   **RAG-Powered Agent Core**: Centralized logic for grounding LLM responses in external knowledge retrieval.
*   **Dynamic UI Integration**: Components for building interactive user interfaces, including forms, state displays, and design features (e.g., high-contrast toggles).
*   **LLM and Context Management**: Dedicated modules for integrating Large Language Models (LLMs), managing user state (`user_manager`), and handling agent decisions (`decisions_log`).
*   **Advanced Networking**: A resilient gateway and router plugin system for orchestrating external resource access and agent flow control.
*   **Testing Harness**: Built-in facilities for worker testing, end-to-end scenario testing, and verifying deployment processes.
*   **Separated Concerns**: Clean architectural structure separating core logic (`src/core`), networking (`src/network`), RAG processes (`src/rag_context_builder`), and input/output mechanics (e.g., API handling).

## Installation and Setup

### Prerequisites

This project requires a modern Node.js environment and familiarity with TypeScript. Specific packages required for environment setup are defined within the workspace dependencies, generally managed via standard package manager commands.

### Setup Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/benman1928/mindweave-agent.git
    cd mindweave-agent
    ```

2.  **Install Dependencies:**
    Install all required dependencies to set up the environment necessary for compilation and running agent functionality.
    ```bash
    npm install
    # or use yarn/pnpm, depending on project configuration
    ```

3.  **Environment Configuration:**
    Based on the file structure, agent functionality often relies on API management. Ensure appropriate API keys and environment variables are configured following the strategies defined in `src/api/api_key_strategy.ts`.

4.  **Running Tests:**
    To verify the framework integrity, execute the defined testing suite, including worker simulations and end-to-end package testing.
    ```bash
    npm run test
    ```

## Project Structure

The repository is structured to ensure clear separation of concerns:

*   **`src/`**: Contains the core application logic, including LLM integration, RAG mechanisms, network communication protocols, UI components, and fundamental utility functions.
*   **`tests/`**: Houses all automated tests, encompassing unit, worker harness, and end-to-end verification scripts ensuring framework reliability.
*   **`github_release_workflow.yaml`**: Defines the automated workflow for releases and deployment.