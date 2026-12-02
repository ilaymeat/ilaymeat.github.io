---
name: video-codes
description: Editing "codes" you can put in a request to get a professional edit — Color Grade, Beats and Cuts, Before and After, Hand Drawn, Motion Graphics Showreel, plus One-Shot Camera, Match Cut and 3D-like Elements, and the Hebrew "magic phrases" from Haim Benisty's guide. Use when a request names one of these codes (in English or Hebrew: קולור גריידינג, חיתוך על הביט, לפני ואחרי, ציור ביד, מושן גרפיקס, טיפוגרפיה קינטית, שרטוט טכני, אלמנטים בתלת ממד, תנועת מצלמה רציפה, גימור קולנועי, מאצ' קאט, מסונכרן לביט), or asks for a "cinematic look", "cut on the beat", "split screen", "whiteboard animation", "one shot", "match cut" or "showreel".
---

# Video codes

Source: the five codes from Amichai Sheqel's reel (Facebook, "5 secret codes for Claude"). Each code below is a recipe built with the tools in this repo (ffmpeg, HyperFrames from the studio, Playwright for text). Codes 6-8 and the magic-phrase table were added from Haim Benisty's guide (see `haim-benisty-method`). Several codes can be combined in one request. Every recipe ends the same way: pull frames, look at them, and only then send the video.

## 1. Color Grade — cinematic look
A consistent, film-like colour across all shots: slightly cool shadows, warm highlights, soft contrast curve, a light vignette and very light grain.

```
colorbalance=rs=-0.04:gs=-0.01:bs=0.07:rm=0.03:gm=0.0:bm=-0.03:rh=0.07:gh=0.02:bh=-0.06,
curves=master='0/0.03 0.25/0.22 0.5/0.5 0.75/0.79 1/0.97',
eq=contrast=1.06:saturation=1.08,vignette=angle=PI/5:mode=forward,noise=alls=2:allf=t,format=yuv420p
```
- Apply it to the finished edit so every shot gets the same look; encode at crf 22-23 (grain makes files heavy).
- Skin must stay natural. On dark night footage first lift it (`eq=gamma=1.3-1.5`), then grade.
- Warm variant (food, sunsets): swap the shadow/highlight signs (`rs=0.03 bs=-0.03 ... rh=0.05 bh=-0.08`).

## 2. Beats and Cuts — cut exactly on the beat
1. Music: the person's own track, or a free-licence track (Mixkit: free for commercial video, no credit needed).
2. Find the tempo and the first beat (onset autocorrelation; `edits/foie-gras-reel/beat.py` and the trip scripts show the method) and the drops (where the bass enters after a break).
3. Every shot lasts a whole number of beats (2 beats in montages, 1 beat in a finale). Place the strongest moment on the first drop, a calm shot in a musical break, and the peak (party, reveal) on the next drop.
4. Spoken lines keep their own length but are padded to whole beats so the grid never drifts.
5. Music under speech: about 10-12 dB below the voice in the 300 Hz-8 kHz band (what a phone plays), full level between lines (sidechain ducking).

## 3. Before and After — split screen
Left half from the "before" version, right half from the "after", a thin glowing divider and two labels (לפני / אחרי):
```
[0:v]crop=540:1920:0:0[l];[1:v]crop=540:1920:540:0[r];[l][r]hstack[s];[s][labels]overlay=0:0
```
Use it to show an effect of the edit (colour grade, cleaned audio, a redesigned dish, a renovation). 6-9 seconds is enough. Labels are rendered with Playwright in the brand font (Hebrew right to left).

