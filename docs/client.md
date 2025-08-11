### Client API

Types
- `MessageRole` = "system" | "user" | "assistant"
- `MultimodalContent` for text/image_url
- `RequestMessage` { role, content }
- `LLMConfig` { model, temperature?, top_p?, stream?, presence_penalty?, frequency_penalty? }
- `ChatOptions` { messages, config, onUpdate?, onFinish, onError?, onController? }
- `LLMUsage` { used, total }
- `LLMModel` { name, available, provider }

Headers helper
- `getHeaders(): Record<string,string>` builds auth headers from `useAccessStore`, `useChatStore` and environment.

Controller pool
- `ChatControllerPool` with `addController`, `stop`, `stopAll`, `hasPending`, `remove` to control streaming AbortControllers.

LLM APIs
- Abstract `LLMApi` with `chat(options)`, `usage()`, `models()`.
- `ClientApi(provider?: ModelProvider)`
  - `llm`: `ChatGPTApi` (OpenAI-compatible) or `GeminiProApi` based on provider.
  - `share(messages, avatarUrl?)` uploads to ShareGPT, returns a share URL.

OpenAI-compatible
- `ChatGPTApi` methods
  - `chat(options)`: streams or returns a single message; uses `/api/openai/v1/chat/completions` via `OpenaiPath`.
  - `usage()`: queries usage and subscription endpoints.
  - `models()`: returns `DEFAULT_MODELS` or fetches remote list (if enabled).

Google Gemini
- `GeminiProApi` methods
  - `chat(options)`: calls `v1beta/models/gemini-pro:generateContent` (or `gemini-pro-vision`), supports streaming via `streamGenerateContent`.
  - `usage()`: not implemented (throws).
  - `models()`: returns empty (use `DEFAULT_MODELS`).

Example
```ts
import { ClientApi } from "@/app/client/api";
import { ModelProvider } from "@/app/constant";

const api = new ClientApi(ModelProvider.GPT);
await api.llm.chat({
  messages: [
    { role: "user", content: "Hello" },
  ],
  config: { model: "gpt-3.5-turbo", stream: true },
  onUpdate(text) { setText(text); },
  onFinish(text) { setFinal(text); },
  onError(e) { console.error(e); },
});
```