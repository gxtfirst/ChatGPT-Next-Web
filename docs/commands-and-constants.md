### Commands and Constants

Command hooks
- useCommand(commands?: { fill?, submit?, mask?, code?, settings? })
  - Parses query params in URL, invokes matching command once, and removes it.
  - Example: `/#/chat?fill=hello` triggers `commands.fill?.("hello")`.
- useChatCommand(commands?: { new?, newm?, next?, prev?, clear?, del? })
  - Slash-like chat commands with prefix `":"`.
  - Helpers: `{ match(userInput).matched/invoke, search(userInput) }`.

Types
- `Updater<T> = (updater: (value: T) => void) => void` in `app/typing.ts`.

Constants and enums in `app/constant.ts`
- Paths: `Path`, API paths: `ApiPath`
- Storage keys: `StoreKey`
- File names: `FileName`
- UI constants: `DEFAULT_SIDEBAR_WIDTH`, `MAX_SIDEBAR_WIDTH`, `MOBILE_MAX_WIDTH`, etc.
- Providers: `ServiceProvider`, `ModelProvider`
- OpenAI route mapping: `OpenaiPath`
- Vendor examples: `Azure.ExampleEndpoint`, `Google.ExampleEndpoint`, `Google.ChatPath`, `Google.VisionChatPath`
- Templates: `DEFAULT_INPUT_TEMPLATE`, `DEFAULT_SYSTEM_TEMPLATE`
- Models: `DEFAULT_MODELS` (list of built-in models with vendor info)
- Chat render/config: `CHAT_PAGE_SIZE`, `MAX_RENDER_MSG_COUNT`

Usage example
```ts
import { Path, ApiPath, DEFAULT_MODELS, ModelProvider } from "@/app/constant";
import { useCommand, ChatCommandPrefix } from "@/app/command";

useCommand({ settings: () => navigate(Path.Settings) });
const isOpenAI = provider === ModelProvider.GPT;
const gpt4 = DEFAULT_MODELS.find(m => m.name === "gpt-4");
```