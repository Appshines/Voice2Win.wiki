# Privacidad y datos

Voice2Win está diseñado en torno al procesamiento local. Las grabaciones normales del micrófono, el reconocimiento de voz, el historial de transcripciones y la mejora integrada mediante inteligencia artificial (IA) se ejecutan en tu propio ordenador.

## Qué permanece local de forma predeterminada

- Audio del micrófono.
- Reconocimiento de voz con modelos descargados de Whisper, Parakeet y streaming.
- Modelos y prompts integrados de Mejora con IA.
- Texto de transcripción, grabaciones WAV opcionales, ajustes y registros.
- La conexión remota móvil en la red local cuando se selecciona ese modo.

No se requiere iniciar sesión para el uso local normal. La descarga de modelos y las actualizaciones de la aplicación necesitan acceso a Internet.

## Funciones que pueden comunicarse fuera del ordenador

| Función | Ruta de datos |
| --- | --- |
| Descarga de modelos y búsqueda de actualizaciones | Se conecta a la fuente de descarga o actualización correspondiente. |
| Control remoto móvil en modo de red local | El audio y los comandos permanecen en la red local seleccionada. |
| Control remoto móvil con Tailscale Funnel | El tráfico utiliza una ruta cifrada por Internet proporcionada por Tailscale. |
| Verificación de datos de conversaciones | La IA local procesa el texto; se envían a Wikipedia términos breves de búsqueda, no la conversación completa. |
| Ollama o LM Studio | Los prompts de mejora se envían a la dirección de servidor configurada. |
| Entorno compartido de Voice2Win | Los datos de tareas de transcripción y/o mejora se envían al ordenador con Voice2Win configurado. |
| Cliente complementario | El audio y las acciones de atajos viajan por la misma red local hasta el host de escritorio. |

Si un servidor de IA o un entorno compartido está en otro ordenador, «IA local» significa local dentro de ese entorno de red configurado, no necesariamente en el ordenador donde dictas.

## Ubicación predeterminada de los datos

En Windows, la raíz predeterminada de datos de la aplicación es:

```text
%LOCALAPPDATA%\Appshines\Voice2Win
```

Esta raíz contiene ajustes y archivos auxiliares. Las transcripciones se guardan de forma predeterminada en la carpeta `Transcriptions`. Los modelos también se almacenan en el área de datos de la aplicación salvo que se elija otra ubicación.

El cliente complementario guarda sus ajustes independientes en Windows en:

```text
%LOCALAPPDATA%\Appshines\Voice2Win.Client\clientsettings.json
```

## Mover o separar datos

En **Ajustes → General → Ubicaciones de almacenamiento** puedes:

- Seleccionar una carpeta propia para transcripciones.
- Seleccionar una carpeta propia para modelos principales.
- Seleccionar una carpeta alternativa específica para modelos de Mejora con IA.
- Mover todos los datos de la aplicación a una carpeta bajo tu perfil, por ejemplo `.appshines\Voice2Win`.

Mover la raíz de datos requiere reiniciar. El traslado se realiza al principio del inicio para que los procesos de modelos y los archivos de registro no mantengan abiertos los datos. Si algunos elementos no se pueden mover, Voice2Win los indica y lo vuelve a intentar en un inicio posterior.

## Conservación del historial

- Guardar grabaciones WAV permite reproducir y volver a transcribir, pero utiliza más almacenamiento.
- **Eliminar archivos WAV existentes** elimina el audio y conserva el texto.
- **Eliminar transcripciones antiguas** elimina automáticamente las entradas que superen el número de días configurado.
- Las entradas individuales del historial y las intervenciones de conversaciones se pueden eliminar desde sus vistas.

La eliminación puede ser permanente. Crea una copia de seguridad antes de eliminar audio o trasladar datos si el historial es importante.

## Recomendaciones de seguridad de red

- Mantén desactivados los servicios de dispositivos móviles y clientes complementarios cuando no se utilicen.
- Trata las direcciones de emparejamiento y los códigos QR como secretos porque contienen tokens de acceso.
- Prefiere una red local de confianza y utiliza una contraseña opcional para el acceso a entornos compartidos.
- Instala únicamente el certificado CA móvil generado por tu propio ordenador y elimínalo cuando ya no sea necesario.
- Mantén alineadas las versiones de Voice2Win entre los ordenadores que comparten entornos.
