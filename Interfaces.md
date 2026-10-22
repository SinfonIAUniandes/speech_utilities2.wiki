# Interfaces

The message and service types in `speech_msgs2`, and the ones still to be
defined.

---

## Defined today

| Interface | Shape |
| --- | --- |
| `msg/Transcription` | `string text` |
| `srv/SpeechToText` | `int16 timeout`, `bool autocut`, `string language` to `string transcription` |
| `srv/RecordAudio` | `int32 duration`, `string file_name` to `bool success` |
| `srv/SetTranscriptionMode` | `string language`, `bool state` to `bool success`, `string message` |
| `srv/LLMResponse` | `string prompt` to `string answer` |
| `srv/SetLLMSettings` | provider, model, temperature, max tokens, context to `bool success`, `string message` |

## Borrowed from other packages

Several capabilities are served by types this package does not own, so no new
definition is needed for them.

| Capability | Type | Owner |
| --- | --- | --- |
| Make the robot speak | `srv/Say` | `naoqi_utilities_msgs` |
| Speech with start and finish events | `action/SpeechWithFeedback` | `naoqi_bridge_msgs` |
| Vocabulary and recognition settings | `srv/ConfigureSpeech` | `naoqi_utilities_msgs` |
| Play an audio stream by URL | `srv/PlayWebStream` | `naoqi_utilities_msgs` |
| Play a local sound file | `srv/PlaySound` | `naoqi_utilities_msgs` |
| Stop playback | `srv/Trigger` | `std_srvs` |
| Volume | `srv/SetVolume`, `srv/GetVolume` | `naoqi_utilities_msgs` |
| Raw microphone audio | `msg/AudioBuffer` | `naoqi_bridge_msgs` |
| Sound source direction | `msg/SoundLocated` | `naoqi_bridge_msgs` |

`SoundLocated` is defined but **nothing in the stack publishes it**. The
driver has no sound-localisation converter and none of the NAOqi wrapper
nodes expose one, so using direction information means writing the publisher
first.

## Still to define

| Needed for | Service | New type |
| --- | --- | --- |
| conversation | `~/talk` | No, use `naoqi_utilities_msgs/srv/Say` |
| conversation | `~/streaming_response` | No, reuse `LLMResponse` |
| conversation | `~/q_a` | Yes: tag in, answer out |
| conversation | `~/text_to_audio` | Yes: text path and output folder in |
| microphone | `~/calibrate_audio` | Yes: duration in, threshold out |
| microphone | `~/hot_word_detect` | Yes, or extend `ConfigureSpeech` |
| radio | start, next, delete | No, use `std_srvs/srv/Trigger` |
| radio | play YouTube, upload file | Yes, one string field each |

Give every new definition a `bool success` and a `string message`, so the
problem described below is not repeated.

## Known problems

- **Errors are reported in band.** `SpeechToText` returns failures as the
  literal text `ERROR: ...` in the transcription field, and `LLMResponse`
  returns an error sentence in the answer field. Neither has a success flag,
  so a caller cannot distinguish a failure from a real answer. Downstream
  this means the robot can be asked to speak an error message. Fixing it
  means adding `bool success` and `string message` to both, and updating the
  proxy in `task_utilities2` in the same change.
- **`RecordAudio` has no message field**, so a failure carries no reason.
- **Two fields are sixteen bit.** `SpeechToText.timeout` and
  `SetLLMSettings.max_tokens` cap at 32767. A caller sending more gets a
  serialisation error rather than a clean rejection, and neither limit is
  large enough to be obviously safe. Widen both to `int32`.
- **`Transcription` has no header.** Four nodes in `task_utilities2` subscribe
  to it. Without a timestamp you cannot order transcripts or discard stale
  ones, which the realtime agents need.
- **`model_provider` is a suffix, not a provider.** `SetLLMSettings` appends
  it to `model_name` to form the registry key, so `gpt-4o` plus `-azure`
  gives `gpt-4o-azure`. It works, but a field whose value must begin with a
  hyphen is easy to get wrong. A real provider field would be clearer.
- **An unused dependency.** `speech_msgs2` declares `geometry_msgs` in both
  its CMakeLists and its manifest, and no interface uses a `geometry_msgs`
  type.

## Changing a definition

Adding or widening a field is a breaking change for anything already built
against it. The proxy in reads these types directly, so it
has to be updated in the same change, and both packages must be rebuilt
together. A stale install directory produces type mismatches whose error
messages point nowhere near the real cause.

Batch interface changes into one commit rather than several, so there is a
single coordinated rebuild.
