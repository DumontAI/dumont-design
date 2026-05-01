# Dumont Design

> AI design tool for Dumont Inc. — prompt to prototype, slides, PDF.  
> Local-first · BYOK · multi-model · runs on your Mac.

Forked from [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) (MIT).

---

## Brand

| Token | Value | Usage |
|-------|-------|-------|
| Navy | `#17355a` | Primary dark, headers, text |
| Teal | `#41b8b0` | Accent, CTAs, interactive |
| White | `#ffffff` | Text on dark, surfaces |
| Black | `#000000` | Body text |
| Heading font | DM Sans 600 | Titles and labels |
| Body font | DM Sans 400 | Prose and UI |
| Mono font | DM Mono 400 | Code, cost readouts |

---

## What it does

Turn a natural-language prompt into a polished artifact — locally, with the model you already use.

- Prompt → interactive HTML prototype
- Prompt → PDF-ready slide deck
- Prompt → marketing asset
- BYOK: Anthropic, OpenAI, Gemini, DeepSeek, Ollama, or any OpenAI-compatible endpoint
- Local-first: no cloud account, no telemetry, data stays on your laptop

---

## Quickstart

```bash
# Clone and install
git clone https://github.com/DumontAI/dumont-design.git
cd dumont-design
pnpm install

# Run in development
pnpm dev
```

### Configure with Ollama (local, zero-cost)

1. Launch the app with `pnpm dev`
2. Open Settings → Provider
3. Select **Custom / OpenAI-compatible**
4. Set base URL: `http://localhost:11434/v1`
5. Set API key: `ollama`
6. Set model: `gemma4:26b`

Config is stored at `~/.config/dumont-design/config.toml`.

---

## Build

```bash
pnpm build          # build all packages + Electron app
pnpm typecheck      # TypeScript type check
pnpm test           # run all unit tests
pnpm lint           # Biome lint
pnpm lint:fix       # Biome lint + autofix
```

### Development commands

```bash
pnpm dev            # start Electron in dev mode (hot reload)
pnpm docs:dev       # start VitePress docs site
pnpm changeset      # create a changeset for versioning
```

---

## Architecture

```text
apps/
  desktop/           # Electron shell — main process, renderer, preload
packages/
  core/              # Agent orchestration, prompts, design tools
  providers/         # pi integration and provider compatibility shims
  runtime/           # Sandbox renderer and preview runtime
  ui/                # Dumont UI tokens and components
  artifacts/         # Artifact schemas and bundle formats
  exporters/         # PDF / PPTX / ZIP exporters (lazy-loaded)
  templates/         # Built-in starter templates
  shared/            # Shared types, utils, schemas
  i18n/              # Internationalisation (en, zh-CN, pt-BR)
website/             # VitePress documentation site
```

**Stack:** Electron · React 19 · Vite · Tailwind v4 · TypeScript (strict) · Zustand · Radix UI  
**Build:** Turborepo · pnpm · Biome · Vitest · Playwright  
**Agent runtime:** pi-coding-agent / pi-ai (BYOK, no bundled model)

---

## Configuration

Config lives at `~/.config/dumont-design/config.toml` (mode 0600 — keys stored locally, never uploaded).

Logs on macOS: `~/Library/Logs/dumont-design/main.log`

---

## License

MIT — see [LICENSE](./LICENSE).  
Built on [Open CoDesign](https://github.com/OpenCoworkAI/open-codesign) by OpenCoworkAI Contributors.  
Dumont Design modifications © 2026 Dumont Inc.
