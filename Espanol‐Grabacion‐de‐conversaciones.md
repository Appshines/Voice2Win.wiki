# Grabación de conversaciones

La Grabación de conversaciones captura una conversación con varias personas, transcribe la voz y asigna las intervenciones a los hablantes detectados. La función utiliza modelos separados de reconocimiento de hablantes además del modelo normal de transcripción.

## Preparar la función

1. Abre **Ajustes → Grabación de conversaciones**.
2. Selecciona un modelo de reconocimiento de hablantes.
3. Utiliza **Administrar modelos** para descargar los archivos necesarios.
4. Regresa a la pestaña Grabación de conversaciones y activa la grabación.

Las familias de modelos disponibles presentan distintas características de licencia y calidad:

- **Estándar** utiliza Pyannote Segmentation 3.0 con representaciones CAM++. Es compacto y emplea licencias permisivas MIT/Apache 2.0 adecuadas para uso comercial.
- **Alta calidad** utiliza Reverb Diarization con representaciones NVIDIA TitaNet-Large para separar mejor a los hablantes. La licencia de su modelo solo permite el uso no comercial.

Comprueba la licencia antes de elegir un modelo para grabaciones profesionales o comerciales.

## Durante una conversación

- **Pausa en segundos para una sección nueva** determina cuándo una pausa inicia una nueva sección de la conversación.
- **Hablantes esperados** puede permanecer en Automático o establecerse en un número conocido cuando corresponda.
- Las secciones en directo y finalizadas muestran su estado actual.
- Los hablantes detectados reciben nombres genéricos como Hablante 1 hasta que los cambies.
- Puedes cambiar el nombre de secciones y hablantes y reasignar una intervención a otra persona.

Los atajos globales de dictado y comandos de voz permanecen desactivados mientras la grabación de conversaciones está activa.

## Ajustes de sensibilidad

La **Sensibilidad de separación de hablantes** modifica la facilidad con la que se dividen voces similares:

- Una sensibilidad menor tiende a combinar voces parecidas.
- Una sensibilidad mayor diferencia las voces similares de forma más agresiva, pero puede crear hablantes adicionales.

La **Sensibilidad de detección de voz** controla el umbral de volumen para considerar un bloque detectado como voz. Los valores altos rechazan mejor los clics y el ruido de fondo; los bajos detectan voces más suaves.

## Trabajar con el resultado

- Copiar una intervención individual.
- Eliminar una intervención o una sección completa.
- Abrir la conversación completa e incluir opcionalmente marcas de tiempo.
- Borrar todo el historial de la conversación cuando ya no sea necesario.

## Verificación de datos opcional

Activa la verificación de datos para que el modelo local configurado de Mejora con inteligencia artificial (IA) identifique afirmaciones comprobables y las compare con fuentes de Wikipedia. Los veredictos pueden ser Correcto, Parcialmente correcto, Incorrecto o No verificable e incluyen un valor de confianza y enlaces a las fuentes.

Límite de privacidad: el texto de la conversación lo procesa el entorno de IA configurado. Con un modelo integrado permanece local. Solo se envían a Wikipedia términos breves de búsqueda enciclopédica, no la conversación completa. La verificación requiere que la Mejora con IA esté configurada.

El reconocimiento de hablantes es probabilístico. Considera las asignaciones y los veredictos como ayudas, no como registros autoritativos.
