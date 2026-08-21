# Modelos e hardware de IA

Voice2Win separa três tipos de trabalho de modelo. Compreender a diferença torna o modelo de inteligência artificial (IA) e as configurações de hardware muito mais fáceis.

| Carga de trabalho | Finalidade | Tecnologia |
| --- | --- | --- |
| Transcrição principal | Ditado normal, comandos de voz, transcrição em bloco e retranscrição | Sussurro ou Periquito |
| Transcrição de fluxo | Resultados provisórios muito iniciais durante a gravação | Modelo online Sherpa-ONNX separado |
| Aprimoramento de IA | Revisa ou transforma texto | Modelo Gemma integrado, Ollama, LM Studio ou uma instância Voice2Win compartilhada |

O Periquito é um mecanismo de transcrição principal, não um modelo de fluxo.

## Sussurro ou Periquito

### Sussurro

OpenAI Whisper oferece reconhecimento offline muito bom em vários idiomas. Ele usa mais recursos e geralmente é mais lento que o Periquito. A aceleração da placa gráfica é recomendada para modelos grandes e transcrição de blocos em tempo real.

### Periquito

NVIDIA Parakeet V3 é muito mais eficiente e funciona bem no processador principal. Pode ser um pouco menos livre de erros do que o Whisper e oferece suporte a um conjunto menor de idiomas. Selecione-o quando a velocidade e o menor uso de recursos forem mais importantes do que a cobertura multilíngue máxima.

As configurações de **Modelos AI** mostram apenas modelos pertencentes ao motor selecionado. Use **Gerenciar modelos** para baixar ou remover arquivos de modelo. A lista Modelo Atual da janela principal seleciona entre os modelos baixados.

## Atribuição de tempo de execução

A tabela **processador principal (CPU)/placas gráficas (GPU) e atribuição de modelo de IA** atribui transcrição de áudio e aprimoramento de IA de forma independente.

- **Processador principal (CPU)** é a escolha mais compatível, mas pode ser mais lento.
- **Placa gráfica (GPU)** acelera as cargas de trabalho suportadas e mostra um aviso de desempenho se a carga de trabalho escolhida for lenta ou não tiver memória gráfica suficiente.
- **Ollama ou LM Studio** podem fornecer aprimoramento de IA a partir de um servidor local. Insira seu host e porta, pesquise a rede local do Protocolo de Internet versão 4 (IPv4), se desejar, atualize a lista de modelos e selecione um modelo relatado.
- **A instância compartilhada do Voice2Win** pode fornecer transcrição de áudio, aprimoramento de IA ou ambos de outro computador.

A alteração de um tempo de execução recarrega o modelo afetado em segundo plano e pode levar algum tempo.

## Aceleração por plataforma

- Whisper e AI Enhancement integrado usam aceleração gráfica Vulkan no Windows e Linux; macOS usa seu caminho gráfico nativo.
- A transcrição de fluxo do Parakeet e do Windows usa DirectML para aceleração gráfica.
- O processador principal permanece disponível como substituto.

Voice2Win evita deliberadamente agrupar tempos de execução CUDA devido ao tamanho do pacote. Um driver gráfico atual com suporte Vulkan ou DirectML é mais importante do que instalar o CUDA separadamente.

## Planejamento de memória

Os modelos de fala e IA podem residir ao mesmo tempo. O requisito combinado de memória é importante:

- Se a memória gráfica dedicada for insuficiente, escolha modelos menores ou com maior quantização.
- Atribua uma carga de trabalho ao processador principal e outra à placa gráfica.
- Evite carregar um modelo cujas estimativas de aviso excedam a memória disponível do sistema ou gráfica; paginação pesada pode fazer com que todo o computador pare de responder.
- Use o local de armazenamento alternativo do modelo AI quando a capacidade do disco, em vez da memória, for a limitação.

## Servidores externos de IA

Ollama usa como padrão a porta `11434`; O padrão do LM Studio é a porta `1234`. Voice2Win consulta a lista de modelos do servidor selecionado e envia prompts de aprimoramento apenas para esse servidor configurado. A disponibilidade do servidor, a privacidade e o comportamento do modelo são de responsabilidade da instalação do servidor.

## Compartilhando um tempo de execução do Voice2Win

Um computador Voice2Win pode expor seus modelos de fala e IA atualmente carregados para outras instâncias do Voice2Win:

1. Em **Configurações → Modelos de IA**, habilite o compartilhamento de tempo de execução.
2. Escolha uma porta e opcionalmente uma senha.
3. No outro computador, adicione uma instância compartilhada do Voice2Win, insira o nome do computador ou endereço IPv4, porta e senha ou pesquise na rede local.
4. Atribua transcrição de áudio e/ou aprimoramento de IA à linha remota.

Os clientes conectados e as informações do último uso são mostrados no computador compartilhado. Mantenha as versões alinhadas; uma incompatibilidade de versão pode causar problemas de compatibilidade. Uma instância que esteja consumindo um tempo de execução compartilhado não poderá compartilhar esse tempo de execução posteriormente.

Este recurso envia dados de carga de trabalho pela conexão de rede configurada. Use uma rede confiável e uma senha quando outros usuários puderem acessar a porta.

