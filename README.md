# AI Mental Health Coach Using Agentic AI

## Overview

This repository contains an experimental AI-powered mental health coach built using Ollama for local LLM inference and AutoGen for multi-agent conversations. The coach provides empathetic support, helps users set SMART goals, suggests mindfulness resources, and validates responses for safety and positivity.

**Important Disclaimer:** This tool is for general wellness support and experimentation only. It is **not a substitute for professional mental health care**. If you're experiencing serious mental health issues, please consult a qualified professional or reach out to crisis support services.

## Features

- **Empathetic Conversation Agent**: Engages users with open-ended questions and kind responses.
- **Goal-Setting Agent**: Assists in creating SMART (Specific, Measurable, Achievable, Relevant, Time-bound) goals and stores them persistently.
- **Resource Agent**: Recommends breathing exercises, mindfulness techniques, or motivational quotes based on user input.
- **Validator Agent**: Ensures all responses maintain a positive tone and avoid clinical advice.
- **Persistent Storage**: Uses Google Drive (in Colab) to save user goals in a JSON file.
- **Local LLM**: Runs on Llama 3.2 via Ollama for privacy and offline capability.

The project is implemented in a Jupyter/Colab notebook for easy setup and execution.

## Prerequisites

- Python 3.8+
- Ollama installed locally (for LLM inference)
- Google Colab (optional, for Drive integration) or a local Jupyter environment
- Basic libraries: AutoGen, Ollama

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/SirineMaaroufi/ai-mental-health-coach.git
   cd ai-mental-health-coach
   ```

2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Install Ollama:
   - Follow the instructions at [ollama.com](https://ollama.com) to install Ollama.
   - Pull the model: `ollama pull llama3.2`

4. (Optional) For Colab: Mount Google Drive for persistent goal storage.

## Usage

1. Open `mental_health_coach.ipynb` in Jupyter Notebook or Google Colab.

2. Run the cells step-by-step:
   - Setup environment and start Ollama.
   - Mount Drive (if using Colab).
   - Pull the LLM model.
   - Configure agents and start the group chat.

3. Initiate a conversation with a message like: "Hi, I'm feeling stressed about life. Can you help me?"

Example output from a sample session:
- User: "Hi, I'm feeling stressed about life. Can you help me?"
- Conversation Agent: "I'm sorry to hear you're feeling stressed. Can you share more about what's been on your mind lately?"
- Goal-Setting Agent: Suggests a SMART goal and saves it to `user_goals.json`.
- Resource Agent: Provides a breathing exercise.

## Project Structure

- `mental_health_coach.ipynb`: The main Jupyter notebook with all code and explanations.
- `requirements.txt`: List of Python dependencies.
- `user_goals.json`: (Generated) Stores user goals and timestamps (in Google Drive if using Colab).

## Enhancements and Contributions

This is a basic prototype. Potential improvements:
- Integrate a web UI (e.g., via Gradio or Streamlit) for better accessibility.
- Add more agents, like a progress tracker for goals.
- Incorporate sentiment analysis for tailored responses.
- Expand resource suggestions with variety.

Contributions are welcome! Please fork the repo, create a feature branch, and submit a pull request. Follow standard Python coding conventions.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Built with [Ollama](https://ollama.com) for local AI models.
- Powered by [AutoGen](https://github.com/microsoft/autogen) for multi-agent frameworks.
- Inspired by wellness and AI ethics discussions.

If you have questions or feedback, open an issue on GitHub!
