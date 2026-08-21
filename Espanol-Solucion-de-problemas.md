# Solución de problemas

## Un modelo no se descarga

- Comprueba el acceso a Internet y el espacio libre en disco.
- Mantén Voice2Win abierto hasta que finalice la descarga.
- Elige otra carpeta de modelos o la carpeta alternativa de IA si la unidad actual está llena.
- Elimina un modelo incompleto en **Administrar modelos** y vuelve a intentarlo.

## Un modelo no se carga o el ordenador se vuelve lento

- Elige un modelo menor o más cuantizado.
- Comprueba la memoria combinada necesaria para el reconocimiento de voz y la Mejora con IA.
- Asigna una tarea al procesador principal y otra a la tarjeta gráfica.
- Actualiza el controlador gráfico para que Vulkan o DirectML estén disponibles.
- Si has seleccionado un servidor remoto, comprueba la dirección, el puerto, el nombre del modelo y el estado de conexión.

## El micrófono no aparece o no tiene sonido

- Confirma el permiso de micrófono del sistema operativo para Voice2Win.
- Vuelve a seleccionar el Dispositivo de grabación previsto y habla mientras observas el indicador de nivel.
- Comprueba que el micrófono no esté silenciado en el sistema operativo ni en el propio dispositivo.
- Vuelve a conectar un micrófono USB retirado y espera a que se reinicialice automáticamente.
- Si no hay un micrófono local, utiliza el [Control remoto con dispositivo móvil](https://github.com/Appshines/Voice2Win/wiki/Espanol-Control-remoto-con-dispositivo-movil) o un [Cliente complementario](https://github.com/Appshines/Voice2Win/wiki/Espanol-Cliente-complementario).

## No se inserta el texto

- Coloca el cursor en un campo editable antes de iniciar la grabación.
- En Windows, si la aplicación de destino se ejecuta con permisos elevados, ejecuta Voice2Win del mismo modo. La opción de inicio automático del Programador de tareas puede hacerlo automáticamente.
- Prueba primero la inserción mediante Portapapeles y después Unicode o Código de exploración.
- Aumenta el **Retraso de simulación del teclado** si faltan caracteres o aparecen desordenados.
- Para aplicaciones de escritorio remoto y terminales, prueba otro atajo de pegado o el modo Código de exploración.
- No cambies la ventana activa ni la posición del cursor mientras se ejecuta la transcripción o el reemplazo con IA.

## La inserción modifica o pierde el contenido del portapapeles

- Mantén activado **Restaurar el portapapeles anterior**.
- Aumenta el **Tiempo de espera antes de insertar** si el destino pega contenido antiguo.
- Aumenta el **Tiempo de espera antes de restaurar** si el destino no pega nada o solo pega una parte.
- Otras aplicaciones que supervisan el portapapeles pueden ver el contenido temporal; utiliza Unicode o Código de exploración si esto no resulta aceptable.

## El reconocimiento indica «No se ha detectado voz»

- Habla más cerca del micrófono y reduce el ruido de fondo.
- Reduce la **Sensibilidad de detección de voz** para aceptar voces más suaves.
- Reduce **Limpiar el inicio de la grabación** si las grabaciones muy cortas pierden la primera palabra.
- Selecciona el idioma de transcripción fijo correcto.
- Añade nombres y términos importantes en **Términos especializados y nombres personalizados**.

## Los atajos globales no funcionan

- Comprueba que el atajo esté definido y no se haya asignado a otra acción de Voice2Win.
- Comprueba si la Grabación de conversaciones está activa; desactiva temporalmente los demás atajos.
- Algunas combinaciones reservadas por el sistema no se pueden capturar de forma fiable; elige otra.
- En Linux, utiliza una sesión X11. Las sesiones Wayland puras pueden bloquear el estado global del teclado y la inserción de texto.
- En una compilación aislada de macOS, las restricciones del sistema pueden ocultar funciones que necesitan automatización global.

## La transcripción en tiempo real no está disponible

- La Transcripción por bloques necesita que la tarea principal de audio use una aceleración gráfica adecuada y suficiente memoria gráfica.
- La Transcripción en streaming necesita un idioma compatible y la descarga de su modelo separado.
- En Windows, DirectML debe estar disponible para utilizar la tarjeta gráfica; selecciona el procesador principal si no lo está.
- Utiliza **Restaurar valores predeterminados** después de ajustar los parámetros de bloques de forma agresiva.

## Procesamiento con inteligencia artificial (IA) y reemplazo no funciona

- Activa Mejora con IA y descarga o selecciona un modelo que funcione.
- Selecciona texto editable antes de pulsar el atajo de reemplazo.
- Comprueba que el destino admita atajos normales de copiar y pegar.
- No cambies la selección ni el cursor hasta que finalice el reemplazo.
- Pronuncia una instrucción más larga que la longitud mínima de transcripción configurada.

## El dispositivo móvil no se conecta

- Vuelve a escanear el código QR actual; un enlace de seguridad rotatorio cambia después de reiniciar.
- En modo local, conecta ambos dispositivos a la misma red Wi-Fi y desactiva temporalmente los datos móviles.
- Elige el adaptador de red correcto y abre el puerto del cortafuegos cuando se solicite.
- Para usar el micrófono del teléfono, instala y marca como fiable el certificado CA generado, vuelve a abrir la dirección segura y permite el acceso al micrófono.
- En modo Tailscale Funnel, comprueba la instalación, el inicio de sesión, la aprobación de Funnel y el acceso a Internet en ambos dispositivos.
- Utiliza **Reconstruir conexión** en el panel de ayuda.

## El cliente complementario no se conecta

- Confirma que las Conexiones de clientes estén activadas en el host.
- Copia una dirección nueva protegida mediante token.
- Comprueba que el adaptador del host y el cliente estén en la misma red.
- Permite el puerto configurado en el cortafuegos del host.
- Activa al menos la transferencia de micrófono o de atajos en el cliente.

## ¿Sigues teniendo problemas?

Recopila el texto exacto del estado o error, la versión de Voice2Win, el sistema operativo, el modelo seleccionado y la asignación de hardware correspondiente. A continuación, abre una [incidencia en GitHub](https://github.com/Appshines/Voice2Win/issues). No adjuntes grabaciones privadas, tokens, contraseñas ni registros completos sin revisarlos previamente.
