# Digital Daily Codex Skills

This repository contains two Codex skills for creating Korean digital finance daily briefs.

## Skills

- `digital-daily-curator`: Curates important same-day digital finance news candidates from Naver News finance articles.
- `digital-daily`: Writes the final Korean 『디지털 데일리』 brief from selected URLs using the bundled editorial template.

## Install

Copy the skill directories into your Codex skills directory:

```sh
mkdir -p ~/.codex/skills
cp -R skills/digital-daily ~/.codex/skills/
cp -R skills/digital-daily-curator ~/.codex/skills/
```

Restart Codex after copying the skills if they do not appear immediately.

## Typical Workflow

1. Use `$digital-daily-curator` to select article candidates from the Naver News finance section.
2. Pass the selected URLs to `$digital-daily` to generate the final daily brief.

The skills create local `history/` folders while running. Those runtime histories are user-specific and are intentionally excluded from this repository.
