# speech_agent_node

The ROS 2 node that answers one spoken turn per service call. Each turn is
routed to a response profile, composed from prompt pieces kept in Langfuse,
and answered with the person's short and long term memory.

---

## Portability

`speech_agent_node` is robot independent. It imports no vendor message
package, subscribes to no topic and calls no other node's service. It talks
to an OpenAI-compatible endpoint (Ollama), optionally to Langfuse, to two
SQLite files, and to its own two services. Running it on a robot that is not
a Pepper requires no code change.

Everything robot or event specific lives in data, not in code:

| Concern | Where it lives | How to change it |
| --- | --- | --- |
| Robot identity | `sinfonia/persona` prompt in Langfuse | Edit it in the Langfuse UI |
| Robot name | `SINFONIA_ROBOT` (fills `{{robot}}`) | Set it in `.env` |
| Situation of the day | `sinfonia/evento/<slug>` prompt | Create it, set the `evento` parameter |
| How the robot answers | `speech/response-base` and `speech/perfil/*` | Edit or add them in Langfuse |
| What gets remembered | `speech/memoria/*` prompts | Edit them in Langfuse |
| Model | `SPEECH_MODEL`, or `~/set_settings` | Set it at launch or at runtime |
| Memory location | `SPEECH_DATA_DIR` | Point it anywhere |

Langfuse is the source of truth, but the node never depends on it being up.
Without `LANGFUSE_PUBLIC_KEY`, or when Langfuse does not answer, every piece
comes from `logic/speech_agent/prompts_snapshot.json`, which ships with the
package.

A few things are still written in source:

- **Memory rules** in `logic/speech_agent/memory.py`: the sensitive data
  regex (`SENSIBLE`), the 2 KB cap on `perfil.md` and the Spanish section
  headings of the file (`Hechos`, `Preferencias`, `Conversaciones`).
- **Analyzer schema** in `logic/speech_agent/router.py`: the `area` values
  (`speech`, `navigation`, `manipulation`, `perception`, `task`) and the two
  languages (`es`, `en`). Adding an area or a language means editing the
  `Analisis` model.
- **Routing rules**: the `general` profile is the fallback and `accion` is
  forced when the request belongs to another area. Both names are referenced
  in Python, so those two pieces must exist under those ids.

---

## Quick start

```bash
# Ollama on the host (see ollama/docker-compose.yml)
docker compose -f ollama/docker-compose.yml up -d
docker compose -f ollama/docker-compose.yml exec ollama ollama pull llama3.2:3b

# Build and source
cd ~/ros2_ws
colcon build --packages-select speech_msgs2 speech_utilities2 --symlink-install
source install/setup.bash

# Run with the defaults: llama3.2:3b, extractor memory, snapshot prompts
ros2 run speech_utilities2 speech_agent_node
```

Ask it something:

```bash
ros2 service call /speech/agent_node/response \
  speech_msgs2/srv/DeepAgentResponse \
  "{prompt: 'hola, me llamo Ana y me encanta el café', user_id: ana, thread_id: s1}"
```

The startup log tells you where the prompts came from and what is running:

```
[INFO] prompts desde snapshot: sinfonia/evento/ejemplo@v1, sinfonia/persona@v4, ...
[INFO] modelo=llama3.2:3b en http://localhost:11434/v1, evento=None, memoria=extractor
[INFO] Servicios '~/response' y '~/set_settings' listos.
```

Build with `--symlink-install`. The node loads `.env` from the package root
by resolving its own path through `build/` back to `src/`; without the
symlink it finds no `.env` and silently runs on the defaults.

---

## Architecture

```
speech_agent_node            ROS adapter: one parameter, two services
  |
  +-- router                 one turn: analyze -> answer -> remember  (no ROS)
  |     +-- analyze()        small LLM call -> profile for this turn
  |     +-- agent_for()      LangChain agent per composed prompt, LRU of 16
  |     +-- _guardar()       background thread that updates perfil.md
  +-- prompts                Langfuse | snapshot  ->  system prompt   (no ROS)
  +-- memory                 checkpointer + store in SQLite           (no ROS)
  +-- llm                    ChatOpenAI client against Ollama         (no ROS)
```

Everything under `logic/speech_agent/` is importable and testable without
ROS. The node only translates service requests into `router.responder()` and
`router.configurar()` calls and the `evento` parameter into
`prompts.set_evento()`.

### One turn

1. **Validate** `user_id`. Anything outside `[A-Za-z0-9_-]{1,64}` fails the
   turn before any model call.
2. **Analyze.** A small structured call (`speech/analyzer`, temperature 0,
   2 s timeout, no retries) returns intent, language, entities, area,
   profile and confidence. It never raises: on any error the turn falls back
   to the previous profile, or to `general`.
