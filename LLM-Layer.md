# The LLM layer

`logic/llm` holds everything the node delegates to: the provider client, the
settings and the conversation. None of it imports ROS, so it can be used from
a plain script.

Related pages: [conversation_node](Conversation-Node),
[system_prompt](System-Prompt).

---


Owns the provider client and the conversation.

```python
from speech_utilities2.logic.llm.llm_handler import LLMHandler, LLMError

handler = LLMHandler({
    'model_name': 'gemma3:1b',
    'temperature': 0.7,
    'max_tokens': 256,
    'context': prompt,
    'fallback_answer': 'Lo siento, no pude responder.',
})
answer = handler.get_response('hola')
handler.update_settings({'temperature': 0.2})
handler.clear_history()
```

| Member | Purpose |
| --- | --- |
| `get_response(prompt)` | Ask the model. Drops the turn if the call fails or returns nothing |
| `update_settings(dict)` | Apply settings and rebuild the client; restores the previous ones on failure |
| `clear_history()` | Forget the conversation, keep the system prompt |
| `settings`, `memory`, `llm_client` | The live settings, conversation and provider client |

`MODEL_REGISTRY` maps a friendly key to a provider and the **names** of the
environment variables holding its credentials. No secret is ever written in
this file. Current keys: `gpt-4o-azure`, `gpt-4.1-azure`, `gpt-4o-mini`,
`llama3.1-local`, `gemma3:1b`, `gemma3:270m`.

The handler also translates settings into each provider's spelling, which is
why nothing else needs to know that Ollama calls the output limit
`num_predict` while the others call it `max_tokens`.

Failures raise `LLMError`.


A dataclass holding `model_name`, `temperature`, `max_tokens`, `context` and
`fallback_answer`. `update_from_dict` applies the keys it recognises and
ignores the rest, so a caller may pass a wider mapping. Numeric fields are
coerced and a bad value raises `ValueError` naming the field.


Holds the running conversation.

| Member | Purpose |
| --- | --- |
| `add_message(role, content)` | Append a `user` or `assistant` turn |
| `get_history()` | A **copy** of the conversation |
| `drop_last()` | Remove the last turn, never the system message |
| `clear()` | Drop every turn, keep the system message |
| `set_context(text)` | Replace the system prompt and start over |

The system message belongs to this class. `add_message` refuses the system
role and `drop_last` refuses to remove it, so a failed turn can never strip
the robot of its persona.

## Add a model

Add an entry to `MODEL_REGISTRY` naming the provider and the environment
variables for its credentials. Never write a key in the file.

```python
'my-model-local': {
    'provider': 'ollama',
    'model': 'qwen2.5:3b',
    'base_url': os.getenv('OLLAMA_BASE_URL', 'http://localhost:11434'),
},
```

---
