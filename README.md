# 🏍️ إزاي تخلّي أي لعبة شكلها واقعي بـ Claude

<p align="center">
  <a href="#prompt"><img src="https://img.shields.io/badge/%E2%9A%A1%20GET%20THE%20PROMPT-COPY%20%26%20PASTE-F97316?style=for-the-badge" alt="خد الـ Prompt على طول" height="44"></a>
</p>

<p align="center"><b>👆 دوس على الزرار البرتقاني وهتروح للـ Prompt على طول — انسخه والصقه في Claude.</b></p>

طلبت من Claude لعبة، وطلعتلك مكعبات بلاستيك؟ «خليها واقعية» مش هتحلها.
اطلب كل تقنية **بالاسم**، واحدة واحدة، والشكل هيتغير قدامك.

![قبل وبعد](before-after.jpg)

> 💡 انسخ الـ Prompt زي ما هو والصقه.
>
> الصورة اللي على اليمين من نسخة الريل، ودي اتعمل فيها شغل زيادة وموديل متجهّز في Blender. نتيجتك هتختلف حسب لعبتك والموديل اللي بتستخدمه.

---

## 🔌 الأول: جهّز اللعبة

1. نزّل الملفات من زرار **Code** الأخضر فوق، بعدين **Download ZIP**.
2. افتح فولدر `starter` في Claude Code. جواه لعبة موتوسيكلات بسيطة شكلها بلاستيك. عندك لعبة Three.js بتاعتك؟ افتح الفولدر بتاعها هي.
3. قول لـ Claude: `Run this game on a local server and give me the link.`

لسه مش مسطّب Claude Code؟ الشرح الرسمي هنا: https://code.claude.com/docs

---

## 🎮 لعبتك مش موتوسيكلات؟

الـ Prompts مكتوبة على لعبة الموتوسيكلات. لو لعبتك مختلفة، ابعت الرسالة دي الأول، وClaude هيطبّق كل خطوة على لعبتك.

```text
Read the code of my Three.js game first. Work out what the player is, what the ground is, and what surrounds the player.

I will send you visual upgrades one at a time. They were written for a motorcycle on a city street.
Where they say motorcycle, road, street or buildings, use the matching part of my game instead.
Never change the controls, the speed, the collisions or the HUD. Tell me in five lines how the scene is built and what each word will match in my game, then wait for the first upgrade.
```

<a id="prompt"></a>

### ⚡ Prompt واحد شامل — انسخ والصق

مستعجل؟ ده بيعمل الست خطوات اللي في الريل ورا بعض.

```text
Upgrade the graphics of my Three.js game, one named technique at a time.

Read the code first and work out what the player, the ground and the surroundings are. Keep the theme of the game.

Do these in order. After each one, run the game, check the console, fix any error, and save a copy of the file before you start the next one:
1. Procedural instancing: build the world from code with InstancedMesh, thousands of copies, fewer than 150 draw calls.
2. PBR textures: CC0 colour, normal and roughness maps from Poly Haven, tiled in real metres, plus an environment map and ACES tone mapping.
3. Planar reflections: a mirrored half-resolution render of the scene in the ground, with a noise mask for puddles, roughness blur, Fresnel and small ripples.
4. Emissive bloom: match the mood, make only the real lights emissive, then add UnrealBloomPass with a small glow (strength about 0.3, radius 0.3, threshold 1) so signs stay readable and nothing else glows.
5. Volumetric light: soft additive light cones with moving noise under the lamps, and thicker fog.
6. Color grading: one last ShaderPass with teal shadows, warm highlights, an S-curve, a vignette and fine film grain. The G key turns it on and off.

Do not change the controls, the speed, the collisions or the HUD. If a step does not fit my game, tell me why and suggest the closest one. At the end, list what changed and the fps before and after.
```

**بيعمل إيه؟** بيمشي على الست تقنيات بالترتيب، ويراجع نفسه بعد كل واحدة.

**نصيحة:** الخطوة خطوة بتطلع أحسن، لأنك بتشوف وتصلّح قبل ما تكمّل.

---

## 💬 الـ 10 Prompts خطوة بخطوة

ابعتهم بالترتيب، واحد في كل مرة. شوف اللعبة بعد كل واحد قبل ما تبعت اللي بعده.

## 🏙️ 1. Procedural instancing

