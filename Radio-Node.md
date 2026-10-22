# radio_node

> **Current state: this node is a stub.** It builds and runs, but it contains
> no radio logic at all.

Related page: [interfaces](Interfaces).

---

## What it is today

`radio_node.py` is a copy of `conversation_node.py` with only the class name,
the docstring and the node name changed. It instantiates the LLM handler and
advertises the same three services under its own namespace:

```
/radio_node/set_llm_settings
/radio_node/llm_response
/radio_node/clear_llm_history
```

Those are a second copy of the conversation surface, not radio control. The
entry point exists, so `ros2 run speech_utilities2 radio_node` starts it.

The first step in writing the real node is deleting the copied LLM code.
Doing so also means the node inherits none of the conversation side's
behaviour or its defects.

## Intended design

Two pieces, with an HTTP boundary between them. The boundary is worth
keeping: it decouples the media pipeline from ROS, so a stall or a crash in
the media code cannot take the node down with it.

**A media backend** owns the audio: a continuous MP3 stream on one endpoint,
with silence filler when the queue is empty, uploads accepting either a file
or a YouTube URL or search term, and skip and clear operations over a queue.
It is a FastAPI service.

**The ROS node** is a thin HTTP client in front of it. The master service
makes sure the backend is reachable, works out the host's address on the
local network, and asks the robot to play the resulting stream URL. The other
services are each a single HTTP request.

Where the backend runs is a decision to make early. Running it as a separate
container, which matches the deployment the module is heading towards, means
the node does no process management at all and simply reports when the
backend is unreachable. Running it in-process on a background thread is the
smaller step if the node has to work standalone first.

## What already exists

The robot side needs no new work. `naoqi_speech_node` already provides:

| Service | Type | Use |
| --- | --- | --- |
| `play_web_stream` | `naoqi_utilities_msgs/srv/PlayWebStream` | Attach the robot to the stream URL |
| `stop_all_sounds` | `std_srvs/srv/Trigger` | Stop playback |
| `set_volume`, `get_volume` | `naoqi_utilities_msgs/srv/SetVolume`, `GetVolume` | Radio volume |

## Services to define

Three of the five have empty requests returning success and a message, which
is exactly `std_srvs/srv/Trigger`. Only two need new definitions.

| Service | New type needed |
| --- | --- |
| `~/radio_service`, `~/radio_next`, `~/radio_delete` | No, use `Trigger` |
| `~/radio_play_youtube` | Yes: query or URL in, success and message out |
| `~/radio_upload_file` | Yes: file path in, success and message out |

Two more are worth adding: a stop, wired to `stop_all_sounds` plus backend
shutdown, and a status query reporting whether the backend is reachable and
what is queued. A status query is the first thing you will want the moment
something misbehaves.

## Pitfalls

Specific mistakes that are easy to make here, and cheap to avoid:

- **Bind address versus connect address.** The all-interfaces address is for
  binding a server. A client connects to loopback or to a real host address.
  Writing the former as a default happens to work on Linux and confuses
  everyone who reads it.
- **Guessing the local address.** Opening a UDP socket toward a public DNS
  server and reading back the chosen source address fails with no default
  route and picks the wrong interface on a robot with both Wi-Fi and
  Ethernet. Make it a parameter with that trick as a fallback.
- **Discarding the result of the robot call.** Firing the playback request
  into a background thread and ignoring what it returns means the start
  service reports success even when the robot never attached to the stream.
- **Sleeping instead of polling.** Waiting a fixed couple of seconds for the
  backend to come up is a race. Poll a health endpoint with a deadline.
- **Writing the port twice.** Build the stream URL in one place from one
  parameter.
- **Unbounded uploads.** Put a size limit on the file upload path.
- **Leaking the backend process.** If the node starts the backend, it must
  terminate it on shutdown, and that cleanup has to run even when the node
  dies from an exception. There is no shutdown hook in `rclpy` equivalent to
  the one in `rospy`, so do it in the entry point's cleanup block.

## Interaction to be aware of

`microphone_node` mutes the robot's **master** output volume before every
transcription and only restores it on the success path. Master volume sits
above the audio player, so any speech-to-text call silences the radio, and a
failure leaves it silenced permanently. See
[microphone_node](Microphone-Node#known-defects).
