# AI Auth Helper Skill

A Claude skill for adding AI model authentication to any project, supporting 75+ providers.

## What This Skill Does

The `ai-auth-helper` skill helps developers add comprehensive AI model authentication to their applications. It provides:

- **75+ Provider Support**: GitHub Copilot, Anthropic, OpenAI, OpenRouter, Google Gemini/Vertex, AWS Bedrock, Cloudflare AI Gateway, and 50+ OpenAI-compatible providers
- **5-Tier Auth System**: Plugin OAuth → Environment Variables → Stored Credentials → Config Files → Public Keys
- **Production-Ready Patterns**: Based on OpenCode's proven authentication architecture
- **Progressive Implementation**: Start simple with env vars, scale to full OAuth support

## Use Cases

1. **Adding AI to existing apps**: Enable users to leverage their existing AI subscriptions (GitHub Copilot, OpenAI, etc.) without requiring new API keys

2. **Multi-provider support**: Allow users to choose from 75+ providers based on their preferences and existing subscriptions

3. **Enterprise deployments**: Support corporate/self-hosted AI deployments with well-known authentication

4. **Free tier access**: Enable OpenCode free models

## Installation

The packaged skill is ready to use: `ai-auth-helper.skill`

To install in Claude:
1. Open Claude desktop app
2. Go to Settings → Skills
3. Import the `ai-auth-helper.skill` file

## What's Included

### SKILL.md
Main skill documentation with:
- Implementation approaches (quick, full, hybrid)
- Common workflows for popular providers
- Quick reference guide
- Links to detailed references

### references/providers.md
Detailed authentication guides for:
- GitHub Copilot (OAuth + env vars)
- Anthropic (OAuth + API key)
- OpenAI, OpenRouter
- Google Gemini & Vertex AI
- Amazon Bedrock
- Cloudflare AI Gateway
- OpenCode free models
- 50+ OpenAI-compatible providers

### references/implementation.md
Complete implementation patterns:
- 5-tier authentication system
- Credential storage with security
- Provider discovery via models.dev
- Plugin OAuth system
- Well-known remote authentication

## Example Usage

**User:** "Add GitHub Copilot authentication to my chat app so users can use their existing Copilot subscription"

**Claude (with skill):** Will implement the 5-tier auth system, add GitHub Copilot provider support with OAuth plugin integration, and enable access to o1, 4o, and claude-3.5-sonnet models.

**User:** "Support multiple AI providers - let users choose from their existing subscriptions"

**Claude (with skill):** Will implement provider discovery from models.dev, add the full auth system with credential storage, and enable 75+ providers with environment variable and stored credential support.

## Benefits

✅ **Use existing subscriptions**: Users leverage what they already pay for
✅ **No new API keys**: Supports OAuth, environment variables, and stored credentials
✅ **Production-ready**: Based on OpenCode's proven architecture
✅ **Secure**: File permissions, token refresh, input validation
✅ **Scalable**: Start simple, add features progressively
✅ **Well-documented**: Comprehensive guides for all providers

## Documentation Sources

This skill is based on comprehensive analysis of:
- OpenCode's authentication system (https://github.com/sst/opencode)
- models.dev provider registry (https://models.dev/api.json)
- AI SDK documentation (https://ai-sdk.dev)
- OAuth plugin implementations

All patterns are proven in production use by OpenCode.

## Extending the Skill

The skill is designed to be easily updated when new providers or authentication methods are added:

1. New OpenAI-compatible providers work automatically via models.dev
2. New specialized providers can be added to `references/providers.md`
3. New auth patterns can be added to `references/implementation.md`

## Future Enhancements

Potential additions (not yet tested):
- **Cline's free models**: Integration with Cline's free tier offerings
- **Qwen Code models**: Support for Qwen's code-specialized models
- **Kilo Code models**: Integration with Kilo's coding models

These features would follow the same authentication patterns established in this project.

## License

MIT License - See LICENSE file for details.

This project includes code and patterns derived from [OpenCode](https://github.com/sst/opencode) (MIT License).

Follow respective AI provider's terms of service and security best practices when implementing.
