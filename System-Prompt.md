# System prompts

How the robot gets its identity, where the text lives, and why it answers in
one fixed language.

Related pages: [conversation_node](Conversation-Node) for the node that
uses this, [llm_layer](LLM-Layer) for the handler underneath.

---

## Persona files

Plain UTF-8 in the package `data` directory. Spanish is the unprefixed
default and English takes a prefix.

| File | Contents |
| --- | --- |
| `<robot>_info.txt` | Persona in Spanish, e.g. `nova_info.txt` |
| `english_<robot>_info.txt` | The same persona in English |
| `tools_info.txt` | Shared description of the six tools, Spanish |
| `english_tools_info.txt` | The same shared text in English |

A persona may pull in a shared file with a `{placeholder}`. The supplied
personas use `{info_herramientas}`, which resolves to `tools_info`. The language
prefix applies to fragments too, so a Spanish persona receives Spanish tools
text. If a translated fragment is missing, the unprefixed file is used.

`data/` is also the Whisper download directory, which is why
`data/.gitignore` excludes `*.pt`. Keep model weights out of git.

---

## Language policy

**The robot answers in the language it is configured for, always.** Switching
is an explicit parameter change, not something the model decides.

This is not a preference. Small local models drift, following the language of
the persona, of the question, and of the existing conversation, whichever
pulls hardest. Measured on `gemma3:1b` with the Spanish Nova persona asked a
question in English, eight runs each:

| Situation | Answered in the configured language |
| --- | --- |
| No directive, fresh conversation | 4 of 8 |
| No directive, after one Spanish turn | 0 of 8 |
| Directive present, with or without history | 8 of 8 |

So `render_system_prompt` appends a one-line directive, in the target
language, as the last thing the model reads. Instructing the model to mirror
the user's language instead measured 0 of 8, worse than saying nothing.

One language per prompt matters for a second reason. Splicing a Spanish
persona together with an English tools block made `gemma3:270m` return an
empty answer 5 times out of 8. Matching the fragment language fixed it.

To disable the directive, pass `enforce_language=False` to
`render_system_prompt`. Only do that if something downstream handles language
selection itself.

---

## The prompt library


Builds the system prompt. No ROS imports: the caller resolves the directory
and passes it in, so this is usable from a plain script.

```python
from speech_utilities2.logic.llm.prompt_library import render_system_prompt

prompt = render_system_prompt(
    '/path/to/data',
    robot_name='nova',
    language='es',
    extra_context='Hoy estás en una demo.',
)
```

| Function | Returns | Notes |
| --- | --- | --- |
| `render_system_prompt(data_dir, robot_name, language='es', extra_context='', enforce_language=True)` | `str` | Persona, then context, then the language directive |
| `available_personas(data_dir)` | `list[tuple[str, str]]` | `(robot, language)` pairs; fragments excluded |
| `persona_path(data_dir, robot_name, language='es')` | `Path` | Expected path, may not exist |
| `load_fragment(data_dir, name, language='es')` | `str` | Resolves one `{placeholder}` |
| `fallback_answer(language='es')` | `str` | Sentence spoken when the model returns nothing |
| `normalise_language(language)` | `str` | Validates and lowercases a code |

Constants: `DEFAULT_LANGUAGE`, `LANGUAGE_PREFIXES`, `FRAGMENT_FILES`,
`LANGUAGE_DIRECTIVES`, `FALLBACK_ANSWERS`.

Raises `PromptError` rather than returning an empty prompt. An empty system
prompt leaves the model with no idea which robot it is and is hard to notice
at runtime, so it fails loudly instead.

## Add a robot

1. Write `data/<robot>_info.txt` and `data/english_<robot>_info.txt`.
2. Use `{info_herramientas}` wherever the tools description belongs.
3. Rebuild, or use `--symlink-install`.
4. `ros2 param set /conversation_node robot_name <robot>`

## Add a language

In `logic/llm/prompt_library.py`, add an entry to each of
`LANGUAGE_PREFIXES`, `LANGUAGE_DIRECTIVES` and `FALLBACK_ANSWERS`. Then add
the persona files with the new prefix. The tools fragment can come later,
since a missing translation falls back to the unprefixed file.

