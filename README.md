# Vegas Strip, starring Jessica

A 44-second MiniMax H3 short made in ComfyUI: Jessica strolls the Las Vegas Strip, Godzilla arrives and punches a casino tower, she runs, he charges up and his atomic fire swallows the street.

It is a remake of "Walking the Las Vegas Strip", posted to r/comfyui
(https://www.reddit.com/r/comfyui/comments/1yost36/walking_the_las_vegas_strip/). We kept its spirit (a walk on the Strip, a monster, a run) and extended it with an arrival, a punch, mayhem and a power shot. The original is not included here.

Watch it on YouTube: https://youtu.be/lVx-V7AbY-g

The finished film is also here as `film/vegas-strip-jessica-720p.mp4` (rendered at 1344x768, shared here at 720p).

## What is here

| Folder | Contents |
|---|---|
| `workflows/` | The exact ComfyUI graphs (API format) that rendered the six production clips. Load one with ComfyUI's "Load (API)" or queue it through the API. |
| `prompts/` | The prompt text of each clip on its own, for reading. |
| `film/` | The finished film. |

## Setup

| Piece | Source |
|---|---|
| ComfyUI with the MiniMax H3 nodes (`MiniMaxH3ReferenceToVideo`) | https://github.com/comfyanonymous/ComfyUI |
| Model: TriPrism H3 merge (int8), `Sulphur3_10ErosMax_SingularityV2_TriPRISM_dmad_pdmd_realism_int8_convrot.safetensors` | https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism |
| Text encoder `p-h3-image_text_encoder_int8_convrot.safetensors` | https://huggingface.co/PrunaAI/P-H3-Image-Comfy |
| VAEs `minimax_h3_video_vae_fp16.safetensors`, `minimax_h3_audio_vae_fp32.safetensors` | the MiniMax H3 release for ComfyUI |
| Character cards (`MiniMaxH3RefModsLoader`, `MiniMaxH3RefModApply`) | VRGameDevGirl Custom Nodes, https://github.com/vrgamegirl19/comfyui-vrgamedevgirl |

Settings in every clip: 8 steps, euler, simple scheduler, no CFG (BasicGuider), 24 fps, 1344x768. Seeds are in each graph.
The model is step-distilled; 8 steps is its native count.

### The two cards
`<Picture 1>` is a monster card and `<Picture 2>` is a host card. A card is a RefMod: a reference adapter built from one picture with the VRGameDevGirl nodes. The graphs name them `monster-card`, `host-card` and `host-card_voice` (the host's own voice). The cards themselves are not included. Build your own from a creature reference board and a character picture with the same names, or rename them in the loader node.
The flame-out (clip 6) carries only the monster card.

## The cut

Hard cuts, no transitions, then 1 s of black:

| # | Clip | Used |
|---|---|---|
| 1 | 01-walk | whole (7.3 s) |
| 2 | 04-arrival-punch | whole (10.1 s) |
| 3 | 02-gasp-spin | 0 to 1.95 s |
| 4 | 03-run | whole (10.1 s) |
| 5 | 05-mayhem-charge | whole (10.1 s) |
| 6 | 06-flame-out | from 0.75 s |

```sh
ffmpeg -i 01-walk.mp4 -i 04-arrival-punch.mp4 -i 02-gasp-spin.mp4 -i 03-run.mp4 -i 05-mayhem-charge.mp4 -i 06-flame-out.mp4 \
  -f lavfi -t 1 -i "color=c=black:s=1344x768:r=24" -f lavfi -t 1 -i "anullsrc=r=48000:cl=stereo" -filter_complex "\
[0:v]setpts=PTS-STARTPTS[v0];[0:a]aresample=48000[a0];[1:v]setpts=PTS-STARTPTS[v1];[1:a]aresample=48000[a1];\
[2:v]trim=0:1.95,setpts=PTS-STARTPTS[v2];[2:a]atrim=0:1.95,asetpts=PTS-STARTPTS,aresample=48000[a2];\
[3:v]setpts=PTS-STARTPTS[v3];[3:a]aresample=48000[a3];[4:v]setpts=PTS-STARTPTS[v4];[4:a]aresample=48000[a4];\
[5:v]trim=0.75,setpts=PTS-STARTPTS[v5];[5:a]atrim=0.75,asetpts=PTS-STARTPTS,aresample=48000[a5];[6:v]format=yuv420p[v6];\
[v0][a0][v1][a1][v2][a2][v3][a3][v4][a4][v5][a5][v6][7:a]concat=n=7:v=1:a=1[v][a];[a]loudnorm=I=-16:TP=-1.5:LRA=11[an]" \
  -map "[v]" -map "[an]" -c:v libx264 -crf 17 -pix_fmt yuv420p -r 24 -c:a aac -b:a 192k vegas-strip.mp4
```

## How it was made

Draft first, production last. Every take was rendered at 832x480 and checked on half-second frame sheets before anything ran at 1344x768. Five rounds of drafts, then one production run of the six clips.

What we learned along the way:
- **Say which way she runs.** In the first draft she ran toward the monster. Putting the camera in front of her, looking back past her at him, fixed it.
- **Give the monster a scale.** "Stands about as tall as the casino towers, its head level with their rooftops" stopped him arriving too large.
- **A punch needs its wind-up.** "Draws its right arm back and drives its fist forward" made it a punch; without it he fell onto the building.
- **Light on a face becomes sparkles.** "Blue light across her face" was drawn as blue specks on her skin. "A soft blue glow from far behind her lighting the edge of her hair" reads as light.
- **The beam goes where H3 wants.** It fired down into the street in every take, whatever the wording, so the prompt was rewritten to match what it draws, and a separate flame-out clip carries the fire to the camera.
- **Write the prompt to match the cut.** After the edit, each prompt was rewritten to contain only the shots the cut uses, so the production render had nothing to trim.
- **A new size is a new performance.** The same seed at production size can change the acting; in clip 2 she turns toward him at 2 s, so the cut ends that clip at 1.95 s.
- Prompts are written in H3's sectioned format (subject definitions, summary, retention, timed shots, soundscape) and say only what happens, never what should not.

No music is in the clips; the sound is H3's own (footsteps, rumble, roars, screams, her gasps). She speaks no words.

## License

MIT, see `LICENSE`. Godzilla is a trademark of Toho Co., Ltd.; this is a fan remake and is not affiliated with or endorsed by Toho.
