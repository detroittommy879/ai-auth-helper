---
description: Add authentication for a specific AI provider (GitHub Copilot, Anthropic, OpenAI, OpenRouter, etc.) to the current project
argument-hint: "[provider-name]"
---

# Add AI Provider Authentication

Add authentication support for a specific AI provider to the current project.

## Supported Providers

**Major Providers:**
- github-copilot - GitHub Copilot (OAuth + env vars, access to o1/4o/sonnet)
- anthropic - Anthropic Claude (OAuth + API key)
- openai - OpenAI (API key)
- openrouter - OpenRouter (API key, 100+ models)
- google-gemini - Google Gemini (API key)
- google-vertex - Google Vertex AI (Cloud credentials)
- aws-bedrock - Amazon Bedrock (AWS credentials)
- cloudflare - Cloudflare AI Gateway (Gateway credentials)
- opencode - OpenCode free models (no auth)

**50+ OpenAI-Compatible Providers:**
- xai, groq, together-ai, perplexity, fireworks, replicate, and more

## Arguments

**$1: provider-name** (optional)
- If provided: Add authentication for the specified provider
- If omitted: Show list of available providers and implementation options

## Implementation Approach

The command will:
1. Analyze the current project structure and language
2. Determine the best implementation approach (quick env vars vs full 5-tier system)
3. Add provider-specific authentication code
4. Add necessary dependencies (SDK packages)
5. Create example usage code
6. Document environment variables needed

## Examples

Add GitHub Copilot authentication:
```bash
/ai-auth-helper:add-provider github-copilot
```

Add multiple provider support:
```bash
/ai-auth-helper:add-provider
# Will guide through implementing full 5-tier auth system
```

Add OpenAI authentication:
```bash
/ai-auth-helper:add-provider openai
```

## What Gets Added

Depending on the provider and implementation approach:

**Environment Variable Approach** (quick):
- Auth checking code
- Provider SDK initialization
- Environment variable documentation

**Full System** (recommended for multiple providers):
- Credential storage system (~/.app/auth.json)
- 5-tier auth priority system
- Provider discovery (models.dev integration)
- Plugin OAuth support (for GitHub Copilot/Anthropic)
- Well-known authentication (for corporate deployments)

## Related

- Use the ai-auth-helper skill directly for custom implementations
- Check references/providers.md for detailed provider documentation
- Check references/implementation.md for complete patterns
