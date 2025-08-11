### Components

These are commonly used exported components in `app/components/*`.

- IconButton
  - Props: `{ onClick?, icon?, type?: "primary" | "danger" | null, text?, bordered?, shadow?, className?, title?, disabled?, tabIndex?, autoFocus? }`
  - Usage:
    ```tsx
    <IconButton type="primary" text="Save" onClick={onSave} />
    ```

- Popover
  - Props: `{ children: JSX.Element; content: JSX.Element; open?: boolean; onClose?: () => void }`

- Card, List, ListItem, Modal, Toast
  - See `ui-lib.tsx` for prop signatures. Imperatives:
    - `showModal(props)`, `showToast(content, action?, delay?)`, `showConfirm(content): Promise<boolean>`, `showPrompt(content, value?, rows?)`
- Form inputs
  - `Input({ rows?, autoHeight?, ...textarea props })`, `PasswordInput(inputProps)`, `Select(selectProps)`
- Selector modal
  - `Selector({ items, defaultSelectedValue?, onSelection, onClose, multiple? })`

- Markdown
  - Props: `{ content: string; loading?: boolean; fontSize?: number; parentRef?; defaultShow? }`
  - Renders GitHub-flavored markdown with math, syntax highlight, Mermaid via `<pre><code class="language-mermaid">`.

- Emoji/Avatar
  - `AvatarPicker({ onEmojiClick })`, `EmojiAvatar({ avatar, size? })`, `Avatar({ model?, avatar? })`

- InputRange
  - Props: `{ value, min, max, step, onChange, title?, className? }`

- Settings page components
  - `Settings`, `ModelConfigList({ modelConfig, updateConfig })`

- Chat-related
  - `Chat`, `NewChat`, `ExportMessageModal`, `MessageExporter`, `MessageSelector`, `MaskPage`, `MaskConfig`, `MaskAvatar`, `ChatList`, `SideBar`, `AuthPage`, `Home` loader.
  - Most are routed pages; import via dynamic `next/dynamic` or directly.

Examples
- Open Settings modal piece:
  ```tsx
  <ModelConfigList
    modelConfig={config.modelConfig}
    updateConfig={(u) => config.update((c) => u(c.modelConfig))}
  />
  ```

- Export selected messages as image:
  ```tsx
  <IconButton text="Export" onClick={() => setShowExport(true)} />
  {showExport && <ExportMessageModal onClose={() => setShowExport(false)} />}
  ```