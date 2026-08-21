# Comandos de voz

Los comandos de voz asignan una o varias frases habladas a una acción. Activa el atajo global de Comandos de voz, pronuncia una frase configurada y suelta las teclas o detén la grabación. Si se reconoce la frase, Voice2Win realiza la acción asignada.

## Acciones compatibles

- Iniciar un programa normal.
- Ejecutar un programa de línea de comandos con argumentos y directorio de trabajo opcionales.
- Ejecutar un comando npm para un proyecto de Node.js.
- Abrir una carpeta.
- Abrir un documento con su aplicación predeterminada.
- Abrir un sitio web en el navegador predeterminado. Si no se introduce un esquema, Voice2Win añade `https://`.
- Enviar un atajo de teclado global.

## Crear un comando

Utiliza **Añadir comando** en la pestaña Comandos de voz. El asistente tiene tres pasos:

1. **Pronunciar o introducir textos de comando** — añade la frase principal y sus alternativas. También puedes grabar frases con el modelo de transcripción actual.
2. **Seleccionar el tipo de comando** — elige la acción y si debe ejecutarse de forma silenciosa sin la pequeña ventana de comandos.
3. **Configurar el destino** — selecciona el programa, la carpeta, el documento, el sitio web o el atajo de teclado. Las acciones de programa pueden incluir parámetros de inicio y un directorio de trabajo.

Un comando puede incluir formulaciones alternativas y errores de reconocimiento conocidos. Añadir variantes realistas mejora la coincidencia sin obligarte a recordar una frase exacta.

## Acciones de atajos de teclado

Puedes capturar todas las teclas a la vez o introducirlas de forma secuencial. La captura secuencial resulta útil cuando pulsar inmediatamente la combinación completa activa otra aplicación o cambia el foco.

## Confirmación de seguridad

Los comandos que inician programas o automatizan la entrada pueden exigir confirmación antes de ejecutarse. Elige uno de estos modos:

- Mostrar un cuadro de diálogo con un botón de confirmación.
- Exigir una segunda frase de confirmación hablada.

Las distintas confirmaciones habladas permitidas se pueden separar mediante comas. Una confirmación pendiente caduca si no se completa.

## Resultados del reconocimiento

- Un comando reconocido se muestra antes o durante su ejecución, salvo que se haya activado la ejecución silenciosa.
- Si una entrada hablada no se puede asignar a un comando, puedes añadir la frase reconocida como comando nuevo o como variante de uno existente.
- La lista de comandos configurados se puede buscar y cada comando se puede editar o eliminar.

## Modos de grabación y sonidos

Comandos de voz utiliza el mismo comportamiento Mantener pulsado, Bloqueo o Híbrido con doble pulsación configurado en **Ajustes → Combinación de teclas**. Dispone de su propio atajo y de señales de inicio y parada con volumen y duración independientes.

Mientras la Grabación de conversaciones está activa, los atajos globales de Voz a texto y Comandos de voz están desactivados para evitar sesiones de micrófono simultáneas.

> Nota sobre la plataforma: Los comandos de voz y las funciones de acceso remoto no están disponibles en compilaciones aisladas de macOS cuando el sistema operativo no permite iniciar procesos o realizar automatización global.
