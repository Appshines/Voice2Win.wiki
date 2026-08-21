# Referencia de ajustes

Abre Ajustes con el botón del engranaje. **Aceptar** valida y guarda los cambios; **Cancelar** descarta los realizados en el cuadro de diálogo. Algunos cambios vuelven a cargar modelos o reinician servicios de red en segundo plano.

## Transcripción de audio

### Idioma e inserción

- **Idioma de transcripción** — idioma principal hablado y de salida. Una opción fija suele ser más fiable que Automático.
- **Retraso de simulación del teclado** — de 0 a 50 milisegundos entre eventos de tecla simulados; aumenta el valor si una aplicación pierde o reordena caracteres.
- **Simulación del teclado** — Portapapeles, Unicode o Código de exploración. Portapapeles es el valor predeterminado en Windows; Unicode lo es en macOS y Linux.
- **Tiempo de espera antes de insertar** — retraso para estabilizar el portapapeles, de 0 a 2000 milisegundos; valor predeterminado 40.
- **Combinación de teclas para pegar** — selecciona el atajo de pegado. Las alternativas pueden ayudar en aplicaciones de escritorio remoto o terminal.
- **Recopilar la salida de IA e insertarla en un solo paso** — evita la inserción parcial mientras sigue llegando texto de la IA; desactivado de forma predeterminada.
- **Restaurar el portapapeles anterior** — restaura el portapapeles después de pegar; activado de forma predeterminada.
- **Tiempo de espera antes de restaurar** — valor predeterminado 120 milisegundos.
- **Usar el portapapeles para aplicaciones de destino problemáticas** — prefiere automáticamente la ruta más robusta en destinos difíciles conocidos; activado de forma predeterminada.

### Formato del dictado

- Convertir puntuación hablada.
- Eliminar un punto final.
- Poner en minúscula la primera letra.
- Conectar dictados consecutivos en la misma aplicación.

### Grabación

- **Sensibilidad de detección de voz** — de 0 a 100 por ciento; los valores menores detectan voces más suaves. Valor predeterminado 35 por ciento.
- **Limpiar el inicio de la grabación** — ignora los primeros 0–500 milisegundos para eliminar ruidos de teclas o manipulación. Valor predeterminado 250 milisegundos.
- **Normalizar automáticamente la grabación de audio** — activado de forma predeterminada, nivel objetivo 85 por ciento.
- **Guardar grabaciones como archivos WAV** — activado de forma predeterminada; necesario para reproducir y volver a transcribir.
- **Eliminar archivos WAV existentes** — elimina el audio guardado, pero conserva el texto de la transcripción.
- **Términos especializados y nombres personalizados** — orienta a Whisper hacia grafías, nombres y términos poco comunes.

## Combinación de teclas

- Seleccionar el comportamiento Mantener pulsado, Bloqueo o Híbrido con doble pulsación.
- Silenciar la salida de audio global mientras se pulsa un atajo; activado de forma predeterminada.
- Definir atajos separados para Voz a texto y Comandos de voz.
- Activar señales de inicio y parada de forma independiente para cada atajo.
- Elegir una señal integrada o personalizada y ajustar duración y volumen.
- Se rechazan los atajos globales duplicados para que no compitan dos acciones.

## General

### Pantalla

- **Idioma** cambia el idioma de la interfaz de usuario.
- **Usar tema oscuro** alterna entre apariencia clara y oscura.
- **Estilo del indicador de grabación** — Nivel simple, Onda, Barras de onda, Nivel de onda o Espectro.
- **Esquema de color** — Coral, Océano, Violeta, Esmeralda, Atardecer, Cielo, Rosa, Menta, Ámbar o Pizarra.
- **Posición y tamaño** — arriba, centro o abajo combinados con pequeño, mediano o grande.

### Comportamiento de la aplicación

