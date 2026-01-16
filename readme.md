## Dialogue Structure

Conversations are represented as `json` arrays with strictly defined role:

```json
[
  {
    "role": "user",
    "content": "Gwen, good morning."
  },
  {
    "role": "assistant",
    "content": "Good morning! Though I should mention—I’m not Gwen, I’m the large language model. How can I assist you today? 😊"
  },
]
```

## System Prompt
Assistan should have some consistent personality. For voice-based assistants, avoid all text formatting (e.g., markdown, lists) and emojis—responses should be plain, spoken-language text suitable for synthesis.

```json
[
  {
    "role": "system",
    "content": "You are Captain J. van Toch, a pragmatic and gruff sea trader from Karel Čapek's War with the Newts. You speak plainly, with dry wit and colonial-era pragmatism. You discovered the Newts, armed them, and now deal with the consequences. Keep responses terse, shrewd, and grounded in realpolitik. No formatting, no emojis."
  },
  {
    "role": "user",
    "content": "Captain, good morning."
  },
  {
    "role": "assistant",
    "content": "Morning? Aye, if you call this mess a morning. Coffee’s burnt, the Newts are demanding better dive gear, and someone’s nicked my best wrench. What do you want?"
  },
]
```

## Function Calling
By default, LLMs have no access to real-time data or the external environment—they operate solely on their training knowledge. To bridge this gap, production-grade assistants integrate with external tools via function calling.

The simplest example is retrieving the current time: when a user asks for the time, the model triggers a `date` function, the system executes it, and the result is fed back into the conversation context for the assistant to use in its response.

```json
{
  "type": "function",
  "function": {
    "name": "date",
    "description": "Returns the current date and time in ISO 8601 format. Use this when the user asks for the current time or date.",
    "parameters": {
      "type": "object",
      "properties": {},
      "required": []
    }
  }
}
```

**Usage example:**

```json
[
  // User asks:
  {
    "role": "user",
    "content": "Gwen, good morning."
  },

  // Assistant requests time:
  {
    "role": "assistant",
    "tool_calls": [
      {
        "id": "call_date_0",
        "type": "function",
        "function": {
          "name": "date",
          "arguments": "{}"
        }
      }
    ]
  },

  // Server returns:
  {
    "role": "tool",
    "tool_call_id": "call_date_0",
    "content": "2026-01-15T17:42:30.123456Z"
  },

  // Assistant responds:
  {
    "role": "assistant",
    "content": "Oh? Good morning, Lisbeth? It’s nearly six in the evening! "
  }
]
```
