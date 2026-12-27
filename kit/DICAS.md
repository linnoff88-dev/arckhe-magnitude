# DICAS: o que saber antes de baixar

Da documentação oficial, lida em 26/12/2026, salvo quando dito.

1. **Só modelo MoE se espalha pela memória e pelo SSD.** MoE é um modelo dividido em partes, os "especialistas". Só cerca de 5% trabalham em cada token. Modelo denso usa tudo o tempo todo e não roda em andares.
2. **A placa ainda tem um mínimo.** Ela precisa guardar pelo menos os especialistas em uso. Placa pequena demais não serve para modelo gigante.
3. **Caber inteiro na placa é o mais rápido.** Ler da RAM ou do SSD faz o modelo rodar, mas mais devagar.
4. **2 bits baixa menos; 4 bits fica mais perto do original.** No Mistral 5 Nano 95B, uma demonstração mostrou 33,1 GB em 2 bits, 44,3 GB em 3 bits e 61,9 GB em 4 bits.
5. **"Est." é estimativa.** O aplicativo calcula a velocidade para uma conversa longa. Não é medição. Veja a velocidade real em **Settings → Usage**.
6. **Compare antes de confiar.** Um usuário com RTX 5080 mediu 25,6 tok/s contra 79,5 no Ollama, com o mesmo arquivo, na versão 0.3.1 ([relato 269](https://github.com/magnitudedev/arckhe-magnitude/issues/269)). O relato foi fechado e a versão já mudou muito. Vale o hábito: teste os dois na sua máquina.
7. **Mais RAM ajuda.** Mais especialistas ficam na memória e menos saem do SSD. No Mac, a memória é dividida com o sistema e os outros programas.
8. **Deixe folga no disco.** O maior modelo da tabela pede 258 GB. SSD NVMe rápido ajuda quando o modelo não cabe na memória.
9. **O SSD não gasta com isso.** A leitura do modelo não grava nada nele. O download, sim, grava uma vez.
10. **Já tem modelos baixados?** O Magnitude acha arquivos GGUF do LM Studio, do Ollama, do llama.cpp e do Hugging Face e usa no lugar, sem copiar.
11. **Mudar a pasta não leva os modelos.** Ao trocar **Model storage**, o aplicativo mostra o comando para mover o que já existe.
12. **A licença do modelo é outra.** O Magnitude é Apache 2.0. Cada modelo tem a sua licença. Leia na página dele, principalmente para uso no trabalho. Isso vale também para as versões modificadas que aparecem na busca.
13. **NVIDIA antiga:** o caminho CUDA pede RTX 30 ou mais nova. AMD e Intel usam Vulkan. Mac com Intel usa só o processador.
14. **Trave a versão que funcionou.** Em **Settings → About** dá para fixar a versão ou voltar para outra. O programa muda quase todo dia.
15. **Primeira resposta lenta é normal.** O modelo sai da memória depois de uma hora parado e precisa carregar de novo.

Fontes: [README](https://github.com/magnitudedev/magnitude) · [Hardware](https://docs.magnitude.dev/hardware) · [Modelos](https://docs.magnitude.dev/models) · [FAQ](https://docs.magnitude.dev/faq)
