### Utilities

Import paths use `@/app/...` or relative from components.

- trimTopic(topic: string): string
  - Strips quotes/punctuation at string ends (Gemini-safe).
  - Example: `trimTopic('"Hello!"') // => Hello`

- copyToClipboard(text: string): Promise<void>
  - Copies text; supports web and Tauri.
  - Example:
    ```ts
    await copyToClipboard("Copied!");
    ```

- downloadAs(text: string, filename: string): Promise<void>
  - Triggers a file download (web) or save dialog (Tauri).

- compressImage(file: File, maxSize: number): Promise<string>
  - Compresses image to data URL under maxSize bytes.

- readFromFile(): Promise<string>
  - Opens a file chooser and returns file text content.

- isIOS(): boolean, isFirefox(): boolean, isMacOS(): boolean

- useWindowSize(): { width: number; height: number }
- useMobileScreen(): boolean

- selectOrCopy(el: HTMLElement, content: string): boolean
  - Copies unless a selection is active.

- autoGrowTextArea(dom: HTMLTextAreaElement): number
  - Returns suggested rows by measuring content height.

- getCSSVar(varName: string): string

- getMessageTextContent(message: RequestMessage): string
- getMessageImages(message: RequestMessage): string[]
- isVisionModel(model: string): boolean

- estimateTokenLength(input: string): number
  - Naive token estimate used for budgeting.

- prettyObject(obj: any): string (fenced ```json payload)
- chunks(s: string, maxBytes=1_000_000): Generator<string>

- deepClone<T>(obj: T): T
- ensure<T extends object>(obj: T, keys: Array<keyof T>): boolean

- merge(target: any, source: any): void
  - Deep merge with protection against prototype pollution keys.

- corsPath(path: string): string
- corsFetch(url: string, options: RequestInit & { proxyUrl?: string }): Promise<Response>
  - Example:
    ```ts
    const res = await corsFetch("https://api.example.com/data", { method: "GET" });
    ```

- collectModelTable(models: LLMModel[], customModels: string): Record
- collectModels(models: LLMModel[], customModels: string): Array

- useAllModels(): LLMModel[]

App state sync
- getLocalAppState(): AppState
- setLocalAppState(appState: AppState): void
- mergeAppState(local: AppState, remote: AppState): AppState
- mergeWithUpdate<T extends { lastUpdateTime?: number }>(local: T, remote: T): T

Cloud Sync
- ProviderType: `webdav | upstash`
- createSyncClient(provider, config): SyncClient
  - SyncClient: `{ get(key), set(key,value), check() }`
- createWebDavClient(store: SyncStore)
- createUpstashClient(store: SyncStore)