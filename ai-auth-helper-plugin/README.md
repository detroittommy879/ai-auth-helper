# AI Auth Helper Plugin

A Claude Code plugin for adding comprehensive AI model authentication to any project. Supports 75+ providers using OpenCode's proven 5-tier authentication system.

## Features

✅ **75+ AI Provider Support**
- GitHub Copilot (OAuth + env vars, access o1/4o/sonnet without premium credits)
- Anthropic (OAuth + API key, Claude models)
- OpenAI, OpenRouter, Google Gemini/Vertex, AWS Bedrock, Cloudflare
- 50+ OpenAI-compatible providers (xAI, Groq, Together AI, Perplexity, etc.)

✅ **5-Tier Authentication System**
1. Plugin OAuth (complex flows, auto-refresh)
2. Environment Variables (production, CI/CD)
3. Stored Credentials (user convenience)
4. Config Files (project-specific)
5. Public Keys (free tiers)

✅ **Progressive Implementation**
- Start simple with environment variables
- Scale to full OAuth support
- Add corporate/self-hosted deployment support

✅ **Production-Ready**
- Based on OpenCode's proven architecture
- Secure credential storage (0o600 permissions)
- Token refresh automation
- Input validation and error handling

## Installation

### From GitHub (Recommended)

```bash
# Install directly from GitHub
/plugin install https://github.com/YOUR_USERNAME/ai-auth-helper
```

Replace `YOUR_USERNAME` with the actual GitHub username where the repository is hosted.

### Manual Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ai-auth-helper.git

# Copy to Claude Code plugins directory
cp -r ai-auth-helper ~/.claude/plugins/ai-auth-helper
```

### Local Development/Testing

```bash
# Use plugin from local directory
cc --plugin-dir /path/to/ai-auth-helper
```

### Verify Installation

```bash
# Check that commands are available
/ai-auth-helper:list-providers
```

## Quick Start

### Add Authentication for a Specific Provider

```bash
# Add GitHub Copilot authentication
/ai-auth-helper:add-provider github-copilot

# Add OpenAI authentication
/ai-auth-helper:add-provider openai

# Add Anthropic authentication
/ai-auth-helper:add-provider anthropic
```

### Setup Full Multi-Provider Support

```bash
# Implement complete 5-tier auth system
/ai-auth-helper:setup-full-system
```

### List Available Providers

```bash
# Show all 75+ supported providers
/ai-auth-helper:list-providers
```

### Check Authentication Status

```bash
# Verify authentication configuration
/ai-auth-helper:check-auth

# Check specific provider
/ai-auth-helper:check-auth github-copilot
```

## Commands

### `/ai-auth-helper:add-provider [provider-name]`

Add authentication for a specific AI provider to your project.

**Examples:**
- `/ai-auth-helper:add-provider github-copilot`
- `/ai-auth-helper:add-provider anthropic`
- `/ai-auth-helper:add-provider openai`

**What it does:**
- Analyzes your project structure
- Adds provider-specific authentication code
- Installs necessary SDK packages
- Creates example usage code
- Documents required environment variables

### `/ai-auth-helper:setup-full-system`

Implement the complete 5-tier authentication system for multiple providers.

**What it does:**
- Creates credential storage system
- Implements 5-tier auth priority
- Adds provider discovery (models.dev)
- Sets up provider loading
- Optional: OAuth plugin support
- Optional: Well-known authentication

### `/ai-auth-helper:list-providers`

Display all 75+ supported providers with their authentication methods.

**Shows:**
- Provider name and ID
- Authentication method
- Required environment variables
- SDK package name
- Available models

### `/ai-auth-helper:check-auth [provider-name]`

Verify authentication configuration and test credentials.

**Checks:**
- Environment variables
- Stored credentials
- Config files
- OAuth token expiration
- File permissions
- Provider status

## Skill

The plugin includes the **ai-auth-helper** skill that provides:

**Trigger phrases:**
- "add AI authentication"
- "support GitHub Copilot"
- "integrate Anthropic"
- "multiple AI providers"
- "OAuth authentication"
- "OpenCode auth system"

**What it provides:**
- Provider-specific authentication guides (75+ providers)
- Complete implementation patterns
- 5-tier auth system
- Credential storage
- Provider discovery
- Plugin OAuth flows
- Well-known authentication

**References:**
- `references/providers.md` - Detailed guides for each provider
- `references/implementation.md` - Complete implementation patterns

## Use Cases

### Use Case 1: Enable GitHub Copilot in Your Chat App

**Goal:** Let users access GitHub Copilot models they already have

**Command:**
```bash
/ai-auth-helper:add-provider github-copilot
```

**Result:**
- OAuth plugin integration for best UX
- Environment variable fallback
- Access to o1-preview, gpt-4o, claude-3.5-sonnet
- No premium credit usage

### Use Case 2: Support Multiple AI Providers

**Goal:** Let users choose from their existing AI subscriptions

**Command:**
```bash
/ai-auth-helper:setup-full-system
```

**Result:**
- Full 5-tier authentication system
- Provider discovery from models.dev
- Support for 75+ providers
- Credential storage with security
- Token refresh automation

### Use Case 3: Corporate Self-Hosted AI

**Goal:** Support company's internal AI deployment

**Command:**
```bash
/ai-auth-helper:setup-full-system
# Select "Yes" for well-known authentication
```

**Result:**
- Well-known endpoint integration
- Custom auth command execution
- Config merging from server
- Token storage and management

## Provider Categories

### GitHub Integration
- **GitHub Copilot** - OAuth + env vars, enterprise support

### Major AI APIs
- **Anthropic** - OAuth + API key, Claude models
- **OpenAI** - API key, GPT models
- **OpenRouter** - API key, 100+ models unified

### Google Cloud
- **Google Gemini** - API key, Gemini models
- **Google Vertex AI** - Cloud credentials, enterprise

### AWS
- **Amazon Bedrock** - AWS credentials, Claude/Titan/Llama

### Gateways
- **Cloudflare AI Gateway** - Unified billing proxy

### Free Tiers
- **OpenCode** - Free models, no auth required

### OpenAI-Compatible (50+)
- xAI, Groq, Together AI, Perplexity, Fireworks, Replicate, and 40+ more

## Authentication Methods

### 1. Plugin OAuth (Highest Priority)
- Complex flows with token refresh
- GitHub Copilot, Anthropic
- Best user experience
- Auto-refresh before expiration

### 2. Environment Variables
- Production deployments
- CI/CD pipelines
- Docker containers
- Quick setup

### 3. Stored Credentials
- User convenience
- Secure file storage (~/.app/auth.json)
- File permissions: 0o600
- Supports API keys and OAuth tokens

### 4. Config Files
- Project-specific settings
- Version controlled (optional)
- Team sharing (without secrets)
- Per-provider configuration

### 5. Public Keys
- Free tier access
- No authentication required
- OpenCode free models
- Automatic filtering of paid models

## Security

✅ **Credential Storage**
- File permissions: 0o600 (owner only)
- Secure location: ~/.app/auth.json
- Never logged or displayed
- Masked in output

✅ **Token Management**
- Auto-refresh before expiration
- Expiration tracking
- Secure refresh token storage

✅ **Input Validation**
- API key format checking
- URL validation (HTTPS only)
- Command sanitization (well-known)

✅ **Error Handling**
- No credential leakage in errors
- Clear error messages
- Security warnings for issues

## Architecture

Based on OpenCode's proven authentication system:

```
┌─────────────────────────────────────────────┐
│         5-Tier Authentication               │
├─────────────────────────────────────────────┤
│ 1. Plugin OAuth (complex flows)             │
│ 2. Environment Variables (production)       │
│ 3. Stored Credentials (user convenience)    │
│ 4. Config Files (project-specific)          │
│ 5. Public Keys (free tiers)                 │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│       Provider Discovery (models.dev)        │
│    75+ providers with models, APIs, envs    │
└─────────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────────┐
│           Provider Loading                   │
│  OpenAI-compatible + Specialized SDKs       │
└─────────────────────────────────────────────┘
```

## Documentation

### Command Documentation
- `/ai-auth-helper:add-provider` - Add specific provider auth
- `/ai-auth-helper:setup-full-system` - Implement full system
- `/ai-auth-helper:list-providers` - Show all providers
- `/ai-auth-helper:check-auth` - Verify configuration

### Skill Documentation
- `skills/ai-auth-helper/SKILL.md` - Core workflows and quick reference
- `skills/ai-auth-helper/references/providers.md` - Provider guides (442 lines)
- `skills/ai-auth-helper/references/implementation.md` - Implementation patterns (554 lines)

## Examples

### TypeScript Example

```typescript
import { getAuth, loadProvider } from './auth'

