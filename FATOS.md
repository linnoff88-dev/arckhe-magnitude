# FATOS

Lidos em 26/12/2026. **Nada foi instalado ou rodado por nós.** Ao citar um número, diga quem mediu.

## O projeto

- Magnitude: motor de IA local, de código aberto, Apache 2.0. Cerca de 25 mil estrelas. Versão 0.3.53, de 25/12/2026. ([GitHub](https://github.com/magnitudedev/magnitude))
- Mac, Windows e Linux. Chip Apple (Metal), NVIDIA RTX 30 ou mais nova (CUDA), AMD e Intel (Vulkan) ou só processador. ([Hardware](https://docs.magnitude.dev/hardware))
- Com várias placas, pode dividir um modelo entre elas. ([Hardware](https://docs.magnitude.dev/hardware))
- Conecta com um clique: Pi, OpenCode, Hermes, OpenClaw, Codex, Claude Code, Oh My Pi e Cline. ([README](https://github.com/magnitudedev/magnitude))

## Como cabe

- Modelos MoE são divididos em especialistas, e "só ~5%" trabalham por token. Placa = camadas comuns e especialistas mais usados. RAM = os seguintes. SSD = o resto. ([README](https://github.com/magnitudedev/magnitude))
- A placa precisa guardar ao menos os especialistas ativos. Ler da RAM ou do SSD é mais lento que caber inteiro. ([Hardware](https://docs.magnitude.dev/hardware))
- Ler do SSD não grava nada nele. ([README](https://github.com/magnitudedev/magnitude))

## Velocidade: medição dos criadores

Tabela e método em [kit/TABELA.md](kit/TABELA.md). Página v0.3.40, de 18/12/2026. O Mistral foi medido na 0.3.40; Qwen4, Qwen 3.8 e DeepSeek, na 0.3.20.
Os tamanhos divergem entre as páginas oficiais: Mistral 30 e 33,1 GB; Qwen 3.8 66 e 70,1 GB; DeepSeek 249 e 258 GB.

## Nota dos modelos

Porcentagem em relação ao melhor modelo do momento, pelo índice da Epoch AI ou por estimativa dos criadores: DeepSeek V4.1 Flash 70%, Mistral 5 Nano 95B 62%, Muse Glimmer 1.5 30B 60% (denso, não roda em andares), Qwen 3.8 Flash Next 51%, Qwen4 35B-A3B 43%. ([Modelos](https://magnitude.dev/models))

## Magnitude e Strata

- Strata: MIT, cerca de 69 mil estrelas, versão 0.2.44, de 25/12/2026. Aplicativo para Windows, Linux e Mac. NVIDIA GTX 10 em diante, AMD, Intel Arc e chip Apple. ([README do Strata](https://github.com/Niko1221/Strata))
- Teste independente publicado em 23/12/2026 no dev.to: mini PC com Radeon 890M e 64 GB, Qwen4 35B em IQ3_XXS, sem decodificação especulativa. Magnitude 0.3.28: 20,6 a 20,9 tok/s, 113,6 a 116,6 s no total. Strata 0.2.40: 16,9 a 18,0 tok/s, 123,9 a 128,1 s. O Strata usou cerca de 1,5 GiB a menos de placa e deixou de 8 a 9 GiB a menos de RAM livre. Uma máquina, duas rodadas de cada: indício.
- A tabela dos criadores usa decodificação especulativa ligada. Os dois conjuntos de números não se comparam.
- Relato contrário: RTX 5080 16 GB, versão 0.3.1, 25,6 tok/s contra 79,5 no Ollama com o mesmo arquivo. Fechado. ([relato 269](https://github.com/magnitudedev/arckhe-magnitude/issues/269))

## Demonstração de terceiros

Vista em vídeo, não medida por nós: MacBook Pro M2 Pro de 16 GB com Qwen4 35B em 2 bits (36,8 GB, estimativa de 22 tok/s); PC com 31 GB de placa e 96 GB de RAM com Mistral 5 Nano 95B (2 bits 33,1 GB, estimativa 180; 3 bits 44,3 GB, estimativa 116; 4 bits 61,9 GB, estimativa 81).

## Não afirmar

- Que nós testamos o Magnitude.
- Que roda qualquer modelo, em qualquer computador, ou sem perder velocidade.
- Que a estimativa do aplicativo é velocidade medida.

## Qwen 4 35B, Qwen 3.8 27B e Qwen 3.6 35B (tabela do guia, lida em 26/12/2026)

- Não existe Qwen 3.8 de 35B nem Qwen 4 de 27B publicados. O 35B anterior é o Qwen 3.6.
- Notas do Qwen 4 e do 3.8: [gráfico da ficha do Qwen 4](https://huggingface.co/Qwen/Qwen4-35B-A3B). Terminal Bench 4.1, FrontierCode-AA e AutomationBench-AA foram medidos pela Artificial Analysis e citados pela Qwen.
- Notas do 3.6 (NL2Repo 29,4 e GPQA 86,0): [ficha do 3.6](https://huggingface.co/Qwen/Qwen3.6-35B-A3B), outra rodada de testes. Comparação aproximada.
- Artificial Analysis: 25 a 20 no lançamento ([The Decoder](https://the-decoder.com/alibabas-new-open-qwen-model-runs-tasks-for-0-55-roughly-6x-cheaper-than-its-predecessor/)). Em 26/12 a [página](https://artificialanalysis.ai/models/qwen4-35b-a3b) mostra 24 para o Qwen 4 e o considera lento por tarefa.
- [Página de modelos do Magnitude](https://magnitude.dev/models): Qwen 4 43%, 3.8 27B 44% (denso), 3.6 35B 29%.
- [Plotly, DataAnalyticsBench](https://plotly.com/blog/qwen4-35b-a3b-plotly-data-analytics-bench/), 43 tarefas de análise de dados, uma rodada por modelo, em serviço on-line: Qwen 4 34 de 43, mediana de 15 s por pergunta; 3.8 27B 38 de 43, mediana de 53 s; sem dado do 3.6. Ao repetir o teste com outros modelos, a Plotly viu notas mudarem até 3 pontos; não repetiu com estes dois.
- Tamanhos: Ollama, `qwen4:35b-a3b` 37 GB, `qwen3.8:27b` 18 GB, `qwen3.6:35b-a3b` 23 GB. Nada foi medido por nós.
