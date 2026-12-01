# 4. Uma onda sísmica atravessando um domo de sal, calculada e filmada pelo mesmo programa

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 10 de dezembro de 2026 · [English version](README.md)

O filme desta pasta, [film/salt-dome-512.mp4](film/salt-dome-512.mp4), mostra as frentes de onda de um tiro sísmico num cubo de
512³ células (134 milhões) com um domo de sal dentro, visto de uma câmera que gira em volta do cubo. Cada quadro foi renderizado
pela própria simulação, na placa que calculou a onda.

| a publicação diz | onde está | marca |
|---|---|---|
| **512³ células; os quadros renderizados pela própria simulação, na placa, enquanto ela calcula** | o programa renderiza cada quadro na placa durante a rodada; os quadros são dados dele, gravados uma vez no fim | por construção |
| **os mesmos quadros, bit a bit, numa placa NVIDIA e na placa da Apple** | `logs/salt-apple-m1-gpu.txt`: `M2: ok` num Mac hospedado pelo GitHub (a sua placa M1), `film r+g+b 90593d03…` e o do plano vermelho, `film_r.npy 7c2aec6a…`; `logs/salt-rtx-4050-frames.txt`: os mesmos dois SHA-256 dos quadros que a RTX 4050 renderizou | medido |
| **o tiro do Marmousi2: 1,74 s contra 2,50 s do Devito na mesma GPU (1,44 vez mais rápido)** | `logs/devito-shot-rtx-4050.txt`: três rodadas de cada, intercaladas, as medianas; os traços a 1,36e-4 (rms da diferença sobre o rms dos traços do Devito) | medido |
| **o gradiente para inversão (FWI), com a derivada escrita pelo compilador: 0,33 s contra 2,79 s (8,4 vezes)** | `logs/devito-gradient-rtx-4050.txt`: as medianas de três rodadas contra o pacote do Devito; 6,25 vezes contra a transposta do Devito escrita à mão, com a qual a correlação é 1,0000000 (L2 relativo 1,86e-5) | medido |
| **cinco programas sísmicos com o mesmo resultado, bit a bit, em dez máquinas de quatro fabricantes** | o laudo de 28 de novembro de 2026 (Tensyum-Hive, publicação 2): `salt3d`, `mamute-case`, `seismic2d`, `seismic_gather` e `wave3d_exact`, um só estado cada nas dez | medido |
| **o Mamute, o código sísmico 3D aberto do LAPPS/UFRN, no Tensyum: os mesmos traços e o mesmo filme na NVIDIA e no Mac** | `logs/mamute-apple-m1.txt` (um Mac hospedado pelo GitHub: a placa M1 e, no `M0c`, o processador) e `logs/mamute-rtx-4050-*.txt`: o estado do filme `57c31794…`, o do tiro em 650³ `1c02a7ce…` e o do tiro em 740³ `c030f175…` iguais nos dois, as energias `40254254.51` | medido |

## Os cinco programas sísmicos do laudo

| programa | hash do programa | estado (SHA-256) | as dez máquinas |
|---|---|---|---|
| `mamute-case` | `5679f39e` | `b246cc2d299cc6c1…` | todas iguais |
| `salt3d` | `214aa4a0` | `ee0105835b88faff…` | todas iguais |
| `seismic2d` | `a06d9760` | `f98d06069fd9a5fb…` | todas iguais |
| `seismic_gather` | `46beb7a5` | `63e0158f26a0605e…` | todas iguais |
| `wave3d_exact` | `50cfb657` | `9d9678bbc0168bda…` | todas iguais |

O laudo e o arquivo de cada máquina: [Tensyum-Hive, publicação 2](https://github.com/Lumikiza/Tensyum-Hive/tree/main/publications/2-ten-machines).

## As máquinas

A NVIDIA GeForce RTX 4050 Laptop do notebook do autor (23 e 24 de novembro de 2026); Macs hospedados pelo GitHub, Apple M1 (23 de
novembro para o domo de sal, 24 de novembro para o Mamute); o Devito rodou na mesma RTX 4050 que o Tensyum, com OpenACC.

## O que foi mudado nos logs

Os logs do Mac do GitHub são as linhas do próprio executor, com as linhas dos outros casos da rodada deixadas de fora onde o
cabeçalho diz; os logs da RTX deixam de fora as linhas que nomeiam os arranjos, passos e canais do programa, e um arquivo salvo
aparece sem a sua pasta. Nada mais foi mudado. O Mamute é código da Universidade Federal do Rio Grande do Norte (LAPPS, licença MIT,
arXiv:2502.12350).

---

Autor: Cristiano Lima do Sacramento.
