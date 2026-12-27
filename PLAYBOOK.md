# PLAYBOOK: da pasta vazia à IA local ligada na sua ferramenta

Guia: https://linnoff88-dev.github.io/arckhe-magnitude/guia/ · Quem faz: 🧠 você · ⚙️ programa · 🤖 Claude Code ou Codex

## 1. O que você vai construir

Um computador que roda um modelo de IA grande e o entrega ao Claude Code, ao Codex ou ao Hermes, com uma cópia da configuração antiga para voltar.

```text
leitor do kit → tabela → instalar → baixar modelo → medir → copiar configuração → conectar
                                                                    ↑                 |
                                                                    └──── voltar ─────┘
```

**O que rodamos:** os passos 1 e 2, em Linux ARM64, em 26/12/2026. **O que não rodamos:** os passos 3 a 7, que instalam e usam o Magnitude. Eles seguem a documentação oficial da mesma data.

## 2. Antes de começar

- Mac com macOS 15 ou mais novo, Windows 10 versão 1809 ou mais novo, ou Linux com glibc 2.34 ou mais nova.
- Python 3.8 ou mais novo e Git, só para o kit.
- Espaço no disco: de 33 a 258 GB por modelo da tabela.
- Custo: o kit e o Magnitude são grátis. Você paga a energia e a internet.

## 3. A árvore final

```text
magnitude/
├── kit/
│   ├── qual_maquina.py      lê a máquina e acha a linha da tabela
│   ├── maquinas.json        os números da tabela, usados pelo leitor
│   ├── copia_config.py     guarda a configuração, compara e traz de volta
│   ├── TABELA.md            os mesmos números, para ler
│   ├── CONECTAR.md          cópia, conexão e volta
│   ├── DICAS.md             15 dicas
│   ├── checklists/          mac.md, windows.md, linux.md
│   └── testes/              testes dos scripts
├── FATOS.md                 números com fonte e data
└── guia/                    a página
```

## 4. Passos

### Passo 1: pegar o kit e conferir 🤖

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 -m unittest discover -s kit/testes
```

Conferência: a última linha é `OK`.

### Passo 2: ler a máquina ⚙️

```sh
python3 kit/qual_maquina.py
```

Conferência: aparece `Máquina mais próxima:` ou `Não há máquina parecida na tabela`. No fim, `Nada foi instalado, baixado nem mudado.`

Pedido para a sua IA:

> Rode kit/qual_maquina.py e me explique o resultado. Diga qual modelo da tabela cabe no meu disco e o que a velocidade significa. Não instale nada.

### Passo 3: instalar o Magnitude 🧠

Baixe em [magnitude.dev/download](https://magnitude.dev/download) e siga a lista do seu sistema: [Mac](kit/checklists/mac.md), [Windows](kit/checklists/windows.md) ou [Linux](kit/checklists/linux.md).

Conferência, num terminal novo: `magnitude hardware` lista a sua máquina. A placa em uso aparece como `in use`.

### Passo 4: escolher e baixar o modelo 🧠

No aplicativo, escolha um dos recomendados e clique em **Download**. Pelo terminal:

```sh
magnitude models recommend
magnitude models pull "MODEL_ID"
```

Conferência: `magnitude models list` mostra o modelo.

### Passo 5: testar e medir 🧠

Faça em **Chat** a mesma pergunta que você faz no seu trabalho. Abra **Settings → Usage** e anote a velocidade.

Conferência: você tem a velocidade real ao lado da estimativa do aplicativo.

### Passo 6: copiar a configuração e conectar 🤖 🧠

Siga o [CONECTAR.md](kit/CONECTAR.md), nesta ordem: cópia, conexão, comando.

Rode só a linha da ferramenta que você vai conectar:

```sh
python3 kit/copia_config.py guardar claude-code
python3 kit/copia_config.py guardar codex
python3 kit/copia_config.py guardar hermes
```

Conferência: aparece `Cópia guardada em`.

Pedido para a sua IA:

> Leia kit/CONECTAR.md. Rode kit/copia_config.py guardar para a ferramenta que vou conectar e me mostre a pasta criada. Não conecte nada: eu faço isso no aplicativo.

Conferência final: a ferramenta responde com o modelo local.

### Passo 7: testar a volta 🧠

Clique em **Disconnect**, feche o Magnitude e abra a ferramenta.

Conferência: ela responde sem o Magnitude. Se não responder, traga a cópia de volta. Rode só a linha da ferramenta que você conectou:

```sh
python3 kit/copia_config.py voltar claude-code
python3 kit/copia_config.py voltar codex
python3 kit/copia_config.py voltar hermes
```

## 5. Uso contínuo

- Não há agendamento. O Magnitude precisa ficar aberto enquanto a ferramenta estiver conectada.
- Situação: `magnitude status` ou **Settings → General → Status**.
- Registros: `~/.magnitude/logs` (no Windows, `%USERPROFILE%\.magnitude\logs`).
- Fixe a versão que funcionou em **Settings → About**.

## 6. Quando der errado

| O que aparece | O que fazer |
|---|---|
| `Valor inválido:` no leitor | use números em GB, maiores que zero |
| `Não consegui ler a RAM` | informe com `--ram` |
| O comando `magnitude` não existe | abra um terminal novo; no Mac, abra o aplicativo uma vez |
| O modelo não carrega | feche programas pesados ou escolha menos bits |
| A ferramenta não vê o modelo | `magnitude connections sync` e reabra a ferramenta |
| A ferramenta parou de responder | abra o Magnitude ou desconecte |

## 7. Próximos passos

- Compare com o [Strata](https://linnoff88-dev.github.io/arckhe-magnitude/guia/), com o mesmo modelo e as mesmas perguntas.
- A tabela dos criadores mudou? Atualize `kit/maquinas.json` e `kit/TABELA.md` e rode os testes. Eles falham se os dois ficarem diferentes.
