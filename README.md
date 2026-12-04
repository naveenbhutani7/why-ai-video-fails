# Why AI Video Fails the First Time

These are the real prompts, pictures and clips behind the YouTube video **[Why AI Video Fails the First Time](https://youtu.be/6v_ogMHnX2w)**.

The scene: a shot putter throws an iron ball, it turns into a cricket ball in the air, and a batsman hits it.

The first try in Google Flow had **5 glitches**. I rewrote the prompt with the same tool and the same model. The result: **4 of the 5 glitches fixed. The bat still misses the ball.**

Everything is here, including the failed attempts, so you can check it and try to do better.

## What's in this repo

| Path | What it is |
|---|---|
| [`prompts/v1_first_try.md`](prompts/v1_first_try.md) | The first prompt, unchanged.<br>It was written for a 5-sport relay. Only Scene 1 (shot put → cricket) was generated, through Flow's assistant. |
| [`first-try/first_try.mp4`](first-try/first_try.mp4) | The first-try clip (7.9 s, Veo 3.1 Lite, with Flow's sound).<br>The only edit: lettering the AI painted on a stadium wall is blurred for the first 1.8 s. |
| [`prompts/v2.1_fixed_scene1.md`](prompts/v2.1_fixed_scene1.md) | The fixed prompt: 4 picture prompts, then 3 clip prompts, with the rules followed.<br>It has the exact wording used in Flow. The original wording is under "Revisions". |
| [`stills_v2.1/`](stills_v2.1/) | The 4 pictures, used as first and last frames. They were saved as .jpg, though the prompt file says .png. |
| [`clips_v2.1/`](clips_v2.1/) | The 3 clips, plus the failed first attempt at the throw (`V-S1_a1.mp4`) |
| [`fixed/fixed_joined.mp4`](fixed/fixed_joined.mp4) | The 3 clips joined (12.9 s): throw, then change (2.0–6.5 s), then hit (0–5.0 s) |
| [`generation_log_v2.1.md`](generation_log_v2.1.md) | Every attempt, pass or fail, with what went wrong |

The prompt file mentions two files that aren't in this repo: `Initial_prompt.md`, which is `prompts/v1_first_try.md` here, and `prompt_v2.md`, the full 5-sport relay, which hasn't been run yet.

## The 5 glitches in the first try

| # | Glitch | Reason |
|---|---|---|
| 1 | Two iron balls: one is already flying while he still holds another | Cause and effect |
| 2 | He throws up and to the right, but the ball flies toward the camera | Object directionality |
| 3 | The cricket ball hangs in the air for about 4.5 s | Cause and effect |
| 4 | The bat never touches the ball | Contact |
| 5 | The cricket ball cracks open and turns back into half iron | Object directionality (of the change) |

## Why it happens

AI video models don't understand physics. They predict what the pixels should look like.
1. **Cause and effect:** the AI doesn't know what must happen first.
2. **Object directionality:** the AI mixes up which way things move, and which way a change goes.
3. **Contact:** making two moving things meet at exactly the right spot is very hard for AI.

## What the fixed prompt changes

- **Pictures first.** Make 4 pictures, then 3 short clips with **one action each**, instead of one long clip.
- **Fix 1, two balls:** the throw starts from a picture with **one ball in his hand and an empty sky**.
  - The first attempt still failed: the ball dropped and a new one appeared.
  - The second attempt worked.
- **Fix 2, direction:** everything moves **left to right**, and the camera stays side-on.
- **Fix 3, the hanging ball and the change back:** the change clip gets a **first frame** (iron) and a **last frame** (cricket ball). It changes once and stays a cricket ball. A faint seam flickers on the iron early on.
- **Fix 4, contact:** the hit starts from a picture taken **just before contact**. **It still misses:** the bat swings past the ball.

## Try it yourself

1. Open Google Flow and choose **Veo 3.1 Lite**, **9:16**, 1 output per prompt.
2. Follow [`prompts/v2.1_fixed_scene1.md`](prompts/v2.1_fixed_scene1.md) in order:
   - Part A, the 4 pictures
   - Part B, the 3 clips with **Frames to Video**
3. Paste each prompt into Flow's own prompt box and attach the frames yourself. Don't use the Flow assistant: in the first try, it made its own plan and its own pictures.
4. Log every attempt, the failures too.

**The challenge:** can you make the bat hit the ball? If you can, open an issue or comment on the video with your prompt and the model you used.

## Credits and licence

- Prompts, pictures and clips: Naveen Bhutani, made with Google Flow (Veo 3.1 Lite).
- Licence: [CC BY 4.0](LICENSE). Google's terms for Flow outputs also apply to the generated media.
- The narration and music of the YouTube video are not part of this repo.
