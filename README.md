# Crawshrimp Codex Plugins

Codex plugin marketplace for Crawshrimp browser-operation skills.

## Install

```bash
codex plugin marketplace add howtimeschange/crawshrimp-codex-plugins --ref main
codex plugin add crawshrimp-skill@crawshrimp
```

Start a new Codex thread after installing so the skill list is refreshed.

## Included Plugins

- `crawshrimp-skill`: operate live webpages through the user's existing CDP 9222 browser session, prefer page-owned APIs and request paths over manual clicking, and finish workflows with evidence.

## Local Validation

```bash
python3 plugins/crawshrimp-skill/skills/crawshrimp-skill/quick_validate.py \
  plugins/crawshrimp-skill/skills/crawshrimp-skill
```
