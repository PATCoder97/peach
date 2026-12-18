<!-- translated-from: docs/zh-CN/adr/0193-fork-vietnamese-and-browser-integration.md sha256:823c996be084 -->

# ADR-0193: Reuse upstream localization and container entry points in the fork

**English** · [简体中文](../zh-CN/adr/0193-fork-vietnamese-and-browser-integration.md)

Status: Accepted. Date: 2026-11-18 (renumbered during the upstream 0.65.0 sync).

## Context

Upstream provides complete English resources, i18next semantic keys, and consistent server messages. The old fork maintained a separate dictionary of Chinese source strings. Keeping both entry points duplicated translations and missed new upstream messages. The fork also needs a browser image that permits interaction with verification pages.

## Decision

- Use the upstream translation calls and English resources. Keep Vietnamese in the same `resources/locales/vi/` namespaces and remove the old dictionary and entry points.
- Fall back from missing Vietnamese keys to English, then Chinese, extending ADR-0156 in the fork.
- Preserve the legacy browser language selection until the user saves a choice in the new settings entry point.
- Keep the browser image as an optional target derived from runtime, inheriting the same UID/GID, data volume migration and privilege-dropping entry point.
- Keep the standard image as the default target and use a separate manual browser build and verification workflow.

## Consequences

Future upstream updates maintain Vietnamese resources and explicit browser extensions while reusing the upstream translation implementation. Localization, container builds, image publishing, and NAS acceptance have separate evidence. Synchronizing source code does not update a running container.

See [localization](../LOCALIZATION.md) and [browser image](../DOCKER_BROWSER.md).
