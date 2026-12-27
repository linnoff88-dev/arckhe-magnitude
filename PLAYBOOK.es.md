# PLAYBOOK: de la carpeta vacía a la IA local conectada a tu herramienta

Guía: https://linnoff88-dev.github.io/arckhe-magnitude/guia/es/ · Quién lo hace: 🧠 tú · ⚙️ programa · 🤖 Claude Code o Codex

## 1. Qué vas a construir

Una computadora que ejecuta un modelo de IA grande y lo entrega a Claude Code, a Codex o a Hermes, con una copia de la configuración anterior para volver.

El kit está en portugués.

```text
lector del kit → tabla → instalar → descargar modelo → medir → copiar configuración → conectar
                                                                        ↑                 |
                                                                        └──── volver ─────┘
```

**Lo que ejecutamos:** los pasos 1 y 2, en Linux ARM64, el 26/12/2026. **Lo que no ejecutamos:** los pasos 3 a 7, que instalan y usan Magnitude. Siguen la documentación oficial de la misma fecha.

## 2. Antes de empezar

- Mac con macOS 15 o más nuevo, Windows 10 versión 1809 o más nuevo, o Linux con glibc 2.34 o más nueva.
- Python 3.8 o más nuevo y Git, solo para el kit.
- Espacio en disco: de 33 a 258 GB por modelo de la tabla.
- Costo: el kit y Magnitude son gratis. Tú pagas la electricidad e internet.

## 3. El árbol final

```text
magnitude/
├── kit/
│   ├── qual_maquina.py      lee la máquina y encuentra la línea de la tabla
│   ├── maquinas.json        los números de la tabla, usados por el lector
│   ├── copia_config.py     guarda la configuración, compara y la recupera
│   ├── TABELA.md            los mismos números, para leer (en portugués)
│   ├── CONECTAR.md          copia, conexión y vuelta (en portugués)
│   ├── DICAS.md             15 consejos (en portugués)
│   ├── checklists/          mac.md, windows.md, linux.md (en portugués)
│   └── testes/              pruebas de los scripts
├── FATOS.md                 números con fuente y fecha (en portugués)
└── guia/                    la página
```

## 4. Pasos

### Paso 1: obtener el kit y comprobar 🤖

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 -m unittest discover -s kit/testes
```

Comprobación: la última línea es `OK`.

### Paso 2: leer la máquina ⚙️

```sh
python3 kit/qual_maquina.py
```

Comprobación: aparece `Máquina mais próxima:` (máquina más parecida) o `Não há máquina parecida na tabela` (no hay una máquina parecida en la tabla). Al final, `Nada foi instalado, baixado nem mudado.` (no se instaló, descargó ni cambió nada).

Pedido para tu IA:

> Ejecuta kit/qual_maquina.py y explícame el resultado. Di qué modelo de la tabla cabe en mi disco y qué significa la velocidad. No instales nada.

### Paso 3: instalar Magnitude 🧠

Descárgalo en [magnitude.dev/download](https://magnitude.dev/download) y sigue la lista de tu sistema (en portugués): [Mac](kit/checklists/mac.md), [Windows](kit/checklists/windows.md) o [Linux](kit/checklists/linux.md).

Comprobación, en una terminal nueva: `magnitude hardware` muestra tu máquina. La tarjeta en uso aparece como `in use`.

### Paso 4: elegir y descargar el modelo 🧠

En la aplicación, elige uno de los recomendados y haz clic en **Download**. Desde la terminal:

```sh
magnitude models recommend
magnitude models pull "MODEL_ID"
```

Comprobación: `magnitude models list` muestra el modelo.

### Paso 5: probar y medir 🧠

Haz en **Chat** la misma pregunta que haces en tu trabajo. Abre **Settings → Usage** y anota la velocidad.

Comprobación: tienes la velocidad real al lado de la estimación de la aplicación.

### Paso 6: copiar la configuración y conectar 🤖 🧠

Sigue [CONECTAR.md](kit/CONECTAR.md) (en portugués), en este orden: copia, conexión, comando.

Ejecuta solo la línea de la herramienta que vas a conectar:

```sh
python3 kit/copia_config.py guardar claude-code
python3 kit/copia_config.py guardar codex
python3 kit/copia_config.py guardar hermes
```

Comprobación: aparece `Cópia guardada em` (copia guardada en).

Pedido para tu IA:

> Lee kit/CONECTAR.md. Ejecuta kit/copia_config.py guardar para la herramienta que voy a conectar y muéstrame la carpeta creada. No conectes nada: eso lo hago yo en la aplicación.

Comprobación final: la herramienta responde con el modelo local.

### Paso 7: probar la vuelta 🧠

Haz clic en **Disconnect**, cierra Magnitude y abre la herramienta.

Comprobación: responde sin Magnitude. Si no responde, recupera la copia. Ejecuta solo la línea de la herramienta que conectaste:

```sh
python3 kit/copia_config.py voltar claude-code
python3 kit/copia_config.py voltar codex
python3 kit/copia_config.py voltar hermes
```

## 5. Uso continuo

- No hay programación de tareas. Magnitude debe seguir abierto mientras la herramienta esté conectada.
- Estado: `magnitude status` o **Settings → General → Status**.
- Registros: `~/.magnitude/logs` (en Windows, `%USERPROFILE%\.magnitude\logs`).
- Fija la versión que funcionó en **Settings → About**.

## 6. Cuando algo falle

| Lo que aparece | Qué hacer |
|---|---|
| `Valor inválido:` (valor no válido) en el lector | usa números en GB, mayores que cero |
| `Não consegui ler a RAM` (no pude leer la RAM) | indícala con `--ram` |
| El comando `magnitude` no existe | abre una terminal nueva; en Mac, abre la aplicación una vez |
| El modelo no carga | cierra programas pesados o elige menos bits |
| La herramienta no ve el modelo | `magnitude connections sync` y vuelve a abrir la herramienta |
| La herramienta dejó de responder | abre Magnitude o desconecta |

## 7. Próximos pasos

- Compara con [Strata](https://linnoff88-dev.github.io/arckhe-magnitude/guia/es/), con el mismo modelo y las mismas preguntas.
- ¿Cambió la tabla de los creadores? Actualiza `kit/maquinas.json` y `kit/TABELA.md` y ejecuta las pruebas. Fallan si los dos quedan diferentes.