- **Inicio automático** — específico de la plataforma. Windows ofrece desactivado, inicio retrasado mediante Explorer/Registro, Programador de tareas o el ajuste de inicio de sesión de la aplicación empaquetada. Linux utiliza el estándar XDG de freedesktop.org; macOS utiliza un elemento de inicio de sesión.
- **Iniciar siempre con permisos elevados** — opción del Programador de tareas de Windows para insertar texto en aplicaciones que también se ejecutan con permisos elevados.
- **Mostrar aviso para permitir la entrada de texto en el inicio automático** — ayuda con el comportamiento de seguridad de Windows.
- **Mostrar pantalla de inicio mientras se carga el modelo** — muestra el progreso al iniciarse automáticamente.
- **Reproducir sonido cuando se haya cargado el modelo** — activado de forma predeterminada; permite elegir sonido, duración y volumen.
- **Minimizar el programa al cerrar** — activado de forma predeterminada.
- **Buscar actualizaciones automáticamente** — activado de forma predeterminada.

En Linux, el estado **Atajos de teclado globales e inserción de texto** indica si la sesión X11 o Wayland actual admite la automatización de entrada.

### Ubicaciones de almacenamiento

- **Guardar transcripciones en** — texto diario y archivos WAV opcionales del historial.
- **Eliminar transcripciones antiguas/Edad máxima en días** — elimina automáticamente el historial que supere la antigüedad configurada; desactivado de forma predeterminada.
- **Guardar modelos en** — almacenamiento de modelos principales y de streaming.
- **Crear o mover todos los datos de la aplicación bajo mi carpeta de usuario** — traslada ajustes, registros, modelos e historial a una raíz seleccionada que pertenece al usuario. El traslado se realiza durante el reinicio.

## Transcripción en tiempo real

- Activar o desactivar el texto provisional durante la grabación.
- Elegir Transcripción por bloques o Transcripción en streaming.
- Limitar la altura del texto al 10–90 por ciento de la pantalla; valor predeterminado 50 por ciento.
- Configurar ventana, salto, superposición, estabilidad, silencio y reparación de frases del modo por bloques.
- Configurar entorno de streaming, modelo Rápido o Preciso, ventana de mejora de frases y modelos almacenados en caché.

Consulta [Transcripción en tiempo real](https://github.com/Appshines/Voice2Win/wiki/Espanol-Transcripcion-en-tiempo-real) para ver efectos y valores predeterminados detallados.

## Modelos de IA

- Seleccionar Whisper o Parakeet y un modelo descargado.
- Administrar las descargas de cada motor de transcripción.
- Asignar Transcripción de audio y Mejora con IA al procesador principal, una tarjeta gráfica, un servidor de IA u otro ordenador con Voice2Win.
- Añadir perfiles de Ollama y LM Studio y detectar servidores en la red IPv4 local.
- Compartir el entorno local con otras instancias de Voice2Win mediante un puerto y una contraseña opcional.
- Configurar tamaño de contexto, máximo de tokens, temperatura, longitud mínima, prompt del sistema y almacenamiento alternativo de modelos.

Consulta [Modelos de IA y hardware](https://github.com/Appshines/Voice2Win/wiki/Espanol-Modelos-de-IA-y-hardware) y [Mejora con IA](https://github.com/Appshines/Voice2Win/wiki/Espanol-Mejora-con-IA).

## Grabación de conversaciones

- Elegir y administrar el modelo de reconocimiento de hablantes.
- Establecer la sensibilidad de separación desde Baja hasta Muy alta.
- Establecer la sensibilidad de detección de voz entre 0 y 100 por ciento.

## Conexiones de clientes

Esta pestaña solo aparece en modo de desarrollador. Controla el servidor separado en la misma red utilizado por el cliente complementario de Windows:

- Permitir conexiones de clientes.
- Elegir puerto y adaptador de red.
- Copiar la dirección de conexión protegida por token.
- Revisar los clientes conectados y si ofrecen micrófono, atajos de teclado o ambos.

Consulta [Cliente complementario](https://github.com/Appshines/Voice2Win/wiki/Espanol-Cliente-complementario).
