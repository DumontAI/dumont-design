# Dumont Design - Agent context

Design system source of truth for Dumont products.

## Canon

- [DESIGN.md](DESIGN.md) - corporate brand
- `packages/ui/src/tokens.css` - base `@dumont/tokens`
- Airspace `docs/design-system/` - PRINCIPLES, APP-SURFACES, COMPONENTS, DENSITY

## Boundaries

- **Edit tokens and docs here.** Product repos (shipeezi-v2, lex, enzo) consume tokens; do not fork components into product repos.
- Shipeezi implementation reference: `repos/shipeezi-v2/apps/shipeezi/src/components/`
- Extraction target (later): `@dumont/ui-react`

## Rules for agents

- Semantic tokens over literal hex (`--color-accent`, not `#41b8b0` in components).
- HIG principles + Carbon token layers + Polaris admin patterns.
- Lex uses a **preset** on the same token system, not a separate design language.

## Do not

- Copy Shipeezi-specific business components into this repo without generalising them first.
- Introduce Stitches / `@zapala/tokens` (V1 only).

## GitHub

- `github.com/DumontAI/dumont-design`
