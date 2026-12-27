# 🧊 Magnitude: rode uma IA maior que a sua placa

[![Magnitude](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-magnitude/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O Magnitude é um programa grátis e aberto que roda modelos de IA no seu computador, mesmo quando eles não cabem na placa de vídeo. Ele divide o modelo entre a placa, a memória RAM e o SSD. Este kit em português ajuda você a ver o que esperar da sua máquina antes de baixar dezenas de gigabytes, instalar por uma lista e ligar o modelo no Claude Code, no Codex ou no Hermes, com cópia para voltar. Você precisa de um Mac, Windows ou Linux de 64 bits e de espaço no disco.

## 📖 Guia de uso

https://linnoff88-dev.github.io/arckhe-magnitude/guia/

Para refazer o caminho do zero: [PLAYBOOK.md](PLAYBOOK.md).

**Nada do Magnitude foi instalado ou rodado por nós.** O kit organiza a documentação oficial, lida em 26/12/2026. Cada número diz quem mediu.
Este kit não é oficial. O programa está em [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude), com licença Apache 2.0.

## Peça para a sua IA

Cole no Claude Code, no Codex ou em outra IA que trabalhe nos arquivos do seu computador:

> Baixe o repositório https://github.com/linnoff88-dev/arckhe-magnitude para uma pasta nova e me explique em poucas frases o que ele faz. Depois rode o script kit/qual_maquina.py, que só lê a memória, a placa e o disco, e me mostre o resultado em linguagem simples. Não instale o Magnitude e não baixe nenhum modelo sem o meu sim.

## Quanto custa

O guia, o kit e o Magnitude são grátis, e o modelo local não cobra por pergunta. Você precisa ter o computador, espaço no disco e internet para baixar, e paga a energia. Só gasta plano o que você pedir a uma IA por assinatura, como o Claude Code ou o Codex. Os preços delas estão nos sites oficiais.

## O que vem no kit

Este kit serve para você escolher, instalar e ligar uma IA grande no seu computador sem baixar à toa e sem perder a sua configuração. Para isso, você recebe:

**As peças principais**

- **[Leitor da sua máquina](kit/qual_maquina.py)**: vê RAM, placa e disco e mostra a linha mais próxima da tabela. Avisa quando não há máquina parecida.
- **[Tabela de máquinas e modelos](kit/TABELA.md)**: 7 computadores e 4 modelos, com data, versão e quem mediu.
- **[Guia de conexão](kit/CONECTAR.md)**: o que muda no Claude Code, no Codex e no Hermes, a cópia antes e como voltar.
- **[Cópia e volta da configuração](kit/copia_config.py)**: guarda os arquivos antes de conectar, mostra o que mudou e traz de volta sem apagar nada.
- **Listas para [Mac](kit/checklists/mac.md), [Windows](kit/checklists/windows.md) e [Linux](kit/checklists/linux.md)**: o que conferir antes, a instalação, o primeiro uso e como tirar.

**O que vem junto**

- **[15 dicas](kit/DICAS.md)**: bits, disco, estimativa, licença do modelo e outras pegadinhas.
- **[Playbook](PLAYBOOK.md)**: o caminho inteiro, da pasta vazia à ferramenta ligada.
- **[Ficha de fatos](FATOS.md)**: cada número com a fonte e a data.
- **[Testes automáticos](kit/testes)**: as 7 máquinas, placas antigas, valores inválidos e a volta da configuração.

---

## O processo, do início ao fim

1. ⚙️ **Ler a máquina:** `python3 kit/qual_maquina.py` (no Windows, `py kit\qual_maquina.py`). Só lê: não instala, não baixa e não usa a rede.
2. 🧠 **Escolher o modelo:** compare o resultado com a [tabela](kit/TABELA.md) e as [dicas](kit/DICAS.md).
3. 🧠 **Instalar:** baixe em [magnitude.dev/download](https://magnitude.dev/download) e siga a [lista do seu sistema](kit/checklists).
4. ⚙️ **Baixar e testar:** o Magnitude recomenda modelos. Escolha um, clique em **Download** e faça uma pergunta em **Chat**.
5. 🧠 **Medir:** veja a velocidade real em **Settings → Usage**.
6. ⚙️ 🧠 **Copiar a configuração e conectar:** `python3 kit/copia_config.py guardar claude-code` (ou `codex`, `hermes`) e depois o [CONECTAR.md](kit/CONECTAR.md).
7. 🧠 **Voltar, se quiser:** **Disconnect**, reabrir a ferramenta e `python3 kit/copia_config.py comparar claude-code` (ou `codex`, `hermes`: a ferramenta que você conectou). Se preciso, `voltar` no lugar de `comparar`.

## Instalação técnica

Precisa de Python 3.8 ou mais novo. Não há dependências.

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 kit/qual_maquina.py
```

Simular outro computador (valores em GB):

```sh
python3 kit/qual_maquina.py --vram 12 --ram 32 --disco 300
python3 kit/qual_maquina.py --tipo mac --ram 48 --chip "M4 Pro"
```

| Saída | O que quer dizer |
|---|---|
| 0 | achou máquina parecida |
| 2 | não há máquina parecida na tabela |
| 1 | valor inválido ou RAM ilegível |

O leitor detecta placas NVIDIA (pelo `nvidia-smi`), Mac e DGX Spark. NVIDIA anterior à RTX 30 sai sem número. Placa AMD ou Intel não é detectada, e a tabela dos criadores não tem linha para elas.

Rodar os testes:

```sh
python3 -m unittest discover -s kit/testes
```

São 21 testes. Em 26/12/2026 passaram em Linux ARM64. No Mac e no Windows os scripts ainda não foram testados.

## Veja também

[Strata no Seu PC](https://linnoff88-dev.github.io/arckhe-magnitude/guia/): a mesma ideia com outro programa.

## Licença

O texto e o script deste kit usam a licença [MIT](LICENSE). O Magnitude é de outro projeto e usa Apache 2.0. Cada modelo tem a sua própria licença.
