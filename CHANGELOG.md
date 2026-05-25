# Changelog

## [1.1.0] — 2026-05-24

### Added
- LiteLLM live pricing integration — fetches model prices from the LiteLLM GitHub registry on startup and every 6 hours
- `/model-price` API endpoint — look up live pricing for any model by name
- `/pricing-status` API endpoint — reports LiteLLM fetch state (ready/loading/error) and model count
- `/refresh-prices` API endpoint — force re-fetch pricing data
- Automatic model price detection in Auto-detect, Project, and Daily modes
- Price override/auto toggle — lock prices manually or revert to auto-detected values
- `PricingStatus` and `LivePriceResult` TypeScript interfaces
- Pricing source status indicator in the Model Pricing panel (LiteLLM live / Preset fallback / unavailable)

### Fixed
- `encodeProjectPath` now handles Linux/macOS forward-slash separators — resolves "Project directory not found" error when entering Unix paths like `/workspace/my-project`
- Removed Google Fonts CDN dependency; replaced with system monospace font stack (offline-compatible)

## [1.0.0] — Original release

Original release by NightmareAway / kologram.
See: https://github.com/NightmareAway/cloudcli-plugin-token-cost-calculator
