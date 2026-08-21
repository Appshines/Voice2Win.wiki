# Privacidade e dados

Voice2Win foi projetado em torno do processamento local. Gravações normais de microfone, reconhecimento de fala, histórico de transcrição e aprimoramento de inteligência artificial (IA) integrado são executados em seu próprio computador.

## O que permanece local por padrão

- Áudio do microfone.
- Reconhecimento de fala com modelos baixados de Whisper, Parakeet e stream.
- Modelos e prompts integrados de aprimoramento de IA.
- Texto de transcrição, gravações, configurações e registros opcionais em formato de arquivo de áudio Waveform (WAV).
- A conexão remota móvel da rede local quando o modo de rede local é selecionado.

Nenhum login é necessário para uso local normal. Os downloads de modelos e atualizações de aplicativos exigem acesso à Internet.

## Recursos que podem se comunicar fora do computador

| Recurso | Caminho de dados |
| --- | --- |
| Download do modelo e verificação de atualização | Conecta-se à fonte de download ou atualização relevante. |
| Remoto móvel em modo de rede local | O áudio e os comandos permanecem na rede local selecionada. |
| Controle remoto móvel com funil Tailscale | O tráfego usa uma rota criptografada da Internet fornecida pela Tailscale. |
| Verificação de fatos de conversa | A IA local processa o texto da conversa; termos curtos de pesquisa na enciclopédia são enviados para a Wikipedia, mas não a conversa completa. |
| Ollama ou LM Studio | Os prompts de aprimoramento são enviados para o endereço do servidor configurado. |
| Tempo de execução compartilhado do Voice2Win | Os dados da carga de trabalho de transcrição e/ou aprimoramento de áudio são enviados para o computador Voice2Win configurado. |
| Cliente acompanhante | O áudio do microfone e as ações de atalho viajam pela mesma rede local até o host da área de trabalho. |

Se um servidor de IA ou tempo de execução compartilhado estiver em outro computador, “AI local” significa local para esse ambiente de rede configurado, não necessariamente o computador onde você dita.

## Localização de dados padrão

No Windows, a raiz de dados do aplicativo padrão é:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Esta raiz contém configurações e arquivos de suporte. As transcrições são padronizadas para sua pasta `Transcriptions`. O armazenamento do modelo também é padronizado na área de dados do aplicativo, a menos que um local diferente seja selecionado.

O cliente complementar armazena suas configurações independentes no Windows em:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Movendo ou separando dados

Em **Configurações → Geral → Locais de armazenamento** você pode:

- Selecione uma pasta de transcrição dedicada.
- Selecione uma pasta dedicada ao modelo principal.
- Selecione uma pasta alternativa especificamente para modelos de AI Enhancement.
- Mova todos os dados do aplicativo para uma pasta abaixo do seu perfil de usuário, por exemplo `.appshines\Voice2Win`.

Mover a raiz de dados do aplicativo requer uma reinicialização. A movimentação é executada antecipadamente durante a inicialização para que os trabalhadores do modelo e os arquivos de log não mantenham os dados abertos. Se itens individuais não puderem ser movidos, o Voice2Win os reportará e tentará novamente mais tarde.

## Retenção de histórico

- Salvar gravações WAV permite a reprodução e a retranscrição, mas aumenta o uso do armazenamento.
- **Excluir arquivos WAV existentes** remove o áudio e preserva o texto.
- **Excluir transcrições antigas** remove automaticamente entradas anteriores ao número de dias configurado.
- Entradas individuais do histórico e passagens de conversas podem ser excluídas de suas respectivas visualizações.

A exclusão pode ser permanente. Mantenha um backup antes de remover o áudio ou realocar dados se o histórico for importante.

## Orientação de segurança de rede

- Mantenha os serviços de dispositivos móveis e clientes complementares desativados quando não utilizados.
- Trate os endereços de emparelhamento e de código QR como segredos porque contêm tokens de acesso.
- Prefira uma rede local confiável; use uma senha opcional para acesso de tempo de execução compartilhado.
- Instale apenas o certificado CA móvel gerado pelo seu próprio computador e remova-o quando não for mais necessário.
- Mantenha as versões do Voice2Win alinhadas em computadores com tempo de execução compartilhado.