```text
Rebuild the scenery of this three.js game with procedural instancing.

- Replace the plain boxes along the road with a dense city street generated from code with a seeded random function: buildings of different heights and widths, window frames, ledges, pipes, fire escapes, AC units, street lamps, overhead cables and vertical signs with invented symbols (no real brands).
- Draw every repeated part with one THREE.InstancedMesh per part type, thousands of copies in total. Never create one mesh per window.
- The street must scroll and repeat with no visible pop-in and no gap: recycle it in chunks and hide the far end with fog that matches the sky colour.
- Keep simple flat colours for now. Materials come in a later step.

Do not change the controls, the speed, the collisions or the HUD. Done when there are at least 3,000 instances on screen, fewer than 150 draw calls (check renderer.info), and no console errors.
```

**بيعمل إيه؟** بيبني الشارع كله من الكود: عمارات وشبابيك ومواسير ويفط، آلاف النسخ من غير ما اللعبة تتقل.

**نصيحة:** «InstancedMesh» معناها إن الكارت بيرسم آلاف النسخ من نفس القطعة في مرة واحدة.

---

## 🧱 2. PBR textures

```text
Give this three.js game PBR textures so every surface looks like a real material.

- Download photo-scanned CC0 textures from Poly Haven (direct files: https://dl.polyhaven.org/file/ph-assets/Textures/jpg/1k/NAME/NAME_diff_1k.jpg, and the same with nor_gl and rough). Use asphalt_02 for the road, and factory_brick, concrete_wall_008 and damaged_plaster for the walls. Save them in assets/textures.
- Use MeshStandardMaterial with the colour, normal and roughness maps. Mark only the colour maps as sRGB. Set the tiling in real metres so one brick is the size of a brick, and turn anisotropy up to the maximum.
- Metal parts get metalness and scratches, glass gets low roughness, rubber stays matte. Add dirt and dark streaks under windows and ledges.
- Add an environment map (RoomEnvironment through PMREMGenerator, low intensity) so metal and glass have something to reflect. Use ACES filmic tone mapping.
- Set the light to a cold grey overcast evening, but keep everything clearly visible.

Do not change the controls, the speed, the collisions or the HUD. The page now loads files, so tell me the one command that starts a local server. Done when I can see bricks, cracks and scratches close to the camera, and no console errors.
```

**بيعمل إيه؟** بيبدّل الألوان السادة بخامات متصورة من الحقيقة: طوب، أسفلت، صدا وخرابيش.

**نصيحة:** الخامات من Poly Haven ومجانية. بعد الخطوة دي اللعبة محتاجة local server، فخلّي Claude يقولك الأمر.

---

## 💧 3. Planar reflections

```text
Make the road wet with planar reflections.

- Each frame, render the scene a second time from a camera mirrored under the road plane into a half-resolution render target, with the road hidden during that pass. Clip everything below the road.
- Sample that texture in the road material with screen-space projected coordinates. Keep the asphalt texture visible.
- Do not make a perfect mirror: use a noise mask so some areas are puddles (sharp, strong) and others are only damp (blurred, weak). Blur more with roughness, stretch the reflection vertically, and use Fresnel so it is stronger far away than under the camera.
- Distort it with the road normal map and small moving ripples.

Do not change the controls, the speed, the collisions or the HUD. Done when buildings, signs and vehicles appear upside down in the puddles, directly under the real ones, they move correctly when I steer, and there are no console errors.
```

**بيعمل إيه؟** بيخلّي الأسفلت مبلول، والعمارات والنور باينين مقلوبين في المية.

**نصيحة:** لو الانعكاس شكله مراية إزاز، قوله: make the puddles patchy and blur the damp areas.

---

## 🌃 4. Emissive bloom

```text
Turn this into a night scene lit by emissive bloom.

- Change the sky and the fog to dark blue-grey night and turn the sun and ambient light far down, but keep the road and the player readable.
- Use emissive materials for lights: about 20 percent of the windows (chosen at random per window, mostly warm, a few cold, different brightness), the signs, the street lamp heads, tail lights and headlights. All other windows stay dark.
- Add an EffectComposer with RenderPass, UnrealBloomPass and OutputPass (reuse the composer if there is one). Use HalfFloatType targets with 4x MSAA. Set the bloom threshold so only emissive things glow, never the walls or the road.
- Keep the glow small: start with bloom strength 0.3, radius 0.3 and threshold 1, and keep the emissive brightness only just above the threshold (windows and signs about 1.2 to 1.6, lamps and tail lights about 2). A light close to the camera must never turn into a white or coloured cloud, and the tail light must not tint the rider.
- Add warm pools of light on the road under the lamps, and a warm and a cool light that follow the player so it stands out.

Do not change the controls, the speed, the collisions or the HUD. Done when every light has a soft halo, the text on the nearest signs is still readable, the rider keeps their own colours, the lights show in the wet road, and there are no console errors.
```

