# Bitacora del proyecto Sonic

## 1. Idea del proyecto
El objetivo fue crear un asistente educativo sobre la fauna colombiana. Primero se trabajo en una maqueta para organizar la apariencia y las ideas principales y despues se desarrollo una aplicacion conectada con inteligencia artificial.

## 2. Maqueta inicial
Se planteo una interfaz sencilla con preguntas sugeridas sobre animales de Colombia, un espacio para la conversacion y enlaces para consultar mas informacion. La maqueta HTML sirve como referencia visual del proyecto.

## 3. Desarrollo de Sonic
La version funcional se construyo con React y TypeScript usando TanStack Start. Se agrego un chat donde la persona puede escribir preguntas, elegir entre modelos gratuitos disponibles y recibir respuestas generadas por IA mediante OpenRouter.

## 4. Decisiones y cuidado de los usuarios
- Se mantuvo una interfaz sencilla y adaptable a diferentes pantallas.
- Se incluyo un aviso de consentimiento antes de entrar al chat.
- Se informa que las respuestas son generadas por inteligencia artificial y pueden contener errores.
- Se recomienda no compartir datos personales.
- La clave de OpenRouter se consulta desde el servidor mediante la variable de entorno OPENROUTER_API_KEY.
- Diferentes personas pueden abrir la pagina desde sus propios navegadores. Cada conversacion se mantiene en el estado de esa sesion; no hay cuentas ni almacenamiento permanente de chats.

## 5. Fuentes y limites
Se agregaron enlaces de consulta relacionados con algunos temas y fuentes generales sobre biodiversidad. Estos enlaces son recursos para que el usuario investigue; no significan que cada afirmacion de la respuesta haya sido comprobada automaticamente contra esas fuentes. Por eso se advierte que la IA puede equivocarse y que la informacion importante debe verificarse.

## 6. Pruebas
El proyecto incluye pruebas automatizadas para la seleccion de modelos gratuitos, las fuentes y el enrutamiento. Tambien se debe revisar el funcionamiento en el navegador y ejecutar los comandos de test, lint y build antes de entregar.

## 7. Resultado y mejoras pendientes
Sonic cuenta con una interfaz de chat conectada a OpenRouter y una version publicada. Como mejoras futuras se pueden considerar limites de solicitudes por usuario, autenticacion si se necesita guardar cuentas y conversaciones, y una verificacion mas precisa de las fuentes usadas en cada respuesta.

## 8. Aprendizajes
Este trabajo permitio practicar la creacion de interfaces, el uso de React y TypeScript, la conexion con un servicio de IA y el cuidado de claves privadas. Tambien permitio reconocer que las respuestas de una IA deben revisarse y no tomarse automaticamente como hechos.
