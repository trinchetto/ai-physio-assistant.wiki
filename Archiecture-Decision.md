# Architecture Decisions

This page documents key architectural decisions and their rationale.

---

## ADR-001: LangChain for AI Agent Framework

**Date**: December 2024  
**Status**: Accepted

### Context
We needed an AI agent framework to power the exercise recommendation and routine creation features. Options considered:
- Google ADK (Agent Development Kit)
- PydanticAI
- LangChain / LangGraph

### Decision
Use **LangChain with LangGraph** for the agent implementation.

### Rationale
| Framework | Pros | Cons |
|-----------|------|------|
| Google ADK | Google ecosystem integration | Vendor lock-in, smaller community |
| PydanticAI | Type-safe, clean API | Newer, fewer integrations |
| LangChain | Largest ecosystem, multi-provider, extensive tooling | More verbose API |

LangChain was chosen for:
1. **Multi-provider support**: Easy switching between Gemini, OpenAI, Anthropic
2. **Mature ecosystem**: Well-tested, extensive documentation
3. **Community**: Largest community, most third-party integrations
4. **LangGraph**: Modern ReAct agent pattern via `create_react_agent`

### Consequences
- More dependencies than alternatives
- Need to keep up with LangChain API changes (v0.3+ has breaking changes)
- Access to LangSmith for tracing/debugging

---

## ADR-002: SDXL with SD 1.5 CPU Fallback

**Date**: December 2024  
**Status**: Accepted

### Context
Exercise illustrations need to be anatomically accurate and consistent. Options:
- External image APIs (DALL-E, Midjourney)
- Local Stable Diffusion XL
- Local Stable Diffusion 1.5

### Decision
Use **Stable Diffusion XL** as primary, with automatic fallback to **SD 1.5 on CPU**.

### Rationale
- SDXL produces higher quality 1024x1024 images with better anatomy
- Local generation avoids API costs and allows medical-specific prompts
- SD 1.5 fallback enables development/testing without GPU (512x512, faster)
- Fixed seeds ensure reproducible results

### Consequences
- Requires GPU for production-quality images
- CPU development is slower but functional
- Need to maintain prompt templates that work for both models

---

## ADR-003: YAML for Exercise Content

**Date**: December 2024  
**Status**: Accepted

### Context
Exercise definitions need to be human-readable, version-controlled, and easy to edit.

### Decision
Store exercise content as **YAML files** in `content/exercises/`, organized by body region.

### Rationale
- Human-readable and easy to edit
- Git-friendly for version control and review
- No database required during content development phase
- Easy migration to Firestore later

### Consequences
- No real-time updates (requires code deployment)
- Will migrate to Firestore for production multi-tenancy

---

## ADR-004: Multi-Provider LLM Support

**Date**: December 2024  
**Status**: Accepted

### Context
The AI agent needs an LLM backend. Different users may have different API access.

### Decision
Support **multiple LLM providers** via LangChain integrations:
- Google Gemini (default)
- OpenAI GPT-4
- Anthropic Claude

### Rationale
- Flexibility for users with different API access
- Ability to compare model performance
- No vendor lock-in
- Easy to add new providers

### Consequences
- Must test agent behavior across providers
- Different API key environment variables per provider
