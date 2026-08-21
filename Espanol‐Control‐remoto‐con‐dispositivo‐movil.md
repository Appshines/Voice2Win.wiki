# Control remoto con dispositivo móvil

La pestaña **Conectar dispositivo móvil** crea un mando a distancia basado en el navegador. Escanea su código de respuesta rápida (QR) con un teléfono o una tableta. No se necesita una aplicación móvil de Voice2Win.

La página remota puede:

- Activar Voz a texto en modo de mantener pulsado o de bloqueo.
- Activar Comandos de voz y mostrar la lista de comandos configurados.
- Utilizar el micrófono seleccionado del ordenador.
- Capturar opcionalmente audio desde el dispositivo móvil y ofrecerlo como fuente de grabación activa de Voice2Win.

## Tipos de conexión

### Red local

El teléfono y el ordenador deben estar en la misma red local. Este modo ofrece baja latencia y mantiene la conexión dentro de la red.

1. Activa **Permitir conexión remota**.
2. Selecciona un adaptador de red o deja que Voice2Win lo elija automáticamente.
3. Si Windows lo solicita, utiliza una vez **Abrir puertos del cortafuegos** con permisos elevados.
4. Escanea el código QR o abre la dirección mostrada en el dispositivo móvil.

Si el ordenador tiene varios adaptadores, elige el que utilice la misma red local que el teléfono. **Utilizar este adaptador de red permanentemente** conserva la selección.

### Internet mediante Tailscale Funnel

Este modo publica mediante Tailscale Funnel una dirección cifrada de Protocolo seguro de transferencia de hipertexto (HTTPS), de modo que la página remota sea accesible desde otra red.

Requisitos:

- Instalar Tailscale en el ordenador con Voice2Win.
- Iniciar sesión en una cuenta gratuita de Tailscale y conectarla.
- Aprobar Funnel en la página de administración de Tailscale cuando se solicite.
- Esperar a que la dirección pública esté disponible; la primera publicación puede tardar varios minutos.

El acceso está protegido por el enlace de seguridad incluido en el código QR. El tráfico utiliza la infraestructura de Tailscale, por lo que este modo no es exclusivamente local y requiere confiar en Tailscale.

## Seguridad del enlace

- **Regenerar el código QR y el enlace en cada inicio** proporciona a cada ejecución un token de acceso nuevo. Los enlaces guardados dejan de funcionar después de reiniciar.
- **Código QR y enlace estáticos** permite guardar la página, pero cualquier persona que obtenga el enlace podrá reutilizarlo hasta que cambie la configuración de seguridad.

Trata la dirección completa como una contraseña. No la publiques ni la compartas públicamente.

## Utilizar el micrófono móvil en la red local

Los navegadores solo permiten capturar el micrófono en un contexto seguro. Para ofrecer una conexión local sin nube, Voice2Win crea su propio certificado de autoridad de certificación (CA) local y un certificado HTTPS.

1. Activa la conexión local cifrada.
2. Abre o escanea la dirección separada de instalación del certificado.
3. Instala el certificado CA generado en el teléfono y márcalo expresamente como de confianza.
4. Vuelve a escanear el código QR principal de conexión.
5. Permite el acceso al micrófono cuando lo solicite el navegador.
6. Activa **Capturar audio mediante el dispositivo móvil** y selecciona el dispositivo móvil en la lista Dispositivo de grabación de Voice2Win.

Solo un dispositivo móvil puede proporcionar audio al mismo tiempo. La página remota informa cuando otro dispositivo ya posee la conexión de audio.

Instalar un certificado CA otorga confianza a esa autoridad en el dispositivo. Instala únicamente el certificado generado por tu propio ordenador con Voice2Win y elimínalo cuando ya no utilices la función.

## Solucionar problemas de conexión

1. Cierra la página remota y vuelve a escanear el código QR actual.
2. Utiliza **Reconstruir conexión** en el panel de ayuda.
3. En modo local, comprueba que ambos dispositivos usan la misma red Wi-Fi y desactiva temporalmente los datos móviles para la prueba.
4. Actualiza la lista de adaptadores y prueba el que tenga la dirección local activa del ordenador.
5. En modo Funnel, comprueba el acceso a Internet de ambos dispositivos, el inicio de sesión de Tailscale, la aprobación de Funnel y la [página pública de estado de Tailscale](https://status.tailscale.com/).

Más soluciones generales: [Solución de problemas](https://github.com/Appshines/Voice2Win/wiki/Espanol-Solucion-de-problemas).
