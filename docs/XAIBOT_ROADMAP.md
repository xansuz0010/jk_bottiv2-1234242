# XAIBOT Roadmap (branch: feature/xansuz-ai-bot)

This branch will host the XAIBOT development: phased work on config, localization, menu, fallback chat, personality, emotion, atmosphere, banter, gameplay profiles, Groq preparation, diagnostics and docs.

Phases:
- Phase 0: Repository analysis (structure, init flow, commands, chat hooks).
- Phase 1: Gap analysis (compare repo vs XAIBOT vision).
- Phase 2: Development roadmap & staged implementation.
- Phase 3: Incremental implementation per roadmap with verification steps after each stage.

Key goals:
- Turkish default language, English optional
- Localized ASCII-safe menu (P-bind support)
- AI chat + local fallback
- Groq key preparation (Base64 loader, no network calls yet)
- Personality, emotion, atmosphere, banter systems
- Gameplay profile architecture and diagnostics
- Keep XAIBOT features toggleable and reversible
- Preserve original jk_botti behavior when XAIBOT is disabled
