# AGENTS.md; color-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Colour science leaf (L0): linear sRGB core, Oklab/OkLCH gamut mapping, WCAG 2.1 AA contrast, neutral-named perceptual lightness contrast, Brettel-Vienot CVD simulation, deterministic quantisation. The numeric base under theme-kit (ADR-0004 §2). Added 2026-10-18.

| Registry | |
|---|---|
| area | ui |
| status | support |
| crates.io | `color-kit` |
| site | https://color-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Crate manifest | `Cargo.toml` |
| Implementation | `src/` |
| Tests | `tests/` |
| Supply-chain audit config | `supply-chain/config.toml` |