## 4. Hand Drawn — whiteboard animation
(Also used for Haim Benisty's "שרטוט טכני" (technical drawing): same stroke-dashoffset drawing, but thin blueprint lines, a faint grid and measurement marks, no hand. Best in explainer moments.)
An idea drawn live on white paper, a hand holding a marker moving with the line.
- Build it in HyperFrames: SVG line drawing on a white background; each path animates `stroke-dashoffset` from its length to 0; a hand-with-marker PNG follows the end of the current path; text titles are written the same way, letter by letter.
- One idea per scene, 3-5 seconds, black lines plus one accent colour.
- Never trace someone else's character or logo; draw simple original shapes (icons, arrows, a figure).

## 5. Motion Graphics Showreel — fast typography and shapes
Sharp transitions, big kinetic words and geometric shapes at a fast pace, on the beat.
- HyperFrames with GSAP: words slam in (scale 2 -> 1, 0.2 s), shapes wipe the frame between scenes (rectangles and circles scaling from 0 to cover the frame), whip pans with blur, a light flash on drops, glitch and colour split (rgbashift) on 1-2 hits.
- A new visual every beat or two; no more than one big effect on the same beat.
- Check with `hf.py check` and fix every error before rendering; transitions must never reveal black edges (scale up while moving or rotating).

## 6. One-Shot Camera — תנועת מצלמה רציפה
From Haim Benisty's guide: shots should not change with a hard, ugly cut; the camera seems to travel smoothly through all of them.
- Motion-graphics scenes (HyperFrames): lay the scenes out on one large canvas and animate a single camera group (translate/scale with ease-in-out, 0.6-1 s per move) from scene to scene, instead of cutting.
- Real footage: carry the motion across the cut. End shot A with a push-in or pan (`zoompan` or a scale animation), start shot B already moving the same direction at the same speed, and join with a 6-10 frame directional blur or `xfade=transition=smoothleft|smoothup:duration=0.25`.
- Keep a hard cut for beat hits (code 2); use smooth moves between them.

## 7. Match Cut — מאצ' קאט
From Haim Benisty's guide: a smooth, beautiful transition between two different shots, e.g. the camera pushing in and out, or a rotating effect.
- Find two shots with a shared shape, position or motion (a round plate and a round grill, a hand moving right in both). Align them so the shared element sits at the same place in the frame, then cut on the motion.
- Zoom-through: scale shot A up to 1.3-1.5 into the shared element over 0.2-0.3 s, start shot B at 1.3-1.5 and scale down to 1.0; add a light motion blur on the switch frame.
- Spin: rotate A 0 -> 90 deg and B -90 -> 0 deg around the same centre, scaling up during the turn so no black corners show.
- One or two match cuts per reel; more feels like a template.

## 8. 3D-like Elements — אלמנטים בתלת ממד
From Haim Benisty's guide: not real 3D, a simulation that gives depth.
- HyperFrames/CSS: `perspective: 1200px` on the scene, `rotateX/rotateY` of 8-20 deg on cards, phone frames or price tags, a soft shadow that moves opposite to the tilt, slow parallax between foreground and background layers.
- For site/app mockups: put screen captures (Playwright) inside a device frame and tilt it in 3D; realistic device models need Bar's approval if they must be downloaded or bought.

## Magic phrases (Haim Benisty) -> recipes
| Phrase in a request | Use |
| --- | --- |
| טיפוגרפיה קינטית | code 5 word animations; for ILAY MEAT reels, an animated title on one or two key lines |
| שרטוט טכני | code 4, blueprint variant |
| אלמנטים בתלת ממד | code 8 |
| תנועת מצלמה רציפה | code 6 |
| גימור קולנועי | code 1 |
| מאצ' קאט | code 7 |
| מסונכרן לביט | code 2 (and animate elements on the beats, not only the cuts) |
| לך עד הסוף ואל תחסוך במאמץ | full quality pass: frames from every scene, fix, re-check before sending |

## Rules for all codes
- Every edit includes at least one small animation (Bar's standing rule): a hand-drawn doodle (code 4), a kinetic title (code 5) or a motion-graphics touch.
- Effects serve the story; when unsure, fewer effects.
- Hebrew text: right to left, numbers and Latin in `<bdi dir="ltr">`, bundled fonts only.
- Music only with a licence (own track, Mixkit, YouTube Audio Library). Popular songs are added by the person inside Instagram/TikTok.
- Look at frames before sending, and say what was checked and what was not (Claude cannot hear audio: levels are measured, not listened to).

## See also
The five video types, the eight magic phrases (kinetic typography, technical drawing, 3D elements, continuous camera movement, cinematic finish, match cut, beat-synced, "go all the way"), the brief structure and Bar's learning log: `.claude/skills/haim-benisty-method/SKILL.md`.
