# Referência de configurações

Abra Configurações com o botão de engrenagem. **OK** valida e salva as alterações; **Cancelar** descarta as alterações feitas na caixa de diálogo. Algumas alterações recarregam modelos ou reiniciam serviços de rede em segundo plano.

## Transcrição de áudio

### Idioma e inserção

- **Idioma de transcrição** — principal idioma falado e de saída. Uma escolha fixa normalmente é mais confiável que Automática.
- **Atraso de simulação de teclado** — 0–50 milissegundos entre eventos principais simulados; aumente-o quando um aplicativo de destino perder ou reordenar caracteres.
- **Simulação de teclado** — Área de transferência, Unicode ou Scan Code. A área de transferência é o padrão do Windows; Unicode é o padrão do macOS e do Linux.
- **Tempo de espera antes da inserção** — atraso de estabilização da área de transferência, 0–2.000 milissegundos; padrão 40.
- **Combinação de teclas para colar** — seleciona o atalho para colar. As alternativas podem ajudar aplicativos de desktop remoto ou terminal.
- **Colete a saída de IA e insira-a em uma única etapa** — evita a inserção parcial enquanto o texto de IA ainda está chegando; desativado por padrão.
- **Restaurar área de transferência anterior** — restaura a área de transferência após colar; habilitado por padrão.
- **Tempo de espera antes de restaurar** — padrão 120 milissegundos.
- **Use a área de transferência para aplicativos de destino problemáticos** — prefere automaticamente o caminho robusto da área de transferência para alvos difíceis conhecidos; habilitado por padrão.

### Formatação de ditado

- Converta pontuação falada.
- Remova um ponto final.
- Minúscula a primeira letra.
- Conecte ditados consecutivos no mesmo aplicativo.

### Gravação

- **Sensibilidade de detecção de fala** — 0–100 por cento; valores mais baixos detectam fala mais baixa. Padrão 35 por cento.
- **Limpar início da gravação** — ignora os primeiros 0–500 milissegundos para remover ruídos de tonalidade e manuseio. Padrão 250 milissegundos.
- **Normalizar gravação de áudio automaticamente** — ativado por padrão, nível alvo de 85 por cento.
- **Salvar gravações como arquivos Waveform Audio File Format (WAV)** — ativado por padrão; necessário para reprodução e retranscrição.
- **Excluir arquivos WAV existentes** — exclui o áudio salvo, mas preserva o texto da transcrição.
- **Termos e nomes especializados personalizados** — orienta o Whisper em relação a grafias, nomes e termos de domínio incomuns.

## Combinação de teclas

- Selecione o comportamento de gravação de toque duplo Hold, Latch ou Hybrid.
- Silenciar a saída de áudio global enquanto um atalho é pressionado; habilitado por padrão.
- Defina atalhos separados de fala para texto e comando de voz.
- Habilite os sinais de início e parada de forma independente para cada atalho.
- Escolha um sinal integrado ou personalizado e ajuste a duração e o volume.
- Atalhos globais duplicados são rejeitados, portanto duas ações não podem competir.

## Geral

### Exibição

- **Idioma** altera o idioma da interface do usuário.
- **Usar tema escuro** alterna entre aparência clara e escura.
- **Estilo indicador de gravação** — Nível simples, onda, barras de onda, nível de onda ou espectro.
- **Esquema de cores** — Coral, Oceano, Violeta, Esmeralda, Pôr do sol, Céu, Rosa, Menta, Âmbar ou Ardósia.
- **Posição e tamanho** — superior, central ou inferior combinado com pequeno, médio ou grande.

### Comportamento do aplicativo

- **Início automático** — específico da plataforma. O Windows oferece desabilitação, início atrasado do Explorer/registro, Agendador de tarefas ou configuração de login do aplicativo empacotado. O Linux usa o padrão de inicialização automática freedesktop.org XDG; macOS usa um item de login.
- **Sempre comece com direitos elevados** — Opção do Agendador de Tarefas do Windows para inserir texto em aplicativos que também são executados com privilégios elevados.
- **Mostrar caixa de diálogo de aviso para permitir a entrada de texto na inicialização automática** — ajuda no comportamento de segurança do Windows.
- **Mostrar tela inicial durante o carregamento do modelo** — mostra o progresso da inicialização durante a inicialização automática.
- **Reproduzir som quando o modelo for carregado** — ativado por padrão; escolha som, duração e volume.
- **Minimizar programa ao fechar** — habilitado por padrão.
- **Verificar atualizações automaticamente** — ativado por padrão.

No Linux, o status **Atalhos de teclado globais e inserção de texto** informa se a sessão atual do X11 ou do Wayland oferece suporte à automação de entrada.

### Locais de armazenamento

- **Salvar transcrições em** — texto diário e histórico WAV opcional.
- **Excluir transcrições antigas/Idade máxima em dias** — remove automaticamente o histórico anterior à idade configurada; desativado por padrão.
- **Salvar modelos em** — transcrição principal e armazenamento de modelo de fluxo.
- **Criar ou mover todos os dados do aplicativo na minha pasta de usuário** — realoca configurações, registros, modelos e histórico em uma raiz de propriedade do usuário selecionada. A movimentação ocorre durante a reinicialização.

## Transcrição em tempo real

- Ative ou desative o texto preliminar durante a gravação.
- Escolha Transcrição em Bloco ou Transcrição de Fluxo.
- Limitar a altura de exibição do texto a 10–90 por cento da altura da tela; padrão 50 por cento.
- Configure valores de janela de bloco, salto, sobreposição, estabilidade, silêncio e reparo de frase.
- Configure o tempo de execução do fluxo, o modelo rápido ou preciso, a janela de refinamento de frases e os modelos de fluxo em cache.

Consulte [Transcrição em tempo real](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Real-Time-Transcription) para efeitos e padrões detalhados.

## Modelos de IA

- Selecione Whisper ou Periquito e um modelo baixado.
- Gerenciar downloads para cada mecanismo de transcrição.
- Atribua transcrição de áudio e aprimoramento de IA ao processador principal, uma placa gráfica, um servidor de IA ou outro computador Voice2Win.
- Adicione perfis Ollama e LM Studio e descubra servidores na rede IPv4 local.
- Compartilhe o tempo de execução local com outras instâncias do Voice2Win usando uma porta e uma senha opcional.
- Configure o tamanho do contexto de IA, tokens máximos, temperatura, comprimento mínimo de transcrição, prompt do sistema e armazenamento de modelo alternativo.

Consulte [Modelos e hardware de IA](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-AI-Models-and-Hardware) e [Aprimoramento de IA](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-AI-Enhancement).

## Gravação de conversa

- Escolha e gerencie o modelo de reconhecimento de alto-falante.
- Defina a sensibilidade de separação dos alto-falantes de Baixa para Muito alta.
- Defina a sensibilidade de detecção de fala de 0 a 100 por cento.

## Conexões de cliente

Esta guia é visível apenas no modo de desenvolvedor. Ele controla o servidor separado da mesma rede usado pelo cliente complementar do Windows:

- Permitir conexões de clientes.
- Escolha a porta e o adaptador de rede.
- Copie o endereço de conexão protegido por token.
- Revise os clientes conectados e se cada um deles oferece microfone, atalhos de teclado ou ambos.

Consulte [Cliente complementar](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Companion-Client).