// Get authentication
const auth = await getAuth('github-copilot', ['GITHUB_TOKEN'])

// Load provider
const provider = await loadProvider('github-copilot')

// Use provider
const response = await provider.chat({
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'Hello!' }]
})
```

### Environment Variables

```bash
# GitHub Copilot
export GITHUB_TOKEN="ghp_..."

# Anthropic
export ANTHROPIC_API_KEY="sk-ant-api03-..."

# OpenAI
export OPENAI_API_KEY="sk-proj-..."

# OpenRouter
export OPENROUTER_API_KEY="sk-or-..."

# Google Gemini
export GOOGLE_GENERATIVE_AI_API_KEY="..."

# Google Vertex
export GOOGLE_CLOUD_PROJECT="my-project"
export GOOGLE_CLOUD_LOCATION="us-east5"

# AWS Bedrock
export AWS_REGION="us-east-1"

# Cloudflare
export CLOUDFLARE_ACCOUNT_ID="..."
export CLOUDFLARE_GATEWAY_ID="..."
```

## Dependencies

The plugin helps add these dependencies based on providers used:

```json
{
  "dependencies": {
    "@ai-sdk/openai-compatible": "^0.0.x",
    "@ai-sdk/anthropic": "^0.0.x",
    "@ai-sdk/openai": "^0.0.x",
    "@openrouter/ai-sdk-provider": "^0.0.x",
    "@ai-sdk/amazon-bedrock": "^0.0.x",
    "@ai-sdk/google-vertex": "^0.0.x"
  }
}
```

## Extending

The plugin is designed to be easily extended:

1. **New Providers** - Most OpenAI-compatible providers work automatically via models.dev
2. **New Auth Methods** - Add to references/implementation.md
3. **New Commands** - Add .md files to commands/ directory

## Contributing

Contributions welcome! Please:
1. Follow Claude Code plugin structure
2. Use ${CLAUDE_PLUGIN_ROOT} for portable paths
3. Document new providers in references/providers.md
4. Add tests for new authentication patterns

## License

MIT License - See LICENSE file for details

## Credits

Based on OpenCode's authentication architecture:
- https://github.com/sst/opencode
- https://models.dev/api.json
- https://ai-sdk.dev

## Version

1.0.0 - Initial release

## Support

For issues or questions:
- Check skill references in `skills/ai-auth-helper/references/`
- Run `/ai-auth-helper:check-auth` to diagnose issues
- Review provider-specific docs in references/providers.md

---

**Ready to use!** Import the plugin and start adding AI authentication to your projects with `/ai-auth-helper:add-provider` or `/ai-auth-helper:setup-full-system`.
