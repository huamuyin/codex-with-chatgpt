# Project continuity policy — permanently discontinue reliance on C2C

Effective 2026-12-06, the user's decision applies permanently to all projects and to every Main Chat, specialist Chat, Codex session, and future handoff for this project.

- Project work must never call, check, or depend on the C2C / Codex with ChatGPT connector. This covers workspace_info and connector health, permissions, and availability checks. Do not wait for recovery or ask the user to repair, reconnect, or reauthorize it.
- C2C health gates, connection failures, C2C transport, USER_INTERMEDIATE_RELAY, and C2C degraded mode are prohibited as task prerequisites. Proceed within existing authorizations. Connector unavailability must never stop, suspend, degrade, or block project work.
- ChatGPT Main / the project Chat provides architecture, professional judgment, task planning, instructions for Codex, and independent review. The user works directly in local Codex for implementation. Project task files, deliverables, and GitHub governance records support ordinary written handoffs without C2C message transport.
- This policy supersedes C2C health gates, failure-based blocking, and recovery requirements in earlier governance, task, and handoff documents. Retain historical records and audit evidence as history.
- This policy governs project workflows. Existing repository write, data protection, and business authorization boundaries still apply. This decision grants no authority to delete or rewrite connector product implementation, business source code, data, reports, databases, tests, deliverables, configuration, or other historical assets.
