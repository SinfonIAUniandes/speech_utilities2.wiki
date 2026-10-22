# conversation_node

The ROS 2 node that turns a language model into three services, speaking as
the robot its persona file describes.

Related pages: [system_prompt](system_prompt.md) for the persona files and
the language policy, [llm_layer](llm_layer.md) for the modules underneath,
[logging](logging.md) for where the log output goes.

---

## Portability

`conversation_node` is robot independent. It imports no vendor message
package, subscribes to no vendor topic and calls no vendor service. It talks
to a language model and to its own three services, nothing else. Running it
on a robot that is not a Pepper requires no code change, only a different
persona file.

Everything robot specific lives in data, not in code:

| Concern | Where it lives | How to change it |
| --- | --- | --- |
| Robot identity | `data/<robot>_info.txt` | Add a file, set `robot_name` |
| Reply language | `data/` file prefix | Set `language` |
| Situation of the day | `context` parameter | Set it at launch or at runtime |
| Data location | `data_dir` parameter | Point it anywhere |

Three things are still written in source, deliberately or otherwise:

- **`MODEL_REGISTRY`** in `logic/llm/llm_handler.py`. Adding a model means
  editing Python. It belongs in a configuration file; see
  [Known gaps](#known-gaps).
- **Language tables** in `logic/llm/prompt_library.py`: the file prefixes,
  the directives and the fallback sentences. Adding a language means editing
  three dictionaries. This is reasonable for two languages and would not be
  for ten.
- **The package name** in `conversation_node.py`, used to locate the
  installed `data` directory. The `data_dir` parameter overrides it.

For contrast, the microphone node is tightly bound to NAOqi: six references
to vendor message packages and hard-coded service names such as
`/naoqi_speech_node/set_volume`. That is tracked separately and is not a
property of the conversation side.

---

## Quick start

```bash
# Build and source
cd ~/ros2_ws
colcon build --packages-select speech_utilities2 --symlink-install
source install/setup.bash

# Run with the defaults: Nova, Spanish, local Ollama
ros2 run speech_utilities2 conversation_node
```

Ask it something:

```bash
ros2 service call /conversation_node/llm_response \
  speech_msgs2/srv/LLMResponse "{prompt: 'hola, quien eres'}"
```

Run a different robot in English:

```bash
ros2 run speech_utilities2 conversation_node --ros-args \
  -p robot_name:=orion -p language:=en
```

Use `--symlink-install` while editing persona text. Without it the `data`
directory is copied at build time and edits do nothing until you rebuild.

---

## Architecture

```
conversation_node            ROS adapter: parameters, three services
  |
  +-- prompt_library         data/*.txt  ->  system prompt     (no ROS)
  +-- log_bridge             logging     ->  /rosout
  +-- LLMHandler                                                (no ROS)
        +-- LLMSettings      model, temperature, token limit
        +-- LLMMemory        system prompt + conversation turns
        +-- provider client  Azure | OpenAI | Ollama
```

The node holds no conversation state of its own. Everything under `logic/`
is importable without ROS, which is why the node resolves file paths and
passes them in rather than letting a library locate its own files.

---

## Parameters

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `robot_name` | string | `nova` | Selects the persona file |
| `language` | string | `es` | Persona language and reply language |
| `context` | string | empty | Situational text appended to the persona |
| `data_dir` | string | empty | Overrides the installed `data` directory |
| `model_name` | string | `gemma3:1b` | Key into `MODEL_REGISTRY` |
| `temperature` | double | `0.7` | Sampling temperature; `0.0` is valid |
| `max_tokens` | integer | `256` | Upper bound on the answer |

Put identity in the persona file and anything that changes between events in
`context`. The persona says what the robot *is*. `context` says what is
happening today, for example "right now you are at a demo and cannot walk".
That keeps the persona file stable across events.

Example parameter file:

```yaml
conversation_node:
  ros__parameters:
    robot_name: nova
    language: es
    model_name: gemma3:1b
    temperature: 0.7
    max_tokens: 256
    context: "Hoy estás en una demo en el laboratorio Colivri."
```

```bash
ros2 run speech_utilities2 conversation_node --ros-args --params-file config/conversation.yaml
```

---

## Services

### `~/llm_response` (`speech_msgs2/srv/LLMResponse`)

Send a prompt, receive the answer.

```
string prompt
---
string answer
```

```bash
ros2 service call /conversation_node/llm_response \
  speech_msgs2/srv/LLMResponse "{prompt: 'cuentame un chiste corto'}"
```

The answer is appended to the conversation, so the next prompt has context.
If the model fails or returns nothing, the configured fallback sentence comes
back instead and the failed turn is dropped from the history. This service
has no success field, so a failure cannot be distinguished from an answer by
the caller. See [Known gaps](#known-gaps).

### `~/set_llm_settings` (`speech_msgs2/srv/SetLLMSettings`)

Change the model and its sampling settings.

```
string model_provider
string model_name
float32 temperature
int16 max_tokens
string context
---
bool success
string message
```

```bash
ros2 service call /conversation_node/set_llm_settings \
  speech_msgs2/srv/SetLLMSettings \
  "{model_name: 'gpt-4o', model_provider: '-azure', temperature: 0.3, max_tokens: 400, context: ''}"
```

Notes:

- `model_provider` is a **suffix appended to `model_name`**, not a separate
  field. `gpt-4o` plus `-azure` forms the registry key `gpt-4o-azure`. Leave
  it empty for keys that already carry their provider, such as `gemma3:1b`.
- An **empty `context` means "leave unchanged"**. It does not clear the
  persona. A non-empty value replaces the whole system prompt and resets the
  conversation.
- An unknown model is rejected with `success: false` and a message listing
  the valid keys. The previous settings and client stay in use, so the node
  keeps working.

### `~/clear_llm_history` (`std_srvs/srv/Trigger`)

Forget the conversation, keeping the system prompt.

```bash
ros2 service call /conversation_node/clear_llm_history std_srvs/srv/Trigger
```

---

## Changing things at runtime

`robot_name`, `language` and `context` are live. Setting any of them
re-renders the system prompt and clears the conversation.

```bash
ros2 param set /conversation_node language en
ros2 param set /conversation_node robot_name orion
ros2 param set /conversation_node context "Estás en la Feria de Ciencias."
```

The history is cleared on purpose. Old turns in the previous language keep
pulling the model back to it, which is the behaviour described in
[Language policy](system_prompt.md#language-policy).

A combination with no persona file is rejected and the node carries on
unchanged:

```
[ERROR] Rejected parameter change: No persona for robot 'c3po' in language
'en' (looked for .../english_c3po_info.txt). Available: nova (en), nova (es),
opera (en), opera (es), orion (en), orion (es)
```

---

## Troubleshooting

**The answer is empty.** It no longer reaches the caller as an empty string;
the fallback sentence is returned and a warning is logged. The usual cause is
a model too small for the prompt. Check that the persona and the question are
in the same language, and prefer `gemma3:1b` over `gemma3:270m`.

**Answers are cut off.** `max_tokens` is an upper bound on the generated
answer and it is enforced. Raise it.

**The robot replies in the wrong language.** Check the `language` parameter.
The robot answers in its configured language by design; see
[Language policy](system_prompt.md#language-policy).

**Persona edits do nothing.** The `data` directory is copied at build time.
Rebuild, or build with `--symlink-install`.

**The node will not start.** It exits with status 1 and one fatal line. A
missing persona names the ones that exist; an unknown model names the valid
registry keys.

**Ollama is unreachable from Docker.** `localhost` inside a bridge-network
container is not the host. Set `OLLAMA_BASE_URL` to the host address, or run
the container with host networking.

---

## Known gaps

Honest list of what is not done on this side.

- **`LLMResponse` has no success field.** A failure is reported in band as
  the fallback sentence, so a caller cannot tell it apart from an answer.
  Fixing this means adding `bool success` and `string message` to the service
  and updating the proxy in `task_utilities2` in the same change.
- **The model call has no timeout.** A provider that stops responding blocks
  the node, and the node uses the default single-threaded executor, so the
  other two services are blocked with it.
- **Conversation history is unbounded.** Nothing trims it. A long session
  eventually exceeds the model's context window.
- **`MODEL_REGISTRY` lives in Python** and reads environment variables at
  import time, so a rotated credential needs a restart.
- **No unit tests.** The modules under `logic/` are pure and were written to
  be testable, but no tests exist yet.
