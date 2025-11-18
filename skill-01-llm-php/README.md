# Skill 01 — LLM + PHP Integration (Laravel & WordPress)

## Goal

Be able to drop AI into any Laravel / WordPress project as a content assistant or helper.

### Deliverables

1. **Laravel AI Content Assistant**
   - Textarea + actions: Rewrite / Summarize / Expand.
   - Tone select: neutral / friendly / bold.
   - Service layer + logging.

2. **WordPress AI Blog Helper**
   - Settings page for API key + model.
   - Post editor meta box: title ideas, meta description, FAQs.

### Target Performance

After this sprint, I can:

- Add AI content tools to any Laravel app.
- Ship a WP editor-helper plugin.
- Handle API errors gracefully.
- Log requests/responses for debugging.

### Subskills

- LLM basics: chat vs embeddings, tokens, context window, temperature.
- PHP integration: Laravel Http client, `wp_remote_post`.
- Architecture: `AiClient`, `PromptBuilder`, config-driven prompts.
- UX/safety: clear errors, logging, and basic monitoring.

### Time Plan (~20 hours)

- Hours 1–2 — Setup
  - Create repo + structure.
  - Write this README.
  - Test API key.

- Hours 3–6 — Laravel core
  - Build config-driven `AiClient` + `/dev/ai-test`.
  - Blade UI (textarea, actions, tone).
  - Controller + `PromptBuilder` to call AI.

- Hours 7–8 — Logging / cleanup
  - Move classes into `App\\Services\\Ai\\...`.
  - Add `ai_logs` table.

- Hours 9–12 — WP plugin
  - Create `wp-ai-blog-helper`.
  - Settings page (API key/model).
  - Meta box + buttons + AJAX.

- Hours 13–16 — UX + hardening
  - Loading + error states.
  - “Use this” buttons.
  - Token/time display in Laravel UI.
  - Sanitize WP output; add `.env.example` and docs.

- Hours 17–20 — Docs + polish
  - Update README with setup, usage, screenshots.
  - Use `notes.md` for learnings.
  - Remove dead code, keep key TODOs.
