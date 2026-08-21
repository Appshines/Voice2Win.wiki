# Controle remoto de dispositivo móvel

A guia **Conectar dispositivo móvel** cria um controle remoto baseado em navegador. Digitalize seu código de resposta rápida (QR) com um telefone ou tablet. Nenhum aplicativo móvel Voice2Win é necessário.

A página remota pode:

- Acione a fala para texto no modo de espera ou trava.
- Acionar o Comando de Voz e exibir a lista de comandos configurada.
- Use o microfone selecionado do computador.
- Opcionalmente, capture áudio do dispositivo móvel e ofereça-o como fonte de gravação ativa do Voice2Win.

## Tipos de conexão

### Rede local

O telefone e o computador devem estar na mesma rede local. Este modo oferece baixa latência e mantém a conexão dentro da sua rede.

1. Ative **Permitir conexão remota**.
2. Selecione um adaptador de rede ou deixe o Voice2Win escolher automaticamente.
3. Se solicitado no Windows, use **Abrir portas de firewall** uma vez com direitos elevados.
4. Digitalize o código QR ou abra o endereço exibido no dispositivo móvel.

Se o computador tiver vários adaptadores de rede, escolha aquele que suporta a mesma rede local do telefone. **Usar este adaptador de rede permanentemente** mantém essa escolha.

### Internet com funil Tailscale

Este modo publica um endereço HTTPS (Hypertext Transfer Protocol Secure) criptografado por meio do Tailscale Funnel para que a página remota possa ser acessada de outra rede.

Requisitos:

- Instale Tailscale no computador Voice2Win.
- Faça login em uma conta Tailscale gratuita e conecte-a.
- Aprovar Funil na página de administração do Tailscale quando solicitado.
- Aguarde até que o endereço público fique disponível; a primeira publicação pode demorar vários minutos.

O acesso é protegido pelo link de segurança embutido no código QR. O tráfego usa a infraestrutura Tailscale, portanto, este modo não é apenas local e requer confiança no Tailscale.

## Segurança de links

- **Regenerar código QR e link em cada inicialização** dá a cada execução um novo token de acesso. Os links salvos param de funcionar após a reinicialização.
- **Código QR estático e link** permitem que você marque a página remota, mas qualquer pessoa que obtiver o link poderá reutilizá-lo até que a configuração de segurança seja alterada.

Trate o endereço completo como uma senha. Não poste ou compartilhe publicamente.

## Use o microfone móvel na rede local

Os navegadores da Web permitem a captura do microfone apenas em um contexto seguro. Para uma conexão local sem nuvem, Voice2Win cria seu próprio certificado de Autoridade de Certificação (CA) local e certificado HTTPS.

1. Habilite a conexão local criptografada.
2. Abra ou verifique o endereço de instalação do certificado separado.
3. Instale o certificado CA gerado no telefone e marque-o explicitamente como confiável.
4. Leia novamente o código QR da conexão principal.
5. Permita o acesso ao microfone quando o navegador solicitar.
6. Ative **Capturar áudio através do dispositivo móvel** e selecione o dispositivo móvel na lista Dispositivo de gravação do Voice2Win.

Apenas um dispositivo móvel pode fornecer áudio por vez. A página remota informa quando outro dispositivo já possui a conexão de áudio.

A instalação de um certificado CA dá confiança à autoridade de certificação no dispositivo. Instale apenas o certificado gerado pelo seu próprio computador Voice2Win e remova-o quando não usar mais o recurso.

## Solução de problemas de conexão

1. Feche a página remota e leia novamente o código QR atual.
2. Use **Reconstruir conexão** no painel de ajuda.
3. No modo local, verifique se ambos os dispositivos usam o mesmo Wi-Fi e desative temporariamente os dados móveis para o teste.
4. Atualize a lista de adaptadores de rede e experimente o adaptador com o endereço local ativo do computador.
5. No modo Funil, verifique o acesso à Internet em ambos os dispositivos, o login do Tailscale, a aprovação do funil e a [página de status do Tailscale] pública (https://status.tailscale.com/).

Correções mais gerais: [Solução de problemas](https://github.com/Appshines/Voice2Win/wiki/Portugues-Brasil-Troubleshooting).

