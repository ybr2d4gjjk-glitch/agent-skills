# Apply composition to real production

## Image generation / editing

Use this structure only as needed. Most prompts should be concise and concrete.

1. State the intended scene, narrative, and focal subject.
2. Set aspect ratio, shot size, camera position/height/angle, and orientation.
3. Describe primary anchor and subject geometry in ordinary spatial terms; use approximate frame coordinates or a relevant rule only if helpful.
4. Describe gaze or movement, lead space, copy space, scene layers, light/contrast, and important negative constraints.
5. Preserve identity, scene meaning, or source geometry as required; avoid unnecessary styling instructions. Give the generator aspect-ratio settings separately if supported.
6. Review actual output and correct the most consequential departure, using crop/reframing or further generation if available and authorized.

Example, natural portrait:
> Vertical 4:5 environmental portrait of a baker at work. Medium shot from eye level, subject just left of center, eyes near the upper third, looking toward their hands on the right. Keep the hands and dough in frame. A quiet shelf softly separates from their head, with warmer light on the face and hands than on the background. Documentary mood; preserve the real workshop and avoid posed studio symmetry.

Example, product ad:
> Wide 16:9 layout. Place the bottle on the right with its label fully readable, framed with clear silhouette and generous margins. Use one restrained reflection and soft side lighting to anchor attention; the left half is a quiet, low-detail field reserved for later headline and CTA. No generated typography. Preserve label geometry and brand colors.

Example, intentional rule-breaking:
> Centered, straight-on 1:1 portrait. Face directly toward the lens, balanced shoulders and a restrained symmetric background. Use the central axis for introspection and directness; let the image feel still rather than shifting the face to an arbitrary third.

## Photography

- Identify what the photograph needs to communicate. Choose viewpoint before fine-tuning framing: walk closer or farther, move sideways, change camera height, rotate orientation, and examine background alignment.
- Choose focal length and aperture/focus according to the desired field of view, subject separation, and contextual information. Do not rely on blur to rescue a distracting composition.
- Check foreground, subject/background relationship, frame edges, and light/contrast.
- Photograph alternatives when feasible: one intentional centered frame and one context-rich asymmetric frame, or wide/detail framing. Compare for intent rather than selecting whichever meets a grid.
- When editing, preview the actual delivery ratio, preserve important details, and avoid changing factual scene content for documentary tasks without authorization.

## Video and storyboard

Frame composition adds temporal and editorial constraints. Plan at least the key beats:

| Field | What to specify |
|---|---|
| Shot | Ordered identifier and narrative purpose |
| Framing | Aspect ratio, shot size, angle, focal anchor |
| Start | Initial subject position, gaze, motion, and layers |
| Action | What changes; space required for movement and reveals |
| Camera | Static, pan/tilt, dolly/truck, track, rotate, or zoom; motivation |
| End | Final subject position and transition opportunity |
| Continuity | Action axis/screen direction, eyelines, geography, movement match, adjacent frame relationship |

Example, vertical café video:
- Shot 1: Wide exterior; person enters from screen left toward door on right, leaving lead room. Hold long enough to establish geography.
- Shot 2: Medium interior; maintain comprehensible travel direction from the established axis, with subject moving toward counter. Reframe to follow rather than cutting off hands.
- Shot 3: Close detail of hands placing a cup; keep the cup and contact point readable against a quiet background. Cut on the action if footage allows.
- Shot 4: Hero cup near upper-mid frame, supporting counter detail and quiet lower/side space for the actual caption zone. Let camera settle for legibility.

A 180-degree action axis is an imaginary line defined by the movement or relationship in the scene. Staying on the same side usually preserves screen direction; crossing it can be effective if the audience is reoriented with a visible move, neutral/establishing shot, motivated transition, or deliberate disorientation. Judge by intended spatial clarity, not blanket prohibition.

When cutting between views of the same subject, change shot scale or angle enough to create a purposeful cut; the commonly named 30-degree guideline is a heuristic against unintended jump cuts, not an absolute threshold. Repeated static cuts with slight framing changes can appear abrupt; intentional jump cuts may serve rhythm. Maintain eyeline logic and screen direction where needed. Match movement and visual attention across edits when continuity is intended.

When the deliverable is AI video, lock identity, wardrobe, environment, spatial relationships, and important objects as needed. Describe movement in phases, constrain camera motion, and state what must remain constant; do not assume a still prompt automatically preserves temporal coherence.

Example, AI video prompt:
> 16:9, single continuous shot, 5 seconds. Medium-wide view at eye level: cyclist starts on the left third and rides right along a diagonal path with open travel space. Camera smoothly tracks right at the cyclist's pace, keeping body and bicycle readable; the foreground passes slightly faster than distant trees. Ends as the cyclist approaches the right side, with a clear path still visible ahead. Preserve the cyclist, bicycle geometry, environment, and direction throughout. No unexplained cuts or arbitrary zooms.

## Graphics, illustrations, thumbnails, and mixed formats

- Start from hierarchy: focal image/message first, supporting content second, background third. Use scale, contrast, proximity, and negative space rather than decorative clutter.
- When typography is required, reserve an intentional text region and test actual legibility, not merely a clean image. Keep the visual subject from competing with essential copy.
- Check the target display size, interface overlays, and every required crop. A composition effective in a cinematic wide frame can fail as a small thumbnail; a central portrait can fail after landscape cropping.
- For responsive or multi-format campaigns, design alternate compositions when needed instead of blindly resizing one image.

## Critique output example

Observation: Bright background sign competes with the portrait, and the subject looks out of the nearest frame edge.

Consequence: The viewer is drawn to the sign before the expression; the gaze feels compressed. This may be useful for tension, but clashes with a calm editorial goal.

Repair: Move the camera slightly until the sign no longer overlaps the subject's silhouette; reframe the face left of center to provide looking space right **if the person looks right**, or mirror the placement if they look left. Reduce background contrast if appropriate. Leave the centered alternative for an intentionally direct portrait.

Verification: Compare the corrected result at its final ratio and intended display size. If the visual cannot be inspected, mark the repair as a recommendation, not a confirmed improvement.
