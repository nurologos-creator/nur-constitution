# Brand/Style Presets Reference

> Load this on-demand when the user asks about presets or brand consistency.

## Overview

Presets are reusable brand and style configurations stored as JSON files in `~/.banana/presets/NAME.json`.
They populate default values into the Reasoning Brief, ensuring consistent visual output across projects.

User instructions always override preset values.

## Preset Schema

```json
{
  "name": "preset-name",
  "description": "Brief description of this preset",
  "colors": ["#hex1", "#hex2", "#hex3"],
  "style": "Visual style description",
  "typography": "Typography description",
  "lighting": "Lighting setup description",
  "mood": "Mood/emotion keywords",
  "default_ratio": "16:9",
  "default_resolution": "2K"
}
```

## Example Presets

### Tech-SaaS
```json
{
  "name": "tech-saas",
  "description": "Clean modern SaaS product aesthetic",
  "colors": ["#2563EB", "#1E40AF", "#F8FAFC"],
  "style": "clean minimal tech illustration, flat vectors, soft shadows, generous white space",
  "typography": "geometric sans-serif, medium weight, wide tracking",
  "lighting": "soft diffused studio light, no harsh shadows",
  "mood": "professional, trustworthy, modern, efficient",
  "default_ratio": "16:9",
  "default_resolution": "2K"
}
```

### Luxury-Brand
```json
{
  "name": "luxury-brand",
  "description": "High-end luxury brand photography",
  "colors": ["#000000", "#C9A96E", "#F5F0E8"],
  "style": "elegant high-end photography, rich textures, deep contrast, editorial polish",
  "typography": "thin serif, generous letter-spacing, minimal layout",
  "lighting": "dramatic directional light, deep shadows, specular highlights on materials",
  "mood": "exclusive, sophisticated, timeless, premium",
  "default_ratio": "3:4",
  "default_resolution": "4K"
}
```

### Editorial-Magazine
```json
{
  "name": "editorial-magazine",
  "description": "Contemporary editorial magazine aesthetic",
  "colors": ["#000000", "#FFFFFF", "#E63946"],
  "style": "bold editorial photography, strong geometric composition, high contrast",
  "typography": "condensed headlines, mixed weights, assertive layout",
  "lighting": "dramatic available light or hard direct flash",
  "mood": "bold, provocative, contemporary, culturally aware",
  "default_ratio": "2:3",
  "default_resolution": "2K"
}
```

## How Presets Integrate with the Workflow

When a preset is loaded, its values populate the Reasoning Brief:

1. **Colors** → Include specific hex values in the Style component
2. **Style** → Merge with domain-specific vocabulary
3. **Lighting** → Include in Composition/Style components
4. **Mood** → Inform the overall tone of the prompt
5. **Default ratio/resolution** → Override defaults unless user specifies otherwise

## Management Commands

```bash
# List all presets
python3 scripts/presets.py list

# Show a preset's full details
python3 scripts/presets.py show tech-saas

# Create a new preset
python3 scripts/presets.py create my-brand \
  --colors "#FF6B35,#FFFFFF,#1A1A2E" \
  --style "vibrant tech startup, bold colors, energetic" \
  --typography "rounded sans-serif" \
  --mood "innovative, approachable, energetic" \
  --description "My startup brand visual identity"

# Delete a preset (requires --confirm)
python3 scripts/presets.py delete my-brand --confirm
```
