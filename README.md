<div align="center">

<img src="images/banner.svg" alt="Voice Recognition and User Detection" width="100%">

# Voice Recognition and User Detection

**A small desktop app that records voices, saves them by name, and guesses who is speaking.**

[![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![GUI: Tkinter](https://img.shields.io/badge/GUI-Tkinter-4B8BBE?style=flat-square)](https://docs.python.org/3/library/tkinter.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[Features](#-features) · [How it works](#-how-it-works) · [Getting started](#-getting-started) · [Usage](#-usage) · [Limitations](#-limitations)

</div>

---

## 📖 About

This project was built in 2023 for an undergraduate Digital Signal Processing course. It covers the basic steps of a speaker recognition system in one short Python file: recording, feature extraction, storage, matching and a graphical interface.

It is a learning prototype. See [Limitations](#-limitations) before using it for anything else.

<div align="center">
<img src="images/app-window.png" alt="The app window: a name field and buttons to add a user, start recognition and calculate accuracy" width="420">
</div>

## ✨ Features

- 🎙️ **Add a user** by typing a name and recording a 5-second voice sample
- 🔎 **Recognize a speaker** from a new 5-second recording
- 📈 **Plot the accuracy check** after each run
- 💾 **Local storage** as ordinary WAV files. Nothing leaves your computer

## 🧠 How it works

```mermaid
flowchart LR
    A["Microphone<br/>5 s at 44.1 kHz"] --> B["Features<br/>mean and standard deviation"]
    B --> D["Cosine distance"]
    C[("Saved recordings<br/>DataSets/1")] --> D
    D --> E["Closest user"]
```

1. **Record.** `sounddevice` captures one channel of audio. New users are saved as `DataSets/1/<name>.wav`.
2. **Extract features.** Each recording is reduced to two numbers: the mean and the standard deviation of its samples.
3. **Match.** The app compares the new recording with every saved one, and picks the user with the smallest cosine distance.

## 🚀 Getting started

You need Python 3, a microphone, and Tkinter. On Windows and macOS, the installer from python.org includes Tkinter.

<details open>
<summary><b>🐧 Linux</b></summary>

Install Tkinter and the PortAudio library that `sounddevice` uses. On Fedora:

```sh
sudo dnf install python3-tkinter portaudio
```

On Debian or Ubuntu:

```sh
sudo apt install python3-venv python3-tk libportaudio2
```

Then download and start the app:

```sh
git clone https://github.com/rezas44/voice-recognition-and-user-detection.git
cd voice-recognition-and-user-detection
python3 -m venv .venv
.venv/bin/pip install numpy scipy sounddevice matplotlib
mkdir -p DataSets/1
.venv/bin/python Final_with_gui.py
```

</details>

<details>
<summary><b>🪟 Windows (PowerShell)</b></summary>

```powershell
git clone https://github.com/rezas44/voice-recognition-and-user-detection.git
cd voice-recognition-and-user-detection
py -m venv .venv
.venv\Scripts\pip install numpy scipy sounddevice matplotlib
mkdir DataSets\1
.venv\Scripts\python Final_with_gui.py
```

</details>

> [!IMPORTANT]
> Create the `DataSets/1` folder with exactly this spelling. The app doesn't create it, and can't save recordings without it.

## 🎛️ Usage

1. Type a name and click **Add User**. Speak for 5 seconds. Repeat for each person.
2. Click **Start Recognition** and speak for 5 seconds. The closest match appears at the top of the window.
3. Click **Calculate Accuracy** to run the self-check and see its graph.

The window doesn't respond while it records. To remove a user, delete their file from `DataSets/1`.

Voice recordings are personal data, so ask people before recording them. `.gitignore` keeps the `DataSets` folder out of Git.

## ⚠️ Limitations

- **It can't tell voices apart reliably.** The mean and standard deviation say almost nothing about pitch or tone, which is what makes a voice recognizable.
- **The accuracy figure isn't a real test.** It compares the saved recordings with themselves, so it shows about 100% whatever the app's real accuracy is.
- **It always names someone.** There is no "unknown speaker" result.

Don't use it for security or access control.

## 🗺️ Possible improvements

These aren't planned, but they'd be good next steps for anyone learning from the code:

- Use MFCCs or speaker embeddings as features
- Measure accuracy on recordings kept apart from the saved ones
- Remove silence before extracting features
- Reject speakers who don't match anyone well enough

## 📁 Project structure

```text
.
├── Final_with_gui.py   The whole application
├── images/             Banner, screenshots and icons
├── LICENSE
└── README.md
```

## 📜 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Shamim Reza** · [@rezas44](https://github.com/rezas44)
