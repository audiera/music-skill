# Audiera Music Skill

This repository contains the `audiera-music` skill.

## Capability

Use this skill to generate complete songs with vocals from lyrics or inspiration.

**Endpoints:**
- `POST https://ai.audiera.fi/api/skills/music`
- `GET https://ai.audiera.fi/api/skills/music/{taskId}`

## Configure

Provide your API key as:

```bash
export AUDIERA_API_KEY="sk_audiera_your_key_here"
```

Recommended scope:
- `music_generate`

## Support

- Website: https://ai.audiera.fi
- Issues: https://github.com/audiera/music-skill/issues
