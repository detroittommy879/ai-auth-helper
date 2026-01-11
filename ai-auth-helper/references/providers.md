# AI Provider Authentication Reference

Comprehensive reference for authenticating with AI model providers. This guide covers 75+ providers following OpenCode's proven 5-tier authentication system.

## Table of Contents

- [GitHub Copilot](#github-copilot)
- [Anthropic](#anthropic)
- [OpenAI](#openai)
- [OpenRouter](#openrouter)
- [Google Gemini (Generative AI)](#google-gemini-generative-ai)
- [Google Vertex AI](#google-vertex-ai)
- [Amazon Bedrock](#amazon-bedrock)
- [Cloudflare AI Gateway](#cloudflare-ai-gateway)
- [OpenCode Free Models](#opencode-free-models)
- [OpenAI-Compatible Providers](#openai-compatible-providers)

---

## GitHub Copilot

Access GitHub's powerful models (including o1, 4o, 4.5-sonnet) without premium credit usage.

**Authentication Priority:**
1. Plugin OAuth (recommended) - `opencode-copilot-auth@0.0.9`
2. Environment variable - `GITHUB_TOKEN`
3. Stored credential - `~/.your-app/auth.json`
4. Config file - `opencode.json`

**API Details:**
- Base URL: `https://api.githubcopilot.com`
- SDK: `@ai-sdk/openai-compatible`
- Models: o1-preview, o1-mini, gpt-4o, claude-3.5-sonnet, etc.

**Enterprise Support:**
- Check `github-copilot` and `github-copilot-enterprise` credentials
- Enterprise URL configurable in options

**Environment Variable:**
```typescript
// Check GITHUB_TOKEN env var
if (process.env.GITHUB_TOKEN) {
  return {
    apiKey: process.env.GITHUB_TOKEN,
    baseURL: "https://api.githubcopilot.com"
  }
}
```

**Stored Credential (OAuth):**
```json
{
  "github-copilot": {
    "type": "oauth",
    "access": "ghu_...",
    "refresh": "ghr_...",
    "expires": 1735689600,
    "enterpriseUrl": "https://github.mycompany.com"
  }
}
```

**Provider Setup:**
```typescript
import { createOpenaiCompatible } from "@ai-sdk/openai-compatible"

const provider = createOpenaiCompatible({
  apiKey: auth.access,
  baseURL: auth.enterpriseUrl || "https://api.githubcopilot.com",
  headers: {
    "HTTP-Referer": "https://your-app.com/",
    "X-Title": "Your App"
  }
})
```

**Requirements:**
- Models must be enabled in GitHub Copilot settings
- Some models require Pro+ subscription
- OAuth provides best experience with auto-refresh

---

## Anthropic

Claude models with native SDK support.

**Authentication Priority:**
1. Plugin OAuth - `opencode-anthropic-auth@0.0.5`
2. Environment variable - `ANTHROPIC_API_KEY`
3. Stored credential
4. Config file

**API Details:**
- Base URL: Native SDK (not OpenAI-compatible)
- SDK: `@ai-sdk/anthropic`
- Models: claude-3.5-sonnet, claude-3-opus, claude-3-haiku

**Environment Variable:**
```typescript
if (process.env.ANTHROPIC_API_KEY) {
  return {
    apiKey: process.env.ANTHROPIC_API_KEY
  }
}
```

**Provider Setup:**
```typescript
import { createAnthropic } from "@ai-sdk/anthropic"

const provider = createAnthropic({
  apiKey: auth.key || auth.access,
  headers: {
    "anthropic-beta": "prompt-caching-2024-07-31"
  }
})
```

**Beta Features:**
- Prompt caching: `anthropic-beta: prompt-caching-2024-07-31`
- Add via headers config

---

## OpenAI

Standard OpenAI API authentication.

**Authentication Priority:**
1. Environment variable - `OPENAI_API_KEY`
2. Stored credential
3. Config file

**API Details:**
- Base URL: `https://api.openai.com/v1`
- SDK: `@ai-sdk/openai`
- Models: gpt-4, gpt-4-turbo, gpt-3.5-turbo, o1-preview, o1-mini

**Environment Variable:**
```typescript
if (process.env.OPENAI_API_KEY) {
  return {
    apiKey: process.env.OPENAI_API_KEY
  }
}
```

**Provider Setup:**
```typescript
import { createOpenAI } from "@ai-sdk/openai"

const provider = createOpenAI({
  apiKey: auth.key,
  compatibility: "strict" // or "compatible"
})
```

---

## OpenRouter

Unified access to 100+ models from various providers.

**Authentication Priority:**
1. Environment variable - `OPENROUTER_API_KEY`
2. Stored credential
3. Config file

**API Details:**
- Base URL: `https://openrouter.ai/api/v1`
- SDK: `@openrouter/ai-sdk-provider`
- Models: All OpenRouter-supported models

**Environment Variable:**
```typescript
if (process.env.OPENROUTER_API_KEY) {
  return {
    apiKey: process.env.OPENROUTER_API_KEY
  }
}
```

**Provider Setup:**
```typescript
import { createOpenRouter } from "@openrouter/ai-sdk-provider"

const provider = createOpenRouter({
  apiKey: auth.key,
  headers: {
    "HTTP-Referer": "https://your-app.com/",
    "X-Title": "Your App"
  }
})
```

**Special Headers:**
- `HTTP-Referer`: Your app URL (for tracking)
- `X-Title`: Your app name (for identification)

---

## Google Gemini (Generative AI)

Google's Gemini models via Generative AI API.

**Authentication Priority:**
1. Environment variable - `GOOGLE_GENERATIVE_AI_API_KEY`
2. Stored credential
3. Config file

**API Details:**
- Base URL: `https://generativelanguage.googleapis.com/v1beta`
- SDK: `@ai-sdk/google`
- Models: gemini-1.5-pro, gemini-1.5-flash, gemini-2.0-flash

**Environment Variable:**
```typescript
if (process.env.GOOGLE_GENERATIVE_AI_API_KEY) {
  return {
    apiKey: process.env.GOOGLE_GENERATIVE_AI_API_KEY
  }
}
```

**Provider Setup:**
```typescript
import { createGoogleGenerativeAI } from "@ai-sdk/google"

const provider = createGoogleGenerativeAI({
  apiKey: auth.key
})
```

---

## Google Vertex AI

Enterprise Google Cloud AI with ADC authentication.

**Authentication Priority:**
1. Environment variables - `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`
2. Google Application Default Credentials (ADC)
3. Config file

**API Details:**
- Base URL: Uses Google Cloud SDK
- SDK: `@ai-sdk/google-vertex`
- Models: gemini-1.5-pro, gemini-1.5-flash, gemini-2.0-flash

**Environment Variables:**
```typescript
const project = process.env.GOOGLE_CLOUD_PROJECT
const location = process.env.GOOGLE_CLOUD_LOCATION || process.env.VERTEX_LOCATION || "us-east5"

if (!project) {
  throw new Error("GOOGLE_CLOUD_PROJECT required")
}
```

**Provider Setup:**
```typescript
import { createVertex } from "@ai-sdk/google-vertex"

const provider = createVertex({
  project: process.env.GOOGLE_CLOUD_PROJECT,
  location: process.env.GOOGLE_CLOUD_LOCATION || "us-east5"
})
```

**Authentication:**
- Uses Google Application Default Credentials
- Set up via `gcloud auth application-default login`
- No API key required

---

## Amazon Bedrock

AWS Bedrock models with complex credential chain.

**Authentication Priority:**
1. Bearer token - `AWS_BEARER_TOKEN_BEDROCK`
2. AWS credential chain (profile, access keys, IAM)
3. Config file

**API Details:**
- Base URL: Uses AWS SDK
- SDK: `@ai-sdk/amazon-bedrock`
- Models: claude, titan, llama, mistral, nova

**Environment Variables:**
```typescript
// Option 1: Bearer token (highest priority)
if (process.env.AWS_BEARER_TOKEN_BEDROCK) {
  return {
    apiKey: process.env.AWS_BEARER_TOKEN_BEDROCK
  }
}

// Option 2: AWS credentials
const region = process.env.AWS_REGION || "us-east-1"
const profile = process.env.AWS_PROFILE
```

**Provider Setup:**
```typescript
import { createAmazonBedrock } from "@ai-sdk/amazon-bedrock"

const provider = createAmazonBedrock({
  region: process.env.AWS_REGION || "us-east-1",
  // AWS SDK will use credential chain automatically
})
```

**Region Prefixing:**
```typescript
// Models need region prefix for cross-region inference
function getBedrockModelID(modelID: string, region: string) {
  const regionPrefix = region.split("-")[0] // us, eu, ap
  const modelsNeedingPrefix = ["claude", "nova-lite", "llama3"]
  
  if (modelsNeedingPrefix.some(m => modelID.includes(m))) {
    return `${regionPrefix}.${modelID}`
  }
  return modelID
}
```

---

## Cloudflare AI Gateway

Unified billing proxy for multiple providers.

**Authentication Priority:**
1. Environment variables - `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_GATEWAY_ID`
2. Optional - `CLOUDFLARE_API_TOKEN`
3. Config file

**API Details:**
- Base URL: `https://gateway.ai.cloudflare.com/v1/{account}/{gateway}/compat`
- SDK: `@ai-sdk/openai-compatible`
- Models: Any provider's models proxied through Cloudflare

**Environment Variables:**
```typescript
const accountId = process.env.CLOUDFLARE_ACCOUNT_ID
const gatewayId = process.env.CLOUDFLARE_GATEWAY_ID
const apiToken = process.env.CLOUDFLARE_API_TOKEN

if (!accountId || !gatewayId) {
  throw new Error("CLOUDFLARE_ACCOUNT_ID and CLOUDFLARE_GATEWAY_ID required")
}
```

**Provider Setup:**
```typescript
import { createOpenaiCompatible } from "@ai-sdk/openai-compatible"

const provider = createOpenaiCompatible({
  baseURL: `https://gateway.ai.cloudflare.com/v1/${accountId}/${gatewayId}/compat`,
  headers: {
    ...(apiToken && { "cf-aig-authorization": `Bearer ${apiToken}` })
  }
})
```

**Special Handling:**
- Uses `cf-aig-authorization` header instead of `Authorization`
- Cloudflare handles upstream provider auth
- Provides unified billing across providers

---

## OpenCode Free Models

Built-in free models with no authentication required.

**Authentication:**
- Public API key: `"public"`
- No environment variable needed
- Paid models require `OPENCODE_API_KEY`

**API Details:**
- Base URL: `https://opencode.ai/zen/v1`
- SDK: `@ai-sdk/openai-compatible`
- Models: Free tier models only (cost.input === 0)

**Provider Setup:**
```typescript
import { createOpenaiCompatible } from "@ai-sdk/openai-compatible"

const hasKey = process.env.OPENCODE_API_KEY

// Filter to free models only if no key
const models = hasKey 
  ? allModels 
  : Object.fromEntries(
      Object.entries(allModels).filter(([_, m]) => m.cost.input === 0)
    )

const provider = createOpenaiCompatible({
  apiKey: hasKey ? process.env.OPENCODE_API_KEY : "public",
  baseURL: "https://opencode.ai/zen/v1"
})
```

**Model Filtering:**
```typescript
// Only load free models when no auth present
if (!hasAuth) {
  for (const [key, value] of Object.entries(models)) {
    if (value.cost.input === 0) continue // Keep free
    delete models[key] // Remove paid
  }
  return { 
    autoload: Object.keys(models).length > 0,
    options: { apiKey: "public" }
  }
}
```

---

## OpenAI-Compatible Providers

Standard pattern used by 50+ providers.

**Common Providers:**
- xAI (Grok)
- Groq
- Together AI
- Perplexity
- Fireworks AI
- Replicate
- And 40+ more via models.dev

**Authentication Priority:**
1. Environment variable (provider-specific)
2. Stored credential
3. Config file
4. Public key (if free tier available)

**Generic Setup:**
```typescript
import { createOpenaiCompatible } from "@ai-sdk/openai-compatible"

async function createProvider(providerConfig, auth) {
  return createOpenaiCompatible({
    apiKey: auth.apiKey,
    baseURL: providerConfig.apiUrl,
    headers: {
      // Merge provider headers from models.dev
      ...providerConfig.headers,
      // Add user headers from config
      ...userHeaders,
      // App identification
      "HTTP-Referer": "https://your-app.com/",
      "X-Title": "Your App"
    }
  })
}
```

**Header Merging Priority:**
1. Authorization header (if API key provided)
2. Provider-specific headers (from models.dev)
3. User custom headers (from config)
4. App identification headers

**Environment Variable Pattern:**
```typescript
async function getAuth(providerID: string, envVars: string[]) {
  // Check all env vars for this provider
  for (const envVar of envVars) {
    if (process.env[envVar]) {
      return {
        source: "env",
        apiKey: process.env[envVar]
      }
    }
  }
  
  // Fall back to stored/config/default
  return getStoredAuth(providerID)
}
```

**Provider Discovery:**
```typescript
// Fetch from models.dev
const response = await fetch("https://models.dev/api.json")
const providers = await response.json()

// Each provider has:
// - api: Base URL
// - env: Array of env var names
// - npm: SDK package name
// - models: Available models
// - headers: Default headers
```
