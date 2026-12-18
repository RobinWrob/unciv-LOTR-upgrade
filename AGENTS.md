# Unciv Middle-earth Legendarium Mod Guardrails
1. Never invent Unciv `unique` strings. Every unique MUST match syntax verified in `reference/unciv-uniques/` or `reference/unciv-base-jsons/`.
2. Never touch `reference/` files. Read-only inspiration and schema verification only.
3. All JSON must be strictly valid (no broken commas, no missing cross-references to techs, resources, units, or replaced buildings).
4. Every faction must have: 1 specialized unit (or 2 if one is extremely special & capped/resource-gated), at least 1 special/alternative building, and 2–3 active thematic powers/bonuses.
5. Keep all names, city lists, leaders, colors, and Civilopedia entries 100% Middle-earth themed.
6. Run the Python/Node validation script after every batch before declaring a phase complete.