3. **Route.** The analyzer's choice is adjusted by two rules:
   - If `area` is not `speech`, the profile becomes `accion` ("regla"),
     unless the chosen profile is not sticky (`delicado` is never overridden).
   - If confidence is below `SPEECH_ROUTER_STICKY` (0.6) and both profiles
     are sticky, the previous turn's profile is kept ("sticky").
4. **Compose** the system prompt from persona, event, response base and
   profile, and fetch (or build) the agent for that exact combination.
5. **Answer** with the thread's history and the person's `perfil.md`
   injected into the system prompt.
6. **Remember** in a background thread. The caller gets the answer without
   waiting for the memory update.

### Composed prompt

```
<sinfonia/persona with {{robot}} filled in>

## Evento actual
<sinfonia/evento/<slug>>                 only if evento is set and exists

## Cómo respondes
<speech/response-base>

## Perfil de este turno: <id>
<speech/perfil/<id>>

<speech/memoria/contexto>                 only if perfil.md is not empty
<perfil.md>
```

Every composition has a fingerprint (`huella`) such as
`persona@v4+evento/ejemplo@v1+response-base@v1+perfil/general@v1`. It is
logged on every turn and is the cache key for compiled agents, so editing a
piece in Langfuse produces a new agent on the next refresh, never a stale one.

### Profiles in the snapshot

| Profile | When | Sticky |
| --- | --- | --- |
| `general` | Small talk, greetings, questions about the robot. Default | yes |
| `informativo` | Factual question about the event, place, agenda or university | yes |
| `accion` | Physical request or one for another area (move, bring, look) | yes |
| `delicado` | Sadness, health, emergency, harassment, needs a human | no |

A profile is a Langfuse prompt `speech/perfil/<id>` whose config carries
`cuando` (required), up to five `ejemplos` and `sticky`. The analyzer sees
the whole catalog, so adding a profile needs no code change.

---

## Parameters

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `evento` | string | `$SINFONIA_EVENTO` or empty | Slug of the active event, `sinfonia/evento/<slug>` |

`evento` is live:

```bash
ros2 param set /speech/agent_node evento feria-ciencias
ros2 param set /speech/agent_node evento ""      # no event
```

Unlike `conversation_node`, changing the event does **not** clear any
history. The next turn simply composes a new prompt and gets a new agent;
conversations continue in their threads.

Everything else is configured through the environment, read once at import
time from `speech_utilities2/.env`:

| Variable | Default | Meaning |
| --- | --- | --- |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama, with or without `/v1` |
| `SPEECH_MODEL` | `llama3.2:3b` | Model for every role (analyzer, answer, memory) |
| `SPEECH_MEMORIA` | `extractor` | Who writes `perfil.md`: `extractor` or `agente` |
| `SPEECH_HISTORIA` | `20` | Messages of the thread the model sees |
| `SPEECH_DATA_DIR` | `~/.local/share/speech_agent` | Where the two SQLite files live |
| `SINFONIA_ROBOT` | `Pepper` | Fills `{{robot}}` in the persona |
| `SINFONIA_EVENTO` | empty | Initial value of the `evento` parameter |
| `SPEECH_PROMPT_LABEL` | `production` | Langfuse label to fetch |
| `SPEECH_PROMPTS_TTL` | `60` | Seconds between prompt refreshes |
| `SPEECH_ROUTER_TIMEOUT` | `2.0` | Analyzer timeout in seconds |
| `SPEECH_ROUTER_STICKY` | `0.6` | Confidence below which a sticky profile is kept |
| `SPEECH_PERFIL_FORCE` | empty | Skip the analyzer, always use this profile |
| `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_BASE_URL` | empty | Prompts and traces; without them, snapshot and no traces |

Example `.env`:

```bash
OLLAMA_BASE_URL=http://localhost:11434
SPEECH_MODEL=qwen3:4b-instruct-2507-q4_K_M
SPEECH_MEMORIA=agente
SPEECH_DATA_DIR=/home/devuser/sinfonia/.speech_data
SINFONIA_ROBOT=Pepper
SINFONIA_EVENTO=ejemplo
```

---

## Services

### `~/response` (`speech_msgs2/srv/DeepAgentResponse`)

Run one turn: send what the person said, receive what the robot says.

```
string prompt
string user_id     # "" -> "anonimo" (no long-term memory)
string thread_id   # "" -> user_id; one per conversation session
---
bool success
string answer
string perfil      # profile chosen by the router
string message     # error if success=false
```

```bash
ros2 service call /speech/agent_node/response \
  speech_msgs2/srv/DeepAgentResponse \
  "{prompt: '¿a qué hora es la charla de robótica?', user_id: ana, thread_id: s1}"
```

