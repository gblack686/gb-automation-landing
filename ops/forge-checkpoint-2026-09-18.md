# Forge website integration checkpoint

Saved at Greg's request on 2026-09-18. Companion Forge source and approved homepage plan are saved in gbautomation commit `b6bcb846e`.

This branch preserves the earlier local static Forge integration: eight verified public assets, the intake link, saved-design rewrites, sync script, and local preview configuration. Its website base is `7ce1410e8d597cd62f865636390ef661de703b12`.

This is not the revised homepage implementation. The approved homepage should be built separately from the current particle-site base `fed68fa59a76c8644ef3437f4c179babde0b1abf`, preserving the AI developer hero. The future Loom placeholder belongs inside that hero directly under the subtitle. The separate website-copy draft remains untouched.

Validation for this checkpoint:

- `npm run build`: pass, 3,719 modules, with existing bundle-size and browser-data warnings.
- Eight public asset hashes match `public/forge/build-receipt.json`.
- No deployment, push, merge, new email or model call performed.

Public Forge hosting, API mapping and hosted acceptance remain pending. Do not merge this older-base checkpoint as the final homepage release.
