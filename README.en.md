# 🧊 Magnitude: run an AI bigger than your graphics card

[![Magnitude](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-magnitude/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

Magnitude is a free, open program that runs AI models on your computer. It works even when they do not fit on the graphics card. It splits the model between the card, the RAM and the SSD. This kit helps you see what to expect from your machine before downloading tens of gigabytes. It also helps you install by following a list. Then you connect the model to Claude Code, Codex or Hermes, with a backup so you can go back. You need a 64-bit Mac, Windows or Linux computer and disk space.

The kit is in Portuguese.

## 📖 User guide

https://linnoff88-dev.github.io/arckhe-magnitude/guia/en/

To repeat the whole path from scratch: [PLAYBOOK.en.md](PLAYBOOK.en.md).

**We have not installed or run any part of Magnitude.** The kit organizes the official documentation, read on 26/12/2026. Each number says who measured it.
This kit is not official. The program is at [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude), under the Apache 2.0 license.

## Ask your AI

Paste this into Claude Code, Codex or another AI that works with the files on your computer:

> Download the repository https://github.com/linnoff88-dev/arckhe-magnitude into a new folder and explain in a few sentences what it does. Then run the script kit/qual_maquina.py, which only reads the memory, the graphics card and the disk, and show me the result in plain language. Do not install Magnitude and do not download any model until I approve it.

## How much it costs

The guide, the kit and Magnitude are free, and the local model does not charge per question. You need to have the computer, disk space and internet for downloading, and you pay for the electricity. Your plan is only used by what you ask a subscription AI, such as Claude Code or Codex. Their prices are on the official websites.

## What's in the kit

This kit helps you choose, install and connect a large AI on your computer. It helps you avoid useless downloads and losing your settings. For that, you get:

**The main pieces**

- **[Your machine reader](kit/qual_maquina.py)**: checks RAM, graphics card and disk and shows the closest row in the table. It warns you when there is no similar machine.
- **[Table of machines and models](kit/TABELA.md)** (in Portuguese): 7 computers and 4 models, with date, version and who measured.
- **[Connection guide](kit/CONECTAR.md)** (in Portuguese): what changes in Claude Code, Codex and Hermes, the backup beforehand and how to go back.
- **[Settings backup and restore](kit/copia_config.py)**: saves the files before connecting, shows what changed and brings them back without deleting anything.
- **Lists for [Mac](kit/checklists/mac.md) (in Portuguese), [Windows](kit/checklists/windows.md) (in Portuguese) and [Linux](kit/checklists/linux.md) (in Portuguese)**: what to check first, installation, first use and how to remove it.

**Also included**

- **[15 tips](kit/DICAS.md)** (in Portuguese): bits, disk, estimates, model license and other traps.
- **[Playbook](PLAYBOOK.en.md)**: the whole path, from the empty folder to the connected tool.
- **[Fact sheet](FATOS.md)** (in Portuguese): each number with its source and date.
- **[Automated tests](kit/testes)**: the 7 machines, old graphics cards, invalid values and restoring the settings.

---

## The process, from start to finish

1. ⚙️ **Read the machine:** `python3 kit/qual_maquina.py` (on Windows, `py kit\qual_maquina.py`). It only reads: it does not install, download or use the network.
2. 🧠 **Choose the model:** compare the result with the [table](kit/TABELA.md) (in Portuguese) and the [tips](kit/DICAS.md) (in Portuguese).
3. 🧠 **Install:** download from [magnitude.dev/download](https://magnitude.dev/download) and follow the [list for your system](kit/checklists).
4. ⚙️ **Download and test:** Magnitude recommends models. Choose one, click **Download** and ask a question in **Chat**.
5. 🧠 **Measure:** see the real speed in **Settings → Usage**.
6. ⚙️ 🧠 **Back up the settings and connect:** `python3 kit/copia_config.py guardar claude-code` (or `codex`, `hermes`) and then [CONECTAR.md](kit/CONECTAR.md) (in Portuguese).
7. 🧠 **Go back, if you want:** **Disconnect**, reopen the tool and run `python3 kit/copia_config.py comparar claude-code` (or `codex`, `hermes`: the tool you connected). If needed, use `voltar` instead of `comparar`.

## Technical installation

You need Python 3.8 or newer. There are no dependencies.

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 kit/qual_maquina.py
```

Simulate another computer (values in GB):

```sh
python3 kit/qual_maquina.py --vram 12 --ram 32 --disco 300
python3 kit/qual_maquina.py --tipo mac --ram 48 --chip "M4 Pro"
```

| Exit code | What it means |
|---|---|
| 0 | found a similar machine |
| 2 | there is no similar machine in the table |
| 1 | invalid value or unreadable RAM |

The reader detects NVIDIA cards (through `nvidia-smi`), Mac and DGX Spark. NVIDIA cards older than the RTX 30 get no number. AMD or Intel cards are not detected, and the creators' table has no row for them.

Run the tests:

```sh
python3 -m unittest discover -s kit/testes
```

There are 21 tests. On 26/12/2026 they passed on Linux ARM64. The scripts have not been tested on Mac or Windows yet.

## See also

[Strata on Your PC](https://linnoff88-dev.github.io/arckhe-magnitude/guia/en/): the same idea with another program.

## License

The text and the script in this kit use the [MIT](LICENSE) license. Magnitude belongs to another project and uses Apache 2.0. Each model has its own license.