**بيعمل إيه؟** بيقلبها ليل، وينوّر اليفط والشبابيك والكشافات بهالة ناعمة.

**نصيحة:** لو النور لسه زيادة، قوله: lower the bloom strength. ولو عايز هالة أكبر، قوله: raise it a little.

---

## 🔦 5. Volumetric light

```text
Add volumetric light so I can see the beams in the air.

- Put a soft cone of light under every street lamp and in front of every headlight: an open cone with a ShaderMaterial, additive blending, depthWrite off, brightest at the source, fading to zero at the end and at the edges (use the angle between the normal and the view so no hard outline shows). Draw them with InstancedMesh.
- Move slow 3D noise through the cones so they look like mist.
- Thicken the fog and give it a warm tint near the lamps and at the end of the street, so distant buildings fade in layers.
- Hide the cones from the reflection pass if they look wrong there.

Do not change the controls, the speed, the collisions or the HUD. Done when the beams are visible but thin, the player is never washed out, no cone has a hard edge, and there are no console errors.
```

**بيعمل إيه؟** بيخلّيك تشوف شعاع النور نفسه في الضباب.

**نصيحة:** الشعاع الخفيف أحلى. لو غطّى على اللاعب، قوله يقلّل الـ opacity للنص.

---

## 🎬 6. Color grading

```text
Add cinematic color grading as the last step of the image.

- Add one ShaderPass at the end of the EffectComposer, after bloom and after tone mapping, working on the final colours.
- In that shader: push shadows slightly to teal and highlights slightly to warm yellow, add an S-curve for contrast, a soft vignette, very light chromatic aberration only near the edges, and fine animated film grain.
- Keep black areas dark but not empty, and keep the player's own colour clean.
- Put all the values in one GRADE object at the top of the file so I can tune them. Pressing G turns the grade on and off so I can compare.

Do not change the controls, the speed, the collisions or the HUD. Done when the G key shows a clear before and after, nothing important is lost in black, and there are no console errors.
```

**بيعمل إيه؟** آخر لمسة: ألوان وتباين وحبيبات خفيفة زي الأفلام.

**نصيحة:** دوس G عشان تشوف قبل وبعد.

---

### الأربعة دول زيادة عن الريل 🎁

## 🏍️ 7. Real 3D model

```text
Replace the box player with a real 3D model from assets/bike.glb.

- Load it with GLTFLoader. Measure its bounding box, then scale it to a real size (a motorcycle is about 2.1 metres long), put its wheels exactly on the road and make it face away from the camera. Check the direction, do not guess it.
- Keep the materials that come with the file. Give the parts that are lights (red tail light, cyan rim tape) emissive materials so they glow. Make the wheels spin with the speed if they are separate parts.
- Use the same loaded geometry for the other vehicles, but repaint their colour, so the file loads only once.
- Keep the boxes on screen until the model has loaded, then swap. Add a soft contact shadow under each vehicle and keep the leaning animation.
- Move the camera so the player fills about a quarter of the screen height.

Do not change the controls, the speed, the collisions or the HUD. Done when the model stands on the road, leans the right way when I steer, shows in the wet road, and there are no console errors.
```

**بيعمل إيه؟** بيشيل الموتوسيكل المكعبات، ويحط موديل 3D حقيقي مكانه.

**نصيحة:** الموديل جاهز في `starter/assets/bike.glb`. لو لعبتك مختلفة، حط ملف glb بتاعك وغيّر الاسم في الـ Prompt. ولو الضل تحت الموتوسيكل طلع دايرة غامقة، قوله: make the contact shadow smaller and fainter, fading softly to nothing at the edge.

---

## 🌧️ 8. GPU particles

```text
Add rain and wheel spray with GPU particles.

- Rain: about 5,000 thin streaks in one LineSegments object. All the movement happens in the vertex shader from one time uniform. The streaks tilt more as the speed goes up, and the rain box follows the camera.
- Spray: one Points object behind the back wheel of each vehicle. Drops shoot up and back, fall, and fade out. The amount grows with speed. Soft round sprites, very low opacity, like mist, never like snow.
- Add small expanding rain rings on the wet road close to the camera.
- No per-particle work in JavaScript. Hide the particles from the reflection pass.

Do not change the controls, the speed, the collisions or the HUD. Done when it clearly rains, the spray never hides the player, and there are no console errors.
```

