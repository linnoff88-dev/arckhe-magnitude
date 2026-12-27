# PLAYBOOK: from an empty folder to local AI connected to your tool

Guide: https://linnoff88-dev.github.io/arckhe-magnitude/guia/en/ · Who does it: 🧠 you · ⚙️ program · 🤖 Claude Code or Codex

## 1. What you are going to build

A computer that runs a large AI model and serves it to Claude Code, Codex or Hermes, with a copy of the old configuration to go back to.

The kit is in Portuguese.

```text
kit reader → table → install → download model → measure → copy configuration → connect
                                                                    ↑                 |
                                                                    └──── go back ────┘
```

**What we ran:** steps 1 and 2, on Linux ARM64, on December 26, 2026. **What we did not run:** steps 3 to 7, which install and use Magnitude. They follow the official documentation from the same date.

## 2. Before you start

- Mac with macOS 15 or newer, Windows 10 version 1809 or newer, or Linux with glibc 2.34 or newer.
- Python 3.8 or newer and Git, only for the kit.
- Disk space: from 33 to 258 GB per model in the table.
- Cost: the kit and Magnitude are free. You pay for power and internet.

## 3. The final tree

```text
magnitude/
├── kit/
│   ├── qual_maquina.py      reads the machine and finds the table row
│   ├── maquinas.json        the table numbers, used by the reader
│   ├── copia_config.py      saves the configuration, compares it and brings it back
│   ├── TABELA.md            the same numbers, for reading (in Portuguese)
│   ├── CONECTAR.md          copy, connection and going back (in Portuguese)
│   ├── DICAS.md             15 tips (in Portuguese)
│   ├── checklists/          mac.md, windows.md, linux.md (in Portuguese)
│   └── testes/              script tests
├── FATOS.md                 numbers with source and date (in Portuguese)
└── guia/                    the page
```

## 4. Steps

### Step 1: get the kit and check it 🤖

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 -m unittest discover -s kit/testes
```

Check: the last line is `OK`.

### Step 2: read the machine ⚙️

```sh
python3 kit/qual_maquina.py
```

Check: you see `Máquina mais próxima:` (Closest machine) or `Não há máquina parecida na tabela` (There is no similar machine in the table). At the end, `Nada foi instalado, baixado nem mudado.` (Nothing was installed, downloaded or changed.)

Request for your AI:

> Run kit/qual_maquina.py and explain the result to me. Tell me which model in the table fits on my disk and what the speed means. Do not install anything.

### Step 3: install Magnitude 🧠

Download it at [magnitude.dev/download](https://magnitude.dev/download) and follow the checklist for your system: [Mac](kit/checklists/mac.md), [Windows](kit/checklists/windows.md) or [Linux](kit/checklists/linux.md) (all three in Portuguese).

Check, in a new terminal: `magnitude hardware` lists your machine. The graphics card in use shows as `in use`.

### Step 4: choose and download the model 🧠

In the app, choose one of the recommended models and click **Download**. From the terminal:

```sh
magnitude models recommend
magnitude models pull "MODEL_ID"
```

Check: `magnitude models list` shows the model.

### Step 5: test and measure 🧠

In **Chat**, ask the same question you ask in your work. Open **Settings → Usage** and write down the speed.

Check: you have the real speed next to the app's estimate.

### Step 6: copy the configuration and connect 🤖 🧠

Follow [CONECTAR.md](kit/CONECTAR.md) (in Portuguese), in this order: copy, connection, command.

Run only the line for the tool you are going to connect:

```sh
python3 kit/copia_config.py guardar claude-code
python3 kit/copia_config.py guardar codex
python3 kit/copia_config.py guardar hermes
```

Check: you see `Cópia guardada em` (Copy saved in).

Request for your AI:

> Read kit/CONECTAR.md. Run kit/copia_config.py guardar for the tool I am going to connect and show me the folder it created. Do not connect anything: I will do that in the app.

Final check: the tool answers with the local model.

### Step 7: test going back 🧠

Click **Disconnect**, close Magnitude and open the tool.

Check: it answers without Magnitude. If it does not answer, bring the copy back. Run only the line for the tool you connected:

```sh
python3 kit/copia_config.py voltar claude-code
python3 kit/copia_config.py voltar codex
python3 kit/copia_config.py voltar hermes
```

## 5. Ongoing use

- There is no scheduling. Magnitude needs to stay open while the tool is connected.
- Status: `magnitude status` or **Settings → General → Status**.
- Logs: `~/.magnitude/logs` (on Windows, `%USERPROFILE%\.magnitude\logs`).
- Pin the version that worked in **Settings → About**.

## 6. When something goes wrong

| What you see | What to do |
|---|---|
| `Valor inválido:` (Invalid value) in the reader | use numbers in GB, greater than zero |
| `Não consegui ler a RAM` (I could not read the RAM) | enter it with `--ram` |
| The `magnitude` command does not exist | open a new terminal; on Mac, open the app once |
| The model does not load | close heavy programs or choose fewer bits |
| The tool does not see the model | `magnitude connections sync` and reopen the tool |
| The tool stopped answering | open Magnitude or disconnect |

## 7. Next steps

- Compare it with [Strata](https://linnoff88-dev.github.io/arckhe-magnitude/guia/en/), with the same model and the same questions.
- Did the creators' table change? Update `kit/maquinas.json` and `kit/TABELA.md` (in Portuguese) and run the tests. They fail if the two are different.
