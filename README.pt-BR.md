# Tensyum-Seismic

**Tensyum-Seismic** modela e inverte ondas sísmicas em placas de vídeo e processadores de qualquer fabricante e dá o mesmo resultado,
bit a bit, em todos eles. A simulação renderiza os próprios filmes enquanto roda, na mesma placa, e os filmes também saem com os
mesmos bits. É construído sobre o **Tensyum**, uma linguagem de programação e o seu compilador criados por Cristiano Lima do
Sacramento (Lumikiza).

Este repositório guarda os **logs, as saídas e os filmes das rodadas**, como as máquinas os escreveram, para que qualquer pessoa
veja o que foi rodado e o que saiu. Não tem código-fonte nem programa, e não descreve como a linguagem ou o seu compilador funcionam.

English version: [README.md](README.md).

## Os resultados

| | resultado | onde |
|---|---|---|
| 4 | **Uma onda sísmica atravessando um domo de sal em 3D, filmada pela própria simulação:** 512³ células, os mesmos quadros bit a bit numa placa NVIDIA e na placa da Apple; contra o Devito na mesma placa, o tiro do Marmousi2 1,44 vez mais rápido e o seu gradiente para inversão 8,4 vezes; o Mamute (o código sísmico do LAPPS/UFRN) no Tensyum, os mesmos traços e o mesmo filme na NVIDIA e na placa e no processador da Apple; cinco programas sísmicos com um só estado em dez máquinas de quatro fabricantes | [publications/4-seismic-film/](publications/4-seismic-film/README.pt-BR.md) |

A pasta de cada publicação tem uma página com cada número que ela dá, o arquivo e a linha em que ele está, e como conferi-lo.

---

Autor: Cristiano Lima do Sacramento.
