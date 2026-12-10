---
name: sudden
description: Use when the user wants Sudden integrated, configured, validated, or troubleshot in their codebase, or wants to analyze video playback with Sudden's standalone Playback Analysis script. This skill equips the agent to read the relevant Sudden docs, choose the right integration path for the codebase, implement it directly, and verify it.
---

# Sudden

Use this skill to implement Sudden or its standalone Playback Analysis in the user's codebase.

## Workflow

1. Open the [Sudden documentation sitemap](https://docs.sudden.network/sitemap.xml) to discover the current documentation set and identify the pages likely to be relevant.
2. Inspect the codebase before changing anything:
   - Is the request for standalone Playback Analysis or full Sudden peer-assisted delivery?
   - What framework or runtime does the app use?
   - Where is the app entry point or top-level layout?
   - Where does video playback happen, and what media format and delivery workflow does it use?
   - Does the app already use a service worker?
   - Where should Sudden configuration live in this project?
3. Identify any Sudden-specific values or onboarding inputs that the integration will likely need.
   - Check whether they already exist in config, env, or project secrets.
   - If they are missing, tell the user early which values are needed or likely needed.
4. Choose the relevant documentation path from the sitemap, using the documentation map below as a curated starting point:
   - standalone Playback Analysis
   - broad setup
   - framework-specific integration
   - service worker integration
   - configuration and onboarding requirements
   - security, privacy, content protection, and resource-use constraints
   - validation or troubleshooting
5. Read the relevant Sudden documentation pages before editing code.
6. Implement the integration directly:
   - Read the exact documentation pages needed before editing code.
   - Use the current package names, API names, config fields, and integration steps from the docs.
   - Reuse the project's existing config and env conventions instead of inventing a new pattern.
   - If a required value is still unavailable, wire the integration with a clear placeholder or env hook and call that out to the user.
7. Verify the result:
   - The implementation follows the documented integration path consistently.
   - Build, lint, and tests still pass when available.
   - If browser testing is available, use the documented smoke-test or validation steps.

## Documentation Map

Use the [Sudden documentation sitemap](https://docs.sudden.network/sitemap.xml) to discover the current set of pages. The routes below are curated starting points; read the relevant pages, then derive the exact implementation details from them.

### Primary integration pages

| Task | Primary doc | Also read |
| --- | --- | --- |
| Standalone Playback Analysis | https://docs.sudden.network/playback-analysis/ | Client ID; Security and privacy |
| First integration or broad setup | https://docs.sudden.network/getting-started/ | Compatibility; Framework-specific page; Service worker |
| JavaScript or TypeScript integration | https://docs.sudden.network/javascript-client/ | Service worker |
| React integration | https://docs.sudden.network/react-client/ | Service worker |
| Service worker integration | https://docs.sudden.network/service-worker/ | Getting started |
| Configuration and onboarding values | https://docs.sudden.network/client-id/ | Getting started |

### Validation and support pages

| Task | Doc | Use when |
| --- | --- | --- |
| Browser and capability limits | https://docs.sudden.network/compatibility/ | The agent needs compatibility boundaries or environment checks |
| Security, privacy, DRM, storage, and CSP boundaries | https://docs.sudden.network/security/ | The agent needs privacy disclosures, resource-use guidance, content-protection boundaries, or site security requirements. For data collection, see [Operational data and compliance](https://docs.sudden.network/security/#operational-data-and-compliance). |
| Smoke test and offload validation | https://docs.sudden.network/seeing-results/ | The agent needs rollout checks or wants to verify Sudden is active |
| Integration hygiene | https://docs.sudden.network/best-practices/ | The agent wants rollout or integration guidance |
| Troubleshooting | https://docs.sudden.network/troubleshooting/ | The agent is debugging low offload, CSP issues, or integration problems |
| Release notes | https://docs.sudden.network/release-notes/ | The agent needs recent changes |

## Guardrails

- Treat the documentation as the source of truth for package names, function names, props, config fields, and supported capabilities.
- Before integrating full Sudden peer-assisted delivery, confirm the browser and player requirements and check that the site serves HLS video on demand with immutable media segments. See the [Compatibility prerequisites](https://docs.sudden.network/compatibility/#prerequisites).
- Do not invent onboarding values or deployment-specific credentials.
- If a required Sudden value is missing, tell the user exactly what is missing, then integrate as far as possible with a clear placeholder or env hook if the value is still unavailable.
- For Playback Analysis only, use the standalone script path; do not initialize the full Sudden JavaScript client or install a service worker unless the user also asks for peer-assisted delivery.
- Keep the user's player and delivery path unchanged outside the Sudden integration itself.
- Prefer the smallest viable code change near the app root or entry point.
- Use only the documented production Sudden JavaScript client and services in every customer-managed environment, including previews and test sites; do not introduce undocumented endpoints or environment details.

## External Prerequisites

- Some Sudden integrations depend on onboarding values or configuration that may not already exist in the codebase.

If those values are not available, the agent should still wire the integration structure and clearly mark the exact missing dependency.
