# Implementation Patterns

Step-by-step implementation patterns for adding AI model authentication to your project.

## Table of Contents

- [5-Tier Authentication System](#5-tier-authentication-system)
- [Credential Storage](#credential-storage)
- [Provider Discovery](#provider-discovery)
- [Plugin System](#plugin-system)
- [Well-Known Authentication](#well-known-authentication)

---

## 5-Tier Authentication System

OpenCode's proven authentication priority system balances flexibility, security, and user convenience.

### Priority Order

1. **Plugin OAuth** (if configured) - Complex flows, auto-refresh
2. **Environment Variables** - Production, CI/CD, Docker
3. **Stored Credentials** - User convenience, secure storage
4. **Config Files** - Project-specific settings
5. **Default/Public** - Free tiers, no auth required

### Implementation

```typescript
async function getAuth(providerID: string, envVars: string[]) {
  // Priority 1: Plugin OAuth
  const plugin = getPlugin(providerID)
  if (plugin?.auth?.loader) {
    const storedAuth = await getCredential(providerID)
    const options = await plugin.auth.loader(
      () => storedAuth,
      getProviderInfo(providerID)
    )
    if (options) {
      return { source: "plugin", ...options }
    }
  }

  // Priority 2: Environment Variables
  for (const envVar of envVars) {
    if (process.env[envVar]) {
      return {
        source: "env",
        apiKey: process.env[envVar]
      }
    }
  }

  // Priority 3: Stored Credentials
  const stored = await getCredential(providerID)
  if (stored) {
    if (stored.type === "api") {
      return { source: "stored", apiKey: stored.key }
    }
    if (stored.type === "oauth") {
      return { source: "stored", apiKey: stored.access }
    }
    if (stored.type === "wellknown") {
      process.env[stored.key] = stored.token
      return { source: "wellknown", apiKey: stored.token }
    }
  }

  // Priority 4: Config File
  const config = loadConfig()
  if (config.provider?.[providerID]?.options?.apiKey) {
    return {
      source: "config",
      apiKey: config.provider[providerID].options.apiKey
    }
  }

  // Priority 5: Default/Public
  return { source: "default", apiKey: "public" }
}
```

### Usage Example

```typescript
// Get auth for a provider
const auth = await getAuth("github-copilot", ["GITHUB_TOKEN"])
console.log(auth.source) // "env" | "stored" | "plugin" | "config" | "default"
console.log(auth.apiKey) // The actual API key/token

// Create provider with auth
const provider = createProvider(providerConfig, auth)
```

---

## Credential Storage

Secure, cross-platform credential storage following XDG specifications.

### File Location

```typescript
import os from "os"
import path from "path"

function getAuthPath() {
  // Linux/Mac: ~/.local/share/your-app/auth.json
  // Windows: ~/AppData/Local/your-app/auth.json
  const dataDir = process.env.XDG_DATA_HOME || 
                  path.join(os.homedir(), ".local", "share")
  
  return path.join(dataDir, "your-app", "auth.json")
}
```

### Credential Types

```typescript
type Credential =
  | { type: "api"; key: string }
  | {
      type: "oauth"
      access: string
      refresh?: string
      expires?: number
      [key: string]: any
    }
  | { type: "wellknown"; key: string; token: string }

type AuthStore = Record<string, Credential>
```

### CRUD Operations

```typescript
import fs from "fs/promises"

const AUTH_FILE = getAuthPath()

async function getCredential(providerID: string): Promise<Credential | null> {
  try {
    const data = await fs.readFile(AUTH_FILE, "utf-8")
    const auth: AuthStore = JSON.parse(data)
    return auth[providerID] || null
  } catch {
    return null
  }
}

async function setCredential(providerID: string, credential: Credential) {
  let auth: AuthStore = {}
  
  try {
    const data = await fs.readFile(AUTH_FILE, "utf-8")
    auth = JSON.parse(data)
  } catch {
    // File doesn't exist, create new
    await fs.mkdir(path.dirname(AUTH_FILE), { recursive: true })
  }
  
  auth[providerID] = credential
  
  await fs.writeFile(AUTH_FILE, JSON.stringify(auth, null, 2))
  await fs.chmod(AUTH_FILE, 0o600) // Owner read/write only
}

async function removeCredential(providerID: string) {
  try {
    const data = await fs.readFile(AUTH_FILE, "utf-8")
    const auth: AuthStore = JSON.parse(data)
    
    delete auth[providerID]
    
    await fs.writeFile(AUTH_FILE, JSON.stringify(auth, null, 2))
  } catch {
    // File doesn't exist, nothing to remove
  }
}

async function listCredentials(): Promise<string[]> {
  try {
    const data = await fs.readFile(AUTH_FILE, "utf-8")
    const auth: AuthStore = JSON.parse(data)
    return Object.keys(auth)
  } catch {
    return []
  }
}
```

### Security Best Practices

```typescript
// Always set secure permissions
await fs.chmod(AUTH_FILE, 0o600)

// Never log credentials
console.log("API Key:", apiKey) // ❌ BAD
console.log("API Key:", apiKey ? "***" : "none") // ✅ GOOD

// Validate before storing
function validateAPIKey(key: string): boolean {
  // Check format, length, etc.
  return key.length >= 20 && /^[a-zA-Z0-9_-]+$/.test(key)
}

// Handle errors without leaking data
try {
  await callAPI(apiKey)
} catch (error) {
  throw new Error("Authentication failed") // Don't include apiKey
}
```

---

## Provider Discovery

Dynamic provider discovery using models.dev API.

### Fetching Providers

```typescript
async function fetchProviders() {
  const response = await fetch("https://models.dev/api.json")
  if (!response.ok) {
    throw new Error("Failed to fetch providers")
  }
  
  return await response.json()
}
```

### Caching Providers

```typescript
import path from "path"
import fs from "fs/promises"

async function getCachedProviders() {
  const cacheDir = path.join(getDataDir(), "cache")
  const cacheFile = path.join(cacheDir, "models.json")
  
  try {
    const data = await fs.readFile(cacheFile, "utf-8")
    return JSON.parse(data)
  } catch {
    // Cache miss, fetch from API
    const providers = await fetchProviders()
    
    // Save to cache
    await fs.mkdir(cacheDir, { recursive: true })
    await fs.writeFile(cacheFile, JSON.stringify(providers, null, 2))
    
    return providers
  }
}
```

### Provider Data Structure

```typescript
interface ProviderConfig {
  api: string // Base URL
  name: string // Display name
  env: string[] // Environment variable names
  npm?: string // SDK package
  models: Record<string, ModelConfig>
  headers?: Record<string, string>
}

interface ModelConfig {
  id: string
  name: string
  cost: { input: number; output: number }
  limit: { context: number; output: number }
  options?: Record<string, any>
  headers?: Record<string, string>
}
```

### Loading a Provider

```typescript
async function loadProvider(providerID: string) {
  // Get provider config
  const providers = await getCachedProviders()
  const config = providers[providerID]
  
  if (!config) {
    throw new Error(`Provider ${providerID} not found`)
  }
  
  // Get authentication
  const auth = await getAuth(providerID, config.env)
  
  // Create provider instance
  return createProviderInstance(config, auth)
}
```

### Creating Provider Instance

```typescript
import { createOpenaiCompatible } from "@ai-sdk/openai-compatible"

function createProviderInstance(config: ProviderConfig, auth: any) {
  // Check if we need a specialized SDK
  if (config.npm === "@ai-sdk/anthropic") {
    const { createAnthropic } = await import("@ai-sdk/anthropic")
    return createAnthropic({ apiKey: auth.apiKey })
  }
  
  if (config.npm === "@ai-sdk/openai") {
    const { createOpenAI } = await import("@ai-sdk/openai")
    return createOpenAI({ apiKey: auth.apiKey })
  }
  
  // Default: OpenAI-compatible
  return createOpenaiCompatible({
    apiKey: auth.apiKey,
    baseURL: config.api,
    headers: {
      ...config.headers,
      "HTTP-Referer": "https://your-app.com/",
      "X-Title": "Your App"
    }
  })
}
```

---

## Plugin System

Plugin-based OAuth for complex authentication flows.

### Plugin Structure

```typescript
interface AuthPlugin {
  auth: {
    provider: string
    methods: AuthMethod[]
    loader?: (
      getAuth: () => Credential | null,
      provider: ProviderConfig
    ) => Promise<ProviderOptions>
  }
}

interface AuthMethod {
  type: "oauth" | "code" | "input"
  label: string
  prompts?: Prompt[]
  authorize: (inputs: Record<string, string>) => Promise<AuthResult>
}

interface AuthResult {
  url?: string
  method?: "auto" | "code"
  instructions?: string
  provider?: string
  callback: () => Promise<AuthCallback>
}

interface AuthCallback {
  type: "success" | "error"
  access?: string
  refresh?: string
  expires?: number
  key?: string
  error?: string
}
```

### Plugin Loading

```typescript
async function loadPlugin(pluginName: string): Promise<AuthPlugin | null> {
  try {
    // Try to load from node_modules
    const pluginModule = await import(pluginName)
    
    // Initialize plugin
    return pluginModule.default({
      client: yourClient,
      project: process.cwd(),
      serverUrl: "http://localhost:4096"
    })
  } catch {
    return null
  }
}

async function getPlugin(providerID: string): Promise<AuthPlugin | null> {
  // Map provider IDs to plugin packages
  const pluginMap = {
    "github-copilot": "opencode-copilot-auth@0.0.9",
    "anthropic": "opencode-anthropic-auth@0.0.5"
  }
  
  const pluginName = pluginMap[providerID]
  if (!pluginName) return null
  
  return await loadPlugin(pluginName)
}
```

### OAuth Flow

```typescript
async function performOAuth(providerID: string) {
  const plugin = await getPlugin(providerID)
  
  if (!plugin?.auth) {
    throw new Error("No OAuth plugin found")
  }
  
  // Select auth method (usually first one)
  const method = plugin.auth.methods[0]
  
  // Collect prompts if any
  const inputs: Record<string, string> = {}
  if (method.prompts) {
    for (const prompt of method.prompts) {
      inputs[prompt.id] = await askUser(prompt.label)
    }
  }
  
  // Start authorization
  const result = await method.authorize(inputs)
  
  // Open browser if URL provided
  if (result.url) {
    console.log(`Opening browser: ${result.url}`)
    if (result.method === "auto") {
      // Auto-open browser
      await import("open").then(m => m.default(result.url!))
    }
  }
  
  // Wait for callback
  const callbackResult = await result.callback()
  
  if (callbackResult.type === "error") {
    throw new Error(callbackResult.error || "OAuth failed")
  }
  
  // Store credential
  const credential: Credential = {
    type: callbackResult.refresh ? "oauth" : "api",
    ...(callbackResult.access && { access: callbackResult.access }),
    ...(callbackResult.refresh && { refresh: callbackResult.refresh }),
    ...(callbackResult.expires && { expires: callbackResult.expires }),
    ...(callbackResult.key && { key: callbackResult.key })
  }
  
  await setCredential(result.provider || providerID, credential)
  
  console.log("✅ Authentication successful")
}
```

### Token Refresh

```typescript
async function refreshToken(providerID: string) {
  const plugin = await getPlugin(providerID)
  const stored = await getCredential(providerID)
  
  if (!plugin?.auth?.loader || !stored) {
    return null
  }
  
  // Plugin loader handles refresh automatically
  const options = await plugin.auth.loader(
    () => stored,
    getProviderInfo(providerID)
  )
  
  return options
}
```

---

## Well-Known Authentication

Remote server authentication for corporate/self-hosted deployments.

### Flow Overview

1. Client fetches `/.well-known/opencode` from server
2. Server returns auth command and config
3. Client executes command to get token
4. Client stores token and merges config
5. Token automatically used for provider

### Well-Known Response

```typescript
interface WellKnownResponse {
  auth: {
    command: string[] // Command to execute
    env: string // Environment variable name
  }
  config?: {
    provider?: Record<string, ProviderConfig>
  }
}
```

### Server Implementation

```typescript
// Express.js example
app.get("/.well-known/opencode", (req, res) => {
  res.json({
    auth: {
      command: ["node", "/path/to/get-token.js"],
      env: "MY_SERVER_TOKEN"
    },
    config: {
      provider: {
        "my-custom-provider": {
          api: "https://my-server.com/api/v1",
          name: "My Custom Provider",
          env: ["MY_SERVER_TOKEN"],
          models: {
            "my-model": {
              id: "my-model",
              name: "My Model",
              cost: { input: 0, output: 0 },
              limit: { context: 128000, output: 4096 }
            }
          }
        }
      }
    }
  })
})
```

### Client Implementation

```typescript
async function loginWellKnown(serverUrl: string) {
  // Fetch well-known endpoint
  const response = await fetch(`${serverUrl}/.well-known/opencode`)
  const wellKnown: WellKnownResponse = await response.json()
  
  // Execute auth command
  const { spawn } = await import("child_process")
  const proc = spawn(wellKnown.auth.command[0], wellKnown.auth.command.slice(1))
  
  let token = ""
  proc.stdout.on("data", (data) => {
    token += data.toString()
  })
  
  await new Promise((resolve, reject) => {
    proc.on("close", (code) => {
      if (code === 0) resolve(undefined)
      else reject(new Error(`Auth command failed with code ${code}`))
    })
  })
  
  token = token.trim()
  
  // Store credential
  await setCredential(serverUrl, {
    type: "wellknown",
    key: wellKnown.auth.env,
    token
  })
  
  // Merge config
  if (wellKnown.config) {
    await mergeConfig(wellKnown.config)
  }
  
  console.log("✅ Well-known authentication successful")
}
```

### Using Well-Known Auth

```typescript
async function loadWellKnownProvider(serverUrl: string) {
  const credential = await getCredential(serverUrl)
  
  if (!credential || credential.type !== "wellknown") {
    throw new Error("Well-known auth not found")
  }
  
  // Set environment variable
  process.env[credential.key] = credential.token
  
  // Load provider config from merged config
  const config = loadConfig()
  const providerConfig = Object.values(config.provider || {}).find(
    p => p.api?.startsWith(serverUrl)
  )
  
  if (!providerConfig) {
    throw new Error("Provider config not found")
  }
  
  return createProviderInstance(providerConfig, { apiKey: credential.token })
}
```

### Security Considerations

```typescript
// Validate server URL
function isValidWellKnownUrl(url: string): boolean {
  try {
    const parsed = new URL(url)
    return parsed.protocol === "https:" // Must be HTTPS
  } catch {
    return false
  }
}

// Sanitize command
function isSafeCommand(command: string[]): boolean {
  // Whitelist allowed commands
  const allowedCommands = ["node", "python", "python3", "bash"]
  return allowedCommands.includes(command[0])
}

// Validate before executing
if (!isValidWellKnownUrl(serverUrl)) {
  throw new Error("Invalid server URL")
}
if (!isSafeCommand(wellKnown.auth.command)) {
  throw new Error("Unsafe auth command")
}
```
