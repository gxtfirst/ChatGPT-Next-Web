### Stores

Zustand stores expose state and public methods. Import with:

```ts
import { useChatStore, useAppConfig, useAccessStore, useUpdateStore } from "@/app/store";
import { useMaskStore } from "@/app/store/mask";
import { usePromptStore } from "@/app/store/prompt";
import { useSyncStore } from "@/app/store/sync";
```

- useChatStore
  - State: `{ sessions: ChatSession[]; currentSessionIndex: number }`
  - Key methods:
    - `clearSessions()`, `selectSession(index)`, `moveSession(from,to)`, `newSession(mask?)`, `nextSession(delta)` …
    - See `app/store/chat.ts` for full list (message add/edit/delete, summarize, resend, export helpers, etc.).
  - Example:
    ```ts
    const [sessions, idx, newSession] = useChatStore((s) => [s.sessions, s.currentSessionIndex, s.newSession]);
    ```

- useAppConfig
  - State: `ChatConfig` (theme, fontSize, modelConfig, models, customModels, etc.)
  - Methods: `reset()`, `mergeModels(newModels)`, `update(updater)`

- useAccessStore
  - State: provider URLs/keys and server flags (`needCode`, `hideUserApiKey`, ...)
  - Methods: `enabledAccessControl()`, `isValidOpenAI/Azure/Google()`, `isAuthorized()`, `fetch()`

- useUpdateStore
  - State: `{ versionType, lastUpdate, version, remoteVersion, used, subscription, lastUpdateUsage }`
  - Methods: `formatVersion(version)`, `getLatestVersion(force?)`, `updateUsage(force?)`

- useMaskStore
  - State: `{ masks: Record<string, Mask> }`
  - Methods: `create(mask?)`, `updateMask(id, updater)`, `delete(id)`, `get(id?)`, `getAll()`, `search(text)`

- usePromptStore
  - State: `{ prompts: Record<string, Prompt>, counter }`
  - Methods: `add(prompt)`, `get(id)`, `remove(id)`, `getUserPrompts()`, `updatePrompt(id, updater)`, `search(text)`

- useSyncStore
  - State: sync provider config and timestamps
  - Methods:
    - `cloudSync()`: boolean readiness
    - `markSyncTime()`: update timestamp
    - `export()`: download backup JSON
    - `import()`: upload and merge backup
    - `getClient()`: returns SyncClient for current provider
    - `sync()`: pull-merge-push state to provider
    - `check()`: health check

Shared helpers
- `createPersistStore(state, methods, persistOptions)` in `app/utils/store.ts` crafts stores with `update(updater)` and `markUpdate()` automatically injected.