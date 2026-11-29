# Sound and video

## Sound backends

| Backend | `s_openal` | Notes |
|---|---|---|
| OpenAL | `1` (default) | positional sound, surround, HRTF for headphones (`al_hrtf 1`), doppler, occlusion, reverb |
| SDL | `0` | a simpler mixer, the 1997 way |

All the sound cvars are on [[Console Variables]].

## Sound files

WAV files can be 8, 16, 24 or 32 bit, or 32-bit float, at any rate (tested from 11 kHz to 96 kHz), mono or stereo, including the `WAVE_FORMAT_EXTENSIBLE` header most tools write. They're turned into 16 bit when loaded. (24-bit files used to reach OpenAL as 8-bit noise, and float files were refused.)

`soundlist` shows each sound's real length.

`tools/install_test_content.py` installs 9 test clips and `optech2_sound_demo.cfg`: `exec optech2_sound_demo.cfg` plays them in order with a label each (about 70 s).

## Looping sounds

Re-release maps' `target_speaker`s carry a volume and a falloff for their loop (`loop_volume`, `loop_attenuation`; `-1` means no falloff). OpenTech2 sends them to the client (protocol 2027) and both backends use them. Before, every loop played at full volume.

## Footsteps

Step sounds depend on the floor's material: each material names its step sounds, and the versions that exist are used (up to 8). With the re-release data every texture already has a material. With the classic data you get the stock footsteps, unless a materials file gives textures a material. See [[Materials]].

## Music

Ogg music from `music/` (`ogg_enable 1`). `ogg play <track>`, `ogg stop`, `ogg skip`, `ogg toggle`, `ogg mute`, `ogg info`. `ogg_shuffle` picks loop / once / in order / shuffle.

## Videos

FFmpeg plays `.ogv`, `.mpg` and `.avi` videos when it's found at build time (both CMake and the Makefile).

- The re-release's videos (Theora, 1080p at 60 fps) play fully. Their empty "repeat frame" packets used to end the video after a second.
- Decoding and scaling use all cores; a video that falls behind skips frames to stay in time with its sound.
- At the end of a file, the decoders are drained, so the last quarter second isn't lost (Quake II 64's intro shows 396 of 397 frames).
- When the sound runs out the video gives silence, instead of repeating old sound.
- `cin_force43 1` (default) shows videos at 4:3.
