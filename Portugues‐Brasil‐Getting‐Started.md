# Primeiros passos

## Instalação

###Janelas

Instale o Voice2Win da [Microsoft Store](https://apps.microsoft.com/). A versão Store recebe atualizações por meio do mecanismo normal de atualização da Microsoft Store.

###macOS

Baixe a imagem de disco mais recente do Apple Silicon em [Lançamentos do GitHub](https://github.com/Appshines/Voice2Win/releases). O nome do arquivo segue o padrão `Voice2Win_macOS_x.y.z_arm64.dmg`.

###Linux

Baixe o pacote que corresponde à sua distribuição em [Lançamentos do GitHub](https://github.com/Appshines/Voice2Win/releases):

| Pacote | Use-o para |
| --- | --- |
| AppImage | A maioria das distribuições; no installation required |
| `.deb` | Debian, Ubuntu, and Linux Mint |
| `.rpm` | Fedora e openSUSE |
| `.tar.gz` | Arquivo genérico para outras distribuições |

Para o AppImage, torne o arquivo executável antes de iniciá-lo:

```bash
chmod +x Voice2Win_Linux_*.AppImage
./Voice2Win_Linux_*.AppImage
```

O Linux funciona melhor em uma sessão de desktop X11. Em uma sessão pura do Wayland, os atalhos de teclado globais e a inserção automática de texto podem não estar disponíveis. PulseAudio ou PipeWire com `pipewire-pulse` é necessário para entrada de microfone.

## Assistente de configuração inicial

O assistente de configuração prepara o aplicativo em algumas etapas guiadas:

1. **Selecione Microfone** — fale normalmente e observe os medidores de nível. Voice2Win propõe o microfone com o sinal detectado mais forte, mas você pode escolher outro dispositivo.
2. **Selecione o idioma de transcrição** — escolha o idioma que você fala principalmente e deseja como saída. Palavras estrangeiras comuns geralmente são tratadas automaticamente. A detecção automática de idioma está disponível, mas um idioma fixo normalmente fornece resultados mais previsíveis.
3. **Escolha quando o texto será exibido** — selecione transcrição em tempo real para texto preliminar anterior ou transcrição após gravação para obter um fluxo de trabalho mais direto e preciso.
4. **Selecione feedback de áudio** — decida se outro áudio deve ser silenciado enquanto um atalho é pressionado e se os sinais de início e parada devem ser reproduzidos.
5. **Revisar hardware** — o assistente mostra o processador principal, a memória, as placas gráficas e a memória gráfica detectada.
6. **Seleção automática de modelo** — Voice2Win escolhe modelos adequados para o hardware e opções selecionadas, baixa-os e ativa-os.

Os modelos podem ser grandes. Mantenha o aplicativo aberto até que cada etapa de preparação informe que foi concluída. Os downloads de modelos requerem acesso à Internet; o reconhecimento de fala posterior e o processamento local de IA não.

## Seu primeiro ditado

1. Abra o aplicativo de destino e coloque o cursor de texto onde o ditado deve aparecer.
2. Segure o atalho de teclado configurado do Speech to Text.
3. Fale claramente em volume normal.
4. Solte o atalho. Voice2Win transcreve a gravação e insere o resultado na posição salva do cursor.

Se você selecionou o modo trava, pressione e solte brevemente o atalho para iniciar a gravação e pressione-o novamente para parar. Consulte [Fala para Texto](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Speech-to-Text) para todos os modos de gravação.

## Visão geral da janela principal

- **Dispositivo de gravação** seleciona um microfone local, um dispositivo móvel conectado ou um cliente complementar conectado.
- **Modelo Atual** seleciona o modelo baixado para o mecanismo de transcrição ativo.
- **Idioma de transcrição** controla o idioma principal falado e de saída.
- As guias abrem Fala em Texto, Gravação de Conversa, Comando de Voz, Aprimoramento de IA e Conectar Dispositivo Móvel.
- O botão da varinha mágica inicia novamente o assistente de configuração.
- O botão de engrenagem abre Configurações.

## Escolhas iniciais recomendadas

- Mantenha a seleção automática de modelo padrão, a menos que você já conheça as compensações de memória e velocidade.
- Escolha um idioma de transcrição fixo.
- Comece com o modo de atalho padrão segurar para gravar.
- Mantenha a normalização de áudio e a limpeza de ruído inicial ativadas.
- Mantenha a inserção da área de transferência no Windows, a menos que um aplicativo de destino tenha um problema específico.

Próximo: [Fala para Texto](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Speech-to-Text).

