---
description: List all supported AI providers and their authentication methods
---

# List Supported AI Providers

Display a comprehensive list of all 75+ supported AI providers with their authentication methods.

## Output

Shows for each provider:
- Provider name and ID
- Authentication method (OAuth, API key, Cloud credentials, etc.)
- Required environment variables
- SDK package name
- Available models
- Special features or requirements

## Provider Categories

**GitHub Integration:**
- GitHub Copilot (OAuth + env vars)

**Major AI APIs:**
- Anthropic (OAuth + API key)
- OpenAI (API key)
- OpenRouter (API key)

**Google Cloud:**
- Google Gemini (API key)
- Google Vertex AI (Cloud credentials)

**AWS:**
- Amazon Bedrock (AWS credentials)

**Gateways:**
- Cloudflare AI Gateway (Gateway proxy)

**Free Tiers:**
- OpenCode free models (no auth)

**OpenAI-Compatible (50+):**
- xAI (Grok)
- Groq
- Together AI
- Perplexity
- Fireworks AI
- Replicate
- And 40+ more via models.dev

## Authentication Methods Overview

**5-Tier Priority System:**
1. Plugin OAuth (complex flows, auto-refresh)
2. Environment Variables (production, CI/CD)
3. Stored Credentials (~/.your-app/auth.json)
4. Config Files (project-specific)
5. Public Keys (free tiers)

## Example Output

```
Supported AI Providers (75+)
============================

GitHub Copilot
--------------
ID: github-copilot
Auth: OAuth + Environment Variable
Env Vars: GITHUB_TOKEN
SDK: @ai-sdk/openai-compatible
Models: o1-preview, o1-mini, gpt-4o, claude-3.5-sonnet
Features: Enterprise support, no premium credit usage
Plugin: opencode-copilot-auth@0.0.9

Anthropic
---------
ID: anthropic
Auth: OAuth + API Key
Env Vars: ANTHROPIC_API_KEY
SDK: @ai-sdk/anthropic
Models: claude-3.5-sonnet, claude-3-opus, claude-3-haiku
Plugin: opencode-anthropic-auth@0.0.5

...
```

## Related Commands

- `/ai-auth-helper:add-provider [provider-name]` - Add authentication for a specific provider
- `/ai-auth-helper:check-auth` - Verify current authentication configuration
