# 🧊 Magnitude: ejecuta una IA más grande que tu tarjeta

[![Magnitude](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-magnitude/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Magnitude es un programa gratuito y abierto que ejecuta modelos de IA en tu computadora, incluso cuando no caben en la tarjeta gráfica. Reparte el modelo entre la tarjeta, la memoria RAM y el SSD. Este kit en portugués te ayuda a saber qué esperar de tu máquina antes de descargar decenas de gigabytes. También te ayuda a instalar siguiendo una lista y a conectar el modelo con Claude Code, Codex o Hermes, con una copia para volver atrás. Necesitas un Mac, Windows o Linux de 64 bits y espacio en el disco.

El kit está en portugués.

## 📖 Guía de uso

https://linnoff88-dev.github.io/arckhe-magnitude/guia/es/

Para repetir el camino desde cero: [PLAYBOOK.es.md](PLAYBOOK.es.md).

**No hemos instalado ni ejecutado nada de Magnitude.** El kit organiza la documentación oficial, leída el 26/12/2026. Cada número dice quién lo midió.
Este kit no es oficial. El programa está en [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude), con licencia Apache 2.0.

## Pídeselo a tu IA

Pega esto en Claude Code, en Codex o en otra IA que trabaje con los archivos de tu computadora:

> Descarga el repositorio https://github.com/linnoff88-dev/arckhe-magnitude en una carpeta nueva y explícame en pocas frases qué hace. Después ejecuta el script kit/qual_maquina.py, que solo lee la memoria, la tarjeta y el disco, y muéstrame el resultado en lenguaje sencillo. No instales Magnitude ni descargues ningún modelo sin mi autorización.

## Cuánto cuesta

La guía, el kit y Magnitude son gratuitos, y el modelo local no cobra por pregunta. Necesitas tener la computadora, espacio en el disco e internet para descargar, y pagas la electricidad. Solo gasta tu plan lo que pidas a una IA por suscripción, como Claude Code o Codex. Sus precios están en los sitios oficiales.

## Qué incluye el kit

Este kit sirve para que elijas, instales y conectes una IA grande en tu computadora sin descargar en vano y sin perder tu configuración. Para eso, recibes:

**Las piezas principales**

- **[Lector de tu máquina](kit/qual_maquina.py)**: mira la RAM, la tarjeta y el disco y muestra la línea más parecida de la tabla. Avisa cuando no hay ninguna máquina parecida.
- **[Tabla de máquinas y modelos](kit/TABELA.md)** (en portugués): 7 computadoras y 4 modelos, con fecha, versión y quién midió.
- **[Guía de conexión](kit/CONECTAR.md)** (en portugués): qué cambia en Claude Code, Codex y Hermes, la copia previa y cómo volver atrás.
- **[Copia y restauración de la configuración](kit/copia_config.py)**: guarda los archivos antes de conectar, muestra qué cambió y lo recupera sin borrar nada.
- **Listas para [Mac](kit/checklists/mac.md) (en portugués), [Windows](kit/checklists/windows.md) (en portugués) y [Linux](kit/checklists/linux.md) (en portugués)**: qué revisar antes, la instalación, el primer uso y cómo quitarlo.

**Lo que viene además**

- **[15 consejos](kit/DICAS.md)** (en portugués): bits, disco, estimación, licencia del modelo y otras trampas.
- **[Playbook](PLAYBOOK.es.md)**: el camino completo, desde la carpeta vacía hasta la herramienta conectada.
- **[Ficha de datos](FATOS.md)** (en portugués): cada número con su fuente y su fecha.
- **[Pruebas automáticas](kit/testes)**: las 7 máquinas, tarjetas antiguas, valores no válidos y la restauración de la configuración.

---

## El proceso, de principio a fin

1. ⚙️ **Leer la máquina:** `python3 kit/qual_maquina.py` (en Windows, `py kit\qual_maquina.py`). Solo lee: no instala, no descarga y no usa la red.
2. 🧠 **Elegir el modelo:** compara el resultado con la [tabla](kit/TABELA.md) (en portugués) y los [consejos](kit/DICAS.md) (en portugués).
3. 🧠 **Instalar:** descarga en [magnitude.dev/download](https://magnitude.dev/download) y sigue la [lista de tu sistema](kit/checklists).
4. ⚙️ **Descargar y probar:** Magnitude recomienda modelos. Elige uno, haz clic en **Download** y haz una pregunta en **Chat**.
5. 🧠 **Medir:** mira la velocidad real en **Settings → Usage**.
6. ⚙️ 🧠 **Copiar la configuración y conectar:** `python3 kit/copia_config.py guardar claude-code` (o `codex`, `hermes`) y después [CONECTAR.md](kit/CONECTAR.md) (en portugués).
7. 🧠 **Volver atrás, si quieres:** **Disconnect**, abre de nuevo la herramienta y ejecuta `python3 kit/copia_config.py comparar claude-code` (o `codex`, `hermes`: la herramienta que conectaste). Si hace falta, `voltar` en lugar de `comparar`.

## Instalación técnica

Necesita Python 3.8 o más reciente. No hay dependencias.

```sh
git clone https://github.com/linnoff88-dev/arckhe-magnitude.git
cd magnitude
python3 kit/qual_maquina.py
```

Simular otra computadora (valores en GB):

```sh
python3 kit/qual_maquina.py --vram 12 --ram 32 --disco 300
python3 kit/qual_maquina.py --tipo mac --ram 48 --chip "M4 Pro"
```

| Salida | Qué significa |
|---|---|
| 0 | encontró una máquina parecida |
| 2 | no hay ninguna máquina parecida en la tabla |
| 1 | valor no válido o RAM ilegible |

El lector detecta tarjetas NVIDIA (con `nvidia-smi`), Mac y DGX Spark. Las NVIDIA anteriores a la RTX 30 salen sin número. Las tarjetas AMD o Intel no se detectan, y la tabla de los creadores no tiene ninguna línea para ellas.

Ejecutar las pruebas:

```sh
python3 -m unittest discover -s kit/testes
```

Son 21 pruebas. El 26/12/2026 pasaron en Linux ARM64. En Mac y en Windows los scripts aún no se han probado.

## Mira también

[Strata no Seu PC](https://linnoff88-dev.github.io/arckhe-magnitude/guia/es/): la misma idea con otro programa.

## Licencia

El texto y el script de este kit usan la licencia [MIT](LICENSE). Magnitude es de otro proyecto y usa Apache 2.0. Cada modelo tiene su propia licencia.
