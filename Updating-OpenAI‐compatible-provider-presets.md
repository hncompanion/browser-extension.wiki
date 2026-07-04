## Updating OpenAI-compatible provider presets

### How it works

The provider presets shown in the extension's settings page are **hand-maintained**, not generated. The single source of truth is `src/lib/openai-compatible-providers.js` — a curated catalog of OpenAI-compatible services (OpenRouter, Groq, Together, …), each with its base URL, API key requirements, docs links, and a short list of suggested models.

[[models.dev](https://models.dev/)](https://models.dev) is used as a **build-time validator only**. The script `scripts/providers.js` fetches `https://models.dev/api.json` and cross-checks our catalog against it. The extension never contacts models.dev at runtime, and host permissions stay checked in.

```
pnpm providers:check        # runs: node scripts/providers.js --check
```

This runs in CI as part of the release workflow (`.github/workflows/release.yml`), so a stale or invalid catalog blocks a release.

### What the check validates

For every preset:
- Unique preset id, `apiSurface` must be `chat-completions` (the only surface the runtime supports)
- The `baseURL` origin must be listed in `OPENAI_COMPATIBLE_PERMISSION_ORIGINS` in `src/lib/host-permissions.js` (which feeds the manifest's optional host permissions)
- `keysUrl` / `docsUrl` are valid URLs
- Suggested models have an id, a name, `context ≥ 8192`, positive `output`, and don't look like non-chat models (embeddings, vision, TTS, etc.)

For presets with a `modelsDevId`, additionally against models.dev:
- The provider exists there, and if models.dev publishes an `api` URL, its origin matches our `baseURL` (catches endpoints that moved)
- Every suggested model exists under that provider, is a sane text-chat model (text in/out, big-enough context), and isn't Responses-API-only

Presets with `modelsDevId: null` (e.g. purely local/custom entries) skip the models.dev checks and get only the structural validation.

### How to update the presets

1. Edit `src/lib/openai-compatible-providers.js`:
   - **New model suggestion:** add `{id, name, context, output}` to the provider's `suggestedModels`. Keep the list short and curated — these are examples, not an exhaustive list; users can always type any model id. Use the exact model id and limits from the provider's entry on models.dev.
   - **New provider:** add a preset object. Set `modelsDevId` to the provider's key in models.dev (check `https://models.dev/api.json`), or `null` if it isn't covered there. Also add the base URL's origin to `OPENAI_COMPATIBLE_PERMISSION_ORIGINS` in `src/lib/host-permissions.js` — the manifest picks it up from there.
2. Run `pnpm providers:check` and fix anything it reports.
3. Run the unit tests (`tests/openai-compatible-providers.test.js`).
4. Sanity-check the settings page in a dev build: the new preset/models appear in the Service dropdown and the model combobox.

### When the CI check fails on an untouched catalog

That usually means the world changed, not the code: a provider moved its endpoint, or retired a model we suggest. Read the specific complaint, then update the catalog (swap in a current model, fix the base URL and its host-permission origin) rather than suppressing the check.

---

Want me to also drop this into the repo (e.g. `docs/agents/` or a `docs/` page) so it's versioned alongside the code, or are you keeping it wiki-only?