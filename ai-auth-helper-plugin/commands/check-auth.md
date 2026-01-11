---
description: Check current AI provider authentication configuration and verify credentials
argument-hint: "[provider-name]"
---

# Check Authentication Configuration

Verify the authentication configuration for AI providers in the current project.

## Arguments

**$1: provider-name** (optional)
- If provided: Check authentication for the specified provider only
- If omitted: Check all configured providers

## What It Checks

**Environment Variables:**
- Verifies required env vars are set
- Checks variable format and validity (if possible)
- Lists missing variables

**Stored Credentials:**
- Checks for ~/.your-app/auth.json file
- Verifies file permissions (should be 0o600)
- Lists configured providers
- Checks OAuth token expiration

**Config Files:**
- Checks project-level config (opencode.json, etc.)
- Verifies provider configuration
- Lists configured API keys (masked)

**Authentication Priority:**
- Shows which auth method is active for each provider
- Explains priority order (Plugin OAuth → Env → Stored → Config → Public)

**Provider Status:**
- Indicates if provider is ready to use
- Shows any warnings or errors
- Suggests fixes for issues

## Example Output

```
Authentication Status
=====================

GitHub Copilot
--------------
✅ READY
Source: Environment Variable
Env: GITHUB_TOKEN=ghp_***...***
API: https://api.githubcopilot.com
Models: 12 available (o1-preview, gpt-4o, claude-3.5-sonnet, ...)

Anthropic
---------
✅ READY
Source: Stored Credential (OAuth)
File: ~/.my-app/auth.json
Token: Expires in 7 days
Refresh: Available
API: https://api.anthropic.com
Models: 3 available (claude-3.5-sonnet, claude-3-opus, claude-3-haiku)

OpenAI
------
⚠️ NOT CONFIGURED
Missing: OPENAI_API_KEY environment variable
To add: export OPENAI_API_KEY="sk-proj-..."
Or run: /ai-auth-helper:add-provider openai

OpenRouter
----------
❌ ERROR
Issue: Invalid API key format
Env: OPENROUTER_API_KEY=invalid_key
Expected format: sk-or-...
Fix: Check your OpenRouter API key at https://openrouter.ai/keys
```

## Security Notes

- API keys are masked in output (shows first/last 3 chars only)
- Full credentials are never logged or displayed
- File permissions are validated
- Warnings shown for insecure configurations

## Related Commands

- `/ai-auth-helper:add-provider [provider-name]` - Add authentication for a provider
- `/ai-auth-helper:list-providers` - Show all supported providers
