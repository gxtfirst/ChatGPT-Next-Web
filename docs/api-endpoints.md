### API Endpoints

Below are the public serverless routes and their behavior. All routes run with `runtime = "edge"`.

- GET/POST `/api/config`
  - Returns non-sensitive server config.
  - Response shape (`DangerConfig`): `{ needCode, hideUserApiKey, disableGPT4, hideBalanceQuery, disableFastLink, customModels }`.
  - Example:
    ```bash
    curl -X POST /api/config
    ```

- GET/POST `/api/openai/[...path]`
  - Proxies allowed OpenAI subpaths defined by `OpenaiPath`:
    - `v1/chat/completions`, `v1/models`, `dashboard/billing/usage`, `dashboard/billing/subscription`.
  - Auth: `auth(req, ModelProvider.GPT)`; returns 401 JSON on failure.
  - Special handling: when listing models it filters GPT-4 if disabled and returns JSON list.
  - Example (list models):
    ```bash
    curl -H "Authorization: Bearer $OPENAI_API_KEY" \
      "/api/openai/v1/models"
    ```

- GET/POST/OPTIONS `/api/cors/[...path]`
  - Generic CORS proxy. Usage: encode target as `/api/cors/{protocol}/{rest/of/url}`.
  - Uses `method` header to forward HTTP method and passes `authorization` header/body as-is.
  - Example:
    ```bash
    curl -X POST \
      -H "method: GET" \
      -H "authorization: Bearer TOKEN" \
      "/api/cors/https/api.example.com/v1/data"
    ```

- GET/POST `/api/google/[...path]`
  - Proxies Google Generative Language API.
  - Auth: `auth(req, ModelProvider.GeminiPro)`; API key from `Authorization: Bearer` or server `googleApiKey`.
  - Builds URL `https://generativelanguage.googleapis.com/{path}?key=KEY`.
  - Example (Gemini Pro chat):
    ```bash
    curl -X POST \
      -H "Authorization: Bearer $GOOGLE_API_KEY" \
      -H "Content-Type: application/json" \
      "/api/google/v1beta/models/gemini-pro:generateContent" \
      -d '{"contents":[{"parts":[{"text":"Hello"}]}]}'
    ```

Helpers referenced by endpoints
- auth(req, modelProvider): Validates Authorization header against access code or API keys, injects server API key when permitted.
- requestOpenai(req): Rewrites and forwards to OpenAI/Azure endpoints with appropriate headers, organization id, and safety checks (e.g., model availability from custom models).