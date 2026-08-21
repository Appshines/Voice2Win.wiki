# Comandos de voz

Os comandos de voz mapeiam uma ou mais frases faladas para uma ação. Ative o atalho global do Comando de Voz, fale uma frase configurada e libere ou interrompa a gravação. Se a frase for reconhecida, o Voice2Win executa a ação atribuída.

## Ações suportadas

- Inicie um programa normal.
- Execute um programa de linha de comando com argumentos opcionais e diretório de trabalho.
- Execute um comando npm para um projeto Node.js.
- Abra uma pasta.
- Abra um documento com seu aplicativo padrão.
- Abra um site no navegador padrão. Se nenhum esquema for inserido, Voice2Win adiciona `https://`.
- Envie um atalho de teclado global.

## Crie um comando

Use **Adicionar comando** na guia Comando de voz. O assistente tem três etapas:

1. **Fale ou insira textos de comando** — adicione a frase principal e quaisquer alternativas. Você também pode gravar frases com o modelo de transcrição atual.
2. **Selecione o tipo de comando** — escolha a ação e se ela deve ser executada silenciosamente sem a pequena janela de comando.
3. **Configure o destino** — selecione o programa, pasta, documento, site ou atalho de teclado. As ações do programa podem incluir parâmetros de inicialização e um diretório de trabalho.

Um comando pode incluir palavras alternativas e reconhecimentos incorretos conhecidos. Adicionar variantes realistas melhora a correspondência sem forçar você a lembrar uma frase exata.

## Ações de atalho de teclado

Você pode capturar todas as chaves de uma vez ou inseri-las sequencialmente. A captura sequencial é útil quando pressionar a combinação completa aciona imediatamente outro aplicativo ou rouba o foco.

## Confirmação de segurança

Comandos que iniciam programas ou automatizam entradas podem exigir confirmação antes da execução. Escolha um destes modos:

- Mostrar uma caixa de diálogo com um botão de confirmação.
- Exigir uma segunda frase de confirmação falada.

Várias confirmações faladas permitidas podem ser separadas por vírgulas. Uma confirmação pendente expira se não for concluída.

## Resultados de reconhecimento

- Um comando reconhecido é mostrado antes ou enquanto a ação é executada, a menos que a execução silenciosa esteja habilitada.
- Se a fala não puder ser atribuída a um comando, você poderá adicionar a frase reconhecida como um novo comando ou estender a lista de frases de um comando existente.
- A lista de comandos configurados pode ser pesquisada e cada comando pode ser editado ou excluído.

## Modos de gravação e sons

O comando de voz usa o mesmo comportamento de toque duplo Hold, Latch ou Híbrido configurado em **Configurações → Combinação de teclas**. Possui seus próprios sons de início e parada, volume, duração e atalho.

Enquanto a Gravação de Conversa está ativa, os atalhos globais de Fala em Texto e Comando de Voz são desativados para evitar sessões de microfone concorrentes.

> Observação sobre a plataforma: comandos de voz e recursos de acesso remoto não estão disponíveis em versões do macOS em sandbox, onde o sistema operacional não permite a inicialização do processo necessário ou a automação global.

