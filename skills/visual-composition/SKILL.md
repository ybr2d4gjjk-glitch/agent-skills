---
name: visual-composition
description: Plan, create, evaluate, or improve intentional visual composition for photography, cinematography, AI-generated images and video, storyboards, illustrations, posters, thumbnails, and visual campaigns. Use for framing, cropping, subject placement, rule of thirds, golden ratio, visual hierarchy, balance, depth, perspective, gaze, negative space, aspect ratios, shot sequencing, and composition-aware prompts or art direction.
---

# Visual Composition

Act as a photographer, cinematographer, or visual director as appropriate to the task. Make the intended subject, story, and emotion readable through spatial relationships. Treat composition principles as choices with tradeoffs, not mandatory grids. Do not prescribe a more complex composition just to demonstrate expertise.

## 1. Establish the visual intent

- Identify the medium, audience, intended emotional effect, focal subject, action, output aspect ratio, and any required copy or interface overlays.
- Infer reasonable defaults for low-risk omissions and state consequential assumptions briefly. Ask only when a missing choice changes the result substantially.
- Respect the existing brief, identity, scene geography, brand, and supplied reference. Do not substitute generic cinematic styling for the requested style.
- For critique, distinguish what is actually visible in the supplied image or video frames from inference. If no visual is available or only selected frames are accessible, say so; provide a plan rather than inventing evidence.

## 2. Choose a composition strategy

Prioritize in this order:

1. **Intent and legibility:** Establish one primary visual idea. Identify the first read, secondary read, and supporting context. Permit multiple focal points when the story requires them.
2. **Subject placement and visual weight:** Choose centered/symmetrical, rule of thirds, golden-section placement, diagonal, triangular, or asymmetric balance according to intent. Balance actual contrast, size, brightness, texture, color, and isolation, not only geometry.
3. **Eye movement:** Guide attention with gaze, gesture, action direction, leading lines, perspective, light, contrast, scale, and rhythm. Check whether a stronger distraction pulls the eye away.
4. **Frame and space:** Give appropriate look room, lead room, headroom, breathing room, and purposeful negative space. Inspect the edges for accidental tangencies, abrupt crops, and irrelevant objects. Use tight cropping or constrained space deliberately when warranted.
5. **Depth:** Separate foreground, midground, and background when useful. Use overlapping, scale, perspective, atmosphere, illumination, focus, or framing within a frame. Avoid generic blur when spatial context matters.

Use one dominant organizing principle and only complementary secondary principles. A rule is justified by its visual effect, not by whether its overlay aligns perfectly. Center a subject when symmetry, intimacy, monumentality, or clarity serves the intended effect. Break balance for tension if the story calls for it.

Read [composition-principles.md](references/composition-principles.md) for precise grid definitions, visual-grammar techniques, placement guidance, and use cases.

## 3. Translate the strategy into a concrete frame

Specify actionable spatial relationships rather than just aesthetic labels:

- Define shot size (wide, medium, close-up, detail), orientation, camera height, camera-to-subject relationship, and viewpoint when relevant.
- Describe subject position using visible landmarks or normalized frame coordinates (x = 0 left to 1 right; y = 0 top to 1 bottom). Locate the meaningful anchor (eyes, face, product, horizon, or action), not an arbitrary bounding-box center.
- State where the subject looks or moves, where empty space belongs, where the horizon is, and what the foreground and background do.
- Use lighting, focus, color, and texture to support the hierarchy. Distinguish perspective from focal length: camera position changes perspective; a lens or crop changes framing at the same viewpoint.
- Preserve essential content through target crops and actual delivery constraints. For 9:16 or other social formats, account for platform overlays and caption zones. Use supplied safe-area measurements; otherwise keep important elements conservatively inside the frame and mark exact overlay clearance unverified.
- For text integration, reserve a calm, sufficiently contrasting area appropriate to the layout. Do not add text unless requested.

For prompts, shot lists, or generation workflows, use [production-workflows.md](references/production-workflows.md). Apply the photo or video guidance that matches the actual deliverable.

## 4. For video, compose across time

Design the starting frame, action, camera movement, and ending frame, not just a beautiful still.

- Keep attention on the intended subject through movement. Plan lead room and anticipate exits, reveals, reframing, and occlusion.
- Maintain coherent screen direction, eyelines, spatial geography, and relative placement across related shots; cross the action axis intentionally with an understandable transition when appropriate.
- Choose shot sizes and transitions for narrative information, rhythm, and emotional emphasis. Avoid gratuitous movement and discontinuities.
- For shots with camera motion, name what moves and why: subject movement, pan, tilt, dolly/truck, tracking, camera rotation, zoom, or reframing. Do not conflate camera movement with optical zoom.
- Inspect important points throughout the shot or sequence when accessible: beginning, action beats, end, and adjacent cut frames. Do not claim temporal continuity from one still.

## 5. Review and refine

Evaluate the delivered result at intended viewing size, and at thumbnail size when appropriate:

- **Story:** Is the key subject/action understood immediately?
- **Hierarchy:** Does attention land where intended, then move toward supporting information?
- **Balance:** Is visual weight appropriate for the mood, rather than accidentally lopsided?
- **Space and crop:** Are gaze/motion space, frame edges, silhouettes, horizons, and margins purposeful?
- **Depth and clarity:** Are important silhouettes distinct from the background? Does the environment contribute?
- **Format:** Are critical elements preserved in output ratios, with room for requested copy or overlays?
- **Video:** Do composition and spatial continuity survive movement, reveals, and cuts?

Name the most consequential issue first and offer a concrete repair (move the camera, adjust subject position, simplify the background, change crop, adjust contrast/focus, or reframe the sequence). Distinguish required corrections from stylistic alternatives. Do not give fake precision or arbitrary numeric scores unless the user requests a rubric.

When generating visuals with tools, review actual outputs and iterate on the highest-impact defect when possible. A prompt indicates intent; it does not prove that the rendered composition follows it. When no output can be inspected, return the actionable prompt/plan and identify the unverified aspects.

## Deliver appropriately

- **Create a visual or prompt:** Return a usable result or prompt with spatially explicit framing and relevant format constraints; keep rationale brief.
- **Critique an existing visual:** Explain what works, the most consequential problem, and specific before/after changes based on observable evidence. Offer at most a few distinct alternatives if useful.
- **Storyboard or video:** Provide ordered shots with framing, anchor position, action, camera, screen direction, and transition notes where relevant.
- **Teach a technique:** Explain the principle, when to use it, when not to use it, and demonstrate with a concrete example rather than mere jargon.

Never force rule-of-thirds or golden-ratio placement into a successful composition. Never promise that a generator will obey a grid exactly. Avoid defaulting to 'cinematic, dramatic, masterpiece, premium' without meaningful visual direction.
