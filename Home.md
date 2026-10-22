# speech_utilities2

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
| Run the LLM node and ask the robot something | [conversation_node](conversation_node.md) |
| Change what the robot says it is, or which language it speaks | [system_prompt](system_prompt.md) |
| Capture audio, transcribe, or record a file | [microphone_node](microphone_node.md) |
| Understand the code under `logic/llm` | [llm_layer](llm_layer.md) |
| Understand the code under `logic/audio` | [audio_pipeline](audio_pipeline.md) |
| Work on the radio feature | [radio_node](radio_node.md) |
| Look up a message or service type | [interfaces](interfaces.md) |
| Find out where the log output went | [logging](logging.md) |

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

The robot answers as Nova, in Spanish, using a local Ollama model. To run a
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

## Status

| Component | Works | Robot independent | Conforms to lint |
| --- | --- | --- | --- |
| `conversation_node` | Yes | Yes | Yes |
| `logic/llm` | Yes | Yes, no ROS imports | Yes |
| `logic/log_bridge` | Yes | Yes | Yes |
| `logic/audio` | Yes | Mostly | Yes |
| `microphone_node` | With known defects | No, bound to NAOqi | No |
| `radio_node` | No, it is a stub | n/a | No |

Every page ends with a "Known gaps" or "Known defects" section. Those are
deliberate and kept current, so a "no" above always has a written reason
behind it.

## Conventions

- Source, comments and docstrings are in **English**. Text the robot speaks
  stays in the robot's own language.
- Modules under `logic/` never import ROS. The node resolves paths and passes
  them in, which keeps the logic usable and testable without a workspace.
- Secrets are referenced by environment variable **name**, never written in
  source. See [llm_layer](llm_layer.md).
- Style is enforced by the package's own `test_flake8` and `test_pep257`.
