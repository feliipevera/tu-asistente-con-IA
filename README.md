# Sonic — Asistente de inteligencia artificial sobre fauna colombiana

Sonic es un asistente educativo para conversar sobre la fauna de Colombia. La aplicacion permite escribir preguntas, elegir modelos gratuitos disponibles y consultar enlaces de referencia.

## Enlaces

- **Repositorio:** https://github.com/feliipevera/tu-asistente-con-IA
- **Aplicacion publicada:** https://tu-asistente-con-ia.vercel.app/

## Contenido del repositorio

- `index.html`: maqueta HTML inicial del proyecto.
- `bitacora.md`: registro del proceso y de las decisiones.
- `chatbot/`: codigo de la aplicacion funcional.
- `chatbot/README_seleccion_modeloIA.md`: documento complementario sobre la seleccion del modelo.
- `chatbot/COMO-USAR.md`: instrucciones adicionales del proyecto.

## Funciones

- Chat para escribir preguntas y recibir respuestas generadas por IA.
- Consulta de modelos gratuitos disponibles mediante OpenRouter.
- Preguntas sugeridas sobre fauna colombiana y otros temas de ejemplo.
- Aviso de consentimiento, recomendacion de no compartir datos personales y opcion para retirar el consentimiento.
- Enlaces de consulta para ampliar informacion.

## Usuarios y privacidad

Varias personas pueden abrir la aplicacion desde sus propios navegadores. Los mensajes se mantienen en el estado de la conversacion abierta en cada navegador. La aplicacion no tiene actualmente registro de cuentas ni almacenamiento permanente del historial.

Antes de usar el chat se muestra un aviso que explica que los mensajes se envian a un modelo de IA para generar respuestas. Se recomienda no introducir datos personales.

## Inteligencia artificial y fuentes

La aplicacion se conecta a OpenRouter desde el servidor. El codigo filtra los modelos para aceptar variantes gratuitas de texto y valida los datos recibidos.

Sonic muestra enlaces de referencia seleccionados segun el tema de la pregunta y enlaces generales sobre biodiversidad. **Estos enlaces ayudan a consultar informacion, pero no son una comprobacion automatica de cada afirmacion de la respuesta.** Los modelos pueden equivocarse o inventar datos; verifica la informacion importante en las fuentes originales o con especialistas.

## Tecnologias

- HTML para la maqueta.
- React y TypeScript para la aplicacion.
- TanStack Start y Vite.
- OpenRouter para acceder a modelos de IA.
- Git y GitHub para el control de versiones.
- Vercel para el despliegue publicado.

## Ejecutar localmente

Se requiere Node.js 20 o superior y npm.

Desde una terminal:

```bash
cd chatbot
npm install
```

Configura la variable de entorno `OPENROUTER_API_KEY` en el entorno del servidor. No escribas la clave directamente en el codigo ni la subas a GitHub.

En PowerShell, para una prueba local en la terminal actual:

```powershell
$env:OPENROUTER_API_KEY="TU_CLAVE"
npm run dev
```

Para revisar el proyecto:

```bash
npm run test
npm run lint
npm run build
```

Consulta tambien `chatbot/COMO-USAR.md` para notas sobre la imagen de fondo y la ejecucion fuera de Lovable.

## Seguridad y limitaciones conocidas

- La clave de OpenRouter debe permanecer como secreto del servidor.
- La validacion limita los modelos a variantes gratuitas y limita el tamaño y la cantidad de mensajes recibidos.
- En el codigo revisado no se identifico un sistema propio de autenticacion ni un limite de solicitudes por usuario.
- El historial no se guarda permanentemente.
- Las fuentes mostradas son referencias de consulta y no certifican por si solas la exactitud de la respuesta.

## Estado

La aplicacion fue probada manualmente por el autor y se encuentra publicada. Antes de una entrega final, ejecuta test, lint y build desde la carpeta `chatbot` y confirma que el enlace publico siga funcionando.
