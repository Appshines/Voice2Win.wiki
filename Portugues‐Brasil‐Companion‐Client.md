# Cliente complementar

> **Visualização do desenvolvedor:** As conexões do cliente são mostradas apenas no modo de desenvolvedor Voice2Win. A implementação complementar atual é um cliente Windows.

O cliente complementar permite que outro computador na mesma rede local forneça seu microfone e atalhos de teclado para um host de desktop Voice2Win. É diferente do navegador remoto do telefone: é um aplicativo de desktop independente destinado a um segundo computador.

Não há retransmissão de nuvem. Ambos os computadores devem estar na mesma rede local.

## Configure o host Voice2Win

1. Ative o modo de desenvolvedor para que **Configurações → Conexões do cliente** fique visível.
2. Ative **Permitir conexões de cliente**.
3. Escolha o adaptador de rede que chega ao computador cliente.
4. Escolha a porta de escuta.
5. Copie o URL de conexão protegido por token gerado.

O host executa esse serviço em uma porta dedicada separada do servidor de controle remoto do telefone. Os clientes conectados aparecem na lista de status com os recursos disponíveis.

## Configure o computador cliente

1. Inicie o cliente Voice2Win.
2. Cole o URL de conexão `v2wclient://...` do host.
3. Ative pelo menos **Transferir microfone** ou **Enviar atalhos de teclado para o computador host**.
4. Para transferência de microfone, selecione o microfone local e confirme a atividade no medidor de nível do microfone.
5. Selecione **Conectar**.

Quando conectado, o cliente pode esperar que o host selecione seu microfone. No host, escolha a entrada com o nome do computador remoto e do microfone na lista **Dispositivo de gravação**.

## Configurações do cliente

- **Conectar automaticamente** reconecta com o endereço salvo na inicialização.
- **Início minimizado** mantém o cliente fora do caminho após o lançamento.
- **Transferir microfone** transmite o microfone selecionado para o host.
- **Enviar atalhos de teclado para o computador host** permite o encaminhamento de atalhos locais.
- **Atualizar dispositivos** recarrega a lista de microfones locais.

O último endereço, microfone, opções de inicialização, recursos, atalhos, ações anunciadas do host e posição da janela são armazenados localmente no cliente.

## Encaminhar atalhos de teclado locais

O host anuncia as ações disponíveis após a conexão. Eles podem incluir fala em texto, comando de voz e prompts de IA personalizados habilitados.

1. Ative o encaminhamento de atalho.
2. Selecione uma ação de host.
3. Escolha **Gravar atalho de teclado** e pressione a combinação local desejada.
4. Repita para ações adicionais. Remova uma entrada com seu botão Excluir.

O atalho do cliente não precisa corresponder ao atalho configurado no host. Pressioná-lo aciona a ação do host selecionado no modo de gravação configurado no host.

## Segurança e limitações

- O endereço de emparelhamento contém um token de acesso; compartilhe-o apenas com o computador cliente pretendido.
- Áudio e ações são enviados pela rede local. Use uma rede confiável.
- O host transmite áudio apenas do cliente atualmente selecionado como Dispositivo de Gravação.
- Se o endereço do host for alterado, gere ou copie um endereço de conexão atual e reconecte.
- Somente a captura de microfone e a enumeração de dispositivos específicas do Windows estão implementadas atualmente para o cliente complementar.

