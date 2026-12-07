# BB AI UI Translator — Community Library

Official community library of **contextual AI translation guidelines** and **verified UI language packs** for the **AI UI Translator** (`bb-plugin-ai-translate`) BB plugin.

## Structure

- `guidelines/<iso>.json` — Contextual localization instructions injected into the user's AI prompt (applied by meaning & UI context, not rigid word-for-word replacement).
- `packs/<iso>.json` — Verified phrase-level UI translations (manual/community overrides).

## How Proposals & Reviews Work

1. **Automated Validation (`.github/workflows/validate-proposal.yml`)**:
   - Every community proposal issue (`translation-proposal` label) and PR touching `guidelines/*.json` or `packs/*.json` is validated against **official ISO 639-1** language codes. Invented/joke languages (like `"собачий язик"` or `"klingon"`) are rejected automatically here (note: users can still type any custom language locally inside their own plugin!).
   - Checks JSON schema, length limits, preserved `` `code` `` / `--flags` / URLs / `{0}` placeholders, and blocks prompt-injection attempts.
2. **Periodic & Consensus AI Review (`.github/workflows/ai-consensus-review.yml`)**:
   - Weekly (or when the maintainer comments `/review-proposals`), GitHub Actions gathers all open `validated` proposals, scores repeated community consensus, runs GitHub Models (`openai/gpt-4o-mini`) to deduplicate and refine contextual guidelines without breaking existing style, and opens a maintainer-reviewable Pull Request.
3. **Maintainer Fast-Track**:
   - Maintainers with repository push permissions can push distilled contextual rules directly to `main` from inside the BB plugin (`Ctrl + Shift + Click` → *Save & Submit Rule*).