Notes:

- **`user_id` is the person, `thread_id` is the session.** Long-term memory
  follows the person across sessions; history follows the session. A new
  `thread_id` for the same `user_id` starts with an empty history but the
  robot still knows what is in `perfil.md`. The caller decides when a session
  starts, for example `f"{user_id}-{start_iso}"`.
- **Empty `user_id` is anonymous.** Nothing is written to long-term memory,
  and each anonymous thread gets its own namespace so two strangers never
  share one.
- **Failures are reported.** Any exception in the turn returns
  `success: false` with `"<ExceptionType>: <message>"` in `message`. A caller
  can tell a failure from an answer, which `conversation_node`'s
  `LLMResponse` cannot.
- **Turns are serialized.** The service has its own mutually exclusive
  callback group on a multi-threaded executor, so a slow model blocks other
  turns but not `~/set_settings` or parameter changes.

### `~/set_settings` (`speech_msgs2/srv/SetDeepAgentResponse`)

Change the model and the answer length at runtime.

```
string model_name  # "" -> unchanged
int16 max_tokens   # 0 -> unchanged
---
bool success
string message
```

```bash
ros2 service call /speech/agent_node/set_settings \
  speech_msgs2/srv/SetDeepAgentResponse "{max_tokens: 80}"

ros2 service call /speech/agent_node/set_settings \
  speech_msgs2/srv/SetDeepAgentResponse "{model_name: 'qwen3:4b-instruct-2507-q4_K_M'}"
```

Notes:

- `model_name` is an **Ollama model tag**, not a registry key. Whatever
  Ollama has pulled works; there is no list.
- The change applies to every role: analyzer, answer and memory writer.
- Every call drops the cached clients and compiled agents, even one that
  changes nothing. The next turn rebuilds them; histories and `perfil.md`
  are untouched because they live in SQLite.
- `max_tokens` limits the spoken answer only. Without it the model's own
  limit applies.

There is no `clear_history` service. Starting a new `thread_id` is the way
to start fresh.

---

## Memory

| | Short term | Long term |
| --- | --- | --- |
| What | Messages of the thread | `/memories/perfil.md`, one per person |
| Keyed by | `thread_id` | `user_id` |
| Stored in | `checkpoints.sqlite` (LangGraph checkpointer) | `store.sqlite` (LangGraph store) |
| What the model sees | Last `SPEECH_HISTORIA` messages | The whole file, in the system prompt |

Both files live in `SPEECH_DATA_DIR`. In Docker it must be a mounted volume,
otherwise all memory is lost when the container is recreated.

`perfil.md` in `extractor` mode looks like this:

```markdown
# ana
nombre: Ana
idioma: es
## Hechos
- estudia ingeniería
## Preferencias
- le gusta el té
## Conversaciones
- 2026-11-08: Ana; le gusta el café
```

`SPEECH_MEMORIA` picks who writes it:

| Mode | How it writes | Minimum model |
| --- | --- | --- |
| `extractor` (default) | `remember()` asks for structured facts (`speech/memoria/extractor`) and merges them into fixed sections | `llama3.2:3b` |
| `agente` | A separate small agent (`speech/memoria/agente`) edits the file with `read_file`, `write_file`, `edit_file`; it can also correct or replace lines | `qwen3:4b-instruct-2507-q4_K_M` |

The memory writer is a separate agent from the one that talks. With a short
prompt and only file tools a 4B model does decide to save; buried under the
persona and the event it almost never does.

Both modes apply the same guards after writing:

- Lines matching the sensitive data regex (health, passwords, IDs, bank
  data, salary, addresses) are dropped.
- The file is capped at 2 KB. `extractor` drops the oldest conversations
  first, then preferences, then facts. `agente` drops the oldest lines.

