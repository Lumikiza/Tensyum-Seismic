# Tensyum-Seismic

**Tensyum-Seismic** models and inverts seismic waves on graphics cards and processors of any maker and gives the same result, bit
for bit, on all of them. The simulation renders its own films while it runs, on the same card, and the films have the same bits
too. It is built on **Tensyum**, a programming language and its compiler created by Cristiano Lima do Sacramento (Lumikiza).

This repository holds the **logs, outputs and films of runs**, as the machines wrote them, so that anyone can see what was run and
what came out. It holds no source code and no program, and does not describe how the language or its compiler work.

Versão em português: [README.pt-BR.md](README.pt-BR.md).

## The results

| | result | where |
|---|---|---|
| 4 | **A seismic wave through a salt dome in 3D, filmed by the simulation itself:** 512³ cells, the same frames bit for bit on an NVIDIA card and on Apple's GPU; against Devito on the same card, the Marmousi2 shot 1.44 times faster and its gradient for inversion 8.4 times; Mamute (LAPPS/UFRN's seismic code) in Tensyum, the same traces and film on NVIDIA and on Apple's GPU and processor; five seismic programs with one state on ten machines of four makers | [publications/4-seismic-film/](publications/4-seismic-film/) |

Each publication's folder has a page with every number it gives, the file and the line it stands on, and how to check it.

---

Author: Cristiano Lima do Sacramento.
