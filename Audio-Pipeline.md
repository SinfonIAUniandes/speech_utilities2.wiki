# The audio pipeline

`logic/audio` holds the three pieces `microphone_node` delegates to: voice
activity detection, speech to text, and writing a WAV file.

Related page: [microphone_node](Microphone-Node).

---

## `voice_activity_detection.py`

Silero VAD, used to tell speech from silence.

| Name | Purpose |
| --- | --- |
| `detect_speech(audio_buffer, sample_rate, last_speaking_instance)` | Returns 0 when the chunk contains speech, otherwise the previous count plus one |
| `int2float(sound)` | Converts signed 16-bit samples to floats in the range -1 to 1 |
| `SPEECH_CONFIDENCE_THRESHOLD` | `0.57`, the confidence above which a chunk counts as speech |
| `REPO_OR_DIR`, `MODEL_NAME` | The pinned Silero source |

The return value is a count of consecutive silent chunks, not a confidence.
Callers read zero as "someone is speaking right now".

## `speech_2_text.py`

Local Whisper transcription.

| Name | Purpose |
| --- | --- |
| `transcribe(file_path, language='en')` | Transcribe a short WAV file |
| `load_model(model_size='small')` | Load a checkpoint, cached for the process |
| `ENGLISH_MODEL`, `MULTILINGUAL_MODEL` | `base.en` and `base` |

The language argument both selects the checkpoint and is passed to Whisper.
Model size is not configurable: the two constants are the only choices.

## `audio_processing.py`

| Name | Purpose |
| --- | --- |
| `save_recording(buffer, saving_path, file_name, sample_rate)` | Write samples to a WAV file |
| `RECORDINGS_DIR` | `speech_recordings`, inserted into the caller's path |

Note the hidden path change: a `saving_path` of `/tmp/` writes to
`/tmp/speech_recordings/`. The caller does not choose that sub-directory name.

## Known gaps

- **Two modules do heavy work at import time.** Importing the detection module
  downloads and loads a Torch model and sets a global thread count that
  affects Whisper too. Importing the transcription module loads a Whisper
  checkpoint. Either makes the module impossible to import in a test, offline,
  or on a machine without the budget for it.
- **The transcription module locates its own files.** It imports the ROS
  package index and hard-codes this package's name to find the model
  directory, which is why it cannot be imported without a built workspace. The
  caller should pass the directory in, as the conversation side already does.
- **The detection threshold is a literal** while `microphone_node` declares a
  `vad_threshold` parameter that is read and discarded.
- **No chunk size validation.** Silero expects fixed chunk sizes; nothing
  checks that the incoming audio matches, and a mismatch yields a meaningless
  confidence.