`memory.forget_user(user_id, store)` deletes a person's file. It is not
exposed as a service yet; see [Known gaps](#known-gaps).

---

## Prompts and Langfuse

Pieces are fetched by tag (`sinfonia-persona`, `sinfonia-evento`,
`speech-sistema`, `speech-perfil`) and label (`production`). Each piece is
validated on load: slugs, length limits, and for profiles a `cuando` and at
most five examples. An invalid piece is skipped with a warning.

Seven pieces are required: `sinfonia/persona`, `speech/analyzer`,
`speech/response-base`, `speech/perfil/general` and the three
`speech/memoria/*`. A required piece missing in Langfuse is taken from the
snapshot; if it is missing there too, the node does not start.

The catalog is refreshed every `SPEECH_PROMPTS_TTL` seconds. A failed
refresh keeps the previous catalog, and a node that started from Langfuse
never falls back to the snapshot mid-run.

```bash
# Seed Langfuse with the initial pieces (never overwrites existing ones)
python3 scripts/seed_langfuse_prompts.py

# Refresh the offline snapshot from Langfuse (writes into the source tree)
python3 -m speech_utilities2.logic.speech_agent.prompts snapshot
```

Regenerate and commit the snapshot before going to an event. It is what the
robot says when the venue has no internet.

With Langfuse keys set, every turn is traced with `thread_id` as the session,
`user_id` as the user, tags `evento:<slug>`, `robot:<name>`,
`memoria:<mode>`, and each generation linked to the prompt version it used.

---

## Logs

Per turn, the node and the library log:

```
[INFO] Prompt recibido (ana): '¿a qué hora es la charla?'
INFO:...router:analyzer perfil=informativo fuente=llm conf=0.92 ms=410 huella=persona@v4+...
[INFO] [informativo llm 0.92] 'La charla de robótica es a las tres en el auditorio.'
INFO:...router:memoria ana (extractor): ok: nada que guardar
```

`fuente` is one of `llm`, `regla`, `sticky`, `forzado` or `fallback`. A
`fallback` with confidence `0.00` means the analyzer failed; the warning just
above it says why.

Lines with `[INFO]` go through the ROS logger. Lines with `INFO:` come from
the `speech_agent` library through Python `logging` and go to stderr only;
see [Known gaps](#known-gaps).

---

## Testing

The library tests need no ROS and no network:

```bash
cd ~/ros2_ws/src/speech_utilities2
python3 -m pytest test/speech_agent -q
```

Live tests against Ollama are opt-in. `pytest` does not read `.env`, so pass
the variables on the command line:

```bash
SPEECH_LIVE=1 SPEECH_MODEL=qwen3:4b-instruct-2507-q4_K_M \
  python3 -m pytest test/speech_agent/test_memory_live.py -q
```

The `agente` live test is skipped with `llama3.2:3b`.

---

## Troubleshooting

**The log shows `llama3.2:3b` but `.env` says otherwise.** The node did not
find `.env`. Build with `--symlink-install`, or export the variables in the
shell before `ros2 run`.

**`success: false` with `ValueError: user_id inválido`.** `user_id` may only
contain letters, digits, `_` and `-`, up to 64 characters. Use an id, not a
display name.

**Every turn says `fuente=fallback`.** The analyzer is failing or timing out.
A cold model often takes longer than 2 s on the first call; raise
`SPEECH_ROUTER_TIMEOUT` or keep the model loaded (`OLLAMA_KEEP_ALIVE` in the
compose file).

**The event has no effect.** The log shows `evento 'x' no existe en el
catálogo`. The slug must match a `sinfonia/evento/<slug>` prompt with the
`production` label, and the catalog refreshes only every 60 s.

**The robot does not remember.** Check the `memoria <user> (...)` line after
the turn. Anonymous users are never saved. In `agente` mode a 3B model
usually does not call the tools; use a 4B instruct model or `extractor`.

**Memory is gone after recreating the container.** `SPEECH_DATA_DIR` is
inside the container. Point it at the mounted workspace.

**Ollama is unreachable from Docker.** The compose file binds Ollama to
`127.0.0.1` on the host, which only works with host networking. With a
bridge network, publish the port on another address and set
`OLLAMA_BASE_URL` to the host's IP.

---

## Known gaps

Honest list of what is not done on this side.

- **Memory writes can race.** The memory update runs in a background thread
  per turn. Two quick turns from the same person run two read-modify-write
  updates of the same `perfil.md`, and the second can overwrite the first.
  For now, leave a few seconds between turns of one person.
- **The answer has no timeout.** Only the analyzer has one. A provider that
  stops responding blocks every following turn, though `~/set_settings` and
  parameters keep working.
- **An unknown event is accepted.** Setting `evento` to a slug that does not
  exist succeeds and only logs an error on the next turn. It should be
  rejected the way `conversation_node` rejects an unknown persona.
- **An unknown model is accepted.** `~/set_settings` always returns
  `success: true`; a tag Ollama does not have fails on the next turn.
- **No forget service.** `forget_user()` exists but no service calls it, so
  a data deletion request needs a Python shell.
- **Library logs miss `/rosout`.** Analyzer, profile and memory lines go to
  stderr through Python `logging`, not through the ROS logger.
- **One model for every role.** The aliases `sinfonia-reasoning`,
  `sinfonia-fast` and `sinfonia-local` all resolve to `SPEECH_MODEL`.
- **Sticky state is unbounded.** The previous profile per `thread_id` is kept
  in a dict that is never trimmed; a long-running node with many sessions
  grows it forever.
- **`SPEECH_MEMORIA` and the environment are read at import time.** Changing
  memory mode, robot name or prompt label needs a restart.
