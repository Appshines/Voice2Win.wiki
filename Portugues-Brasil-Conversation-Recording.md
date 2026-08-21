# Gravação de conversa

A Gravação de Conversa captura uma discussão com várias pessoas, transcreve a fala e atribui contribuições aos palestrantes detectados. O recurso usa modelos separados de reconhecimento de alto-falante, além do modelo de transcrição normal.

## Prepare o recurso

1. Abra **Configurações → Gravação de conversas**.
2. Selecione um modelo de reconhecimento de alto-falante.
3. Use **Gerenciar modelos** para baixar os arquivos necessários.
4. Volte para a guia Gravação de conversas e ative a gravação.

As famílias de modelos disponíveis possuem diferentes características de licença e qualidade:

- **Padrão** usa Pyannote Segmentation 3.0 com embeddings CAM++. É compacto e usa licenças permissivas MIT/Apache 2.0 adequadas para uso comercial.
**Alta qualidade** usa Reverb Diarization com embeddings NVIDIA TitaNet-Large para maior separação dos alto-falantes. Seu modelo de licença permite apenas uso não comercial.

Verifique a licença do modelo antes de escolhê-lo para gravações profissionais ou comerciais.

## Durante uma conversa

- **Pausa em segundos para uma nova seção** controla quando uma pausa inicia uma nova seção de conversa.
- **Alto-falantes esperados** podem ser deixados em Automático ou definidos para um número conhecido quando apropriado.
- As seções ao vivo e finalizadas mostram seu estado atual.
- Os alto-falantes detectados recebem nomes genéricos, como Alto-falante 1, até que você os renomeie.
- Você pode renomear seções, renomear alto-falantes e reatribuir uma passagem a outro alto-falante.

O ditado global e os atalhos de comando de voz são desativados enquanto a gravação da conversa está ativa.

## Configurações de sensibilidade

**A sensibilidade de separação do alto-falante** altera a rapidez com que vozes semelhantes são divididas:

- A sensibilidade mais baixa tende a fundir vozes semelhantes.
- Uma sensibilidade mais elevada distingue vozes semelhantes de forma mais agressiva, mas pode criar altifalantes adicionais.

**Sensibilidade de detecção de fala** controla o limite de volume para tratar um bloco detectado como fala. Valores mais altos rejeitam cliques e ruídos de fundo com mais força; valores mais baixos detectam fala mais baixa.

## Trabalhando com o resultado

- Copie uma contribuição individual.
- Exclua uma passagem ou uma seção inteira.
- Abra a conversa completa e, opcionalmente, inclua carimbos de data/hora.
- Limpe todo o histórico de conversas quando não precisar mais dele.

## Verificação de fatos opcional

Ative a verificação de fatos para permitir que o modelo de aprimoramento de inteligência artificial (IA) local configurado identifique afirmações verificáveis e compare-as com as evidências da Wikipédia. Os veredictos podem ser precisos, parcialmente precisos, imprecisos ou não verificáveis ​​e incluem um valor de confiança e links de origem.

Limite de privacidade: o texto da conversa é processado pelo tempo de execução de IA configurado. Com um modelo integrado, isso permanece local. Apenas termos curtos de pesquisa na enciclopédia – e não a conversa em si – são enviados para a Wikipédia. A verificação de fatos requer que o AI Enhancement seja configurado.

O reconhecimento do orador é probabilístico. Trate as atribuições dos palestrantes e os veredictos de verificação de fatos como assistência, não como registros oficiais.

