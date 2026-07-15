# AI-Powered Meeting Summarizer

This project was built as a practical final-year mini project during my B.Tech studies. The goal was simple: create a tool that can take an audio recording of a meeting, convert it into text, and generate a short summary of the important points. I used open-source tools like Whisper.cpp for transcription and Ollama for summarization, and wrapped everything in a simple web interface using Gradio.

The idea behind this project is to make meeting review faster and easier, especially when someone does not have time to go through the full recording again.

## Project Overview

The AI-Powered Meeting Summarizer is a small web app that helps users:

- upload an audio file of a meeting,
- convert the speech into text using Whisper.cpp,
- generate a concise summary using a model from Ollama,
- download the full transcript if needed.

This project is useful for students, researchers, and professionals who want a quick way to understand what happened in a meeting without reading the whole transcript.

## Main Features

- Audio-to-text transcription using Whisper.cpp
- Automatic summarization using Ollama models
- Support for different Whisper models such as base, small, medium, and large-V3
- Optional context input to improve the summary quality
- Easy-to-use Gradio interface for uploading files and viewing results
- Downloadable transcript output

## Requirements

Before using this project, make sure you have the following installed:

- Python 3.x
- FFmpeg
- Whisper.cpp
- Ollama server
- Gradio
- Requests

## Before Running the Project

Make sure the Ollama server is running on your machine or on a remote server. You also need to download and run at least one model from Ollama.

Example:

```bash
ollama run llama3.2
```

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/AlexisBalayre/AI-Powered-Meeting-Summarizer
cd AI-Powered-Meeting-Summarizer
```

### Step 2: Run the Setup Script

The repository already includes a setup script that installs most of the required dependencies and builds the necessary components.

```bash
chmod +x run_meeting_summarizer.sh
./run_meeting_summarizer.sh
```

This script will:

- create a Python virtual environment,
- install required Python packages,
- check whether FFmpeg is available,
- build Whisper.cpp,
- download the default Whisper model,
- start the Gradio app.

### Step 3: Open the Application

Once the setup is complete, the app will usually be available at:

```text
http://127.0.0.1:7860
```

Open that URL in your browser to use the tool.

If you prefer to run it manually after setup, you can activate the virtual environment and start the app with:

```bash
source .venv/bin/activate
python main.py
```

## How to Use It

1. Upload an audio file in a supported format such as .wav or .mp3.
2. Add optional context if you want the summary to focus on a specific topic.
3. Choose the Whisper model for transcription.
4. Choose the summarization model from the Ollama server.
5. Wait for the app to generate the summary and transcript.

You will get:

- a summary of the meeting,
- a downloadable transcript file.

## Customization Options

### Changing the Whisper Model

The default model is set to small in the setup script. If you want to use a different one, you can update the WHISPER_MODEL variable in the script.

```bash
WHISPER_MODEL="medium"
```

You can also choose a model from the dropdown inside the Gradio interface if the model files are available.

### Downloading More Whisper Models

If you want to use a different Whisper model, you can download it from the Whisper.cpp models folder.

Example:

```bash
cd whisper.cpp
./models/download-ggml-model.sh base
```

You can also try:

```bash
./models/download-ggml-model.sh large
```

Once the model is downloaded, it will appear in the available options after restarting the app.

### Translation Support

Whisper can also be used to translate speech from one language into English. This is handled through the translation option in the pipeline.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.

## Acknowledgements

I would like to thank the open-source communities behind:

- Whisper.cpp
- Gradio
- Ollama
