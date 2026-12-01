# 4. A seismic wave through a salt dome, computed and filmed by the same program

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 10 December 2026 · [versão em português](README.pt-BR.md)

The film in this folder, [film/salt-dome-512.mp4](film/salt-dome-512.mp4), shows the wavefronts of a seismic shot in a cube of
512³ cells (134 million) with a salt dome in it, seen from a camera turning around the cube. Each frame was rendered by the
simulation itself, on the card that computed the wave.

| the post says | where it is | label |
|---|---|---|
| **512³ cells; the frames rendered by the simulation itself, on the card, while it computes** | the program renders each frame on the card as it runs; the frames are its data, written once at the end | by construction |
| **the same frames, bit for bit, on an NVIDIA card and on Apple's GPU** | `logs/salt-apple-m1-gpu.txt`: `M2: ok` on a GitHub-hosted Mac (its M1 GPU), `film r+g+b 90593d03…`, and the red plane's `film_r.npy 7c2aec6a…`; `logs/salt-rtx-4050-frames.txt`: the same two SHA-256 of the frames the RTX 4050 rendered | measured |
| **the Marmousi2 shot: 1.74 s against Devito's 2.50 s on the same GPU (1.44 times faster)** | `logs/devito-shot-rtx-4050.txt`: three rounds of each, interleaved, the medians; the traces 1.36e-4 apart (rms of the difference over the rms of Devito's traces) | measured |
| **the gradient for inversion (FWI), the derivative written by the compiler: 0.33 s against 2.79 s (8.4 times)** | `logs/devito-gradient-rtx-4050.txt`: the medians of three rounds against Devito's package; 6.25 times against Devito's transpose written by hand, with which it has a correlation of 1.0000000 (relative L2 1.86e-5) | measured |
| **five seismic programs with the same result, bit for bit, on ten machines of four makers** | the report of 28 November 2026 (Tensyum-Hive, publication 2): `salt3d`, `mamute-case`, `seismic2d`, `seismic_gather` and `wave3d_exact`, one state each on all ten | measured |
| **Mamute, LAPPS/UFRN's open 3D seismic code, in Tensyum: the same traces and film on NVIDIA and on the Mac** | `logs/mamute-apple-m1.txt` (a GitHub-hosted Mac: its M1 GPU and, for `M0c`, its processor) and `logs/mamute-rtx-4050-*.txt`: the film's state `57c31794…`, the 650³ shot's `1c02a7ce…` and the 740³ shot's `c030f175…` the same on both, the energies `40254254.51` | measured |

## The report's five seismic programs

| program | program's hash | state (SHA-256) | the ten machines |
|---|---|---|---|
| `mamute-case` | `5679f39e` | `b246cc2d299cc6c1…` | all the same |
| `salt3d` | `214aa4a0` | `ee0105835b88faff…` | all the same |
| `seismic2d` | `a06d9760` | `f98d06069fd9a5fb…` | all the same |
| `seismic_gather` | `46beb7a5` | `63e0158f26a0605e…` | all the same |
| `wave3d_exact` | `50cfb657` | `9d9678bbc0168bda…` | all the same |

The report and each machine's file: [Tensyum-Hive, publication 2](https://github.com/Lumikiza/Tensyum-Hive/tree/main/publications/2-ten-machines).

## The machines

The NVIDIA GeForce RTX 4050 Laptop of the author's laptop (23 and 24 November 2026); GitHub's hosted Macs, Apple M1 (23 November
for the salt dome, 24 November for Mamute); Devito ran on the same RTX 4050 as Tensyum, with OpenACC.

## What was changed in the logs

The GitHub Mac logs are the runner's own lines, with the lines of the run's other cases left out where said in their header; the RTX
logs leave out the lines naming the program's arrays, steps and channels, and a saved file is named without its folder. Nothing
else is changed. Mamute is Federal University of Rio Grande do Norte's code (LAPPS, MIT licence, arXiv:2502.12350).

---

Author: Cristiano Lima do Sacramento.
