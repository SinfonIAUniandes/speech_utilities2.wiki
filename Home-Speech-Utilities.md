Welcome. This is the speech module of the SinfonIA robot stack, built for
**ROS 2 Jazzy**.

It gives a robot three things: it listens, it thinks, and it talks back in
character. Audio comes in from the robot's microphones, gets transcribed
locally, and is answered by a language model speaking as whichever robot is
running it.

---

## Start here

| If you want to... | Go to |
| --- | --- |
| Run the LLM node and ask the robot something | [conversation_node](conversation_node) |
| Change what the robot says it is, or which language it speaks | [system_prompt](system_prompt) |
| Capture audio, transcribe, or record a file | [microphone_node](microphone_node) |
| Understand the code under `logic/llm` | [llm_layer](llm_layer) |
| Understand the code under `logic/audio` | [audio_pipeline](audio_pipeline) |
| Work on the radio feature | [radio_node](radio_node) |
| Look up a message or service type | [interfaces](interface) |
| Find out where the log output went | [logging](logging) |

## Sixty second start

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

The robot answers as Nova, in Spanish, using a local Ollama model or a cloud model through an api call. To run a
different robot in English:

```bash
ros2 run speech_utilities2 conversation_node --ros-args \
  -p robot_name:=orion -p language:=en
```

Full setup, including Ollama and the Azure credentials, is in the repository
[README](../README.md).

## How it fits together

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
`microphone_node` is currently bound to NAOqi; see its page for what that
means in practice.

## Where things live

| Path | Contents |
| --- | --- |
| `speech_utilities2/` | The three nodes |
| `speech_utilities2/logic/llm/` | Provider client, settings, conversation, prompts |
| `speech_utilities2/logic/audio/` | Voice detection, Whisper, WAV writing |
| `data/` | Robot personas and shared prompt text, plus the Whisper cache |
| `docs/` | These pages |
