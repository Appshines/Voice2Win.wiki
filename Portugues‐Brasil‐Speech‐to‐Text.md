# Fala para texto

Speech to Text é o fluxo de trabalho normal de ditado. Voice2Win grava enquanto seu atalho global está ativo, transcreve o áudio localmente, opcionalmente melhora o resultado com IA local e insere o texto final no aplicativo que estava ativo quando a gravação foi iniciada.

## Modos de gravação

O modo é compartilhado pelos atalhos Speech to Text e Voice Command.

| Modo | Como funciona |
| --- | --- |
| Segure | Segure o atalho enquanto fala. Soltá-lo encerra a gravação e inicia a transcrição. |
| Trava | Pressione e solte uma vez para iniciar, fale e pressione e solte novamente para parar. |
| Toque duplo híbrido | Segure normalmente ou pressione o atalho duas vezes brevemente para entrar no modo de trava. Pressione mais uma vez para interromper uma gravação travada. |

O modo é selecionado em **Configurações → Combinação de teclas**.

## Fluxo de trabalho normal

1. Mude para o aplicativo de destino e posicione o cursor.
2. Comece a gravar com o atalho configurado.
3. Fale naturalmente. O indicador de gravação na tela confirma que o Voice2Win está ouvindo.
4. Finalize a gravação. Dependendo das suas configurações, o texto preliminar pode já estar visível.
5. Voice2Win transcreve, formata, opcionalmente aprimora e insere o resultado.

Pressione `Escape` quando uma transcrição ou operação de IA estiver demorando muito e a dica de cancelamento estiver visível.

## Seleção de idioma e termos especializados

Selecione o idioma que você fala principalmente e no qual o texto deve ser escrito. Esta continua a ser a escolha certa, mesmo que o ditado contenha palavras estrangeiras comuns. A detecção automática pode ser útil para idiomas que mudam frequentemente, mas um idioma fixo geralmente é mais confiável.

Use **Termos e nomes especializados personalizados** em **Configurações → Transcrição de áudio** para adicionar nomes, abreviações, termos de produtos ou grafias incomuns. Essas entradas orientam o reconhecimento do Whisper; eles não são substituições automáticas de texto.

## Formatação de ditado

As configurações de transcrição de áudio podem aplicar a seguinte formatação antes da inserção:

- **Converter pontuação falada** converte palavras como “ponto final”, “vírgula” e “nova linha” em pontuação. Os comandos alemão e inglês são reconhecidos ao mesmo tempo.
- **Remover ponto final no final do texto** é útil para caixas de pesquisa e campos de formulário curtos.
- **Primeira letra minúscula** ajuda a continuar uma frase no cursor.
- **Conectar ditados consecutivos** ajusta espaços iniciais e letras maiúsculas com base na inserção anterior no mesmo aplicativo.

## Histórico de transcrição

Voice2Win armazena um histórico diário no dispositivo. Você pode:

- Procure outro dia e pesquise as entradas desse dia.
- Copie uma entrada ou mostre o texto mesclado completo.
- Reproduza a gravação quando o arquivo Waveform Audio File Format (WAV) correspondente foi salvo.
- Transcreva novamente com o modelo atual e substitua a entrada ou crie uma nova.
- Exclua entradas individuais.

As gravações próximas podem ser exibidas como um grupo mesclado. Salvar gravações WAV permite a reprodução e a retranscrição, mas utiliza mais espaço em disco. A exclusão dos arquivos WAV mantém o texto enquanto remove permanentemente a reprodução e a retranscrição dessas gravações.

## Modos de inserção de texto

Voice2Win suporta três métodos de inserção:

- **Área de transferência** — rápida e confiável para textos longos e caracteres especiais. Voice2Win substitui temporariamente a área de transferência e normalmente restaura seu conteúdo anterior.
- **Unicode** — independente do layout do teclado e do padrão no macOS e Linux, mas alguns aplicativos do Windows não processam Unicode simulado de maneira confiável.
- **Scan Code** — assemelha-se à entrada física do teclado e pode ajudar aplicativos difíceis do Windows, mas depende do layout do teclado ativo.

Se faltarem caracteres, aumente o **Atraso de simulação do teclado**. Os aplicativos de área de trabalho remota podem precisar de códigos de digitalização, Unicode ou um atalho alternativo para colar na área de transferência. Consulte [Solução de problemas](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Troubleshooting).

## Indicador de gravação e feedback sonoro

O indicador de gravação permanece visível acima de outros aplicativos e pode usar diferentes estilos de visualização, cores, posições e tamanhos. Os sons de início e parada podem ser ativados separadamente para fala em texto e comando de voz, com configurações individuais de som, duração e volume. Predefinições de som sintético personalizadas também são suportadas.

Para o texto que deve aparecer enquanto você fala, continue com [Transcrição em tempo real](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Real-Time-Transcription).

