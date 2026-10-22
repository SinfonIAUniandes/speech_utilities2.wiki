# microphone_node

Captures robot audio, detects speech, transcribes on demand, and can stream
continuous transcriptions to a topic.

Related pages: [audio_pipeline](Audio-Pipeline) for the modules it uses,
[interfaces](Interfaces) for the message types.

> This node has known defects that can hang it and leave the robot muted.
> See [Known defects](#known-defects) before relying on it.

---

## Parameters

| Parameter | Type | Default | Meaning |
| --- | --- | --- | --- |
| `audio_topic` | string | `/mic` | Topic carrying raw audio |
| `sample_rate` | integer | `16000` | Assumed sample rate, in hertz |
| `vad_threshold` | double | `0.5` | **Declared and read, then never used.** The real threshold is a literal in the detection module |
| `robot_name` | string | `robot` | Accepted for launch compatibility; nothing reads it |

## Interfaces

**Subscribes**

| Topic | Type |
| --- | --- |
| `audio_topic` | `naoqi_bridge_msgs/msg/AudioBuffer` |

**Publishes**

| Topic | Type |
| --- | --- |
| `~/transcription` | `speech_msgs2/msg/Transcription` |
| `/set_leds` | `naoqi_utilities_msgs/msg/LedParameters` |

**Offers**

| Service | Type |
| --- | --- |
| `~/speech_to_text` | `speech_msgs2/srv/SpeechToText` |
| `~/record_audio` | `speech_msgs2/srv/RecordAudio` |
| `~/set_transcription_mode` | `speech_msgs2/srv/SetTranscriptionMode` |

**Calls**

| Service | Type |
| --- | --- |
| `/naoqi_miscellaneous_node/toggle_blinking` | `std_srvs/srv/SetBool` |
| `/naoqi_speech_node/set_volume` | `naoqi_utilities_msgs/srv/SetVolume` |
| `/naoqi_speech_node/get_volume` | `naoqi_utilities_msgs/srv/GetVolume` |

## Usage

```bash
ros2 run speech_utilities2 microphone_node

# Listen once and get the text back
ros2 service call /microphone_node/speech_to_text \
  speech_msgs2/srv/SpeechToText "{timeout: 15, autocut: true, language: 'es'}"

# Record to a file on the machine running the node
ros2 service call /microphone_node/record_audio \
  speech_msgs2/srv/RecordAudio "{duration: 5, file_name: 'sample'}"

# Stream continuous transcriptions to ~/transcription
ros2 service call /microphone_node/set_transcription_mode \
  speech_msgs2/srv/SetTranscriptionMode "{language: 'es', state: true}"
```

`duration: 0` on `record_audio` means "stop when the person stops talking".
Recordings are written to a hard-coded `/tmp/speech_recordings/`.

## Robot coupling

This node is **not** robot independent, unlike `conversation_node`. It has six
references to NAOqi: three message packages imported, and three service names
written as literals. It also publishes to a fixed `/set_leds` topic and uses
the literal LED group name `FaceLeds`.

On any other robot those targets do not exist. Because the calls are
synchronous with no readiness wait and no timeout, the node does not fail, it
blocks indefinitely on first use.

Making it portable means turning those four graph names into parameters and
adding flags to disable listening feedback and self-muting, so the node
degrades to a no-op where the services are absent.

## Known defects

Ordered by severity. These are real, reproduced defects, not style notes.

- **The listening timeout can never fire, and the node hangs permanently.**
  The wait loop reassigns its start timestamp on the last line of every
  iteration, so elapsed time never exceeds one tick. The loop exits only when
  voice detection reports enough silent frames. If that never happens, from
  background noise or a stalled audio topic, the service never returns. It
  holds the service lock while blocked, so every later request returns a busy
  error forever and the node must be killed.
- **A hang leaves the robot muted.** Before listening, the node reads the
  master output volume and sets it to zero. Every restore call sits after the
  wait loop, and the cleanup block is equally unreachable while blocked. The
  robot is left silent with cyan eyes and blinking disabled. Because master
  volume sits above the audio player, this also silences any music.
- **Errors ride in the transcription field.** A failure returns the literal
  string `ERROR: Service busy` or `ERROR: <exception>`. The proxy in
  `task_utilities2` passes it straight through as if it were speech.
- **`SpeechToText.language` is ignored.** The field is declared, the callback
  never passes it to the transcriber, and the helper's English default always
  wins. Transcription is English-only regardless of what a caller sends.
- **`vad_threshold` does nothing.** It is declared, read into an attribute and
  never used. The real threshold is a literal in the detection module and does
  not even match the declared default.
- **The audio format is assumed, not read.** The incoming message carries the
  true sample frequency and a channel map, and states that its payload is
  interlaced. All three are ignored and the payload is treated as single
  channel. On a multi-microphone head this garbles both the voice detection
  and the saved audio.
- **A background thread spins at full load.** The transcription worker is a
  bare infinite loop with no sleep and no exit condition, so it burns a core
  whenever streaming is off. It is not a daemon, which is why the entry point
  ends in a hard process kill that skips all cleanup.
- **The model swap is unsynchronized.** Changing transcription mode tears down
  the recorder and replaces it while the audio callback may be feeding it and
  the worker thread may be blocked inside it.
- **Magic numbers.** A five second wait for speech to start, thirty silent
  frames to end it, a twenty second cap, a two second padding, and `/tmp` as
  the recording path. The silence cutoff counts messages rather than seconds,
  so it means a different amount of real time on every robot.
