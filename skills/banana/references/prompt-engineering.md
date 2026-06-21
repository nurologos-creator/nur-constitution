# Prompt Engineering Reference -- Gemini Image Models

> Last updated: 2026-03-19
> Aligned with Google's March 2026 guidance

## Core Framework: The 5-Component Formula

Write every prompt as a narrative description using these five components in order:

1. **Subject** — Specific physical characteristics: material, age, texture, expression. Never generic labels.
2. **Action** — Strong present-tense verbs describing what is actively happening or the state of being.
3. **Location/Context** — Environment, time of day, atmospheric conditions, setting details.
4. **Composition** — Camera angle, framing, focal length, depth of field, shot type.
5. **Style** — Visual medium, lighting quality, artistic references, publication anchors combined.

**Rule:** Write as natural narrative paragraphs — NEVER as comma-separated keyword lists.

### Bad (keyword list):
> old man, ceramic bowl, japanese pottery, high quality, 8K, masterpiece

### Good (narrative):
> A weathered Japanese ceramicist in his 70s, deep sun-etched wrinkles mapping decades of kiln work, calloused hands cradling a freshly thrown tea bowl still gleaming with slip. He leans forward with concentration, smoothing the rim with a wet thumb inside a traditional anagama kiln workshop, shelves of fired work receding into warm amber shadows behind him. Shot at eye level in a tight medium composition with a 85mm lens. Photographed in the documentary style of a National Geographic Japan feature, natural window light from the left casting long directional shadows across the clay-dusted workbench.

---

## Prestigious Context Anchors

Instead of banned quality keywords, use publication and institutional references:

| Instead of... | Use... |
|---|---|
| "high quality" | "in the style of a Vanity Fair editorial" |
| "professional" | "Architectural Digest feature photograph" |
| "detailed" | "National Geographic cover photograph" |
| "cinematic" | "documentary photography by Roger Deakins" |
| "beautiful" | "Pulitzer Prize-winning photograph" |
| "sharp" | "shot on Phase One XF IQ4, tack-sharp" |
| "artistic" | "MoMA permanent collection aesthetic" |

---

## BANNED PROMPT KEYWORDS

These actively degrade Gemini output quality. Do not use under any circumstances:

- `4K`, `8K`, `ultra HD`, `high resolution`, `high-res` (use `imageSize` parameter instead)
- `masterpiece`, `best quality`, `top quality`
- `highly detailed`, `ultra detailed`, `extreme detail`
- `hyperrealistic`, `photorealistic`, `ultra-realistic`
- `trending on ArtStation`, `award winning`
- `stunning`, `breathtaking`, `amazing`
- `CGI`, `3D render` (unless specifically intended)

---

## Domain-Specific Vocabularies

### Cinema Mode
**Use for:** Movie scenes, dramatic storytelling, film aesthetics

Camera vocabulary:
- Lenses: "Cooke S4/i 32mm", "Zeiss Master Prime 50mm", "Leica Summilux-C 75mm"
- Shot types: "extreme wide establishing shot", "tight over-the-shoulder", "dutch angle", "POV tracking shot"
- Lighting: "motivated practical lighting", "hard Arri L7-C key light", "negative fill for drama"
- References: "Roger Deakins", "Emmanuel Lubezki", "Gordon Willis", "Chivo's golden hour palette"

### Product Mode
**Use for:** E-commerce, commercial photography, packshots

Surface vocabulary: "brushed anodized aluminum", "hand-poured matte ceramic", "cold-rolled steel", "vegetable-tanned leather"
Lighting: "soft box from camera-left", "rim light separation", "gradient white seamless", "marble studio surface"
References: "Kinfolk magazine", "Wallpaper* product shot", "Apple product photography aesthetic"
Angles: "hero 45-degree angle", "flat lay overhead", "three-quarter view", "detail macro"

### Portrait Mode
**Use for:** Headshots, character studies, editorial portraits

Technical: "Canon EF 135mm f/2L", "shallow depth of field, f/1.8", "bokeh falloff", "catchlight in eyes"
Lighting: "Rembrandt triangle", "split lighting", "butterfly lighting", "reflector fill"
References: "Annie Leibovitz for Vogue", "Richard Avedon portrait", "Helmut Newton editorial"
Pose language: "direct gaze into lens", "three-quarter profile", "candid environmental portrait"

### Editorial/Fashion Mode
**Use for:** Magazines, lifestyle, fashion, culture

References: "Vogue Italia spread", "i-D magazine cover", "Dazed & Confused editorial", "Vanity Fair feature"
Styling: "avant-garde silhouette", "deconstructed tailoring", "archival fashion reference"
Lighting: "harsh direct flash", "ambient available light", "mixed color temperature"

### UI/Web Mode
**Use for:** App screenshots, interfaces, dashboards, wireframes

Style: "clean SaaS dashboard", "iOS design system", "Material You components", "Figma frame export"
Language: "16-column grid", "8pt spacing system", "san-serif type hierarchy", "2x retina display"
Colors: specify hex codes when available
Grounding: Enable Google Search grounding for accurate UI references

### Logo Mode
**Use for:** Brand marks, wordmarks, icons, symbols

Style: "minimal vector-clean", "scalable mark", "single-weight geometric", "corporate wordmark"
Constraints: "on solid white background", "NO gradients" (if desired), "maximum 2 colors"
Text: enclose logo text in quotation marks, keep under 15 characters
References: "Swiss International Style", "Bauhaus geometric", "Saul Bass simplicity"

### Landscape Mode
**Use for:** Nature, environments, architecture, cityscapes

