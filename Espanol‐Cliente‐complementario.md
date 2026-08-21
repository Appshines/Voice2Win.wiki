# Cliente complementario

> **Versión preliminar para desarrolladores:** Las Conexiones de clientes solo aparecen en el modo de desarrollador de Voice2Win. La implementación actual del cliente es para Windows.

El cliente complementario permite que otro ordenador de la misma red local proporcione su micrófono y sus atajos de teclado a un host de escritorio con Voice2Win. Es diferente del control remoto para teléfonos basado en el navegador: se trata de una aplicación de escritorio independiente destinada a un segundo ordenador.

No existe una retransmisión mediante la nube. Ambos ordenadores deben estar en la misma red local.

## Configurar el host de Voice2Win

1. Activa el modo de desarrollador para que sea visible **Ajustes → Conexiones de clientes**.
2. Activa **Permitir conexiones de clientes**.
3. Elige el adaptador de red que permite alcanzar el ordenador cliente.
4. Elige el puerto de escucha.
5. Copia la dirección de conexión generada y protegida mediante token.

El host ejecuta este servicio en un puerto específico separado del servidor de control remoto para teléfonos. Los clientes conectados aparecen en la lista de estado con las funciones que ofrecen.

## Configurar el ordenador cliente

1. Inicia Voice2Win Client.
2. Pega la dirección de conexión `v2wclient://...` obtenida del host.
3. Activa al menos **Transferir micrófono** o **Enviar atajos de teclado al ordenador host**.
4. Para transferir el micrófono, selecciona el micrófono local y confirma la actividad en el medidor de nivel.
5. Selecciona **Conectar**.

Después de conectarse, el cliente puede esperar a que el host seleccione su micrófono. En el host, elige en la lista **Dispositivo de grabación** la entrada con el nombre del ordenador y del micrófono remotos.

## Ajustes del cliente

- **Conectar automáticamente** vuelve a conectar al inicio mediante la dirección guardada.
- **Iniciar minimizado** mantiene el cliente en segundo plano después de iniciarse.
- **Transferir micrófono** transmite el micrófono seleccionado al host.
- **Enviar atajos de teclado al ordenador host** activa el reenvío de atajos locales.
- **Actualizar dispositivos** vuelve a cargar la lista local de micrófonos.

La última dirección, el micrófono, las opciones de inicio, las funciones, los atajos, las acciones anunciadas por el host y la posición de la ventana se guardan localmente en el cliente.

## Reenviar atajos de teclado locales

El host anuncia las acciones disponibles después de la conexión. Pueden incluir Voz a texto, Comandos de voz y prompts personalizados de IA activados.

1. Activa el reenvío de atajos.
2. Selecciona una acción del host.
3. Elige **Grabar atajo de teclado** y pulsa la combinación local deseada.
4. Repite el proceso para otras acciones. Elimina una entrada con su botón de borrado.

El atajo del cliente no tiene que coincidir con el configurado en el host. Al pulsarlo se activa la acción seleccionada con el modo de grabación configurado en el host.

## Seguridad y limitaciones

- La dirección de emparejamiento contiene un token de acceso; compártela únicamente con el ordenador cliente previsto.
- El audio y las acciones se envían por la red local. Utiliza una red de confianza.
- El host solo transmite audio del cliente seleccionado actualmente como Dispositivo de grabación.
- Si cambia la dirección del host, genera o copia una dirección actual y vuelve a conectar.
- La captura de micrófono y la enumeración de dispositivos del cliente solo están implementadas actualmente para Windows.
