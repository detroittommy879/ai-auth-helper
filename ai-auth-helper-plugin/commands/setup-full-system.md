---
description: Implement the complete 5-tier authentication system for multiple AI provider support
---

# Setup Full Authentication System

Implement the complete 5-tier authentication system based on OpenCode's proven architecture. This enables support for 75+ AI providers with flexible authentication.

## What Gets Implemented

### 1. Credential Storage System
- Secure file storage: `~/.your-app/auth.json`
- File permissions: `0o600` (owner read/write only)
- Support for API keys, OAuth tokens, well-known credentials
- CRUD operations: get, set, remove, list

### 2. 5-Tier Authentication Priority
1. **Plugin OAuth** - Complex flows with auto-refresh (GitHub Copilot, Anthropic)
2. **Environment Variables** - Production, CI/CD, Docker deployments
3. **Stored Credentials** - User convenience with secure storage
4. **Config Files** - Project-specific settings
5. **Public Keys** - Free tiers (OpenCode free models)

### 3. Provider Discovery
- Fetch from models.dev API (https://models.dev/api.json)
- Local caching for offline use
- 75+ providers with models, APIs, env vars
- Auto-discovery of OpenAI-compatible providers

### 4. Provider Loading
- Dynamic provider instantiation
- SDK package management
- Header merging (provider + user + app)
- OpenAI-compatible generic pattern

### 5. Plugin OAuth Support (Optional)
- GitHub Copilot OAuth plugin integration
- Anthropic OAuth plugin integration
- Token refresh automation
- Browser-based auth flows

### 6. Well-Known Authentication (Optional)
- Remote server authentication
- Corporate/self-hosted deployment support
- Command execution for token generation
- Config merging from remote servers

## Project Structure Created

```
your-project/
├── src/
│   ├── auth/
│   │   ├── index.ts              # Credential storage
│   │   ├── priority.ts           # 5-tier auth system
│   │   ├── storage.ts            # File operations
│   │   └── types.ts              # TypeScript types
│   ├── providers/
│   │   ├── discovery.ts          # models.dev integration
│   │   ├── loader.ts             # Provider loading
│   │   ├── openai-compatible.ts  # Generic pattern
│   │   └── specialized/          # Specialized providers
│   │       ├── anthropic.ts
│   │       ├── bedrock.ts
│   │       └── vertex.ts
│   ├── plugins/
│   │   ├── index.ts              # Plugin loading
│   │   └── oauth.ts              # OAuth flows
│   └── config/
│       └── index.ts              # Config management
├── package.json                   # Dependencies added
└── README.md                      # Documentation updated
```

## Dependencies Added

```json
{
  "dependencies": {
    "@ai-sdk/openai-compatible": "^0.0.x",
    "@ai-sdk/anthropic": "^0.0.x",
    "@ai-sdk/openai": "^0.0.x"
  }
}
```

Additional SDKs added based on target providers:
- `@ai-sdk/amazon-bedrock` - AWS Bedrock
- `@ai-sdk/google-vertex` - Google Vertex AI
- `@openrouter/ai-sdk-provider` - OpenRouter
- etc.

## Configuration Files

**~/.your-app/auth.json** (created):
```json
{
  "github-copilot": {
    "type": "oauth",
    "access": "ghu_...",
    "refresh": "ghr_...",
    "expires": 1735689600
  }
}
```

**your-project/opencode.json** (optional):
```json
{
  "provider": {
    "anthropic": {
      "options": {
        "apiKey": "sk-ant-..."
      }
    }
  }
}
```

## Usage After Setup

```typescript
import { getAuth, loadProvider } from './auth'

// Get authentication for a provider
const auth = await getAuth('github-copilot', ['GITHUB_TOKEN'])

// Load provider
const provider = await loadProvider('github-copilot')

// Use provider
const response = await provider.chat({
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'Hello!' }]
})
```

## Implementation Options

The command will ask:

1. **Language/Framework**: TypeScript, JavaScript, Python, Go, etc.
2. **Target Providers**: Which providers to support initially
3. **Authentication Methods**: Which tiers to implement
4. **OAuth Support**: Whether to include plugin OAuth
5. **Well-Known Support**: Whether to support corporate deployments

## Time Estimate

- **Quick Setup** (env vars only): ~5 minutes
- **Standard Setup** (env vars + stored credentials): ~15 minutes
- **Full Setup** (all 5 tiers): ~30 minutes
- **Complete Setup** (all tiers + OAuth + well-known): ~45 minutes

## Related

- `/ai-auth-helper:add-provider [provider-name]` - Add specific provider after setup
- `/ai-auth-helper:check-auth` - Verify authentication works
- `/ai-auth-helper:list-providers` - See all supported providers
