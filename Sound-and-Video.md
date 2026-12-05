# Sound and video

## Sound backends

| Backend | `s_openal` | Notes |
|---|---|---|
| OpenAL | `1` (default) | positional sound, surround, HRTF for headphones (`al_hrtf 1`), doppler, occlusion, reverb |
| SDL | `0` | a simpler mixer, the 1997 way |

All the sound cvars are on [[Console Variables]].

## Sound files

WAV files can be 8, 16, 24 or 32 bit, or 32-bit float, at any sample rate (tested from 11 kHz to 96 kHz), mono or stereo. The `WAVE_FORMAT_EXTENSIBLE` header most tools write works too. Sounds are converted to 16 bit when loaded. (Before, 24-bit files played as noise and float files were refused.)

`soundlist` shows each sound's real length.

`tools/install_test_content.py` installs 9 test clips and `optech2_sound_demo.cfg`: `exec optech2_sound_demo.cfg` plays them in order with a label each (about 70 s).

## Looping sounds

On re-release maps, a `target_speaker` can set the volume and how fast its looping sound fades with distance (`loop_volume`, `loop_attenuation`; `-1` means it doesn't fade). OpenTech2 sends both to the client (protocol 2027) and both sound backends use them. Before, every loop played at full volume.

## Footsteps

Step sounds depend on what the floor is made of (its material). Each material names its step sounds, up to 8 variations. With the re-release data, every texture already has a material. With the classic data you get the stock footsteps, unless a materials file gives textures a material. See [[Materials]].

## Music

Music plays from Ogg files in `music/` when `ogg_enable` is 1. Commands: `ogg play <track>`, `ogg stop`, `ogg skip`, `ogg toggle`, `ogg mute`, `ogg info`. `ogg_shuffle` picks how tracks play: loop, once, in order, or shuffled.

## Videos

Videos (`.ogv`, `.mpg`, `.avi`) play through FFmpeg, if FFmpeg was found when the engine was built (CMake and the Makefile both look for it). The prebuilt downloads don't include it.

- The re-release's videos (Theora, 1080p at 60 fps) play to the end. (Their empty "repeat frame" packets used to stop the video after a second.)
- Decoding and scaling use all CPU cores. A video that falls behind skips frames to stay in sync with its sound.
- The last quarter second of a video is no longer cut off (Quake II 64's intro shows 396 of its 397 frames).
- When a video's sound runs out, you hear silence instead of old sound repeating.
- `cin_force43 1` (default) shows videos at 4:3.