**بيعمل إيه؟** مطر، ورذاذ مية طالع من ورا العجل.

**نصيحة:** كل الحركة على كارت الشاشة، فمش بتتقّل اللعبة.

---

## 📷 9. Depth of field and motion blur

```text
Make the camera feel like a real film camera with depth of field and motion blur.

- Depth of field: use the scene depth texture. The player and the road around it stay perfectly sharp, buildings and signs further than about 25 metres go gradually soft, and bright lights turn into round bokeh. Keep the blur small.
- Motion blur: a radial blur from the vanishing point of the road that grows with speed. Mask the player so it always stays sharp.
- Speed feel: the field of view widens a little with speed, the camera shakes very slightly at top speed, and it leans a little with the player when steering.
- Put both before the bloom in the EffectComposer.

Do not change the controls, the speed, the collisions or the HUD. Done when the player is sharp at top speed while the edges of the screen streak, and there are no console errors.
```

**بيعمل إيه؟** بيخلّي الكاميرا زي كاميرا السينما: البعيد مغبّش، والسرعة باينة.

**نصيحة:** لو دوّختك، قوله: cut the motion blur in half.

---

## 📱 10. Adaptive quality

```text
Make this game run smoothly on a phone with adaptive quality.

- Measure the average frame time over one second. If the game runs under 50 fps, step the quality down one level. If it stays over 58 fps for five seconds, step it up one level. Never change level more than once every two seconds, and do not bounce between two levels.
- Levels change, in this order: pixel ratio (from 2 down to 1), reflection size, bloom resolution, number of rain particles, then depth of field off.
- When the size changes, resize the renderer, the composer and every render target. Nothing may flash or turn black.
- Reuse vectors and matrices in the loop, create nothing new per frame, and pause when the tab is hidden.
- Pressing P shows fps, quality level, draw calls and triangles.

Do not change the controls, the speed, the collisions or the HUD. Done when the P panel works, the picture looks the same on the highest level, and there are no console errors.
```

**بيعمل إيه؟** بيقيس سرعة اللعبة، ويقلّل الجودة لوحده لو الموبايل تعب.

**نصيحة:** خلّيه آخر واحد، بعد ما الشكل يعجبك.

---

## 🇪🇬 تقدر تكتبله بالمصري كمان

```text
اقرا كود اللعبة دي الأول، وهي Three.js. عايز الأرض تبقى مبلولة بـ planar reflections.
ارسم المشهد مرة تانية من كاميرا مقلوبة تحت الأرض، واستخدم الصورة دي في خامة الأرض.
متعملهاش مراية كاملة: حتت فيها مية واضحة، وحتت رطبة بس ومغبّشة، مع تموّج خفيف.
متغيّرش التحكم ولا السرعة ولا التصادم. ولما تخلص، شغّل اللعبة واتأكد إن مفيش errors.
```

## ⚠️ نصايح مهمة

- خُد نسخة من اللعبة بعد كل خطوة بتعجبك، عشان ترجعلها لو حاجة اتكسرت.
- متبعتش العشرة مرة واحدة. لو حصلت مشكلة مش هتعرف جت منين.
- لو حاجة طلعت غلط، ابعت لـ Claude صورة من الشاشة وقوله إيه اللي مش عاجبك بالظبط.
- النتيجة بتختلف من مرة للتانية. طبيعي تحتاج رسالة أو اتنين تصليح.
- ملف الموتوسيكل حجمه حوالي 21 ميجا، فهياخد شوية وقت على الموبايل.

## 🚀 الخلاصة

| قبل | بعد |
|---|---|
| «خليها واقعية» | اسم التقنية بالظبط |
| مكعبات سادة | شارع كامل من الكود |
| ألوان بلاستيك | طوب وأسفلت وصدا |
| نور واحد على كل حاجة | ليل ويفط وضباب |

## 🙏 حقوق الموديلات

موديل الموتوسيكل والسواق رخصتهم CC BY 4.0: تقدر تستخدمهم، بس لازم تكتب اسم أصحابهم. التفاصيل في [CREDITS.md](CREDITS.md).

---

لو استفدت، تابعني عشان فيه Prompts وأتمتة أكتر جاية 🔥

**Steven Ayman — Vida AI**
