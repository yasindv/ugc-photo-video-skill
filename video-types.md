# Video types and recipes

Each recipe = photo step + JSON fields to emphasize. Base JSON keys used everywhere:
`description, style, model, product, camera, lighting, environment, audio, motion_rules, duration, ending, keywords` (+ `dialogue` when speaking).

## Base JSON skeleton (adapt per type)
```json
{
  "description": "[what happens, product unchanged]",
  "style": "[realistic UGC | cinematic CGI | minimalist studio]",
  "model": {"gender": "[gender]", "age": "[age]", "expression": "natural, friendly", "motion": "blinking, small head movements"},
  "product": {"appearance": "exactly as uploaded image, all text/logo/colors unchanged", "motion": "[how it moves]"},
  "dialogue": {"spoken_text": "[dialogue]", "tone": "casual, authentic"},
  "camera": {"aspect_ratio": "9:16", "movement": "[handheld | slow zoom | orbit]"},
  "lighting": "[natural window | soft studio]",
  "environment": "[location]",
  "audio": {"music": "[none|soft]", "sfx": "[ambience]"},
  "motion_rules": "smooth, physics-based, product label always readable",
  "duration": "8 seconds",
  "ending": "[final frame]",
  "keywords": ["UGC", "9:16", "realistic"]
}
```
Remove `model`/`dialogue` for no-model CGI. Remove `dialogue` for silent videos.

## 1. Beauty / cosmetics
- Photo (with model): replace the item in the model's hand with the user's product; keep product identical; vary the face slightly but realistic; studio lighting; subtle gradient/shape overlays; 9:16.
- Photo (no model): product alone in a luxury minimalist studio, props matched to product (marble, glass, leaves, fabric), sharp highlights, soft shadows.
- Video with voice: model looks at product, then at camera, says the line. Video without voice: slow float/rotate/zoom; surrounding elements (water, leaves, chips) drift naturally.
- Sub-style: water drops / splash around the product.

## 2. Jewelry
Variants: worn on neck (close-up), on mannequin, 360 rotation, earrings. Focus on sparkle, slow gaze or head turn for worn pieces, smooth orbit for 360. Keep gemstones and metal tone unchanged.

## 3. Clothing
- UGC showcase: model wearing the uploaded cloth, bedroom/studio daylight, handheld phone feel, turns side to side, says the line.
- UGC vlog: front-camera selfie style, imperfect framing, talking to lens.
- Others: walking clip, "flying" CGI reveal. Cloth design/logo/size must not change.

## 4. Perfume, bottles, cans, packets (product-only)
Perfume: mist aura, cloud movement, glass reflections. Cans/bottles: cinematic hero shots, condensation, slow orbit. Graphical: floating ingredients/elements around the product. Use clean product images with little text.

## 5. CGI ads (big concept)
Product on a skyscraper, mountain, parachute/helicopter drop, product emerging from a slider, brand name in sky with clouds, giant product in a street, billboard in a city, unrolling poster. One bold visual idea, cinematic camera, ends on a clear product/logo hero frame.

## 6. Viral brand-style (JSON only, no photo step)
Short JSON of: description (sequence of 3 beats), style, camera (move > move > move), lighting, environment, motion (a > b > c), ending (logo/product visible), audio (music + sfx), text_overlay. Keep under 1000 characters for Google Vids. For the user's own brand or fictional brands.

## Quick variation axes
location . time of day . weather . camera path . mood (luxury/playful/futuristic) . model type . props . color palette . speed (slow-motion vs energetic)
