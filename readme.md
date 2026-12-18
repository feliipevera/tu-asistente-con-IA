# Orquidea Asistente de Fauna

## Que es
Orquidea es una pagina web para conocer algunos animales de Colombia tiene un asistente que muestra respuestas a tres preguntas sobre animales
Es una simulacion y no una inteligencia artificial real porque las respuestas ya estan preparadas

## Que tiene
- Un asistente con tres preguntas para escoger
- Respuestas sobre diferentes animales
- Fuentes para consultar mas informacion
- Un mensaje de bienvenida cuando se abre la pagina
- Un mensaje de buscando informacion
- Un mensaje de error simulado
- Un aviso que explica las limitaciones del asistente
- Una seccion para pedir ayuda a una persona
- Un diseño que se adapta a celulares y computadores

## Animales
- Oso de anteojos
- Jaguar
- Delfin rosado

## Como funciona sin JavaScript
Esta pagina esta hecha solamente con HTML y CSS
No utiliza JavaScript ni esta conectada a una inteligencia artificial
Las preguntas se seleccionan por medio de opciones que ya estan en la pagina
Cuando se escoge una pregunta aparece su respuesta correspondiente
El mensaje de carga se muestra por un momento y despues aparece la respuesta
Tambien tiene una opcion para mostrar un error simulado y explicar que paso

## Limitaciones
El asistente solo puede responder las tres preguntas que ya estan preparadas
No puede responder preguntas escritas libremente
No busca informacion en internet ni genera respuestas nuevas
El mensaje de carga es una simulacion hecha con CSS

## Como usarla
1 Descarga el archivo de la pagina
2 Cambiale el nombre a index.html
3 Abre el archivo con doble clic en el navegador
4 Selecciona una de las preguntas disponibles
5 Lee la respuesta y consulta la fuente

Necesitas internet para abrir los enlaces externos

## Creditos
Proyecto educativo sobre la fauna
Las fuentes de informacion aparecen debajo de cada respuesta
La informacion puede tener errores por eso es importante consultar otras fuentes

# Sonic — Asistente con inteligencia artificial

## Descripcion
Sonic es un asistente que utiliza inteligencia artificial para responder preguntas de los usuarios
El proyecto fue creado como parte de una actividad de formacion en la que se trabajo la maqueta HTML y despues se desarrollo una aplicacion conectada a un modelo de IA mediante OpenRouter

## Enlaces del proyecto
- **Repositorio GitHub:** https://github.com/feliipevera/tu-asistente-con-IA
- **Chatbot publicado:** https://tu-asistente-con-ia.vercel.app/

## Tecnologias utilizadas
- HTML para la maqueta inicial
- React y TypeScript para la aplicacion
- OpenRouter para la conexion con modelos de inteligencia artificial
- Node.js y npm para ejecutar el proyecto
- GitHub para guardar y compartir el codigo
- Vercel para publicar la aplicacion

## Funciones principales
- Permite escribir preguntas y recibir respuestas de la IA
- Permite utilizar los modelos gratuitos disponibles mediante OpenRouter
- Cuenta con una interfaz sencilla para interactuar con el asistente
- Incluye informacion sobre el uso de inteligencia artificial
- Permite que diferentes personas ingresen desde sus propios navegadores

## Uso por varios usuarios
El proyecto permite que varias personas ingresen al chatbot desde sus propios navegadores
Cada persona trabaja con su propia conversacion en la sesion que tiene abierta
Actualmente no cuenta con registro de usuarios ni una base de datos para guardar conversaciones de forma permanente

## Uso responsable de la inteligencia artificial
Sonic informa al usuario que las respuestas son generadas mediante inteligencia artificial
La IA puede cometer errores o entregar informacion incompleta por eso es importante revisar los datos antes de utilizarlos
El proyecto contempla el uso de fuentes de consulta y busca evitar que la informacion no confirmada se presente como un hecho
Las fuentes deben revisarse y no se debe asumir que una respuesta es correcta solamente porque la entrega el asistente

## Conexion con OpenRouter
La aplicacion utiliza OpenRouter para enviar las preguntas al modelo seleccionado y recibir las respuestas
La clave de acceso se debe configurar como una variable de entorno del servidor
**Importante:** nunca se debe subir la clave privada de OpenRouter a GitHub ni compartirla publicamente

## Como ejecutar el proyecto

### Requisitos
- Node.js 20 o superior
- npm
- Una clave de acceso de OpenRouter

### Instalacion
Ingresar a la carpeta de la aplicacion

```bash
cd chatbot
```
Instalar las dependencias

```bash
npm install
```
Configurar la variable de entorno `OPENROUTER_API_KEY` en el entorno del servidor

Iniciar el proyecto

```bash
npm run dev
```

## Pruebas y revision
El proyecto incluye comandos para revisar su funcionamiento

```bash
npm run test
npm run lint
npm run build
```

## Archivos principales
- `index.html` contiene la maqueta HTML inicial
- `bitacora.md` contiene el registro del desarrollo
- `chatbot/` contiene el codigo de la aplicacion
- `chatbot/src/lib/openrouter.server.ts` contiene la conexion del servidor con OpenRouter
- `chatbot/src/lib/sources.ts` contiene la informacion relacionada con las fuentes
- `chatbot/src/routes/index.tsx` contiene la pantalla principal del asistente

## Aprendizaje
Con este proyecto aprendi a crear una interfaz y conectarla con un servicio de inteligencia artificial
Tambien conoci el uso de OpenRouter y la importancia de proteger las claves de acceso y revisar la informacion que genera una IA

## Estado del proyecto
El chatbot se encuentra publicado y se comprobo su funcionamiento
El proyecto puede seguir mejorando con nuevas funciones como el registro de usuarios y el almacenamiento de conversaciones