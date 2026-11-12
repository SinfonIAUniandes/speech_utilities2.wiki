# 🗣️ Speech Utilities 2

Welcome to the **speech module** of the SinfonIA robot stack, built for **ROS 2 Jazzy**.

It gives a robot three things: it **listens**, it **thinks**, and it **talks back in
character**. Audio arrives from the robot's microphones, is transcribed locally, and is
answered by a language model speaking as whichever robot is running it.

---

## 📌 Explore the wiki

Click any card to open that section.

| [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Conversation-Node) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](System-Prompt) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Microphone-Node) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Radio-Node) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Speech-Agent-Node) |
|:--:|:--:|:--:|:--:|:--:|
| **[Conversation Node](Conversation-Node)**<br>Ask the robot something | **[System Prompt](System-Prompt)**<br>Who the robot is, and in which language | **[Microphone Node](Microphone-Node)**<br>Listen, transcribe, record | **[Radio Node](Radio-Node)**<br>Music and streaming | **[Agent Node](Speech-Agent-Node)**<br>Ask the robot something, it answers using its memory |

## 🛠️ Code reference

| [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](LLM-Layer) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Audio-Pipeline) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Interfaces) | [<img src="https://raw.githubusercontent.com/wiki/SinfonIAUniandes/speech_utilities2/images/placeholder.jpg" width="170">](Logging) |
|:--:|:--:|:--:|:--:|
| **[LLM Layer](LLM-Layer)**<br>Client, settings, conversation | **[Audio Pipeline](Audio-Pipeline)**<br>Voice detection, Whisper, WAV | **[Interfaces](Interfaces)**<br>Messages and services | **[Logging](Logging)**<br>Where the output goes |

---

## ⚡ Sixty second start

```bash
cd ~/ros2_ws
colcon build --packages-select speech_utilities2 --symlink-install
source install/setup.bash

ros2 run speech_utilities2 conversation_node
```

In another terminal:

```bash
ros2 service call /conversation_node/llm_response \
  speech_msgs2/srv/LLMResponse "{prompt: 'hola, quien eres'}"
```

The robot answers as **Nova**, in Spanish, using a local Ollama model or a cloud model
through an API call. To run a different robot in English:

```bash
ros2 run speech_utilities2 conversation_node --ros-args \
  -p robot_name:=orion -p language:=en
```

Full setup, including Ollama and the Azure credentials, is in the
[repository README](https://github.com/SinfonIAUniandes/speech_utilities2#readme).

---

## 🧩 How it fits together

```
                  speech_msgs2 (service and message types)
                               |
   /mic  --->  microphone_node  --->  ~/transcription
                 |  Silero VAD
                 |  Whisper
                 v
            conversation_node  --->  answer
                 |  persona from data/
                 |  Ollama | OpenAI | Azure
                 v
            naoqi_speech_node  --->  the robot speaks
```

`conversation_node` and everything under `logic/` are robot independent.
`microphone_node` is currently bound to NAOqi; see its page for what that means in
practice.

---

## 📂 Where things live

| Path | Contents |
| --- | --- |
| `speech_utilities2/` | The three nodes |
| `speech_utilities2/logic/llm/` | Provider client, settings, conversation, prompts |
| `speech_utilities2/logic/audio/` | Voice detection, Whisper, WAV writing |
| `data/` | Robot personas and shared prompt text |