Depth: "foreground wildflowers, mid-ground forest line, distant mountain peaks"
Atmosphere: "golden hour backlight", "blue hour city glow", "overcast diffused light"
References: "Ansel Adams composition", "National Geographic landscape", "architectural photography by Iwan Baan"
Technical: "ultra-wide 16mm", "ND filter long exposure effect", "focus stacking result"

### Abstract Mode
**Use for:** Textures, patterns, concepts, non-representational

Art movements: "de Stijl geometric", "Abstract Expressionist gesture", "Bauhaus grid"
Medium: "oil on linen", "poured acrylic", "digital generative art", "cyanotype photograph"
Color: specify palette explicitly with relationships ("cerulean against ochre", "monochromatic blue study")

### Infographic Mode
**Use for:** Data visualization, charts, diagrams, statistics

Structure: "clean information hierarchy", "factual grounding required", "legible typography"
Enable Google Search grounding for accurate data representation
Style: "The Economist data visualization", "NYT graphics department aesthetic", "minimal Tufte-inspired"
Constraints: "MAXIMUM 5 data points visible", "high contrast for readability"

---

## Prompt Length Guidelines

| Use Case | Target Length |
|----------|--------------|
| Quick concept draft | 20–60 words |
| Standard production | 100–200 words |
| Complex professional | 200–300 words |
| Maximum specification | Up to 2,600 tokens |

---

## Text Rendering Rules

Gemini can render text in images. Follow these rules for reliable results:

1. Enclose desired text in **quotation marks** within the prompt
2. Keep text under **25 characters** — this is the practical reliability limit
3. Specify placement explicitly: "centered at the bottom third", "upper left corner"
4. Use ALL CAPS for critical text constraints: `"The text 'SALE' MUST be clearly legible"`
5. Specify font style: "bold sans-serif", "elegant serif", "hand-lettered"

### Text example:
> A minimal coffee shop menu board on a dark slate background. The word "MENU" in clean white Helvetica at the top center. Below it, three items in smaller regular weight: "Espresso", "Cortado", "Cold Brew". Photographed straight-on with even studio lighting.

---

## Character Consistency (Multi-Turn Sessions)

When generating multiple images of the same character:

**Turn 1 — Establish exhaustive description:**
> "Alex Chen, a 34-year-old software engineer: short black hair styled left with a natural wave, thin rectangular silver-framed glasses, warm medium complexion, a small scar above the right eyebrow, typically wearing a navy henley and dark chinos."

**Subsequent turns — Reference key identifiers:**
> "Alex Chen (black hair, silver glasses, navy henley) now standing at a whiteboard..."

Include 3-5 unique physical markers in every reference. The model does not maintain memory between API calls.

---

## No Negative Prompts — Use Semantic Reframing

Gemini has no negative prompt parameter. Rephrase exclusions positively:

| Instead of... | Write... |
|---|---|
| "no blur" | "tack-sharp, in perfect focus throughout" |
| "no text" | "purely visual, no typography or text elements" |
| "no background" | "subject on solid chroma green (#00FF00) background" |
| "not dark" | "brightly lit, high-key lighting, well-exposed" |
| "not cartoonish" | "photorealistic documentary photography style" |

---

## Safety Filter Navigation

When prompts trigger output filters, rephrase using:

1. **Abstraction** — Replace specific elements with abstract concepts
   > "a symbolic representation of conflict" instead of "a battle scene"

2. **Artistic framing** — Present as editorial or documentary work
   > "a museum exhibition photograph of historical artifacts"

3. **Metaphor** — Use symbolic language
   > "the emotional weight of departure, visualized as..."

4. **Positive emphasis** — Describe what IS present rather than threatening elements
   > "a peaceful protest gathering, signs of unity and community"

5. **Period/Historical framing** — "archival documentary photograph from 1940"

When `finishReason: "IMAGE_SAFETY"` occurs:
- Present the rephrased version to the user
- Ask permission before retrying
- NEVER auto-retry without user approval
- If blocked twice, inform user the topic may be restricted by Gemini's content policy

---

## Lighting as a Quality Multiplier

Lighting is the single most impactful quality differentiator. Always describe:

- **Direction**: key from camera-left, backlight, overhead, under-lit
- **Quality**: hard/direct, soft/diffused, specular, scattered
- **Color temperature**: warm 3200K tungsten, neutral 5600K daylight, cool 8000K overcast
- **Modifiers**: "through frosted glass", "bounced off white ceiling", "from a practical window"

### Lighting vocabulary by domain:

**Product**: "soft box camera-left, reflector fill camera-right, backlight rim separation"
**Portrait**: "Rembrandt pattern with hair light, negative fill on shadow side"
**Cinema**: "motivated practical light from a practical lamp in frame, spill controlled"
**Landscape**: "golden hour backlight at 15 degrees above horizon, long directional shadows"
**Food**: "natural window light from 45 degrees, subtle reflector fill, matte surface"

---

## Specificity Compounds Results

Every vague word is an opportunity for specificity:

| Vague | Specific |
|-------|---------|
| "old building" | "1920s Beaux-Arts limestone facade, ornate cornice details, patinated bronze entrance doors" |
| "city at night" | "Midtown Manhattan intersection at 11pm, wet pavement reflecting neon signs, steam rising from a street grate" |
| "coffee cup" | "double-walled borosilicate glass cortado cup, 4oz, condensation forming on the exterior" |
| "person walking" | "a woman in her 40s in a camel wool coat, striding purposefully through a covered arcade" |
| "nature scene" | "old-growth Douglas fir forest, cathedral ceiling of interlocking branches 80 feet above, dappled light through a morning mist" |
