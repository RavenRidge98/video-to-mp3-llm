# 🎙️ mp3-convert: Batch Video-to-Audio Converter

## 🎯 Purpose and Objective
`mp3-convert` is a lightweight, interactive shell script designed to batch convert video files into highly optimized MP3 audio files. The output format (16kHz, 64kbps, Mono) is specifically engineered for maximum efficiency and accuracy when processed by Speech-to-Text AI transcription tools like NotebookLM.

## ⚙️ Core Operations (What It Does)
* **🔍 Smart Detection:** Scans the current working directory for common video formats (`mp4`, `mkv`, `avi`, `mov`, `wmv`, `flv`, `webm`), strictly ignoring case sensitivity.
* **🛡️ Interactive Validation:** Halts execution and demands a manual `(y/n)` confirmation before processing, acting as a fail-safe against accidental CPU load or data modification.
* **🎛️ Audio Optimization:** Leverages `ffmpeg` to strip video components entirely and compress the audio into a 64kbps mono channel at a 16000Hz sample rate.
* **📂 Automated Segregation:** Prompts for a target directory name (defaults to `converted-mp3`) and routes all successful output files there to maintain root directory cleanliness.
* **📄 Audit Logging:** Generates a timestamped `.txt` execution report containing success/failure metrics and automatically moves it into the target output directory.
* **🗑️ Post-Processing Cleanup:** Offers an optional prompt at the end of the operation to move the original video files to the system trash.

## 🛠️ Installation Guide

Follow these specific, actionable steps to deploy the script into your system's executable path and link it to your Zsh shell.

### 1. Place the Script in Local Bin
Ensure your local binary directory exists, create the script file, and paste your bash code inside:
```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/mp3-convert
```
*(Paste the script, then press `Ctrl+O`, `Enter`, and `Ctrl+X` to save and exit)*

### 2. Make It Executable
Grant execution permissions to the file so your system recognizes it as a valid command:
```bash
chmod +x ~/.local/bin/mp3-convert
```

### 3. Link Local Bin to Zsh
Your Zsh shell needs the exact location to find this new command. You must add the directory to your system's `PATH`.

Open your Zsh configuration file:
```bash
nano ~/.zshrc
```

Scroll to the very bottom of the file and add this exact line:
```bash
export PATH="$HOME/.local/bin:$PATH"
```
*(Save and exit using `Ctrl+O`, `Enter`, and `Ctrl+X`)*

Reload the configuration to apply the path changes immediately:
```bash
source ~/.zshrc
```

## 🚀 Usage Instructions
1. Open your terminal.
2. Navigate to the directory containing your target video files.
3. Execute the tool by typing:
```bash
mp3-convert
```
4. Provide your desired target folder name (or press Enter for default `converted-mp3`).
5. Review the pre-flight validation dashboard and press `y` to confirm execution.
6. Retrieve your optimized audio files and the execution report in the target folder.
7. Choose whether to move the original video files to the system trash.
